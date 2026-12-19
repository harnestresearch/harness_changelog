# Grok Bot 最新版本改动

[English](../grok-bot.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](full/grok-bot.md)

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 131 个历史版本索引（桌面端 103 个 + 移动端 28 个：iOS 23 个 + Android 5 个；`1.3.0`–`1.6.0` 中间桌面版本及 `1.27.0` 等更早 Android 版本尚未单独入仓，桌面端 `1.13.1` 严格覆盖 `1.12.1 → 1.13.1`［未发布 `1.13.0`］，桌面端 `1.12.1` 严格覆盖 `1.11.3 → 1.12.1`［未发布 `1.12.0`］，桌面端 `1.11.3` 严格覆盖 `1.11.2 → 1.11.3`，桌面端 `1.11.2` 严格覆盖 `1.11.1 → 1.11.2`，桌面端 `1.11.1` 严格覆盖 `1.11.0 → 1.11.1`，桌面端 `1.11.0` 严格覆盖 `1.10.2 → 1.11.0`，桌面端 `1.10.2` 严格覆盖 `1.10.1 → 1.10.2`，桌面端 `1.10.1` 严格覆盖 `1.10.0 → 1.10.1`，桌面端 `1.10.0` 严格覆盖 `1.9.0 → 1.10.0`，桌面端 `1.9.0` 严格覆盖 `1.7.0 → 1.9.0`，桌面端 `1.7.0` 仅覆盖 `1.6.0 → 1.7.0`，Android `1.28.0` 仅覆盖 `1.27.0 → 1.28.0`，Android `1.29.0` 覆盖 `1.28.0 → 1.29.0`，Android `1.30.0` 覆盖 `1.29.0 → 1.30.0`，Android `1.31.0` 覆盖 `1.30.0 → 1.31.0`，Android `1.32.0` 覆盖 `1.31.0 → 1.32.0`）见 [grok-bot/README.md](grok-bot/README.md)。

## 最新桌面版本：1.13.1（2026-12-18，官方包 `Last-Modified` 北京时间）

核心亮点见 [grok-bot/2026-12-18_1.13.1.md](grok-bot/2026-12-18_1.13.1.md)，完整技术细节见 [full/grok-bot/2026-12-18_1.13.1.md](full/grok-bot/2026-12-18_1.13.1.md)。

> **核验范围**：官方 update API 与 HTTP `HEAD` 元数据确认 `mac`、`win`、`ubuntu` 统一为 `1.13.1`（`commitSha: 18375552e40bd4e76c99b1e8d21b82c39d0a7ba6`，跳过 `1.13.0`；官方包 `Last-Modified` 北京时间 `2026-12-18 11:59:55–12:08:10` / UTC `03:59:55–04:08:10`；回归 Linux 先发顺序；无官方更新说明），严格对比 `1.12.1 → 1.13.1` 的干净内容级静态实证完整覆盖 **macOS `arm64` `.dmg`、Windows `x64` `Setup.exe` 与 Linux `x64` `.deb` 全部三端主安装包**（macOS `.dmg` `app.asar` 连续第四版恢复干净；Linux `AppImage`/`.rpm` 仅核对 API + `HEAD` 元数据，`darwin-x64` 未解包，未运行被测程序，因开关定义采用名字池/闭包结构未逐一核验新增开关默认值，Connected Bots 相关 RPC 仅有 stub 无 wire 授权，线上放量状态未验证）。

