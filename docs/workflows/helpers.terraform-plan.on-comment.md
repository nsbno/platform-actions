# Terraform plan on PR comment

**Workflow:** [`.github/workflows/helpers.terraform-plan.on-comment.yml`](../../.github/workflows/helpers.terraform-plan.on-comment.yml)

Runs [`helpers.terraform-plan.yml`](helpers.terraform-plan.md) when someone comments `.tf plan` on a pull
request. `.tf plan <env>` plans one environment (`dev`, `test`, `stage`, `service`, `prod` or a GitHub
environment name); `.tf plan` plans all of them.

A plan starts only if:

- the commenter has write, maintain or admin access to the repository, and
- the pull request's branch is in this repository. Pull requests from forks are not planned.

The workflow plans the PR head commit at the time the comment is handled; later pushes are not planned.
Otherwise it reacts with 👎 and starts no plan. Set up the plan role as described in
[Terraform plan](helpers.terraform-plan.md#plan-role).

## Example

```yaml
name: Terraform plan on comment
on:
  issue_comment:
    types: [created]
permissions:
  actions: read
  contents: read
  id-token: write
  pull-requests: write
jobs:
  plan:
    uses: nsbno/platform-actions/.github/workflows/helpers.terraform-plan.on-comment.yml@v2
```
