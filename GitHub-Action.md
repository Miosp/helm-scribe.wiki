> Available since `v0.2.0`

helm-scribe ships a composite GitHub Action, [`Miosp/helm-scribe`](https://github.com/marketplace/actions/helm-scribe), for running the tool in CI. The Action downloads a pinned release binary and invokes it against a chart directory. Every CLI flag documented in [Configuration](configuration) is exposed as an input.

# Generate mode

Regenerate the parameters table and schema, then let a later step commit the result or open a pull request:

```yaml
- uses: actions/checkout@v4
- uses: Miosp/helm-scribe@v0
  with:
    chart-directory: charts/my-app
```

# Check mode

Fail the workflow when the committed files drift from what helm-scribe would generate. This requires a checkout so the Action can diff the working tree:

```yaml
- uses: actions/checkout@v4
- uses: Miosp/helm-scribe@v0
  with:
    chart-directory: charts/my-app
    check: "true"
```

In check mode the Action runs helm-scribe normally, writing outputs under the chart directory, then runs `git diff` over that directory to detect drift. When files differ it sets the `drift` output to `true`, lists the stale files in `changed-files`, writes the diff to the job summary, and fails the step. The regenerated files remain in the ephemeral CI workspace and are not committed. `check` and `dry-run` are mutually exclusive.

# Inputs

| Input | Default | Description |
|---|---|---|
| `chart-directory` | `.` | Chart directory to process. |
| `values-file` | unset | Path to the values file (`--values-file`). |
| `readme-file` | unset | Path to the README file (`--readme-file`). |
| `config` | unset | Path to the config file (`--config`). |
| `truncate-length` | unset | Max default length before truncation (`--truncate-length`). |
| `heading-level` | unset | Section heading level, 1-6 (`--heading-level`). |
| `schema-file` | unset | Path to the schema output file (`--schema-file`). |
| `dry-run` | `false` | Print to stdout instead of writing (`--dry-run`). |
| `no-pretty` | `false` | Disable table alignment (`--no-pretty`). |
| `schema-only` | `false` | Only generate the schema (`--schema-only`). |
| `readme-only` | `false` | Only generate the README (`--readme-only`). |
| `strict` | `false` | Treat warnings as errors (`--strict`). |
| `type-column` | `false` | Show the type column (`--type-column`). |
| `version` | `0` | Release constraint (see below). |
| `check` | `false` | Fail when generated files drift. |
| `binary` | unset | Advanced: path to a prebuilt binary, skipping version resolution and download. |

Unset inputs fall back to the tool's own defaults. See [Configuration](configuration) for what each flag does.

## Version constraint

The `version` input selects which release binary to download:

| Value | Resolves to |
|---|---|
| `0` | Highest release within major `0`. |
| `0.3` | Highest release within `0.3`. |
| `0.3.1` | Exactly `0.3.1`. |
| `latest` | Highest release overall. |

Draft and prerelease tags are ignored during resolution.

# Outputs

| Output | Description |
|---|---|
| `version` | Resolved release tag used, or `local` when `binary` was provided. |
| `drift` | `true` or `false`; whether check mode found stale files. |
| `changed-files` | Newline-separated list of files that drifted (check mode). |
