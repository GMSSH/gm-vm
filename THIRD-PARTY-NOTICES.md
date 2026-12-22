# Third-Party Open-Source Software Notices

GM VM incorporates the following third-party open-source software components. Each component remains licensed under its respective original open-source license. Both this file and `LICENSE-COMMUNITY.md` are bundled inside every pre-built release archive.

---

## Backend Dependencies (Go — Compiled with `CGO_ENABLED=0`)

| Package | Version | License | Upstream |
| :--- | :--- | :--- | :--- |
| `github.com/digitalocean/go-libvirt` | `v0.0.0-20261013` | Apache-2.0 | https://github.com/digitalocean/go-libvirt |
| `libvirt.org/go/libvirtxml` | `v1.12010.0` | Apache-2.0 | https://gitlab.com/libvirt/libvirt-go-xml-module |
| `modernc.org/sqlite` | `v1.36.1` | BSD-3-Clause | https://gitlab.com/cznic/sqlite |
| `modernc.org/libc` / `mathutil` / `memory` | `v1.61.13` | BSD-3-Clause | https://gitlab.com/cznic/libc |
| `github.com/gorilla/websocket` | `v1.5.3` | BSD-2-Clause | https://github.com/gorilla/websocket |
| `github.com/google/uuid` | `v1.6.0` | BSD-3-Clause | https://github.com/google/uuid |
| `golang.org/x/crypto` / `sys` / `exp` | `v0.48.0` / `v0.41.0` | BSD-3-Clause | https://cs.opensource.google/go/x/crypto |
| `github.com/dustin/go-humanize` | `v1.0.1` | MIT | https://github.com/dustin/go-humanize |
| `github.com/mattn/go-isatty` | `v0.0.20` | MIT | https://github.com/mattn/go-isatty |
| `github.com/ncruces/go-strftime` | `v0.1.9` | MIT | https://github.com/ncruces/go-strftime |
| `github.com/remyoudompheng/bigfft` | `v0.0.0-20230129` | BSD-3-Clause | https://github.com/remyoudompheng/bigfft |

> **Zero-CGO Linkage Note**: GM VM is compiled statically with `CGO_ENABLED=0` and communicates with `libvirtd` exclusively over the libvirt RPC Unix socket protocol via `go-libvirt`. It does **not** link against `libvirt.so` or any GPL/LGPL C shared library.

---

## Frontend Dependencies (Web UI)

| Package | Version | License | Upstream |
| :--- | :--- | :--- | :--- |
| `@novnc/novnc` | `^1.6.0` | **MPL-2.0** (unmodified upstream) | https://github.com/novnc/noVNC |
| `vue` | `^3.5.42` | MIT | https://github.com/vuejs/core |
| `vue-router` | `^5.4.0` | MIT | https://github.com/vuejs/router |
| `vue-i18n` | `^11.4.13` | MIT | https://github.com/intlify/vue-i18n |
| `pinia` | `^4.0.3` | MIT | https://github.com/vuejs/pinia |
| `pinia-plugin-persistedstate` | `^4.7.1` | MIT | https://github.com/prazdevs/pinia-plugin-persistedstate |
| `naive-ui` | `^2.45.3` | MIT | https://github.com/tusen-ai/naive-ui |
| `@vueuse/core` | `^15.0.0` | MIT | https://github.com/vueuse/vueuse |
| `tailwindcss` | `^4.3.3` | MIT | https://github.com/tailwindlabs/tailwindcss |
| `lucide` (menu icons) | — | ISC | https://github.com/lucide-icons/lucide |

### MPL-2.0 Source Availability Notice (`@novnc/novnc`)

GM VM bundles the unmodified upstream `@novnc/novnc` client library licensed under the **Mozilla Public License 2.0 (MPL-2.0)**. The complete MPL-2.0 license text is available at https://www.mozilla.org/en-US/MPL/2.0/, and the corresponding unmodified source code for `@novnc/novnc` is publicly available at https://github.com/novnc/noVNC.

### Apache-2.0 License Reference

Components licensed under the Apache License, Version 2.0 (`go-libvirt`, `libvirtxml`) are distributed unmodified. A copy of the Apache-2.0 license is available at https://www.apache.org/licenses/LICENSE-2.0.

---

## Operating System Names, Logos & Host Tools

- All operating system names, trademarks, and brand marks displayed in the UI for visual guest identification (including Ubuntu, Debian, Rocky Linux, AlmaLinux, CentOS, Fedora, Red Hat, Alpine Linux, Arch Linux, openSUSE, Kali Linux, Anolis OS, OpenCloudOS, openEuler, FreeBSD, OpenWrt, and Windows) are the property of their respective owners.
- Host virtualization packages (`qemu-kvm`, `libvirt`, `ovmf`, `swtpm`, `virtiofsd`, `iptables`, `openvswitch`) are installed and managed separately via the user's Linux distribution package manager under their respective open-source licenses.
