# System Architecture / 系统架构说明

## 1. Zero-CGO Native KVM Design

GM VM is engineered as a **single statically compiled pure-Go binary (`CGO_ENABLED=0`)** that talks directly to the host's `libvirtd` daemon over its local Unix domain socket (`/var/run/libvirt/libvirt-sock`) using `go-libvirt` and `libvirtxml`.

- **Zero Docker overhead**: No container runtime, no reverse proxy stack, and no extra database service.
- **Zero exposed admin port**: Control operations run over GMSSH's authenticated SSH channel or trusted local CLI execution.
- **Embedded SQLite (`modernc.org/sqlite`)**: Stores VM remarks, OS metadata, IPAM pools, port-forwarding rules, scheduled snapshot policies, async tasks, and operation audit logs in `/opt/gm/vm-storage/`.
- **Loopback-only VNC bridge**: Every QEMU VNC graphics device binds strictly to `127.0.0.1`; browser noVNC traffic flows through GMSSH's authenticated local WebSocket bridge.

![System Architecture](./images/architecture-en.svg)

---

## 2. Three-Mode Provisioning & Hardware Lifecycle

GM VM supports three distinct provisioning flows backed by unified XML generation for both `linux/amd64` and `linux/arm64`:

1. **Cloud-Init Instant Provisioning**: Clones a QCOW2 overlay from a local cloud image, synthesizes a minimal ISO9660 `seed.iso` (`meta-data` + `user-data` + optional `network-config` with SHA-512 password hash & SSH keys), and boots in seconds.
2. **ISO Installer Mode**: Attaches the installer ISO alongside an optional VirtIO driver ISO (`virtio-win.iso`) for Windows 10/11, auto-selecting arch-matched UEFI (`OVMF` on `amd64` / `AAVMF` on `arm64`) and TPM (`tpm-crb` on `amd64` / `tpm-tis-device` on `arm64`).
3. **Existing Disk & Libvirt Takeover**: Imports verified QCOW2/IMG/RAW/VMDK/VHD/VHDX disks after fail-closed header inspection (rejecting external backing chains and VMDK external extents), and automatically surfaces existing `virsh`-managed domains.

![Provisioning & Lifecycle](./images/provisioning-lifecycle-en.svg)

---

## 3. Defense-in-Depth Security Controls

| Layer | Control |
| :--- | :--- |
| **Control Surface** | Zero public web admin port; loopback-only VNC (`127.0.0.1`); AppArmor enforcing labels where supported by host. |
| **Host Anti-Lockout** | Rejects TCP port `22` DNAT rules; rejects virtual networks whose CIDR overlaps active host NICs; enforces explicit risk acknowledgment for management uplink bridging. |
| **Storage & Image Safety** | Blocks sensitive system roots (`/etc`, `/opt/gm`, `/root/.ssh`, `/tmp`) for image import, storage pools, and VirtioFS; fail-closed inspection blocks QCOW2 external backing files and VMDK external descriptor extents. |
| **Download SSRF Guard** | Blocks custom URL downloads targeting loopback (`127.0.0.0/8`, `::1`), RFC 1918 private ranges, and cloud metadata IPs (`169.254.169.254`). |
| **Auditability** | Every mutating action writes structured audit entries (`time`, `actor`, `source`, `action`, `target`, `detail`, `status`). |
