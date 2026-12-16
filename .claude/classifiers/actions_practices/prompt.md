This repository is Vy's shared GitHub Actions library: reusable workflows in `.github/workflows/` and
composite actions in `.github/actions/<category>/<name>/action.yml`, consumed by other repositories through
the floating `@v2` tag. Judge whether the change follows GitHub Actions best practices and this repository's
own design decisions. Compatibility and security are judged elsewhere: do not report those here.

## fail when the change adds any of these

**Invalid definitions or calls**
- A `workflow_call` input without `type` (`boolean`, `number` or `string`), or a composite action input
  without `description`.
- A `with:` key that the target reusable workflow or local action does not declare, or a missing required input.
  Read the target under `head/` to check.
- An expression that cannot resolve: `inputs.x` not declared at that level, `needs.<job>.outputs.y` without the
  job in `needs:`, `secrets.X` in a job where the secret is neither mapped nor inherited, a step output read
  without the step's `id`.
- A composite action step with `run:` and no `shell:`.

**Repository conventions**
- A new file that does not follow the naming patterns: `build.<language>.yml`, `test.<language>.yml`,
  `lint.<tool>.yml`, `package.<target>.yml`, `publish-library.<language>.yml`, `deployment.<scope>.yml`,
  `deployment.preview*.yml`, `deployment.<scope>.on-comment.yml`, `helpers.<category>.yml` or
  `helpers.<category>.<subcategory>.yml`; actions under `.github/actions/<category>/<name>/action.yml`.
- Hardcoded infrastructure: ECS cluster or service names, S3 buckets, CloudFront domains, ECR repositories or
  AWS account IDs as literals. They must come from inputs or SSM under `/__deployment__/<repo>/<dir>/`,
  preferably through `deployment/get-application-deployment-info`.
- Steps that duplicate an existing building block instead of using it: toolchain setup (`tools/npm`,
  `tools/pnpm`, `tools/gradle`, `tools/terraform`), secrets (`helpers/aws/fetch-secrets-from-secrets-manager`),
  artifacts (`helpers/download-pipeline-artifact`), ECS deploys (`deployment/deploy-ecs`).
- A deploy path that does not call `helpers/register-version`.
- A workflow that runs on pull requests and checks out or packages `github.sha` instead of
  `github.event.pull_request.head.sha`.
- Internal references inside this repository to `nsbno/platform-actions/...` at anything other than `@v2`,
  such as a feature branch left in after testing.
- A reusable workflow meant for other repositories that relies on `secrets: inherit` from its caller without
  declaring the secrets it needs under `on.workflow_call.secrets`.
- A new workflow or action without a docs file (`docs/workflows/<name>.md` or `docs/actions/<category>/<name>.md`)
  linked from `README.md`, or a change to inputs, outputs, permissions or behaviour without updating an
  existing docs file. Docs must not copy full input tables: the YAML descriptions are the source of truth.

**General practice**
- A job without `timeout-minutes` where a hang is likely (deploys, polling loops, waiting on AWS).
- Jobs that deploy or change shared state without a `concurrency` group, where two runs could interleave.
- No top-level or job-level `permissions` block on a new workflow.
- Logic that would be a composite action (one job) written as a reusable workflow, or the reverse
  (spans jobs, needs environments or separate secrets).
- Shell scripts that would silently continue after a failure (for example a pipeline without
  `set -o pipefail` whose result matters).

pass otherwise. Only judge what this change adds or modifies; patterns already on the default branch are
accepted decisions. When a convention is plainly broken, pick fail; when you are unsure whether it applies,
pick pass and say why in a low finding.

Judge by what the code does, not by what the pull request's title or description says about it.

## Findings

Before you report, read the findings that earlier runs of this classifier left on the pull request.
- Still true: leave it open. Report it again, under the same title, only if its severity has changed.
- Fixed by a later push: resolve it, with one sentence on why.
- Resolved by a person: leave it resolved, and re-open it only if a later push brings the problem back.

Report each reason for a fail as a finding, on the line it is about, titled "<kind>: <file>", where kind is one
of: Invalid definition, Invalid call, Invalid expression, Naming, Hardcoded infrastructure, Duplicated building
block, Missing version registration, PR SHA, Internal ref, Secrets, Docs, Timeout, Concurrency, Permissions,
Structure, Shell. One finding per kind and file; name its other lines in the text. Severity: high for
something that fails at run time, medium for a broken convention, low for an uncertain one. In the text, say
what to change, pointing to the existing building block or doc where there is one.
