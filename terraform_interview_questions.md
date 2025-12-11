# 101 Terraform Interview Questions

## Top 20 Must-Know (Quick Cram)

- State and backends (locking, encryption): [Q1](#q1)–[Q3](#q3), [Q26](#q26)–[Q27](#q27)
- Providers, resources vs data sources: [Q4](#q4)–[Q5](#q5)
- Modules and outputs: [Q6](#q6), [Q18](#q18)
- for_each vs count: [Q7](#q7)
- Workspaces vs separate stacks: [Q8](#q8), [Q21](#q21)–[Q22](#q22)
- Importing existing infra: [Q9](#q9), [Q25](#q25)
- Secrets and sensitive handling: [Q10](#q10), [Q46](#q46)–[Q47](#q47)
- CI/CD pipeline and approvals: [Q11](#q11), [Q51](#q51)
- Policy as code (Sentinel/OPA): [Q12](#q12), [Q48](#q48)
- Lifecycle meta-args: [Q13](#q13), [Q69](#q69)–[Q70](#q70)
- Multi-account/multi-region patterns: [Q14](#q14), [Q42](#q42), [Q61](#q61)–[Q62](#q62)
- Drift detection and remediation: [Q15](#q15), [Q30](#q30), [Q52](#q52)
- Version pinning (Terraform and providers): [Q31](#q31)–[Q32](#q32)
- Safe upgrades and versioning practices: [Q33](#q33)–[Q35](#q35)
- Terragrunt for DRY orchestration: [Q88](#q88)
- Kubernetes and Helm providers (infra vs app): [Q63](#q63)
- VPC/networking via modules: [Q65](#q65)
- IAM policy best practices: [Q66](#q66)
- Cost control and FinOps (Infracost): [Q60](#q60)
- OpenTofu and licensing changes: [Q36](#q36), [Q98](#q98)–[Q99](#q99)


1) Question: What is state and why is it critical?
	Answer: State maps config to real resources, enabling accurate plans and dependency tracking. It must be centralized, locked, encrypted, and backed up.
	Example: S3 backend with DynamoDB lock prevents concurrent writes and protects secrets in state.
2) Question: Why not store state in Git?
	Answer: State can contain secrets and ephemeral IDs; Git has no locking, causing race conditions and corruption risks. Use remote backends with locks and encryption.
3) Question: What is a backend and common choices?
	Answer: A backend stores and locks state remotely. Common: AWS S3 + DynamoDB, GCS + locking, AzureRM, or Terraform Cloud/Enterprise remote.
	Example: S3 bucket (SSE enabled) + DynamoDB lock table.
4) Question: What are providers?
	Answer: Plug-ins that implement CRUD against service APIs (AWS, Azure, GCP, Kubernetes, Vault, etc.). Pin versions and configure auth per environment.
5) Question: Resource vs data source difference?
	Answer: Resources create/manage objects; data sources read existing information. Use data sources for lookups (e.g., AMI IDs) without side effects.
6) Question: What are modules and why use them?
	Answer: Reusable building blocks with inputs/outputs that enforce standards and DRY. Version modules, include examples, and publish to a registry for reuse.
7) Question: for_each vs count?
	Answer: for_each uses stable keys for maps/sets (predictable addressing); count uses numeric indexes for identical instances. Prefer for_each for lifecycle-safe replacements.
	Example: for_each on a map of subnet definitions instead of count.
8) Question: Workspaces—what and when?
	Answer: Named state instances for the same config (e.g., dev/stage). Good for small variants; for strong isolation, use separate stacks/projects and permissions.
9) Question: How to import existing infra?
	Answer: Use terraform import to map remote to a resource address, then author config to match. Tools like Terraformer can generate starter code; always verify and refactor.
10) Question: How to manage secrets?
	Answer: Mark variables/outputs as sensitive, prefer Vault/cloud secret managers, avoid printing secrets in logs, and ensure backend encryption (SSE/CMEK). Never hardcode.
11) Question: Typical CI/CD pipeline?
	Answer: fmt → init → validate → tflint/Checkov/Trivy → plan (artifact) → approval → apply. Add drift checks and post-apply smoke tests; gate applies via PRs.
12) Question: How to enforce policies?
	Answer: Sentinel in TFC, or OPA/Conftest with CI run tasks to block non-compliant plans (e.g., unencrypted buckets, oversized instances, missing tags).
13) Question: Lifecycle meta-args?
	Answer: create_before_destroy to minimize downtime, prevent_destroy to protect critical resources, ignore_changes to suppress churn from ephemeral fields.
	Example: create_before_destroy for ASG launch template rotations.
14) Question: How to handle multi-account/multi-region?
	Answer: Use provider aliases and assume-role profiles; structure modules per region/account; loop over regions cautiously and isolate state per account.
15) Question: How to detect and handle drift?
	Answer: Schedule speculative plans in CI/TFC, alert on changes, reconcile via import/state mv, and document break-glass edits. Aim for frequent, small, reviewed applies.

## Core Concepts and HCL Basics
16) Question: What is Terraform in IaC?
	Answer: Declarative desired state orchestration using providers to manage infra lifecycle consistently.
17) Question: How do you declare variables?
	Answer: Use variable blocks with type/description/default; provide values via tfvars, env vars, or CLI -var.
18) Question: How do you pass outputs between modules?
	Answer: Child modules expose outputs consumed by the parent; across stacks use remote state data sources.
19) Question: What are locals and why use them?
	Answer: Computed values that simplify expressions, reduce repetition, and centralize transformations.
20) Question: Dynamic blocks—what’s the use case?
	Answer: Programmatically generate nested blocks when schemas require repeated substructures.
