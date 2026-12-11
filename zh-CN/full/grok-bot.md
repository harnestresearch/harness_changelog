# Grok Bot 最新版本改动

[English](../../full/grok-bot.md) | 简体中文 · [精简版 (Highlight)](../grok-bot.md) | **完整详情 (Full Detail)**

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 122 个历史版本索引（桌面端 96 个 + 移动端 26 个：iOS 23 个 + Android 3 个；`1.3.0`–`1.6.0` 中间桌面版本及 `1.27.0` 等更早 Android 版本尚未单独入仓，桌面端 `1.10.1` 严格覆盖 `1.10.0 → 1.10.1`，桌面端 `1.10.0` 严格覆盖 `1.9.0 → 1.10.0`，桌面端 `1.9.0` 严格覆盖 `1.7.0 → 1.9.0`，桌面端 `1.7.0` 仅覆盖 `1.6.0 → 1.7.0`，Android `1.28.0` 仅覆盖 `1.27.0 → 1.28.0`，Android `1.29.0` 覆盖 `1.28.0 → 1.29.0`，Android `1.30.0` 覆盖 `1.29.0 → 1.30.0`）见 [grok-bot/README.md](grok-bot/README.md)。

## 最新桌面版本：1.10.1（2026-12-10，官方包 `Last-Modified` 北京时间）

详细改动见 [grok-bot/2026-12-10_1.10.1.md](grok-bot/2026-12-10_1.10.1.md)。

- **协议零变化补丁量级与核验边界**
  - 官方 update API 与 HTTP `HEAD` 元数据确认 `darwin-arm64`、`linux-x64`、`win32-x64-user` 统一为 `1.10.1`（`commitSha: 0076fb5d2e11c009908f1dc4476e7be70d373fa9`；API 内部 `rehUrl` 尾段错位再现于 `…373fa0` vs `…373fa9`，不影响主安装包链接；`Last-Modified` 北京时间 `2026-12-10 07:56:50–08:00:13` / UTC `2026-12-09 23:56:50`–`2026-12-10 00:00:13`，无官方更新说明），但**逆向静态实证仅覆盖 macOS `arm64` `.dmg`（`+3,958` B；`app.asar` 自原始 APFS 偏移 `1,847,296` 还原，`1,144` 文件，`71,317,663` B / `+15,371` B）与 Linux `x64` `.deb`（`+2,828` B）**并严格对比 `1.10.0 → 1.10.1`（Windows `Setup.exe` **`−11,152` B** 无法归因与 Linux `AppImage` `+8,261` B 仅元数据核对；`darwin-x64` 未解包；未运行程序；静态存在 ≠ 线上放量）。
  - `electron-main/proto.cjs`（`1,960,107` B）双版本、双平台**逐字节一致**：`aiserver.v1.GrokBotService` `606 = 606`（`+0 / −0`，`idempotency: 1` 延续）、Protobuf 表 `3,257 = 3,257`（字段/枚举/类型全 `0` 变化）、`6` 个核心桥 `Unary` RPC 描述符不变、`main-core.cjs` 特性开关主数组 `221 = 221`、`grok_bot_`/`sand_`/`apps_` 前缀全 token 面 `446 = 446`、preload 主边缘 `741 = 741`（`preload.cjs` `+48` B 仅 `debugId` 轮换）、`cursor:aiserver.v1.GrokBotService/*` 路由 `74 = 74`、协调器静态工具 `234 = 234`；`.deb` 与 `.dmg` 有 `5` 个关键 bundle 逐字节一致。
- **桌面混合抗量子 TLS 密钥交换（`X25519MLKEM768`）**
  - 跨越 `electron-main/main-core.cjs`（`+3,062` B）、`electron-main/main-app.cjs`（`+6,324` B）、`node-agent-coordinator/main.cjs`（`+1,248` B）与 `local-exec-daemon/main.cjs`（`+1,205` B）全链路落地静态接线：引入 `"X25519MLKEM768:X25519:P-256:P-384"` / `"X25519:P-256:P-384"` / `"*X25519MLKEM768:*X25519:P-256:P-384"` 常量与 `node:tls.DEFAULT_ECDH_CURVE` 补丁逻辑（原值为 `"auto"` 时用 `createSecureContext({ecdhCurve})` 顺次试探），新增 `desktop_` 族开关 `desktop_hybrid_tls_key_exchange`（`client: true, default: false`）、`<userDataDir>/hybrid-tls-key-exchange.json` 启动态持久化（原子写重试 `25 / 50 / 100` ms，span `sand.hybrid-tls.persist`）、邻近 system-proxy 的启动挂载、`CURSOR_HYBRID_TLS_KEY_EXCHANGE=1` 子进程环境传播（`childEnv()` / `applyToChildEnv()`）及 `"hybrid-tls"` 遥测 span 白名单注册（`local-meeting-recorder.cjs` `+13` B、解包侧 `onepassword-connection-service.cjs` `+13` B）。当前默认未启用，待服务端放量；`1.10.0` 已声明的 `hybrid_tls_canary_probe` 开关/配置仍无实现调用点。
