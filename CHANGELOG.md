# Changelog

All notable releases of **GM VM (Free Community Edition)** are documented in this file.

---

## [v1.0.0] — 2026-12-22

First General Release of **GM VM (`official/vm`)** for `linux/amd64` and `linux/arm64`.

### Highlights
- **Zero-CGO Pure Go Engine**: Direct local Unix socket integration with `libvirtd` (`go-libvirt`), embedded pure-Go SQLite (`modernc.org/sqlite`), no Docker dependency, no public admin port (~5.4–5.8 MB release archive).
- **3-Step Provisioning Wizard**: Cloud-Init instant provisioning (auto-generated password, SSH keys, static IP, autostart), ISO installer mode (Windows 10/11 auto VirtIO driver ISO, arch-matched UEFI/OVMF & TPM), and existing disk import (QCOW2 / IMG / RAW / VMDK / VHD / VHDX).
- **Standalone 6-Tab Detail Window & noVNC Console**: Live `10m`/`1h`/`6h`/`24h` telemetry, CPU/RAM/video/disk-bus tuning, multi-NIC hotplug with `nwfilter` & rate limiting, snapshots + scheduled snapshot policies, system & data disk resizing + online guest partition expansion, disk IO QoS, CD-ROM mount/eject, offline/online password reset, 1-click OS reinstall, rescue mode, template export, VirtioFS shared folders, USB/PCIe passthrough discovery, and loopback-only noVNC console.
- **Anti-Lockout Networking & Port Forwarding**: Default NAT + single-port & port-range DNAT forwarding with real-time conflict detection and SSH port `22` protection, NAT/isolated virtual networks with host-subnet overlap defense, IPAM pools, 1-click native bridging for idle NICs, and unified high-risk preflight gate for management uplinks.
- **Image Library & Storage Pools**: Curated OS index + live upstream mirror search, mirror source switching, download concurrency & proxy settings, multi-directory storage pools, external storage volume discovery, and existing libvirt VM adoption.
- **Hardening & Quality Verification**: Strict system path blocking, fail-closed QCOW2/VMDK backing-file inspection, SSRF download protection, unified inline error/warning alerts with collapsible technical details, cross-window state sync, `go test -race` 9/9 packages passing, 84-case live KVM CLI E2E, and 16-loop UI↔host bidirectional verification.
