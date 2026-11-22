# Prerequisites — Local (libvirt)

Complete setup guide for running RKE2 VMs locally using libvirt/QEMU on your laptop.

---

## 1. System Dependencies

Run once on your laptop (Debian/Ubuntu):

```bash
sudo apt-get update
sudo apt-get install -y \
  qemu-system-x86 \
  libvirt-daemon-system \
  libvirt-clients \
  bridge-utils \
  virtinst \
  cloud-image-utils \
  genisoimage \
  terraform
```

### Verify Installation

```bash
# libvirt daemon running
sudo systemctl status libvirtd
# Should show: active (running)

# KVM hardware acceleration available
kvm-ok
# Should show: KVM acceleration can be used

# User in libvirt group (re-login after adding)
groups $USER | grep libvirt || sudo usermod -aG libvirt $USER
# Then log out and back in
```

---

## 2. Configure Local Network (One-Time)

The `local` libvirt network provides NAT connectivity for VMs on subnet `192.168.200.0/24`.

### Automated (via tf.sh):
```bash
./tf.sh local recreate-network
```

### Manual Steps (what the command does):

1. **Define the network:**
   ```bash
   sudo virsh net-define /path/to/AstroLumina-Terraform/configs/local/network.xml
   ```

2. **Start and enable autostart:**
   ```bash
   sudo virsh net-start local
   sudo virsh net-autostart local
   ```

3. **Verify:**
   ```bash
   sudo virsh net-list --all
   # Should show: local  active  yes  yes

   ip addr show virbr0
   # Should show: 192.168.200.1/24
   ```

### Network Configuration (`configs/local/network.xml`):

| Property | Value |
|----------|-------|
| Name | `local` |
| Mode | NAT (forward to host interface) |
| Bridge | `virbr0` |
| Subnet | `192.168.200.0/24` |
| Gateway | `192.168.200.1` |
| DHCP range | `192.168.200.213 - 192.168.200.254` |

**Static reservations (legacy fallback):**
| VM | IP | MAC |
|----|-----|-----|
| rke2-lbvrt-cp-01 | 192.168.200.210 | 52:54:00:a1:b2:c3 |
| rke2-lbvrt-wk-01 | 192.168.200.211 | 52:54:00:d1:e2:f3 |
| rke2-lbvrt-wk-02 | 192.168.200.212 | 52:54:00:aa:bb:cc |

> **Note:** Static reservations are kept for backward compatibility. New deployments use cloud-init to set static IPs directly on the guest (192.168.200.210/211/212), bypassing DHCP reservations entirely. The `libvirt_vm` module accepts `ipv4_address` + `ipv4_gateway` which cloud-init applies.

---

## 3. Download Ubuntu Cloud Image (One-Time)

Base image downloaded to `/var/lib/libvirt/images/` and converted to QCOW2.

### Automated (via tf.sh):
```bash
./tf.sh local init-images
```

### Manual Steps:

```bash
# Create images directory
sudo mkdir -p /var/lib/libvirt/images

# Download Ubuntu 24.04 cloud image
UBUNTU_VERSION="24.04"
BASE_IMAGE="/var/lib/libvirt/images/ubuntu-${UBUNTU_VERSION}-server-cloudimg-amd64.img"
sudo wget -O "${BASE_IMAGE}" \
  "https://cloud-images.ubuntu.com/releases/${UBUNTU_VERSION}/release/ubuntu-${UBUNTU_VERSION}-server-cloudimg-amd64.img"

# Set permissions
sudo chmod 644 "${BASE_IMAGE}"
sudo chown libvirt-qemu:kvm "${BASE_IMAGE}"

# Convert to QCOW2 (better performance)
QCOW2_IMAGE="/var/lib/libvirt/images/ubuntu-${UBUNTU_VERSION}.qcow2"
sudo qemu-img convert -O qcow2 "${BASE_IMAGE}" "${QCOW2_IMAGE}"
sudo chmod 644 "${QCOW2_IMAGE}"
sudo chown libvirt-qemu:kvm "${QCOW2_IMAGE}"

# Verify
qemu-img info "${QCOW2_IMAGE}"
```

---

## 4. SSH Configuration

`configs/local/ssh_config` provides host aliases:

```bash
# Usage
ssh -F configs/local/ssh_config rke2-lbvrt-cp-01
ssh -F configs/local/ssh_config rke2-lbvrt-wk-01
ssh -F configs/local/ssh_config rke2-lbvrt-wk-02
```

**Host mappings:**
| Host | IP |
|------|-----|
| rke2-lbvrt-cp-01 | 192.168.200.210 |
| rke2-lbvrt-wk-01 | 192.168.200.211 |
| rke2-lbvrt-wk-02 | 192.168.200.212 |

Config uses: `User ubuntu`, `IdentityFile ~/.ssh/id_ed25519`, `StrictHostKeyChecking no`.

---

## 5. Tailscale (Optional)

For MagicDNS and overlay networking:

```bash
# Install Tailscale
curl -fsSL https://tailscale.com/install.sh | sh

# Authenticate
sudo tailscale up

# Generate reusable auth key at https://login.tailscale.com/admin/settings/keys
export TAILSCALE_AUTH_KEY="tskey-auth-<key>"
export TAILSCALE_SUFFIX="<your-tailnet>.ts.net"
```

`tf.sh apply` passes these to Terraform as `TF_VAR_tailscale_auth_key` and `TF_VAR_tailscale_suffix`.

---

## 6. Verify Local Setup

```bash
# Check all prerequisites
./tf.sh local check-packages

# Show network status
sudo virsh net-list --all
sudo virsh net-dhcp-leases local

# Test image exists
ls -la /var/lib/libvirt/images/ubuntu-24.04.qcow2
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `libvirtd` not running | `sudo systemctl start libvirtd && sudo systemctl enable libvirtd` |
| User not in libvirt group | `sudo usermod -aG libvirt $USER` then re-login |
| Network `local` not found | Run `./tf.sh local recreate-network` |
| Permission denied on images | `sudo chown libvirt-qemu:kvm /var/lib/libvirt/images/*.qcow2` |
| VM fails to start | Check `sudo virsh list --all` and `sudo journalctl -u libvirtd` |
| `kvm-ok` fails | CPU doesn't support KVM or virtualization disabled in BIOS |

---

## Next Steps

After all prerequisites are met:
```bash
./tf.sh local development apply
```