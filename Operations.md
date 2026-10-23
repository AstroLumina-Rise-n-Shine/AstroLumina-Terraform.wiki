# Operations

Day-to-day operation of the RKE2/KVM Terraform root: the `tf.sh` lifecycle,
VM access, Tailscale and split-DNS, the read-only 9p share of the
Kubernetes manifests, troubleshooting, and the state-safety + CI validation
rules. Prerequisites and system requirements (libvirt packages, AppArmor
note, storage pool) are in the root
[README](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform/blob/main/README.md);
environment selection rules are in [[Environments]].

## First-time setup

```bash
sudo apt-get update
sudo apt-get install -y qemu-system-x86 libvirt-daemon-system \
    libvirt-clients bridge-utils terraform

kvm-ok && virt-host-validate          # virtualization check
./tf.sh init                          # base image + network + state backend + terraform init
```

`tf.sh init`:

1. Downloads the Ubuntu 24.04 server cloud image to
   `/var/lib/libvirt/images/` and converts it to QCOW2.
2. Ensures the libvirt network from `configs/network-default.xml`
   (DHCP reservations; can also be done manually with `virsh net-define`
   etc.).
3. Ensures the remote-state backend exists (idempotent; fails loudly when
   Floci or the AWS CLI are absent — see [[Environments]]).
4. Runs `terraform -chdir=environments/<env> init`.

With AppArmor enabled, libvirtd may refuse to start the VMs:
`sudo systemctl stop apparmor && sudo systemctl restart libvirtd`
(lab machine only).

## The `tf.sh` command set

`[env]` is `development` (default), `staging` or `production`. A leading
environment name is consumed as the selector; `TF_ENV` selects silently;
otherwise an interactive prompt asks. All Terraform runs go through
`-chdir=environments/<env>`, which holds that env's own state file.

| Command | What it does |
| --- | --- |
| `./tf.sh [env] init` | Base images, network, state backend, `terraform init` |
| `./tf.sh [env] apply` | Creates the VMs with fixed IPs (192.168.122.10/.11/.12); then waits for readiness and runs `dns-sync` |
| `./tf.sh [env] destroy` | Destroys all VMs |
| `./tf.sh start [timeout]` | Starts the VMs, waits for SSH per node (static IPs), verifies hostnames, then re-connects Tailscale where down |
| `./tf.sh stop` | Graceful shutdown of all VMs |
| `./tf.sh force-stop` | Force-stops (destroys) the VMs |
| `./tf.sh ips` | Shows DHCP leases (display-only) and VM status |
| `./tf.sh wait [timeout]` | Waits for cloud-init done + Tailscale up on all VMs (default 600 s) |
| `./tf.sh dns-sync` | Repoints `k8s.astrolumina.ro` split-DNS at worker-01's live tailnet IP |
| `./tf.sh status` | `virsh list --all` |
| `./tf.sh recreate-network` | Recreates the libvirt network (for new MACs) |

## Operational safety rails baked into `tf.sh`

- **Node identity is verified, never assumed.** On `start`, each reached
  host's OS hostname must EXACTLY equal the expected hostname from the
  node inventory, and all three hostnames must be pairwise distinct — a
  swapped IP or duplicate box fails loudly instead of receiving commands
  meant for another node.
- **Static reservation IPs are the addressing ground truth**; the DHCP
  lease table keeps stale entries and is display-only.
- **Secrets never enter the repo.** The Tailscale auth key and API token
  are read from the OS environment (`.env`, not committed) and forwarded
  as `TF_VAR_*`; stdin is closed on non-interactive `tailscale up` calls
  so a login prompt can never hang the script.
- **One environment at a time** (see [[Environments]]) — `apply` runs twice
  on first creation (the second run picks up DHCP IPs).

## Tailscale + split DNS

Cloud-init joins every VM to the tailnet at first boot
(`tailscale_auth_key`). After a rebuild the worker may get a new tailnet
IP, so `apply` ends with `wait` + `dns-sync`: the on-VM dnsmasq zone is
refreshed and the Tailscale admin split-DNS entry for
`k8s.astrolumina.ro` is merged (never overwritten) to point at worker-01's
live 100.x address, verified with a `dig` query before reporting success.

