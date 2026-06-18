# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "feature_grafana" {
  source = "git::https://github.com/fabricetriboix/eurus-aws.git?ref=feature-grafana-v0.3.0"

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
| [aws_grafana_workspace.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/grafana_workspace) | resource |
| [aws_iam_role.grafana](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_policy_document.grafana_assume_role_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_env"></a> [env](#input\_env) | Name of the environment this VPC will be deployed to (eg: dev, stg, prd) | `string` | n/a | yes |
| <a name="input_org"></a> [org](#input\_org) | Name of the organization | `string` | n/a | yes |
| <a name="input_project"></a> [project](#input\_project) | Name of the project | `string` | n/a | yes |
| <a name="input_region"></a> [region](#input\_region) | Region where the Grafana workspace will be deployed | `string` | n/a | yes |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v0.3.0` (2026-06-18)

- :twisted_rightwards_arrows:**[PR #65](https://github.com/fabricetriboix/eurus-aws/pull/65)** - fix(ci): Add ability to remove a feature from a deployed environment

## `v0.2.1` (2026-05-15)

- :twisted_rightwards_arrows:**[PR #62](https://github.com/fabricetriboix/eurus-aws/pull/62)** - fix(grafana): Attach IAM role to Grafana

## `v0.2.0` (2026-05-14)

- :twisted_rightwards_arrows:**[PR #58](https://github.com/fabricetriboix/eurus-aws/pull/58)** - fix(grafana): Disable the Grafana feature by default

## `v0.1.0` (2026-05-14)

- :twisted_rightwards_arrows:**[PR #54](https://github.com/fabricetriboix/eurus-aws/pull/54)** - feat(grafana): Add Amazon Managed Grafana feature
- feat(grafana): Create the Grafana feature