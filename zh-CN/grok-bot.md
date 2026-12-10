# Grok Bot 最新版本改动

[English](../grok-bot.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](full/grok-bot.md)

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 121 个历史版本索引（桌面端 95 个 + 移动端 26 个：iOS 23 个 + Android 3 个；`1.3.0`–`1.6.0` 中间桌面版本及 `1.27.0` 等更早 Android 版本尚未单独入仓，桌面端 `1.10.0` 严格覆盖 `1.9.0 → 1.10.0`，桌面端 `1.9.0` 严格覆盖 `1.7.0 → 1.9.0`，桌面端 `1.7.0` 仅覆盖 `1.6.0 → 1.7.0`，Android `1.28.0` 仅覆盖 `1.27.0 → 1.28.0`，Android `1.29.0` 覆盖 `1.28.0 → 1.29.0`，Android `1.30.0` 覆盖 `1.29.0 → 1.30.0`）见 [grok-bot/README.md](grok-bot/README.md)。

## 最新桌面版本：1.10.0（2026-12-09，官方包 `Last-Modified` 北京时间）

核心亮点见 [grok-bot/2026-12-09_1.10.0.md](grok-bot/2026-12-09_1.10.0.md)，完整技术细节见 [full/grok-bot/2026-12-09_1.10.0.md](full/grok-bot/2026-12-09_1.10.0.md)。

> **核验范围**：官方 update API 与 HTTP `HEAD` 元数据确认 `mac`、`ubuntu`、`win` 统一为 `1.10.0`（`commitSha: 35a0afd23683a14e237975c9d255c531d79ef423`，官方包 `Last-Modified` 北京时间 `2026-12-09 00:11:15–00:18:43` / UTC `2026-12-08 16:11:15–16:18:43`，无官方更新说明），但**逆向静态实证仅覆盖 macOS `arm64` `.dmg` 与 Linux `x64` `.deb` 双包**并严格对比 `1.9.0 → 1.10.0`（Windows `Setup.exe` 与 Linux `AppImage` 仅核对 API + `HEAD` 元数据而未下载，`darwin-x64` 未解包，未运行被测程序，客户端静态接线不代表服务端已放量，新增 7 个 RPC 中有 5 个为桌面主进程零调用点的 proto-only 定义）。

- **跨设备设置同步（`SyncedSettings`）**：新增 `16` 张 Protobuf 表覆盖侧栏视图/分区/筛选、表情槽位与用量及偏好设置，经 `GetMe` 链路在桌面端消费并配有多语言状态文案（`"Synced across your devices."`、`"Not synced yet"`）。
- **过往会议、本地 Pitman 停止控制与会议清理**：接线过往会议列表（`ListGrokBotAgentPastMeetings` 进入桌面渲染层 wire 授权列表，配套 `"Past meetings"` / `"Share past meetings"` 文案）与本地 Pitman 停止控制（`stopLocalPitmanMeeting` + `sand_pitman_past_ui`），并补充会议关联页结构与 proto-only `DeleteGrokBotMeeting`。
- **通话转接、绑定 Agent 与桌面语音 Wire 重构**：为语音通话会话新增转接目标、绑定 Agent 与音色选择协议（`VoiceCallTransferTarget`、`VoiceCallBoundAgent`、`VoiceCallVoice`、`offer_transfer`），桌面 preload 同步新增 `wireCall`、`relayDesktopEdgeFailure` 与 `referenceWirePhotos`。
- **Vault `.env` 密钥、凭据恢复替换与工具 / 开关扩展**：新增 `.env` 金库密钥（`GrokBotVaultEnvSecret` + `"Env vars"` 文案）及 `main-app` 真实调用的 `ReplaceGrokBotVaultSecretWithRecovery`，协调器工具表新增 `JoinSlackChannel`、`LookAtScreen` 与 `SendQuestion`，特性开关新增订单自动审批切换、Google Places 详情、签名商品照片、购物卖家页与 `sand_xvf_typeface`，并扩展客户自托管计算机、TrackedTask 外部工单及第三方 Bot 工具审批政策（桌面端 proto-only）。
- **桌面通用 IPC Wire 通道（`cursor:`）与旧协议/开关收缩**：新增 `cursor:aiserver.v1.<Service>/<Method>` 渲染层至 RPC 通用 wire 通道（`98` 条授权映射覆盖 `GrokBotService`、`DashboardService`、`AppPublishService` 与 `AgentStoreService`），大部分移除的 preload 包装方法系迁移而非下线；真实下线 `5` 个 Cloud Agent App Secrets preload 方法、`getGrokBotAgentMcpServers`、`setGrokBotAgentSidebarHidden` 与 `listLibraryPages` / `resolveLibraryPages`，移除 `1.9.0` 刚引入的 `7` 个计费通知 gate（保留 `plan_standing` / `auto_top_up_stopped_reason` 字段），并整族下线旧版 Cursor 团队合并与 xAI 账户统一/关闭协议（`38` 张表与 `2` 个 ConnectRPC 服务）。

