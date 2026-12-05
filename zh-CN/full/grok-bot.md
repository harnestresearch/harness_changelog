# Grok Bot 最新版本改动

[English](../../full/grok-bot.md) | 简体中文 · [精简版 (Highlight)](../grok-bot.md) | **完整详情 (Full Detail)**

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 118 个历史版本索引（桌面端 93 个 + 移动端 25 个：iOS 23 个 + Android 2 个；`1.3.0`–`1.6.0` 中间桌面版本及 `1.27.0` 等更早 Android 版本尚未单独入仓，桌面端 `1.7.0` 仅覆盖 `1.6.0 → 1.7.0`，Android `1.28.0` 仅覆盖 `1.27.0 → 1.28.0`，Android `1.29.0` 覆盖 `1.28.0 → 1.29.0`）见 [grok-bot/README.md](grok-bot/README.md)。

## 最新桌面版本：1.7.0（2026-12-03，官方包 `Last-Modified` 北京时间）

详细改动见 [grok-bot/2026-12-03_1.7.0.md](grok-bot/2026-12-03_1.7.0.md)。

- **协议大幅扩容、新模块（`box-screen-viewer` 与 `kit-locales`）及核验边界**
  - 官方 update API 与 HTTP `HEAD` 元数据确认 `darwin-arm64`、`linux-x64`、`win32-x64-user` 统一为 `1.7.0`（`commitSha: 6a60430c0dc190e5160df6a7fc69e7d674205e1f`；API 内部 `rehUrl` 尾段 `…205e10` 与包路径 `…205e1f` 不一致，如实记录且未下载 `rehUrl`；`Last-Modified` 北京时间 `2026-12-03 12:15:18–12:28:01`，无官方更新说明），但**逆向静态实证仅覆盖 macOS `arm64` `.dmg`（`+568` KB）与 Linux `x64` `.deb`（`+322` KB）**并严格对比 `1.6.0 → 1.7.0`（Windows `Setup.exe` `+288` KB 仅元数据核对；Linux `AppImage` 与 `darwin-x64` 未解包；未运行程序；静态存在 ≠ 线上放量）。
  - `aiserver.v1.GrokBotService` 由 `566` 扩充至 `585`（`+19 / −0`，新增均为 `Unary`，既有 `6` 个 `ServerStreaming` 不变；ConnectRPC 服务 `12 → 12`），Protobuf 消息表 `3,155 → 3,199`（`+46 / −2`，字段 `+65 / −4`，枚举与方法类型零变化），`app.asar` `999 → 1,057` 文件（非渲染层 `+46 / −0`），`package.json` 依赖 `+3`（`@novnc/novnc@1.6.0`、`@anysphere/canvas-components@workspace:*`、`@sand/electron-preload@workspace:*`）。
  - 新增 **`electron-preload/box-screen-viewer/`**（`8` 个 noVNC 文件、严格 CSP 自定义协议 `BOX_SCREEN_VIEWER_*` 与 `SAND_APPS_WEBVIEW_PARTITION` 隔离），全链路接线 `EnsureSandBoxRequest.4 supports_screen_sockets`（`supportsScreenSockets: !0`）及 `EnsureSandBoxResponse.{22 screen_socket_url, 23 fork_screen_socket_base_url, 24 screen_port_token}` 并执行同源 `wss` 主机校验；新增 **`electron-main/kit-locales/`**（`38` 语言 × `99` 键 Canvas 组件目录）。
- **已接线桌面产品面（网络阻断、发布/Live Preview、iMessage/RCS、机票退改与 Page 按次审批）**
  - 完成团队网络/tailnet 阻断全链路（`grok_bot_network_block_notice`、preload `getTeamNetworkAccess`/`reportNetworkBlock`、`App.28 network_team_name`、`UpdateTeamTailnetRequest.7 tailnet_name`），同步删除 `DiscoverTeamTailnetSuffixRequest/Response`、preload `discoverTeamTailnetSuffix` 及 `"Sign in to Tailscale"` 手动登录文案族。
  - 新增发布条款审批与组织可见性字段（`App.{29 open_to_organization, 30 organization_audience_label}`、`PublishProposal` `+37/38`）、preload `openCloudAgentLivePreview`/`closeCloudAgentLivePreview`（关闭时 `live-preview-clear` 清存储）、iMessage/RCS 手机联动协议（`GetGrokBotMessagingPhoneLink`、`enabled_protocols`）及 `"Grok Build account"` 计费文案更名、机票取消/卡担保提示（主进程 Lingui `37` 语言一致 `+16` 键；`node-agent-coordinator` 静态工具 `221 → 225`：`+FlightBookings`/`FlightCancel`/`PlacesCard`/`ReadThread`）、Page 按次授权（`asks_each_call`/`allowed_this_call` + preload `reportWidgetStalePresented`）、任务状态改版、`SandSetupScriptFailure` 与 `"Active users per day"` 分析面。
