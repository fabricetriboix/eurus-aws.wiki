# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "feature_ecr" {
  source = "git::https://github.com/fabricetriboix/eurus-aws.git?ref=feature-ecr-v2.0.1"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | >= 6.17.0 |
| <a name="requirement_awscc"></a> [awscc](#requirement\_awscc) | >= 1.111.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | >= 6.17.0 |
| <a name="provider_awscc"></a> [awscc](#provider\_awscc) | >= 1.111.0 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_ecr_bucket"></a> [ecr\_bucket](#module\_ecr\_bucket) | git::https://github.com/fabricetriboix/terraform-aws-s3-bucket.git | v5.15.4-1 |
| <a name="module_key"></a> [key](#module\_key) | git::https://github.com/fabricetriboix/terraform-aws-kms.git | v4.2.1-1 |

## Resources

| Name | Type |
|------|------|
| [aws_ecr_account_setting.blob_mounting](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecr_account_setting) | resource |
| [aws_ecr_registry_policy.ecr_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecr_registry_policy) | resource |
| [aws_ecr_repository_creation_template.template](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecr_repository_creation_template) | resource |
| [aws_iam_policy.policy_for_template](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_policy) | resource |
| [aws_iam_role.role_for_template](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role_policy_attachment.policy_for_template](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [awscc_ecr_replication_configuration.replication](https://registry.terraform.io/providers/hashicorp/awscc/latest/docs/resources/ecr_replication_configuration) | resource |
| [aws_caller_identity.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity) | data source |
| [aws_ecr_lifecycle_policy_document.retention](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/ecr_lifecycle_policy_document) | data source |
| [aws_iam_policy_document.assume_role_policy_for_template](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.ecr_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.policy_for_template](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.template_repository_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_account_type"></a> [account\_type](#input\_account\_type) | Type of the account | `string` | n/a | yes |
| <a name="input_env"></a> [env](#input\_env) | Name of the environment this ECR registry will be deployed to (eg: dev, stg, prd) | `string` | n/a | yes |
| <a name="input_feature_version"></a> [feature\_version](#input\_feature\_version) | Version of the feature | `string` | n/a | yes |
| <a name="input_org"></a> [org](#input\_org) | Name of the organization | `string` | n/a | yes |
| <a name="input_project"></a> [project](#input\_project) | Name of the project | `string` | n/a | yes |
| <a name="input_pull_account_ids"></a> [pull\_account\_ids](#input\_pull\_account\_ids) | List of IDs of AWS accounts that will be allowed to pull images from this ECR registry | `list(string)` | `[]` | no |
| <a name="input_realm"></a> [realm](#input\_realm) | Name of the realm this ECR registry will be configured for (eg: nonprod, prod) | `string` | n/a | yes |
| <a name="input_region"></a> [region](#input\_region) | Region where to manage the ECR registry | `string` | n/a | yes |
| <a name="input_replication_regions"></a> [replication\_regions](#input\_replication\_regions) | List of regions to replicate the ECR registry to | `list(string)` | `[]` | no |
| <a name="input_retention_in_days"></a> [retention\_in\_days](#input\_retention\_in\_days) | How many days to keep container images stored in ECR; set to 0 to keep forever. | `number` | n/a | yes |
| <a name="input_source_account_ids"></a> [source\_account\_ids](#input\_source\_account\_ids) | List of IDs of AWS accounts that will be allowed to create repositories and push images into this ECR registry | `list(string)` | `[]` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_bucket_name"></a> [bucket\_name](#output\_bucket\_name) | Name of the S3 bucket used to store ECR-related artifacts |

<!-- END_TF_DOCS -->

# Changelog

## `v2.0.1` (2026-12-10)

- :twisted_rightwards_arrows:**[PR #205](https://github.com/fabricetriboix/eurus-aws/pull/205)** - fix(ecr): Ensure ECR replication includes deletion

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#205 -->

## `v2.0.0` (2026-12-10)

- :twisted_rightwards_arrows:**[PR #204](https://github.com/fabricetriboix/eurus-aws/pull/204)** - feat(ecr)!: Make the `ecr` feature multi-region
- feat(ecr): Fix errors in TG and TF code
- feat(ecr): Add cross-region replication
- feat(ecr): Fix bug in TG code

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#204 -->

## `v1.0.2` (2026-09-16)

- :twisted_rightwards_arrows:**[PR #166](https://github.com/fabricetriboix/eurus-aws/pull/166)** - fix(ecr): Make `ecr` feature work when retention is 0

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#166 -->

## `v1.0.1` (2026-09-16)

- :twisted_rightwards_arrows:**[PR #162](https://github.com/fabricetriboix/eurus-aws/pull/162)** - fix(ecr): Add an S3 bucket to the `ecr` feature for SBOMs etc.
- fix(ecr): Fix error in TF code
- fix(ecr): Output artifact bucket name

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#162 -->

## `v1.0.0` (2026-09-11)

- :twisted_rightwards_arrows:**[PR #153](https://github.com/fabricetriboix/eurus-aws/pull/153)** - fix(ecr)!: Use new TF bucket + other fixes

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#153 -->

## `v0.1.1` (2026-08-29)

- :twisted_rightwards_arrows:**[PR #122](https://github.com/fabricetriboix/eurus-aws/pull/122)** - fix(ecr): Standardise tags for the `ecr` feature

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#122 -->

## `v0.1.0` (2026-08-28)

- :twisted_rightwards_arrows:**[PR #104](https://github.com/fabricetriboix/eurus-aws/pull/104)** - feat(ecr): Add ECR feature
- feat(ecr): Add the `ecr` feature
- feat(ecr): Address review comments
- feat(ecr): Add CI for feature `ecr`
- feat(ecr): More fixes following additional code review
- feat(ecr): Minor documentation
- feat(ecr): Refactor how account IDs are pulled
- feat(ecr): Address review comments
- feat(ecr): Try to fix bug in IAM policy
- feat(ecr): Try to prevent github from showing skipped checkov issues
- feat(ecr): Investigate apply failure
- feat(ecr): Try something else
- feat(ecr): Cleanup