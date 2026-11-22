# What is Terragrunt?

Terragrunt is a thin orchestration and configuration layer that runs Terraform
or OpenTofu for you. It does **not** replace Terraform: Terraform still
initializes providers, builds the dependency graph, creates the plan, and
applies resources. Terragrunt helps organize many related Terraform roots and
share configuration between them.

## Why teams add it

Without Terragrunt, each environment and component often repeats backend,
provider, and module configuration. Terragrunt can:

- keep shared backend and provider settings in parent configuration files;
- pass common inputs to child Terraform roots;
- describe dependencies between separate roots and pass their outputs onward;
- run a command across a deliberately selected set of roots.

Each component still has its own Terraform state and plan. Terragrunt does not
make separate states into one transaction, and a dependency declaration is not
a replacement for reviewing the plans.

## Typical layout

```text
live/
├── terragrunt.hcl                 # shared remote-state / provider config
├── development/
│   ├── network/terragrunt.hcl     # source + environment inputs
│   └── application/terragrunt.hcl # depends on network outputs
└── staging/
    ├── network/terragrunt.hcl
    └── application/terragrunt.hcl
```

The `live` tree contains small Terragrunt configuration files. Reusable
Terraform modules are kept separately. A child configuration can include
shared settings and declare dependencies on other roots:

```hcl
include "root" {
  path = find_in_parent_folders()
}

terraform {
  source = "git::https://example.invalid/infra-modules.git//network?ref=1.2.3"
}

inputs = {
  environment = "development"
}
```

The example is illustrative; use a real, reviewed module source and pin it to
an immutable tag or commit in a working configuration.

## Execution model

```mermaid
flowchart TD
    A["Terragrunt configuration"] --> B["Resolve includes, inputs,<br/>sources and dependencies"]
    B --> C["Select one Terraform root<br/>or an explicit stack"]
    C --> D["Terraform init / plan"]
    D --> E{"Reviewed plan"}
    E -->|approved| F["Terraform apply"]
    E -->|not approved| G["Stop; change config or inputs"]
    H["Sibling root outputs"] --> B
```

For a single root, commands resemble Terraform:

```bash
terragrunt init
terragrunt plan
terragrunt apply
```

For multiple roots, Terragrunt provides stack-oriented commands such as
`terragrunt run --all plan`. Review the selected directories and the resulting
plans before using an all-roots apply; a multi-root operation can change more
than one independent state.

## Terraform vs. Terragrunt

| Concern | Terraform | Terragrunt |
| --- | --- | --- |
| Providers, resources, plans and state operations | Core engine | Invokes Terraform/OpenTofu |
| Reusable infrastructure | Modules | Selects and supplies modules |
| Shared backend/provider configuration | Supported, but often repeated across roots | Can generate or inherit shared configuration |
| Multiple independent roots | Run each root separately | Can coordinate selected roots and dependencies |
| State locking | Backend/provider capability | Still provided by the Terraform backend |

Terragrunt is most useful when there are many environment/component roots and
repeated configuration is becoming difficult to keep consistent. For a small
configuration, the extra tool and conventions may cost more than they save.

## Does this repository use Terragrunt?

**No.** This repository currently uses plain Terraform roots under
`environments/local/{development,staging,production}` and
`environments/remote/{development,staging,production}`, with
[`tf.sh`](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform/blob/main/tf.sh)
selecting one platform × one environment at a time.

Those roots compose the **`libvirt_vm`** module (local) and **`qm_vm`** module
(remote) from [AstroLumina-Terraform-Library](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library)
and keep separate state files in Floci (S3-compatible backend); there are no
`terragrunt.hcl` files. See [[Environments]] and [[Operations]] for the actual
workflow.

That is intentional: these are six small, similar roots (3 per platform), and
`tf.sh` already provides a clear safety boundary with platform-aware commands,
pre-flight checks, and state isolation. Terragrunt could be reconsidered if
the infrastructure grows into many independently managed components, but
introducing it now would add a second orchestration layer without a demonstrated
need.

## Safe adoption checklist

1. Keep Terraform modules separate from the live environment configuration.
2. Use a distinct state key for every environment and component.
3. Pin module sources; avoid floating branches or version ranges.
4. Declare dependencies only when one root genuinely needs another root's
   outputs.
5. Run and review a plan for each affected root before applying.
6. Do not assume an all-roots command is atomic; partial success can leave
   separate states at different points.

## Further reading

- [[Environments]] — the current environment and state layout (dual-platform)
- [[Operations]] — `tf.sh`, state-safety rules, and validation
- [[Prerequisites-Local]] — libvirt setup
- [[Prerequisites-Remote]] — Proxmox setup
- [Terragrunt documentation](https://terragrunt.gruntwork.io/docs/)