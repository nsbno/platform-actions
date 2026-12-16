# MkDocs

**Action:** [`.github/actions/tools/mkdocs/action.yml`](../../../.github/actions/tools/mkdocs/action.yml)

Installs MkDocs and `mkdocs-techdocs-core` into the current Python (3.10 or later) from the
hash-locked [`requirements.txt`](../../../.github/actions/tools/mkdocs/requirements.txt), with
`pip install --require-hashes --only-binary :all:`. A new upstream release changes nothing until that
file is regenerated and reviewed; the command is at the top of the file.

Used by [`helpers.build-railyard-docs.yml`](../../workflows/helpers.build-railyard-docs.md).

## Example

```yaml
steps:
  - uses: actions/setup-python@v6
    with:
      python-version: '3.12'
  - uses: nsbno/platform-actions/.github/actions/tools/mkdocs@v2
  - run: python -m mkdocs build
```