- **Proto-Only 协议面、核心描述符变化与双包一致性**
  - 桌面包零调用点的 proto-only 新增面：`SuggestGrokBotReplies`、`CheckGrokBotOutboundCall`、`10` 个 Vault/团队指派 RPC（`Assign/Copy/Move` × `PaymentsTeam`/`UserFormVaultEntryTeam`/`VaultSecretTeam` + `AssignGrokBotSecretRecoveryTeam`）、`4` 个 Cell 迁移/周期主动性内部 RPC、`3` 个 SCIM/Okta bot RPC（有 UI 文案但桌面无 RPC 调用点）、消息编辑三件套（`edits_message_id`/`edited_message`/`SendMessageEditedMessage`）、`GetCursorFilesUrl`、`LocalProjectDetails`、`OnePasswordTeamBindingStatus`、`Team.holds_owner_*` 及 `8` 个仅定义开关（`main-core.cjs` 主数组 `207 → 206`，`+5 / −6`；全 token 面 `432 → 441`）。
  - 静态核对 `6` 个核心 RPC 中有 `2` 项出现自 `1.4.0` 以来首次向后兼容加法扩展：`EnsureSandBox`（`c146c98e → c6f30f01`）与 `MintSandVoiceCallSecret`（`+7 accepts_server_run_cursor_grant`，`8e3f731c → ee8c6c61`），旧客户端可忽略新增可选布尔请求字段；`.deb` 与 `.dmg` 对比 `proto.cjs`/`preload.cjs`/`local-exec-daemon/main.cjs` 等 `8` 个关键 bundle 逐字节一致，`main-core`/`main-app`/`local-meeting-recorder` 分别差 `97`/`111`/`102` B，`node-agent-coordinator/main.cjs` 差 `+232` B（抽样为标识符/Sentry UUID 噪声）。

---

## 最新 Android 版本：1.29.0（Android，2026-12-01 Play）

详细改动见 [grok-bot/2026-12-01_1.29.0.md](grok-bot/2026-12-01_1.29.0.md)。基于 APKPure CDN 第三方归档拆分 XAPK **`1.28.0`（`versionCode 3371`，基础 APK `90,792,002` B）→ `1.29.0`（`versionCode 3473`，XAPK `141,472,652` B，基础 APK `93,085,762` B / `+2.29` MB / `+2.5%`）** 的只读静态差分（`ai.x.grok.bot`，`minSdk 28 / targetSdk 36`；Google Play 记录发布时刻北京时间 `2026-12-01 08:40:25`，商店网页缓存仍显示 `"Updated on Nov 30, 2026"` 与 `"Bug fixes and improvements"`；APKPure 网页触发 Cloudflare 反自动化拦截未能核对公示 SHA-256；APK 签名块结构级核验确认为 v2+v3、含 Play Source Stamp、`self_consistent: true` 且签名证书 `f68872ec…863b74` 与 `1.26.0`–`1.28.0` 逐字节一致，未跑 `apksigner`；不含 iOS/桌面端，未运行 APK，静态就绪 ≠ 线上放量）：

