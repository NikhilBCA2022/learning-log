# Day 21 — Terraform State Management, Workspaces & Cost Visibility

## Overview

Day 21 focused on understanding Terraform state refresh, infrastructure drift, workspaces, environment isolation, and estimating infrastructure costs with Infracost.

**Project:** `terraform-dev-prod-infrastructure`  
**Environments:** Dev and Prod  
**AWS Region:** `ap-south-1`

> No Terraform infrastructure was applied during this lab. Infracost figures are estimates based on Terraform configuration, not actual AWS charges.

## 1. Terraform Refresh and Drift Detection

Infrastructure drift occurs when the real infrastructure is changed outside Terraform, such as manually changing an EC2 instance type in the AWS Console.

Example:

| Component | Instance type |
|---|---|
| Terraform configuration (`.tf`) | `t3.micro` |
| Terraform state before refresh | `t3.micro` |
| Actual AWS instance after manual change | `t3.small` |

### Commands

```bash
# Preview state-only changes after refreshing information from the provider
terraform plan -refresh-only

# Apply the state-only update after reviewing and approving it
terraform apply -refresh-only

# Compare the desired configuration with the refreshed state/infrastructure
terraform plan
```

### Key behaviour

After `terraform apply -refresh-only`:

| Component | Instance type |
|---|---|
| Terraform configuration | `t3.micro` |
| Terraform state | `t3.small` |
| Actual AWS instance | `t3.small` |

The refresh-only apply updates Terraform's recorded view of the infrastructure. It does not change the `.tf` configuration or modify the EC2 instance.

A subsequent normal `terraform plan` can propose changing the instance back to `t3.micro`, because that remains the desired configuration.

**Important:** `terraform refresh` is a legacy command. Prefer the reviewable `terraform plan -refresh-only` and `terraform apply -refresh-only` workflow.

## 2. Terraform Workspaces

A workspace lets one Terraform configuration maintain multiple independent state instances.

Example workspace commands:

```bash
terraform workspace list
terraform workspace show
terraform workspace new dev
terraform workspace new prod
terraform workspace select dev
terraform workspace select prod
terraform workspace delete dev
```

Inspect the currently selected workspace's state:

```bash
terraform state list
terraform show
```

The `*` in `terraform workspace list` identifies the currently selected workspace. Terraform commands operate on that workspace's state.

### Local state layout

With the local backend, non-default workspace state files are typically stored under:

```text
terraform.tfstate
terraform.tfstate.d/
├── dev/
│   └── terraform.tfstate
└── prod/
    └── terraform.tfstate
```

With a remote backend, workspace state is stored remotely according to that backend's workspace conventions.

## 3. Workspaces vs Separate Environment Directories

| Area | Workspaces | Separate directories |
|---|---|---|
| Configuration | Shared configuration | Independent root configurations |
| State | Separate per workspace | Separate per environment/backend key |
| Environment differences | Usually expressed with variables or conditions | Can be expressed independently |
| Typical use | Similar environments using the same configuration | Environments with different requirements and controls |

The Day 20 project uses separate root directories for Dev and Prod and reusable modules:

```text
environments/
├── dev/
└── prod/

modules/
├── vpc/
├── subnet/
├── igw/
├── route-table/
├── security-group/
└── ec2/
```

This approach is appropriate when Dev and Prod have different infrastructure requirements and should have independent configurations and state.

## 4. Infracost Practical

Infracost was installed and authenticated, then run from the repository root:

```bash
infracost scan
```

### Scan summary

| Metric | Result |
|---|---:|
| Projects detected | 2 |
| Total resources | 24 |
| Costed resources | 10 |
| Free resources | 14 |
| Estimated monthly cost | $36 |
| Dev estimated monthly cost | $18 |
| Prod estimated monthly cost | $18 |

These are estimates for the infrastructure described in the Terraform configuration. They are **not an actual AWS bill**, because this project was not applied.

### Findings reviewed

The policy inspection highlighted areas to consider:

- Public IPv4 exposure on EC2 instances.
- Potential cost optimisation using Graviton-compatible instance types.
- Missing `Service` and `Environment` tags on resources.

No infrastructure changes were made in response to these findings.

## 5. Terraform Concepts Reviewed

- Drift detection with `terraform plan`.
- State-only refresh with `terraform plan -refresh-only` and `terraform apply -refresh-only`.
- Terraform import: `terraform import <resource_address> <resource_id>` associates an existing resource with a Terraform state address; it does not automatically generate the resource configuration.
- Separate state files help reduce the blast radius between environments.
- A destroy operation affects the resources tracked by the selected root configuration and state.

## 6. Topics Still Pending

These were part of the wider Day 21 plan but were **not completed in this session**:

- Add TFLint to GitHub Actions and run it against Dev and Prod.
- Finish the GitHub Actions validation workflow updates, if not already present.
- Complete the Python + boto3 IAM access-key age audit (keys older than 90 days).
- Final Day 21 interview practice.

Do not describe these pending items as completed until they have been implemented and verified.

## 7. Safety Notes

- No `terraform apply` was run for the Day 20 Dev/Prod infrastructure.
- No AWS infrastructure was created by this project during the Infracost lab.
- Never commit AWS credentials, secret `.tfvars` files, or Terraform state files containing sensitive values.
- Review Terraform plans before approving infrastructure changes.
- Stop the learning EC2 instance when it is no longer needed to avoid unnecessary compute charges. EBS storage and public IPv4 charges may still apply while the instance is stopped.

## Day 21 Outcome

Day 21 established how Terraform refreshes its view of real infrastructure, how workspaces isolate state, why separate environment directories can be preferable for Dev/Prod, and how Infracost provides pre-deployment cost visibility.
