# AstroLumina-Terraform Wiki

Infrastructure as code for the **RKE2 Kubernetes cluster** (1 control plane +
2 workers) running as KVM/QEMU virtual machines on local libvirt. This is
the actual production home of the AstroLumina platform — everything else
(The AWS labs, the Library modules) exists so that what is composed and
applied here has first been proven locally, dozens of times.

## What lives here

Thin **environment roots** only — identical `main.tf` files plus one
`terraform.tfvars` per environment — composing the single-VM
[`kvm_vm` module from AstroLumina-Terraform-Library](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library)
(consumed over `git::`). No AWS provider anywhere: the provider here is
`dmacvicar/libvirt` (~> 0.9).

```
AstroLumina-Terraform/
├── environments/
│   ├── development/      # Small cluster (own state file)
│   │   ├── main.tf       # Thin root: provider + module call + outputs
│   │   └── terraform.tfvars
│   ├── staging/          # Own state file; main.tf byte-identical to development's
│   └── production/       # Own state file; main.tf byte-identical to development's
├── tf.sh                 # Helper script (init, apply, destroy, start, stop, ips, …)
├── configs/
│   ├── network-default.xml   # libvirt network + DHCP reservations (KVM/QEMU only)
│   └── ssh_config            # SSH aliases (rke2-cp-01, rke2-worker-01/02)
└── (terraform.tfstate* at the repo root are legacy — see the adoption note in [[Environments]])
```

## Pages

| Page | What it covers |
| --- | --- |
| [[Environments]] | The three roots, one-environment-at-a-time, sizing, labeling, fixed IPs, remote state |
| [[Operations]] | `tf.sh` lifecycle, VM access, Tailscale, split-DNS sync, 9p share, troubleshooting, state-safety rules, CI validation |
| [[Terragrunt]] | What Terragrunt adds to Terraform, when it helps, and how it differs from this repository's current workflow |

## Related

- [AstroLumina-Kubernetes](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Kubernetes) — the Kustomize manifests this cluster runs; shared read-only into every VM via 9p (see [[Operations]]).
- [AstroLumina-Terraform-Library](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library) — the `kvm_vm` and AWS modules (the AWS/Floci learning track lives in the [AstroLumina-AWS wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-AWS/wiki)).
- [AstroLumina-Ansible](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Ansible) — RKE2 configuration on top of these VMs.
- [.github wiki — Org governance](https://github.com/AstroLumina-Rise-n-Shine/.github/wiki/Org-Governance) — settings and ruleset standards that govern this repo.

## Golden rules (short version; details in [[Environments]] / [[Operations]])

1. **One environment at a time** on the single laptop — destroy the current
   one before applying another (names, MACs and IPs are identical in every
   environment on purpose).
2. **State lives remotely** (Floci-emulated S3 with S3-native locking) —
   each environment has its own state key; CI never touches the backend.
3. **All changes via PR**; CI runs `terraform fmt`, `validate`,
   TFLint, Trivy, ShellCheck and Gitleaks — no `apply`.
