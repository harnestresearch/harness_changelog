# Grok Bot 最新版本改动

[English](../../full/grok-bot.md) | 简体中文 · [精简版 (Highlight)](../grok-bot.md) | **完整详情 (Full Detail)**

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 121 个历史版本索引（桌面端 95 个 + 移动端 26 个：iOS 23 个 + Android 3 个；`1.3.0`–`1.6.0` 中间桌面版本及 `1.27.0` 等更早 Android 版本尚未单独入仓，桌面端 `1.10.0` 严格覆盖 `1.9.0 → 1.10.0`，桌面端 `1.9.0` 严格覆盖 `1.7.0 → 1.9.0`，桌面端 `1.7.0` 仅覆盖 `1.6.0 → 1.7.0`，Android `1.28.0` 仅覆盖 `1.27.0 → 1.28.0`，Android `1.29.0` 覆盖 `1.28.0 → 1.29.0`，Android `1.30.0` 覆盖 `1.29.0 → 1.30.0`）见 [grok-bot/README.md](grok-bot/README.md)。

## 最新桌面版本：1.10.0（2026-12-09，官方包 `Last-Modified` 北京时间）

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

## 最新 Android 版本：1.30.0（Android，2026-12-05 Play）

详细改动见 [grok-bot/2026-12-05_1.30.0.md](grok-bot/2026-12-05_1.30.0.md)。基于 APKPure CDN 第三方归档拆分 XAPK **`1.29.0`（`versionCode 3473`，`arm64-v8a` split，基础 APK `93,085,762` B）→ `1.30.0`（`versionCode 3527`，`armeabi-v7a` split，XAPK `128,689,523` B 与 CDN 302 `full_size` 一致，基础 APK `95,334,353` B / `+2.25` MB / `+2.4%`，SHA-256 `a32400a2…c8209bb`）** 的只读静态差分（`ai.x.grok.bot`，`minSdk 28 / targetSdk 36`；Google Play 记录发布时刻北京时间 `2026-12-05 08:46:43`，商店网页展示美西日期 `"Updated on December 4, 2026"` 与笼统 `"Bug fixes and improvements"`，不展示 `versionName`/`versionCode`；APK 签名块结构级核验确认为 v2+v3、单签名者、含 Play Source Stamp `3257d599…733bbd6d`、`self_consistent: true` 且签名证书 `f68872ec…31863b74` 连续五版 `1.26.0`–`1.30.0` 逐字节一致，未执行密码学验签；`40` 个原生 `.so` 仅做库名清单对比未跨架构比对哈希；不含桌面端/iOS，未运行 APK，静态就绪 ≠ 线上放量）：