- **JS 层大版本（`+4 / −0` RPC、原生与清单零变动、Expo OTA 断档）**：`50` 条 `<uses-permission>`、`70` 项清单组件与 `MobileLocalToolRegistry` 均逐项不变（`classes*.dex` `6 → 6`，`35,898,120 → 35,900,688` B，净 `+2.5` KB），而 Hermes JS bundle 由 `43.84 → 45.77` MB（`+1.93` MB / `+4.4%`，函数数 `94,682 → 99,340` / `+4,658`），Expo `runtimeVersion` 双键切换（`c4b812e2897fdaf0… → 087bc22756206267…`），导致 OTA 断档须走原生更新。客户端新增 `4` 个 `aiserver.v1.GrokBotService` RPC 调用：`CheckGrokBotTryOnPhotos`、`ReportGrokBotPageOpened`、`RunGrokBotAgentAutomationFromPage`、`SetGrokBotPurchaseAutoApprove`。
- **配置插件与 JS 功能面落地**：`app.config`（`18,578 → 18,851` B）更新 `expo-location`（写入到达/离开触发任务授权文案与 iOS 侧 `motionUsagePermission`，Android 后台定位仍 `False`）、新增 `./plugins/with-openiap-purchase-cancellation` 插件及 `with-watch-app` `iconDocument`。JS 侧新增旅行/航班/包裹监控建议（`GROK_BOT_TRAVEL_DETAIL_TRIGGER_*` 与租车/酒店/票务路由）、`PlaceDetailPage` 地点卡片、Pages 可执行化（`definePage({ tools, routines })`、routine 生命周期、`cursor-canvas-page-call` 桥、授权弹层与 `/bot/[agentId]/library-skill/[workflowId]`）、试穿体检（`GROK_BOT_TRY_ON_PHOTO_CHECK_OUTCOME_*` 与人脸聚焦动画）、购买自动批准设置与 `TopUpPurchaseService.settleLeftBehind`、永久共享 Bot 邮箱与 ETA/先审后发草稿、`/v1/invite-teammates`、多账号/多团队切换与 **Microsoft Edge Intune SSO**、`portfolio` 股票/加密/期权持仓卡片、线程过滤/星标/搜索、双端共享 `ComposeAccessoryWidget`、`VoiceBotCall`/`PhoneCallSheet` 收尾及内置 QR 码渲染。
- **原生库、图形/几何资产与本地化重建**：`40` 个 `arm64-v8a` 原生库中 `36` 个逐字节不变（仅 `libhermesvm.so`、`libreactnative.so`、`libpairipcore.so`、`librnscreens.so` 同尺寸换哈希）；`babygrok-geometry.json`（`44,353 → 48,238` B）自 `1.26.0` 以来首次变化（`turkey` 占位扩充为 `3,647` 字符路径，`recipeDigest 3cd97475 → 4cd53aff`）；`28` 张 `mdpi` `.webp` 天气图标全部重编码（体积 `3–7` 倍）并新增 `"Wintry mix"`；全部 `38` 个 ICU 消息包整包重建（每包 `5,027 → 5,263` 键，每包 `+236` 键），与 16 字符随机名加固资产轮换（`34 → 34`）共同解释 `744` 条移除串，无确认功能下线。

---

## 上一已收录桌面版本：1.2.0（2026-11-17，官方包 `Last-Modified` 北京时间）

详细改动见 [grok-bot/2026-11-17_1.2.0.md](grok-bot/2026-11-17_1.2.0.md)。

- **协议差分、主进程网络栈迁移与核验边界**
  - 官方 update API 与 `HEAD` 元数据确认 `darwin-arm64`、`linux-x64`、`win32-x64-user` 统一为 `1.2.0`（`commitSha: cf0aa5097b8fdfea8f2ecd33ce9f71a72655ef08`），但**逆向静态实证仅覆盖 Linux `x64` `.deb`（经 update API `debUrl` 获取，`aptrepo` `Packages` 当前不再列出 `grok-bot`）与 macOS `arm64` `.dmg` 双包**（Windows `Setup.exe` 仅核对元数据未下载，`darwin-x64` 与 `AppImage` 未分析，未运行被测程序，静态客户端面不代表后端已开放）。
  - `aiserver.v1.GrokBotService` 由 `515` 扩充至 `529` 个方法（`+14 / −0`，新增 14 项均为 `Unary`；全表 `509 → 523` `Unary` + `6` `ServerStreaming`），Protobuf 消息 `3,087 → 3,127`（`+43 / −3`）、枚举 `470 → 476`（`+6 / −0`），出现 **4 处字段删除**（`GetTeamPrepaidBillingResponse.uncovered_spend_cents`、`GetUserPrepaidBillingResponse.uncovered_spend_cents`、`SendMessageArgs.to_main_chat` 及 `ComposerCapabilityContext.GithubPRContext.conflict_resolution` + 3 个嵌套消息）。
  - 主进程网络与代理栈（`undici` / `EnvHttpProxyAgent` / `ProxyAgent`，含 `239` 条迁移长字符串）由 `main-app.cjs`（`−509` KB）迁入 `main-core.cjs`（`+433` KB），新增默认关闭（`default: false`）的开关 `sand_system_proxy_auto` 与 `sand_system_proxy_auto_kill_switch`（`trustSystemRoots`）。
- **Slack 工作区安装、第三方连接、Skill 版本回滚与公开 Changelog**
  - 新增 `Get/Start/UninstallGrokBotSlackWorkspaceInstall`（含 `StartOutcome` / `State` / `UninstallOutcome` 状态机）、`List/DisconnectGrokBotThirdPartyConnection`（`grok_bot_connected_apps_settings`）、`ListGrokBotSkillRevisions` / `RevertGrokBotSkill`（`GrokBotSkillRevisionAuthor`、`chunk-skill-change-diff`、`grok_bot_skill_links_in_chat` 及团队发布提示）、`ListPublicGrokBotChangelog`、内部 `Get/SetGrokBotPaperTermsInternal`（`covered_by_paper_addendum`）、`GetGrokBotShoppingOrderState`、`GetGrokBotMessagingContactPhoto`、`AdminMoveGrokBotMessagingUserLines` 及 `ResolveGrokBotAgentFileReads`（`GrokBotAgentFileStore`、`grok_bot_files_open_preview`、`grok_bot_library_tree/writes`）。
