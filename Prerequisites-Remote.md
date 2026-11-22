# Prerequisites — Remote (Proxmox VE)

Complete setup guide for running RKE2 VMs on a Proxmox VE host via the Terraform provider.

---

## 1. Required Environment Variables

**These must be exported before running any `tf.sh remote` commands. No defaults are provided — missing variables will cause immediate errors.**

```bash
# Proxmox API endpoint
export PM_API_URL="https://192.168.100.200:8006/"

# Proxmox user (usually root@pam)
export PM_USER="root@pam"

# Root password for the Proxmox host (used for SSH operations)
export PM_PASSWD="<your-root-password>"

# Proxmox node name (as shown in PVE UI, e.g., "danel")
export PM_NODE="danel"

# API Token ID (format: user@realm!tokenname=UUID)
export PM_API_TOKEN_ID="root@pam!ProxmoxRoot=<UUID>"

# API Token secret value
export PM_API_TOKEN_SECRET="<api-token-secret>"
```

> **Security note:** Never commit these to version control. Use a `.env` file (gitignored) or your shell profile.

---

## 2. Proxmox Host Setup (One-Time Per Host)

### A. Firewall Rules (External to Proxmox)

Allow traffic from your laptop to the Proxmox host:

| Port | Protocol | Purpose |
|------|----------|---------|
| 8006 | TCP | Proxmox API |
| 22 | SSH | Template creation, snippet upload |

**On your LAN router** or Proxmox host iptables:
```bash
# Example: allow from laptop subnet
iptables -I INPUT -p tcp -s 192.168.100.0/24 --dport 8006 -j ACCEPT
iptables -I INPUT -p tcp -s 192.168.100.0/24 --dport 22 -j ACCEPT
```

### B. Create API Token (One-Time)

On the Proxmox host (via shell or PVE UI):

```bash
# Create token with full permissions for Terraform
pveum token add root@pam ProxmoxRoot \
  --comment "Terraform $(date +%F)" \
  --privsep 0

# Output example:
# UUID: 12345678-abcd-1234-abcd-123456789abc
# Token secret: abcdefgh-ijkl-mnop-qrst-uvwxyz123456
```

**Export the values:**
```bash
export PM_API_TOKEN_ID="root@pam!ProxmoxRoot=12345678-abcd-1234-abcd-123456789abc"
export PM_API_TOKEN_SECRET="abcdefgh-ijkl-mnop-qrst-uvwxyz123456"
```

> **Token creation is the user's responsibility in Proxmox UI.** `tf.sh` does NOT create tokens — it only consumes them.

### C. Verify Storage Pool `local`

```bash
# On Proxmox host
pvesm status
# Should show 'local' as active

# If missing, create it:
pvesm add dir local -path /var/lib/vz
```

### D. Verify Bridge `vmbr0`

```bash
# On Proxmox host
ip addr show vmbr0
# Should show 192.168.100.200/24 (or your LAN subnet)

# If missing, configure in /etc/network/interfaces:
cat <<'EOF' >> /etc/network/interfaces

auto vmbr0
iface vmbr0 inet static
    address 192.168.100.200/24
    gateway 192.168.100.1
    bridge-ports enp1s0          # Replace with your physical NIC
    bridge-stp off
    bridge-fd 0
EOF

# Then reload networking
systemctl restart networking
```

---

## 3. Ubuntu ISO Management

The Ubuntu 24.04 cloud image is stored locally at `~/ISOs/` and uploaded to Proxmox storage.

### Automated (via tf.sh):

```bash
# 1. Download to ~/ISOs/ (one-time)
./tf.sh remote development download-iso

# 2. Upload to Proxmox storage (one-time)
./tf.sh remote development upload-iso
```

### Manual Steps:

#### Download ISO locally:
```bash
mkdir -p ~/ISOs
cd ~/ISOs
wget -O ubuntu-24.04-server-cloudimg-amd64.img \
  https://cloud-images.ubuntu.com/releases/24.04/release/ubuntu-24.04-server-cloudimg-amd64.img

# Verify checksum (optional)
sha256sum ubuntu-24.04-server-cloudimg-amd64.img
```