- **原生 `ai.x.protection` 模块、配置变更与 Expo OTA 断档**：新增 `<uses-permission>` 权限 `HIDE_OVERLAY_WINDOWS` 与 `REQUEST_PASSWORD_COMPLEXITY`（`50 → 52`）、清单组件 `ai.x.protection.ProtectionActivity` 与 `ai.x.protection.ProtectionRestartJobService`（`70 → 72`，均 `exported=false`）及 `ai.x.protection` 包 `52` 个混淆 DEX 类（`classes*.dex` `6 → 6`，`35,900,688 → 36,418,800` B / `+518` KB / `+1.4%`），JS 侧完整桥接 `ports/native/AppProtection`、`RNAppProtectionPort`、`AppProtectionBinding`、`AppProtectionClientHeaders`、`androidAppProtectionPolicy`、`allowAppProtectionPreparation`、`recordAppProtectionAttest`（与既有 `with-intune-mam` 协同）；`MobileLocalToolRegistry` `*Tool` 注册集不变。`app.config`（`18,851 → 19,551` B / `+700` B）新增 `https://cursor.com/bot/finance/oauth/return` 深链、`orientation: "portrait" → "default"`、`./plugins/with-splash-wordmark`、共享配置 `expo-secure-store` `faceIDPermission` 及 `ios.privacyManifests` Health/Fitness 条目，JS 新增 `NativeHelpers.scanDocument`，且 Expo `runtimeVersion` 双键切换（`087bc22756206267… → d0aaff5aab8b65fd…`），导致 OTA 断档须走原生商店更新。
- **客户端 RPC 面（`+9 / −1`）与对齐桌面端的 JS 能力家族**：Hermes JS（`hbc v98`）由 `45,768,084 → 47,444,584` B（`+1.68` MB / `+3.7%`，函数 `99,340 → 105,152` / `+5,812`，唯一字符串 `121,766 → 131,051` / `+10,006 −721`）。`aiserver.v1.GrokBotService` 新增 `9` 项（`AcceptGrokBotAutomationSuggestion`、`Assign`/`Copy`/`MoveGrokBotVaultCredentialTeam`、`CheckGrokBotOutboundCall`、`RemoveGrokBotAgentReferenceItem`、`ResolveGrokBotAgentFileReads`、`ResolveViewableGrokBotAgent`、`SuggestGrokBotReplies`）并移除 `1` 项（`CreateGrokBotThreadFromMessage`）。接线 `PlayAutoPay`（`./auto-top-up.tsx`、`AUTO_TOP_UP_HREF`、`GOOGLE_PLAY_ACKNOWLEDGE_WAIT_MS`，含 `"PlayAutoPay is not in this build"` 门控）、`EVENT_SOURCE_*` 事件源触发器（Gmail / Microsoft Teams 含 `askTeamsAdminApproval` / GitHub `GITHUB_EVENT_KINDS`）、Bot 参考资料视图（`./bot/[agentId]/references.tsx`、`/profile/[agentId]/references.tsx`、`/workspace/grok-bot-files`）、`ViewableAccountResolver` + `TeamMembershipService.reconcileStored`/`repairFromList`、Pages 限流/授权脚本（`CANVAS_PAGE_CALL_RATE_LIMITER_SCRIPT`）与 38 语言 `PageKitLocales.read`、礼品包装（`./chat/[agentId]/gift-wrap/[entryId].tsx`）、连接器数据中心（`./connector-data-center.tsx`）、账号头像调整（`./settings/adjust-account-photo.tsx`）、`/v1/realtime/bots/` 及新版 `EZMODE_BOT_SWITCH_*` 切换/拖拽交互。
- **原生库、构建资产与移除串甄别**：`1.29.0`（`arm64-v8a`）与 `1.30.0`（`armeabi-v7a`）全部 `40` 个原生 `.so` 库名清单逐项一致；`assets/` 下 `30` 个 16 字符随机名资产、`app.manifest`（`54,321 → 56,960` B）、`dexopt/baseline.prof*` 与 `sentry-*` 常规随构建更新。除 `CreateGrokBotThreadFromMessage` 外，`721` 条移除唯一串涵盖 `TAILSCALE_REMOVE_DEVICE_TOOL`、`VOICE_BANNED_PLUMBING_TERMS`、`VOICE_CALL_RECALL_TEXTS_IF_UNREAD`、`VOICE_CALL_STALE_MESSAGE_ID_ANSWER`、`AUTO_REVIEW_RULE_MAX_CHARS`、旧版 `CANVAS_ERROR_PANEL_*`（由 `CANVAS_ERROR_PANEL_ENGLISH_WORDS` 与 `PageKitLocales` 替代）、旧版 `EZMODE_*` testID 及重建的 ICU 本地化消息包键。

---

## 上一已收录桌面版本：1.9.0（2026-12-06，官方包 `Last-Modified` 北京时间）

详细改动见 [grok-bot/2026-12-06_1.9.0.md](grok-bot/2026-12-06_1.9.0.md)。

- **协议扩容、桌面本地 `stdio` MCP 宿主及核验边界**
  - 官方 update API 与 HTTP `HEAD` 元数据确认 `darwin-arm64`、`linux-x64`、`win32-x64-user` 统一为 `1.9.0`（`commitSha: fd3906fbeb1f383346b9c167b2b22d40422251d0`；`1.7.0` 曾出现的 `rehUrl` 路径尾段不一致本版消失；`Last-Modified` 北京时间 `2026-12-06 05:42:26–05:49:04` / UTC `2026-12-05 21:42:26–21:49:04`，无官方更新说明），但**逆向静态实证仅覆盖 macOS `arm64` `.dmg`（`+814` KB；`app.asar` 自解压 APFS 镜像按自描述头整段还原并经 1,117 项自洽与 `.deb` 关键 bundle 逐字节校验背书）与 Linux `x64` `.deb`（`+524` KB）**并严格对比 `1.7.0 → 1.9.0`（Windows `Setup.exe` `+485` KB 与 Linux `AppImage` 仅元数据核对；`darwin-x64` 未解包；未运行程序；静态存在 ≠ 线上放量）。
  - `aiserver.v1.GrokBotService` 由 `585` 扩充至 `599`（`+15 / −1`，均为 `Unary`，既有 `6` 个 `ServerStreaming` 不变；ConnectRPC 服务 `12 → 12`；下线 `ResolveGrokBotFlightBookingLink`），Protobuf 消息表 `3,199 → 3,252`（`+58 / −5`，字段 `+72 / −3`），`main-core.cjs` 特性开关主数组 `206 → 217`（`+16 / −5`；同口径全 token 面 `434 → 452`），`node-agent-coordinator` 静态工具 `225 → 231`（`+6`：`AndroidReadMessages`/`AndroidSendMessage`/`HangUpPhoneCall`/`ListPasskeyLogins`/`OfferGift`/`RunEvaluationTask`），preload 主边缘 `740 → 762`（净 `+14 / −1` 个实际 API 方法），`app.asar` `1,057 → 1,117` 文件（非渲染层 `+2 / −2`），`package.json` 依赖 `127 → 128`（`+1`：`@anysphere/grok-bot-model@workspace:*`，无新增原生模块）。
  - 全链路接线**桌面本地 `stdio` MCP**：`local-exec-daemon/main.cjs`（`+151` KB，`desktopMcpHost`）、`main-app.cjs`（`+112` KB，`desktopMcp` + `computerProxyMonitor`）、`grok_bot_mcp_desktop_stdio` 开关、`GrokBotUserComputerCapabilities.13 desktop_mcp` / `RequestFrame.15 desktop_mcp_op` / `ResponseFrame.14 desktop_mcp_result` 及 preload `getComputerProxyAccess` / `reprobeComputerProxy` / `getMcpTeamCatalog` / `recheckNetworkBlock`。
