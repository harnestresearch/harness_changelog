# Grok Bot 版本变更历史

[English](../../grok-bot/README.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](../full/grok-bot/README.md)

覆盖 Grok Bot（`co.anysphere.sand` / Android `ai.x.grok.bot`）在 `mac`、`win`、`ubuntu`、`ios`、`android` 五端共 **131** 个统一版本号（桌面端 **103** 个版本 + 移动端 **28** 个版本：iOS **23** 个 + Android **5** 个；`1.3.0`–`1.6.0` 中间桌面版本及 `1.27.0` 等更早 Android 版本尚未单独入仓，桌面端 `1.13.1` 严格覆盖 `1.12.1 → 1.13.1`［未发布 `1.13.0`］，桌面端 `1.12.1` 严格覆盖 `1.11.3 → 1.12.1`［未发布 `1.12.0`］，桌面端 `1.11.3` 严格覆盖 `1.11.2 → 1.11.3`，桌面端 `1.11.2` 严格覆盖 `1.11.1 → 1.11.2`，桌面端 `1.11.1` 严格覆盖 `1.11.0 → 1.11.1`，桌面端 `1.11.0` 严格覆盖 `1.10.2 → 1.11.0`，桌面端 `1.10.2` 严格覆盖 `1.10.1 → 1.10.2`，桌面端 `1.10.1` 严格覆盖 `1.10.0 → 1.10.1`，桌面端 `1.10.0` 严格覆盖 `1.9.0 → 1.10.0`，桌面端 `1.9.0` 严格覆盖 `1.7.0 → 1.9.0`，桌面端 `1.7.0` 仅覆盖 `1.6.0 → 1.7.0`，Android `1.28.0` 仅覆盖 `1.27.0 → 1.28.0`，Android `1.29.0` 覆盖 `1.28.0 → 1.29.0`，Android `1.30.0` 覆盖 `1.29.0 → 1.30.0`，Android `1.31.0` 覆盖 `1.30.0 → 1.31.0`，Android `1.32.0` 覆盖 `1.31.0 → 1.32.0`）的完整演进索引。

## 五端覆盖概览

| 平台 | 分发渠道 / 包名 | 收录版本数 | 版本范围 | 最新版本 |
|---|---|---|---|---|
| `mac` | macOS（`Grok Bot.app` CDN & Cask） | 103 | `0.16.0` → `1.13.1` | [1.13.1](2026-12-18_1.13.1.md) |
| `win` | Windows（`xAI.GrokBot` Setup & Winget） | 93 | `0.21.0` → `1.13.1` | [1.13.1](2026-12-18_1.13.1.md) |
| `ubuntu` | Ubuntu / Debian（APT / Update API `.deb`） | 49 | `0.30.0` → `1.13.1` | [1.13.1](2026-12-18_1.13.1.md) |
| `ios` | iOS App Store（`co.anysphere.sand`） | 23 | `1.0` → `1.25.0` | [1.25.0](2026-11-12_1.25.0.md) |
| `android` | Android（`ai.x.grok.bot` Google Play 与 APKPure） | 5 | `1.28.0` → `1.32.0` | [1.32.0](2026-12-11_1.32.0.md) |

## 桌面端版本索引（`mac` / `win` / `ubuntu`，最新 → 最早）

