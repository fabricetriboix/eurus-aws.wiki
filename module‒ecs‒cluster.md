# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "module_ecs_cluster" {
  source = "git::https://github.com/fabricetriboix/eurus-aws.git?ref=module-ecs-cluster-v1.0.0"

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

| Name | Source | Version |
|------|--------|---------|
| <a name="module_key"></a> [key](#module\_key) | git::https://github.com/fabricetriboix/terraform-aws-kms.git | v4.1.1-1 |

## Resources

| Name | Type |
|------|------|
| [aws_cloudwatch_log_group.logs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_log_group) | resource |
| [aws_ecs_cluster.cluster](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecs_cluster) | resource |
| [aws_caller_identity.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_cluster_name_suffix"></a> [cluster\_name\_suffix](#input\_cluster\_name\_suffix) | The suffix of the ECS cluster name | `string` | n/a | yes |
| <a name="input_env"></a> [env](#input\_env) | Name of the environment this ECS cluster will be deployed to (eg: dev, stg, prd) | `string` | n/a | yes |
| <a name="input_extra_tags"></a> [extra\_tags](#input\_extra\_tags) | Extra tags to add to the ECS cluster | `map(string)` | `{}` | no |
| <a name="input_logs_retention_days"></a> [logs\_retention\_days](#input\_logs\_retention\_days) | The number of days to retain the logs of the ECS cluster | `number` | `365` | no |
| <a name="input_org"></a> [org](#input\_org) | The organization name | `string` | n/a | yes |
| <a name="input_project"></a> [project](#input\_project) | The project name | `string` | n/a | yes |
| <a name="input_region"></a> [region](#input\_region) | The region where the ECS cluster is located | `string` | n/a | yes |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-09-10)

- :twisted_rightwards_arrows:**[PR #140](https://github.com/fabricetriboix/eurus-aws/pull/140)** - fix(ecs-cluster)!: Bump major version to fix previous tag

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#140 -->

## `v0.1.4` (2026-09-10)

- :twisted_rightwards_arrows:**[PR #138](https://github.com/fabricetriboix/eurus-aws/pull/138)** - fix(ecs)!: Rename `log_retention_days` to `logs_retention_days`
- fix(ecs): Rename `log_retention_days` to `logs_retention_days`
- fix(ecs): Make checkov happy

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#138 -->

## `v0.1.3` (2026-07-10)

- :twisted_rightwards_arrows:**[PR #90](https://github.com/fabricetriboix/eurus-aws/pull/90)** - fix(ecs): Fix bug in ecs-cluster module

## `v0.1.2` (2026-07-10)

- :twisted_rightwards_arrows:**[PR #88](https://github.com/fabricetriboix/eurus-aws/pull/88)** - fix(ecs): Use module-ecs-cluster-v0.1.1
- fix(ecs): Fix bug in TF code

## `v0.1.1` (2026-07-10)

- :twisted_rightwards_arrows:**[PR #87](https://github.com/fabricetriboix/eurus-aws/pull/87)** - fix(ecs): Add validation on cluster_name_suffix

## `v0.1.0` (2026-07-10)

- :twisted_rightwards_arrows:**[PR #85](https://github.com/fabricetriboix/eurus-aws/pull/85)** - feat(ecs): Add ECS cluster feature
- feat(ecs): Skip irrelevant checkov error
- feat(ecs): Add ecs-plf feature
- feat(ecs): Fix errors in Terraform code
- feat(ecs): Fix another error in Tofu code
- feat(ecs): Fix other errors in Tofu code
- feat(ecs): Fix TF error
- feat(ecs): Allow CloudWatch Logs to use the KMS key
- feat(ecs): Minor improvements
- feat(ecs): Try to fix bug
- feat(ecs): Address review comments