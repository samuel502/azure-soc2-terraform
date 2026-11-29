# Azure SOC 2-Aligned Baseline with Terraform

I'm building a small Azure environment entirely in Terraform and checking it against SOC 2 controls. The goal is a setup that can be rebuilt the same way every time, where every security decision is written in code and can be reviewed.

This is SOC 2-*aligned*, not SOC 2 *compliant*. A SOC 2 report is something a CPA firm issues to a company after an audit. This project shows that I can build the technical controls behind it and check them.

## Why this is a GRC project

SOC 2 audits check whether a company's controls are designed well and actually work. Most of those controls live in cloud settings, so this project works the way a GRC team would:

- **Governance:** rules are enforced by the platform, not by memory. Every change goes through code and a reviewed `terraform plan`, and an Azure Policy limits which regions can be used.
- **Risk:** Prowler scans the environment against the SOC 2 criteria and shows where the gaps are.
- **Compliance:** each control in the code is mapped to a SOC 2 criterion, and the scan reports serve as evidence before and after the fixes.

## What's built so far

| Resource | Name | Purpose |
|---|---|---|
| Resource group | `rg-soc2-lab` | Holds everything in the project |
| Virtual network | `vnet-soc2-lab` | Private network, `10.0.0.0/16` |
| Subnet | `snet-private` | `10.0.1.0/24`, default outbound internet access turned off |
| Storage account | `stsoc2labsn01` | Hardened storage for logs and data |

Everything is deployed in **France Central**, so the data stays inside the EU.

## Controls in the code

The SOC 2 mapping below is my own reading of the Trust Services Criteria.

| Control | Where it's set | SOC 2 criteria |
|---|---|---|
| Encryption at rest, plus a second infrastructure encryption layer | `infrastructure_encryption_enabled = true` | CC6.1 |
| HTTPS only, TLS 1.2 minimum | `https_traffic_only_enabled`, `min_tls_version` | CC6.7 |
| No anonymous public access to stored data | `allow_nested_items_to_be_public = false` | CC6.1 |
| No default outbound internet from the private subnet | `default_outbound_access_enabled = false` | CC6.6 |
| File versioning and 7-day soft delete for files and containers | `blob_properties` block | A1.2 |
| All changes go through code and a reviewed `terraform plan` | The whole repo | CC8.1 |

## Things I ran into

**Region policy.** My first deploy to Central US was blocked with a `RequestDisallowedByAzure` error. The subscription has an Azure Policy that only allows certain regions. I listed the allowed regions with `az policy assignment list` and moved everything to France Central. Changing the location forced Terraform to delete and recreate the resource group. That was safe here because the group was empty, but it showed me why every plan needs to be read before apply.

**Resource provider registration.** The virtual network then failed with `MissingSubscriptionRegistration`. A new subscription has to register each Azure service namespace before using it. I registered `Microsoft.Network`, `Microsoft.Storage`, `Microsoft.OperationalInsights` and `Microsoft.Insights` with `az provider register`.

**Tenant scope.** The subscription sits in my university's Entra ID tenant. Tenant-wide controls like MFA and sign-in policies belong to the university, so this project covers controls at the subscription level and below.

## How to run it

You need the Azure CLI and Terraform.

```powershell
az login
$env:ARM_SUBSCRIPTION_ID = az account show --query id -o tsv
terraform init
terraform plan
terraform apply
```

The subscription ID is read from an environment variable, so it never ends up in the code. State files and variable files are kept out of the repo through `.gitignore`.

When you're done, `terraform destroy` removes everything.

## Next steps

- [ ] Log Analytics workspace, with the Azure Activity Log sent to it (audit logging)
- [ ] First Prowler scan against `soc2_azure` (the BEFORE report)
- [ ] Fix the failed checks in Terraform, then scan again (the AFTER report)
- [ ] Control matrix: each control, its SOC 2 criterion, how it's tested, result
- [ ] Findings register: each failed check with a risk rating, the fix and its status
- [ ] Restrict network access to the storage account
- [ ] GitHub Actions workflow that runs Checkov on every push
- [ ] Second scan against ISO 27001 or the CIS Azure benchmark

## Tools

Terraform (azurerm provider 5.x), Azure CLI, Prowler, GitHub
