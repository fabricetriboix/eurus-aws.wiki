# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "bootstrap_common_nonprod" {
  source = "git::https://github.com/fabricetriboix/eurus-aws.git?ref=bootstrap-common-nonprod-v0.2.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

No providers.

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_bootstrap"></a> [bootstrap](#module\_bootstrap) | git::https://github.com/fabricetriboix/eurus-aws.git | module-bootstrap-v0.2.0 |

## Resources

No resources.

## Inputs

No inputs.

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_bucket"></a> [bucket](#output\_bucket) | Name of the bucket where the TF states are stored |
| <a name="output_kms_alias"></a> [kms\_alias](#output\_kms\_alias) | Alias of the KMS key used to encrypt the S3 bucket |
| <a name="output_logs_bucket"></a> [logs\_bucket](#output\_logs\_bucket) | Name of the bucket where the access logs for the TF states bucket are stored |

<!-- END_TF_DOCS -->

# Changelog

## `v0.2.0` (2026-01-30)

- :twisted_rightwards_arrows:**[PR #34](https://github.com/fabricetriboix/eurus-aws/pull/34)** - feat(bootstrap): Remove DynamoDB table for tofu lock in common-nonprod

## `v0.1.3` (2026-01-22)

- :twisted_rightwards_arrows:**[PR #32](https://github.com/fabricetriboix/eurus-aws/pull/32)** - fix(terragrunt): Add a global.hcl file
- Add `globals.hcl`

## `v0.1.2` (2026-01-02)

- :twisted_rightwards_arrows:**[PR #30](https://github.com/fabricetriboix/eurus-aws/pull/30)** - fix(bootstrap): Bump bootstrap module version

## `v0.1.1` (2026-01-02)

- :twisted_rightwards_arrows:**[PR #29](https://github.com/fabricetriboix/eurus-aws/pull/29)** - fix(bootstrap): Fix incorrect names

## `v0.1.0` (2026-01-02)

- :twisted_rightwards_arrows:**[PR #28](https://github.com/fabricetriboix/eurus-aws/pull/28)** - fix(bootstrap): Rename nonprod -> common-nonprod
- fix(bootstrap): Rename nonprod -> common-nonprod<br><br>Also, update the docs and fix tags.
- fix
- add new var