---

## 最新 Android 版本：1.30.0（Android，2026-12-05 Play）

核心亮点见 [grok-bot/2026-12-05_1.30.0.md](grok-bot/2026-12-05_1.30.0.md)，完整技术细节见 [full/grok-bot/2026-12-05_1.30.0.md](full/grok-bot/2026-12-05_1.30.0.md)。_（Google Play 记录发布时刻为北京时间 `2026-12-05 08:46:43`，商店网页自取核对显示美西日期 `"Updated on December 4, 2026"` 与笼统模板 `"Bug fixes and improvements"`，页面不展示 `versionName` 与 `versionCode`。仅基于 APKPure CDN 第三方归档拆分 XAPK `1.29.0`［`versionCode 3473`，`arm64-v8a` split］→ `1.30.0`［`versionCode 3527`，`armeabi-v7a` split；基础 APK 架构无关］只读静态对比；原生 `.so` 仅做库名清单对比未跨架构比对哈希，签名核验为结构级未执行密码学验签，桌面端与 iOS 不在范围，未运行 APK，客户端静态接线不代表服务端已放量。）_

- **原生侧落地 `ai.x.protection` 企业应用保护模块**：原生层首次引入 `ai.x.protection` 保护模块（`classes*.dex` 净增 `+518` KB、新增 `52` 个混淆类），新增 `HIDE_OVERLAY_WINDOWS` 与 `REQUEST_PASSWORD_COMPLEXITY` 权限（`50 → 52`）、`ProtectionActivity` 与 `ProtectionRestartJobService` 清单组件（`70 → 72`），并在 JS 侧打通 `AppProtection` / `RNAppProtectionPort` 桥接，与既有 Intune MAM 协同。
- **金融 OAuth 回调深链、放开横屏方向与 OTA 断档**：在 `app.config` 与清单新增 `https://cursor.com/bot/finance/oauth/return` 承接金融/券商账号重连回跳，屏幕方向从 `"portrait"` 放开为 `"default"`（支持横屏与平板方向），新增启动页字标插件（`with-splash-wordmark`）与文档扫描原生桥（`NativeHelpers.scanDocument`），Expo `runtimeVersion` 变更致 OTA 断档，旧版须走原生更新。
- **Google Play 自动充值、Vault 团队迁移与礼品包装**：对齐桌面端 `1.7.0`–`1.9.0` 计费与购物能力，新增 Google Play 自动充值页（`./auto-top-up.tsx` + `PlayAutoPay`）、Vault 凭证团队指派/复制/迁移三条 RPC（`Assign`/`Copy`/`MoveGrokBotVaultCredentialTeam`）及礼品包装路由（`./chat/[agentId]/gift-wrap/[entryId].tsx`）。
- **事件源自动化触发器、服务端回复建议与外呼检查**：接线自动化建议采纳（`AcceptGrokBotAutomationSuggestion`）与整套事件源触发规范（`EVENT_SOURCE_*`），覆盖 **Gmail** 新邮件、**Microsoft Teams** 消息（含管理员审批提示）与 **GitHub** 事件触发，同步落地服务端回复建议（`SuggestGrokBotReplies`）与外呼通话检查（`CheckGrokBotOutboundCall`），并移除 `CreateGrokBotThreadFromMessage`。
- **Bot 参考资料管理、Pages 限流/多语言、连接器数据中心与 Ezmode 重构**：新增 Bot 参考资料管理页（`./bot/[agentId]/references.tsx`、`RemoveGrokBotAgentReferenceItem`、`ResolveGrokBotAgentFileReads`）、跨账号可查看 Bot 解析（`ResolveViewableGrokBotAgent`）、Pages 按次限流/授权脚本与 38 语言 `PageKitLocales`、连接器数据中心与账号头像调整页，以及新版 Ezmode Bot 切换与拖拽交互。

---

## 上一已收录桌面版本：1.9.0（2026-12-06，官方包 `Last-Modified` 北京时间）

核心亮点见 [grok-bot/2026-12-06_1.9.0.md](grok-bot/2026-12-06_1.9.0.md)，完整技术细节见 [full/grok-bot/2026-12-06_1.9.0.md](full/grok-bot/2026-12-06_1.9.0.md)。

