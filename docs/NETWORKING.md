# Networking & Anti-Lockout Guide / 网络与防失联指南

Single-IP cloud servers frequently enforce MAC binding and drop SSH immediately if the default-route physical NIC is migrated onto a bridge carelessly. GM VM is designed around **zero-lockout defaults** and tiered networking paths.

![Networking & Anti-Lockout](./images/networking-anti-lockout-en.svg)

---

## 1. Default Path (Recommended for Cloud VPS): NAT + Port Forwarding

- **Zero host NIC changes**: VMs connect to libvirt's `default` NAT bridge (`virbr0`, `192.168.122.0/24`) and reach the internet immediately.
- **Single-Port & Port-Range DNAT**: Expose guest SSH (`22`), RDP (`3389`), HTTP/HTTPS, or arbitrary port ranges (e.g., `28100-28102`) cleanly to `iptables` `PREROUTING`.
- **Built-in Guards**:
  - **SSH Port 22 Guard**: Any TCP rule or range covering host port `22` is rejected both in UI and backend.
  - **Live Overlap Detection**: Overlapping single ports or port ranges across all VMs are blocked before submission.
  - **Live Enable/Disable Toggle**: Pause or resume DNAT rules without deleting configuration.

Example (using RFC 5737 documentation IP `203.0.113.10`):
- `TCP 203.0.113.10:2202 → 192.168.122.75:22` (SSH access to Linux VM)
- `TCP 203.0.113.10:28100-28102 → 192.168.122.103:28100-28102` (Application port range)

---

## 2. Virtual Networks & IPAM Pools

- **NAT & Isolated Networks**: Create additional `libvirt` NAT or VM-only isolated subnets (e.g., `10.223.1.0/24`) with optional DHCP and autostart.
- **Host Route Overlap Defense**: Before creating any virtual network, GM VM compares its CIDR against every active host interface and rejects overlapping subnets so host routing is never hijacked.
- **IPAM Pools**: Manage static IPv4 ranges (`start_ip`–`end_ip`, gateway, DNS, optional VLAN ID) with automatic allocation and release tracking.

---

## 3. Physical Bridging (Linux Bridge & Open vSwitch)

GM VM distinguishes two physical NIC scenarios automatically:

1. **Idle Secondary NIC (Safe)**: When a physical NIC does not carry the host's default route, GM VM offers **1-Click Native Bridge Creation** (`vm-bridge-create`) supporting both Linux Bridge and Open vSwitch without interrupting SSH.
2. **Management Uplink NIC (High Risk)**: When the target NIC carries the host's default route, GM VM blocks unattended modification, displays a high-risk warning recommending NAT + Port Forwarding, and requires explicit operator confirmation (confirming multi-IP support and out-of-band VNC/IPMI access) before launching a 90-second auto-rollback guided workflow.
