# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "module_bootstrap" {
  source = "git::https://github.com/fabricetriboix/eurus-aws.git?ref=module-bootstrap-v1.1.3"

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
| <a name="module_logs_bucket"></a> [logs\_bucket](#module\_logs\_bucket) | git::https://github.com/fabricetriboix/terraform-aws-s3-bucket.git | v5.15.4-1 |
| <a name="module_tf_bucket"></a> [tf\_bucket](#module\_tf\_bucket) | git::https://github.com/fabricetriboix/terraform-aws-s3-bucket.git | v5.15.4-1 |

## Resources

| Name | Type |
|------|------|
| [aws_iam_role.tf_role](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role_policy_attachment.tf_role_attachment](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [aws_iam_policy_document.tf_role_assume_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_account_name"></a> [account\_name](#input\_account\_name) | The name of the AWS account to bootstrap | `string` | n/a | yes |
| <a name="input_account_type"></a> [account\_type](#input\_account\_type) | The account type of the AWS account to bootstrap (must be either `common` or `app`) | `string` | n/a | yes |
| <a name="input_create_tf_role"></a> [create\_tf\_role](#input\_create\_tf\_role) | Whether to create an IAM role for OpenTofu | `bool` | `true` | no |
| <a name="input_management_github_role_arn"></a> [management\_github\_role\_arn](#input\_management\_github\_role\_arn) | The ARN of the GitHub role in the management account; ignored if `create_tf_role` is set to `false` | `string` | `null` | no |
| <a name="input_org"></a> [org](#input\_org) | Organisation this projects belongs to | `string` | n/a | yes |
| <a name="input_project"></a> [project](#input\_project) | The project name of the platform to bootstrap | `string` | n/a | yes |
| <a name="input_realm"></a> [realm](#input\_realm) | Realm the AWS account belongs to (typically `nonprod` or `prod`) | `string` | n/a | yes |
| <a name="input_region"></a> [region](#input\_region) | The region where the platform to bootstrap is located | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_bucket"></a> [bucket](#output\_bucket) | Name of the bucket where the TF states are stored |
| <a name="output_kms_alias"></a> [kms\_alias](#output\_kms\_alias) | Alias of the KMS key used to encrypt the S3 bucket |
| <a name="output_logs_bucket"></a> [logs\_bucket](#output\_logs\_bucket) | Name of the bucket where the access logs for the TF states bucket are stored |

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.3` (2026-11-25)

- :twisted_rightwards_arrows:**[PR #197](https://github.com/fabricetriboix/eurus-aws/pull/197)** - fix(bootstrap): Fix bug in S3 lifecycle rules

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#197 -->

## `v1.1.2` (2026-11-23)

- :twisted_rightwards_arrows:**[PR #195](https://github.com/fabricetriboix/eurus-aws/pull/195)** - fix(bootstrap): Deduplicate IAM roles for OpenTofu
- fix(bootstrap): Fix a few issues in the `bootstrap` module

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#195 -->

## `v1.1.1` (2026-11-22)

- :twisted_rightwards_arrows:**[PR #192](https://github.com/fabricetriboix/eurus-aws/pull/192)** - fix(bootstrap): Limit account name size in `bootstrap` module

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#192 -->

## `v1.1.0` (2026-11-21)

- :twisted_rightwards_arrows:**[PR #191](https://github.com/fabricetriboix/eurus-aws/pull/191)** - feat(bootstrap): Make bootstrap multi-region
- feat(bootstrap): Clean up dead code

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#191 -->

## `v1.0.0` (2026-09-11)

- :twisted_rightwards_arrows:**[PR #143](https://github.com/fabricetriboix/eurus-aws/pull/143)** - fix(bootstrap)!: Make bucket names unique

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#143 -->

## `v0.3.0` (2026-03-04)

- :twisted_rightwards_arrows:**[PR #39](https://github.com/fabricetriboix/eurus-aws/pull/39)** - feat(bootstrap): Fix comments

## `v0.2.3` (2026-03-04)

- :twisted_rightwards_arrows:**[PR #38](https://github.com/fabricetriboix/eurus-aws/pull/38)** - fix(bootstrap): Use latest bootstrap module
- cosmetic

## `v0.2.2` (2026-03-04)

- :twisted_rightwards_arrows:**[PR #37](https://github.com/fabricetriboix/eurus-aws/pull/37)** - fix(bootstrap): Add IAM role in management account for github workflows
- finalise
- bugfixes
- Try to hide skipped checkov checks
- Workaround checkov complaints
- Another workaround

## `v0.2.1` (2026-02-27)

- :twisted_rightwards_arrows:**[PR #36](https://github.com/fabricetriboix/eurus-aws/pull/36)** - feat(bootstrap): Use one boostrap unit for all accounts
- Update doc + explicitely set the account ID and region in the bootstrap module
- minor changes

## `v0.2.0` (2026-01-30)

- :twisted_rightwards_arrows:**[PR #33](https://github.com/fabricetriboix/eurus-aws/pull/33)** - feat(bootstrap): Remove DynamoDB table for tofu locks

## `v0.1.4` (2026-01-02)

- :twisted_rightwards_arrows:**[PR #29](https://github.com/fabricetriboix/eurus-aws/pull/29)** - fix(bootstrap): Fix incorrect names
- simplify
- more simplify
- fix kms alias

## `v0.1.3` (2026-01-02)

- :twisted_rightwards_arrows:**[PR #28](https://github.com/fabricetriboix/eurus-aws/pull/28)** - fix(bootstrap): Rename nonprod -> common-nonprod
- fix(bootstrap): Rename nonprod -> common-nonprod<br><br>Also, update the docs and fix tags.
- bugfix

## `v0.1.2` (2025-12-29)

- :twisted_rightwards_arrows:**[PR #25](https://github.com/fabricetriboix/eurus-aws/pull/25)** - fix(bootstrap): Fix error in TF code

## `v0.1.1` (2025-12-29)

- :twisted_rightwards_arrows:**[PR #23](https://github.com/fabricetriboix/eurus-aws/pull/23)** - fix(bootstrap): Fix bugs raised by TF plan
- Use convention over parameters for KMS key alias

## `v0.1.0` (2025-12-28)

- :twisted_rightwards_arrows:**[PR #22](https://github.com/fabricetriboix/eurus-aws/pull/22)** - fix(tags): Make TF tags better