- **已接线桌面产品面（个人 Tailnet CA/出口节点、统一计划、订单、Android 短信与 Spotlight 菜单栏提示）**
  - 落地个人 Tailnet 出口节点与受信任公司 CA 证书管理（`getPersonalTailnetExitNode`、`setPersonalTailnetExitNode`、`updatePersonalTailnetCas`、`PersonalTailnetCompanyCas`/`TeamTailnetCompanyCas`、`"Exit node"`/`"Trusted CA certificates"`），并删除 `UpdateTeamTailnetRequest.tailnet_name`。
  - 落地统一计划与计费状态通知（`SandPlanStanding`、`auto_top_up_stopped_reason`、`grok_bot_desktop_plan_standing_notices` 及渲染层计费开关族）、`ListGrokBotLibraryOrders`（`listLibraryOrders` + `grok_bot_library_orders_ui`）、`AddGrokBotAgentReferenceLink`（`addGrokBotAgentReferenceLink`）、`DeleteGrokBotVaultSecretNeedingATeam`（`main-app` `4` 处调用）、金库卡片失败细分提示、Passkey 购买审批提示、Android SMS 草稿联动（`GrokBotAndroidSmsDraft`、`reportDraftSendUnavailable`）、Microsoft Teams Bot 安装引导、`openChangelog`，以及 **Spotlight 菜单栏提示**（`preload-spotlight-menubar-nudge.cjs` + `menubar-nudge.html`、`sand_desktop_spotlight_mount`，替代 `preload-desktop-mount-capture-overlay.cjs` / `sand_desktop_mount`），同步新增 `sand_pitman_v2`/`sand_settings_v2`/`sand_roster_v2`/`sand_tasks_page` 等开关与 `LlmGatewayModelReasoningEfforts`。
- **Proto-Only 协议面、核心描述符变化与双包一致性**
  - 桌面主进程零调用点的约 10 个 proto-only RPC：`4` 个会议账户 RPC（`List/Update/UnlinkGrokBotMeetingAccount`、`IssueGrokBotMeetingLinkCode`——渲染层已有文案但桌面无调用点）、`SuggestGrokBotShoppingProducts`、`LookupGrokBotSuggestedProduct`、`ListGrokBotVaultNeedsTeam`、`DiscardGrokBotPaymentsNeedingATeam`、`ResolveViewableGrokBotAgent`、`SetGrokBotAgentUpdateCadence`、`AdminListGrokBotOwnerWorkTeams` 与 `DeleteGrokBotSecretRecovery`；同期清理 `GrokBotAgentDefinitionUntrusted*` 残留表/字段/开关。
  - 静态核对 `6` 个核心 `Unary` RPC 全部保留 `Unary`：`EnsureSandBox` 新增可选 `5 team_bot_agent_id`（`c6f30f01 → aa59faa1`，旧客户端兼容），`SendGrokBotUserMessage` 新增 `30 shopping_origin`（`98816e93`），`MintSandVoiceCallSecret`（`ee8c6c61`）、`ListGrokBotAgents`、`ListGrokBotTranscriptEntries` 与 `UploadGrokBotAgentAttachmentChunk` 逐字节稳定；`.deb` 与 `.dmg` 对比 `proto.cjs`/`preload.cjs`/`local-exec-daemon/main.cjs` 等 `7` 个关键 bundle 逐字节一致，`main-core`/`main-app` 分别差 `93`/`112` B，`node-agent-coordinator/main.cjs` 差 `+184` B（抽样为 esbuild/Sentry UUID 噪声）。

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
