# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "feature_amg" {
  source = "git::https://github.com/fabricetriboix/eurus-aws.git?ref=feature-amg-v0.4.1"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | >= 6.17.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_archive"></a> [archive](#provider\_archive) | n/a |
| <a name="provider_aws"></a> [aws](#provider\_aws) | >= 6.17.0 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_key"></a> [key](#module\_key) | git::https://github.com/fabricetriboix/terraform-aws-kms.git | v4.1.1-1 |

## Resources

| Name | Type |
|------|------|
| [aws_cloudwatch_log_group.datasrc](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_log_group) | resource |
| [aws_grafana_workspace.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/grafana_workspace) | resource |
| [aws_grafana_workspace_service_account.sa](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/grafana_workspace_service_account) | resource |
| [aws_iam_role.amg](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role.datasrc_exec_role](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_lambda_function.datasrc](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_function) | resource |
| [archive_file.datasrc](https://registry.terraform.io/providers/hashicorp/archive/latest/docs/data-sources/file) | data source |
| [aws_iam_policy_document.amg_assume_role_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.datasrc_exec_role_trust_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_env"></a> [env](#input\_env) | Name of the environment this Amazon Managed Grafana workspace will be deployed to (eg: dev, stg, prd) | `string` | n/a | yes |
| <a name="input_feature_version"></a> [feature\_version](#input\_feature\_version) | Version of the feature | `string` | n/a | yes |
| <a name="input_logs_retention_days"></a> [logs\_retention\_days](#input\_logs\_retention\_days) | Number of days to retain logs for the `datasrc` Lambda function | `number` | `7` | no |
| <a name="input_org"></a> [org](#input\_org) | Name of the organization | `string` | n/a | yes |
| <a name="input_project"></a> [project](#input\_project) | Name of the project | `string` | n/a | yes |
| <a name="input_region"></a> [region](#input\_region) | Region where the Amazon Managed Grafana workspace will be deployed | `string` | n/a | yes |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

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