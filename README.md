# ZWRT-F7005MV3 PlusCN 1.0

本 README 对应 Fork 的 `pluscn-1.0` 定制分支。原始 `full` 分支保持独立，不在本分支修改。

## 定制目标

基于上游 [fxfall/ZWRT](https://github.com/fxfall/ZWRT)，为 ZTE ZXHN F7005MV3 构建精简自用固件。

**保留：**
- 上游 F7005MV3 设备适配与底层驱动。
- PON、OMCI、PPPoE、NPU / 硬件加速相关上游实现。
- 猫饭主题与首页面板：`luci-theme-maofan`、`luci-app-maofan`、`maofan-data`、`maofan-stun`。
- LuCI 简体中文界面及现有设备管理功能。

**当前固件实际集成以下服务与管理工具：**
- **Mosquitto MQTT**：Broker、客户端工具、LuCI 管理页和简体中文翻译。
- **AdGuard Home**：核心程序、LuCI 管理页和简体中文翻译。
- **UPnP**：`miniupnpd-nftables` 后端、LuCI 管理页和简体中文翻译。
- **ShellCrash**：只把官方安装脚本集成进固件，提供 `shellcrash-install` 安装入口；不打包 ShellCrash 运行文件、Mihomo / Sing-box 代理内核及 GeoIP / GeoSite 规则库，首次安装或使用时由用户自行下载，避免明显增加固件体积。

**明确移除 / 不编译：** Lucky、Tailscale、nlbwmon 流量统计、MosDNS（含 GeoIP / GeoSite 规则包），以及 Prism、FlowProxy、dae、Lumen、ZeroTier、WireGuard、WoL 监控、ZTE IPTV 插件套件和 USB 4G/5G 拨号组件。Lucky、Tailscale、nlbwmon 与 MosDNS 曾纳入测试构建，但经实际使用确认当前版本没有保留价值，因此已从源码拉取、编译配置和镜像验收目标中移除；最终镜像验收也会反向检查这些组件不得出现。

## 集成组件说明

| 组件 | 固件集成内容 | 默认行为 / 说明 |
|---|---|---|
| 猫饭主题与首页面板 | 主题、LuCI 首页应用、后端数据服务及 STUN 组件 | 保留现有首页与设备状态展示 |
| Mosquitto | MQTT Broker、客户端工具、LuCI 管理页及简体中文 | 按需配置监听、认证与启动策略 |
| AdGuard Home | 官方核心 v1.0.2、LuCI 管理页及简体中文 | 默认关闭，不接管 dnsmasq，不占用 53 端口 |
| UPnP | miniupnpd nftables 后端、LuCI 管理页及简体中文 | 默认关闭 |
| ShellCrash | 仅官方安装脚本，命令为 `shellcrash-install` | 不预装运行文件、Mihomo / Sing-box 核心及 GeoIP / GeoSite 规则库；使用时按提示自行下载 |
| Home Assistant 接入依赖 | `uhttpd-mod-ubus`、`rpcd-mod-file` | 提供 Ubus HTTP 接入及文件读取基础能力，不额外引入独立 HA 服务 |

以上为当前 PlusCN 1.0 的目标集成清单。README 中列出的内容表示工作流配置目标，不代表已经完成真机功能验证；实际结果以对应 Actions 构建、最终固件 manifest 和刷机检查为准。

## DNS 与服务默认行为

为避免和用户自己的 ShellCrash、dnsmasq 及现有 DNS 规则冲突：

| 组件 | 默认状态 | 端口 / 接管行为 |
|---|---|---|
| AdGuard Home | `enabled=0` | `redirect=none`；不自动接管 dnsmasq，不抢占 53 端口；同时移除 LuCI 包安装时自动 enable 服务的行为 |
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