## VM access

```bash
terraform -chdir=environments/development output ssh_connection_info
./tf.sh ips
ssh ubuntu@<VM_IP>          # password: ubuntu
# or via configs/ssh_config aliases (rke2-cp-01, rke2-worker-01/02)
```

Troubleshooting quick hits (full list in the README): `virsh list --all`,
AppArmor stop + `libvirtd` restart, `virsh console rke2-cp-01`,
`virsh net-dhcp-leases default`, `virt-host-validate`.

## The 9p read-only share (Kubernetes manifests)

The sibling `AstroLumina-Kubernetes` repo is shared **read-only** into all
three VMs via libvirt `filesystems` + a cloud-init 9p mount; after boot it
appears at `/mnt/k8s/<environment>/` on any VM:

```bash
ls /mnt/k8s/development/
kubectl apply -k /mnt/k8s/development/
mount | grep /mnt/k8s      # 9p, ro
```

Host requirements (otherwise the VM fails to start or the mount is
missing): qemu must be able to read the path and the directory must exist
at `terraform apply` time. The `target.dir` tag must stay identical to the
one in cloud-init or mounting fails at boot.

## State-safety rules

- Never edit state files by hand; the root-level `terraform.tfstate*` files
  are the legacy pre-split state (see the adoption note in
  [[Environments]]) and are only kept until the migration is verified.
- Never run `terraform apply` against two environments at once; `destroy`
  the live environment first.
- CI never initializes the real backend: it runs
  `terraform init -backend=false`, so **no Floci is needed in CI** and no
  pipeline can touch remote state or locks.

## CI validation and what happens on a PR

No repo workflow ever applies anything. The `Terraform CI` workflow
(`.github/workflows/terraform-ci.yml`) runs:

| Job | Check |
| --- | --- |
| `Terraform fmt` | `terraform fmt -check -recursive -diff` |
| `Validate` | `terraform init -backend=false` + `terraform validate` per environment |
| `TFLint` | `tflint --init`, then `tflint --recursive --force --format compact` |
| `Trivy` | IaC scan (`trivy config`), SARIF uploaded to code scanning |
| `ShellCheck` | static analysis of `tf.sh` |
| `Gitleaks` | secret scan (`gitleaks detect`, pinned OSS binary, `.gitleaks.toml`) |

The full path a change takes — from PR to applied infra — is:

```mermaid
flowchart TD
    A["Change PR opened<br/>(tf + tfvars)"] --> B["CI: Terraform CI<br/>fmt · validate (no backend)<br/>tflint · Trivy · ShellCheck · Gitleaks"]
    B --> C{"CI green?"}
    C -- no --> A
    C -- yes --> D["Manual merge<br/>(protected `main`, Production ruleset)<br/>see org governance wiki"]
    D --> E["Choose exactly ONE environment<br/>(one env at a time on this laptop)"]
    E --> F["./tf.sh [env] init<br/>base images · network · state backend · init"]
    F --> G["./tf.sh [env] apply<br/>(terraform apply -auto-approve)<br/>first creation: run applies twice for DHCP IPs"]
    G --> H["wait: cloud-init done +<br/>Tailscale up, identity-verified nodes"]
    H --> I["dns-sync: split-DNS zone<br/>pointed at worker-01's tailnet IP"]
    I --> J["Cluster usable: RKE2 bootstrap via<br/>AstroLumina-Ansible, manifests via<br/>AstroLumina-Kubernetes (/mnt/k8s 9p share)"]
    J --> K["./tf.sh [env] destroy<br/>before switching environments"]
```

## Where to go next

- [[Environments]] — roots, sizing, remote state.
- [`AstroLumina-Ansible`](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Ansible) wiki — RKE2 configuration on these VMs.
- [`AstroLumina-Kubernetes`](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Kubernetes) wiki — what runs in the cluster.
- [Org governance wiki](https://github.com/AstroLumina-Rise-n-Shine/.github/wiki/Org-Governance) — why `main` is protected the way it is.