| 版本 | 覆盖平台 | 发布日期 | 核心亮点 |
|---|---|---|---|
| [1.13.1](2026-12-18_1.13.1.md) | `mac`、`win`、`ubuntu` | 2026-12-18（包 Last-Modified） | `1.12.1 → 1.13.1` `.dmg`/`Setup.exe`/`.deb` 三端完整功能静态观测（跳过 `1.13.0`；回归 Linux 先发顺序；macOS `.dmg` 连续四版恢复干净）：协议面重新扩张（`GrokBotService` `350 → 382`，`+33` `Unary` / `−1`；Protobuf 表 `2,356 → 2,469`；授权 `cursor:aiserver.v1.GrokBotService/*` wire `121 → 144`，`+23 / −0`，全服务 `151 → 174`），同时 `proto.cjs` 再次瘦身（`1,471,434 → 919,887` B，`−551,547` B）；全量 wire 接线 **iMessage 桥（基于 iPhone 快捷指令）**（`10` RPC、桥接表、重复快捷指令检测与 SMS 回退文案、`sand.imessage_shortcuts.usage`）、**房间邀请**（`5` RPC、自定义 `avatar_color`/`avatar_shape`、`guest_room_people`）、**teammate 创建/晋升**（`3` RPC）、**max-mode 自动回退**（`2` RPC）与 **Agent 批量设置**（`3` 个入 wire + `SetGrokBotAgentPreferencePreset` 仅 stub）；**Connected Bots 与远程浏览器 egress**（`chunk-connect-bots-dialog`、表族与 `8` 个 RPC stub）处于**半接线（无 wire 授权）**状态；新增**模型侧设置工具** `ToolCall` 位（`get_setting`/`list_settings`/`propose_setting_change_tool_call`）+ `SettingApprovalCard` + `chunk-settings-presentation`（无客户端 wire）、**`SandUpgradeOffer` / X Money** 扣款同意文案与 **Bonfire 推荐好友**表与开关；`index.eager-app.js` 与 `index.eager-platform.js` 各拆为 `4` 份（约 `+392` KB；chunk 基名 `552 → 578`；剔除 UUID 后渲染层文案 `+3,604 / −1,047`）；主开关数组 `248 → 256`（`+15 / −7`，清理语音/备忘录开关；新默认值未逐一核验）；三端原生模块清单零变化（`@anysphere/auth-*` 未动）；升级 `@opentelemetry/*` 与 `ws` `8.23.1 → 8.23.2`；`local-meeting-recorder.cjs`（`+3,853` B）有实质逻辑改动 |
| [1.12.1](2026-12-17_1.12.1.md) | `mac`、`win`、`ubuntu` | 2026-12-17（包 Last-Modified） | `1.11.3 → 1.12.1` `.dmg`/`Setup.exe`/`.deb` 三端完整大功能与打包重构静态观测（跳过 `1.12.0`；Windows 最早构建与发布；macOS `.dmg` 连续三版恢复干净）：瘦身客户端内嵌 `GrokBotService` stub（`629 → 350`，`+42 / −321`）与 Protobuf 表（`3,358 → 2,356`），同时授权 `cursor:aiserver.v1.GrokBotService/*` wire 白名单由 `95 → 121`（`+26 / −0`；总计 `123 → 151`）扩张并从薄壳化 `preload.cjs`（`251,073 → 37,798` B）迁入 `main-core.cjs`；`local-exec-daemon/main.cjs` 拆出三个共享模块；三端全新引入 `@anysphere/auth-{darwin,win32,linux}` 硬件认证模块（Linux `linux-tpm2` enclave）与 `desktop_dpop_force_software_keys`，`sand-*` 转为 `workspace:*` 的 `darwin-only` N-API 包并配 stub 加载器（`.deb` 移除全部 `5` 个 `sand-*.node`，Windows 保留 `2` 个），`.deb` 另新增 Linux `cursorsandbox`（`5.36` MB）；静态接线默认关闭的 **one-tap 商业充值/升级**（`@anysphere/xai-commerce-one-tap`）、**floating prompt 浮层**（`floatingPrompt`/`sandFloatingPrompt`）、**活动收件箱**、**技能文件/来源**、**Outlook 共享邮箱**、**团队分享与所有权转移**、**行为规则**、**房间任务**、**turn 定义变更回滚**、**`SandMachine` 机队**、**MCP 工具执行**、**本地执行风险确认**、**语音/会议发言控制**、**sidebar v3**、**自助删除账号**及 `4` 张冬季 `bot-snowflake` 托盘头像（`sand_snowflake_2026`）（主开关数组 `+28 / −9` 至 `248`，剔除 UUID 后渲染层文案 `+5,801 / −1,334`） |
| [1.11.3](2026-12-15_1.11.3.md) | `mac`、`win`、`ubuntu` | 2026-12-15（包 Last-Modified） | `1.11.2 → 1.11.3` `.dmg`/`Setup.exe`/`.deb` 三端完整微型功能静态观测（macOS `.dmg` 连续两版恢复干净；协议/RPC 与 preload 桥零变化——`proto.cjs` 与 `plugin-zip-archive.cjs` 连续四版逐字节一致，`preload.cjs`/`preload-voice-host.cjs`/`screen-recording-probe.cjs` 与 `1.11.2` 逐字节一致）：静态接线默认关闭的推荐返积分（新增 gate `grok_bot_referral_credits` 与动态配置 `grok_bot_referral_credits_offer`，兜底 `$25` 上限 / `$15` 订阅 / `$10` 邮箱、TTL 与 `launchAt` 均 `null`，新增唯一新文件 `chunk-referral-credits` 供既有 `chunk-bonfire-dialog`、`chunk-view` 与 `index.eager-app` 调用，并在 `10` 语言新增 `21` 条文案、移除 `0` 条）；将 `main-core.cjs` `GITHUB_EVENT_KINDS` 由 `13` 项扩充至 `15` 项（新增 `pr-closed`、`issue-assigned`）以对齐 `node-agent-coordinator` 与渲染层既有引用；其余全部零逻辑变化 |
| [1.11.2](2026-12-12_1.11.2.md) | `mac`、`win`、`ubuntu` | 2026-12-12（包 Last-Modified） | `1.11.1 → 1.11.2` `.dmg`/`Setup.exe`/`.deb` 三端完整静态观测（`1.11.1` 的 macOS `.dmg` extent 分片未复现；协议/RPC/开关/文案全零变化，`proto.cjs` 连续三版逐字节一致）：静态接线无开关语音通话图片通道（`show-pictures` / `openingPictures`，`≤ 2` 张含 `.heic`/`.heif`/`.hif` 的 base64 图片，xAI Realtime `input_image.update`）并将画布 JPEG 捕获助手抽离为唯一新文件 `chunk-try-on-photos`（复用至 `index`/Spotlight/eager-app）；附件预上传 store 重构为按 `(agentId, sessionId)` 多会话分域并支持在途 `begin` 取消后补完；五个 bundle 新增仅 `win32` 生效的 `renameSync` 同步重试（`EBUSY`/`EPERM`/`EACCES` 下 `10`–`160` ms `Atomics.wait` 退避）；主进程约 `25` 处告警改为结构化事件并透传原始 `Error`（`screen-recording-probe` `{ error: Error }`），新增 macOS 全局快捷键 `2` 秒重试（`spotlight.shortcut-retry`）与 `will-frame-navigate` 逐帧校验，`local-exec-daemon` 本地 CUA 轮询新增 `closed_without_reply` 重试分类 |
| [1.11.1](2026-12-11_1.11.1.md) | `mac`（header/核心 SHA）、`win`、`ubuntu` | 2026-12-11（包 Last-Modified） | `1.11.0 → 1.11.1` 微补丁静态观测（`.deb`/`Setup.exe` 干净内容差分 + `.dmg` 因 `app.asar` extent 分片收敛为头部清单与核心 SHA 校验；三端协议/RPC/preload/开关/文案全零变化，唯一逻辑改动为 `electron-main/main-app.cjs` `+43` B）：收紧 `beginGrokBotAttachmentUpload`，在 `AbortSignal.throwIfAborted()` 与 mode 分派前先统一捕获非空 `uploadToken`（使在途取消仍可触发 `abortGrokBotAttachmentUpload` 清理），并将重试回调改为入口显式检查 `throwIfAborted()` 且固定 `20` 秒 `{ timeoutMs }` RPC 选项 |
| [1.11.0](2026-12-11_1.11.0.md) | `mac`、`win`、`ubuntu` | 2026-12-11（包 Last-Modified） | `1.10.2 → 1.11.0` `.dmg`/`Setup.exe`/`.deb` 三端完整静态观测（核心产物三端逐字节一致；`GrokBotService` `+23` Unary RPC、`+102` 张 Protobuf 表）：落地 Windows 本地 CUA（`local-exec-daemon` 新增 `16` 个 `computer_use_*` 工具 + `cursor-cua-sidecar.exe` + `anysphere/element-recovery` 及对应开关）、语音通话 harness wire 与 `+11` 条 `box:` IPC 通道 + 语音人格 `claudia`、购物车直连 `cursor:` wire 与图片预描述（`StartGrokBotImagePrecaption`）、桌面 SMS/手机号绑定、Vault 环境变量密钥（`grok_bot_vault_env_secrets` + `ShellArgs.secret_scope_ids`）、Projects（`grok_bot_projects`）、Skill Diff 卡片、内联 STL 3D 预览（`stl-loader.worker`）、用量限额引导卡、Page 角色化访问审批、Agent 偏好接线与 `+4` 协调器工具（`FlightChange`/`OfferMessagingSetup`/`ReportEventListings`/`SetPurchaseAutoApprove`），同时在桌面端撤下多人群聊房间共享面并新增 proto-only 的 Support Share、Checkpoint Trace、客户自托管 Worker 团队管理、SCIM 管理与 MCP 调用拒绝协议 |
| [1.10.2](2026-12-10_1.10.2.md) | `mac`、`ubuntu`、`win`（`win` 仅版本元数据） | 2026-12-10（包 Last-Modified） | `1.10.1 → 1.10.2` `.dmg`/`.deb` 静态观测（协议/RPC/preload/开关/工具/文案全零变化的微小型补丁，唯一逻辑变化为 `electron-main/main-app.cjs` `+160` B）：修正 Spotlight 首次引导（`hasSeenIntro`）展示满 `1` 秒后按全局快捷键的行为，由关闭并记 `intro_declined` 改为记 `intro_continued`、触发 `permissions?.askOnOpen()` 并重新呈现为正式输入栏（点击外部/`Esc` 仍记 `intro_declined`），同时为全局快捷键入口新增 `1,000` ms 双击防抖守卫 |
| [1.10.1](2026-12-10_1.10.1.md) | `mac`、`ubuntu`、`win`（`win` 仅版本元数据） | 2026-12-10（包 Last-Modified） | `1.10.0 → 1.10.1` `.dmg`/`.deb` 静态观测（协议/RPC/preload/工具零变化的小型补丁）：全链路落地桌面混合抗量子 TLS 密钥交换（`X25519MLKEM768`）接线，覆盖主进程与本地 Agent 进程（新增默认关闭的 `desktop_hybrid_tls_key_exchange` 开关、`hybrid-tls-key-exchange.json` 启动态持久化、`CURSOR_HYBRID_TLS_KEY_EXCHANGE` 子进程环境变量下发与 `"hybrid-tls"` 遥测 span 注册；`hybrid_tls_canary_probe` 仍无探测实现）；新增 `3` 项 Quick Chat / Spotlight 排障遥测（`permission_step_failed`、`shortcut_unavailable`、`quit_to_background`）与 Statsig `:Recognized` 辅助函数（`getRecognizedGate` / `getRecognizedLiveFeatureGate`）；渲染层零新增字符串并移除 `12` 语言 `"Screenshot"` 文案（`IxyZXD`） |
| [1.10.0](2026-12-09_1.10.0.md) | `mac`、`ubuntu`、`win`（`win` 仅版本元数据） | 2026-12-09（包 Last-Modified） | `1.9.0 → 1.10.0` `.dmg`/`.deb` 静态观测：新增桌面渲染层 `cursor:aiserver.v1.<Service>/<Method>` 通用 wire 通道（`98` 条授权映射，大部分移除的 preload 包装系迁移；真实下线 `5` 个 Cloud Agent App Secrets preload 方法、`getGrokBotAgentMcpServers`、`setGrokBotAgentSidebarHidden` 与 `listLibraryPages`/`resolveLibraryPages`）、跨设备 `SyncedSettings`（`16` 表走 `GetMe`）、过往会议（`ListGrokBotAgentPastMeetings` + `stopLocalPitmanMeeting` + `sand_pitman_past_ui`）、通话转接/绑定 Agent/音色协议与语音 wire preload 重构（`wireCall`/`relayDesktopEdgeFailure`/`referenceWirePhotos`）、Vault `.env` 密钥与 `main-app` 真实调用的 `ReplaceGrokBotVaultSecretWithRecovery`、`JoinSlackChannel`/`LookAtScreen`/`SendQuestion` 工具位、新购物/Places/字体开关（移除 `1.9.0` 的 `7` 个计费通知 gate）、客户自托管计算机与外部工单、`5` 个 proto-only RPC（含第三方 Bot 工具审批政策与 `DeleteGrokBotMeeting`），并整族下线 Cursor 团队合并与 xAI 账户统一/关闭协议 |
| [1.9.0](2026-12-06_1.9.0.md) | `mac`、`ubuntu`、`win`（`win` 仅版本元数据） | 2026-12-06（包 Last-Modified） | `1.7.0 → 1.9.0` `.dmg`/`.deb` 静态观测：落地桌面本地 `stdio` MCP 宿主（`desktop_mcp_op/result` + `grok_bot_mcp_desktop_stdio`）与代理/团队 MCP 检查、个人 Tailnet `"Exit node"` 与 `"Trusted CA certificates"`、跨产品统一计划与计费/自动充值通知、资料库订单（`ListGrokBotLibraryOrders`）与 Passkey 购买审批/卡片失败细分/Vault 待归属团队清理（`DeleteGrokBotVaultSecretNeedingATeam`）、Android SMS 草稿联动（`AndroidReadMessages`/`AndroidSendMessage`）、Microsoft Teams Bot 安装引导、Spotlight 菜单栏提示（`sand_desktop_spotlight_mount`，替代桌面挂载截屏遮罩）、`AddGrokBotAgentReferenceLink`、`openChangelog`，并补充会议账户文案及约 10 个 proto-only RPC（下线 `ResolveGrokBotFlightBookingLink`） |
| [1.7.0](2026-12-03_1.7.0.md) | `mac`、`ubuntu`、`win`（`win` 仅版本元数据） | 2026-12-03（包 Last-Modified） | `1.6.0 → 1.7.0` `.dmg`/`.deb` 静态观测：落地团队网络/tailnet 阻断提示与遥测（手动 Tailscale 登录退场）、内嵌 noVNC `box-screen-viewer` 及 `EnsureSandBox` 屏幕套接字全链路接线、发布条款审批/组织可见性/Cloud Agent Live preview、iMessage/RCS 手机联动与 `"Grok Build account"` 计费文案更名、机票退改报价与卡担保审批（`FlightCancel`/`FlightBookings`）、Page 连接器按次授权、任务状态标签改版与 38 语言 `kit-locales` 组件库，并补充 SCIM/Okta 文案及回复建议/外呼检查/消息编辑/金库团队指派等 proto-only 协议定义 |
| [1.2.0](2026-11-17_1.2.0.md) | `mac`、`ubuntu`、`win`（`win` 仅版本元数据） | 2026-11-17（包 Last-Modified） | `.deb`/`.dmg` 静态观测：新增 Slack 工作区安装/卸载状态机、按 Bot 第三方连接管理、Skill 版本回滚与团队发布提示、公开 Changelog RPC、MCP 白名单/仅连接器模式/Microsoft 365 管理员审批/Squarespace、5 个 `CloudAgentAppSecret*` preload 方法、`AndroidControlDevice` 工具位（移除 4 个静态任务 CRUD 工具项）、默认关闭的 `sand_system_proxy_auto` 开关，并收缩客户端侧 Factory UI/开关资产 |
| [1.1.0](2026-11-14_1.1.0.md) | `mac`、`win`、`ubuntu` | 2026-11-14 | 上线 YAML Factories 多步骤流水线、Cloud Agent 应用与页面发布分享（含 App Secrets）、Spotlight 元素拾取器与本地会议录制、STT 说话人分离、消费自动批准与限额、手机验证/扫码配对、GitHub 接入、Cursor ↔ xAI 团队合并及企业网络黑名单与 Tailscale 出口节点 |
| [1.0.3](2026-11-13_1.0.3.md) | `mac`、`win`、`ubuntu` | 2026-11-13 | 跨三端同代码重打包发布（相对 1.0.2 无功能改动），将个人 X 账号读取开关与 1.0.x 桌面端能力同步推送至 Ubuntu/Debian APT 软件源 |
| [1.0.2](2026-11-13_1.0.2.md) | `mac`、`win` | 2026-11-13 | 新增“使用我的 X 账号进行读取”设置开关，支持在内置共享额度与个人 X 账号读取公开数据之间切换 |
| [1.0.1](2026-11-11_1.0.1.md) | `mac`、`win`、`ubuntu` | 2026-11-11 | 上线 Spotlight 快捷输入栏、状态提示音、语音连通性诊断、iMessage 群聊与手机号绑定、购物车结账与租车卡片、双模型对比评测，并升级桌面底层运行时 |
| [0.79.4](2026-11-10_0.79.4.md) | `mac`、`win`、`ubuntu` | 2026-11-10 | 修复连接工具时 Google 登录回调超时卡住的问题，支持切换团队自动刷新插件目录并补充 Outlook 与 OneDrive 图标 |
| [0.79.3](2026-11-06_0.79.3.md) | `mac`、`win`、`ubuntu` | 2026-11-06 | 新增切回旧版 1Password 集成的兼容开关，优化深浅色主题下连接器品牌图标的对比度显示 |
| [0.79.2](2026-11-05_0.79.2.md) | `mac`、`win`、`ubuntu` | 2026-11-05 | 精简离线状态提示横幅展示，提供更清晰统一的多语言断网提示 |
| [0.79.1](2026-11-05_0.79.1.md) | `mac`、`win` | 2026-11-05 | 上线基于服务账户令牌的 1Password 专属保险库连接器（支持自动新建保险库）与团队 Bot 记忆列表视图 |
| [0.79.0](2026-11-05_0.79.0.md) | `mac`、`win` | 2026-11-05 | 上线应用内购物车、虚拟试穿与机票预订、Agent Store 市场、日历与 iMessage 交互审批卡及会话全文搜索 |
| [0.78.5](2026-11-03_0.78.5.md) | `mac`、`win`、`ubuntu` | 2026-11-03 | 修复试用额度耗尽提示横幅偶发隐藏的问题，新增支持 38 种语言的额度重置倒计时显示 |
| [0.78.4](2026-11-02_0.78.4.md) | `mac`、`win`、`ubuntu` | 2026-11-02 | 补全数据共享设置开启结果反馈与账号不支持或操作失败时的提示通知 |
| [0.78.3](2026-11-02_0.78.3.md) | `mac`、`win` | 2026-11-02 | 完善桌面端训练数据共享授权弹窗交互与用量额度重置确认流程 |
| [0.78.2](2026-11-02_0.78.2.md) | `mac`、`win` | 2026-11-02 | 新增用户隐私模式开关、支持重置额度的训练数据授权弹窗及语音通话反馈卡片 |
| [0.78.1](2026-10-28_0.78.1.md) | `mac`、`win`、`ubuntu` | 2026-10-28 | 上线团队 Bot 凭据保险库界面，支持按槽位管理与分配登录凭据并完善 Tailscale 排障引导 |
| [1.0.0](2026-10-27_1.0.0.md) | `mac`、`win` | 2026-10-27 | 首个 1.0 正式版里程碑发布，完整集成跨设备连接、桌面操控、iMessage 与电话外呼、团队凭据保险库及邮件/Teams 协作能力 |
| [0.78.0](2026-10-27_0.78.0.md) | `mac`、`win` | 2026-10-27 | 上线 macOS 邮件设置向导，扩展发邮件、打电话与操控应用权限，支持 Stripe Link 与 Shop Pay 钱包并强化授权安全校验 |
| [0.77.0](2026-10-26_0.77.0.md) | `mac`、`win`、`ubuntu` | 2026-10-26 | 打通二维码跨设备连接、语音听写、外呼通话录音、Bot 分享邀请、订单物流追踪与用量账单页，并下线旧版 Chrome 数据导入 |
| [0.75.8](2026-10-24_0.75.8.md) | `mac`、`win`、`ubuntu` | 2026-10-24 | 支持部署级云端网络隧道开关提示，并新增休眠云工作空间唤醒时的自动重试机制 |
| [0.75.7](2026-10-24_0.75.7.md) | `mac`、`win` | 2026-10-24 | 进一步优化未配置自定义出站策略时云端工作空间的连接检查与恢复速度 |
| [0.75.6](2026-10-24_0.75.6.md) | `mac`、`win` | 2026-10-24 | 修复云端工作空间启动时网络策略同步偶发卡死挂起的问题 |
| [0.75.5](2026-10-23_0.75.5.md) | `mac`、`win`、`ubuntu` | 2026-10-23 | 加强云端任务网络安全防护，默认拦截未经组织策略白名单授权的内网与保留地址访问 |
| [0.75.3](2026-10-22_0.75.3.md) | `mac`、`win`、`ubuntu` | 2026-10-22 | 上线 Bot 知识库管理界面、团队服务账号配置向导、连接器共享空间白名单及全新聊天壁纸 |
| [0.75.2](2026-10-22_0.75.2.md) | `mac`、`win`、`ubuntu` | 2026-10-22 | 修复切换账号期间加载 Canvas 画布可能出现的跨账号串用竞态问题 |
| [0.75.1](2026-10-21_0.75.1.md) | `mac`、`win` | 2026-10-21 | 细化登录异常提示文案，清晰区分网络不可达、登录未完成与账号策略受限状态 |
| [0.75.0](2026-10-21_0.75.0.md) | `mac`、`win`、`ubuntu` | 2026-10-21 | 新增 X、Shop 与 Cloudflare 连接器，支持记忆导入、消息引用回复、更多托盘动画状态、跨保险库移动 1Password 条目及登录链接恢复 |
| [0.73.1](2026-10-20_0.73.1.md) | `mac` | 2026-10-20 | 与 0.72.1 同日发布的 stable macOS 构建，次日即被 0.75.0 取代；0.73.x 各版本未被 stable CDN 归档捕获，官方也未发布逐版本说明 |
| [0.72.1](2026-10-20_0.72.1.md) | `mac`、`win`、`ubuntu` | 2026-10-20 | 支持自动识别系统代理与 SOCKS 代理配置，提升受限网络环境下的连接兼容性 |
| [0.72.0](2026-10-18_0.72.0.md) | `mac`、`win`、`ubuntu` | 2026-10-18 | 上线菜单栏动态表情 Bot 托盘图标、支持拍照识卡的支付卡金库、Gmail/Outlook/QuickBooks 等大批连接器及桌面截屏遮罩 |
| [0.71.2](2026-10-14_0.71.2.md) | `mac`、`win`、`ubuntu` | 2026-10-14 | 例行维护构建，无用户侧功能变更 |
| [0.71.1](2026-10-13_0.71.1.md) | `mac`、`win` | 2026-10-13 | 例行维护构建，无用户侧功能变更 |
| [0.71.0](2026-10-13_0.71.0.md) | `mac`、`win` | 2026-10-13 | 新增 Canvas 按用户与群组共享权限控制、自动审查审批界面、多工作区 Slack 状态支持及 Linux 软件包更新检查 |
| [0.70.2](2026-10-11_0.70.2.md) | `mac`、`win`、`ubuntu` | 2026-10-11 | 例行维护与稳定性优化 |
| [0.70.1](2026-10-11_0.70.1.md) | `mac`、`win` | 2026-10-11 | 优化本地执行服务连接降级策略，当本机通道异常时自动回退至云沙箱以保障任务可用性 |
| [0.70.0](2026-10-10_0.70.0.md) | `mac`、`win` | 2026-10-10 | 支持会话回滚与重开、工具级细粒度权限开关、团队服务账号与消费限额管理、Linux 桌面操控及管理端外发邮件治理 |
| [0.69.1](2026-10-09_0.69.1.md) | `mac`、`win` | 2026-10-09 | 内嵌连接器应用视图新增瞬时网络异常自动重试，提升加载稳定性 |
| [0.69.0](2026-10-08_0.69.0.md) | `mac`、`win` | 2026-10-08 | 正式上线 Microsoft Teams 应用与私信/群聊集成，完善工具审批三态模式、重复日历事件校验及余额充值弹窗 |
| [0.68.1](2026-10-06_0.68.1.md) | `mac`、`win`、`ubuntu` | 2026-10-06 | 修复未自定义名称的群聊残留已退群成员姓名的问题，并优化 @提及匹配与界面加载稳定性 |
| [0.68.0](2026-10-05_0.68.0.md) | `mac`、`win` | 2026-10-05 | 升级低延迟流式语音通话，新增 ElevenLabs/Cloudflare/Runway 连接器、Notion 建页建库工具、购买积分入口及 Word/Markdown 查看器 |
| [0.67.0](2026-10-02_0.67.0.md) | `mac`、`win` | 2026-10-02 | 会议参会全面升级为云端托管，新增草稿修订高亮、本地工具“始终允许”授权及实时进度状态提示 |
| [0.66.0](2026-10-01_0.66.0.md) | `mac`、`win`、`ubuntu` | 2026-10-01 | 支持细粒度 Bot 访问授权、个人头像更新、macOS 移至应用程序目录引导，并默认开启云端任务安全隧道 |
| [0.65.0](2026-09-30_0.65.0.md) | `mac`、`win` | 2026-09-30 | 新增 Microsoft Teams 会议支持、金融与 Shopify 连接器、macOS 原生通知权限同步及时区/语言/主题偏好设置 |
| [0.64.0](2026-09-30_0.64.0.md) | `mac`、`win` | 2026-09-30 | 支持 GitHub/Jira/Linear/Google 等 16 类以上文档深链识别，新增指派 Bot 管理员、停用代拟草稿及语音备忘录波形 |
| [0.63.0](2026-09-29_0.63.0.md) | `mac`、`win`、`ubuntu` | 2026-09-29 | 新增 Bot 文档库与群聊文档读取、按 X 账号过滤搜索、系统根证书信任支持及更自然的语音通话排队播报 |
| [0.62.0](2026-09-28_0.62.0.md) | `mac`、`win` | 2026-09-28 | 支持 Bot 以虚拟头像分身加入 Google Meet 与 Zoom 会议，新增拼写检查加词典及简繁中文与粤语识别 |
| [0.61.0](2026-09-26_0.61.0.md) | `mac`、`win`、`ubuntu` | 2026-09-26 | 桌面悬浮小组件支持预览图片与平铺附件，共享 Canvas 文档新增只读与编辑权限判定 |
| [0.60.0](2026-09-26_0.60.0.md) | `mac` | 2026-09-26 | 上线团队技能与 Agent 商店发布及目录浏览、设置页解绑 Slack 账号，优化云沙箱休眠与唤醒体验 |
| [0.59.1](2026-09-26_0.59.1.md) | `mac`、`win`、`ubuntu` | 2026-09-26 | 例行维护与稳定性优化 |
| [0.59.0](2026-09-25_0.59.0.md) | `mac` | 2026-09-25 | 上线 Google Meet 与 Zoom 实时会议转写及纪要、X 与 HubSpot 连接器、1Password 快捷授权登录及克隆 Bot 到团队 |
| [0.58.0](2026-09-22_0.58.0.md) | `mac`、`win`、`ubuntu` | 2026-09-22 | 上线常驻桌面悬浮小组件、组织内 Bot 模板发布与分享卡片、新版团队配置向导，新增捷克语等 4 种语言 |
| [0.57.1](2026-09-18_0.57.1.md) | `mac`、`win`、`ubuntu` | 2026-09-18 | 例行维护与稳定性优化 |
| [0.57.0](2026-09-18_0.57.0.md) | `mac`、`ubuntu` | 2026-09-18 | 增强 Notion/GitHub/Slack 链接预览识别，扩展云端看护 PR、CI 故障排查与并行多任务能力，新增团队 Bot 入门任务 |
| [0.56.1](2026-09-17_0.56.1.md) | `mac`、`win`、`ubuntu` | 2026-09-17 | 实时语音通话默认模型升级至 Grok Voice 3.0，并修复客户端模型校验导致的呼叫受阻问题 |
| [0.56.0](2026-09-17_0.56.0.md) | `mac`、`win` | 2026-09-17 | 完善 GitHub 仓库连接授权流程，设置页新增邮箱与团队策略专区，支持个人密钥迁移至团队 Bot 及网络代理 |
| [0.55.0](2026-09-16_0.55.0.md) | `mac`、`win`、`ubuntu` | 2026-09-16 | 支持断开 GitHub 账号连接、语音播报字级时间戳同步及切换账号后自动刷新工具连接 |
| [0.54.0](2026-09-16_0.54.0.md) | `mac`、`win` | 2026-09-16 | 支持 Bot 读取邮件附件内容，增强输入框富文本标签展示与密钥保存错误提示 |
| [0.53.0](2026-09-15_0.53.0.md) | `mac`、`win`、`ubuntu` | 2026-09-15 | 新增 GitHub PR 专属聊天室、Slack 私信读写授权、窗口聚焦自动同步 1Password 连接及团队沙箱配置模板 |
| [0.52.0](2026-09-15_0.52.0.md) | `mac`、`win` | 2026-09-15 | 推出连接器与插件设置页、Slack 安装向导、Bot 专属邮箱收件箱、群聊拉人及模型选择器徽章 |
| [0.51.0](2026-09-14_0.51.0.md) | `mac`、`win`、`ubuntu` | 2026-09-14 | 上线置顶 Bot 与侧栏分区云同步、Bot 待办清单、全屏文件查看器、语音消息气泡及更自然的语音对话轮转 |
| [0.50.0](2026-09-11_0.50.0.md) | `mac`、`win` | 2026-09-11 | 例行版本号维护发布，无用户侧功能变更 |
| [0.49.0](2026-09-11_0.49.0.md) | `mac`、`win` | 2026-09-11 | 支持 Bot 读写 Canvas 画布、GitLab/Bitbucket/Azure DevOps 登录授权、Linear 与 BigQuery 集成及技能与密钥管理 |
| [0.47.0](2026-09-09_0.47.0.md) | `mac`、`win`、`ubuntu` | 2026-09-09 | 例行版本号维护发布，无用户侧功能变更 |
| [0.46.0](2026-09-09_0.46.0.md) | `mac`、`win` | 2026-09-09 | 上线 1Password 凭据集成、GitLab/Bitbucket/Azure DevOps 连接器、PR/CI Webhook 通知、插件市场与网络诊断工具 |
| [0.44.0](2026-09-06_0.44.0.md) | `mac`、`win`、`ubuntu` | 2026-09-06 | 支持重复账号合并、团队级 Bot 管理、对话内密钥请求提交、自动审查开关及 Linux 自动更新 |
| [0.43.0](2026-09-04_0.43.0.md) | `mac`、`win`、`ubuntu` | 2026-09-04 | 例行维护构建，无用户侧功能变更 |
| [0.42.0](2026-09-04_0.42.0.md) | `mac`、`win` | 2026-09-04 | 例行维护构建，无用户侧功能变更 |
| [0.41.0](2026-09-04_0.41.0.md) | `mac`、`win` | 2026-09-04 | 上线交互式共享 Canvas 画布渲染、个人预付费充值与自动续费，支持 GitHub Enterprise 授权 |
| [0.40.0](2026-09-03_0.40.0.md) | `mac`、`win` | 2026-09-03 | 上线团队预付费充值与自动续费规则、管理端云会话管理，新增乌尔都语、泰语和孟加拉语支持 |
| [0.39.0](2026-09-03_0.39.0.md) | `mac`、`win`、`ubuntu` | 2026-09-03 | 信息集成新增联系人查询，支持侧边栏与选中状态跨重启保留，新增越南语、印尼语和粤语支持 |
| [0.38.0](2026-09-03_0.38.0.md) | `mac`、`win` | 2026-09-03 | 新增按 Bot 归档的持久记忆文件夹，优化输入框快捷键与列表排版并提升账号信息加载稳定性 |
| [0.37.0](2026-09-03_0.37.0.md) | `mac`、`win` | 2026-09-03 | 接入 X Money 连接器，支持邮件与 Slack 草稿确认发送/丢弃、连接器卡片视图及工具服务器配置云同步 |
| [0.36.0](2026-09-02_0.36.0.md) | `mac`、`win`、`ubuntu` | 2026-09-02 | 上线多 Bot 群聊房间、自动化任务列表、客服/财务/招聘预置角色、音色选择器及私有推理设置 |
| [0.35.0](2026-09-02_0.35.0.md) | `mac`、`win` | 2026-09-02 | 支持语音通话实时分段转写与自然打断停顿，补充荷语和西语授权提示文案 |
| [0.34.0](2026-09-01_0.34.0.md) | `mac`、`win` | 2026-09-01 | 焕新新建 Bot 与角色选择界面，上线远程电脑屏幕实时预览与模板编辑对话框 |
| [0.33.0](2026-09-01_0.33.0.md) | `mac`、`win` | 2026-09-01 | 打通 macOS 电脑操控与语音通话路由，支持 iMessage 权限重试与单次工具审批 |
| [0.32.0](2026-09-01_0.32.0.md) | `mac`、`win` | 2026-09-01 | 新增面向信息与浏览器导入的 macOS 系统权限引导检查，优化云端引导流程 |
| [0.31.0](2026-09-01_0.31.0.md) | `mac`、`win` | 2026-09-01 | 新增 Stripe Link 支付方式、表单凭据保险库、团队引导邀请与设置复制工具及连接器状态展示 |
| [0.30.0](2026-08-28_0.30.0.md) | `mac`、`win`、`ubuntu` | 2026-08-28 | 上线 macOS iMessage 收发、实时语音通话、Canvas 画布、虚拟卡支付确认、用量面板及 14 项应用连接器 |
| [0.29.0](2026-08-27_0.29.0.md) | `mac`、`win` | 2026-08-27 | 上线 Bot 市场上架与审核流程、电脑操控面板、Slack 应用重装及网页验证码拦截提示 |
| [0.28.0](2026-08-26_0.28.0.md) | `mac`、`win` | 2026-08-26 | 上线 Slack 应用安装与草稿工作流、Jira 与 Linear 集成、隐私模式及 Bot 可见性设置 |
| [0.27.0](2026-08-25_0.27.0.md) | `mac`、`win` | 2026-08-25 | 细化 Bot 模板可见性与共享权限控制，支持输入框草稿保存及本机 Chrome 网页自动化操作 |
| [0.26.0](2026-08-25_0.26.0.md) | `mac`、`win` | 2026-08-25 | 新增组织服务账号、Bot 文件回收站、PR 代码导览、网页链接预览及 80 余种语言代码高亮 |
| [0.25.0](2026-08-25_0.25.0.md) | `mac`、`win` | 2026-08-25 | 上线 Bot 模板库、远程电脑操控、Chrome 登录态导入、多成员聊天室及桌面通知音效 |
| [0.24.0](2026-08-21_0.24.0.md) | `mac`、`win` | 2026-08-21 | 首个桌面端版本发布，提供 AI 智能体工作台、云端沙箱执行、文档阅读及 Google Workspace 与 Slack 集成 |
| [0.23.0](2026-08-20_0.23.0.md) | `mac`、`win` | 2026-08-20 | 0.24.0（2026-08-21，stable CDN 归档捕获的首个版本）之前预览时期的最后一个构建；同时提供 macOS 与 Windows 版本 |
| [0.22.0](2026-08-20_0.22.0.md) | `mac` | 2026-08-20 | 最初预览时期的例行 macOS 构建（仅 macOS）；官方未发布逐版本说明 |
| [0.21.0](2026-08-19_0.21.0.md) | `mac`、`win` | 2026-08-19 | 首个提供 Windows 构建的桌面版本——`win` 渠道自本版本开始，与既有 macOS 版本并行发布，预览时期构建；官方未发布逐版本说明 |
| [0.20.0](2026-08-14_0.20.0.md) | `mac` | 2026-08-14 | 最初预览时期的例行 macOS 构建；官方未发布逐版本说明 |
| [0.19.0](2026-08-14_0.19.0.md) | `mac` | 2026-08-14 | 最初预览时期的例行 macOS 构建；官方未发布逐版本说明 |
| [0.18.0](2026-08-12_0.18.0.md) | `mac` | 2026-08-12 | 最初预览时期的例行 macOS 构建（仅 macOS——Windows 渠道此时尚不存在）；官方未发布逐版本说明 |
| [0.17.0](2026-08-12_0.17.0.md) | `mac` | 2026-08-12 | 最初预览时期的例行 macOS 构建，在 0.16.0 发布一天后推出；官方未发布逐版本说明 |
| [0.16.0](2026-08-11_0.16.0.md) | `mac` | 2026-08-11 | Grok Bot 桌面客户端可追溯的最早发布版本，仅面向 macOS，属于最初预览时期的构建；官方未发布逐版本说明 |

