<div align="center">

# GM VM — Free KVM / libvirt VM Manager for Linux

<p align="center"><a href="#8-license-third-party-notices--security"><img src="https://img.shields.io/badge/Edition-Free%20Community-10b981.svg" alt="Free Community Edition" height="20" align="absmiddle"></a> <a href="#1-why-gm-vm-core-advantages"><img src="https://img.shields.io/badge/Engine-KVM%20%2F%20libvirt%20%2F%20QEMU-6366f1.svg" alt="KVM libvirt QEMU" height="20" align="absmiddle"></a> <a href="#1-why-gm-vm-core-advantages"><img src="https://img.shields.io/badge/Arch-linux%2Famd64%20%7C%20arm64-0ea5e9.svg" alt="amd64 and arm64" height="20" align="absmiddle"></a> <a href="#1-why-gm-vm-core-advantages"><img src="https://img.shields.io/badge/Package-~5.8%20MB%20Zero--CGO%20Go-14b8a6.svg" alt="~5.8 MB Zero-CGO Go" height="20" align="absmiddle"></a> <a href="#4-installation--usage"><img src="https://img.shields.io/badge/Docker-Zero%20Required-3b82f6.svg" alt="Zero Docker Required" height="20" align="absmiddle"></a> <a href="https://discord.gg/ZwjKdRG8en"><img src="https://img.shields.io/badge/Discord-Join%20Community-5865F2.svg?logo=discord&logoColor=white" alt="Join GMSSH Discord" height="20" align="absmiddle"></a> <a href="./CHANGELOG.md"><img src="https://img.shields.io/badge/Version-v1.0.0%20(2026--12--22)-334155.svg" alt="Version v1.0.0" height="20" align="absmiddle"></a></p>

<p align="center"><strong>English</strong> · <a href="./README_ZH.md">简体中文</a></p>

</div>

**GM VM** (app ID `official/vm`) is a free KVM / libvirt virtual machine manager for existing Linux servers. Shipped as a zero-CGO pure Go binary (~5.8 MB package), it connects directly to your host's native KVM/QEMU and `libvirtd` over local Unix sockets—requiring no OS wipe, no Docker, and no exposed public admin port. Manage Linux, Windows, and router VMs with a 3-step wizard, built-in noVNC console, Cloud-Init provisioning, and anti-lockout networking.

