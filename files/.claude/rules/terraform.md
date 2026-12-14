---
paths:
  - "**/*.tf"
  - "**/*.tftpl"
---

# Terraform

## Rule of three: shared gates become a submodule

When three or more resources repeat the same gate — `count = var.x ? 1 : 0`, the same `for_each`, the same `var.x == null ? 0 : 1` — they belong in a submodule, gated once at the call site:

```hcl
module "virtual_gateways" {
  source = "./modules/virtual-gateways"
  count  = var.virtual_gateways ? 1 : 0
  # ...
}
```

Check for this before adding another gated resource to a file, not after review flags it.

When extracting:

- The module gets its own directory under the repo's existing `modules/` layout, with its templates and a `README.md` holding the rationale and accepted risks (see code-comments rule for what stays in the `.tf` file).
- Pass in what it needs from root (name prefix, region, account ID, ARNs) as variables; leave shared resources in root and pass their ARNs in.
- Root outputs become `one(module.<name>[*].<output>)`.
- Update anything that names the old file path: READMEs, variable descriptions, `locals.tf` comments, retirement steps.
- Resource addresses change. Add `moved` blocks for anything in state, or confirm with a plan that nothing is, before apply.
