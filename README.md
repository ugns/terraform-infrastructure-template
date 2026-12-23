# Terraform infrastructure template

Provider-independent Terraform IaC repository baseline. Validation runs immediately. Plan and apply are disabled until the repository variable TERRAFORM_ENABLED is set to true.

## Initialize

Choose providers and a persistent backend, configure credentials and commit the generated provider lockfile (including runner platform checksums). Configure terraform-plan and terraform-deploy environments, restrict deployment to main, and require human reviewers where supported. Set TERRAFORM_PLAN_ARTIFACT_PASSWORD for public repositories. Enable TERRAFORM_ENABLED only after configuration. Dispatch plan, review its summary, then dispatch apply with the exact run ID and attempt. Never enable deployment against ephemeral local state.

## Authentication

Default workflows use reusable workflows without provider authentication. Copy the AWS OIDC examples over the default plan/apply workflows for centralized AWS authentication; configure the terraform-state and terraform-workload profiles and organization role variables. The GitHub App examples show caller-owned authentication and optional AWS state access. They require a consumer-owned token helper (see ugns/github-infrastructure) that exports GITHUB_TOKEN securely and supports token revocation. Adapt permissions and backend configuration to the consumer. Examples are inactive outside .github/workflows.

Auxiliary generated files and specialized orchestration are consumer-owned exceptions. Keep dependencies pinned and Renovate updates reviewed; no automatic merging.

Staging note: reusable workflow references must be updated to the released commit before this template is merged.
