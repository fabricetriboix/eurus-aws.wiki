# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "bootstrap_nonprod" {
  source = "git::https://github.com/fabricetriboix/eurus-aws.git?ref=bootstrap-nonprod-v0.2.1"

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
| <a name="module_bootstrap"></a> [bootstrap](#module\_bootstrap) | git::https://github.com/fabricetriboix/eurus-aws.git | module-bootstrap-v0.1.2 |

## Resources

No resources.

## Inputs

No inputs.

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v0.2.1` (2025-12-29)

- :twisted_rightwards_arrows:**[PR #27](https://github.com/fabricetriboix/eurus-aws/pull/27)** - fix(bootstrap): Add TG & useful tags
- fix(bootstrap): Add TG and useful tags

## `v0.2.0` (2025-12-29)

- :twisted_rightwards_arrows:**[PR #26](https://github.com/fabricetriboix/eurus-aws/pull/26)** - feat(bootstrap): Deploy to nonprod
- feat(bootstrap): Depoy to nonprod

## `v0.1.3` (2025-12-29)

- :twisted_rightwards_arrows:**[PR #24](https://github.com/fabricetriboix/eurus-aws/pull/24)** - fix(bootstrap): Use bootstrap module with fixes

## `v0.1.2` (2025-12-29)

- :twisted_rightwards_arrows:**[PR #17](https://github.com/fabricetriboix/eurus-aws/pull/17)** - fix(bootstrap): Fix bootstrap module version
- Merge branch 'main' into fix/bootstrap-version
- fix

## `v0.1.1` (2025-12-28)

- :twisted_rightwards_arrows:**[PR #22](https://github.com/fabricetriboix/eurus-aws/pull/22)** - fix(tags): Make TF tags better

## `v0.1.0` (2025-12-28)

- :twisted_rightwards_arrows:**[PR #15](https://github.com/fabricetriboix/eurus-aws/pull/15)** - feat(bootstrap): Fix errors in bootstrap TF module, add bootstrap unit
- wip
- add
- Skip checkov false positives