> **Distribution**: **Free Community Edition** — all core VM management features in this release are free to use on personal and commercial self-hosted Linux servers (pre-built binary distribution). This repository hosts official documentation, architecture diagrams, verification records, CLI reference, pre-built Releases, and community issue tracking.
>
> **Official Links**: [GMSSH Website](https://gmssh.com) · [GMSSH Main Repo](https://github.com/GMSSH/GMSSH) · [Discord](https://discord.gg/ZwjKdRG8en) · [Docs Index](./docs/README.md) · [Architecture](./docs/ARCHITECTURE.md) · [Networking & Anti-Lockout](./docs/NETWORKING.md) · [CLI API](./docs/CLI_API.md) · [Self-Verification](./docs/TESTING.md) · [FAQ](./docs/FAQ.md) · [Changelog](./CHANGELOG.md) · [Releases](https://github.com/GMSSH/gm-vm/releases) · [Security](./SECURITY.md) · *Last updated: 2026-12-22*

| Key Facts | Details |
| :--- | :--- |
| **Edition & Pricing** | **Free Community Edition** (all current core features free for personal & commercial self-hosted use) |
| **Deployment** | Zero-CGO pure Go binary (~**5.4–5.8 MB** package), `linux/amd64` & `linux/arm64`, **zero Docker** |
| **Attack Surface** | **No extra open admin port**; VNC binds strictly to `127.0.0.1` and streams over [GMSSH](https://gmssh.com) SSH tunnels |
| **Native Compatibility** | Uses host KVM / libvirt / QEMU directly; auto-discovers existing libvirt VMs and external storage volumes |
| **Verification** | `2026-12-22` · `go test -race` 9/9 packages PASS · 84-case live KVM CLI E2E (83/84 PASS; 1 expected graceful block without optional `virtiofsd`) · 16 live UI↔host bidirectional closed loops verified |

---

## 1. Why GM VM? (Core Advantages)

| Advantage | Why It Matters |
| :--- | :--- |
| **Keep Your Existing Linux OS — Zero Wipe, Zero Docker** | Runs directly on your existing Ubuntu / Debian / Rocky / AlmaLinux server alongside Nginx, Docker, or databases. Ships as a single **~5.8 MB zero-CGO pure Go** package (`linux/amd64` & `linux/arm64`) with embedded SQLite—no container stack or heavy hypervisor reinstall required. |
| **Zero Standalone Admin Port & Loopback-Only VNC** | Opens **no standalone public web port** on the host and requires no separate panel account. UI and control traffic run over your existing SSH port (`22`) via [GMSSH](https://gmssh.com)'s local bridge, while every QEMU VNC socket binds strictly to `127.0.0.1`. |
| **Production Anti-Lockout Networking** | Designed for single-IP cloud VPS and multi-NIC bare metal alike: safe default NAT + **single-port & port-range DNAT** with SSH port `22` block and live overlap checks, **host-subnet route overlap defense**, **1-click native bridging for idle NICs**, and a mandatory risk gate for management uplinks. |
| **Fast Cloud-Init Provisioning, Windows 11 VirtIO & Existing VM Adoption** | Provision Linux VMs quickly from cached Cloud-Init images with auto-generated SHA-512 credentials, install Windows 10/11 with auto-mounted local `virtio-win.iso` (once cached from Image Library) + arch-matched UEFI/TPM, import QCOW2/IMG/VMDK/VHDX disks safely (fail-closed backing-file scan), or adopt existing `virsh` VMs with zero migration. |
| **Complete Hardware Control + 60+ Scriptable CLI Actions** | Full standalone 6-tab Detail window (telemetry, video/disk-bus tuning, multi-NIC `nwfilter`, snapshots & cron policies, system & data disk resize + IO QoS, rescue mode, 1-click reinstall, template export) backed by 60+ JSON-RPC CLI commands. |

### How It Works

![How GM VM Works](./docs/images/how-it-works-en.svg)

---

## 2. Architecture & Visual Deep Dive

### Layered System Architecture

![GM VM System Architecture](./docs/images/architecture-en.svg)

### Zero-Lockout Networking & Port Forwarding Paths

![Zero-Lockout Networking Architecture](./docs/images/networking-anti-lockout-en.svg)

### 3-Mode Provisioning & Hardware Lifecycle

![3-Mode Provisioning and Hardware Lifecycle](./docs/images/provisioning-lifecycle-en.svg)

### Core Capabilities Matrix

| Area | Implementation |
| :--- | :--- |
| **3-Step Provisioning & Multi-OS** | Supports **Cloud-Init fast provisioning** (from cached images, with generated credentials, SSH keys, static IP, autostart), **ISO installer mode** (auto-attaches cached local `virtio-win.iso` for Windows 10/11, arch-matched UEFI/OVMF & TPM), and **existing disk import** (QCOW2 / IMG / RAW / VMDK / VHD / VHDX). |
| **Full Hardware & Lifecycle Control** | Standalone VM Detail window with 6 tabs: live resource charts (`10m`/`1h`/`6h`/`24h`), CPU/RAM/video (`VGA`/`VirtIO`/`Bochs`/`QXL`/`Cirrus`) & disk bus (`VirtIO`/`SATA`/`SCSI`/`IDE`) tuning, multi-NIC hotplug with `nwfilter` anti-spoofing & bandwidth caps, snapshots & scheduled snapshot policies, system & data disk resizing (with Guest Agent online partition expansion), disk IO QoS, CD-ROM mount/eject, offline/online password reset, 1-click OS reinstall (preserving NICs & metadata), rescue mode, template export, VirtioFS shared folders, and USB/PCIe passthrough discovery. |
| **Built-in noVNC Console** | Browser graphical console bridged strictly from `127.0.0.1` VNC sockets—no public VNC ports exposed—with text paste, hotkey menu (`Ctrl+Alt+Del`, TTY switch, boot key), auto-fit scaling, and instant screenshot capture. |
| **Anti-Lockout Networking & Port Forwarding** | Safe default NAT + **single-port & port-range DNAT forwarding** with live overlap detection, quick presets, and **SSH port 22 lockout protection**. Includes NAT & isolated virtual networks (blocking subnets that overlap host NICs), IPAM pools, **1-click native bridging for idle NICs**, and a mandatory risk-acknowledgment gate with 90-second auto-rollback guidance if a management uplink NIC is selected. |
| **Image Index & Storage Pools** | Curated OS image index (Linux, Windows, routers, VirtIO drivers) plus live upstream mirror search with mirror switcher, concurrency threads, and proxy settings. Multi-directory storage pools with external volume discovery and existing libvirt VM adoption. |
| **Defense-in-Depth & Zero-CGO Go** | Communicates directly with `libvirtd` over local Unix sockets via `go-libvirt` (zero CGO). Enforces strict path validation (blocking `/etc`, `/opt/gm`, `/tmp`), rejects external QCOW2 backing chains & malicious VMDK extents, blocks SSRF loopback/private/metadata download URLs, and records full audit trails. |

---

## 3. Architecture Comparison

| Dimension | Raw CLI (`virsh` / `virt-install`) | Dedicated Hypervisor OS (Typical) | Web-Port VM Panels (Typical) | **GM VM (with GMSSH)** |
| :--- | :---: | :---: | :---: | :---: |
| **Requires Wiping Host OS** | No | Typically yes | No | **No (runs on existing Linux)** |
| **Public Admin Web Port** | None | Required | Required | **None (SSH tunnel + local socket)** |
| **Docker / External DB Needed** | None | Dedicated OS stack | Varies | **None (single Go binary + SQLite)** |
| **Visual Wizard & noVNC** | External tooling | Built-in | Built-in | **Built-in wizard + loopback noVNC** |
| **Single-IP Port Forwarding & SSH-22 Guard** | Manual `iptables` | Manual / external gateway | Partial | **Built-in single/range DNAT + port 22 guard** |
| **Multi-Node HA / Live Migration** | Manual setup | **Primary strength** | Partial | **Not in scope (focused on single-host simplicity)** |

> **Scope Note**: If you need multi-node High Availability (HA) clusters, Ceph distributed storage, or live cross-host VM migration, choose a dedicated enterprise hypervisor platform. GM VM is designed for fast, low-overhead KVM management on existing single or independent Linux servers without exposing another web panel.

---

## 4. Installation & Usage

### Prerequisites & Fit
- **Supported**: Linux (`amd64` / `arm64`) such as Ubuntu 22.04/24.04, Debian 11/12, or Rocky/AlmaLinux 8/9 with KVM hardware virtualization (or nested KVM on cloud instances). Missing `qemu-kvm` / `libvirt` packages are detected by built-in preflight checks.
- **Not a fit for**: Windows/macOS hosts, containers without `/dev/kvm`, or multi-node HA live-migration clusters.

### Option A — 1-Click Install via GMSSH App Center (Recommended)

1. Connect to your Linux server over SSH in **[GMSSH](https://gmssh.com)** ([github.com/GMSSH/GMSSH](https://github.com/GMSSH/GMSSH))—no web panel installation needed.
2. Open **App Center** → search **VM Manager** → click **Install**.
3. Launch **VM Manager**: run the built-in environment preflight if KVM/libvirt is not installed yet → download an image from **Image Library** → click **New VM**.

### Option B — Pre-Built Release Archive & Standalone CLI

Download the pre-built archive (`linux-amd64` or `linux-arm64`) from [GitHub Releases](https://github.com/GMSSH/gm-vm/releases) and verify its SHA-256 checksum:

```bash
# 1. Download v1.0.0 release package & verify SHA-256 (replace amd64 with arm64 on ARM servers)
curl -fLO "https://github.com/GMSSH/gm-vm/releases/download/v1.0.0/gmvm-app-linux-amd64-v1.0.0.tar.gz"
curl -fLO "https://github.com/GMSSH/gm-vm/releases/download/v1.0.0/SHA256SUMS.txt"
sha256sum -c SHA256SUMS.txt --ignore-missing

# 2. Extract and run host KVM/libvirt preflight check (JSON output)
mkdir -p gmvm && tar -xzf gmvm-app-linux-amd64-v1.0.0.tar.gz -C gmvm
./gmvm/app/bin/main vm-preflight

# 3. Inspect VMs and port-forwarding rules
./gmvm/app/bin/main vm-list
./gmvm/app/bin/main vm-portfwd-list
```

> → Detailed guides: **[Networking & Anti-Lockout](./docs/NETWORKING.md)** · **[60+ CLI & Automation API Reference](./docs/CLI_API.md)** · **[Self-Verification Guide](./docs/TESTING.md)** · **[FAQ & Troubleshooting](./docs/FAQ.md)**

---

## 5. Screenshots

> Captured on a live Ubuntu 24.04 KVM host with public IP addresses redacted.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/screenshots/01-instances-list.png" alt="VM Instances List — Multi-Select Batch Actions & Live Resource Bars" />
      <br /><sub><b>VM Instances & Batch Actions</b> — Multi-select checkboxes, oversubscription indicator, card & list views</sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/screenshots/02-create-wizard.png" alt="3-Step Create Wizard — Hardware, Video, Disk Bus & Cloud-Init" />
      <br /><sub><b>3-Step Provisioning Wizard</b> — Cloud-Init, ISO & disk import with custom video & disk bus</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/screenshots/03-vnc-console.png" alt="Built-in noVNC Graphical Console" />
      <br /><sub><b>Built-in noVNC Console</b> — Loopback VNC bridge, hotkey menu, paste & screenshot</sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/screenshots/04-detail-monitor.png" alt="Standalone VM Detail Window — Telemetry & 6 Management Tabs" />
      <br /><sub><b>Standalone Detail Window</b> — 4-range telemetry charts, NICs, snapshots, disks & maintenance</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/screenshots/05-networks-bridge.png" alt="Networking & Port Forwarding — Anti-Lockout Bridge Preflight" />
      <br /><sub><b>Networking & Anti-Lockout Preflight</b> — Management uplink risk gate & single/range DNAT</sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/screenshots/06-image-library.png" alt="Image Library & Live Upstream Mirror Search" />
      <br /><sub><b>Image Library & Remote Search</b> — Curated categories, mirror toggle & download acceleration</sub>
    </td>
  </tr>
</table>

---

## 6. FAQ

**Why are pre-built binaries distributed here instead of source code?**  
GM VM is published under the **Free Community Edition** model ([LICENSE](./LICENSE) / [LICENSE-COMMUNITY.md](./LICENSE-COMMUNITY.md)): all core VM management features in this release are free to use on personal and commercial self-hosted Linux servers with no mandatory account or telemetry, while the application source code remains proprietary. Every release archive includes `SHA256SUMS.txt`, `LICENSE-COMMUNITY.md`, and complete third-party attributions in [THIRD-PARTY-NOTICES.md](./THIRD-PARTY-NOTICES.md), and you can verify binary behavior directly on your host with the read-only tests in [docs/TESTING.md](./docs/TESTING.md).

**Does GM VM host or redistribute Ubuntu / Windows ISO images?**  
No. GM VM **never hosts or redistributes** OS images or Windows ISOs. The Image Library only indexes official upstream repositories and public mirrors. Users downloading Windows or other commercial OS images are responsible for complying with the respective vendor's license terms.

**How do I access VMs on a cloud server with only one public IP?**  
Use the default **NAT network + Quick Port Forwarding** (for example, map host port `2202` to guest SSH `22`, or forward a port range like `28100-28102`) without touching your host management NIC.

**Can GM VM adopt existing `virsh` / libvirt VMs?**  
Yes. GM VM queries `libvirtd` directly, automatically surfacing existing VMs alongside newly created ones without requiring disk conversion or re-import.

**Does it support ARM64 servers?**  
Yes. Native `linux/arm64` binaries are released alongside `linux/amd64`, with automatic `AAVMF` UEFI firmware, `tpm-tis-device`, and `aarch64` image index matching.

> → Extended troubleshooting (nested KVM, Windows 11 VirtIO/TPM, VirtioFS setup, online guest disk expansion): **[docs/FAQ.md](./docs/FAQ.md)**

---

## 7. Verification Summary

- **Go Test Suite**: `go test -race -count=1 ./...` passes across all 9 tested packages (security guards, SSRF/path/QCOW2/VMDK validation, XML builders, anti-lockout networking, and dual-arch tests).
- **Live KVM E2E & UI Verification**: Verified on Ubuntu 24.04.1 LTS (`x86_64`) across 84 live CLI cases and 16 UI↔host bidirectional closed loops (provisioning, noVNC, snapshots, NICs, disk QoS/resize, CD-ROM, rescue mode, password reset, reinstall, template export, single/range `iptables` DNAT, and external `virsh` state sync) with zero residual artifacts.
- **Reproducible Host Smoke Tests**: Run read-only preflight, SSH-22 lockout guard, SSRF guard, and system-path guard checks directly against any release binary using **[docs/TESTING.md](./docs/TESTING.md)**.

---

## 8. License, Third-Party Notices & Security

- **License**: **Free Community Edition** — free to use on personal and commercial self-hosted servers (pre-built binary distribution; see [LICENSE](./LICENSE) and [LICENSE-COMMUNITY.md](./LICENSE-COMMUNITY.md)).
- **Third-Party Open-Source Notices**: All open-source libraries used in GM VM (`go-libvirt` & `libvirtxml` Apache-2.0, `modernc.org/sqlite` / `gorilla/websocket` / `google/uuid` BSD, `noVNC` MPL-2.0, `Vue` / `Naive UI` / `Tailwind CSS` MIT) are attributed in [THIRD-PARTY-NOTICES.md](./THIRD-PARTY-NOTICES.md).
- **OS Images & Trademarks**: GM VM does not distribute OS images. All operating system names, logos, and trademarks belong to their respective owners and are used strictly for visual identification.
- **Community**: Join the **[GMSSH Discord](https://discord.gg/ZwjKdRG8en)** for KVM/libvirt troubleshooting, templates, and feature requests.
- **Security Reporting**: See [SECURITY.md](./SECURITY.md) or report vulnerabilities privately via [GitHub Security Advisories](https://github.com/GMSSH/gm-vm/security/advisories).
- **Ecosystem**: Built by the team behind **[GMSSH](https://gmssh.com)** (*No Panel to Install. Just SSH.*) — star the main project at **[github.com/GMSSH/GMSSH](https://github.com/GMSSH/GMSSH)**.

---

## 9. Roadmap & Changelog

**Planned Directions**:
- Cross-host cold migration and template sync.
- Scheduled VM backup export to S3 / WebDAV remote storage with checksum verification.
- Fine-grained resource quota alerts and Prometheus metrics export.

→ Release history: **[CHANGELOG.md](./CHANGELOG.md)** · **[GitHub Releases](https://github.com/GMSSH/gm-vm/releases)**
