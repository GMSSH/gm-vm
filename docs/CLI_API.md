# CLI & Automation API Reference / CLI 与自动化 API 手册

GM VM exposes **60+ JSON-RPC CLI commands** via `./app/bin/main <action> [--json '<payload>']`. All commands output structured JSON (`{"code": 0, "data": ...}`) suitable for shell automation, Ansible, and CI workflows.

---

## 1. Host Environment & Preflight

| Command | Purpose |
| :--- | :--- |
| `vm-preflight` | Inspect KVM/nested virt, `libvirtd`, `qemu`, `OVMF/AAVMF`, `swtpm`, host CPU/RAM/disk, and bridges |
| `vm-env-install` | Start background installation of missing KVM / libvirt / QEMU host packages |
| `vm-bootstrap` | Hydrate initial host status, VM list, networks, storage pools, images, and tasks |

```bash
./app/bin/main vm-preflight
```

## 2. Virtual Machine Lifecycle

| Command | Payload Example |
| :--- | :--- |
| `vm-list` | *(no payload)* |
| `vm-get` | `--json '{"name":"demo-alpine-01"}'` |
| `vm-create` | `--json '{"name":"web-01","provision_mode":"cloud_init","os_type":"linux","vcpus":2,"memory_mb":2048,"disk_gb":20,"firmware":"bios","image_id":"...","network":{"mode":"nat","source":"default"},"start_now":true}'` |
| `vm-action` | `--json '{"name":"web-01","action":"start|shutdown|reboot|force_off|pause|resume"}'` |
| `vm-update-spec` | `--json '{"name":"web-01","vcpus":4,"memory_mb":4096,"video_model":"virtio","disk_bus":"virtio","bandwidth_mbps":200}'` |
| `vm-update-remark` | `--json '{"name":"web-01","remark":"Staging node"}'` |
| `vm-rename` | `--json '{"name":"web-01","new_name":"web-02"}'` |
| `vm-clone` | `--json '{"source_name":"web-01","target_name":"web-01-clone","clone_mode":"full"}'` |
| `vm-delete` | `--json '{"name":"web-01","remove_storage":true}'` |
| `vm-metrics` | `--json '{"name":"web-01","range":"1h"}'` |

## 3. Disks, CD-ROM, Snapshots & Maintenance

| Command | Purpose |
| :--- | :--- |
| `vm-disk-attach` / `vm-disk-detach` | Attach or detach QCOW2 data disks (`virtio`, `scsi`, `sata`, `ide`) |
| `vm-disk-qos` | Set per-disk read/write MB/s and IOPS limits |
| `vm-disk-resize` | Resize system disk or a specific data disk (`{"name":"web-01","target":"vdb","new_size_gb":50}`) |
| `vm-disk-expand-guest` | Expand guest filesystem online via QEMU Guest Agent (or return exact manual commands) |
| `vm-cdrom-change` / `vm-boot-order` | Mount/eject ISO media and switch `disk` vs `cdrom` boot order |
| `vm-snapshot-list` / `create` / `revert` / `delete` | Manage disk/memory snapshots |
| `vm-snap-policy-get` / `set` / `delete` | Configure scheduled snapshot retention policies (`6h` / `24h` / `168h`) |
| `vm-guest-set-password` | Online (Guest Agent) or offline (SHA-512 Cloud-Init seed) password reset |
| `vm-reinstall` | Reinstall OS disk while preserving NICs, MACs, data disks, and remarks |
| `vm-rescue-enter` / `vm-rescue-exit` | Boot into a rescue ISO and restore normal disk boot |
| `vm-export-template` | Compress VM system disk into a reusable local QCOW2 image template |
| `vm-sharedfs-attach` / `detach` | Configure VirtioFS host shared folders |
| `vm-host-devices` / `vm-hostdev-attach` / `detach` | Inspect IOMMU/USB/PCIe inventory and attach/detach passthrough devices |

## 4. Networking, IPAM & Port Forwarding

| Command | Purpose |
| :--- | :--- |
| `vm-network-list` / `create` / `delete` | List, create (NAT/isolated with host-subnet overlap guard), and delete virtual networks |
| `vm-network-health` / `vm-network-fix` | Diagnose IPv4 forwarding, `virbr0`, `FORWARD` policy (e.g., Docker `DROP`), and OVS |
| `vm-bridge-create` | 1-click native Linux Bridge or OVS creation on idle non-management NICs |
| `vm-nic-attach` / `update` / `detach` | Hotplug VM NICs, toggle `nwfilter` anti-spoofing, and set bandwidth limits |
| `vm-portfwd-list` / `save` / `delete` | Manage single-port and port-range `iptables` DNAT rules (SSH port `22` protected) |
| `vm-ippool-list` / `save` / `delete` / `alloc` / `release` | Manage IPAM address pools and static IP allocations |

## 5. Images, Storage Pools, Tasks & Audit

| Command | Purpose |
| :--- | :--- |
| `vm-image-list` / `remote-search` / `download` / `import` / `delete` | Manage local images, upstream mirror search, and custom URL downloads (SSRF-guarded) |
| `vm-download-settings-get` / `set` | Configure download proxy, mirror prefix, and concurrency threads |
| `vm-storage-list` / `external-storage` / `save` / `delete` | Manage directory storage pools and adopt external storage volumes |
| `vm-task-list` / `get` / `cancel` / `resume` / `delete` | Inspect and control background download/clone/export tasks |
| `vm-audit-list` | Query structured operation audit logs |
