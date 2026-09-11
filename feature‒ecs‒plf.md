# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "feature_ecs_plf" {
  source = "git::https://github.com/fabricetriboix/eurus-aws.git?ref=feature-ecs-plf-v2.0.0"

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

No providers.

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_ecs_cluster"></a> [ecs\_cluster](#module\_ecs\_cluster) | git::https://github.com/fabricetriboix/eurus-aws.git// | module-ecs-cluster-v1.0.0 |

## Resources

No resources.

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_env"></a> [env](#input\_env) | Name of the environment this platform ECS cluster will be deployed to (eg: dev, stg, prd) | `string` | n/a | yes |
| <a name="input_feature_version"></a> [feature\_version](#input\_feature\_version) | Version of the feature | `string` | n/a | yes |
| <a name="input_logs_retention_days"></a> [logs\_retention\_days](#input\_logs\_retention\_days) | Number of days to retain platform ECS cluster logs | `number` | `30` | no |
| <a name="input_org"></a> [org](#input\_org) | Name of the organization | `string` | n/a | yes |
| <a name="input_project"></a> [project](#input\_project) | Name of the project | `string` | n/a | yes |
| <a name="input_region"></a> [region](#input\_region) | Region where the platform ECS cluster will be deployed | `string` | n/a | yes |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v2.0.0` (2026-09-11)

- :twisted_rightwards_arrows:**[PR #154](https://github.com/fabricetriboix/eurus-aws/pull/154)** - fix(ecs-plf)!: Use new TF bucket

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#154 -->

## `v1.0.0` (2026-09-10)

- :twisted_rightwards_arrows:**[PR #141](https://github.com/fabricetriboix/eurus-aws/pull/141)** - fix(ecs-plf)!: Use latest version of `ecs-cluster` module

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#141 -->

## `v0.3.2` (2026-09-10)

- :twisted_rightwards_arrows:**[PR #139](https://github.com/fabricetriboix/eurus-aws/pull/139)** - fix(ecs-plf): Rename `log_retention_days` to `logs_retention_days`
- fix(ecs-plf): Rename `log_retention_days` to `logs_retention_days`<br><br>BREAKING CHANGE
- fix(ecs-plf): Fix incorrect tag

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#139 -->

## `v0.3.1` (2026-08-29)

- :twisted_rightwards_arrows:**[PR #127](https://github.com/fabricetriboix/eurus-aws/pull/127)** - fix(ecs-plf): Standardise tags for the `ecs-plf` feature

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#127 -->

## `v0.3.0` (2026-07-14)

- :twisted_rightwards_arrows:**[PR #98](https://github.com/fabricetriboix/eurus-aws/pull/98)** - fix(tags): Leverage `default_tags` feature of the AWS provider

## `v0.2.0` (2026-07-14)

- :twisted_rightwards_arrows:**[PR #96](https://github.com/fabricetriboix/eurus-aws/pull/96)** - fix(tags): Add feature version as an AWS tag
- fix(tags): `version` is a reserved variable name for module
- fix(tags): Fix bugs in TG code

## `v0.1.3` (2026-07-10)

- :twisted_rightwards_arrows:**[PR #92](https://github.com/fabricetriboix/eurus-aws/pull/92)** - fix(ecs): Use module-ecs-cluster-v0.1.3

## `v0.1.2` (2026-07-10)

- :twisted_rightwards_arrows:**[PR #90](https://github.com/fabricetriboix/eurus-aws/pull/90)** - fix(ecs): Fix bug in ecs-cluster module
- fix(ecs): Temporarily use branches

## `v0.1.1` (2026-07-10)

- :twisted_rightwards_arrows:**[PR #88](https://github.com/fabricetriboix/eurus-aws/pull/88)** - fix(ecs): Use module-ecs-cluster-v0.1.1
- bugfix
- fix(ecs): Use latest ecs-cluster module

## `v0.1.0` (2026-07-10)

- :twisted_rightwards_arrows:**[PR #85](https://github.com/fabricetriboix/eurus-aws/pull/85)** - feat(ecs): Add ECS cluster feature
- feat(ecs): Add ecs-plf feature
- feat(ecs): Fix TF code
- feat(ecs): Address review comments