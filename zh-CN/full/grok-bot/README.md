# Grok Bot 版本变更历史

[English](../../../full/grok-bot/README.md) | 简体中文 · [精简版 (Highlight)](../../grok-bot/README.md) | **完整详情 (Full Detail)**

覆盖 Grok Bot（`co.anysphere.sand` / Android `ai.x.grok.bot`）在 `mac`、`win`、`ubuntu`、`ios`、`android` 五端共 **128** 个统一版本号（桌面端 **101** 个版本 + 移动端 **27** 个版本：iOS **23** 个 + Android **4** 个；`1.3.0`–`1.6.0` 中间桌面版本及 `1.27.0` 等更早 Android 版本尚未单独入仓，桌面端 `1.11.3` 严格覆盖 `1.11.2 → 1.11.3`，桌面端 `1.11.2` 严格覆盖 `1.11.1 → 1.11.2`，桌面端 `1.11.1` 严格覆盖 `1.11.0 → 1.11.1`，桌面端 `1.11.0` 严格覆盖 `1.10.2 → 1.11.0`，桌面端 `1.10.2` 严格覆盖 `1.10.1 → 1.10.2`，桌面端 `1.10.1` 严格覆盖 `1.10.0 → 1.10.1`，桌面端 `1.10.0` 严格覆盖 `1.9.0 → 1.10.0`，桌面端 `1.9.0` 严格覆盖 `1.7.0 → 1.9.0`，桌面端 `1.7.0` 仅覆盖 `1.6.0 → 1.7.0`，Android `1.28.0` 仅覆盖 `1.27.0 → 1.28.0`，Android `1.29.0` 覆盖 `1.28.0 → 1.29.0`，Android `1.30.0` 覆盖 `1.29.0 → 1.30.0`，Android `1.31.0` 覆盖 `1.30.0 → 1.31.0`）的完整演进索引。

## 五端覆盖概览

| 平台 | 分发渠道 / 包名 | 收录版本数 | 版本范围 | 最新版本 |
|---|---|---|---|---|
| `mac` | macOS（`Grok Bot.app` CDN & Cask） | 101 | `0.16.0` → `1.11.3` | [1.11.3](2026-12-15_1.11.3.md) |
| `win` | Windows（`xAI.GrokBot` Setup & Winget） | 91 | `0.21.0` → `1.11.3` | [1.11.3](2026-12-15_1.11.3.md) |
| `ubuntu` | Ubuntu / Debian（APT / Update API `.deb`） | 47 | `0.30.0` → `1.11.3` | [1.11.3](2026-12-15_1.11.3.md) |
| `ios` | iOS App Store（`co.anysphere.sand`） | 23 | `1.0` → `1.25.0` | [1.25.0](2026-11-12_1.25.0.md) |
| `android` | Android（`ai.x.grok.bot` Google Play 与 APKPure） | 4 | `1.28.0` → `1.31.0` | [1.31.0](2026-12-08_1.31.0.md) |

## 桌面端版本索引（`mac` / `win` / `ubuntu`，最新 → 最早）

