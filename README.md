# ZWRT-F7005MV3 PlusCN 1.0

本 README 对应 Fork 的 `pluscn-1.0` 定制分支。原始 `full` 分支保持独立，不在本分支修改。

## 定制目标

基于上游 [fxfall/ZWRT](https://github.com/fxfall/ZWRT)，为 ZTE ZXHN F7005MV3 构建精简自用固件。

**保留：**
- 上游 F7005MV3 设备适配与底层驱动。
- PON、OMCI、PPPoE、NPU / 硬件加速相关上游实现。
- 猫饭主题与首页面板：`luci-theme-maofan`、`luci-app-maofan`、`maofan-data`、`maofan-stun`。
- LuCI 简体中文界面及现有设备管理功能。

**只额外加入以下服务与管理工具：**
- **Mosquitto MQTT**：Broker、客户端工具、LuCI 管理页和简体中文翻译。
- **AdGuard Home**：核心程序、LuCI 管理页和简体中文翻译。
- **MosDNS v5**：核心、LuCI 管理页、GeoIP / Geosite 数据及简体中文翻译。
- **UPnP**：`miniupnpd-nftables` 后端、LuCI 管理页和简体中文翻译。
- **Lucky 标准轻量版**：Lucky 核心、LuCI 管理页和简体中文翻译；不使用体积更大的 Wanji 全能版。
- **ShellCrash**：只把官方安装脚本集成进固件，提供 `shellcrash-install` 安装入口；不打包 ShellCrash 运行文件、Mihomo / Sing-box 代理内核及 GeoIP / GeoSite 规则库，首次安装或使用时由用户自行下载，避免明显增加固件体积。
- **Tailscale**：AArch64 组网核心、LuCI Community 管理页和简体中文翻译，用于远程组网。
- **nlbwmon**：设备流量统计核心、LuCI 管理页和简体中文翻译，用于查看各设备的流量累计与统计；与猫饭首页的实时网速展示用途不同。

不额外打包 Prism、FlowProxy、dae、Lumen、ZeroTier、WireGuard、WoL 监控、ZTE IPTV 插件套件及 USB 4G/5G 拨号组件。Lucky 已覆盖的 DDNS、反向代理、端口转发、证书等功能不再重复堆叠独立插件。ShellCrash 仅预置安装脚本，代理内核与规则由用户自行下载。

## 新增工具说明

| 工具 | 固件集成内容 | 运行与下载策略 |
|---|---|---|
| Lucky | 标准轻量版核心 + LuCI 中文管理页 | 不选 Wanji 全能版；按需配置和使用 |
| ShellCrash | 仅官方安装脚本，命令为 `shellcrash-install` | Mihomo / Sing-box 核心、ShellCrash 运行文件及规则库不随固件打包，安装后自行下载 |
| Tailscale | AArch64 核心 + LuCI Community 中文管理页 | 用于远程组网；首次使用时在 LuCI 中检查服务状态并按需启用 |
| nlbwmon | 流量统计核心 + LuCI 中文管理页 | 用于设备累计流量统计；默认不作为必须常驻服务，按需启用 |

以上组件会随 PlusCN 固件一起构建。README 中列出的集成内容表示工作流已配置打包，不代表已经完成真机功能验证；实际可用性以对应构建成功、软件包清单和刷机后的检查为准。

## DNS 与服务默认行为

为避免和用户自己的 ShellCrash、dnsmasq 及现有 DNS 规则冲突：

| 组件 | 默认状态 | 端口 / 接管行为 |
|---|---|---|
| AdGuard Home | `enabled=0` | `redirect=none`；不自动接管 dnsmasq，不抢占 53 端口；同时移除 LuCI 包安装时自动 enable 服务的行为 |
| MosDNS v5 | `enabled=0` | `redirect=0`；默认监听配置端口 5335，不自动重定向 DNS |
| UPnP | `enabled=0` | nftables 后端已编入镜像，但不会自动开放端口映射 |
| Mosquitto | 已编入镜像 | Broker、客户端与管理页可用；按需配置监听地址、认证及启动策略 |

首次启动默认将 LuCI 语言设为简体中文；不覆盖用户之后在界面中自行选择的语言。

## 上游版本与补丁策略

- 上游仓库：`fxfall/ZWRT`
- 上游分支：`next`
- 构建时执行 `git clone --depth 1 --branch next`，获取**启动构建时 next 分支的最新提交**。
- 工作流会把上游完整 commit SHA 写入构建日志、Actions 摘要和 Release，便于追溯实际源码版本。
- 编译前检查 F7005MV3 所需的 PON 关键补丁标记；该检查用于防止明显回退，不能代替真机验证。

上游 `next` 是活跃开发分支。最新提交不等于已经在 F7005MV3 真机验证稳定。上游 NPU、PON、SerDes、OMCI、硬件加速等底层改动可能引入回归；尤其不能为了追新而手工移植不适用于 ZX279133 的补丁。PlusCN 不修改上游受跟踪源码，而是跟随上游分支并额外加入独立软件包。

上游当前说明将 ZWRT v4.0 / ZFP V4.0 作为其新架构基线，并要求涉及内核补丁、NPU/PPU 微码时遵守补丁归口、零 offset / fuzz 和指令槽生命周期规则。PlusCN 不自行改写这些底层补丁。

## 构建与发布

- 定制分支：`pluscn-1.0`
- 工作流：`.github/workflows/build-f7005mv3-full.yml`（文件名沿用旧名称；工作流显示名称为 **Build ZWRT F7005MV3 PlusCN 1.0**）
- 构建方式：在 GitHub Actions 页面手动运行该 workflow，并选择 `pluscn-1.0` 分支。
- 自动 Release tag：`zwrt-F7005MV3-pluscn-1.0-<日期>-<上游短 SHA>`
- Release 清理只处理 PlusCN 自己的 tag，不会删除 `full`、`plus` 或其他版本的 Release；PlusCN Release 不会抢占仓库的 latest 标记。

构建成功后会收集固件镜像、manifest、校验文件等产物。**当前工作流配置提交不等于固件已编译成功**；必须以实际 Actions 运行结果和产物为准。

## 风险与刷机提醒

本仓库是个人定制构建，不是稳定发行版。编译通过只证明源码与软件包构建流程通过，不证明设备已经完成 PON O5 注册、OMCI 交互、PPPoE 拨号、NPU 卸载及长时间稳定性测试。

刷机前请：
1. 确认镜像目标确实是 ZTE ZXHN F7005MV3 / ZX279133。
2. 备份原厂固件、分区信息、PON 参数和校准数据。
3. 阅读上游设备文档中的分区与升级限制。
4. 优先保留可恢复路径；不要把其他型号的 DTS、分区表或镜像套用到本机。

