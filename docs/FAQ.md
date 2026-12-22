# FAQ & Troubleshooting / 常见问题与排错

## 1. Environment & Compatibility

**Can I run GM VM on a cloud VPS with nested virtualization?**  
Yes. As long as `/dev/kvm` is exposed by your cloud provider (nested virtualization enabled), GM VM runs hardware-accelerated KVM guests cleanly. Run `./app/bin/main vm-preflight` to verify `kvm_available: true`.

**Why does my cloud server say "Docker FORWARD policy is DROP"?**  
Installing Docker changes the host `iptables` `FORWARD` chain default policy to `DROP`, which can block NAT VM outbound traffic. Open **Networks** → click **One-Click Fix** (`vm-network-fix`) to insert scoped forwarding rules for `virbr0` without altering your SSH or Docker rules.

**Does GM VM work on ARM64 servers?**  
Yes. Use the `linux-arm64` package. GM VM automatically matches `AAVMF` UEFI firmware, `tpm-tis-device`, supported QEMU video devices, and `aarch64` images.

---

## 2. Windows 10 / 11 Guests

**Why can't the Windows installer see my VirtIO disk or network card?**  
In Step 1 of the Create Wizard, select your Windows ISO and ensure **"Auto-mount Windows VirtIO Driver ISO"** is enabled (download `virtio-win.iso` from the Image Library first). During Windows Setup, click **Load driver** and browse the mounted VirtIO CD-ROM (`viostor` for disk, `NetKVM` for network).

**Does GM VM provide Windows ISO downloads or product keys?**  
No. GM VM never hosts or redistributes Windows ISOs or license keys. You must obtain Windows installation media and valid licenses directly from Microsoft or authorized channels.

---

## 3. Storage, Snapshots & Shared Folders

**I resized a VM disk—why doesn't `df -h` inside the guest show the new space yet?**  
Resizing the virtual QCOW2 disk expands the underlying block device; the guest OS partition and filesystem still need to grow. Click **Expand Guest Partition** (`vm-disk-expand-guest`) in **Detail → Disks & CD-ROM** to trigger online expansion via QEMU Guest Agent, or copy the exact `growpart` / `resize2fs` / `Resize-Partition` command shown by GM VM.

**Why does VirtioFS Shared Folder say `virtiofsd` is missing?**  
`virtiofsd` is an optional host package not installed by default on minimal Linux servers. Click **View details** inside the error alert to copy the install command:
- Ubuntu / Debian: `apt install -y virtiofsd`
- Rocky / RHEL / CentOS: `dnf install -y virtiofsd`

---

## 4. Adoption & Clean Uninstall

**Will removing a custom Storage Pool delete my VM files?**  
No. Removing a storage pool only removes its configuration entry from GM VM; all existing files on disk remain untouched.

**Will uninstalling GM VM delete my running KVM virtual machines?**  
No. VMs are managed directly by host `libvirtd` and stored as standard QCOW2 disks under `/opt/gm/vm-storage/instances/` (or your custom pool). Existing VMs continue running independently and remain manageable via `virsh`.
