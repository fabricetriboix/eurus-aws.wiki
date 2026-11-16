# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "feature_networking" {
  source = "git::https://github.com/fabricetriboix/eurus-aws.git?ref=feature-networking-v2.0.1"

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

No modules.

## Resources

No resources.

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_flow_logs_cfg"></a> [flow\_logs\_cfg](#input\_flow\_logs\_cfg) | Flow logs configuration | <pre>object({<br/>    enabled        = optional(bool, true)<br/>    retention_days = optional(number, 30)<br/>  })</pre> | n/a | yes |
| <a name="input_region_cfgs"></a> [region\_cfgs](#input\_region\_cfgs) | List of regional configurations | <pre>list(object({<br/>    cidr                              = string<br/>    secondary_cidrs                   = optional(list(string))<br/>    enable_dhcp_options               = optional(bool, false)<br/>    dhcp_options_domain_name          = optional(string)<br/>    dhcp_options_domain_name_servers  = optional(list(string))<br/>    dhcp_options_ntp_servers          = optional(list(string))<br/>    dhcp_options_netbios_name_servers = optional(list(string))<br/>    dhcp_options_netbios_node_type    = optional(number)<br/>    availability_zones                = list(string)<br/>    egress_subnets                    = optional(list(string))<br/>    platform_subnets                  = list(string)<br/>  }))</pre> | n/a | yes |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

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