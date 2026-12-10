# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "feature_codeartifact" {
  source = "git::https://github.com/fabricetriboix/eurus-aws.git?ref=feature-codeartifact-v2.0.1"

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
| <a name="module_key"></a> [key](#module\_key) | git::https://github.com/fabricetriboix/terraform-aws-kms.git | v4.2.1-1 |

## Resources

| Name | Type |
|------|------|
| [aws_codeartifact_domain.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/codeartifact_domain) | resource |
| [aws_codeartifact_domain_permissions_policy.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/codeartifact_domain_permissions_policy) | resource |
| [aws_codeartifact_repository.approved](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/codeartifact_repository) | resource |
| [aws_codeartifact_repository.public](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/codeartifact_repository) | resource |
| [aws_codeartifact_repository.staging](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/codeartifact_repository) | resource |
| [aws_codeartifact_repository_permissions_policy.approved](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/codeartifact_repository_permissions_policy) | resource |
| [awscc_codeartifact_package_group.internal](https://registry.terraform.io/providers/hashicorp/awscc/latest/docs/resources/codeartifact_package_group) | resource |
| [awscc_codeartifact_package_group.public](https://registry.terraform.io/providers/hashicorp/awscc/latest/docs/resources/codeartifact_package_group) | resource |
| [aws_caller_identity.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity) | data source |
| [aws_iam_policy_document.approved](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.domain](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_account_type"></a> [account\_type](#input\_account\_type) | Type of the account | `string` | n/a | yes |
| <a name="input_accounts_with_pull_access"></a> [accounts\_with\_pull\_access](#input\_accounts\_with\_pull\_access) | List of IDs of AWS accounts that should be granted pull access to the approved repository; eg: ["123456789012", "123456789013"] | `list(string)` | `[]` | no |
| <a name="input_env"></a> [env](#input\_env) | Name of the environment this CodeArtifact domain will be configured for (eg: dev, stg, prd) | `string` | n/a | yes |
| <a name="input_feature_version"></a> [feature\_version](#input\_feature\_version) | Version of the feature | `string` | n/a | yes |
| <a name="input_internal_formats"></a> [internal\_formats](#input\_internal\_formats) | List of internal package formats that should be made available; eg: ["npm", "pypi", "maven", "nuget"] | `list(string)` | n/a | yes |
| <a name="input_internal_maven_namespace"></a> [internal\_maven\_namespace](#input\_internal\_maven\_namespace) | Namespace to use for internal Maven packages. This can be either `null`, in which case `com.{org}` will be used, or a non-empty string of at most 16 characters. This parameter is ignored if `internal_formats` does not contain `maven`. | `string` | `null` | no |
| <a name="input_internal_packages_namespace"></a> [internal\_packages\_namespace](#input\_internal\_packages\_namespace) | Namespace (or prefix) to use for internal packages. This can be either `null`, in which case the organisation name will be used as the namespace, or a non-empty string of at most 16 characters. | `string` | `null` | no |
| <a name="input_org"></a> [org](#input\_org) | Name of the organization | `string` | n/a | yes |
| <a name="input_project"></a> [project](#input\_project) | Name of the project | `string` | n/a | yes |
| <a name="input_public_repositories"></a> [public\_repositories](#input\_public\_repositories) | List of public repositories that should be made available; eg: ["npmjs", "pypi"] | `list(string)` | n/a | yes |
| <a name="input_realm"></a> [realm](#input\_realm) | Name of the realm this CodeArtifact domain will be configured for (eg: nonprod, prod) | `string` | n/a | yes |
| <a name="input_region"></a> [region](#input\_region) | Region where the CodeArtifact domain will be configured | `string` | n/a | yes |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v2.0.1` (2026-12-10)

- :twisted_rightwards_arrows:**[PR #205](https://github.com/fabricetriboix/eurus-aws/pull/205)** - fix(ecr): Ensure ECR replication includes deletion

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#205 -->

## `v2.0.0` (2026-12-08)

- :twisted_rightwards_arrows:**[PR #202](https://github.com/fabricetriboix/eurus-aws/pull/202)** - feat(codeartifact): Make the `codeartifact` feature multi-region
- feat(codeartifact): Fix bugs in TG code<br><br>breaking change: This deployment is now multi-region

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#202 -->

## `v1.0.0` (2026-09-11)

- :twisted_rightwards_arrows:**[PR #152](https://github.com/fabricetriboix/eurus-aws/pull/152)** - fix(codeartifact)!: Use new TF bucket

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#152 -->

## `v0.1.2` (2026-08-29)

- :twisted_rightwards_arrows:**[PR #120](https://github.com/fabricetriboix/eurus-aws/pull/120)** - fix(codeartifact): Standardise tags for the `codeartifact` feature

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#120 -->

## `v0.1.1` (2026-08-27)

- :twisted_rightwards_arrows:**[PR #112](https://github.com/fabricetriboix/eurus-aws/pull/112)** - fix(codeartifact): Refactor how account IDs are pulled from the environment
- fix(codeartifact): Address review comments

## `v0.1.0` (2026-08-17)

- :twisted_rightwards_arrows:**[PR #105](https://github.com/fabricetriboix/eurus-aws/pull/105)** - feat(codeartifact): Add feature for AWS CodeArtifact
- feat(codeartifact): First draft of the codeartifact feature
- feat(codeartifact): A few fixes
- feat(codeartifact): Add IAM policies
- feat(codeartifact): Handle IDs of AWS accounts that need to pull pacakges
- feat(codeartifact): Fix errors in TF code
- feat(codeartifact): Fix SID in IAM policy