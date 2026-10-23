# Environments

Three Terraform roots — `environments/development`, `environments/staging`,
`environments/production` — each a **separate state file, one independent
cluster**. Structure and rules come from the root
[README](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform/blob/main/README.md)
and the environment files themselves.

## One environment at a time

VM names, MACs and LAN IPs are **identical in every environment on
purpose**: `tf.sh`, the Tailscale hostnames and the Kubernetes node names
all rely on them. A single laptop runs **one environment at a time** —
destroy the current one before applying another:

```bash
./tf.sh destroy          # development (default)
./tf.sh staging apply    # then staging
```

`tf.sh` takes an optional leading environment name (`development` default,
or `TF_ENV` for silent automation): `./tf.sh production apply`,
`./tf.sh staging destroy`.

## The roots are intentionally identical

Every `environments/<env>/main.tf` is **byte-identical except the backend
`key`** — shared logic lives in the Library `kvm_vm` module. Only the
`terraform.tfvars` next to it differs per environment, so a module or
provider change is made once and lands in all three at once (see the
header comment in
[`environments/development/main.tf`](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform/blob/main/environments/development/main.tf)).

> **Note on current values:** the root README's VM-specifications table
> describes the *intended* per-env growth (3/4/6 GB control plane, 2/3/4 GB
> workers). The `terraform.tfvars` files — the values actually applied —
> currently carry **the same small sizing in all three environments**
> (staging and production tfvars explicitly say "same small sizing as
> development … laptop safety"). The table below reflects the tfvars.

## Applied sizing (from `terraform.tfvars`, the source of truth)

| Variable | development | staging | production |
| --- | --- | --- | --- |
| `environment` label | `development` | `staging` | `production` |
| `cp_vcpu` | 2 | 2 | 2 |
| `cp_memory_mb` | 3072 | 3072 | 3072 |
| `cp_disk_gb` | 30 | 30 | 30 |
| `worker_vcpu` | 2 | 2 | 2 |
| `worker_memory_mb` | 4096 | 4096 | 4096 |
| `worker_disk_gb` | 30 | 30 | 30 |

Node layout (identical across environments):

| Node | vCPU | RAM | Disk | Role |
| --- | --- | --- | --- | --- |
| `rke2-cp-01` | 2 | varies by tfvars | varies by tfvars | Control Plane (RKE2 server) |
| `rke2-worker-01` | 2 | varies by tfvars | varies by tfvars | Worker (RKE2 agent) |
| `rke2-worker-02` | 2 | varies by tfvars | varies by tfvars | Worker (RKE2 agent) |

## Environment labeling travels as data

Because names/MACs/IPs can't differ between environments, the env is
stamped on the guest: each `terraform.tfvars` sets `environment`, every VM
module call receives it, and the guest carries it at
`/etc/astrolumina-environment` (alongside the role/cluster tags):

```bash
ssh <vm> -- cat /etc/astrolumina-environment
```

or read the `labels` output after apply. (The EKS example in the Library
repo labels natively with AWS tags instead — same idea, different mechanism;
see the [AstroLumina-AWS wiki](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-AWS/wiki).)

## Fixed addressing (KVM/QEMU only)

DHCP reservations are defined in `configs/network-default.xml`:

| VM | MAC Address | Fixed IP |
| --- | --- | --- |
| rke2-cp-01 | 52:54:00:a1:b2:c3 | 192.168.122.10 |
| rke2-worker-01 | 52:54:00:d1:e2:f3 | 192.168.122.11 |
| rke2-worker-02 | 52:54:00:aa:bb:cc | 192.168.122.12 |

These static IPs are the **addressing ground truth** used by every `tf.sh`
command; `virsh net-dhcp-leases` output is display-only because the lease
table keeps stale entries across rebuilds.

## Remote state: Floci-emulated S3 + S3-native locking

State safety is the design center of the environment split:

- Each environment keeps its state in the **Floci-emulated S3 backend**:
  bucket `astrolumina-terraform-state` (versioning on), one object per
  environment (`development/terraform.tfstate`, …).
- Locking is **S3-native** (`use_lockfile = true`, `.tflock` objects via
  conditional writes — requires Terraform >= 1.10). The old shared DynamoDB
  lock table `terraform-state-locks` is gone; `tf.sh` removes it when
  found, and lock IDs are per state key, so the three environments never
  block each other anyway.
- The two backend resources are created automatically by
  `./tf.sh [env] init` (idempotent), which **fails loudly when Floci is not
  running**. Locking is proven end-to-end (concurrent runs serialize; a
  crashed run leaves no stale lock behind). Verify with the `.tflock`
  objects next to each state key in the S3 bucket.
- **Source gap (root README vs code):** the root README's "Remote state"
  section still describes locking via a DynamoDB table
  `terraform-state-locks` and its `dynamodb scan` verification command;
  the actual backend in every `main.tf` uses S3-native locking
  (`use_lockfile = true`) and `tf.sh` **deletes** any leftover DynamoDB
  lock table it finds. Terraform >= 1.10 is required for `.tflock`
  locking; the stale README text should be cleaned up as part of the
  docs-cleanup pass. CI runs `init -backend=false`, so no Floci is needed
  there and no pipeline can touch state or locks.
- **No AWS provider here.** The S3 backend is Floci-emulated S3 for local
  state management; the only Terraform provider this repo itself declares
  is `dmacvicar/libvirt` (~> 0.9).

## Legacy single-root state (one-time adoption)

The cluster built by the old single-root layout was tracked by
`terraform.tfstate` at the repo root. The `development` environment keeps
the exact same module addresses (`module.rke2_control_plane`, …), so
adopting the live VMs was a file copy — no `state mv` needed:

```bash
cp terraform.tfstate* environments/development/
cd environments/development
terraform init -migrate-state   # uploads the local state into the S3 backend
terraform plan                  # must show no changes
```

`staging` and `production` started with fresh state files. Keep the root
`terraform.tfstate*` files until the adoption is verified, then delete them.

## Variables every root takes

Declared in each `main.tf`, filled by `terraform.tfvars` (or `TF_VAR_*`):

- `ssh_pub_key`, `ssh_password` (cloud-init hashes it; default `ubuntu`)
- `k8s_repo_host_path` — 9p share of the sibling `AstroLumina-Kubernetes`
  repo (`null` = sibling repo, `""` disables; see [[Operations]])
- `tailscale_auth_key` (sensitive, empty disables Tailscale), `tailscale_suffix`
  (MagicDNS suffix for stable VM hostnames)
- `environment` — the label explained above
- `cp_vcpu`, `cp_memory_mb`, `cp_disk_gb`, `worker_vcpu`,
  `worker_memory_mb`, `worker_disk_gb`

Credentials and tokens come from the OS environment at runtime (`tf.sh`
forwards them as `TF_VAR_*`) and are **never committed**.