> **核验范围**：官方 update API 与 HTTP `HEAD` 元数据确认 `mac`、`ubuntu`、`win` 统一为 `1.9.0`（`commitSha: fd3906fbeb1f383346b9c167b2b22d40422251d0`，官方包 `Last-Modified` 北京时间 `2026-12-06 05:42:26–05:49:04` / UTC `2026-12-05 21:42:26–21:49:04`，无官方更新说明），但**逆向静态实证仅覆盖 macOS `arm64` `.dmg` 与 Linux `x64` `.deb` 双包**并严格对比 `1.7.0 → 1.9.0`（Windows `Setup.exe` 仅核对元数据未下载，Linux `AppImage` 仅核对 `HEAD`，`darwin-x64` 未解包，未运行被测程序，客户端静态接线不代表服务端已放量，约 10 个新增 RPC 为桌面零调用点的 proto-only 定义）。

- **桌面本地 `stdio` MCP 宿主与代理 / 团队 MCP 目录**：在桌面主进程与本地守护进程打通本地 `stdio` MCP 全链路（`desktop_mcp_op`/`desktop_mcp_result`、`desktopMcpHost` 与 `grok_bot_mcp_desktop_stdio` 开关），同步新增电脑代理状态探测/重测、网络阻断复查与团队 MCP 目录查询（静态接线完整，放量待服务端）。
- **个人 Tailnet 出口节点与受信任公司 CA 证书**：桌面端新增个人 Tailnet `"Exit node"` 选择与 `"Trusted CA certificates"` 管理，供 Grok Bot 电脑与连接器信任并在下次空闲时生效。
- **统一计划与用量 / 自动充值通知**：新增跨产品统一套餐提示文案（整合 Grok Build、Grok 与 Grok Bot）、`"Usage resets"` 周期提示、套餐状态与自动充值停止原因诊断。
- **购物订单、Passkey 购买审批、卡片失败细分与 Vault 待归属团队清理**：全链路接线资料库订单列表（`ListGrokBotLibraryOrders`）、取消结账与拥有者取消流程、自动批准重置与桌面 Passkey 审批提示、金库卡片失败原因细分（明确告知未扣款）及待归属团队凭据删除（`DeleteGrokBotVaultSecretNeedingATeam`），补充商品建议/礼品协议与 `OfferGift` 工具位，同时下线 `ResolveGrokBotFlightBookingLink`。
- **Android 短信草稿、Teams Bot 安装、会议身份识别与 Spotlight 菜单栏提示**：延伸手机联动至 Android SMS 草稿（`AndroidReadMessages`/`AndroidSendMessage` 及离线/通知排障文案），补充 **Microsoft Teams** 安装引导与**会议账户**身份识别文案（会议账户 RPC 在桌面端暂为 proto-only），用 **Spotlight 菜单栏提示**（`sand_desktop_spotlight_mount`）替代旧版桌面挂载截屏遮罩，接线 `AddGrokBotAgentReferenceLink` 与 `openChangelog`，新增新版 UI/routine 开关并引入 `@anysphere/grok-bot-model`。

---

## 近期主版本基线：1.0.1（2026-11-11）

核心亮点见 [grok-bot/2026-11-11_1.0.1.md](grok-bot/2026-11-11_1.0.1.md)，完整技术细节见 [full/grok-bot/2026-11-11_1.0.1.md](full/grok-bot/2026-11-11_1.0.1.md)。

- **Spotlight 快捷输入面板与桌面体验升级**：新增 Spotlight 式全局快捷输入栏、窗口位置与最大化状态记忆、聊天代码块语法高亮、语言选择器国旗图标，并完成桌面底层运行时首次大版本升级。
- **状态提示音（Status Chimes）与语音连通性诊断**：支持在任务发送、结果返回、等待确认与出错时播放轻柔提示音，并在语音通话受网络、区域或证书阻断时给出明确原因诊断。
- **iMessage 群聊、电商结账与出行卡片**：支持读取与退出 iMessage 群聊、手机号短信验证码绑定，新增购物车发起/取消结账、租车卡片、机票点击预订以及虚拟试穿照片管理。
- **隐私模式、Passkey 登录、Agent Store 与团队治理合入正式版**：全面合入用户隐私模式与训练数据授权开关、Passkey 通行密钥登录、1Password 凭据接入、日历/会议与交互式审批消息卡、Agent Store 应用市场及企业消费限额与连接器管控能力。
