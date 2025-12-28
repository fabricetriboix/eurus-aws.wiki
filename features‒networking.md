# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "features_networking" {
  source = "git::https://github.com/fabricetriboix/eurus-aws.git?ref=features-networking-v0.3.1"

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
| <a name="module_vpc"></a> [vpc](#module\_vpc) | git::https://github.com/fabricetriboix/terraform-aws-vpc.git | master |

## Resources

No resources.

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_availability_zones"></a> [availability\_zones](#input\_availability\_zones) | List of availability zones where to deploy the VPC | `list(string)` | n/a | yes |
| <a name="input_cidr"></a> [cidr](#input\_cidr) | CIDR for the VPC | `string` | n/a | yes |
| <a name="input_env"></a> [env](#input\_env) | Name of the environment this VPC will be deployed to (eg: dev, stg, prd) | `string` | n/a | yes |
| <a name="input_db_subnet_bits"></a> [db\_subnet\_bits](#input\_db\_subnet\_bits) | Number of bits to use for the database subnet CIDRs | `number` | `8` | no |
| <a name="input_internal_subnet_bits"></a> [internal\_subnet\_bits](#input\_internal\_subnet\_bits) | Number of bits to use for the internal subnet CIDRs. Internal subnets are routable only within the VPC itself. | `number` | `8` | no |
| <a name="input_private_subnet_bits"></a> [private\_subnet\_bits](#input\_private\_subnet\_bits) | Number of bits to use for the private subnet CIDRs | `number` | `8` | no |
| <a name="input_public_subnet_bits"></a> [public\_subnet\_bits](#input\_public\_subnet\_bits) | Number of bits to use for the public subnet CIDRs | `number` | `8` | no |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v0.3.1` (2025-12-28)

- :twisted_rightwards_arrows:**[PR #15](https://github.com/fabricetriboix/eurus-aws/pull/15)** - feat(bootstrap): Fix errors in bootstrap TF module, add bootstrap unit
- Skip checkov false positives

## `v0.3.0` (2025-12-10)

- :twisted_rightwards_arrows:**[PR #11](https://github.com/fabricetriboix/eurus-aws/pull/11)** - fix(ci): Try to release a new version of the networking feature

## `v0.2.0` (2025-12-02)

- :twisted_rightwards_arrows:**[PR #8](https://github.com/fabricetriboix/eurus-aws/pull/8)** - feat(ci): Add checkov
- feat(features): Add networking feature
- add checkov
- Merge branch 'main' into feat/networking-feature
- fix

## `v0.1.0` (2025-11-27)

- :twisted_rightwards_arrows:**[PR #7](https://github.com/fabricetriboix/eurus-aws/pull/7)** - feat(features): Add networking feature
- trigger pipeline
- cleanup