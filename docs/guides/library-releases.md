# Library releases: one-time setup

How to set up a library repository to publish with
[`publish-library.gradle.yml`](../workflows/publish-library.gradle.md) or
[`publish-library.node.yml`](../workflows/publish-library.node.md).
After this, releases happen by adding a `release:*` label to a pull request and merging it.

## 1. Create the release labels

```shell
gh label create release:major --color B60205 --description "Release a new major version on merge"
gh label create release:minor --color FBCA04 --description "Release a new minor version on merge"
gh label create release:patch --color 0E8A16 --description "Release a new patch version on merge"
```

## 2. Tag the latest existing release

The version is computed from `vX.Y.Z` tags. If the repository has none, tag the commit of the latest
version already published to `maven-releases` (Gradle) or `npm-release` (Node.js):

```shell
git tag v2.3.0 <sha>
git push origin v2.3.0
```

Without a tag, the workflow starts from `initial-version` (default `0.0.0`) and shows a warning.

## 3. Configure the build

### Gradle: select the Nexus repository from the version

`build.gradle.kts` must publish snapshots and releases to different repositories, based on the version
suffix, and read credentials from the environment:

```kotlin
publishing {
    repositories {
        maven {
            val repo = if (version.toString().endsWith("SNAPSHOT")) "maven-snapshots-v2" else "maven-releases"
            url = uri("https://nexus.common-services.vydev.io/repository/$repo/")
            credentials {
                username = System.getenv("NEXUS_USERNAME")
                password = System.getenv("NEXUS_PASSWORD")
            }
        }
    }
}
```

### Gradle: set a local version

The workflow always passes `-Pversion=<version>`. For local builds, set a version that can never be
mistaken for a real release in `gradle.properties`:

```properties
version=0.0.0-LOCAL-SNAPSHOT
```

### Node.js: prepare `package.json`

- The workflow sets `version` for each run, before the build, so the committed value doesn't matter.
  Use `0.0.0`.
- Remove `"private": true`, or npm refuses to publish.
- Publish only the build output, e.g. `"files": ["dist"]`, and point `main`/`exports`/`types` at it.
- `publishConfig.registry` is not needed. If you keep it, it must be
  `https://nexus.common-services.vydev.io/repository/npm-release/`.
- A scoped package publishes to `registry-url` even if `.npmrc` maps its scope (`@scope:registry`) to
  another registry for installs.
- In a monorepo, give each published package its own `tag-prefix`. Don't depend on a separately
  published sibling through `workspace:`.

## 4. Add the workflow

Add the example caller from the workflow docs ([Gradle](../workflows/publish-library.gradle.md#example),
[Node.js](../workflows/publish-library.node.md#example)). It runs the tests first and only publishes if
they pass. Remove any old publish workflow so the
library isn't published twice.

## Releasing

| You want | Do |
|---|---|
| Breaking change release | Add `release:major` to the PR, then merge |
| New feature release | Add `release:minor`, then merge |
| Bug fix release | Add `release:patch`, then merge |
| No release, just a snapshot | Merge without a release label |
| Test a PR from another project | Gradle: depend on `<next>-PR<number>-SNAPSHOT`. Node.js: install `<package>@pr-<number>`. Both are shown in the PR run's job summary |

The old manual process (commit to remove `-SNAPSHOT` or bump `package.json`, publish, commit the next
version) is no longer needed.
