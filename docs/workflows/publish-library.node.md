# Publish Node.js library

**Workflow:** [`.github/workflows/publish-library.node.yml`](../../.github/workflows/publish-library.node.yml)

Publishes an internal Node.js library to Nexus (`npm-release`) with `pnpm publish` or `npm publish`.
Releases happen automatically when a pull request with a release label is merged to the default branch.

This is the Node.js version of [`publish-library.gradle.yml`](publish-library.gradle.md). Versioning,
release labels and releases work the same way. This page describes what is different for npm.

This workflow only publishes. Testing is done by [`test.node.yml`](../../.github/workflows/test.node.yml),
which the caller runs first and chains with `needs:`, so nothing is published if the tests fail.

The workflow never pushes commits. The version comes from git tags and is written to `package.json` with
`npm pkg set version=<version>` for the run only, before the build, so a build that reads the version sees
the real one.

First time using it in a repository? Follow the setup guide: [Library releases](../guides/library-releases.md).

## Example

```yaml
name: Test and publish
on:
  pull_request:
    types: [opened, synchronize, reopened, labeled, unlabeled]
  push:
    branches: [main]
permissions:
  contents: write       # create tags and GitHub Releases
  pull-requests: read   # read labels of the merged PR
jobs:
  test:
    uses: nsbno/platform-actions/.github/workflows/test.node.yml@v2
    with:
      node-version: "24"
    secrets: inherit

  publish:
    needs: test
    uses: nsbno/platform-actions/.github/workflows/publish-library.node.yml@v2
    with:
      node-version: "24"
    secrets: inherit
```

- The `labeled` and `unlabeled` triggers make the PR run update when release labels change.
- The publish job installs dependencies and runs `node-operations` (default `build`) before publishing.
  If the package builds in `prepublishOnly` or `prepack`, that runs too, so set `node-operations` to a
  cheap script or let the build run only once.
- Inputs like `package-manager`, `node-version` and `working-directory` should be set the same way on
  both jobs. The `node-version` defaults differ (`test.node.yml` uses `"20"`), so set it on both.
- Call it from `pull_request`, not `pull_request_target`: the workflow refuses `pull_request_target`,
  which would build fork code with the Nexus credentials.

## Permissions and secrets

| Permission | Why |
|---|---|
| `contents: write` | Create release tags and GitHub Releases |
| `pull-requests: read` | Read the labels of merged PRs on push |

| Secret | Required |
|---|---|
| `NEXUS_USERNAME`, `NEXUS_PASSWORD` | Yes (org-level secrets, passed with `secrets: inherit`) |

## Inputs

All inputs are optional. See the [workflow file](../../.github/workflows/publish-library.node.yml) for
the full list with descriptions and defaults. The most common ones:

- `package-manager` (default `pnpm`, or `npm`), `node-version` (default `"24"`), `pnpm-version`
- `working-directory` (default `.`): the directory of the `package.json` to publish
- `node-operations` (default `build`): script run before publishing
- `registry-url` (default `https://nexus.common-services.vydev.io/repository/npm-release/`)
- `snapshot-dist-tag` (default `snapshot`): must not be `latest`, which is reserved for releases
- `tag-prefix` (default `v`), `initial-version` (default `0.0.0`) and `create-github-release` (default `true`)

Outputs: `version`, `dist-tag` and `is-release` (`'true'` or `'false'`).

## Versions and dist-tags

The version is computed by [`tools/library-version`](../actions/tools/library-version.md), exactly as for
Gradle (see [Versioning](publish-library.gradle.md#versioning)). Unlike Maven snapshots, an npm version
can't be published twice, so snapshots get the run id and attempt appended. Snapshots are published with a
dist-tag other than `latest`, so `npm install <package>` keeps resolving the latest release.

| Event | Published version (from `2.3.0`, with `release:minor`) | dist-tag |
|---|---|---|
| `pull_request` | `2.4.0-PR64-SNAPSHOT.<run_id>.<attempt>` | `pr-64` |
| `push` to default branch, no release labels since the latest release | `2.3.1-SNAPSHOT.<run_id>.<attempt>` | `snapshot` |
| `push` to default branch, release label since the latest release | `2.4.0` | `latest` |
| Any other event or branch | `<next>-SNAPSHOT.<run_id>.<attempt>` | `snapshot` |

To try a PR's version from another project, install the dist-tag (`pnpm add my-lib@pr-64`) or the exact
version from the job summary.

Every PR leaves a `pr-<number>` dist-tag in the registry. It is harmless and points at the PR's latest
snapshot.

## Releases

Same as for Gradle: the run fails before publishing if the release tag already exists, the tag and GitHub
Release are created directly after a successful publish, default-branch runs never cancel each other, and
PR runs cancel older runs for the same PR.

If the release version is already in the registry but its tag is missing (for example because the tag
step failed), the publish is skipped and the tag and GitHub Release are created. Re-running the failed run
is enough.

## Monorepos

Call the workflow once per package, with its `working-directory`. Release tags are shared by the whole
repository, so give each package its own `tag-prefix` (for example `my-lib-v`), as for Gradle. With the
same prefix, the packages share one version line and their runs race to create the same tag.

`workspace:` dependencies between packages that are published separately are not supported: pnpm replaces
them with the sibling's committed version (`0.0.0`), which is never published.

## Job summary

The job summary shows the latest release, the release labels, the published version and dist-tag, and on
PRs what merging will do.

## Common errors

See also the [Gradle common errors](publish-library.gradle.md#common-errors), which apply here too.

| Message | Fix |
|---|---|
| `Unsupported package manager` | Set `package-manager` to `pnpm` or `npm` |
| `You cannot publish over the previously published versions` | A snapshot version already exists, or a release could not be checked in the registry. For a release, tag it (see the [setup guide](../guides/library-releases.md)) so the next release gets a higher version |
| `401`/`403` from the registry | Check `NEXUS_USERNAME`/`NEXUS_PASSWORD`, and that `publishConfig.registry` in `package.json` matches `registry-url` or is removed |
| `does not support pull_request_target` | Call the workflow from a `pull_request` trigger |
| `Snapshots can't use the 'latest' dist-tag` | Set `snapshot-dist-tag` to something other than `latest` |
| `ERR_PNPM_OUTDATED_LOCKFILE` | Commit an up-to-date `pnpm-lock.yaml` |

## Skipping bot pull requests

As for Gradle, add a condition to the publish job:

```yaml
jobs:
  publish:
    needs: test
    if: github.event_name != 'pull_request' || github.event.pull_request.user.login != 'renovate[bot]'
    uses: nsbno/platform-actions/.github/workflows/publish-library.node.yml@v2
```

## Related

- [`tools/library-version`](../actions/tools/library-version.md): the action that computes the version.
- [`publish-library.gradle.yml`](publish-library.gradle.md): the Gradle version, with the full versioning rules.