- **MCP 安全治理、`AppSecrets` Preload 接线、`AndroidControlDevice` 与客户端面收缩**
  - 新增 MCP `grok_sso_sign_in` 与 `blocked_reason_text`、团队 `mcp_allowlist_*` 设置、`grok_connectors_only_*`（`grokConnectorsOnly`）、内置连接器 `mcp.squarespace.com` 以及 5 个 Microsoft 365 SVG 图标与租户 `adminConsentUrl` 引导文案；移除 `grok_bot_mcp_app_unsafe_eval_desktop` 与 preload `allowEval`。
  - 具名接线 **5 个 `CloudAgentAppSecret*` preload 方法**（`createCloudAgentAppSecret`、`getCloudAgentAppSecrets`、`listCloudAgentAvailableAppSecrets`、`declineCloudAgentAppSecrets`、`widenCloudAgentAppSecretScope`；静态提取的 preload 标识符为 `701 → 709` / `+14 / −6`，含属性键名而非 14 个方法）、`dismissUpdateRestart`、`logoutCursor(..., switchToAccountId)`、企业席位授权（`TeamEnterpriseGrantState`）与 `DESIGNATED` 指定共享人、Castle 邀请令牌及 5 条航班检索文案。
  - `node-agent-coordinator` 静态工具注册表 `201 → 198`（`+AndroidControlDevice`，`−CreateTask` / `ReadTask` / `UpdateTask` / `DeleteTrackedTasks`，`UpdateTrackedTaskTags` 保留）；收缩客户端侧 Factory 资产（移除 `grok_bot_factories`、4 个 preload 遥测方法、`chunk-factory-layout` / `chunk-automation-run-rows`，`main-app` 中 `factory` 字符串 `84 → 14`，底层 Factory RPC/Protobuf 保留）；重组独立 `telegram.png` / `whatsapp.png` 图标文件；静态检查记录 6 个抽检 RPC（`0` 处不匹配）与 `UserComputer` / `lexec` 帧描述符一致（`.deb` 与 `.dmg` 的 `proto.cjs` / `preload.cjs` / `lexec` 逐字节一致；静态一致不证明运行兼容）。

---

## 近期主版本基线：1.0.1（2026-11-11）

详细改动见 [grok-bot/2026-11-11_1.0.1.md](grok-bot/2026-11-11_1.0.1.md)。

- **双线合并与运行时升级**
  - 将 `0.78.2 – 0.79.4` 功能分支完整合入 `1.0` 正式通道，`GrokBotService` 由 `1.0.0` 的 414 个方法扩展至 **493 个方法**（含 30 个全新方法）。
  - **Electron 升级至 `43.8.4`**（自 `42.11.16` 首次升级），同步重编译全部 13 个原生模块。
- **桌面体验与代码渲染**
  - 新增 Spotlight 式快捷输入面板（含焦点宽限与回退策略）、窗口几何状态持久化、基于 `tree-sitter` 的聊天代码语法高亮（`CodeTokenizerProvider`）以及 `country-flag-icons` 语言旗帜图标。
- **语音探测与状态提示音**
  - 新增 `api.x.ai/v1/realtime` 可达性探测与阻断原因细分（区域拒绝、隧道拒绝、证书异常等）；新增 **Status Chimes 状态提示音**（任务发送、结果返回、等待决策、出错四类事件提示音）。
- **iMessage 群聊、电商结账与租车卡片**
  - 新增 iMessage 群聊记录读取与退群接口、手机号验证码绑定流程。
  - 新增购物车结账与取消接口（`Start/CancelGrokBotCartCheckout`）、租车业务卡片（`car_rentals` / `car_rental_locations` / `car_rental_detail`）、航司图标资源、礼品送达日期校验与机票点击预订。
- **Agent 偏好层与团队治理**
  - 新增多层 Agent 偏好配置、自动审查开关、文件/技能私有化、Slack 分享治理、自动化立即运行与卡片重跑。
  - 新增管理端双模型并行对比评测（`ModelComparison`）、团队沙盒部署自检、企业消费限额、连接器封禁策略门控，以及 QuickBooks MCP 与 Tailscale 集成回归。
- **随 0.79.x 分支同步进入正式版的能力**
  - 用户隐私模式与训练数据授权弹窗、Passkey 登录仪式、日历与服务端会议协议、iMessage 交互式审批消息卡、全文转写搜索（`SearchGrokBotTranscripts`）、Agent Store 市场及 1Password 服务账户保险库连接器。
