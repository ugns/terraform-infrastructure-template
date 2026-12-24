# Terraform infrastructure template

Provider-independent Terraform IaC repository baseline. Validation runs immediately. Plan and apply are disabled until the repository variable TERRAFORM_ENABLED is set to true.

## Initialize

Choose providers and a persistent backend, configure credentials and commit the generated provider lockfile (including runner platform checksums). Configure the terraform-deploy environment, restrict deployment to main, and require human reviewers where supported. Set TERRAFORM_PLAN_ARTIFACT_PASSWORD for public repositories. Enable TERRAFORM_ENABLED only after configuration. Dispatch plan, review its summary, then dispatch apply with the exact run ID and attempt. Never enable deployment against ephemeral local state.

## Authentication

Default workflows use reusable workflows without provider authentication. Copy the AWS OIDC examples over the default plan/apply workflows for centralized AWS authentication; configure the terraform-state and terraform-workload profiles and organization role variables. The GitHub App examples show caller-owned authentication and optional AWS state access. They require a consumer-owned token helper (see ugns/github-infrastructure) that masks the token and writes a token output to GITHUB_OUTPUT; the examples scope GITHUB_TOKEN to the composite and revocation steps. Adapt the helper permission profile to the consumer; do not blindly copy governance write permissions. Remove the optional AWS authentication step and backend-key input for other backends. Plan has no GitHub environment binding; its environment input identifies the apply target. Examples are inactive outside .github/workflows.

For AWS workloads, declare a configurable provider profile in `terraform/variables.tf`:

```hcl
variable "aws_profile" {
  description = "AWS workload profile"
  type        = string
  default     = "terraform-workload"
}
```

Set `profile = var.aws_profile` in each AWS workload provider configuration. CI uses the default profile; local administrators can set `TF_VAR_aws_profile` to their account-specific AWS profile. Keep the backend profile independent (`terraform-state` for centralized AWS state).

Auxiliary generated files and specialized orchestration are consumer-owned exceptions. Keep dependencies pinned and Renovate updates reviewed; no automatic merging.

Reusable workflows and composite actions are pinned to v0.2.0.