| 版本 | 覆盖平台 | 发布日期 | 核心变更摘要 |
|---|---|---|---|
| [1.11.3](2026-12-15_1.11.3.md) | `mac`、`win`、`ubuntu` | 2026-12-15（包 Last-Modified） | `1.11.2 → 1.11.3` `.dmg`/`Setup.exe`/`.deb` 三端完整内容级微型功能差分（macOS `.dmg` 连续两版恢复干净——`839` 个同名文件与 `.deb` 逐字节一致，`5` 个 >50% NUL 文件全部为与 `.deb` 一致的合法 WAV 资产；`app.asar` `mac` `+18,840` B / `.deb` `+19,001` B / `win` `+18,995` B，`1,160 → 1,161` 文件；`package.json` `128 = 128`）：`proto.cjs`（`3330aebef79d092a…`）与 `plugin-zip-archive.cjs`（`ac98788ab461ce80…`）连续四版 `1.11.0`–`1.11.3` 逐字节一致，`preload.cjs`/`preload-voice-host.cjs`/`screen-recording-probe.cjs` 与 `1.11.2` 在 `mac ≡ deb ≡ win` 逐字节一致（`GrokBotService` `629 = 629`、Protobuf 表 `3,358 = 3,358`、`cursor:` `GrokBotService` `95 = 95`、preload 边缘 `730 = 730` 零噪声、`box:` 美化口径 `44 = 44`）；静态接线默认关闭的推荐返积分（`main-app.cjs` `+601` B 注册 `grok_bot_referral_credits` gate 使主数组 `228 → 229`、`default: false`、`requiresAuthenticatedBootstrap: true`，及动态配置 `grok_bot_referral_credits_offer` 使前缀全 token 面 `454 → 456`、`desktop_` `10 = 10`、Zod 兜底 `25`/`1500`/`1000`/`null`/`null`；唯一新增 ASAR 文件 `dist/renderer/assets/chunk-referral-credits-*.js` `1,057` B 使 chunk 基名 `515 → 516`，供重构后的 `chunk-bonfire-dialog`、`chunk-view` 与 `index.eager-app` 调用；`10` 语言新增 `+21 / −0` 推荐文案）；对齐 `main-core.cjs`（`+62` B）`GITHUB_EVENT_KINDS` `13 → 15`（`+pr-closed`、`+issue-assigned`）以匹配 `node-agent-coordinator` 与渲染层既有引用；其余全部零逻辑变化（`main.cjs`/`lmr`/`nac`/`lexec` 仅元数据轮换，`box-screen-viewer` 底层 `300,918` B chunk 逐字节一致，`.deb` `2` 个 `.node` 同尺寸重编译） |
| [1.11.2](2026-12-12_1.11.2.md) | `mac`、`win`、`ubuntu` | 2026-12-12（包 Last-Modified） | `1.11.1 → 1.11.2` `.dmg`/`Setup.exe`/`.deb` 三端完整内容级静态差分（`1.11.1` 的 macOS `.dmg` extent 分片未复现——`414` 个同基名渲染文件与 `.deb` 逐字节一致且 `0` NUL 损坏；`app.asar` `mac` `+13,645` B / `.deb` `+13,490` B / `win` `+13,486` B，`1,159 → 1,160` 文件；`package.json` `128 = 128`）：`proto.cjs` 连续三版 `1.11.0`–`1.11.2` 在三端逐字节一致（`3330aebef79d092a…`；`GrokBotService` `629 = 629`、Protobuf 表 `3,358 = 3,358`、`cursor:` `GrokBotService` `95 = 95`、`box:` `45 = 45`、preload 边缘 `730 = 730`［`±1` `h`/`R` 为轮换噪声］、开关面 `228`/`454`/`10` 全不变；渲染层非 UUID 字符串 `+0 / −0`）；跨 `preload.cjs`（`+857` B）、`main-core.cjs`（`+1,503` B）、`preload-voice-host.cjs`（`+1,139` B）与 `main-app.cjs`（`+2,108` B）接线无开关语音宿主图片通道（`show-pictures` / `openingPictures`，`≤ 2` 张含 `.heic`/`.heif`/`.hif` 的 base64 data URL，`XAI_IMAGE_BUFFER = 2` xAI Realtime `input_image.update` + `conversation.item.create` 缺省说明），并新增唯一 ASAR 新文件 `chunk-try-on-photos-*.js`（`1,216` B，自 `chunk-reference-photo-dialog` 抽离并复用至 `index`/Spotlight/eager-app；chunk 基名 `514 → 515`）；附件预上传 store 改为按 `(agentId, sessionId)` 多会话分域（`staged >= 6 || staged + parked >= 12`、`wasSettledAtTake`、中止时等待在途 `begin` `return await te`）；在 `main-core`/`local-exec-daemon`/`nac`/`main`/`local-meeting-recorder` 五个 bundle 落地 `win32` 专属 `renameWithRetry`（`EBUSY`/`EPERM`/`EACCES` 下 `[10, 20, 40, 80, 160]` ms `Atomics.wait` 同步退避）；将主进程约 `25` 处遥测重构为原始 `Error` 透传（`screen-recording-probe.cjs` `−349` B 改为 `{ error: Error }`、`nac` 4 参回调、`main-core` 递归 `cause` 消毒），新增 `2,000` ms `pollWhileRefused` macOS 全局快捷键重试（`spotlight.shortcut-retry`）与 `will-frame-navigate` 逐帧守卫，并为 `local-exec-daemon` 本地 CUA 轮询新增 `closed_without_reply` 重试处理 |
| [1.11.1](2026-12-11_1.11.1.md) | `mac`（header/核心 SHA）、`win`、`ubuntu` | 2026-12-11（包 Last-Modified） | `1.11.0 → 1.11.1` 微补丁静态差分（`.deb`/`Setup.exe` 干净内容差分并独立重放 `1.11.0` `Setup.exe` 基线 + `.dmg` 因 `app.asar` extent 分片收敛为头部清单 `1,159 = 1,159` 与核心 SHA 校验；`app.asar` `.deb` `−453` B / `win` `−449` B / `mac` 头部 `−451` B；`package.json` `128 = 128`）：`proto.cjs`/`preload.cjs`/`preload-voice-host.cjs` 三端均与 `1.11.0` 逐字节一致（`GrokBotService` `629 = 629`、Protobuf 表 `3,358 = 3,358`、`cursor:` `GrokBotService` `95 = 95`、preload 边缘 `730 = 730`、开关面 `228`/`454`/`10` 全不变）；唯一逻辑变化为 `electron-main/main-app.cjs` `+43` B（三端同增量），将 `beginGrokBotAttachmentUpload` 重试回调改为入口显式执行 `V.throwIfAborted()` 并固定传入 `{ timeoutMs: 20_000 }`（`Dce = 2e4`）而非把 `AbortSignal` 传入 `begin` RPC，同时在 `$.mode` 分派前置统一捕获 `$.uploadToken.length > 0 && (K = $.uploadToken)` 与 `V.throwIfAborted()`，使在途取消时触发 `abortGrokBotAttachmentUpload` 清理；渲染层非 UUID 字符串 `+0 / −0`（`422` 对重建，基名零增减），`box-screen-viewer` `.deb`/`mac` 仅改名（`win` 逐字节一致），`.deb` `2` 个 `.node` 同尺寸重编译（`win` 逐字节一致） |
| [1.11.0](2026-12-11_1.11.0.md) | `mac`、`win`、`ubuntu` | 2026-12-11（包 Last-Modified） | `1.10.2 → 1.11.0` `.dmg`/`Setup.exe`/`.deb` 三端完整静态差分（三端 `app.asar` 均增 `+2.78` MB、`1,144 → 1,159` 文件；`proto.cjs`/`preload.cjs`/`preload-voice-host.cjs`/`local-exec-daemon/main.cjs` 满足 `win ≡ deb ≡ mac` 逐字节一致；`package.json` `128 = 128`、`adm-zip` `^0.5.16 → ^0.6.1`）：`GrokBotService` `606 → 629`（`+23 / −0` `Unary`；服务 `10 = 10`；`6` 桥 RPC 不变）、Protobuf 表 `3,257 → 3,358`（`+102`，字段 `+65 / −2`，撤下 `route_scm_tokens_through_http_rules` 并接线 `ShellArgs.secret_scope_ids`）、`cursor:` wire `98 → 123`（`+26 / −1`：`GrokBotService` `74 → 95`、`DashboardService` `17 → 19`、`AppPublishService` `5 → 6`、`AiService` `0 → 1`）、`box:` IPC `33 → 44`（`+11`）、preload 边缘 `741 → 730`（`+6` 真实方法，旧购物车迁上 wire 且移除 `4` 宿主侧栏 helper）、开关主数组 `221 → 228`（`+8 / −1`）、全 token 面 `446 → 454`（`+18 / −10`，撤 `4` 项 `sand_box_browser_*` guard）、`desktop_` `10 = 10`、协调器工具 `+4`（`FlightChange`/`OfferMessagingSetup`/`ReportEventListings`/`SetPurchaseAutoApprove`）；接线 Windows 本地 CUA（`16` 个 `computer_use_*` 工具 + `cursor-cua-sidecar.exe` + `anysphere/element-recovery`）、语音通话 harness（`+claudia`）、购物车直连 + `ImagePrecaption`、SMS/手机号绑定、Projects、Vault 环境变量密钥、Skill Diff 卡、STL 3D 预览（`stl-loader.worker`）、用量限额卡、Page 访问审批与 Agent 偏好；客户端撤下多人群聊房间（`−grok_bot_multiplayer`、`−cursor:.../CreateGrokBotRoom`）并新增 proto-only 的 Support Share、Checkpoint Trace、客户自托管 Worker 团队管理、SCIM 管理与 `McpCallRefusal` |
| [1.10.2](2026-12-10_1.10.2.md) | `mac`、`ubuntu`、`win`（`win` 仅版本元数据） | 2026-12-10（包 Last-Modified） | `1.10.1 → 1.10.2` `.dmg`/`.deb` 静态差分（`proto.cjs`/`preload.cjs`/`preload-voice-host.cjs` 双版本双平台逐字节一致：`GrokBotService` `606 = 606`、Protobuf 表 `3,257 = 3,257` 全 `0` 变化、`6` 桥 RPC 不变、preload `741 = 741`、`cursor:` `GrokBotService` `74 = 74`、特性开关 `221` / `446` / `10` `desktop_` 全部不变含 `desktop_hybrid_tls_key_exchange`、静态工具 `234 = 234`）：唯一逻辑变化为 `electron-main/main-app.cjs` `+160` B（全局标识符轮换下归一化骨架 diff 仅 `34` 行），新增 `1,000` ms 全局快捷键双击防抖守卫（`Ee` + `ven()` 包裹 `kOe`），并将 Spotlight 首次引导（`hasSeenIntro`）展示满 `1,000` ms 后按快捷键由 `intro_declined` + 关闭改为 `Ee = now`、`intro_continued`（`SOe(!0)` → `uOe(!0)`）、`permissions?.askOnOpen()` 及重呈正式输入栏（`yOe`）；渲染层约 `300` 个改名 chunk 间非 UUID 字符串 `0` 增 `0` 删，`box-screen-viewer` 仅 chunk 改名，`.deb` `2` 个 `.node` 同尺寸重编译 |
| [1.10.1](2026-12-10_1.10.1.md) | `mac`、`ubuntu`、`win`（`win` 仅版本元数据） | 2026-12-10（包 Last-Modified） | `1.10.0 → 1.10.1` `.dmg`/`.deb` 静态差分（`proto.cjs` 双版本双平台逐字节一致：`GrokBotService` `606 = 606`、Protobuf 表 `3,257 = 3,257` 且字段/枚举/类型全 `0` 变化、`6` 桥 RPC 不变、`main-core` 开关主数组 `221 = 221`、全 token 面 `446 = 446`、preload `741 = 741`、`cursor:` `GrokBotService` `74 = 74`、静态工具 `234 = 234`）：落地桌面混合抗量子 TLS 密钥交换（`X25519MLKEM768` `DEFAULT_ECDH_CURVE` 补丁覆盖 `main-core`/`nac`/`lexec`，新增 `desktop_hybrid_tls_key_exchange` 开关 `default: false`、`<userDataDir>/hybrid-tls-key-exchange.json` 启动态持久化、`CURSOR_HYBRID_TLS_KEY_EXCHANGE` 子进程下发、`"hybrid-tls"` span 注册；`hybrid_tls_canary_probe` 仍无实现）；新增 `3` 项 `sand.quick_chat.action` 遥测（`permission_step_failed`/`shortcut_unavailable`/`quit_to_background`）、Statsig `getRecognizedGate`/`getRecognizedLiveFeatureGate`（`:Recognized` 判定）及移除 `12` 语言 `"Screenshot"`（`IxyZXD`）且渲染层 `0` 新增字符串 |
| [1.10.0](2026-12-09_1.10.0.md) | `mac`、`ubuntu`、`win`（`win` 仅版本元数据） | 2026-12-09（包 Last-Modified） | `1.9.0 → 1.10.0` `.dmg`/`.deb` 静态差分：桌面 IPC 架构新增 `cursor:aiserver.v1.<Service>/<Method>` 通用 wire 通道（`0 → 98` 条授权映射：`GrokBotService` `74` + `DashboardService` `17` + `AppPublishService` `5` + `AgentStoreService` `2`；preload `762 → 741` 以迁移为主，真实下线 `9` 项含 `5` 个 `CloudAgentAppSecret*`、真实新增 `4` 个语音 wire/Pitman 方法）；`GrokBotService` `599 → 606`（`+7 / −0` `Unary`，`9` 项带 `idempotency: 1`）、服务 `12 → 10`（`−2` 个 xAI partner 服务）、Protobuf 表 `3,252 → 3,257`（`+43 / −38`，字段 `+51 / −0`，整族下线 Cursor 团队合并与 xAI 账户统一/关闭协议）、开关主数组 `217 → 221`（`+6 / −2`；移除 `1.9.0` 的 `7` 个计费通知 token，同口径 `448 → 446`）、静态工具 `231 → 234`（`+3`：`JoinSlackChannel`/`LookAtScreen`/`SendQuestion`）、`package.json` `128 → 128`；落地 `SyncedSettings`（`16` 表走 `GetMe`）、过往会议、通话转接/绑定 Agent、Vault `.env` 与 `ReplaceGrokBotVaultSecretWithRecovery`、`EnsureSandBoxResponse` `gateway_credential`（`aa59faa1 → 31edfa30`），另有 `5` 个 proto-only RPC（第三方 Bot 审批政策、`DeleteGrokBotMeeting` 等） |
| [1.9.0](2026-12-06_1.9.0.md) | `mac`、`ubuntu`、`win`（`win` 仅版本元数据） | 2026-12-06（包 Last-Modified） | `1.7.0 → 1.9.0` `.dmg`/`.deb` 静态差分：`GrokBotService` `585 → 599`（`+15 / −1` `Unary`，下线 `ResolveGrokBotFlightBookingLink`）、Protobuf 表 `3,199 → 3,252`（`+58 / −5`，字段 `+72 / −3`）、开关主数组 `206 → 217`（`+16 / −5`）、静态工具 `225 → 231`（`+6`）、preload `740 → 762`（净 `+14 / −1` 接口）、`package.json` `+1`（`@anysphere/grok-bot-model`）；接线桌面本地 `stdio` MCP（`desktopMcpHost`、`desktop_mcp_op/result`、`grok_bot_mcp_desktop_stdio`）、个人 Tailnet 出口节点与公司 CA、统一计划与计费通知、`ListGrokBotLibraryOrders`、`AddGrokBotAgentReferenceLink`、`DeleteGrokBotVaultSecretNeedingATeam`、Android SMS 草稿、Spotlight 菜单栏提示（`sand_desktop_spotlight_mount`）及 `EnsureSandBoxRequest.5 team_bot_agent_id`（`c6f30f01 → aa59faa1`），另有约 10 个 proto-only RPC（会议账户、购物建议/查询等） |
| [1.7.0](2026-12-03_1.7.0.md) | `mac`、`ubuntu`、`win`（`win` 仅版本元数据） | 2026-12-03（包 Last-Modified） | `1.6.0 → 1.7.0` `.dmg`/`.deb` 静态差分：`GrokBotService` `566 → 585`（`+19 / −0` `Unary`）、Protobuf 表 `3,155 → 3,199`（`+46 / −2`，字段 `+65 / −4`）、`package.json` `+3` 依赖（`@novnc/novnc@1.6.0`、`@anysphere/canvas-components`、`@sand/electron-preload`）；新增 `box-screen-viewer`（noVNC + `EnsureSandBox` screen sockets）与 `kit-locales`（`38` 语言 × `99` 键）；落地团队网络/tailnet 阻断（删 `DiscoverTeamTailnetSuffix` 与手动 Tailscale 登录）、发布条款/组织可见性/`openCloudAgentLivePreview`、iMessage/RCS 手机联动与 `"Grok Build account"` 计费文案、机票退改/卡担保（Lingui `+16` 键、静态工具 `221 → 225`）、Page 按次授权及 `EnsureSandBox`/`MintSandVoiceCallSecret` 可选加法扩展，另有回复建议/外呼检查/金库团队指派/SCIM/Cell/消息编辑等 proto-only 面 |
| [1.2.0](2026-11-17_1.2.0.md) | `mac`、`ubuntu`、`win`（`win` 仅版本元数据） | 2026-11-17（包 Last-Modified） | `.deb`/`.dmg` 静态差分：`GrokBotService` `515 → 529`（`+14 / −0` `Unary`）、消息 `3,087 → 3,127`（`+43 / −3`，`4` 处字段删除）；主进程网络与代理栈迁入 `main-core.cjs`（`+433` KB）并新增默认关闭的 `sand_system_proxy_auto`；新增 Slack 工作区安装 RPC、第三方连接、Skill 版本回滚与发布、`ListPublicGrokBotChangelog`、MCP 白名单/仅连接器模式/Microsoft 365 管理员审批/`mcp.squarespace.com`、5 个 `CloudAgentAppSecret*` preload 方法、`AndroidControlDevice`（静态工具 `201 → 198`，`−CreateTask`/`ReadTask`/`UpdateTask`/`DeleteTrackedTasks`）及客户端 Factory UI/开关/遥测面收缩 |
| [1.1.0](2026-11-14_1.1.0.md) | `mac`、`win`、`ubuntu` | 2026-11-14 | `GrokBotService` `493 → 515`（`+22 / −0`）、服务 `7 → 11`、消息 `2,829 → 3,087`（`+258 / −0`）；新增 YAML Factories、`AppPublishService` 与 `AppSecrets`、Page 发布审查分享、Cursor ↔ xAI 统一、Local Pitman 与 `local-meeting-recorder.cjs`、Spotlight 元素拾取覆盖层、STT 说话人分离、消费限额、组织网络黑名单与 Tailscale 出口节点、`SandboxingMode.ENFORCED` 及 Electron `43.8.9` |
| [1.0.3](2026-11-13_1.0.3.md) | `mac`、`win`、`ubuntu` | 2026-11-13 | 跨三端同源码重构建版本（相对 1.0.2 零代码与协议差异，仅轮换 Sentry UUID 与 chunk 哈希），并将 0.79.4 → 1.0.3 桌面端改动累计推送至 Ubuntu/Debian `aptrepo` `.deb` |
| [1.0.2](2026-11-13_1.0.2.md) | `mac`、`win` | 2026-11-13 | 客户端接线 `GrokBotXToolAccess`（`getXToolAccess` / `setXToolAccess`：`own` 与 `shared`）并上线设置页多语言开关（零协议线格式变更） |
| [1.0.1](2026-11-11_1.0.1.md) | `mac`、`win`、`ubuntu` | 2026-11-11 | 双线合流版本：合入 0.79.x 全部功能线并首次升级 Electron 至 43.8.4，`GrokBotService` 扩展至 493 个方法 |
| [0.79.4](2026-11-10_0.79.4.md) | `mac`、`win`、`ubuntu` | 2026-11-10 | 修复 MCP Loopback OAuth 谷歌登录回调超时问题，新增团队切换插件目录保留开关 |
| [0.79.3](2026-11-06_0.79.3.md) | `mac`、`win`、`ubuntu` | 2026-11-06 | 1Password 集成支持切回旧版实现，清理沙盒附件预上传双写缓存 |
| [0.79.2](2026-11-05_0.79.2.md) | `mac`、`win`、`ubuntu` | 2026-11-05 | 简化离线状态提示横幅（Offline Banner）渲染逻辑 |
| [0.79.1](2026-11-05_0.79.1.md) | `mac`、`win` | 2026-11-05 | 1Password 保险库连接器上线 |
| [0.79.0](2026-11-05_0.79.0.md) | `mac`、`win` | 2026-11-05 | 上线电商全流程、Agent Store 市场、日历/会议与消息卡协议及 Realtime 语音事件流 |
| [0.78.5](2026-11-03_0.78.5.md) | `mac`、`win`、`ubuntu` | 2026-11-03 | 调整试用额度耗尽横幅展示逻辑，新增额度重置倒计时多语言格式化 |
| [0.78.4](2026-11-02_0.78.4.md) | `mac`、`win`、`ubuntu` | 2026-11-02 | 补全数据共享（训练授权）结果反馈流程与失败提示 Toast |
| [0.78.3](2026-11-02_0.78.3.md) | `mac`、`win` | 2026-11-02 | 前端落地数据共享（dataSharing）状态管理与训练授权弹窗接线 |
| [0.78.2](2026-11-02_0.78.2.md) | `mac`、`win` | 2026-11-02 | 训练授权（opt-in）弹窗 + 用户隐私模式协议 |
| [0.78.1](2026-10-28_0.78.1.md) | `mac`、`win`、`ubuntu` | 2026-10-28 | 团队 Bot 凭据保险库（Vault）UI 落地 |
| [1.0.0](2026-10-27_1.0.0.md) | `mac`、`win` | 2026-10-27 | 首个 1.0 正式版：基于 0.78.1 稳定基线品牌化发布 |
| [0.78.0](2026-10-27_0.78.0.md) | `mac`、`win` | 2026-10-27 | 引入 jose/JWKS 令牌校验与 ML-DSA 后量子签名，工具权限模型扩展到邮件/电话/应用操控 |
| [0.77.0](2026-10-26_0.77.0.md) | `mac`、`win`、`ubuntu` | 2026-10-26 | 打通"设备链接 + 本地执行守护进程 + iMessage/电话外呼"跨设备能力，上线 Bot 分享邀请与用量账单页 |
| [0.75.8](2026-10-24_0.75.8.md) | `mac`、`win`、`ubuntu` | 2026-10-24 | 云端部署出口隧道（egress tunnel）策略开关与唤醒重试机制落地 |
| [0.75.7](2026-10-24_0.75.7.md) | `mac`、`win` | 2026-10-24 | 精简云沙盒出口隧道（egress policy）空策略停轮询逻辑 |
| [0.75.6](2026-10-24_0.75.6.md) | `mac`、`win` | 2026-10-24 | 修复云沙盒出口隧道（egress policy）轮询卡死问题 |
| [0.75.5](2026-10-23_0.75.5.md) | `mac`、`win`、`ubuntu` | 2026-10-23 | 云沙盒出口隧道新增私网与保留地址拦截（SSRF 防护） |
| [0.75.3](2026-10-22_0.75.3.md) | `mac`、`win`、`ubuntu` | 2026-10-22 | Bot 知识管理界面与团队 Bot 服务账号设置流程上线 |
| [0.75.2](2026-10-22_0.75.2.md) | `mac`、`win`、`ubuntu` | 2026-10-22 | 修复 Canvas 存储解析的账号切换竞态 |
| [0.75.1](2026-10-21_0.75.1.md) | `mac`、`win` | 2026-10-21 | 登录态错误分类细化（新增 login-unreachable 等状态），发布当天晚间热修 |
| [0.75.0](2026-10-21_0.75.0.md) | `mac`、`win`、`ubuntu` | 2026-10-21 | 新增 X/Shop/Cloudflare 连接器与 pele 图表引擎，引入记忆导入、管理员 RPC 与登录看门狗 |
| [0.73.1](2026-10-20_0.73.1.md) | `mac` | 2026-10-20 | 介于 0.72.1（2026-10-20）与 0.75.0（2026-10-21）之间的短命 stable macOS 构建；未被 stable CDN 归档捕获，其变更只能通过 0.75.0 的累计差分间接观察 |
| [0.72.1](2026-10-20_0.72.1.md) | `mac`、`win`、`ubuntu` | 2026-10-20 | 网络层新增系统代理解析（含 SOCKS 检测），其余为修复 |
| [0.72.0](2026-10-18_0.72.0.md) | `mac`、`win`、`ubuntu` | 2026-10-18 | 大型版本（asar 668→874 文件）：三个新原生模块带来设备认证、卡片 OCR 与窗口捕获，落地菜单栏托盘 Bot 头像系统，并大幅扩张连接器目录 |
| [0.71.2](2026-10-14_0.71.2.md) | `mac`、`win`、`ubuntu` | 2026-10-14 | 例行构建更新：刷新构建标识与前端分块哈希 |
| [0.71.1](2026-10-13_0.71.1.md) | `mac`、`win` | 2026-10-13 | 例行构建更新：刷新版本号与构建元数据 |
| [0.71.0](2026-10-13_0.71.0.md) | `mac`、`win` | 2026-10-13 | 本地执行守护进程增加断线看门狗与消息 worker，并为本地 Computer Use（CUA）打下地基 |
| [0.70.2](2026-10-11_0.70.2.md) | `mac`、`win`、`ubuntu` | 2026-10-11 | 例行构建更新：刷新前端资源分块哈希与构建标识 |
| [0.70.1](2026-10-11_0.70.1.md) | `mac`、`win` | 2026-10-11 | 优化本地执行守护进程凭据铸造顺序与失败降级策略 |
| [0.70.0](2026-10-10_0.70.0.md) | `mac`、`win` | 2026-10-10 | 机器人外发邮件治理（抑制名单/限额/发送状态管理 API）+ 团队服务账号界面 + MCP 工具级权限与会话回滚 |
| [0.69.1](2026-10-09_0.69.1.md) | `mac`、`win` | 2026-10-09 | 前端 MCP 应用资源读取新增瞬态传输错误自动重试 |
| [0.69.0](2026-10-08_0.69.0.md) | `mac`、`win` | 2026-10-08 | Microsoft Teams 集成正式落地（Teams 应用安装/DM/群聊/线程），工具权限三态模式与本地工具 scope 体系、日历重复事件校验齐备 |
| [0.68.1](2026-10-06_0.68.1.md) | `mac`、`win`、`ubuntu` | 2026-10-06 | 修复群聊自动命名残留退群成员名称的问题，补充前端懒加载守卫 |
| [0.68.0](2026-10-05_0.68.0.md) | `mac`、`win` | 2026-10-05 | 实时语音通话协议（OpenAI Realtime 风格指令/事件流）+ ElevenLabs 与 Cloudflare/Runway 等 MCP 连接器，统一计费"购买积分"入口 |
| [0.67.0](2026-10-02_0.67.0.md) | `mac`、`win` | 2026-10-02 | 整体下线本地会议窗口（meetings-main/preload-meeting* 全删，转向服务端会议），新增草稿修订高亮 |
| [0.66.0](2026-10-01_0.66.0.md) | `mac`、`win`、`ubuntu` | 2026-10-01 | agent 访问主体与云沙盒存储统计 API，Box 出站隧道（sand_box_egress_tunnel）默认开启 |
| [0.65.0](2026-09-30_0.65.0.md) | `mac`、`win` | 2026-09-30 | 新增原生通知设置模块与 Microsoft Teams 会议提供方；会议转录/记录 API 与 finance 连接器上线 |
| [0.64.0](2026-09-30_0.64.0.md) | `mac`、`win` | 2026-09-30 | 连接器文档深链类型注册表成形（GitHub/Jira/Linear/Google/Slack 等 16 类），agent 支持指派管理员与停用草稿 |
| [0.63.0](2026-09-29_0.63.0.md) | `mac`、`win`、`ubuntu` | 2026-09-29 | 语音通话 harness 通用化更名，新增 agent 文档库 API 与口语化"排队回执"提示词 |
| [0.62.0](2026-09-28_0.62.0.md) | `mac`、`win` | 2026-09-28 | 机器人以"头像分身"加入 Google Meet / Zoom 会议，同时引入 dune 可靠性遥测子系统 |
| [0.61.0](2026-09-26_0.61.0.md) | `mac`、`win`、`ubuntu` | 2026-09-26 | 小版本：desktop-mount 面板附件渲染扩展（image/tile rendition） |
| [0.60.0](2026-09-26_0.60.0.md) | `mac` | 2026-09-26 | Agent/Skill 商店（aiserver.v1.AgentStoreService + 分片上传发布）与云沙盒"停车/休眠"状态机上线，新增 @anysphere/orbit-client |
| [0.59.1](2026-09-26_0.59.1.md) | `mac`、`win`、`ubuntu` | 2026-09-26 | 例行构建更新：刷新前端资源分块哈希 |
| [0.59.0](2026-09-25_0.59.0.md) | `mac` | 2026-09-25 | 大版本：会议智能体（meetings-main.cjs，Google Meet/Zoom 加入、转写、STT）与 xAI 预付费商务模块上线 |
| [0.58.0](2026-09-22_0.58.0.md) | `mac`、`win`、`ubuntu` | 2026-09-22 | 桌面挂载面板（desktop-mount panel）落地：agent 可挂载为 320x176 常驻桌面小组件；bot 模板支持发布/取消发布到组织 |
| [0.57.1](2026-09-18_0.57.1.md) | `mac`、`win`、`ubuntu` | 2026-09-18 | 例行构建更新：刷新主进程与原生模块构建产物 |
| [0.57.0](2026-09-18_0.57.0.md) | `mac`、`ubuntu` | 2026-09-18 | 大版本：Notion/Slack/GitHub 等连接器域名识别与 notion-fetch 工具进入主进程，云代理任务类型体系（ babysit PR、BugBot 自动修复、多任务并行）与 BackgroundComposer/Dashboard 服务成型 |
| [0.56.1](2026-09-17_0.56.1.md) | `mac`、`win`、`ubuntu` | 2026-09-17 | 语音模型热修复：默认模型切换为 grok-voice-3.0 并移除客户端模型白名单校验 |
| [0.56.0](2026-09-17_0.56.0.md) | `mac`、`win` | 2026-09-17 | GitHub 连接流程与连接器 OAuth 交换上线（grok.com/connectors-oauth-exchange-code），主进程支持代理环境变量 |
| [0.55.0](2026-09-16_0.55.0.md) | `mac`、`win`、`ubuntu` | 2026-09-16 | 小版本：新增语音备忘录遥测通道 sand.voice_memo，GitHub 断连支持 |
| [0.54.0](2026-09-16_0.54.0.md) | `mac`、`win` | 2026-09-16 | 机器人可读取邮件附件内容（ReadGrokBotEmailAttachment），新增凭证变更通知 |
| [0.53.0](2026-09-15_0.53.0.md) | `mac`、`win`、`ubuntu` | 2026-09-15 | Pull Request 聊天房间与细粒度 OAuth scope 体系上线，管理员可枚举邮箱收件箱并同步 1Password 连接 |
| [0.52.0](2026-09-15_0.52.0.md) | `mac`、`win` | 2026-09-15 | 连接器/插件设置页成形：新增 @anysphere/marketplace-category，连接器卡片、原生插件详情、Slack 安装流程等一批设置组件落地 |
| [0.51.0](2026-09-14_0.51.0.md) | `mac`、`win`、`ubuntu` | 2026-09-14 | 用户运行时设置云同步（置顶 agent/侧栏分区）、agent 待办清单与语音通话轮转提示词体系 |
| [0.50.0](2026-09-11_0.50.0.md) | `mac`、`win` | 2026-09-11 | 例行版本号递增发布，无功能变更 |
| [0.49.0](2026-09-11_0.49.0.md) | `mac`、`win` | 2026-09-11 | Canvas 读写成为 agent 工具，团队 agent 管理界面、技能/密钥 CRUD 与 Linear、BigQuery 连接器扩展 |
| [0.47.0](2026-09-09_0.47.0.md) | `mac`、`win`、`ubuntu` | 2026-09-09 | 例行版本号递增发布，无功能变更 |
| [0.46.0](2026-09-09_0.46.0.md) | `mac`、`win` | 2026-09-09 | 大版本：1Password 凭据集成、GitLab/Bitbucket/Azure DevOps 连接器、sand-canvas/sand-media 私有协议与应用自动更新体系（zip 内新增 269 个文件） |
| [0.44.0](2026-09-06_0.44.0.md) | `mac`、`win`、`ubuntu` | 2026-09-06 | 账号合并（Account Collapse）、团队级 agent 与 agent 密钥提交流程 |
| [0.43.0](2026-09-04_0.43.0.md) | `mac`、`win`、`ubuntu` | 2026-09-04 | 例行构建更新，与 0.42.0 功能等价 |
| [0.42.0](2026-09-04_0.42.0.md) | `mac`、`win` | 2026-09-04 | 例行构建更新，与 0.41.0 功能等价 |
| [0.41.0](2026-09-04_0.41.0.md) | `mac`、`win` | 2026-09-04 | Canvas 画布共享落地（@anysphere/canvas-shared，bundle-v1 格式 + canvas-frame 渲染）与 AgentDefinition 蓝图协议 |
| [0.40.0](2026-09-03_0.40.0.md) | `mac`、`win` | 2026-09-03 | 云端会话盒（Session Box/Pod）管理体系与团队预付费计费上线 |
| [0.39.0](2026-09-03_0.39.0.md) | `mac`、`win`、`ubuntu` | 2026-09-03 | 桌面实时语音凭证铸造（MintDesktopRealtimeVoiceSecret）、Anthropic EFS 审批流与本地 UI 状态持久化键族 |
| [0.38.0](2026-09-03_0.38.0.md) | `mac`、`win` | 2026-09-03 | 引入 agent 持久记忆分片（Memory Shard/Folder）协议 |
| [0.37.0](2026-09-03_0.37.0.md) | `mac`、`win` | 2026-09-03 | 接入 X Money 连接器与 mcp.money.x.com MCP 服务，新增邮件/Slack 草稿发送协议与多 agent 房间回合机制 |
| [0.36.0](2026-09-02_0.36.0.md) | `mac`、`win`、`ubuntu` | 2026-09-02 | 多 agent 房间（群聊）、Agent 自动化列表与预置职能角色（客服/财务/招聘） |
| [0.35.0](2026-09-02_0.35.0.md) | `mac`、`win` | 2026-09-02 | 语音通话实时转写协议（STT 流式分段）落地的小版本 |
| [0.34.0](2026-09-01_0.34.0.md) | `mac`、`win` | 2026-09-01 | 新建 agent 体验与模板编辑器 UI 大更新；messages-helper 辅助进程接管 iMessage |
| [0.33.0](2026-09-01_0.33.0.md) | `mac`、`win` | 2026-09-01 | 主进程三层拆分（main/main-app/main-core）+ mac 远程控制与语音进程路由打通 |
| [0.32.0](2026-09-01_0.32.0.md) | `mac`、`win` | 2026-09-01 | macOS 权限引导小版本：完全磁盘访问、Finder 自动化、Chrome Safe Storage 授权检查 |
| [0.31.0](2026-09-01_0.31.0.md) | `mac`、`win` | 2026-09-01 | 支付与团队管理：Stripe Link 支付方式、表单保险库、团队设置复制/邀请/清单 |
| [0.30.0](2026-08-28_0.30.0.md) | `mac`、`win`、`ubuntu` | 2026-08-28 | 重量级：iMessage 读写（@anysphere/messages-mac）与语音通话 harness（wss://api.x.ai/）双落地，本地 agent 邮箱与虚拟卡同场登场 |
| [0.29.0](2026-08-27_0.29.0.md) | `mac`、`win` | 2026-08-27 | Marketplace（bot 市场）上架系统落地：listing CRUD、审核状态与图片上传 |
| [0.28.0](2026-08-26_0.28.0.md) | `mac`、`win` | 2026-08-26 | Slack 应用安装/卸载全流程 + Jira 集成 + 隐私模式——通讯类连接器正式成体系 |
| [0.27.0](2026-08-25_0.27.0.md) | `mac`、`win` | 2026-08-25 | 模板权限模型细化：可见性与 read/write/share/delete 四级 ACL |
| [0.26.0](2026-08-25_0.26.0.md) | `mac`、`win` | 2026-08-25 | asar 体积砍半的打包重构 + 组织/团队管理协议 + PR Code Tour——同日连发的架构与团队化大版本 |
| [0.25.0](2026-08-25_0.25.0.md) | `mac`、`win` | 2026-08-25 | 引入 Agent 模板体系、远程"用户计算机"控制通道与 Chrome 数据导入——产品从单 agent 对话走向可分发、可遥控的 bot 平台 |
| [0.24.0](2026-08-21_0.24.0.md) | `mac`、`win` | 2026-08-21 | 基线版本：Grok Bot（内部包名 sand，作者 SpaceXAI）初始桌面版本——单 bundle 主进程的桌面 agent，已具备沙箱执行、MCP、Slack/Google 集成与模板商店雏形 |
| [0.23.0](2026-08-20_0.23.0.md) | `mac`、`win` | 2026-08-20 | 0.24.0 基线（stable CDN 归档首个捕获版本）之前预览时期的最后一个构建；同日发布 macOS 与 Windows 版本 |
| [0.22.0](2026-08-20_0.22.0.md) | `mac` | 2026-08-20 | 预览时期的例行 macOS 构建；官方未发布该构建的逐版本说明 |
| [0.21.0](2026-08-19_0.21.0.md) | `mac`、`win` | 2026-08-19 | Windows 渠道的首个版本（桌面发布索引显示 `win` 渠道自 0.21.0 开始）；官方未发布该构建的逐版本说明 |
| [0.20.0](2026-08-14_0.20.0.md) | `mac` | 2026-08-14 | 预览时期的例行 macOS 构建；Wayback 存档的 Linux .deb 制品表明此时已开始产出 Linux 打包 |
| [0.19.0](2026-08-14_0.19.0.md) | `mac` | 2026-08-14 | 预览时期的例行 macOS 构建；官方未发布该构建的逐版本说明 |
| [0.18.0](2026-08-12_0.18.0.md) | `mac` | 2026-08-12 | 预览时期的例行 macOS 构建，其安装包的 Wayback 存档快照可作佐证；官方未发布该构建的逐版本说明 |
| [0.17.0](2026-08-12_0.17.0.md) | `mac` | 2026-08-12 | 预览时期的例行 macOS 构建；官方未发布该构建的逐版本说明 |
| [0.16.0](2026-08-11_0.16.0.md) | `mac` | 2026-08-11 | 预览时期可追溯的最早桌面版本；官方未发布该构建的逐版本说明 |

