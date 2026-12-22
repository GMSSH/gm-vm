# GM VM Documentation Index

- **[English README](../README.md)** · **[简体中文 README](../README_ZH.md)**
- **[System Architecture](./ARCHITECTURE.md)** — Zero-CGO Go engine, `libvirtd` RPC integration, loopback noVNC bridge, and 3-mode provisioning pipeline.
- **[Networking & Anti-Lockout Guide](./NETWORKING.md)** — Default NAT + single/range DNAT port forwarding, SSH port `22` protection, idle-NIC native bridging, management-NIC high-risk preflight gate, and IPAM pools.
- **[CLI & Automation API Reference](./CLI_API.md)** — 60+ JSON-RPC CLI commands (`vm-preflight`, `vm-create`, `vm-portfwd-save`, `vm-bridge-create`, etc.).
- **[Self-Verification & Smoke Testing Guide](./TESTING.md)** — Reproducible read-only preflight, SSH-22 guard, SSRF guard, and system-path guard CLI verification steps.
- **[FAQ & Troubleshooting](./FAQ.md)** — Nested virtualization, Windows 11 VirtIO/UEFI/TPM, ARM64 support, VirtioFS shared folders, online guest disk expansion, and existing libvirt VM adoption.
- **[Security Policy](../SECURITY.md)** · **[License](../LICENSE)** · **[Binary License](../LICENSE-COMMUNITY.md)** · **[Third-Party Notices](../THIRD-PARTY-NOTICES.md)** · **[Changelog](../CHANGELOG.md)**
