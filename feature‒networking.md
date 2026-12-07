# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "feature_networking" {
  source = "git::https://github.com/fabricetriboix/eurus-aws.git?ref=feature-networking-v2.2.0"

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
| <a name="module_vpc_flow_logs_bucket"></a> [vpc\_flow\_logs\_bucket](#module\_vpc\_flow\_logs\_bucket) | git::https://github.com/fabricetriboix/terraform-aws-s3-bucket.git | v5.15.4-1 |

## Resources

| Name | Type |
|------|------|
| [aws_default_security_group.default](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/default_security_group) | resource |
| [aws_flow_log.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/flow_log) | resource |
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
| [aws_caller_identity.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity) | data source |
| [aws_iam_policy_document.vpc_flow_logs_bucket](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_account_type"></a> [account\_type](#input\_account\_type) | Type of the account | `string` | n/a | yes |
| <a name="input_cidr"></a> [cidr](#input\_cidr) | CIDR for the VPC | `string` | n/a | yes |
| <a name="input_dhcp_options_domain_name"></a> [dhcp\_options\_domain\_name](#input\_dhcp\_options\_domain\_name) | Domain name for DHCP options | `string` | `null` | no |
| <a name="input_dhcp_options_domain_name_servers"></a> [dhcp\_options\_domain\_name\_servers](#input\_dhcp\_options\_domain\_name\_servers) | Domain name servers for DHCP options | `list(string)` | `null` | no |
| <a name="input_dhcp_options_netbios_name_servers"></a> [dhcp\_options\_netbios\_name\_servers](#input\_dhcp\_options\_netbios\_name\_servers) | NETBIOS name servers for DHCP options | `list(string)` | `null` | no |
| <a name="input_dhcp_options_netbios_node_type"></a> [dhcp\_options\_netbios\_node\_type](#input\_dhcp\_options\_netbios\_node\_type) | NETBIOS node type for DHCP options | `number` | `null` | no |
| <a name="input_dhcp_options_ntp_servers"></a> [dhcp\_options\_ntp\_servers](#input\_dhcp\_options\_ntp\_servers) | NTP servers for DHCP options | `list(string)` | `null` | no |
| <a name="input_egress_subnets"></a> [egress\_subnets](#input\_egress\_subnets) | Egress subnets for the VPC (optional, if set, must be the same length as the `platform_subnets` variable) | `list(string)` | `null` | no |
| <a name="input_enable_dhcp_options"></a> [enable\_dhcp\_options](#input\_enable\_dhcp\_options) | Enable DHCP options | `bool` | `false` | no |
| <a name="input_enable_flow_logs"></a> [enable\_flow\_logs](#input\_enable\_flow\_logs) | Enable flow logs | `bool` | `true` | no |
| <a name="input_env"></a> [env](#input\_env) | Name of the environment this module will be deployed to (eg: dev, stg, prd) | `string` | n/a | yes |
| <a name="input_feature_version"></a> [feature\_version](#input\_feature\_version) | Version of the feature | `string` | n/a | yes |
| <a name="input_flow_logs_retention_days"></a> [flow\_logs\_retention\_days](#input\_flow\_logs\_retention\_days) | How many days to keep flow logs file in S3 | `number` | `30` | no |
| <a name="input_org"></a> [org](#input\_org) | Name of the organization | `string` | n/a | yes |
| <a name="input_platform_subnets"></a> [platform\_subnets](#input\_platform\_subnets) | Platform subnets for the VPC | `list(string)` | n/a | yes |
| <a name="input_project"></a> [project](#input\_project) | Name of the project | `string` | n/a | yes |
| <a name="input_realm"></a> [realm](#input\_realm) | Name of the realm | `string` | n/a | yes |
| <a name="input_region"></a> [region](#input\_region) | Region where the VPC will be configured | `string` | n/a | yes |
| <a name="input_secondary_cidrs"></a> [secondary\_cidrs](#input\_secondary\_cidrs) | Secondary CIDRs for the VPC | `list(string)` | `null` | no |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v2.2.0` (2026-12-07)

- :twisted_rightwards_arrows:**[PR #200](https://github.com/fabricetriboix/eurus-aws/pull/200)** - feat(amg): Make the `amg` feature multi-region

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#200 -->

## `v2.1.0` (2026-12-04)

- :twisted_rightwards_arrows:**[PR #194](https://github.com/fabricetriboix/eurus-aws/pull/194)** - feat(networking): Make the `networking` feature multi-region
- feat(networking): Refactor `networking` feature
- feat(networking): Fix a few bugs
- feat(networking): Fix bugs in `networking` feature
- feat(networking): Fix permissions for VPC flow logs S3 bucket
- feat(networking): Change defaults to `null` for lists
- feat(networking): WIP
- feat(networking): Fix bugs in `networking` feature

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#194 -->

## `v2.0.1` (2026-11-16)

- :twisted_rightwards_arrows:**[PR #189](https://github.com/fabricetriboix/eurus-aws/pull/189)** - fix(networking): Use correct module version in feature `networking`

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#189 -->

## `v2.0.0` (2026-11-16)

- :twisted_rightwards_arrows:**[PR #187](https://github.com/fabricetriboix/eurus-aws/pull/187)** - feat(networking)!: Force major version increment

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#187 -->

## `v1.1.0` (2026-11-16)

- :twisted_rightwards_arrows:**[PR #185](https://github.com/fabricetriboix/eurus-aws/pull/185)** - feat(networking): Make `networking` multi-region
- feat(networking): Add `networking` module
- feat(networking): Adapt `networking` feature to multi-region
- feat(networking): Fix error in TG code
- feat(networking): Fix more bugs in TG code
- feat(networking): Fix bugs in TG and TF code
- feat(networking): Fix bug in TG code
- feat(networking): Try again to fix TG/TF error
- feat(networking): More fixes to TG code
- feat(networking): Make DHCP options optional
- feat(networking): More fixes
- feat(networking): Make more input optional

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#185 -->

## `v1.0.0` (2026-09-11)

- :twisted_rightwards_arrows:**[PR #151](https://github.com/fabricetriboix/eurus-aws/pull/151)** - fix(networking)!: Use new TF bucket & bump major version

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#151 -->

## `v0.6.2` (2026-09-11)

- :twisted_rightwards_arrows:**[PR #145](https://github.com/fabricetriboix/eurus-aws/pull/145)** - fix(networking): Use new TF bucket
- Fix tags

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#145 -->

## `v0.6.1` (2026-08-29)

- :twisted_rightwards_arrows:**[PR #124](https://github.com/fabricetriboix/eurus-aws/pull/124)** - fix(networking): Standardise tags for the `networking` feature
- fix(networking): Add `region` variable

<!-- techpivot/terraform-module-releaser:release-pr:1:fabricetriboix/eurus-aws#124 -->

## `v0.6.0` (2026-07-14)

- :twisted_rightwards_arrows:**[PR #98](https://github.com/fabricetriboix/eurus-aws/pull/98)** - fix(tags): Leverage `default_tags` feature of the AWS provider

## `v0.5.0` (2026-07-14)

- :twisted_rightwards_arrows:**[PR #96](https://github.com/fabricetriboix/eurus-aws/pull/96)** - fix(tags): Add feature version as an AWS tag
- fix(tags): Also set feature version tag for the `networking` feature
- fix(tags): Fix bug in TG code
- fix(tags): Address review comments

## `v0.4.1` (2026-07-05)

- :twisted_rightwards_arrows:**[PR #82](https://github.com/fabricetriboix/eurus-aws/pull/82)** - fix(networking): Add platform subnets
- fix(networking): Propagate platform_subnets value

## `v0.4.0` (2026-07-04)

- :twisted_rightwards_arrows:**[PR #75](https://github.com/fabricetriboix/eurus-aws/pull/75)** - feat(dev): Deploy networking in dev
- feat(dev): Allow no secondary CIDR for VPCs

## `v0.3.0` (2026-06-18)

- :twisted_rightwards_arrows:**[PR #65](https://github.com/fabricetriboix/eurus-aws/pull/65)** - fix(ci): Add ability to remove a feature from a deployed environment

## `v0.2.1` (2026-04-12)

- :twisted_rightwards_arrows:**[PR #50](https://github.com/fabricetriboix/eurus-aws/pull/50)** - fix(vpc): Add explicit dependency

## `v0.2.0` (2026-04-09)

- :twisted_rightwards_arrows:**[PR #31](https://github.com/fabricetriboix/eurus-aws/pull/31)** - feat(features): Turn the networking feature into a Terragrunt unit
- Merge branch 'main' into feat/tg-networking
- wip
- Make github org and repo global variables
- fix typo
- Fix Terraform module path
- bugfix
- Rework backends
- Add missing locals
- Try to fix Terragrunt include/locals issues
- fix global
- use_lockfile
- fix
- fix
- more fixes
- fix bucket name for TF state files
- handle `null`
- Make decision related to VPC design for multi-tenancy
- Remove tenant-specific subnets + cleanup
- cleanup
- Add VPC default security group that blocks everything
- Add VPC flow logs
- bugfix
- skip useless checkov check
- TF fmt
- Add networking feature to stack
- feat(networking): Address review comments

## `v0.1.0` (2025-12-28)

- :twisted_rightwards_arrows:**[PR #22](https://github.com/fabricetriboix/eurus-aws/pull/22)** - fix(tags): Make TF tags better