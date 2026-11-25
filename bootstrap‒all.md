# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "bootstrap_all" {
  source = "git::https://github.com/fabricetriboix/eurus-aws.git?ref=bootstrap-all-v1.2.4"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [aws_iam_policy.assume_subaccounts](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_policy) | resource |
| [aws_iam_role.github_actions_role](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role_policy_attachment.github_actions_role_policy_attachment](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [aws_caller_identity.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity) | data source |
| [aws_iam_policy_document.assume_subaccounts](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.github_actions_assume_role_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_accounts"></a> [accounts](#input\_accounts) | A map of AWS accounts to bootstrap | <pre>map(object({<br/>    id    = string<br/>    type  = string<br/>    realm = string<br/>  }))</pre> | n/a | yes |
| <a name="input_org"></a> [org](#input\_org) | The organisation name | `string` | n/a | yes |
| <a name="input_project"></a> [project](#input\_project) | The project name | `string` | n/a | yes |
| <a name="input_regions"></a> [regions](#input\_regions) | List of regions (the first one is the primary region) | `list(string)` | n/a | yes |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v1.2.4` (2026-11-25)

- :twisted_rightwards_arrows:**[PR #198](https://github.com/fabricetriboix/eurus-aws/pull/198)** - fix(bootstrap): Use module `bootstrap` v1.1.3

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#198 -->

## `v1.2.3` (2026-11-23)

- :twisted_rightwards_arrows:**[PR #196](https://github.com/fabricetriboix/eurus-aws/pull/196)** - fix(bootstrap): Use latest version of the `bootstrap` module

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#196 -->

## `v1.2.2` (2026-11-23)

- :twisted_rightwards_arrows:**[PR #195](https://github.com/fabricetriboix/eurus-aws/pull/195)** - fix(bootstrap): Deduplicate IAM roles for OpenTofu
- fix(bootstrap): Dedup TF roles

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#195 -->

## `v1.2.1` (2026-11-22)

- :twisted_rightwards_arrows:**[PR #193](https://github.com/fabricetriboix/eurus-aws/pull/193)** - fix(bootstrap): Shorten environment names

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#193 -->

## `v1.2.0` (2026-11-21)

- :twisted_rightwards_arrows:**[PR #191](https://github.com/fabricetriboix/eurus-aws/pull/191)** - feat(bootstrap): Make bootstrap multi-region
- feat(bootstrap): Fix bootstrap/all
- feat(bootstrap): Clean up dead code
- feat(bootstrap): Update accounts.hcl template

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#191 -->

## `v1.1.0` (2026-11-11)

- :twisted_rightwards_arrows:**[PR #184](https://github.com/fabricetriboix/eurus-aws/pull/184)** - feat(bootstrap): Modify bootstrap to support multi-region

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#184 -->

## `v1.0.0` (2026-09-11)

- :twisted_rightwards_arrows:**[PR #144](https://github.com/fabricetriboix/eurus-aws/pull/144)** - fix(boostrap)!: Use new TF bucket names

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#144 -->

## `v0.3.0` (2026-03-04)

- :twisted_rightwards_arrows:**[PR #40](https://github.com/fabricetriboix/eurus-aws/pull/40)** - feat(bootstrap): Use latest version for the bootstrap module

## `v0.2.0` (2026-03-04)

- :twisted_rightwards_arrows:**[PR #38](https://github.com/fabricetriboix/eurus-aws/pull/38)** - fix(bootstrap): Use latest bootstrap module
- feat(bootstrap): Use latest module version

## `v0.1.1` (2026-03-04)

- :twisted_rightwards_arrows:**[PR #37](https://github.com/fabricetriboix/eurus-aws/pull/37)** - fix(bootstrap): Add IAM role in management account for github workflows
- fix(bootstrap): Fix bootstrap version
- fixes
- Add IAM role assumable by github workflows
- tf fmt
- finalise
- bugfixes

## `v0.1.0` (2026-02-27)

- :twisted_rightwards_arrows:**[PR #36](https://github.com/fabricetriboix/eurus-aws/pull/36)** - feat(bootstrap): Use one boostrap unit for all accounts
- Adapt CI to new bootstrap