21) Question: How do conditionals work in HCL?
	Answer: Ternary condition ? a : b; combine with null to omit optional values.
22) Question: What are common HCL functions?
	Answer: merge, concat, regex, jsonencode, yamldecode, flatten, distinct.
23) Question: How do you reference other resources?
	Answer: resource.type.name.attribute; qualify with module paths for nested modules.
24) Question: What do fmt and validate do?
	Answer: fmt standardizes formatting; validate checks configuration structure before plan.
25) Question: Recommended file layout?
	Answer: main.tf, variables.tf, outputs.tf, providers.tf; modules/ for reuse and examples.

## State, Backends, and Workspaces
26) Question: How do you implement state locking?
	Answer: Use backend-native locks (e.g., DynamoDB for S3). Prevents concurrent writes and corruption.
27) Question: How do you ensure state encryption?
	Answer: Enable SSE/CMEK in cloud backends; Terraform Cloud encrypts state by default.
28) Question: How to inspect/move/remove state items?
	Answer: terraform state list/show; terraform state mv to rename; terraform state rm to remove orphaned entries.
29) Question: What happens on apply failures/tainted resources?
	Answer: Failed resources may be tainted, prompting replacement on next apply unless resolved.
30) Question: How do you detect drift at scale?
	Answer: Schedule speculative plans in CI/TFC and alert on unexpected changes.

## Language and Versioning
31) Question: How do you pin provider versions?
	Answer: Use required_providers in the terraform block with version constraints.
32) Question: How do you pin Terraform CLI version?
	Answer: Set required_version in the terraform block.
33) Question: How do modules handle versioning?
	Answer: Constrain module versions in source; follow semver and changelogs.
34) Question: How do you upgrade providers/modules safely?
	Answer: terraform init -upgrade, review breaking changes, and test in non-prod first.
35) Question: What’s notable in Terraform 1.x?
	Answer: Stable language, richer functions, improved CLI, better ecosystem maturity.
36) Question: What is OpenTofu?
	Answer: Community fork of Terraform with similar CLI; open governance and compatibility focus.
37) Question: What is CDK for Terraform (CDKTF)?
	Answer: Use TypeScript/Python/etc to synthesize Terraform configs programmatically.

## Patterns and Design
38) Question: How do you structure multi-environment projects?
	Answer: Separate stacks per environment with shared modules; drive variants via tfvars or Terragrunt.
39) Question: How do you share values across stacks?
	Answer: Use remote state data sources, TFC workspace outputs, or service discovery.
40) Question: How to avoid duplicate security group rules?
	Answer: A reusable module with for_each and structured inputs; use dynamic blocks for nested rules.
41) Question: How do you model explicit dependencies?
	Answer: depends_on for non-reference ordering; otherwise rely on implicit references.
42) Question: How do you bootstrap multi-account setups?
	Answer: Landing zone modules, provider aliases, assume-role patterns, and per-account state isolation.
43) Question: When should you use provisioners?
	Answer: Rarely. Prefer cloud-init/user data. Use null_resource only when unavoidable.
44) Question: How do you pass files/content?
	Answer: file() for raw file, templatefile() for templating, base64encode for binary/user data.
45) Question: How do you build and reference artifacts (e.g., Lambda zips)?
	Answer: data.archive_file during apply or pre-build in CI and reference the artifact path.

## Security and Secrets
46) Question: How do you handle secrets?
	Answer: Use sensitive variables/outputs, secret managers (Vault/cloud), and backend encryption; avoid exposing secrets in logs.
47) Question: What does sensitive=true actually do?
	Answer: Masks values in CLI/UI but they still exist in state; rely on backend encryption and strict access controls.
48) Question: How do you enforce security/compliance policies?
	Answer: Sentinel (TFC) or OPA/Conftest with CI and run tasks to block non-compliant plans.
