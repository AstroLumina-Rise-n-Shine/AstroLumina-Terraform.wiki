# AstroLumina-Terraform Wiki

Infrastructure as code for the **RKE2 Kubernetes cluster** (1 control plane + 2 workers) running as virtual machines on two platforms:

- **Local (libvirt)** — KVM/QEMU on this laptop
- **Remote (Proxmox VE)** — Proxmox VE API at `192.168.100.200:8006`

Everything else (the library modules, AWS labs) exists so that what is composed and applied here has first been proven locally, dozens of times.

## What lives here

Thin **environment roots** only — split into platform-specific directories — composing the single-VM modules from [AstroLumina-Terraform-Library](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library) (consumed over `git::`):

| Module | Platform | Resource |
|--------|----------|----------|
| `libvirt_vm` | Local | `libvirt_domain` + `libvirt_volume` + `libvirt_cloudinit_disk` |
| `qm_vm` | Remote | `proxmox_vm_qemu` |

No AWS provider anywhere. Local uses `dmacvicar/libvirt` (~> 0.9); remote uses `telmate/proxmox` (>= 2.9.14).

```
AstroLumina-Terraform/
├── configs/
│   ├── local/
│   │   ├── network.xml     # libvirt NAT network "local" (192.168.200.0/24)
│   │   └── ssh_config      # SSH aliases for rke2-lbvrt-* VMs
│   └── remote/
│       └── ssh_config      # SSH aliases for rke2-qm-* VMs
├── environments/
│   ├── local/              # Local (libvirt) environments
│   │   ├── development/
│   │   ├── staging/
│   │   └── production/
│   └── remote/             # Remote (Proxmox) environments
│       ├── development/
│       ├── staging/
│       └── production/
└── tf.sh                   # Dual-platform helper script
```

Each environment root contains **5 files** (split from a single `main.tf`):
- `backend.tf`   — terraform{} block + provider configuration
- `variables.tf` — variable declarations with defaults
- `variables.tfvars` — variable values (renamed from `terraform.tfvars`)
- `outputs.tf`   — output definitions
- `main.tf`      — module calls only

## Quick Start

### Local (libvirt)
```bash
# 1. Install dependencies
sudo apt-get install -y qemu-system-x86 libvirt-daemon-system bridge-utils

# 2. Configure local network (one-time)
./tf.sh local recreate-network

# 3. Download Ubuntu ISO (one-time)
./tf.sh local init-images

# 4. Deploy
./tf.sh local development apply
```

### Remote (Proxmox)
```bash
# 1. Export required environment variables (see Prerequisites-Remote)
export PM_API_URL="https://192.168.100.200:8006/"
export PM_USER="root@pam"
export PM_PASSWD="<root-password>"
export PM_NODE="danel"
export PM_API_TOKEN_ID="root@pam!ProxmoxRoot=<UUID>"
export PM_API_TOKEN_SECRET="<api-token-secret>"

# 2. Pre-flight checks
./tf.sh remote development init-pve

# 3. One-time setup
./tf.sh remote development download-iso
./tf.sh remote development upload-iso
./tf.sh remote development create-template

# 4. Deploy
./tf.sh remote development apply
```

## VM Naming Convention

| Platform | Control Plane | Workers |
|----------|---------------|---------|
| **local** (libvirt) | `rke2-lbvrt-cp-01` | `rke2-lbvrt-wk-01`, `rke2-lbvrt-wk-02` |
| **remote** (Proxmox) | `rke2-qm-cp-01` | `rke2-qm-wk-01`, `rke2-qm-wk-02` |

## IP Addressing

| Platform | Subnet | Control Plane | Worker 1 | Worker 2 |
|----------|--------|---------------|----------|----------|
| **local** | 192.168.200.0/24 | .210 | .211 | .212 |
| **remote** | 192.168.100.0/24 | .210 | .211 | .212 |

Both use cloud-init to statically configure IPs; MAC-bound DHCP reservations are legacy fallback only.

## State Backend

**Floci** (S3-compatible) at `http://192.168.100.50:4566`, bucket `astrolumina-terraform-state`.
State keys: `local/<env>/terraform.tfstate` and `remote/<env>/terraform.tfstate`.

## Documentation

- [[Environments]] — environment layout, state isolation, platform separation
- [[Operations]] — `tf.sh` lifecycle, VM access, Tailscale, split-DNS, troubleshooting
- [[Prerequisites-Local]] — libvirt setup, network, images, SSH
- [[Prerequisites-Remote]] — Proxmox setup, API token, storage, bridge, template
- [[Terragrunt]] — why this repo doesn't use Terragrunt