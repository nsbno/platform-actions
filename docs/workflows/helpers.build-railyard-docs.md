# Build Railyard TechDocs

**Workflow:** [`.github/workflows/helpers.build-railyard-docs.yml`](../../.github/workflows/helpers.build-railyard-docs.yml)

Builds the repository's MkDocs site and publishes it, and optionally the OpenAPI spec from the build
artifact, to Railyard in S3.

## Jobs and permissions

The caller must grant `contents: read` and `id-token: write`.

- `build-mkdocs` (Build mkdocs) installs MkDocs with [`tools/mkdocs`](../actions/tools/mkdocs.md),
  optionally PlantUML, and runs `mkdocs build`. It has only `contents: read`: no environment, no OIDC
  token and no AWS credentials. The site is handed on as the artifact `railyard-techdocs-<entity-name>` (characters other than
  letters, digits, `.`, `_` and `-` become `-`).
- `upload-mkdocs` (Upload mkdocs) runs in the `Service` environment, downloads that artifact, assumes
  the deployment role and syncs it to S3. It runs no installed packages or repository code.
- `update-openapi-spec` uploads the OpenAPI spec unless `skip-openapi-spec` is set.

## PlantUML

With `use-plantuml: true`, `plantuml-<plantuml-version>.jar` is downloaded from the PlantUML GitHub
releases and checked against a SHA-256 before it is put on `PATH`. The workflow has built-in checksums
for releases 1.2024.0 to 1.2026.10. For any other version, pass its checksum in `plantuml-sha256`. The
job fails if no checksum is known or the download does not match.
