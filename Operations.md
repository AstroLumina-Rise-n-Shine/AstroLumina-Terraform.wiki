# Operations

Day-to-day operation of the RKE2 cluster on dual platforms (libvirt/Proxmox): the `tf.sh` lifecycle, VM access, Tailscale and split-DNS, the read-only 9p share of the Kubernetes manifests, troubleshooting, and the state-safety + CI validation rules.

Prerequisites: [[Prerequisites-Local]] (libvirt) or [[Prerequisites-Remote]] (Proxmox). Environment selection rules: [[Environments]].

---

## `tf.sh` — Dual-Platform Helper

```bash
# Syntax
./tf.sh [local|remote] [environment] [command]

# Examples
./tf.sh local development apply
./tf.sh remote staging plan
TF_PLATFORM=local TF_ENV=production ./tf.sh validate
```

### Commands

| Command | Platform | Description |
|---------|----------|-------------|
| `init` | both | Download images / check deps, bootstrap S3 state bucket, `terraform init` |
| `fmt` | both | Reformat `.tf` files recursively |
| `validate` | both | Dry-check syntax and module references |
| `plan` | both | Show what `apply` would do |
| `apply` | both | Create/update VMs; wait for cloud-init + Tailscale; then `dns-sync` |
| `destroy` | both | Destroy everything managed by this env |
| `start [timeout]` | local | Start VMs, bring Tailscale up on each node |
| `stop` | local | Graceful shutdown VMs |
| `force-stop` | local | Force stop VMs |
| `ips` | local | Show DHCP leases / VM status |
| `wait [timeout]` | both | Wait for cloud-init done + Tailscale up on all VMs |
| `dns-sync` | both | Repoint k8s.astrolumina.ro split-DNS at worker-01's live tailnet IP |
| `status` | both | Show running VMs (local: `virsh list`; remote: TF output) |
| `init-pve` | remote | Pre-flight checks: API, auth, storage, bridge, template, SSH |
| `recreate-network` | local | Recreate libvirt network from `configs/local/network.xml` |
| `download-iso` | remote | Download Ubuntu 24.04 cloud image to `~/ISOs/` |
| `upload-iso` | remote | Upload ISO to Proxmox storage via API |
| `create-template` | remote | Create cloud-init template VM 9000 on Proxmox |

### Remote Pre-Flight (`init-pve`)

```bash
# Read-only checks
./tf.sh remote development init-pve

# With auto-creation of template if missing (requires SSH to PVE host)
./tf.sh remote development init-pve --auto-create-template
```

**7 checks performed:**
1. API reachability (HTTPS to `PM_API_URL`)
2. Authentication (token)
3. Storage pools (verify `local`/`local-lvm` exist)
4. Bridge `vmbr0` (via SSH)
5. Snippets directory (`/var/lib/vz/snippets/`)
6. Cloud-init template (VM 9000)
7. SSH reachability (for snippet upload)

---

## First-Time Setup

### Local (libvirt)
```bash
sudo apt-get update
sudo apt-get install -y qemu-system-x86 libvirt-daemon-system \
    libvirt-clients bridge-utils terraform

kvm-ok && virt-host-validate          # virtualization check
./tf.sh local recreate-network        # create libvirt network "local"
./tf.sh local init-images             # download + convert Ubuntu image
./tf.sh local development apply       # deploy
```

### Remote (Proxmox)
```bash
# Export all required env vars (no defaults!)
export PM_API_URL="https://192.168.100.200:8006/"
export PM_USER="root@pam"
export PM_PASSWD="<root-password>"
export PM_NODE="danel"
export PM_API_TOKEN_ID="root@pam!ProxmoxRoot=<UUID>"
export PM_API_TOKEN_SECRET="<api-token-secret>"

./tf.sh remote development init-pve           # pre-flight
./tf.sh remote development download-iso       # get ISO
./tf.sh remote development upload-iso         # upload to PVE storage
./tf.sh remote development create-template    # create template VM 9000
./tf.sh remote development apply              # deploy
```

---

## VM Access

### SSH Config (per platform)

```bash
# Local (libvirt)
ssh -F configs/local/ssh_config rke2-lbvrt-cp-01
ssh -F configs/local/ssh_config rke2-lbvrt-wk-01

# Remote (Proxmox)
ssh -F configs/remote/ssh_config rke2-qm-cp-01
ssh -F configs/remote/ssh_config rke2-qm-wk-01
```

