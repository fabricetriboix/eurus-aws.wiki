# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "module_networking" {
  source = "git::https://github.com/fabricetriboix/eurus-aws.git?ref=module-networking-v1.0.0"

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

## Resources

| Name | Type |
|------|------|
| [aws_cloudwatch_log_group.flow_logs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_log_group) | resource |
| [aws_default_security_group.default](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/default_security_group) | resource |
| [aws_flow_log.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/flow_log) | resource |
| [aws_iam_policy.flow_logs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_policy) | resource |
| [aws_iam_role.flow_log_role](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role_policy_attachment.flow_logs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [aws_route_table.egress](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route_table) | resource |
| [aws_route_table.platform](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route_table) | resource |
| [aws_route_table_association.egress](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route_table_association) | resource |
| [aws_route_table_association.platform](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route_table_association) | resource |
| [aws_subnet.egress](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/subnet) | resource |
| [aws_subnet.platform](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/subnet) | resource |
| [aws_vpc.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc) | resource |
| [aws_vpc_dhcp_options.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc_dhcp_options) | resource |
| [aws_vpc_dhcp_options_association.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc_dhcp_options_association) | resource |
| [aws_vpc_ipv4_cidr_block_association.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc_ipv4_cidr_block_association) | resource |
| [aws_iam_policy_document.flow_logs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.flow_logs_assume_role](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_cfg"></a> [cfg](#input\_cfg) | Networking configuration | <pre>object({<br/>    cidr                              = string<br/>    secondary_cidrs                   = optional(list(string))<br/>    enable_dhcp_options               = optional(bool, false)<br/>    dhcp_options_domain_name          = optional(string)<br/>    dhcp_options_domain_name_servers  = optional(list(string))<br/>    dhcp_options_ntp_servers          = optional(list(string))<br/>    dhcp_options_netbios_name_servers = optional(list(string))<br/>    dhcp_options_netbios_node_type    = optional(number)<br/>    availability_zones                = list(string)<br/>    egress_subnets                    = optional(list(string))<br/>    platform_subnets                  = list(string)<br/>  })</pre> | n/a | yes |
| <a name="input_env"></a> [env](#input\_env) | Name of the environment this module will be deployed to (eg: dev, stg, prd) | `string` | n/a | yes |
| <a name="input_feature_version"></a> [feature\_version](#input\_feature\_version) | Version of the feature | `string` | n/a | yes |
| <a name="input_flow_logs_cfg"></a> [flow\_logs\_cfg](#input\_flow\_logs\_cfg) | Flow logs configuration | <pre>object({<br/>    enabled        = optional(bool, true)<br/>    retention_days = optional(number, 30)<br/>  })</pre> | n/a | yes |
| <a name="input_org"></a> [org](#input\_org) | Name of the organization | `string` | n/a | yes |
| <a name="input_project"></a> [project](#input\_project) | Name of the project | `string` | n/a | yes |
| <a name="input_region"></a> [region](#input\_region) | Region where the CodeArtifact domain will be configured | `string` | n/a | yes |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-11-16)

- :twisted_rightwards_arrows:**[PR #187](https://github.com/fabricetriboix/eurus-aws/pull/187)** - feat(networking)!: Force major version increment

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#187 -->

## `v0.1.0` (2026-11-16)

- :twisted_rightwards_arrows:**[PR #185](https://github.com/fabricetriboix/eurus-aws/pull/185)** - feat(networking): Make `networking` multi-region
- feat(networking): Add `networking` module
- feat(networking): Fix bugs in TG and TF code
- feat(networking): Fix error in TF code in `networking` module
- feat(networking): Fix error in TF code

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#185 -->