## 移动端版本索引（`ios` / `android`，最新 → 最早）

| 版本 | 覆盖平台 | 发布日期 | 核心亮点 |
|---|---|---|---|
| [1.32.0](2026-12-11_1.32.0.md) | `android` | 2026-12-11（Play） | 静态 XAPK 差分（`1.31.0`［`3590`］→ `1.32.0`［`3639`］，仅客户端接线，gate 默认值未逐一取证）：新增嵌入式 **STL 3D 文件预览**（`sand_mobile_stl_preview`，`25` MB / `250k` 三角面，WebGL + 软件/线框双路径）、**Android DPoP 硬件密钥**（`@anysphere/react-native-dpop`、`sand_mobile_android_hardware_dpop_key`，呼应桌面 `1.12.1`）、App Protection **Play Integrity 与密钥证明**（`sand_mobile_android_play_integrity`）、**MDM 托管登录约束**（`res/xml/app_restrictions.xml` 五键）、**RPC `+22 / −1`**（`AppPublishService` `+8` 应用密钥/访问名单、`DashboardService` `+4` Page 访问申请、`GrokBotService` `+10 / −1`：Vault 密钥归队/恢复 `6` 条、房间成员 `2` 条、`GetGrokBotPlaceDetails`、`ReportGrokBotSuggestedProductLinkOpened`）、**Projects** 与侧栏 v3（`grok_bot_projects`、`grok_bot_sidebar_v3`）、充值包（`grok_bot_topups_packs`）、两个默认禁用的新主屏小组件（`GrokBotStatusRowWidgetProvider`、`GrokBotSummaryWidgetProvider`，`+13` 个 `sand_widget_*` 资源）、`sand_snowflake_2026` 与 Sentry NDK（`SentryNdkPreloadProvider`、`libsentry-tm-perf-logger.so`）；整族撤下相似商品搜索（`SearchGrokBotSimilarProducts`、路由、遥测）与 `grok_bot_multiplayer`，完成 ML Kit 条码扫描原生拆除（`libbarhopper_v3.so`、delegate activity、`barcodeScannerEnabled: false`），移除 `grokbotinternal` scheme 并新增 `https://cursor.com/bot/sign-in/return`，Expo `runtimeVersion` 连续第二版变更（OTA 二连断） |
| [1.31.0](2026-12-08_1.31.0.md) | `android` | 2026-12-08（Play） | 静态 XAPK 差分（`1.30.0`［`3527`］→ `1.31.0`［`3590`］，仅客户端接线）：原生侧首次落地 Android 主屏小组件（唯一新增清单组件 `GrokBotStatusWidgetProvider` 声明 `enabled=false`，组件 `72 → 73`，`14` 个 `sand_widget_*` 矢量图/布局/Provider XML，默认关闭 gate `sand_mobile_android_home_widgets` 与 `bindWidgetAvailability`/`offersWidgets`/`answerWidget` JS 接线），**RPC `+10 / −0`**（`GrokBotService` `211 → 220`、`DashboardService` `81 → 82`），新增例程购买单（`Get`/`Set`/`ClearGrokBotRoutinePurchase`、`RoutinePurchase*` UI 与 `OrderAutoApproveSwitch*`）、可信消息群组（`List`/`Revoke` + 8 态状态机 + `AndroidSmsDraft*` 卡片）、技能修订历史与回滚（`2` 条新路由 + `ListGrokBotSkillRevisions`/`RevertGrokBotSkill` + `SkillChangeDiff`）、支付方式团队归属（`2` 条 RPC + 5 态）、`ResolvePageAddress`、签名商品照片、购物建议遥测、Benefits 商店卡、Places 来源署名、Bot 自主例程迁移与 `grok-bot.attest.pending` 备份规则；撤下输入框 Talk Pill、MCP App WebView 池、`NativeHelpers.scanDocument` 与 `SkillEditorPrewarm`，机票面收敛为订单管理，Expo `runtimeVersion` 变更致 OTA 断档 |
| [1.30.0](2026-12-05_1.30.0.md) | `android` | 2026-12-05（Play） | 静态 XAPK 差分（`1.29.0`［`3473`］→ `1.30.0`［`3527`］，仅客户端接线）：原生侧首次落地 **`ai.x.protection`** 企业应用保护模块（`+2` 权限 `HIDE_OVERLAY_WINDOWS` / `REQUEST_PASSWORD_COMPLEXITY` `50 → 52`、`+2` 组件 `ProtectionActivity` / `ProtectionRestartJobService` `70 → 72`、`+52` 个 DEX 类 / `+518` KB、JS `AppProtection` 桥接），新增金融 OAuth 深链 `/bot/finance/oauth/return`、屏幕方向 `"portrait" → "default"`、`with-splash-wordmark` 与 `NativeHelpers.scanDocument`、Expo `runtimeVersion` OTA 断档，**RPC `+9 / −1`**（移除 `CreateGrokBotThreadFromMessage`），新增 Google Play 自动充值（`PlayAutoPay`）、Gmail/Teams/GitHub 事件源触发器与自动化建议、Vault 团队迁移、服务端回复建议与外呼检查、Bot 参考资料/文件读取、跨账号可查看 Bot 解析、Pages 限流与 38 语言 `PageKitLocales`、礼品包装、连接器数据中心、账号头像调整及 Ezmode 切换重构 |
| [1.29.0](2026-12-01_1.29.0.md) | `android` | 2026-12-01（Play） | 静态 XAPK 差分（`1.28.0`［`3371`］→ `1.29.0`［`3473`］，仅客户端接线）：JS 层功能大版本（`+1.93` MB / `+4,658` 函数，清单与原生模块零变动，Expo `runtimeVersion` 变化致 OTA 断档），新增旅行/航班/包裹监控建议、到达/离开触发任务定位文案、`PlaceDetailPage` 地点卡片、Pages 可执行化（`definePage({ tools, routines })`、routine 生命周期、`RunGrokBotAgentAutomationFromPage`、`ReportGrokBotPageOpened`）、购买自动批准 UI（`SetGrokBotPurchaseAutoApprove` + OpenIAP 取消插件）、试穿照片体检（`CheckGrokBotTryOnPhotos`）、Bot 共享邮箱、邀请成员、多账号/多团队切换与 Microsoft Edge Intune SSO、持仓卡片、线程过滤/星标、QR 渲染、`28` 张重编码天气图标及 `babygrok-geometry.json` `turkey` 形状 |
| [1.28.0](2026-12-01_1.28.0.md) | `android` | 2026-12-01（Play） | 静态 XAPK 差分（`1.27.0`［`3283`］→ `1.28.0`［`3371`］，仅客户端接线）：Health Connect 原生接线（`+4` 读权限 `46 → 50`、`healthconnectaccess` 模块与 `HealthConnectPrivacyPolicyActivity`、`MobileLocalToolRegistry` 注册 `android_read_health`），Shop 结账改单 helper 串行并加防串车校验与结账锁提示词，会议转录新增文本聊天读取（`chat_only`）与“沉默优先”播报，Project worker 新增 `tracked tasks` 监控，Android 内购桥按商品类型重写并出现未启用 Onside 脚手架，扩充会话擦除/Vault/相册/家居控制分支 |
| [1.25.0](2026-11-12_1.25.0.md) | `ios` | 2026-11-12 | 按 App Store 更新说明所述，包含例行错误修复与改进 |
| [1.24.1](2026-11-06_1.24.1.md) | `ios` | 2026-11-06 | 一般性错误修复与稳定性改进 |
| [1.19.1](2026-11-05_1.19.1.md) | `ios` | 2026-11-05 | 例行错误修复与稳定性改进 |
| [1.19.0](2026-10-29_1.19.0.md) | `ios` | 2026-10-29 | 例行错误修复与稳定性改进 |
| [1.18.0](2026-10-24_1.18.0.md) | `ios` | 2026-10-24 | 一般性错误修复与应用稳定性改进 |
| [1.17.0](2026-10-22_1.17.0.md) | `ios` | 2026-10-22 | 改进“连接应用”界面的设计 |
| [1.16.0](2026-10-19_1.16.0.md) | `ios` | 2026-10-19 | 修复“+”按钮有时被错误置灰的问题，提升应用整体性能 |
| [1.14.0](2026-10-07_1.14.0.md) | `ios` | 2026-10-07 | 消息发送更快，机器人开始回复也更快，上手流程更快，可更早创建第一个机器人并开始聊天，改进机器人资料页的信息层级 |
| [1.13.1](2026-10-02_1.13.1.md) | `ios` | 2026-10-02 | 例行错误修复与稳定性改进 |
| [1.13.0](2026-10-01_1.13.0.md) | `ios` | 2026-10-01 | 表情回应更生动、更易触达，触感反馈更智能，图片浏览更流畅 |
| [1.12.0](2026-09-25_1.12.0.md) | `ios` | 2026-09-25 | 提升启动语音聊天的性能 |
| [1.11.1](2026-09-19_1.11.1.md) | `ios` | 2026-09-19 | 修复语音聊天的音频路由问题，提升语音聊天中音频处理的性能 |
| [1.11.0](2026-09-18_1.11.0.md) | `ios` | 2026-09-18 | 点按已附加的照片，可在发送前全屏预览，未发送的消息文本会按对话保留，离开后返回可继续编辑，两张照片堆叠显示，三张及以上扇形排列并显示数量，点按可进入网格查看全部；全屏照片新增加载中或“无法加载”状态，不再一直黑屏，缩短首次登录耗时 |
| [1.10.0](2026-09-16_1.10.0.md) | `ios` | 2026-09-16 | 改善长对话中的性能表现，修复 Markdown 表格渲染、图片轮播与聊天附件菜单位置问题 |
| [1.8.0](2026-09-10_1.8.0.md) | `ios` | 2026-09-10 | 消息文本现在可选择并复制，将机器人作为模板分享时新增确认步骤，并新增通知声音设置，打开通知时会先切换到对应账号 |
| [1.6.0](2026-09-05_1.6.0.md) | `ios` | 2026-09-05 | 应用现已支持 iPad，机器人回复现可渲染 LaTeX 公式与图表，改进图片查看器与语音听写支持，并带来整体性能改进 |
| [1.4.0](2026-08-28_1.4.0.md) | `ios` | 2026-08-28 | 主页列表加载更快，长对话内存占用更少，聊天滚动更顺畅，机器人回复中的图表现在绘制为图片，而不是显示原始代码，长按主页列表中的机器人即可复制副本，并支持附加 HEIC 图片 |
| [1.3.2](2026-08-27_1.3.2.md) | `ios` | 2026-08-27 | 一般性错误修复与稳定性改进 |
| [1.3.1](2026-08-23_1.3.1.md) | `ios` | 2026-08-23 | 一次例行维护版本，包含一般性错误修复与稳定性改进 |
| [1.3](2026-08-22_1.3.md) | `ios` | 2026-08-22 | 修复可能导致应用无法使用的启动空白屏问题，并修复大文件/音频附件，重新设计听写功能，录音与发送更清晰，并新增触感反馈设置，插件集成完成后可直接返回应用，支持从其他应用分享内容，并改进聊天、通知与计算机重连 |
| [1.2](2026-08-19_1.2.md) | `ios` | 2026-08-19 | 对应用进行例行错误修复与稳定性改进 |
| [1.1](2026-08-15_1.1.md) | `ios` | 2026-08-15 | 设置流程更快更清晰，并打磨聊天滚动、消息过渡与主屏幕，创建与管理机器人更简单，远程计算机可控性更强，套餐、账号关联与用量说明更清楚，设置中新增“发送反馈”；修复聊天表格显示异常、计算机重连、后台聊天失效、发送后文字回跳等问题 |
| [1.0](2026-08-13_1.0.md) | `ios` | 2026-08-13 | Grok Bot 在 App Store 的首个 iOS 版本；该版本未发布更新说明 |
