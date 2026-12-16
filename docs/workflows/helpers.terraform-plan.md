# Terraform plan

**Workflow:** [`.github/workflows/helpers.terraform-plan.yml`](../../.github/workflows/helpers.terraform-plan.yml)

Runs `terraform plan` for a pull request in every GitHub environment that has a Terraform directory (or
only `environment`, if set), and posts the plans as one PR comment. To start it with a `.tf plan` comment,
use [`helpers.terraform-plan.on-comment.yml`](helpers.terraform-plan.on-comment.md).

## Example

```yaml
name: Terraform plan
on:
  pull_request:
permissions:
  actions: read
  contents: read
  id-token: write
  pull-requests: write
jobs:
  plan:
    uses: nsbno/platform-actions/.github/workflows/helpers.terraform-plan.yml@v2
```

## Plan role

A plan runs code that is not merged yet: `terraform init` and `terraform plan` run the providers, modules
and data sources the PR chooses. So the plan job never uses `AWS_DEPLOYMENT_ROLE_NAME`. It assumes the role
named by the `AWS_PLAN_ROLE_NAME` variable, set on each GitHub environment, and fails if that variable is
missing or names the deployment role.

The plan role must not be able to change anything:

- Read access to what Terraform refreshes, for example the AWS managed `ReadOnlyAccess` policy, and read
  access to the state bucket (and its KMS key). Plans run with `-lock=false`, so no lock permissions are
  needed; the concurrency group keeps plans and deployments of the same environment apart.
- `execute-api:Invoke` on the version handler API, which the Terraform action calls to register the SHA.
- No write access to infrastructure, state, ECR, S3 artifacts or secrets.

The plan job runs in the same GitHub environment as deployments, so by default its OIDC token has the same
subject (`repo:<org>/<repo>:environment:<name>`). Code in the PR can request that token itself, so make
sure the deployment role does not trust it: customise the repository's OIDC subject to include
`job_workflow_ref`, and let the deployment role trust only the deployment workflows and the plan role
only `helpers.terraform-plan.yml`.

## Concurrency

Plan jobs share the `<working-directory>-<environment>-terraform` group with Terraform deployments, so they
never run at the same time. Plans always queue with `queue: max` (the `concurrency-queue` input no longer
has any effect), so a plan never replaces a queued deployment, and a plan job stops after 60 minutes.
