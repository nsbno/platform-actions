This repository is Vy's shared GitHub Actions library. Dozens of other repositories call its reusable
workflows (`.github/workflows/*.yml`, `on: workflow_call`) and composite actions
(`.github/actions/<category>/<name>/action.yml`) through the floating `@v2` tag. Every merge to the
default branch is re-released on `@v2`, so consumers get it on their next run without opting in.
Consumers cannot be audited from here. A breaking change breaks CI/CD across the organisation.

Judge two things.

## result: pass or fail

fail when the change can break or silently change an existing caller. That includes:
- adding an input with `required: true` and no `default` to an existing workflow or action;
- removing or renaming an input, output, secret, job or workflow/action file, or changing an input's `type`;
- changing an input's `default`, or the meaning of an existing input or output, in a non-additive way;
- passing an input to a reusable workflow that the target does not declare (a hard error at queue time),
  or not passing one that the target requires;
- requiring new `permissions`, new `secrets`, a new GitHub Environment, or new SSM parameters under
  `/__deployment__/<repo>/<dir>/` that existing consumers do not already have;
- changing which commit is built or deployed (for example `github.sha` in place of
  `github.event.pull_request.head.sha` in a workflow that runs on pull requests);
- changing the order, names or outputs of steps or jobs that callers read (`needs.<job>.outputs`, step outputs);
- a third-party action or tool upgrade whose release notes list a breaking change that affects how this
  repository uses it: removed or renamed inputs and outputs we pass or read, a new default we rely on,
  a new minimum runner or Node version, changed authentication behaviour.

fail also when the change adds a new interface (input, output, workflow, action) that is not robust:
an input whose name, type or default will obviously need a breaking change later, behaviour that silently
does nothing on invalid input, or logic duplicated from an existing `helpers/` or `tools/` action
instead of reusing it.

pass otherwise: optional inputs with sensible defaults, new optional outputs, new workflows or actions,
internal refactors that keep every input, output and behaviour.

When you cannot tell whether a caller breaks, pick fail.

To find callers inside this repository, search `head/.github/` for `uses:` lines that name the changed
workflow or action. Compare against `default/` to see what existed before. Judge by what the code does,
not by what the pull request's title or description says about it.

## upgrade: routine or other

routine only when every change in the diff is a version bump of a third-party tool, with nothing else
changed beyond comments and the matching documentation:
- a `uses:` reference outside `nsbno/` moved to a newer minor or patch version, or to the commit SHA of one;
- a `uses:` reference to an official action, owned by `actions/`, `github/`, `aws-actions/` or `docker/`,
  moved to a new major version, but only when you have checked each breaking change in its release notes
  and none affects this repository's use of it;
- a pinned package version (for example in `requirements.txt`) moved to a newer minor or patch version.

other for everything else: any change to inputs, outputs, steps, scripts or logic; a new action or package;
a major upgrade of a tool that is not an official action; a downgrade; a change to a tool version that
consumers get by default (for example a default Terraform, Node or Gradle version input); and every case
where you are unsure. In doubt, pick other.

## Findings

Before you report, read the findings that earlier runs of this classifier left on the pull request.
- Still true: leave it open. Report it again, under the same title, only if its severity has changed.
- Fixed by a later push: resolve it, with one sentence on why.
- Resolved by a person: leave it resolved, and re-open it only if a later push brings the problem back.

Then report each reason for a fail as a finding, on the line it is about. Title it
"Breaking: <input, output or file name>" for a breaking change and "Design: <input, output or file name>"
for a new interface that is not robust, with one finding per name and kind. Severity: high when an existing
caller breaks or deploys the wrong thing, medium when behaviour changes for existing callers without breaking
them, low for a design concern in a new interface. In the text, say which callers are affected and what would
make the change compatible (for example a default value, an alias for the old input, or a new major version).
