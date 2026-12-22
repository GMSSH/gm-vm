<div align="center">

# GM VM —— 面向 Linux 宿主机的免费 KVM 虚拟机管理器

<p align="center"><a href="#8-许可声明版权归属与安全反馈"><img src="https://img.shields.io/badge/版本定位-免费社区版-10b981.svg" alt="免费社区版" height="20" align="absmiddle"></a> <a href="#1-核心优势为什么选-gm-vm"><img src="https://img.shields.io/badge/引擎-KVM%20%2F%20libvirt%20%2F%20QEMU-6366f1.svg" alt="KVM libvirt QEMU" height="20" align="absmiddle"></a> <a href="#1-核心优势为什么选-gm-vm"><img src="https://img.shields.io/badge/架构-linux%2Famd64%20%7C%20arm64-0ea5e9.svg" alt="amd64 and arm64" height="20" align="absmiddle"></a> <a href="#1-核心优势为什么选-gm-vm"><img src="https://img.shields.io/badge/部署包-~5.8%20MB%20纯%20Go%20零%20CGO-14b8a6.svg" alt="约 5.8 MB 纯 Go 零 CGO" height="20" align="absmiddle"></a> <a href="#4-安装与使用"><img src="https://img.shields.io/badge/Docker-无需依赖-3b82f6.svg" alt="无需 Docker" height="20" align="absmiddle"></a> <a href="./CHANGELOG.md"><img src="https://img.shields.io/badge/版本-v1.0.0%20(2026--12--22)-334155.svg" alt="版本 v1.0.0" height="20" align="absmiddle"></a></p>

<p align="center"><a href="./README.md">English</a> · <strong>简体中文</strong></p>

</div>

**GM VM（应用 ID `official/vm`）是一款面向现有 Linux 服务器的免费 KVM / libvirt 虚拟机管理器。** 它以纯 Go 零 CGO 单二进制形态运行，直接复用宿主机原生 KVM/QEMU 与 `libvirtd`，无需重装整机系统、无需 Docker、不开放独立公网管理端口，通过内置向导、noVNC 控制台、Cloud-Init 初始化与防失联网络护栏，在单台 Linux 服务器上完成虚拟机全生命周期管理。