- **Quick Chat 遥测、Statsig `:Recognized` 辅助、渲染层与原生模块**
  - 新增 `3` 项 `sand.quick_chat.action` 遥测动作（`permission_step_failed` 带 `failure_source` 与 Sentry 告警、`shortcut_unavailable` 带 `is_default_shortcut`、`quit_to_background`）及 Statsig `:Recognized` 判定辅助 `getRecognizedGate`（`main-app.cjs` `0 → 2`）与 `getRecognizedLiveFeatureGate`（`main-core.cjs`）；渲染层移除 `12` 语言 `"Screenshot"` 文案（`IxyZXD`）且零新增非 `debugId` 字符串（总计 `+7,570` B，下限口径；主进程 `37` 语言 Lingui 目录逐字节一致）。`.deb` 解包原生模块 `cursor_proclist.node` 与 `tree_sitter_runtime_binding.node` 重编译且尺寸不变（未做二进制差分）。

---

## 最新 Android 版本：1.30.0（Android，2026-12-05 Play）

详细改动见 [grok-bot/2026-12-05_1.30.0.md](grok-bot/2026-12-05_1.30.0.md)。基于 APKPure CDN 第三方归档拆分 XAPK **`1.29.0`（`versionCode 3473`，`arm64-v8a` split，基础 APK `93,085,762` B）→ `1.30.0`（`versionCode 3527`，`armeabi-v7a` split，XAPK `128,689,523` B 与 CDN 302 `full_size` 一致，基础 APK `95,334,353` B / `+2.25` MB / `+2.4%`，SHA-256 `a32400a2…c8209bb`）** 的只读静态差分（`ai.x.grok.bot`，`minSdk 28 / targetSdk 36`；Google Play 记录发布时刻北京时间 `2026-12-05 08:46:43`，商店网页展示美西日期 `"Updated on December 4, 2026"` 与笼统 `"Bug fixes and improvements"`，不展示 `versionName`/`versionCode`；APK 签名块结构级核验确认为 v2+v3、单签名者、含 Play Source Stamp `3257d599…733bbd6d`、`self_consistent: true` 且签名证书 `f68872ec…31863b74` 连续五版 `1.26.0`–`1.30.0` 逐字节一致，未执行密码学验签；`40` 个原生 `.so` 仅做库名清单对比未跨架构比对哈希；不含桌面端/iOS，未运行 APK，静态就绪 ≠ 线上放量）：

