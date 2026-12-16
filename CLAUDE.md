# Vy Platform Actions

Shared GitHub Actions library for Vy: reusable workflows (`.github/workflows/`, `on: workflow_call`) and
composite actions (`.github/actions/<category>/<name>/action.yml`). Other repositories consume them through
the floating `@v2` tag, and every merge to `main` is re-released on `@v2`. See `README.md`.

## Non-negotiables

- **No breaking changes on `@v2`.** Never add a required input without a default, remove or rename an input,
  output, secret or file, or change an existing input's default or meaning. New inputs are optional with a
  sensible default. Callers in other repositories cannot be audited from here.
- **Design new interfaces to last.** Inputs, outputs and workflows we add become part of `@v2`; get names,
  types and defaults right the first time so they never need a breaking change.
- **Pin third-party actions to a full commit SHA** with a version comment (`@<sha> # v1.2.3`). Official
  actions (`actions/`, `github/`, `aws-actions/`, `docker/`) may use version tags; internal references use
  `nsbno/platform-actions/...@v2`.
- **No hardcoded infrastructure.** Cluster, service, bucket and domain names come from inputs or SSM under
  `/__deployment__/<repo>/<dir>/` (use `deployment/get-application-deployment-info`).
- **PR head SHA.** In pull request contexts use `github.event.pull_request.head.sha`, not `github.sha`.
- **No script injection.** Pass event values through `env:`, never inline `${{ github.event.* }}` in `run:`.

## Conventions

- Naming, structure, design patterns and security rules: `.github/copilot-instructions.md` and
  `.github/instructions/github-actions-review.instructions.md`.
- Reuse existing building blocks in `.github/actions/helpers/` and `.github/actions/tools/` instead of
  duplicating steps.
- Docs: one file per workflow (`docs/workflows/<name>.md`) or action (`docs/actions/<category>/<name>.md`),
  linked from `README.md`. Update it in the same PR as any input, output, permission or behaviour change.
  Don't copy input tables; the YAML descriptions are the source of truth.

## Validating changes

Before finishing a change to `.github/workflows/` or `.github/actions/`, follow
`.opencode/skills/validate-github-actions/references/workflow.md`: check input definitions, every `with:`
against its target, expressions, internal callers (`grep -r "uses:.*<name>" .github/`), security and docs.

## Pull request review

Pull requests are gated by Claude Approvals (`.claude/approvals.yml`) with three repository classifiers in
`.claude/classifiers/`: `compatibility`, `security` and `actions_practices`. Code Review guidance is in
`REVIEW.md`.
