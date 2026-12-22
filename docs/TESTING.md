# Self-Verification & Smoke Testing Guide / 自检与功能复现脚本

You can independently verify GM VM's preflight detection, security guards, and libvirt/iptables integration on your own Linux KVM server using the release archive binary (`./gmvm/app/bin/main`).

---

## 1. Read-Only Environment & Discovery Check (Zero Mutation)

```bash
# 1. Verify archive integrity first
sha256sum -c SHA256SUMS.txt --ignore-missing

# 2. Check KVM/nested virtualization, libvirtd, OVMF/AAVMF, and host resources
./gmvm/app/bin/main vm-preflight

# 3. Inspect existing libvirt domains, networks, storage pools, and DNAT rules
./gmvm/app/bin/main vm-list
./gmvm/app/bin/main vm-network-list
./gmvm/app/bin/main vm-storage-list
./gmvm/app/bin/main vm-portfwd-list
```

---

## 2. Security & Anti-Lockout Guard Verification (Expected Rejection)

Every command below is expected to return a non-zero error JSON response without mutating the host:

```bash
# A. SSH Port 22 Lockout Guard (must be rejected)
./gmvm/app/bin/main vm-portfwd-save --json '{"vm_name":"test","proto":"tcp","host_port":22,"guest_ip":"192.168.122.10","guest_port":22,"enabled":true}'

# B. Host Subnet Overlap Defense (must be rejected if 192.168.122.0/24 is active on virbr0)
./gmvm/app/bin/main vm-network-create --json '{"name":"test-overlap","mode":"isolated","cidr":"192.168.122.0/24","enable_dhcp":true,"autostart":false}'

# C. Sensitive System Directory Guard for Storage Pools (must be rejected)
./gmvm/app/bin/main vm-storage-save --json '{"name":"bad-pool","path":"/etc","driver":"dir","is_default":false}'

# D. Download SSRF Loopback Guard (must be rejected)
./gmvm/app/bin/main vm-image-download --json '{"custom_url":"http://127.0.0.1:8080/test.iso","name":"bad-ssrf","kind":"iso","os_type":"linux"}'
```

---

## 3. Bidirectional Host Consistency Check

Verify that GM VM's state matches native host tools directly:

```bash
virsh list --all
virsh net-list --all
iptables -t nat -S PREROUTING
```

Any VM or port-forwarding rule created in GM VM appears immediately in `virsh` and `iptables`, and removing test objects leaves zero residual domains, disks, or NAT rules.