- **协议面重新扩张与 `proto.cjs` 第二次瘦身**：`GrokBotService` 由 `350 → 382`（`+33` `Unary` / `−1`，移除 `SetGrokBotAgentPreferenceTrialOptIn`）、Protobuf 表由 `2,356 → 2,469`（`+115 / −2`），同时 `electron-main/proto.cjs` 再次瘦身（`1,471,434 → 919,887` B，`−551,547` B，三端逐字节一致）。授权 `cursor:aiserver.v1.GrokBotService/*` wire 白名单扩张至 **`121 → 144`（`+23 / −0`；全服务 `151 → 174`）**，`main-core.cjs` 与 `node-agent-coordinator` 同步。
- **基于 iPhone 快捷指令的 iMessage 桥（`10` 个获授权 RPC）**：将 `1.12.1` 的 `grok_bot_imessage_shortcuts` 开关深化为 `10` 个获 wire 授权的 RPC（发送入队/确认/取消/重试、桥接状态/断开、会话与消息列表、搜索及唤醒），配套设备/健康/回填/同步/发件箱表、`chunk-paired-iphone-messages-section`、`chunk-iphone-shortcuts-flight`、`sand.imessage_shortcuts.usage` 遥测，以及 `1:1 iMessage via iPhone` 照片同步、SMS 回退与重复快捷指令检测文案。
- **房间邀请与 Teammate 创建（`5 + 3` 个获授权 RPC）**：新增 `Create`/`List`/`ListMy`/`RespondTo`/`RevokeGrokBotRoomInvite`（`main-app` 接入 `RespondToGrokBotRoomInvite`）、待处理邀请/被邀请人表、`chunk-room-invite-dialog`、`chunk-sidebar-invite-card-view`、房间 `avatar_color`/`avatar_shape` 与 `guest_room_people`，并新增 `3` 个获授权 teammate 创建/晋升 RPC（`GetGrokBotAgentPromoteUsage`、`GetGrokBotTeammateCreateOptions`、`ReadGrokBotTeamReviewItemFile`）。
- **Connected Bots（半接线 / 仅 stub）与模型侧设置工具**：随包下发 Connected Bots UI（`chunk-connect-bots-dialog`）、文案、`grok_bot_connected_bots` token、连接/连接器表与 `8` 个 RPC stub（含 `Connect`/`ReportGrokBotRemoteBrowserEgress`），但**均未进入授权 wire 白名单**。新增模型侧 `ToolCall` 工具位（`get_setting`、`list_settings`、`propose_setting_change_tool_call`）、`SettingApprovalCard` 表族与 `chunk-settings-presentation`（无客户端 wire 路由），并新增 max-mode 自动回退、Agent 批量设置（`3` 个入 wire + `SetGrokBotAgentPreferencePreset` 仅 stub）、`SandUpgradeOffer` / X Money 扣款同意文案、Bonfire 推荐好友表与开关，以及 `+15 / −7` 主开关数组（`248 → 256`，清理多条语音/备忘录开关）。
- **Eager 入口分片、依赖升级与原生模块持平**：将 `index.eager-app.js` 与 `index.eager-platform.js` 各拆为 `4` 份（合计约 `+392` KB；chunk 基名 `552 → 578`；剔除 UUID 后渲染层字符串 `+3,604 / −1,047`，跨 `10+` 语言）。**三端原生模块清单零变化**（`@anysphere/auth-{darwin,win32,linux}` 未动）；升级 `@opentelemetry/*`（`^2.2.0 → ^2.11.0`，exporter `^0.208.0 → ^0.222.0`）与 `ws`（`8.23.1 → 8.23.2`）；`local-meeting-recorder.cjs`（`+3,853` B）存在实质逻辑改动。

---

## 最新 Android 版本：1.32.0（Android，2026-12-11 Play）

核心亮点见 [grok-bot/2026-12-11_1.32.0.md](grok-bot/2026-12-11_1.32.0.md)，完整技术细节见 [full/grok-bot/2026-12-11_1.32.0.md](full/grok-bot/2026-12-11_1.32.0.md)。_（Google Play 记录发布时刻为北京时间 `2026-12-11 13:53:00`；未找到逐版本官方更新说明，且未另行抓取商店页文案，`1.31.0` 仅展示笼统 `"Bug fixes and improvements"`。仅基于 APKPure CDN 第三方归档拆分 XAPK `1.31.0`［`versionCode 3590`，`arm64-v8a` split］→ `1.32.0`［`versionCode 3639`，`arm64-v8a` split；基础 APK 架构无关］只读静态对比；已对 `40` 个原生 `.so` 执行同 ABI 字节级比对，签名核验为结构级未执行密码学验签，因 gate 定义重组为字符串池数组未逐一取证默认值，桌面端与 iOS 不在范围，未运行 APK，客户端静态接线不代表服务端已放量。）_

