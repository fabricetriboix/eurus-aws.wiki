# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "feature_amp" {
  source = "git::https://github.com/fabricetriboix/eurus-aws.git?ref=feature-amp-v2.0.0"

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
| <a name="provider_aws"></a> [aws](#provider\_aws) | >= 6.17.0 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_key"></a> [key](#module\_key) | git::https://github.com/fabricetriboix/terraform-aws-kms.git | v4.2.1-1 |

## Resources

| Name | Type |
|------|------|
| [aws_cloudwatch_log_group.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_log_group) | resource |
| [aws_iam_policy.amp_datasrc_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_policy) | resource |
| [aws_iam_role.amp_datasrc](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role_policy_attachment.amp_datasrc_policy_attachment](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [aws_lambda_invocation.amg_datasrc](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_invocation) | resource |
| [aws_prometheus_workspace.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/prometheus_workspace) | resource |
| [aws_caller_identity.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity) | data source |
| [aws_iam_policy_document.amp_datasrc_assume_role_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.amp_datasrc_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_account_type"></a> [account\_type](#input\_account\_type) | Type of the account | `string` | n/a | yes |
| <a name="input_common_account_env"></a> [common\_account\_env](#input\_common\_account\_env) | Environment of the common account associated with this account | `string` | n/a | yes |
| <a name="input_common_account_id"></a> [common\_account\_id](#input\_common\_account\_id) | ID of the common account associated with this account | `string` | n/a | yes |
| <a name="input_env"></a> [env](#input\_env) | Name of the environment this Amazon Managed Prometheus workspace will be deployed to (eg: dev, stg, prd) | `string` | n/a | yes |
| <a name="input_feature_version"></a> [feature\_version](#input\_feature\_version) | Version of the feature | `string` | n/a | yes |
| <a name="input_logs_retention_days"></a> [logs\_retention\_days](#input\_logs\_retention\_days) | Number of days to retain Amazon Managed Prometheus logs | `number` | `30` | no |
| <a name="input_org"></a> [org](#input\_org) | Name of the organization | `string` | n/a | yes |
| <a name="input_project"></a> [project](#input\_project) | Name of the project | `string` | n/a | yes |
| <a name="input_realm"></a> [realm](#input\_realm) | Name of the realm | `string` | n/a | yes |
| <a name="input_region"></a> [region](#input\_region) | Region where the Amazon Managed Prometheus workspace will be deployed | `string` | n/a | yes |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v2.0.0` (2026-12-16)

- :twisted_rightwards_arrows:**[PR #210](https://github.com/fabricetriboix/eurus-aws/pull/210)** - feat(amp)!: Make the `amp` feature multi-region

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#210 -->

## `v1.0.0` (2026-09-11)

- :twisted_rightwards_arrows:**[PR #150](https://github.com/fabricetriboix/eurus-aws/pull/150)** - fix(amp)!: Use new TF bucket (breaking change, bump major version number)

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#150 -->

## `v0.4.4` (2026-09-11)

- :twisted_rightwards_arrows:**[PR #148](https://github.com/fabricetriboix/eurus-aws/pull/148)** - fix(amp)!:Use new TF bucket (breaking change)

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#148 -->

## `v0.4.3` (2026-09-11)

- :twisted_rightwards_arrows:**[PR #147](https://github.com/fabricetriboix/eurus-aws/pull/147)** - fix(amp): Use new TF bucket & other fixes
- fix(amp): Fix another error in TG code

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#147 -->

## `v0.4.2` (2026-09-09)

- :twisted_rightwards_arrows:**[PR #133](https://github.com/fabricetriboix/eurus-aws/pull/133)** - fix(amg): Make `amp` a data source of `amg`
- fix(amg): WIP
- fix(amp): Address review comments
- fix(amg): Ensure `Name` and `Purpose` tags
- fix(amg): Fix Lambda invocation
- fix(amg): Try to fix failing Lambda invocation
- fix(amg): Address review comments

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#133 -->

## `v0.4.1` (2026-08-29)

- :twisted_rightwards_arrows:**[PR #117](https://github.com/fabricetriboix/eurus-aws/pull/117)** - fix(amp): Standardise tags in the `amp` feature

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#117 -->

## `v0.4.0` (2026-07-14)

- :twisted_rightwards_arrows:**[PR #98](https://github.com/fabricetriboix/eurus-aws/pull/98)** - fix(tags): Leverage `default_tags` feature of the AWS provider

## `v0.3.0` (2026-07-14)

- :twisted_rightwards_arrows:**[PR #96](https://github.com/fabricetriboix/eurus-aws/pull/96)** - fix(tags): Add feature version as an AWS tag
- fix(tags): `version` is a reserved variable name for module
- fix(tags): Fix bugs in TG code

## `v0.2.0` (2026-07-10)

- :twisted_rightwards_arrows:**[PR #94](https://github.com/fabricetriboix/eurus-aws/pull/94)** - fix(amp): Minor improvements to AMP feature

## `v0.1.1` (2026-07-04)

- :twisted_rightwards_arrows:**[PR #71](https://github.com/fabricetriboix/eurus-aws/pull/71)** - fix(amp): Deploy AMP to common-nonprod
- fix(amp): Fix KMS permissions
- fix(amp): Fix AMP's KMS key policy
- fix(amp): Fix wrong syntax
- fix(amp): Fix formatting
- fix(amp): Force KMS key to be updated before it is used
- fix(amp): Debug
- fix(amp): Fix formatting
- fix(amp): Temporarily ignore Checkov error
- fix(amp): Try again ignoring checkov
- fix(amp): Deploy from branch temporarily
- fix(amp): Fix AMP logging config
- fix(amp): Fix formatting

## `v0.1.0` (2026-06-23)

- :twisted_rightwards_arrows:**[PR #70](https://github.com/fabricetriboix/eurus-aws/pull/70)** - feat(amp): Add Amazon Managed Prometheus feature
- feat(amp): Silence checkov useless warning