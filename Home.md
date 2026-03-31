Welcome to the helm-scribe wiki!

This is a CLI tool that generates documentation and JSON Schema from Helm chart values.yaml files.

helm-scribe reads your values.yaml, extracts metadata from YAML comments, and produces two outputs:
  - A markdown parameters table inserted into your README between marker comments
  - A values.schema.json file for Helm value validation (JSON Schema draft-07)

No external services, no runtime dependencies. One binary, one command, two outputs.

helm-scribe is an annotation-based tool. This means that most of the work (apart from describing the parameters), is done via comments, which contain annotations starting with `@`.