- **原生 `ai.x.protection` 模块、配置变更与 Expo OTA 断档**：新增 `<uses-permission>` 权限 `HIDE_OVERLAY_WINDOWS` 与 `REQUEST_PASSWORD_COMPLEXITY`（`50 → 52`）、清单组件 `ai.x.protection.ProtectionActivity` 与 `ai.x.protection.ProtectionRestartJobService`（`70 → 72`，均 `exported=false`）及 `ai.x.protection` 包 `52` 个混淆 DEX 类（`classes*.dex` `6 → 6`，`35,900,688 → 36,418,800` B / `+518` KB / `+1.4%`），JS 侧完整桥接 `ports/native/AppProtection`、`RNAppProtectionPort`、`AppProtectionBinding`、`AppProtectionClientHeaders`、`androidAppProtectionPolicy`、`allowAppProtectionPreparation`、`recordAppProtectionAttest`（与既有 `with-intune-mam` 协同）；`MobileLocalToolRegistry` `*Tool` 注册集不变。`app.config`（`18,851 → 19,551` B / `+700` B）新增 `https://cursor.com/bot/finance/oauth/return` 深链、`orientation: "portrait" → "default"`、`./plugins/with-splash-wordmark`、共享配置 `expo-secure-store` `faceIDPermission` 及 `ios.privacyManifests` Health/Fitness 条目，JS 新增 `NativeHelpers.scanDocument`，且 Expo `runtimeVersion` 双键切换（`087bc22756206267… → d0aaff5aab8b65fd…`），导致 OTA 断档须走原生商店更新。
- **客户端 RPC 面（`+9 / −1`）与对齐桌面端的 JS 能力家族**：Hermes JS（`hbc v98`）由 `45,768,084 → 47,444,584` B（`+1.68` MB / `+3.7%`，函数 `99,340 → 105,152` / `+5,812`，唯一字符串 `121,766 → 131,051` / `+10,006 −721`）。`aiserver.v1.GrokBotService` 新增 `9` 项（`AcceptGrokBotAutomationSuggestion`、`Assign`/`Copy`/`MoveGrokBotVaultCredentialTeam`、`CheckGrokBotOutboundCall`、`RemoveGrokBotAgentReferenceItem`、`ResolveGrokBotAgentFileReads`、`ResolveViewableGrokBotAgent`、`SuggestGrokBotReplies`）并移除 `1` 项（`CreateGrokBotThreadFromMessage`）。接线 `PlayAutoPay`（`./auto-top-up.tsx`、`AUTO_TOP_UP_HREF`、`GOOGLE_PLAY_ACKNOWLEDGE_WAIT_MS`，含 `"PlayAutoPay is not in this build"` 门控）、`EVENT_SOURCE_*` 事件源触发器（Gmail / Microsoft Teams 含 `askTeamsAdminApproval` / GitHub `GITHUB_EVENT_KINDS`）、Bot 参考资料视图（`./bot/[agentId]/references.tsx`、`/profile/[agentId]/references.tsx`、`/workspace/grok-bot-files`）、`ViewableAccountResolver` + `TeamMembershipService.reconcileStored`/`repairFromList`、Pages 限流/授权脚本（`CANVAS_PAGE_CALL_RATE_LIMITER_SCRIPT`）与 38 语言 `PageKitLocales.read`、礼品包装（`./chat/[agentId]/gift-wrap/[entryId].tsx`）、连接器数据中心（`./connector-data-center.tsx`）、账号头像调整（`./settings/adjust-account-photo.tsx`）、`/v1/realtime/bots/` 及新版 `EZMODE_BOT_SWITCH_*` 切换/拖拽交互。
- **原生库、构建资产与移除串甄别**：`1.29.0`（`arm64-v8a`）与 `1.30.0`（`armeabi-v7a`）全部 `40` 个原生 `.so` 库名清单逐项一致；`assets/` 下 `30` 个 16 字符随机名资产、`app.manifest`（`54,321 → 56,960` B）、`dexopt/baseline.prof*` 与 `sentry-*` 常规随构建更新。除 `CreateGrokBotThreadFromMessage` 外，`721` 条移除唯一串涵盖 `TAILSCALE_REMOVE_DEVICE_TOOL`、`VOICE_BANNED_PLUMBING_TERMS`、`VOICE_CALL_RECALL_TEXTS_IF_UNREAD`、`VOICE_CALL_STALE_MESSAGE_ID_ANSWER`、`AUTO_REVIEW_RULE_MAX_CHARS`、旧版 `CANVAS_ERROR_PANEL_*`（由 `CANVAS_ERROR_PANEL_ENGLISH_WORDS` 与 `PageKitLocales` 替代）、旧版 `EZMODE_*` testID 及重建的 ICU 本地化消息包键。

---

## 上一已收录桌面版本：1.10.0（2026-12-09，官方包 `Last-Modified` 北京时间）

详细改动见 [grok-bot/2026-12-09_1.10.0.md](grok-bot/2026-12-09_1.10.0.md)。

