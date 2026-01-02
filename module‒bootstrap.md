# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "module_bootstrap" {
  source = "git::https://github.com/fabricetriboix/eurus-aws.git?ref=module-bootstrap-v0.1.4"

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
| <a name="module_key"></a> [key](#module\_key) | git::https://github.com/fabricetriboix/terraform-aws-kms.git | v4.1.1-1 |
| <a name="module_logs_bucket"></a> [logs\_bucket](#module\_logs\_bucket) | git::https://github.com/fabricetriboix/terraform-aws-s3-bucket.git | v5.9.1-1 |
| <a name="module_tf_bucket"></a> [tf\_bucket](#module\_tf\_bucket) | git::https://github.com/fabricetriboix/terraform-aws-s3-bucket.git | v5.9.1-1 |

## Resources

| Name | Type |
|------|------|
| [aws_dynamodb_table.tf_locks](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/dynamodb_table) | resource |
| [aws_caller_identity.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity) | data source |
| [aws_region.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/region) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_is_common"></a> [is\_common](#input\_is\_common) | Whether the target bootstrap is a 'common' account or not | `bool` | n/a | yes |
| <a name="input_org"></a> [org](#input\_org) | Organisation this projects belongs to | `string` | n/a | yes |
| <a name="input_project"></a> [project](#input\_project) | The project for this bootstrap | `string` | n/a | yes |
| <a name="input_realm"></a> [realm](#input\_realm) | In which realm to deploy this bootstrap module (typically nonprod or prod) | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_bucket"></a> [bucket](#output\_bucket) | Name of the bucket where the TF states are stored |
| <a name="output_kms_alias"></a> [kms\_alias](#output\_kms\_alias) | Alias of the KMS key used to encrypt the S3 buckets and the DynamoDB table |
| <a name="output_lock_table"></a> [lock\_table](#output\_lock\_table) | Name of the DynamoDB table where TF locks are managed |
| <a name="output_logs_bucket"></a> [logs\_bucket](#output\_logs\_bucket) | Name of the bucket where the access logs for the TF states bucket are stored |

<!-- END_TF_DOCS -->

# Changelog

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