**Host mappings:**

| Platform | Host | IP |
|----------|------|-----|
| local | rke2-lbvrt-cp-01 | 192.168.200.210 |
| local | rke2-lbvrt-wk-01 | 192.168.200.211 |
| local | rke2-lbvrt-wk-02 | 192.168.200.212 |
| remote | rke2-qm-cp-01 | 192.168.100.210 |
| remote | rke2-qm-wk-01 | 192.168.100.211 |
| remote | rke2-qm-wk-02 | 192.168.100.212 |

Both configs use `User ubuntu`, `IdentityFile ~/.ssh/id_ed25519`, `StrictHostKeyChecking no`.

### Direct SSH (if not using ssh_config)
```bash
# Local
ssh ubuntu@192.168.200.210

# Remote
ssh ubuntu@192.168.100.210
```

---

## Tailscale & Split-DNS

### Tailscale Auth
```bash
# Generate reusable auth key at https://login.tailscale.com/admin/settings/keys
export TAILSCALE_AUTH_KEY="tskey-auth-<key>"
export TAILSCALE_SUFFIX="<your-tailnet>.ts.net"
```
`tf.sh apply` exports these as `TF_VAR_tailscale_auth_key` and `TF_VAR_tailscale_suffix` for Terraform.

### Split-DNS (`dns-sync`)
After `apply` (or manually via `./tf.sh <platform> <env> dns-sync`):

- Queries Tailscale for `rke2-*-wk-01` tailnet IP
- Updates local `/etc/hosts` (or your DNS) for `k8s.astrolumina.ro` → that IP
- Allows `kubectl` / browser to reach the cluster via MagicDNS name

---

## 9p Read-Only Manifest Share

The `libvirt_vm` module mounts the Kubernetes manifests directory via 9p (virtiofs) into each VM at `/mnt/k8s-manifests` (read-only). This is how the VMs get their static pods / `kubelet` config without baking manifests into the image.

On Proxmox, this is not used — manifests are delivered via cloud-init snippets.

---

## State Safety Rules

1. **One env at a time** — destroy before switching env/platform
2. **Never `terraform apply` directly** — always via `tf.sh` (sets env vars, waits, dns-sync)
3. **Validate before apply** — `./tf.sh <platform> <env> validate`
4. **Plan before apply** — `./tf.sh <platform> <env> plan`
5. **State backend is Floci** — bucket `astrolumina-terraform-state`, lock via S3 conditional writes

---

## CI Validation (No Real Resources)

All 6 environments validated in CI with:
```bash
terraform -chdir=environments/local/<env> init -backend=false
terraform -chdir=environments/local/<env> validate
terraform -chdir=environments/remote/<env> init -backend=false
terraform -chdir=environments/remote/<env> validate
```
No VMs created — only syntax, references, and provider config checked.

---

## Troubleshooting

| Issue | Platform | Solution |
|-------|----------|----------|
| `libvirtd` not running | local | `sudo systemctl start libvirtd && sudo systemctl enable libvirtd` |
| User not in libvirt group | local | `sudo usermod -aG libvirt $USER` then re-login |
| Network `local` not found | local | `./tf.sh local recreate-network` |
| Permission denied on images | local | `sudo chown libvirt-qemu:kvm /var/lib/libvirt/images/*.qcow2` |
| API connection refused | remote | Check firewall (port 8006), verify `PM_API_URL` |
| Authentication failed | remote | Verify `PM_API_TOKEN_ID` and `PM_API_TOKEN_SECRET` |
| Template not found (VM 9000) | remote | `./tf.sh remote <env> create-template` |
| SSH upload fails | remote | Ensure `PM_PASSWD` set or root SSH key authorized |
| Storage `local` missing | remote | `pvesm add dir local -path /var/lib/vz` on PVE host |
| Bridge `vmbr0` missing | remote | Configure in `/etc/network/interfaces` on PVE host |

---

## Related Pages

- [[Home]] — overview, quick start, naming convention
- [[Environments]] — environment layout, state isolation
- [[Prerequisites-Local]] — libvirt setup details
- [[Prerequisites-Remote]] — Proxmox setup details