#### Upload to Proxmox:
```bash
# Using pvesm CLI on Proxmox host (via SSH)
scp ~/ISOs/ubuntu-24.04-server-cloudimg-amd64.img root@192.168.100.200:/var/lib/vz/template/iso/

# Or using Proxmox API (what tf.sh does):
# POST /api2/json/nodes/{node}/storage/{storage}/upload
```

---

## 4. Cloud-Init Template Creation (One-Time)

A VM template (ID 9000) with cloud-init support is required for fast VM cloning.

### Automated (via tf.sh):
```bash
./tf.sh remote development create-template
```

**Requires:** SSH access to Proxmox host as root (key-based or `PM_PASSWD` with `sshpass`)

### Manual Steps (run ON the Proxmox host):

```bash
# 1. Ensure ISO exists in local storage
ls /var/lib/vz/template/iso/ubuntu-24.04-server-cloudimg-amd64.img

# 2. Create VM 9000
qm create 9000 \
  --memory 2048 \
  --core 2 \
  --sockets 1 \
  --cpu host \
  --name ubuntu-24.04-cloudinit-template \
  --net0 virtio,bridge=vmbr0 \
  --scsihw virtio-scsi-single

# 3. Import disk from ISO
qm importdisk 9000 /var/lib/vz/template/iso/ubuntu-24.04-server-cloudimg-amd64.img local-lvm

# 4. Configure cloud-init drive
qm set 9000 --ide2 local:cloudinit

# 5. Set boot order
qm set 9000 --boot order=scsi0

# 6. Enable serial console (for debugging)
qm set 9000 --serial0 socket --vga serial0

# 7. Convert to template
qm template 9000

# 8. Verify
qm list | grep ubuntu-24.04-cloudinit-template
# Should show: 9000  ubuntu-24.04-cloudinit-template  template
```

---

## 5. SSH Configuration

`configs/remote/ssh_config` provides host aliases:

```bash
# Usage
ssh -F configs/remote/ssh_config rke2-qm-cp-01
ssh -F configs/remote/ssh_config rke2-qm-wk-01
ssh -F configs/remote/ssh_config rke2-qm-wk-02
```

**Host mappings:**
| Host | IP |
|------|-----|
| rke2-qm-cp-01 | 192.168.100.210 |
| rke2-qm-wk-01 | 192.168.100.211 |
| rke2-qm-wk-02 | 192.168.100.212 |

Config uses: `User ubuntu`, `IdentityFile ~/.ssh/id_ed25519`, `StrictHostKeyChecking no`.

---

## 6. Pre-Flight Checks (Automated)

Run before first deployment:

```bash
# Read-only checks (no changes)
./tf.sh remote development init-pve

# With auto-creation of template if missing
./tf.sh remote development init-pve --auto-create-template
```

**Checks performed:**
1. API reachability (HTTPS to `PM_API_URL`)
2. Authentication (token)
3. Storage pools (verify `local`/`local-lvm` exist)
4. Bridge `vmbr0` (via SSH)
5. Snippets directory (`/var/lib/vz/snippets/`)
6. Cloud-init template (VM 9000)
7. SSH reachability (for snippet upload)

---

## 7. Verify Remote Setup

```bash
# Check all prerequisites
./tf.sh remote development init-pve

# Show Terraform configuration
./tf.sh remote development validate

# Test API connectivity
curl -k -H "Authorization: PVEAPIToken=${PM_API_TOKEN_ID}=${PM_API_TOKEN_SECRET}" \
  "${PM_API_URL}api2/json/version"
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| API connection refused | Check firewall (port 8006), verify `PM_API_URL` |
| Authentication failed | Verify `PM_API_TOKEN_ID` and `PM_API_TOKEN_SECRET` |
| Template not found (VM 9000) | Run `./tf.sh remote development create-template` |
| SSH upload fails | Ensure `PM_PASSWD` set or root SSH key authorized |
| Storage `local` missing | `pvesm add dir local -path /var/lib/vz` on PVE host |
| Bridge `vmbr0` missing | Configure in `/etc/network/interfaces` on PVE host |
| ISO upload fails | Check `PM_STORAGE` (default `local`), verify ISO exists at `~/ISOs/` |

---

## Next Steps

After all prerequisites are met:
```bash
./tf.sh remote development apply
```