- **桌面 IPC 架构变化（`cursor:` 通用通道）、协议量级及核验边界**
  - 官方 update API 与 HTTP `HEAD` 元数据确认 `darwin-arm64`、`linux-x64`、`win32-x64-user` 统一为 `1.10.0`（`commitSha: 35a0afd23683a14e237975c9d255c531d79ef423`；API 内部 `rehUrl` 尾段错位再现于 `…ef420` vs `…ef423`，不影响主安装包链接且未下载 `rehUrl`；`Last-Modified` 北京时间 `2026-12-09 00:11:15–00:18:43` / UTC `2026-12-08 16:11:15–16:18:43`，无官方更新说明），但**逆向静态实证仅覆盖 macOS `arm64` `.dmg`（`+741` KB；`app.asar` 自原始 APFS 偏移 `1,847,296` 按自描述头整段还原且总长口径含 `dataStart`，经 1,144 项自洽与 `.deb` 7 个关键 bundle 逐字节校验背书）与 Linux `x64` `.deb`（`+463` KB）**并严格对比 `1.9.0 → 1.10.0`（Windows `Setup.exe` `+434` KB 与 Linux `AppImage` 仅元数据核对；`darwin-x64` 未解包；未运行程序；静态存在 ≠ 线上放量）。
  - 渲染层至 RPC 新增 `cursor:aiserver.v1.<Service>/<Method>` 通用 wire 通道（`preload.cjs` 从 `0` 增至 `98` 条授权映射：`GrokBotService` `74`、`DashboardService` `17`、`AppPublishService` `5`、`AgentStoreService` `2`；主进程 `isWireReplyShaped` 处理 `main-app.cjs` `5` 处 + `main-core.cjs` `1` 处），使 preload 主边缘标识符从 `762 → 741` 收缩且以迁移为主（`13` 个原包装方法迁入 `cursor:` 名单），真实下线 `9` 个方法（`5` 个 `CloudAgentAppSecret*`、`getGrokBotAgentMcpServers`、`setGrokBotAgentSidebarHidden`、`listLibraryPages`/`resolveLibraryPages`），真实新增 `4` 个（`wireCall`、`relayDesktopEdgeFailure`、`referenceWirePhotos`、`stopLocalPitmanMeeting`）。
  - `aiserver.v1.GrokBotService` 由 `599` 增至 `606`（`+7 / −0`，均为 `Unary`，既有 `6` 个 `ServerStreaming` 不变；`9` 个方法描述符首次携带 `idempotency: 1`），ConnectRPC 服务 `12 → 10`（`−2`：`XaiAccountClosurePartnerService`、`XaiUnificationPartnerService`），Protobuf 表 `3,252 → 3,257`（`+43 / −38`，字段 `+51 / −0`，枚举与类型变化 `0`），`main-core.cjs` 特性开关主数组 `217 → 221`（`+6 / −2`；同口径全 token 面 `448 → 446`），`node-agent-coordinator` 静态工具 `231 → 234`（`+3`：`JoinSlackChannel`、`LookAtScreen`、`SendQuestion`），`app.asar` `1,117 → 1,144` 文件（非渲染层结构零增删），`package.json` 依赖保持 `128 → 128`（无新增原生模块）。
- **已接线与协议新面（`SyncedSettings`、过往会议、语音 Wire、Vault `.env` 与协议收缩）**
  - 落地跨设备 **`SyncedSettings`**（`16` 张新表经 `GetMeRequest.7 include_synced_settings` / `GetMeResponse.30 synced_settings` 消费 + `"Synced across your devices."` / `"Not synced yet"` 文案）、过往会议（`ListGrokBotAgentPastMeetings` 入 `cursor:` 授权列表 + `"Past meetings"` 文案、`stopLocalPitmanMeeting` + `sand_pitman_past_ui`）、通话转接/绑定 Agent/音色协议（`VoiceCallTransferTarget`、`VoiceCallBoundAgent`、`VoiceCallVoice`、`offer_transfer`）及语音 wire preload 绑定、Vault `.env` 密钥（`GrokBotVaultEnvSecret` + `"Env vars"`）与 `main-app` 真实调用的 `ReplaceGrokBotVaultSecretWithRecovery`、客户自托管计算机（`TeamMemberCustomerHostedComputer`）、TrackedTask 外部工单、`GrokBotAgentOfferedModels`、`ExecuteSandMcpToolRequest.16 decision_only` 以及审计与迁移期计费字段（`sent_by_grok_bot`、`action_required`、`TriggeringUserInfo`、`xai_legacy_*`）。
  - 整族下线 **Cursor 团队合并**与 **xAI 账户统一/关闭**协议（`38` 张 Protobuf 表 + `2` 个服务），并移除 `1.9.0` 引入的全部 `7` 个计费通知 gate（保留 `plan_standing` 与 `auto_top_up_stopped_reason` 协议字段）。
- **Proto-Only 协议面、核心描述符变化与双包一致性**
  - 新增 `7` 个 RPC 中有 `5` 个在桌面主进程零调用点：`GetGrokBotThirdPartyBotPolicy`、`UpdateGrokBotThirdPartyBotPolicy`（含 `6` 张支撑表）、`DeleteGrokBotMeeting`、`ReportGrokBotSuggestedProductLinkOpened` 与 `RevokeGrokBotMessagingTrustedGroup`。
  - 静态核对 `6` 个核心 `Unary` RPC 全部保留 `Unary`：仅 `EnsureSandBox` 响应新增 `25 gateway_credential` 与 `26 gateway_credential_expires_at_ms`（`aa59faa1 → 31edfa30`，请求不变，旧客户端兼容），`MintSandVoiceCallSecret`（`ee8c6c61`）、`ListGrokBotAgents`、`ListGrokBotTranscriptEntries`、`SendGrokBotUserMessage` 与 `UploadGrokBotAgentAttachmentChunk` 逐字节稳定；`.deb` 与 `.dmg` 对比 `proto.cjs`/`preload.cjs`/`local-exec-daemon/main.cjs` 等 `7` 个关键 bundle 逐字节一致，`main-core`/`main-app` 同尺寸噪声，`node-agent-coordinator/main.cjs` 差 `+184` B。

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