49) Question: Which static analysis tools are common?
	Answer: tflint for linting, Trivy/tfsec and Checkov for security/compliance checks.

## Testing and CI/CD
50) Question: How do you test Terraform?
	Answer: Terratest (Go), kitchen-terraform, and post-apply smoke tests; always run validate/plan in CI.
51) Question: How do you implement plan approvals?
	Answer: TFC manual gates or CI approvals before apply, with plan artifacts attached to PRs.
52) Question: How do you detect drift continuously?
	Answer: Scheduled speculative plans compare against last apply; notify on unexpected changes.
53) Question: How do you generate docs?
	Answer: Use terraform-docs for modules to auto-generate inputs/outputs/usage.

## Performance and Scale
54) Question: How do you speed up large applies?
	Answer: Split stacks, reduce unnecessary dependencies, and tune parallelism.
55) Question: How do you control parallelism?
	Answer: Use -parallelism=N to limit concurrent operations for stability.
56) Question: How do you avoid API throttling?
	Answer: Backoff/retries, batching operations, and respecting provider rate limits.

## Collaboration and Governance
57) Question: How do you avoid state conflicts?
	Answer: Remote backends with locking, isolated workspaces/stacks, and PR-based workflows.
58) Question: How do you track who changed infra?
	Answer: VCS commit history, TFC run logs, and cloud audit trails (CloudTrail/Azure Activity/GCP Audit).
59) Question: How do you enforce naming/tagging standards?
	Answer: Module-required inputs, policy checks (OPA/Sentinel), and pre-commit hooks.
60) Question: How do you control costs?
	Answer: Budgets, policy checks on instance types/sizes, and tag-based reporting/alerts.

## Providers and Cloud-Specific
61) Question: How do you authenticate providers locally?
	Answer: Env vars, profiles, and CLI auth flows; never hardcode secrets in configs.
62) Question: How do you assume roles in AWS?
	Answer: Configure provider assume_role or use profiles; leverage STS with session names.
63) Question: How do you manage Kubernetes with Terraform?
	Answer: Use kubernetes provider for infra-level objects; avoid heavy application lifecycle operations.
64) Question: How do you manage DNS/certificates?
	Answer: Use cloud DNS providers and acme providers; validate via data sources.
65) Question: How do you handle VPC/networking?
	Answer: Adopt official/community VPC modules with structured inputs for subnets and routing.
66) Question: How do you attach IAM policies safely?
	Answer: Use jsonencode for inline policies, prefer managed policies, and apply least privilege.

## Advanced Topics
67) Question: What is resource addressing?
	Answer: The unique path (module.module.resource) identifying resources in state; used for imports and mv/rm.
68) Question: What is replace_triggered_by?
	Answer: Meta-arg that forces replacement when specific attributes change.
69) Question: What is the lifecycle meta-argument?
	Answer: Controls create_before_destroy, prevent_destroy, and ignore_changes behaviors.
70) Question: How do you handle ephemeral attribute churn?
	Answer: Use ignore_changes on volatile fields to avoid unnecessary replacements.
71) Question: How do you manage ordering with data sources?
	Answer: Add depends_on to data sources when evaluation order matters.
72) Question: How do you use external data?
	Answer: external data source or local-exec; prefer deterministic and versioned inputs.
73) Question: How do you serialize complex objects?
	Answer: Use jsonencode/yamldecode (and toset/tomap) to pass structured data safely.

## Troubleshooting
74) Question: How do you debug plans?
	Answer: terraform show -json, TF_LOG for detailed logs, and terraform graph for dependency visualization.
75) Question: Provider not found—what to check?
	Answer: required_providers, network connectivity, and run terraform init.
76) Question: “Provider configuration not present”—why?
	Answer: Missing aliased provider in child module; pass providers map explicitly.
77) Question: How do you resolve dependency cycles?
	Answer: Break references, use data sources, and restructure module boundaries.
78) Question: How do you recover from a bad state?
	Answer: state rm/mv, import resources, targeted apply, and restore from backend backups as needed.

## Commands and CLI
79) Question: What does init do?
	Answer: Downloads providers/modules and configures the backend.
80) Question: What does plan do?
	Answer: Produces an execution plan showing intended changes without applying.
81) Question: What does apply do?
	Answer: Executes the plan; can be run with -auto-approve for non-interactive runs.
82) Question: What does destroy do?
	Answer: Removes all managed resources in the current state.
83) Question: What’s refresh behavior today?
	Answer: Standalone refresh is deprecated; refresh occurs during plan/apply.
84) Question: What do fmt and validate do?
	Answer: fmt formats code; validate checks config correctness before plan.
85) Question: How do you target specific resources?
	Answer: Use -target during plan/apply sparingly for break-glass scenarios.
