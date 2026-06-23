# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "feature_amp" {
  source = "git::https://github.com/fabricetriboix/eurus-aws.git?ref=feature-amp-v0.1.0"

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

## Resources

| Name | Type |
|------|------|
| [aws_cloudwatch_log_group.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_log_group) | resource |
| [aws_prometheus_workspace.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/prometheus_workspace) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_env"></a> [env](#input\_env) | Name of the environment this Amazon Managed Prometheus workspace will be deployed to (eg: dev, stg, prd) | `string` | n/a | yes |
| <a name="input_org"></a> [org](#input\_org) | Name of the organization | `string` | n/a | yes |
| <a name="input_project"></a> [project](#input\_project) | Name of the project | `string` | n/a | yes |
| <a name="input_region"></a> [region](#input\_region) | Region where the Amazon Managed Prometheus workspace will be deployed | `string` | n/a | yes |
| <a name="input_log_retention_days"></a> [log\_retention\_days](#input\_log\_retention\_days) | Number of days to retain Amazon Managed Prometheus logs | `number` | `30` | no |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v0.1.0` (2026-06-23)

- :twisted_rightwards_arrows:**[PR #70](https://github.com/fabricetriboix/eurus-aws/pull/70)** - feat(amp): Add Amazon Managed Prometheus feature
- feat(amp): Silence checkov useless warning