- **STL 3D 文件预览**：新增嵌入式 STL 解析与渲染模块（上限 `25` MB / `250,000` 三角面，支持 WebGL 着色器与软件光栅/线框双路径、明暗调色板及相机视角参数），由 `sand_mobile_stl_preview` 控制（桌面侧对称出现 `sand_desktop_stl_preview`），延续 `1.31.0` 的 USDZ 预览线。
- **DPoP 硬件密钥、Play Integrity 与企业 MDM 托管配置**：将 DPoP 硬件密钥接线引入 Android（`@anysphere/react-native-dpop`、`dpop-signer` 端口与 `sand_mobile_android_hardware_dpop_key`，与桌面端 `1.12.1` 硬件认证同主题）；App Protection 延伸接入 Play Integrity 与密钥证明（`sand_mobile_android_play_integrity`）；新增 `res/xml/app_restrictions.xml`（`AllowedLoginDomains`、`AllowedLoginEmails`、`AllowedOrganizationIds`、`AllowedTeamIds`、`SignInEnforcement`）。
- **应用密钥治理、Page 访问申请、Vault 恢复与 Projects**：客户端 RPC 面净增 **`+22 / −1`**（`AppPublishService` `+8` 覆盖应用密钥生命周期与访问名单，`DashboardService` `+4` 覆盖 Page 访问申请/审批，`GrokBotService` `+10 / −1` 涵盖 `6` 条 Vault 密钥归队/恢复接口、`2` 条房间成员接口、`GetGrokBotPlaceDetails` 与 `ReportGrokBotSuggestedProductLinkOpened`）；同步新增 **Projects** 与侧栏 v3 接线（`grok_bot_projects`、`grok_bot_sidebar_v3`）、充值包与自动充值面板（`grok_bot_topups_packs`）及季节雪花几何（`sand_snowflake_2026`）。
- **Android 主屏小组件扩容（默认禁用）**：新增 `GrokBotStatusRowWidgetProvider` 与 `GrokBotSummaryWidgetProvider`（均 `exported=false`、声明 `enabled=false`），配套 `13` 个新增 `sand_widget_*` 矢量图/布局/Provider XML，并扩大 `sand_mobile_android_home_widgets` 消费面。
- **相似商品搜索与 Multiplayer 撤下、条码扫描原生拆除与 OTA 二连断**：整族撤除**相似商品搜索**（`SearchGrokBotSimilarProducts`、`./chat/[agentId]/similar/[entryId].tsx` 与结果遥测）及 `grok_bot_multiplayer`；完成 ML Kit 条码扫描原生侧拆除（`GmsBarcodeScanningDelegateActivity`、`libbarhopper_v3.so`、`4` 个 `.properties` 与 `barcodeScannerEnabled: false`）；移除私有 `grokbotinternal` scheme 并新增 `https://cursor.com/bot/sign-in/return`；接入 Sentry NDK（`SentryNdkPreloadProvider`、`libsentry-tm-perf-logger.so`）；Expo `runtimeVersion` 连续第二版变更。

---

## 上一已收录桌面版本：1.12.1（2026-12-17，官方包 `Last-Modified` 北京时间）

核心亮点见 [grok-bot/2026-12-17_1.12.1.md](grok-bot/2026-12-17_1.12.1.md)，完整技术细节见 [full/grok-bot/2026-12-17_1.12.1.md](full/grok-bot/2026-12-17_1.12.1.md)。

> **核验范围**：官方 update API 与 HTTP `HEAD` 元数据确认 `mac`、`win`、`ubuntu` 统一为 `1.12.1`（`commitSha: b7c6a05d82b157970fbf2382ac471b2de739bf00`，跳过 `1.12.0`；官方包 `Last-Modified` 北京时间 `2026-12-17 10:04:57–10:07:12` / UTC `02:04:57–02:07:12`；Windows 最早发布；无官方更新说明），严格对比 `1.11.3 → 1.12.1` 的干净内容级静态实证完整覆盖 **macOS `arm64` `.dmg`、Windows `x64` `Setup.exe` 与 Linux `x64` `.deb` 全部三端主安装包**（macOS `.dmg` `app.asar` 连续第三版恢复干净；Linux `AppImage`/`.rpm` 仅核对 API + `HEAD` 元数据，`darwin-x64` 未解包，未运行被测程序，全部新增特性开关默认关闭，线上放量状态未验证）。

