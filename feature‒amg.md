# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "feature_amg" {
  source = "git::https://github.com/fabricetriboix/eurus-aws.git?ref=feature-amg-v1.1.2"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_archive"></a> [archive](#requirement\_archive) | >= 2.8.0 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | >= 6.17.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_archive"></a> [archive](#provider\_archive) | >= 2.8.0 |
| <a name="provider_aws"></a> [aws](#provider\_aws) | >= 6.17.0 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_key"></a> [key](#module\_key) | git::https://github.com/fabricetriboix/terraform-aws-kms.git | v4.2.1-1 |

## Resources

| Name | Type |
|------|------|
| [aws_cloudwatch_log_group.datasrc](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_log_group) | resource |
| [aws_grafana_workspace.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/grafana_workspace) | resource |
| [aws_grafana_workspace_service_account.sa](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/grafana_workspace_service_account) | resource |
| [aws_iam_policy.amg_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_policy) | resource |
| [aws_iam_policy.datasrc_exec_role_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_policy) | resource |
| [aws_iam_role.amg](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role.datasrc_exec_role](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role_policy_attachment.amg_policy_attachment](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [aws_iam_role_policy_attachment.datasrc_exec_role_policy_attachment](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [aws_lambda_alias.datasrc](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_alias) | resource |
| [aws_lambda_function.datasrc](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_function) | resource |
| [aws_lambda_permission.datasrc](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_permission) | resource |
| [archive_file.datasrc](https://registry.terraform.io/providers/hashicorp/archive/latest/docs/data-sources/file) | data source |
| [aws_caller_identity.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity) | data source |
| [aws_iam_policy_document.amg_assume_role_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.amg_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.datasrc_exec_role_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.datasrc_exec_role_trust_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_account_type"></a> [account\_type](#input\_account\_type) | Type of the account | `string` | n/a | yes |
| <a name="input_data_source_account_ids"></a> [data\_source\_account\_ids](#input\_data\_source\_account\_ids) | List of account IDs that are allowed to create data sources in the Amazon Managed Grafana workspace | `list(string)` | n/a | yes |
| <a name="input_env"></a> [env](#input\_env) | Name of the environment this Amazon Managed Grafana workspace will be deployed to (eg: dev, stg, prd) | `string` | n/a | yes |
| <a name="input_feature_version"></a> [feature\_version](#input\_feature\_version) | Version of the feature | `string` | n/a | yes |
| <a name="input_logs_retention_days"></a> [logs\_retention\_days](#input\_logs\_retention\_days) | Number of days to retain logs for the `datasrc` Lambda function | `number` | `7` | no |
| <a name="input_org"></a> [org](#input\_org) | Name of the organization | `string` | n/a | yes |
| <a name="input_project"></a> [project](#input\_project) | Name of the project | `string` | n/a | yes |
| <a name="input_realm"></a> [realm](#input\_realm) | Name of the realm | `string` | n/a | yes |
| <a name="input_region"></a> [region](#input\_region) | Region where the Amazon Managed Grafana workspace will be deployed | `string` | n/a | yes |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.2` (2026-12-16)

- :twisted_rightwards_arrows:**[PR #211](https://github.com/fabricetriboix/eurus-aws/pull/211)** - fix(amg): Fix AMP role name

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#211 -->

## `v1.1.1` (2026-12-11)

- :twisted_rightwards_arrows:**[PR #207](https://github.com/fabricetriboix/eurus-aws/pull/207)** - fix(amg): Upgrade Grafana from 12.4 to 13.2

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#207 -->

## `v1.1.0` (2026-12-07)

- :twisted_rightwards_arrows:**[PR #200](https://github.com/fabricetriboix/eurus-aws/pull/200)** - feat(amg): Make the `amg` feature multi-region
- feat(amg): Add multi-region `amg` to `cnp`
- feat(amg): Fix TF role
- feat(amg): Fix bug in TF code

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#200 -->

## `v1.0.0` (2026-09-11)

- :twisted_rightwards_arrows:**[PR #155](https://github.com/fabricetriboix/eurus-aws/pull/155)** - fix(amg)!: Use new TF bucket (breaking change)

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#155 -->

## `v0.4.4` (2026-09-11)

- :twisted_rightwards_arrows:**[PR #146](https://github.com/fabricetriboix/eurus-aws/pull/146)** - fix(amg): Use new TF bucket & other fixes
- fix(amg): Use new TF bucket
- Fix error in TG code

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#146 -->

## `v0.4.3` (2026-09-09)

- :twisted_rightwards_arrows:**[PR #133](https://github.com/fabricetriboix/eurus-aws/pull/133)** - fix(amg): Make `amp` a data source of `amg`
- fix(amg): Allow app accounts to register themselves as data sources to `amg`
- fix(amg): Fix error in TF code
- fix(amg): Make CI pass
- fix(amg): WIP
- fix
- fix(amp): Address review comments
- fix(amg): Address more review comments
- fix(amg): Address even more review comments
- fix(amg): Final round of review comments
- fix(amg): Ensure `Name` and `Purpose` tags
- fix(msg): Remove backticks from tag values
- fix(amg): Do not upgrade Grafana to v12 yet
- fix(amg): Fix Lambda permissions
- fix(amg): Fix TF formatting
- fix(amg): Fix Lambda policy
- fix(amg): Fix Lambda invocation
- fix(amg): Upgrade to Grafana 12.4
- fix(amg): Revert incorrect change
- fix(amg): Address review comments
- fix(amg): Address more review comments

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#133 -->

## `v0.4.2` (2026-09-02)

- :twisted_rightwards_arrows:**[PR #132](https://github.com/fabricetriboix/eurus-aws/pull/132)** - Revert "fix(amg): Make `amp` a data source of `amg`"
- Revert "fix(amg): Make `amp` a data source of `amg` (#131)"<br><br>This reverts commit 580c282f0811c0cd13b0298131485acdc3e89f3f.

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#132 -->

## `v0.4.1` (2026-09-02)

- :twisted_rightwards_arrows:**[PR #131](https://github.com/fabricetriboix/eurus-aws/pull/131)** - fix(amg): Make `amp` a data source of `amg`

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#131 -->

## `v0.4.0` (2026-08-29)

- :twisted_rightwards_arrows:**[PR #115](https://github.com/fabricetriboix/eurus-aws/pull/115)** - fix(amg): Standardise tags for `amg` feature

## `v0.3.0` (2026-07-14)

- :twisted_rightwards_arrows:**[PR #98](https://github.com/fabricetriboix/eurus-aws/pull/98)** - fix(tags): Leverage `default_tags` feature of the AWS provider

## `v0.2.0` (2026-07-14)

- :twisted_rightwards_arrows:**[PR #96](https://github.com/fabricetriboix/eurus-aws/pull/96)** - fix(tags): Add feature version as an AWS tag
- fix(tags): `version` is a reserved variable name for module
- fix(tags): Fix bugs in TG code

## `v0.1.0` (2026-06-19)

- :twisted_rightwards_arrows:**[PR #67](https://github.com/fabricetriboix/eurus-aws/pull/67)** - feat(amg): Rename feature `grafana` to `amg`
- feat(amg): Fix file paths
- feat(amg): Rename grafana -> amg