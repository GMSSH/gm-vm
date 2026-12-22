# Security Policy / 安全漏洞反馈政策

## Supported Versions / 支持版本

| Version | Status | Security Fixes |
| :--- | :---: | :---: |
| `v1.0.x` | Active / 当前维护 | Supported / 提供安全修复 |

---

## Reporting a Vulnerability / 漏洞私密上报方式

**Please do NOT report security vulnerabilities, VM escape vectors, path traversal issues, or privilege escalation bugs in public GitHub Issues.**  
**请勿在公开 GitHub Issues 中直接披露安全漏洞、虚拟化逃逸、路径穿越或提权问题。**

Please use GitHub's private reporting channel:
- **GitHub Security Advisories (Recommended / 推荐)**: https://github.com/GMSSH/gm-vm/security/advisories/new

### What to Include / 上报请尽量附带
1. **GM VM version & host architecture**: output of `uname -a` and package SHA-256.
2. **Host virtualization stack**: `libvirtd --version`, `qemu-system-x86_64 --version` (or `aarch64`), distro release.
3. **Minimal reproduction**: exact CLI command (`vm-*` JSON payload) or UI steps, plus expected vs. actual behavior.
4. **Impact assessment**: e.g., host file exposure via QCOW2/VMDK backing files, SSRF bypass, SSH lockout bypass, or local privilege boundary issue.

### Response Commitments / 响应承诺
- **Acknowledgment / 确认收到**: within **48 hours** (business days).
- **Triage & severity assessment / 复现与定级**: within **5 business days**.
- **Patch & disclosure / 修复与致谢**: we coordinate patch release first and credit reporters in release notes (unless anonymity is requested).

---

## Security Architecture & Boundaries / 安全架构与边界说明

- **Zero Public Admin Port**: GM VM opens no public web administration port. Control calls execute via [GMSSH](https://gmssh.com) SSH channels or trusted local root CLI access.
- **Loopback-Only VNC**: Every VM VNC graphics endpoint binds strictly to `127.0.0.1` and is accessed via authenticated local WebSocket bridging.
- **Anti-Lockout Guards**: Port forwarding explicitly rejects TCP port `22`; virtual network creation rejects subnets overlapping active host NICs; bridging a management uplink NIC requires explicit risk acknowledgment.
- **Image & Path Defense**: Host image imports, storage pools, and VirtioFS directories reject sensitive system roots (`/etc`, `/opt/gm`, `/root/.ssh`, `/tmp`), inspect image headers fail-closed to reject external QCOW2 backing chains / VMDK extents, and reject SSRF loopback/private/metadata URLs during custom image downloads.
- **Out of Scope**: Issues requiring pre-existing host `root` shell access to directly invoke `virsh` or modify host `/etc` files outside GM VM's interfaces are outside the application threat model.