- **客户端打包重构与 RPC Stub 大瘦身（授权面无回归）**：瘦身客户端内嵌 `GrokBotService` stub（`629 → 350`，`+42 / −321`）与 Protobuf 表（`3,358 → 2,356`，`+127 / −1,129`），同时授权 `cursor:aiserver.v1.GrokBotService/*` wire 白名单由 `95 → 121`（`+26 / −0`；总计 `123 → 151`）扩张并从薄壳化后的 `preload.cjs`（`251,073 → 37,798` B）迁入 `main-core.cjs`；`local-exec-daemon/main.cjs`（`4.05` MB → `1.06` MB）拆出 `local-exec-machine-runtime`、`jimp-minimal` 与 `sentry-runtime` 三个共享模块。
- **三平台全新硬件认证原生模块与 `sand-*` 清理**：新增 `@anysphere/auth-{darwin,win32,linux}`（Linux 支持 `linux-tpm2` enclave）、`desktop_dpop_force_software_keys` 与 `agent_host_*` 安全遥测；将 `sand-*` 转为 `workspace:*` 的 `darwin-only` N-API 包并改用 stub 加载器（Linux `.deb` 移除全部 `5` 个 `sand-*.node`，Windows 保留 `2` 个）；Linux `.deb` 另新增独立辅助二进制 `cursorsandbox`（`5.36` MB）。
- **One-Tap 一键充值与升级静态接线（默认关闭）**：新增 `@anysphere/xai-commerce-one-tap`（`package.json` `128 → 129`）、`grok_bot_one_tap_top_up_enabled`（`default: false`、`requiresAuthenticatedBootstrap`）、动态配置 `grok_bot_one_tap_buy_credits` 与 `grok_bot_one_tap_upgrade`、渲染层预付界面及主进程 `oneTapTopUp` / `oneTapUpgrade` / `oneTapUpgradeCart` 接线。
- **大批默认关闭的新能力静态接线**：新增 `42` 个 `GrokBotService` `Unary` RPC、`127` 张 Protobuf 表、主数组特性开关 `+28 / −9`（`229 → 248`）、动态配置 `+4`（`15 → 19`）与剔除 UUID 后 `+5,801 / −1,334` 条跨 `10+` 语言文案（chunk 基名 `516 → 552`），涵盖 **floating prompt 浮层**（`floatingPrompt`/`sandFloatingPrompt`）、**活动收件箱**、**技能文件与来源**、**Outlook 共享邮箱**、**团队分享与所有权转移**、**行为规则**、**房间任务**、**turn 定义变更回滚**、**`SandMachine` 机队**、**MCP 工具执行**、**本地执行风险确认**、**语音/会议发言控制**、**sidebar v3**、**自助删除账号**及 **`4` 张冬季 `bot-snowflake` 托盘头像**（`sand_snowflake_2026`）。

---

## 近期主版本基线：1.0.1（2026-11-11）

核心亮点见 [grok-bot/2026-11-11_1.0.1.md](grok-bot/2026-11-11_1.0.1.md)，完整技术细节见 [full/grok-bot/2026-11-11_1.0.1.md](full/grok-bot/2026-11-11_1.0.1.md)。

- **Spotlight 快捷输入面板与桌面体验升级**：新增 Spotlight 式全局快捷输入栏、窗口位置与最大化状态记忆、聊天代码块语法高亮、语言选择器国旗图标，并完成桌面底层运行时首次大版本升级。
- **状态提示音（Status Chimes）与语音连通性诊断**：支持在任务发送、结果返回、等待确认与出错时播放轻柔提示音，并在语音通话受网络、区域或证书阻断时给出明确原因诊断。
- **iMessage 群聊、电商结账与出行卡片**：支持读取与退出 iMessage 群聊、手机号短信验证码绑定，新增购物车发起/取消结账、租车卡片、机票点击预订以及虚拟试穿照片管理。
- **隐私模式、Passkey 登录、Agent Store 与团队治理合入正式版**：全面合入用户隐私模式与训练数据授权开关、Passkey 通行密钥登录、1Password 凭据接入、日历/会议与交互式审批消息卡、Agent Store 应用市场及企业消费限额与连接器管控能力。