## 移动端版本索引（`ios` / `android`，最新 → 最早）

| 版本 | 覆盖平台 | 发布日期 | 核心变更摘要 |
|---|---|---|---|
| [1.31.0](2026-12-08_1.31.0.md) | `android` | 2026-12-08（Play） | APKPure CDN 静态 XAPK 差分（`3527 → 3590`，`1.31.0` 为 `arm64-v8a` split，基础 APK `+2.08` MB、`6 → 6` DEX 净 `−120` KiB / 类 `24,396 → 24,483` `+87`、Hermes `hbc v98` `+1.82` MB / `+4,080` 函数 / 串 `+4,367 −812`、`40` 个 `.so` 库名逐项一致、`app.config` 除版本号/`runtimeVersion` 外零差异、Expo `runtimeVersion` OTA 断档）：唯一新增清单组件 `expo.modules.nativehelpers.widgets.GrokBotStatusWidgetProvider`（`enabled=false`，`72 → 73`；`<uses-permission>` `51 = 51`）+ `14` 个 `sand_widget_*` 资源 + 默认关闭 `sand_mobile_android_home_widgets`（`bindWidgetAvailability`/`offersWidgets`/`answerWidget`）；备份 XML 新增 `grok-bot.attest.pending`；`GrokBotService` `211 → 220`（`+9`）+ `DashboardService` `81 → 82`（`+1` `ResolvePageAddress`）：`Get`/`Set`/`ClearGrokBotRoutinePurchase` + `RoutinePurchase*` + `OrderAutoApproveSwitch*`、`List`/`RevokeGrokBotMessagingTrustedGroup`（8 态）+ `AndroidSmsDraft*`、`ListGrokBotSkillRevisions`/`RevertGrokBotSkill` + `2` 条技能历史路由 + `SkillChangeDiff`、`AssignGrokBotPaymentsTeam`/`DiscardGrokBotPaymentsNeedingATeam`（5 态）、`grok_bot_signed_product_photos`、购物建议遥测、`benefitsStoreSheet`、`PlacesCarouselCredit`、`grok_bot_bot_owned_routines`、`./chat/[agentId]/suggested/[entryId].tsx`；撤下输入框 Talk Pill、MCP App WebView 池、`NativeHelpers.scanDocument`、`SkillEditorPrewarm*` 与机票旅客/通行键预订字段 |
| [1.30.0](2026-12-05_1.30.0.md) | `android` | 2026-12-05（Play） | APKPure CDN 静态 XAPK 差分（`3473 → 3527`，`1.30.0` 为 `armeabi-v7a` split，基础 APK `+2.25` MB、`6 → 6` DEX `+518` KB、Hermes `hbc v98` `+1.68` MB / `+5,812` 函数 / 串 `+10,006 −721`、`40` 个 `.so` 库名逐项一致、Expo `runtimeVersion` OTA 断档）：原生 `ai.x.protection` 模块（`+52` 类、权限 `50 → 52` `+HIDE_OVERLAY_WINDOWS`/`+REQUEST_PASSWORD_COMPLEXITY`、组件 `70 → 72` `+ProtectionActivity`/`+ProtectionRestartJobService`、JS `AppProtection`/`RNAppProtectionPort` 桥）；`app.config` `+700` B（`/bot/finance/oauth/return`、`orientation: "portrait" → "default"`、`./plugins/with-splash-wordmark`、`expo-secure-store` `faceIDPermission`、`ios.privacyManifests` Health/Fitness）；`GrokBotService` `+9 / −1` RPC（`AcceptGrokBotAutomationSuggestion`、`Assign`/`Copy`/`MoveGrokBotVaultCredentialTeam`、`CheckGrokBotOutboundCall`、`RemoveGrokBotAgentReferenceItem`、`ResolveGrokBotAgentFileReads`、`ResolveViewableGrokBotAgent`、`SuggestGrokBotReplies`；`−CreateGrokBotThreadFromMessage`）；`PlayAutoPay` `./auto-top-up.tsx`、`EVENT_SOURCE_*`（Gmail/Teams/GitHub）、`./bot/[agentId]/references.tsx`、`ViewableAccountResolver`、`CANVAS_PAGE_CALL_RATE_LIMITER_SCRIPT` + `PageKitLocales.read`、`./chat/[agentId]/gift-wrap/[entryId].tsx`、`./connector-data-center.tsx`、`./settings/adjust-account-photo.tsx`、`EZMODE_BOT_SWITCH_*` |
| [1.29.0](2026-12-01_1.29.0.md) | `android` | 2026-12-01（Play） | APKPure CDN 静态 XAPK 差分（`3371 → 3473`，基础 APK `+2.29` MB、`6 → 6` DEX 净 `+2.5` KB、Hermes `+1.93` MB / `+4,658` 函数、`50` 权限与 `70` 组件不变、`36/40` 个 `.so` 不变、Expo `runtimeVersion` OTA 断档）：`GrokBotService` `+4 / −0` RPC（`CheckGrokBotTryOnPhotos`/`ReportGrokBotPageOpened`/`RunGrokBotAgentAutomationFromPage`/`SetGrokBotPurchaseAutoApprove`）；`app.config` 新增 `expo-location` 到达/离开授权文案与 `./plugins/with-openiap-purchase-cancellation`；新增旅行/航班/包裹监控与 `PlaceDetailPage`、Pages 可执行化（`definePage({ tools, routines })` + `cursor-canvas-page-call`）、Bot 共享邮箱、`/v1/invite-teammates`、多账号/多团队与 Edge Intune SSO、`portfolio` 持仓卡、线程过滤器、`babygrok-geometry.json`（`turkey`）、`28` 张天气图标重编码及 `38` 个 ICU 包整包重建（每包 `+236` 键） |
| [1.28.0](2026-12-01_1.28.0.md) | `android` | 2026-12-01（Play） | APKPure CDN 静态 XAPK 差分（`3283 → 3371`，基础 APK `+4.54` MB、`6 → 6` DEX `+2.99` MB、Hermes `+1.84` MB / `+3,786` 函数、`14/17` 个 `.so` 不变）：落地 Health Connect 原生模块 `healthconnectaccess`、`HealthConnectPrivacyPolicyActivity`、`4` 条 `READ_*` 权限（`46 → 50`）与 `MobileLocalToolRegistry` 注册 `android_read_health`；Shop 结账改单 helper 串行与防串车/结账锁；会议文本聊天（`chat_only`）与“沉默优先”协议；Project worker `tracked tasks`；Android 内购桥重写与未启用 Onside 编译期降级脚手架；`AuthService.*Wipe`/`DeviceKeyLedger`/`play-services-home*.properties`；`76` 个 ICU 消息包整包重建 |
| [1.25.0](2026-11-12_1.25.0.md) | `ios` | 2026-11-12 | 例行错误修复与改进 |
| [1.24.1](2026-11-06_1.24.1.md) | `ios` | 2026-11-06 | 例行错误修复与改进 |
| [1.19.1](2026-11-05_1.19.1.md) | `ios` | 2026-11-05 | 例行错误修复与改进 |
| [1.19.0](2026-10-29_1.19.0.md) | `ios` | 2026-10-29 | 例行错误修复与改进 |
| [1.18.0](2026-10-24_1.18.0.md) | `ios` | 2026-10-24 | 例行错误修复与改进 |
| [1.17.0](2026-10-22_1.17.0.md) | `ios` | 2026-10-22 | 改进“连接应用”界面的设计 |
| [1.16.0](2026-10-19_1.16.0.md) | `ios` | 2026-10-19 | 修复“+”按钮被错误置灰的问题，并提升整体性能 |
| [1.14.0](2026-10-07_1.14.0.md) | `ios` | 2026-10-07 | 消息发送与机器人回复更快，上手更迅速，机器人资料页信息层级更清晰 |
| [1.13.1](2026-10-02_1.13.1.md) | `ios` | 2026-10-02 | 例行错误修复与改进 |
| [1.13.0](2026-10-01_1.13.0.md) | `ios` | 2026-10-01 | 表情回应更生动、更易触达，触感反馈更智能，图片浏览更流畅 |
| [1.12.0](2026-09-25_1.12.0.md) | `ios` | 2026-09-25 | 提升语音聊天启动性能 |
| [1.11.1](2026-09-19_1.11.1.md) | `ios` | 2026-09-19 | 修复语音聊天音频路由问题，并提升音频处理性能 |
| [1.11.0](2026-09-18_1.11.0.md) | `ios` | 2026-09-18 | 发送前可全屏预览图片，按对话保存草稿，多图展示优化，首次登录更快 |
| [1.10.0](2026-09-16_1.10.0.md) | `ios` | 2026-09-16 | 长对话性能提升，修复 Markdown 表格、图片轮播与附件菜单定位问题 |
| [1.8.0](2026-09-10_1.8.0.md) | `ios` | 2026-09-10 | 消息文本可选择复制，模板分享前需确认，新增通知声音设置，打开通知直达对应账号 |
| [1.6.0](2026-09-05_1.6.0.md) | `ios` | 2026-09-05 | 新增 iPad 支持与回复中 LaTeX、图表渲染，并改进图片查看器、听写与整体性能 |
| [1.4.0](2026-08-28_1.4.0.md) | `ios` | 2026-08-28 | 主页列表与长对话性能提升，图表以图片渲染，支持复制机器人副本与附加 HEIC 图片 |
| [1.3.2](2026-08-27_1.3.2.md) | `ios` | 2026-08-27 | 例行错误修复与改进 |
| [1.3.1](2026-08-23_1.3.1.md) | `ios` | 2026-08-23 | 例行错误修复与改进 |
| [1.3](2026-08-22_1.3.md) | `ios` | 2026-08-22 | 修复启动空白屏与附件问题，重新设计听写，改进插件集成与重连，新增分享支持与触感反馈设置 |
| [1.2](2026-08-19_1.2.md) | `ios` | 2026-08-19 | 例行错误修复与改进 |
| [1.1](2026-08-15_1.1.md) | `ios` | 2026-08-15 | 首次运行设置更快更清晰，聊天与主界面打磨优化，机器人管理更简单，并修复一批问题 |
| [1.0](2026-08-13_1.0.md) | `ios` | 2026-08-13 | Grok Bot 在 App Store 的首个 iOS 版本；该版本未发布更新说明 |
