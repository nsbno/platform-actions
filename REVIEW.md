# Review guidance

This repository is a shared GitHub Actions library consumed through the floating `@v2` tag. Every merge to
`main` reaches all consumers on their next run.

When reviewing, apply `.github/copilot-instructions.md` and
`.github/instructions/github-actions-review.instructions.md`, and validate workflow and action changes as
`.opencode/skills/validate-github-actions/references/workflow.md` describes.

Focus, in order:

1. **Backward compatibility.** New required inputs without defaults, removed or renamed inputs, outputs,
   secrets or files, and changed defaults break `@v2` consumers.
2. **Correct inputs.** Every `with:` key must be declared by the target; extra inputs to a reusable workflow
   fail at queue time.
3. **Security.** Report only concrete exploit paths: script injection, untrusted checkout under
   `pull_request_target`, new third-party actions not pinned to a commit SHA (official `actions/`, `github/`,
   `aws-actions/` and `docker/` may use tags; `nsbno/...@v2` is intended), leaked secrets, excess permissions.
4. **No hardcoded infrastructure**, reuse of `helpers/` and `tools/` actions, and PR head SHA in PR contexts.
5. **Docs** updated in `docs/` for changed inputs, outputs, permissions or behaviour.

Do not report patterns that already exist on `main` and that the change does not touch.
