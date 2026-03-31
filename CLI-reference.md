```
helm-scribe [chart-directory] [flags]
```

Reads `values.yaml` from the chart directory (default: `.`), generates a README parameters table and `values.schema.json`.

## Flags

| Flag | Short | Default | Description |
|---|---|---|---|
| `--values-file` | `-v` | `values.yaml` | Path to values file (relative to chart directory) |
| `--readme-file` | `-r` | `README.md` | Path to README file |
| `--schema-file` | `-s` | Next to values file | Path to schema output file |
| `--config` | `-c` | `.helm-scribe.yaml` | Path to config file |
| `--truncate-length` | `-t` | `80` | Max default value length before showing `See values.yaml` |
| `--dry-run` | `-n` | `false` | Print output to stdout, don't write files |
| `--no-pretty` | | `false` | Disable table column alignment |
| `--heading-level` | | `2` | Heading level for `@section` headers (1-6) |
| `--schema-only` | | `false` | Only generate schema |
| `--readme-only` | | `false` | Only generate README table |
| `--type-column` | | `false` | Show type column in README table |
| `--strict` | | `false` | Exit code 2 if warnings are present |

`--schema-only` and `--readme-only` are mutually exclusive.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Fatal error (missing files, parse failure) |
| 2 | Warnings present with `--strict` (output files are still written) |

## Warnings

Printed to stderr. Common causes:

- **Null without `@type`** — schema entry accepts any value. Fix: add `# @type string?` or similar.
- **Array without `@type` or `@item`** — schema won't validate items. Fix: add `# @type string[]` or `# @item` annotations.
- **Unknown `@type`** — valid base types are `string`, `integer`, `number`, `boolean`, `object`.

Content outside the markers is preserved. Missing markers cause an error.

## Configuration file

Optional `.helm-scribe.yaml` in the chart directory:

```yaml
truncateLength: 80
headingLevel: 2
valuesFile: values.yaml
readmeFile: README.md
schemaFile: values.schema.json
typeColumn: false
strict: false
noPrettyPrint: false
```

CLI flags override config values. `--dry-run`, `--schema-only`, and `--readme-only` are CLI-only.

## Installation

Pre-built binaries for Linux, macOS, and Windows (amd64/arm64) are available on the [GitHub Releases](https://github.com/Miosp/helm-scribe/releases) page.

```sh
# Go install
go install github.com/miosp/helm-scribe@latest

# From source
git clone https://github.com/Miosp/helm-scribe.git
cd helm-scribe && go build -o helm-scribe .
```
