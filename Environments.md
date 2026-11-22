# Environments

Six Terraform roots — three per platform — each a **separate state file, one independent cluster**.

```
environments/
├── local/
│   ├── development/
│   ├── staging/
│   └── production/
└── remote/
    ├── development/
    ├── staging/
    └── production/
```

## Platform Separation

| Platform | Directory | Provider | Module | Network |
|----------|-----------|----------|--------|---------|
| **Local** | `environments/local/*` | `dmacvicar/libvirt` | `libvirt_vm` | NAT `192.168.200.0/24` |
| **Remote** | `environments/remote/*` | `telmate/proxmox` | `qm_vm` | Bridged `vmbr0` `192.168.100.0/24` |

## One Platform × One Environment at a Time

VM names and IPs are **identical across environments within a platform** on purpose: `tf.sh`, the Tailscale hostnames, and the Kubernetes node names all rely on them.

```
./tf.sh local development apply   # local development cluster
./tf.sh local development destroy
./tf.sh local staging apply       # then local staging cluster
```

**Rule:** Destroy current environment before switching — even across platforms.

## Environment Selection

`tf.sh` takes an optional leading platform + environment name:

```bash
./tf.sh local development apply
./tf.sh remote staging destroy
./tf.sh local production plan

# Or via env vars (CI/automation):
TF_PLATFORM=local TF_ENV=production ./tf.sh apply
TF_PLATFORM=remote TF_ENV=development ./tf.sh validate
```

Default platform: `local`. Default environment: `development`.

## Identical Root Structure

Every environment root has **byte-identical structure** (5 files), differing only in:
- `backend.tf` → `key` (state path)
- `variables.tfvars` → platform-specific values (IPs, VM names, etc.)

| File | Purpose |
|------|---------|
| `backend.tf` | terraform{} required_version/providers, backend "s3" config |
| `variables.tf` | Variable declarations with defaults |
| `variables.tfvars` | Variable values for this env |
| `outputs.tf` | Output definitions |
| `main.tf` | Module calls only (3× `libvirt_vm` or 3× `qm_vm`) |

### Local `variables.tfvars` Example
```hcl
platform         = "local"
vm_cp_01_name    = "rke2-lbvrt-cp-01"
vm_wk_01_name    = "rke2-lbvrt-wk-01"
vm_wk_02_name    = "rke2-lbvrt-wk-02"
vm_cp_01_ip      = "192.168.200.210"
vm_wk_01_ip      = "192.168.200.211"
vm_wk_02_ip      = "192.168.200.212"
network_name     = "local"
libvirt_uri      = "qemu:///system"
```

### Remote `variables.tfvars` Example
```hcl
platform         = "remote"
vm_cp_01_name    = "rke2-qm-cp-01"
vm_wk_01_name    = "rke2-qm-wk-01"
vm_wk_02_name    = "rke2-qm-wk-02"
vm_cp_01_ip      = "192.168.100.210"
vm_wk_01_ip      = "192.168.100.211"
vm_wk_02_ip      = "192.168.100.212"
pm_node          = "danel"
pm_storage       = "local-lvm"
pm_bridge        = "vmbr0"
```

## State Isolation

Each environment gets its own state file in Floci:

| Platform | Environment | State Key |
|----------|-------------|-----------|
| local | development | `local/development/terraform.tfstate` |
| local | staging | `local/staging/terraform.tfstate` |
| local | production | `local/production/terraform.tfstate` |
| remote | development | `remote/development/terraform.tfstate` |
| remote | staging | `remote/staging/terraform.tfstate` |
| remote | production | `remote/production/terraform.tfstate` |

No state sharing between environments — destroy one before applying another.

## Backward Compatibility Symlinks

For muscle memory, symlinks exist at repo root:
```
environments/development -> environments/local/development
environments/staging -> environments/local/staging
environments/production -> environments/local/production
```

These point to **local** environments by default. Use explicit `TF_PLATFORM=remote` or `./tf.sh remote <env>` for Proxmox.

## Related Pages

- [[Home]] — overview, quick start, naming convention
- [[Operations]] — `tf.sh` lifecycle, VM access, Tailscale, troubleshooting
- [[Prerequisites-Local]] — libvirt setup
- [[Prerequisites-Remote]] — Proxmox setup