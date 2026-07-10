Annotations are written as YAML comments directly above a key in values.yaml. helm-scribe reads the comment block attached to each key (the "head comment" in YAML terminology) and extracts two things from it:
  1. **Description text** — any comment lines that are not recognized as annotations
  2. **Annotation tags** — lines starting with @ that control behavior

# Annotation rules

A block is associated with a key only when there is no blank line separating them. If you insert a blank line between comments and the key, the comments will not be parsed:

```yaml
# This description IS attached to myKey
myKey: value
```

All annotations use a single `#` prefix. Double-hash (`##`) comments are not recognized as annotations.

# Available annotations

## Description

> Available since `v0.1.0`

Any comment line that is not a recognized @ tag becomes part of the parameter's description.

Multi-line descriptions are joined with spaces:

```yaml
# Number of replicas
# for the deployment
replicaCount: 1
```

Produces the description: `Number of replicas for the deployment`

Line breaks are created with an empty comment line (# with nothing after it):

```yaml
# First paragraph
#
# Second paragraph
serviceAccount:
```

Produces: First paragraph followed by a newline, then Second paragraph.

Effect on outputs:
  - README table: shown in the Description column
  - Schema: emitted as the "description" field

## @section

> Available since `v0.1.0`

Groups subsequent parameters under a named heading in the README table. This is the only annotation that can be disconnected from a YAML key.

```yaml
# @section Common parameters

# Number of replicas
replicaCount: 1

# @section Image parameters

image:   
  # Image repository
  repository: nginx
```

A @section marker applies to all keys that follow it until the next @section marker or end of file. It also propagates into nested objects — children inherit their parent's section unless a new @section appears between them.

Effect on outputs:
  - README table: creates a markdown heading (level controlled by --heading-level) and a separate table for each section
  - Schema: no effect

> Note: @section lines are excluded from the description. They can appear on their own line or mixed with other comments — either way they won't leak into description text.

## @skip

> Available since `v0.1.0`

Excludes a parameter from all generated output.

```yaml
# Internal reconcile interval, not user-facing
# @skip
reconcileInterval: 30s
```

Effect on outputs:
  - README table: parameter is omitted entirely
  - Schema: property is not included

Edge case: If you @skip the only child of an object, the parent object still appears in the output as an entry with a null default and no children. If you want to hide the parent too, add @skip to it as well.

## `@type`

> Available since `v0.1.0`

Overrides the type that helm-scribe infers from the YAML value. This is essential when the YAML value doesn't reflect the intended type — most commonly when a value is `null` but should accept a specific type.

```yaml
# Service description
# @type string?
serviceDescription:

# Allowed tags
# @type string[]
tags: []
```

Without `@type`, a `null` YAML value produces an unconstrained schema entry (no `type` field) and triggers a warning. An empty array `[]` produces an `array` type with no item constraint, also triggering a warning.

**Scalar types:** `string`, `integer`, `number`, `boolean`, `object`, `any` (since `v0.2.0`)

**Effect on outputs:**
- README table: affects the Type column (when `--type-column` is enabled); no visible effect otherwise
- Schema: sets the `"type"` field, which controls validation

### Type modifiers

The `?` (nullable) and `[]` (array) modifiers can be combined in several ways:

| Annotation | Meaning | Schema |
|---|---|---|
| `@type string` | Must be a string | `{"type": "string"}` |
| `@type string?` | String or null | `{"type": ["string", "null"]}` |
| `@type string[]` | Array of strings | `{"type": "array", "items": {"type": "string"}}` |
| `@type string[]?` | Array of strings, or null | `{"type": ["array", "null"], "items": {"type": "string"}}` |
| `@type string?[]` | Array where each item is string or null | `{"type": "array", "items": {"type": ["string", "null"]}}` |
| `@type string?[]?` | Nullable array of nullable strings | `{"type": ["array", "null"], "items": {"type": ["string", "null"]}}` |

Read the `?` position relative to `[]`:
- `?` after `[]` — the array itself is nullable
- `?` before `[]` — the items inside the array are nullable
- `?` in both positions — both are nullable

### Nullable objects

The `?` modifier works on `object` too. A nullable object with children retains its `properties` constraint but also accepts `null`:

```yaml
# @type object?
service:
  # @type string?
  description:
  port: 80
```

Schema result: `service` can be `null` or an object with `description` (string or null) and `port` (integer, required).

**Required field impact:** Nullable properties are never marked as required in the schema, even if they have a non-null default value.

### Kubernetes types

> Available since `v0.2.0`

Instead of hand-writing a type's structure, annotate a field with a Kubernetes type. helm-scribe resolves it against an embedded, pinned Kubernetes JSON Schema and references the matching definition.

```yaml
# Compute resources
# @type k8s:core/v1/ResourceRequirements
resources: {}

# A list of containers
# @type k8s:core/v1/Container[]
containers: []

# Optional pod security context
# @type k8s:core/v1/PodSecurityContext?
securityContext:
```

**Syntax:** `k8s:<group>/<version>/<Kind>`. The `[]` (array) and `?` (nullable) modifiers work as described in [Type modifiers](#type-modifiers). Group names normalize to their package segment, so `networking.k8s.io/v1/Ingress` resolves the same as `networking/v1/Ingress`.

The embedded schema is pinned to one Kubernetes version (`KubeSchemaVersion` in `kube/kube.go`). Only the definitions a chart actually uses are included in the output.

#### Partial vs complete objects

By default a Kubernetes-typed field is a partial overlay: the schema validates the types, enums, and structure of whatever subfields are present, but does not require any of the type's upstream `required` fields. This matches how Helm values work — values are partial and templates fill in the rest — so the chart's own values stay valid against the schema it generates.

Append `!` to enforce a complete object, keeping the type's upstream `required` fields. This is useful when a value is inserted as a whole object rather than exposing individual knobs:

```yaml
# @type k8s:apps/v1/Deployment!
deployment: {}
```

The `!` marker applies only to `k8s:` types and is unrelated to the `--strict` CLI flag. Placing it on a non-Kubernetes type is ignored with a warning. It combines with the array and nullable modifiers and is position-independent — both `k8s:core/v1/Container![]` and `k8s:core/v1/Container[]!` are accepted.

**Effect on outputs:**
- README table: the field shows as a single row whose Type column displays the GVK (`core/v1/ResourceRequirements`, with `?` when nullable). It is always a single row, even when its YAML value is a concrete object with sub-keys.
- Schema: the field emits a `$ref` into a top-level `definitions` block containing only the transitive closure of referenced types. Nullability uses `anyOf` with `{"type": "null"}` — never a sibling `type` next to `$ref`. No `description` is attached (draft-07 ignores siblings of `$ref`). By default the referenced definition drops its upstream `required` list (partial overlay); with the `!` marker the upstream `required` fields are kept (complete object). See [Partial vs complete objects](#partial-vs-complete-objects).

**Fallback and conflicts:**
- An unknown GVK produces a warning, and the field falls back to a permissive object so the rest of the chart still validates.
- `@enum`, `@min`, `@max`, `@pattern`, and `@item` on a Kubernetes-typed field are ignored with a warning, since the embedded schema governs the shape.

> The embedded JSON Schema is sourced from [yannh/kubernetes-json-schema](https://github.com/yannh/kubernetes-json-schema) (Apache-2.0).

## `@item`

> Available since `v0.1.0`

Defines the structure of items in an object array. Each `@item` line describes one property of the array's item schema.

```yaml
# List of ingress hosts
# @item host: string
# @item paths: object[]
# @item paths[].path: string
# @item paths[].pathType: string
hosts: []
```

This produces a schema where `hosts` is an array of objects, each having a `host` (string) and `paths` (array of objects with `path` and `pathType` strings).

**Syntax:** `@item <path>: <type>`

The path uses dot notation for nesting and `[]` to indicate array traversal:

| Path | Meaning |
|---|---|
| `host` | Top-level property of the item |
| `paths` | Top-level property (array) |
| `paths[].path` | Property of objects inside the `paths` array |
| `a.b.c` | Nested: item has `a`, which is an object with `b`, which has `c` |

**Implicit type:** If `@item` annotations are present but no `@type` is set, the type defaults to `object[]`.

**Type modifiers in items:** Item types support the same `?` and `[]` modifiers as `@type`:

```yaml
# @item name: string
# @item tags: string[]?
# @item values: string?[]
entries: []
```

**Effect on outputs:**
- README table: no direct effect (the parameter shows as a single row with an array default)
- Schema: creates a structured `"items"` schema with `"type": "object"` and `"properties"` for each defined item

**Limitation:** `@item` paths are split on `.` separators. YAML keys containing literal dots are not supported.

## `@enum`

> Available since `v0.1.0`

Restricts a value to a specific set of allowed options.

```yaml
# Image pull policy
# @type string
# @enum [Always, IfNotPresent, Never]
pullPolicy: IfNotPresent
```

**Syntax:** `@enum [value1, value2, value3]`

Values are comma-separated inside square brackets. Brackets are required — without them, the annotation is silently ignored.

**Quoted values** are supported for values containing spaces:

```yaml
# @enum ["value one", "value two", plain]
```

**Type conversion:** Enum values are automatically converted to match the field's base type:

```yaml
# @enum [80, 443, 8080]
port: 80
```

Since `port` is inferred as `integer`, the enum values are emitted as integers (not strings) in the schema. This works for `integer`, `number`, and `boolean` types. If conversion fails (e.g., `@enum [low, high]` on an integer field), the raw strings are kept.

**Effect on outputs:**
- README table: no visible effect (enum values are not shown in the table)
- Schema: emits `"enum": [...]` which restricts the field to the listed values during validation

**Limitation:** Values containing commas are not supported, even when quoted. `@enum ["a,b", "c"]` is incorrectly split into three values.

## `@min` / `@max`

> Available since `v0.1.0`

Sets minimum and maximum constraints for numeric fields.

```yaml
# Service port
# @min 1
# @max 65535
port: 80
```

Both integer and floating-point values are accepted:

```yaml
# CPU request
# @min 0.1
# @max 64.0
cpuRequest: 1.0
```

You can use `@min` and `@max` independently — neither requires the other.

**Non-numeric values** are silently ignored: `@min abc` has no effect.

**Effect on outputs:**
- README table: no visible effect
- Schema: emits `"minimum"` and/or `"maximum"` fields, which are enforced during validation

**Note:** `@min`/`@max` are emitted regardless of the field's type. Applying them to a string field produces valid but semantically odd schema (JSON Schema `minimum`/`maximum` only validate against numeric values).

## `@pattern`

> Available since `v0.1.0`

Validates string values against a regular expression.

```yaml
# Application name (lowercase, alphanumeric with dashes)
# @pattern ^[a-z][a-z0-9-]*$
appName: my-app
```

The pattern is passed through to the schema exactly as written.

**Effect on outputs:**
- README table: no visible effect
- Schema: emits `"pattern": "..."` which validates string values against the regex

**Note:** Like `@min`/`@max`, the pattern is emitted regardless of field type. On non-string types, JSON Schema `pattern` has no validation effect.

## `@default`

> Available since `v0.1.0`

Overrides the displayed default value in the README table. Does not affect the schema (which always uses the actual YAML value).

```yaml
# Extra configuration
# @default See values.yaml
extraConfig: {}
```

Without `@default`, complex values (maps, non-empty arrays) and long strings are automatically truncated to `See values.yaml` based on `--truncate-length`.

**Effect on outputs:**
- README table: replaces the Default column with the specified text, wrapped in backticks
- Schema: no effect (the `"default"` field uses the actual YAML value)

This is useful for:
- Complex nested objects where the default is too long for a table cell
- Values where the formatted default is misleading (e.g., `{}` for an object with many sub-keys)
- Providing a human-readable summary instead of a raw value

## `@deprecated`

> Available since `v0.1.0`

Marks a parameter as deprecated, optionally with a migration message.

```yaml
# Old setting
# @deprecated Use newSetting instead
oldSetting: true
```

The message is optional:

```yaml
# @deprecated
legacyMode: false
```

**Effect on outputs:**
- README table: prepends `(DEPRECATED)` to the description text
- Schema: emits `"deprecated": true`

## `@example`

> Available since `v0.1.0`

Provides an example value for the schema.

```yaml
# Display name
# @example my-custom-app
displayName: ""
```

Example values are type-converted to match the field's base type, just like `@enum` values:

```yaml
# Service port
# @example 8080
port: 80
```

The example is emitted as `8080` (integer), not `"8080"` (string).

**Effect on outputs:**
- README table: no visible effect
- Schema: emits `"examples": [...]` containing the converted value

# Combining annotations

Multiple annotations can be used together on a single key. Order does not matter — all annotations in a comment block are collected independently.

```yaml
# Port number for the service
# @type integer
# @enum [80, 443, 8080]
# @min 1
# @max 65535
# @pattern ^[0-9]+$
# @example 8080
# @deprecated Use service.port instead
port: 80
```

All annotations are processed and emitted in the schema. The description remains `Port number for the service` — annotation lines are stripped from it.
