helm-scribe can be configured via CLI flags, a config file, or both. CLI flags override config file values.

## Options

| Flag | Short | Config key | Default | Description |
|---|---|---|---|---|
| `--values-file` | `-v` | `valuesFile` | `values.yaml` | Path to values file (relative to chart directory) |
| `--readme-file` | `-r` | `readmeFile` | `README.md` | Path to README file |
| `--schema-file` | `-s` | `schemaFile` | Next to values file | Path to schema output file |
| `--config` | `-c` | -- | `.helm-scribe.yaml` | Path to config file |
| `--truncate-length` | `-t` | `truncateLength` | `80` | Max default value length before showing `See values.yaml` |
| `--heading-level` | | `headingLevel` | `2` | Heading level for `@section` headers (1-6, invalid values reset to 2) |
| `--no-pretty` | | `noPrettyPrint` | `false` | Disable table column alignment |
| `--type-column` | | `typeColumn` | `false` | Show type column in README table |
| `--strict` | | `strict` | `false` | Exit code 2 if warnings are present |
| `--dry-run` | `-n` | -- | `false` | Print output to stdout, don't write files |
| `--schema-only` | | -- | `false` | Only generate schema |
| `--readme-only` | | -- | `false` | Only generate README table |

`--schema-only` and `--readme-only` are mutually exclusive. Options marked `--` have no config file equivalent.

## Config file

Optionally place a `.helm-scribe.yaml` in the chart directory (missing file is silently ignored). Override the path with `--config` / `-c`.

```yaml
truncateLength: 120
headingLevel: 3
typeColumn: true
strict: true
```