86) Question: How to run non-interactively?
	Answer: -auto-approve and provide inputs via env vars or tfvars.
87) Question: How do you view dependency graphs?
	Answer: terraform graph piped to dot to render visualization.

## Ecosystem and Alternatives
88) Question: What is Terragrunt?
	Answer: Wrapper offering DRY, dependency wiring, remote state patterns, and hierarchical configs.
89) Question: Packer vs Terraform?
	Answer: Packer builds machine images; Terraform provisions infrastructure using those images.
90) Question: How do pre-commit hooks help?
	Answer: Enforce fmt, validate, lint/security on each commit to keep quality consistent.
91) Question: How do you publish modules?
	Answer: Semantic versioning, good docs/examples, registry metadata, and tests.
92) Question: What is a registry source address?
	Answer: namespace/name/provider with version constraints.

## Cost, Compliance, and Ops
93) Question: How do you restrict instance types?
	Answer: Policies (OPA/Sentinel), CI checks, and module validation rules.
94) Question: How do you ensure encryption?
	Answer: Backend SSE/CMEK, encrypted volumes/buckets, and KMS/CMEK usage in resources.
95) Question: How to ensure tagging consistency?
	Answer: Module-required tag maps and policy checks; fail CI if tags are missing.
96) Question: What’s your rollback strategy?
	Answer: Re-apply previous config versions, maintain state backups, and plan before changes.
97) Question: How to handle break-glass changes?
	Answer: Document manual edits, reconcile via import/plan, review, and restore desired state.

## New and Noteworthy (2024–2025)
98) Question: What’s the impact of licensing changes?
	Answer: Emergence of OpenTofu; teams reassess tooling alignment and ecosystem support.
99) Question: How does OpenTofu differ today?
	Answer: Community-led with similar CLI; verify provider compatibility for workloads.
100) Question: What are Terraform Cloud run tasks?
	Answer: Pre/post run integrations to enforce checks (security/tests/compliance) around runs.
101) Question: How do you approach multi-tenant orgs?
	Answer: Workspace-per-service, scoped teams/policies, VCS integration, variable sets, and remote state sharing.

---

## Snippets Appendix (Quick Reference)

1) Backend (S3 + DynamoDB locking)

```hcl
terraform {
	backend "s3" {
		bucket         = "my-tf-state-bucket"
		key            = "envs/prod/terraform.tfstate"
		region         = "us-east-1"
		dynamodb_table = "tf-state-locks"
		encrypt        = true
	}
}
```

2) Required providers and Terraform version pins

```hcl
terraform {
	required_version = ">= 1.5.0"
	required_providers {
		aws = {
			source  = "hashicorp/aws"
			version = "~> 5.0"
		}
	}
}
```

3) Provider alias and assume_role (multi-account)

```hcl
provider "aws" {
	region = "us-east-1"
}

provider "aws" {
	alias  = "prod"
	region = "us-east-1"
	assume_role {
		role_arn     = "arn:aws:iam::123456789012:role/TerraformRole"
		session_name = "tf-session"
	}
}
```

4) for_each over structured input (security group rules)

```hcl
variable "rules" {
	type = map(object({
		port = number
		cidr = string
	}))
}

resource "aws_security_group_rule" "ingress" {
	for_each = var.rules
	type              = "ingress"
	from_port         = each.value.port
	to_port           = each.value.port
	protocol          = "tcp"
	cidr_blocks       = [each.value.cidr]
	security_group_id = aws_security_group.app.id
}
```

5) Dynamic block example

```hcl
resource "aws_security_group" "app" {
	name = "app-sg"

	dynamic "ingress" {
		for_each = var.ingress_list
		content {
			from_port   = ingress.value.port
			to_port     = ingress.value.port
			protocol    = "tcp"
			cidr_blocks = ingress.value.cidrs
		}
	}
}
```

6) Lifecycle meta-arguments

```hcl
resource "aws_launch_template" "app" {
	name = "app-lt"

	lifecycle {
		create_before_destroy = true
		ignore_changes        = [user_data]
	}
}
```

7) terraform_remote_state (cross-stack outputs)

```hcl
data "terraform_remote_state" "network" {
	backend = "s3"
	config = {
		bucket = "my-tf-state-bucket"
		key    = "envs/prod/network.tfstate"
		region = "us-east-1"
	}
}

output "vpc_id" {
	value = data.terraform_remote_state.network.outputs.vpc_id
}
```

8) Default tags and sensitive variable

```hcl
provider "aws" {
	region      = var.region
	default_tags {
		tags = {
			Env     = var.env
			Project = "my-app"
		}
	}
}

variable "db_password" {
	type      = string
	sensitive = true
}
```