> **发布模式**：**免费社区版**（当前版本全量核心功能面向个人与商业自建服务器免费使用，采用预编译安装包分发）。本 GitHub 仓库用于发布官方文档、架构图、功能与安全验证记录、CLI 手册、预编译 Releases 与社区问题反馈。
>
> **官方入口**：[极目Linux桌面(GMSSH) 官网](https://gm.cn) · [GMSSH 主仓库](https://github.com/GMSSH/GMSSH) · [文档索引](./docs/README.md) · [系统架构](./docs/ARCHITECTURE.md) · [网络与防失联指南](./docs/NETWORKING.md) · [CLI 与 API](./docs/CLI_API.md) · [自检与验证指南](./docs/TESTING.md) · [常见问题](./docs/FAQ.md) · [更新日志](./CHANGELOG.md) · [Releases](https://github.com/GMSSH/gm-vm/releases) · [安全反馈](./SECURITY.md) · *最近更新：2026-12-22*

| 关键事实 | 说明 |
| :--- | :--- |
| **版本与授权** | **免费社区版**（当前版本全量核心功能免费使用，个人 / 商业自建环境通用） |
| **部署形态** | 纯 Go 零 CGO 单二进制（压缩包约 **5.4–5.8 MB**），支持 `linux/amd64` 与 `linux/arm64`，**无需 Docker** |
| **公网暴露面** | **零额外公网管理端口**；VNC 仅监听 `127.0.0.1`，通过 [极目Linux桌面(GMSSH)](https://gm.cn) SSH 通道接入 |
| **虚拟化兼容** | 直接基于宿主机原生 KVM / libvirt / QEMU，支持**无感接管已有 libvirt 虚拟机与外部存储卷** |
| **验证记录** | `2026-12-22` · `go test -race` 9/9 包通过 · 84 项 KVM CLI 实测（83/84 通过，1 项为缺失可选 `virtiofsd` 预期降级）· 16 项真机 UI↔宿主机双向闭环零残留 |

---

## 1. 核心优势：为什么选 GM VM

| 核心优势 | 解决的真实痛点 |
| :--- | :--- |
| **保留现有 Linux 系统，免重装、免 Docker、仅 ~5.8 MB** | 直接运行在已有业务（Nginx、Docker、数据库）的 Ubuntu / Debian / Rocky / AlmaLinux 宿主机上。纯 Go 零 CGO 单二进制（`linux/amd64` 与 `linux/arm64`）+ 内置 SQLite，无需清空整盘重装专用虚拟化发行版，也无需部署容器底座。 |
| **零独立公网管理端口 + VNC 严格回环绑定** | 不在宿主机额外开放公网 Web 管理端口、免独立面板账号，控制流与界面均复用现有 SSH 22 端口经 [极目Linux桌面(GMSSH)](https://gm.cn) 本地安全通道接入；每台虚拟机的 VNC 仅监听 `127.0.0.1`。 |
| **面向生产与云主机的防失联网络护栏** | 单公网 IP 云服务器开箱即用默认 NAT + **单端口/端口段 DNAT 转发**（实时冲突检测 + 强拦截 SSH 22 端口）；新建虚拟网络自动拦截与宿主机路由重叠的网段；空闲物理网卡支持**原生一键建桥**，选中管理出口网卡强制触发高危门禁与 90 秒自动回滚指引。 |
| **Cloud-Init 快速建机 + Win11 自动挂 VirtIO + 存量无感接管** | 基于本地已缓存云镜像快速初始化（自动生成随机 SHA-512 凭据与 SSH 公钥）；Windows 10/11 安装时自动挂载从镜像库缓存的 `virtio-win.iso` 驱动盘并按架构匹配 UEFI/TPM；导入 QCOW2/IMG/VMDK/VHDX 时强校验拦截外部 backing 逃逸；宿主机已有 `virsh` 虚拟机零迁移直接识别接管。 |
| **完整硬件生命周期 + 60+ 可编排 JSON-RPC CLI** | 独立 6 页签详情窗口覆盖 10m–24h 监控、显卡/硬盘总线调优、多网卡防欺骗与限速、快照与定时策略、系统盘/数据盘独立扩容与 IO 限速、离线改密、一键重装、救援模式与模板导出，底层全能力均可通过 60+ CLI 命令自动化调用。 |

### 它是如何工作的

![GM VM 工作原理](./docs/images/how-it-works-zh.svg)

---

## 2. 系统架构与核心能力全景

### 分层系统架构

![GM VM 系统架构](./docs/images/architecture-zh.svg)

### 防失联网络与三种安全接入路径

![防失联网络架构](./docs/images/networking-anti-lockout-zh.svg)

### 三模式建机与虚拟机全生命周期

![三模式建机与生命周期](./docs/images/provisioning-lifecycle-zh.svg)

### 详细能力矩阵

| 能力维度 | 工程实现 |
| :--- | :--- |
| **3 步建机与多系统支持** | 支持 **Cloud-Init 云镜像快速建机**（基于已缓存镜像，自动生成登录密码/SSH 公钥/静态 IP/开机自启）、**ISO 光驱安装**（Windows 10/11 自动挂载本地已缓存的 `virtio-win.iso` 驱动盘、按架构匹配 UEFI/OVMF 与 TPM）以及 **现有磁盘导入**（QCOW2 / IMG / RAW / VMDK / VHD / VHDX）。 |
| **完整硬件与高阶维护** | 支持独立详情窗口 6 大页签：性能监控（10m/1h/6h/24h）、规格/显卡（VGA/VirtIO/Bochs/QXL/Cirrus）/硬盘总线（VirtIO/SATA/SCSI/IDE）修改、多网卡热插拔与防欺骗（nwfilter）限速、快照及定时快照策略、系统盘与数据盘独立扩容（含 Guest Agent 在线扩分区指引）、磁盘 IO QoS 限速、光驱挂载弹出、离线/在线重置密码、一键重装（保留网卡与备注）、救援模式、模板导出、VirtioFS 共享目录与 USB/PCIe 直通设备检测。 |
| **内置 noVNC 控制台** | 浏览器内直连图形控制台（VNC 仅监听 `127.0.0.1`，经本地安全桥接中转），提供文本输入、组合键（`Ctrl+Alt+Del` / TTY 切换 / 光驱装机快捷键）、自适应窗口与截图能力。 |
| **防失联网络与端口转发** | 默认采用零断网风险的 NAT + **单端口/端口段 DNAT 转发**（含实时冲突检测、一键预设、SSH 22 端口防锁死拦截）；支持 NAT / 隔离虚拟网络（自动拦截与宿主机路由重叠的网段）、IPAM 地址池；针对物理桥接提供**空闲网卡原生一键建桥**，选中宿主机管理出口网卡时强制触发高危确认门禁与 90 秒自动回滚预案指引。 |
| **镜像索引与存储池管理** | 内置分类镜像索引（Linux / Windows / 国产发行版 / 软路由 / 驱动）与上游公开镜像站实时搜索，支持国内加速源/官方源切换、并发线程与代理配置；支持多目录存储池、外部大容量卷扫描接管与已有 libvirt 虚拟机识别。 |
| **纵深安全与零 CGO 架构** | 纯 Go 通过 `go-libvirt` 经本地 Unix Socket 与 `libvirtd` 通信（零 CGO、无外部 C 依赖）；全路径严格校验拦截系统目录（如 `/etc`、`/opt/gm`、`/tmp`）、阻止 QCOW2 外部 backing file 与恶意 VMDK 描述符逃逸、阻止下载 URL 访问回环/内网/云元数据 SSRF 地址，并内置全量操作审计日志。 |

---

## 3. 架构形态对比参考

下表按常见 Linux 虚拟化管理形态做客观架构对比，帮助你判断 GM VM 是否适合当前场景：

| 对比维度 | 纯命令行（`virsh` / `virt-install`） | 独立虚拟化专用发行版（典型） | 开放公网 Web 端口的管理面板（典型） | **GM VM（搭配 GMSSH）** |
| :--- | :---: | :---: | :---: | :---: |
| **是否需要清空重装宿主机 OS** | 否 | 通常需要整盘安装 | 否 | **否（直接运行在现有 Linux）** |
| **公网管理端口暴露** | 无 | 需开放 Web 管理端口 | 需开放 Web 管理端口 | **无（SSH 通道 + 本地 Socket）** |
| **Docker / 外部数据库依赖** | 无 | 独立系统栈 | 视具体方案而定 | **无（纯 Go 单二进制 + 内置 SQLite）** |
| **可视化建机与 VNC 控制台** | 无（需额外配置） | 内置 | 内置 | **内置向导 + 本机回环 noVNC** |
| **单公网 IP 端口转发与防失联** | 需手写 `iptables` | 需手工或额外网关 | 部分支持 | **内置单口/端口段转发 + SSH 22 保护** |
| **多节点集群 HA / 热迁移** | 需手工搭建 | **原生强项** | 部分支持 | **暂不支持（聚焦单机轻量化）** |

> **适用性说明**：如果你需要大规模多节点集群高可用（HA）、分布式存储（Ceph）与跨物理机实时热迁移，建议选择成熟的专用虚拟化平台；如果你的目标是在现有单台或多台独立 Linux 服务器上以极低开销、无公网面板暴露面快速管理 KVM 虚拟机，GM VM 是更轻量的选择。

---

## 4. 安装与使用

### 前置条件
- **支持系统**：Linux（`amd64` / `arm64`），推荐 Ubuntu 22.04/24.04、Debian 11/12、Rocky/AlmaLinux 8/9 等主流发行版。
- **硬件要求**：宿主机支持硬件虚拟化（Intel VT-x / AMD-V / ARM64 KVM）或云主机嵌套虚拟化；若尚未安装 `qemu-kvm` / `libvirt`，GM VM 的 0-to-1 环境预检可自动识别缺失组件并引导一键安装。
- **不适用场景**：Windows / macOS 宿主机、不支持 KVM 虚拟化的容器环境（如无 `/dev/kvm` 的 OpenVZ/LXC），或需要跨机实时热迁移的企业级超融合集群。

### 方式一：通过极目Linux桌面(GMSSH) 应用中心一键安装（推荐）

1. 使用 **[极目Linux桌面(GMSSH)](https://gm.cn)**（[github.com/GMSSH/GMSSH](https://github.com/GMSSH/GMSSH)）通过 SSH 连接你的 Linux 服务器（无需安装传统 Web 面板）。
2. 打开 **应用中心** → 搜索 **虚拟机管理器** → 点击 **安装**。
3. 打开 **虚拟机管理器**：首次使用如提示缺少 KVM/libvirt 组件，点击 **一键安装环境** → 前往 **镜像库** 下载系统镜像 → 点击 **创建虚拟机** 即可启动。

### 方式二：手动导入预编译安装包 / CLI 调用

从 [GitHub Releases](https://github.com/GMSSH/gm-vm/releases) 下载对应架构的发行包并校验 `SHA256SUMS.txt`：

```bash
# 1. 下载 v1.0.0 发行包并核对 SHA-256（ARM64 服务器请替换为 arm64）
curl -fLO "https://github.com/GMSSH/gm-vm/releases/download/v1.0.0/gmvm-app-linux-amd64-v1.0.0.tar.gz"
curl -fLO "https://github.com/GMSSH/gm-vm/releases/download/v1.0.0/SHA256SUMS.txt"
sha256sum -c SHA256SUMS.txt --ignore-missing

# 2. 解压并运行宿主机 KVM/libvirt 环境预检（输出 JSON）
mkdir -p gmvm && tar -xzf gmvm-app-linux-amd64-v1.0.0.tar.gz -C gmvm
./gmvm/app/bin/main vm-preflight

# 3. 查看当前宿主机虚拟机与端口转发规则
./gmvm/app/bin/main vm-list
./gmvm/app/bin/main vm-portfwd-list
```

> → 更多使用手册：**[网络与防失联指南](./docs/NETWORKING.md)** · **[60+ CLI 与自动化 API 手册](./docs/CLI_API.md)** · **[宿主机自检与验证指南](./docs/TESTING.md)** · **[常见问题与排错](./docs/FAQ.md)**

---

## 5. 界面预览

> 截图均采集自真实 Ubuntu 24.04 KVM 宿主机实测环境，公网地址均已脱敏处理。

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/screenshots/01-instances-list.png" alt="虚拟机实例列表 — 多选批量操作与实时资源水位" />
      <br /><sub><b>虚拟机列表与批量管控</b> — 多选复选框、超卖水位、卡片/列表双视图</sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/screenshots/02-create-wizard.png" alt="3 步建机向导 — 硬件、显卡、硬盘接口与 Cloud-Init" />
      <br /><sub><b>3 步创建向导</b> — 支持云镜像/ISO/磁盘导入、自定义显卡与硬盘接口</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/screenshots/03-vnc-console.png" alt="内置 noVNC 图形控制台" />
      <br /><sub><b>内置 noVNC 控制台</b> — 本机回环桥接、组合键菜单与一键截图</sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/screenshots/04-detail-monitor.png" alt="独立详情窗口 — 性能监控与 6 大管理页签" />
      <br /><sub><b>独立详情窗口</b> — 4 档走势监控、网卡/快照/磁盘/系统维护全集成</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/screenshots/05-networks-bridge.png" alt="网络与端口转发 — 统一防失联预检弹窗" />
      <br /><sub><b>网络与桥接安全预检</b> — 管理口高危门禁、单口/端口段 DNAT 转发</sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/screenshots/06-image-library.png" alt="镜像库与上游镜像站实时搜索" />
      <br /><sub><b>镜像库与远程搜索</b> — 分类检索、国内/官方源切换与下载加速设置</sub>
    </td>
  </tr>
</table>

---

## 6. 常见问题（FAQ）

**为什么这里发布的是预编译发行包而非源码？**  
GM VM 采用 **免费社区版（Free Community Edition）** 模式发布（详见 [LICENSE](./LICENSE) / [LICENSE-COMMUNITY.md](./LICENSE-COMMUNITY.md)）：当前版本全量核心虚拟机管理功能面向个人与商业自建服务器免费使用，无强制登录与商业遥测，应用源码保持闭源维护。每个 Release 压缩包均附带 `SHA256SUMS.txt`、`LICENSE-COMMUNITY.md` 与完整的第三方开源协议归属 [THIRD-PARTY-NOTICES.md](./THIRD-PARTY-NOTICES.md)，你也可以按照 [docs/TESTING.md](./docs/TESTING.md) 在自有宿主机上复现所有只读与安全护栏自检。

**镜像库里的 Ubuntu / Windows 镜像是 GM VM 自己托管的吗？**  
不是。GM VM **不托管、不二次分发**任何操作系统 ISO 或云镜像文件。镜像库仅提供指向发行版官方源与公开镜像站的下载索引；用户下载并使用 Windows 或其他商业操作系统镜像时，请自行遵守对应厂商的许可协议。

**只有 1 个公网 IP 的云服务器怎么访问虚拟机？**  
推荐使用默认的 **NAT 共享网络 + 快捷端口转发**（如将宿主机 `2202` 转发至虚拟机 `22`，或将 `28100-28102` 端口段转发给业务服务），无需改动宿主机管理网卡，避免单公网 IP 云主机因 MAC 绑定导致的 SSH 失联。

**宿主机上之前用 `virsh` 建好的虚拟机能接管吗？**  
可以。GM VM 直接通过 libvirt API 枚举宿主机全部域，无需迁移磁盘即可在列表中识别与管理已有虚拟机，并支持通过「存储池」发现与纳管外部存储目录。

**支持 ARM64（如树莓派、鲲鹏、AWS Graviton）服务器吗？**  
支持。提供原生 `linux/arm64` 静态构建包，并针对 ARM64 自动适配 `AAVMF` UEFI 固件、`tpm-tis-device` 与 `aarch64` 镜像索引。

> → 更多问答（嵌套虚拟化、Windows 11 VirtIO/TPM 安装、VirtioFS 共享目录、在线扩分区）：**[docs/FAQ.md](./docs/FAQ.md)**

---

## 7. 验证与质量记录

- **单元测试**：后端 9 个核心 Go 包全部通过 `go test -race -count=1 ./...`（含防失联、路径安全、SSRF、QCOW2/VMDK 校验、XML 构造与双架构测试）。
- **端到端与真机回归**：在 Ubuntu 24.04.1 LTS KVM 实测宿主机完成 84 项 CLI 链路验证与 16 项真机 UI↔宿主机双向闭环验证（建机/开机/VNC/快照/网卡/数据盘 QoS 与扩容/光驱/救援/改密/重装/导出/单口与端口段 `iptables` 转发/终端外改回传），全部测试对象删清零残留。
- **可复现宿主机自检**：任意用户均可对照 **[docs/TESTING.md](./docs/TESTING.md)** 在自有服务器上直接对 Release 二进制执行只读预检、SSH 22 拦截、SSRF 防护与敏感路径拦截校验。

---

## 8. 许可声明、版权归属与安全反馈

- **软件许可**：**免费社区版**，面向个人与商业自建服务器免费使用（预编译二进制分发，完整条款见 [LICENSE](./LICENSE) 与 [LICENSE-COMMUNITY.md](./LICENSE-COMMUNITY.md)）。
- **第三方开源组件声明**：本软件使用的第三方开源组件（包括但不限于 `go-libvirt` / `libvirtxml` Apache-2.0、`modernc.org/sqlite` / `gorilla/websocket` / `google/uuid` BSD、`noVNC` MPL-2.0、`Vue` / `Naive UI` / `Tailwind CSS` MIT）完整清单与原许可文本见 [THIRD-PARTY-NOTICES.md](./THIRD-PARTY-NOTICES.md)。
- **镜像与商标声明**：GM VM 不分发任何操作系统镜像；文中与界面中涉及的操作系统名称、商标及图标均归其各自权利人所有，仅作客机系统识别之用。
- **安全漏洞反馈**：请查阅 [SECURITY.md](./SECURITY.md) 并通过 [GitHub Security Advisories](https://github.com/GMSSH/gm-vm/security/advisories) 私密反馈。
- **所属生态**：由 **[极目Linux桌面(GMSSH)](https://gm.cn)** 团队构建，欢迎前往主仓库 **[github.com/GMSSH/GMSSH](https://github.com/GMSSH/GMSSH)** 点 Star 关注。

---

## 9. 路线图与更新日志

**演进方向**：
- 跨宿主机冷迁移与镜像模板同步。
- 虚拟机备份导出至 S3 / WebDAV 远端对象存储与定时校验。
- 更细粒度的资源配额告警与 Prometheus 指标导出。

→ 版本更新记录：**[CHANGELOG.md](./CHANGELOG.md)** · **[GitHub Releases](https://github.com/GMSSH/gm-vm/releases)**
