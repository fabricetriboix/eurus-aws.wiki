# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "bootstrap_all" {
  source = "git::https://github.com/fabricetriboix/eurus-aws.git?ref=bootstrap-all-v0.1.0"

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

No inputs.

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v0.1.0` (2026-02-27)

- :twisted_rightwards_arrows:**[PR #36](https://github.com/fabricetriboix/eurus-aws/pull/36)** - feat(bootstrap): Use one boostrap unit for all accounts
- Adapt CI to new bootstrap