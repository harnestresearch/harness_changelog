# Cursor 最新版本改动

[English](../../full/cursor.md) | 简体中文 · [精简版 (Highlight)](../cursor.md) | **完整详情 (Full Detail)**

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 450 个历史版本索引（含 430 个桌面版本至 `3.33.23` 与 20 个 iOS 版本至 `ios-1.17.0`；`3.30.14` 至 `3.32.10` 之间的中间桌面版本含 `3.32.4` 尚未收录至本仓库；独立 Android 端暂未发布）见 [cursor/README.md](cursor/README.md)。

## 3.33.23（2026-12-04）

详细改动见 [cursor/2026-12-04_3.33.23.md](cursor/2026-12-04_3.33.23.md)。_（官方 CDN `Last-Modified`：Win User `2026-12-04 07:15:06` GMT / 北京时间 `15:15:06`，Win System 与 macOS `07:15:04` GMT / `15:15:04`，Linux `07:19:16` GMT / `15:19:16`；三端统一构建 `2e11a4762cfadb754c867325465bb36973a214ed`；官方尚未发布更新说明。本篇对比 **`3.32.25 → 3.33.23`**；Linux `x86_64` AppImage 为全维度代码级静态 diff 载体，Win/Mac 仅作包身份核验，iOS 不在覆盖范围。）_

- **协议大扩容（Unary RPC `+62`；消息 `+171 / −1`）与守护进程云端会话桥接（`daemon.cjs` `+602,938` B）**
  - 服务数维持 `82`，Unary RPC 增至 `2,811 → 2,873`（`DashboardService +34`、`AuthService +7`、`BackgroundComposerService +7`、`GrokBotService +7/−2`、`GkwService +3`、`AutomationsService +2`、`AiService`/`GrokBotThirdPartyService`/`OriginCiSecretsService`/`XaiUnificationPartnerService` 各 `+1`），`desktop` 消息 `8,758 → 8,928`（唯一删除：`CloudAgentVoiceCall.Hold`），`aiserver.v1` 枚举 `766 → 788`（`+24/−2`）。`daemon.cjs`（源模块 `146 → 170`）新增 `src/cloud-sessions/*`（`10` 模块）、`src/host/cloud-session-{attach,send,title}`、`src/cloud-repositories/*`（github/origin）与 `https://api.origin.cursor.com`，在本地守护进程侧实现云端 `bc-` 会话的 `launch`/`attach`/`send`（`cloudLaunchOf`、`SendAgentHostActionRequest` `delivery=QUEUE`、`attachSession`/`getSessionBlobs`）。
- **登录流重做、消息表情反应、企业面板扩容与 MCP 安全加固**
  - `AuthService` 新增 pending sign-in 生命周期 RPC（`Describe`/`Confirm`/`CompletePendingSignInLink`、挑战状态/重发及接入 Castle 反滥用 `castle_request_token` 的 `ScorePendingSignIn`）、带 `switch_proof` 的多账号切换、`attest_on_request`/`app_attest_required`、`Session` 活跃元数据及 `ViewerContext` 字段重构（`acting_team_id/kind`）。全链路接入 `SetMessageReaction` + `agent_message_reactions`（`workbench.anysphere-ui.js` `+796.8 KB` 表情数据集）、`ServiceAccountBudget`、xAI Profile/Connected Apps、GrokBot 属性墙与消费/ROI、Tailnet 共享设备、混合托管 SCM 仓库、`AgentHostApprovalReasonKind`、MCP URL elicitation（`cursor-mcp` `+4.5 KB`）、`mcp_oauth_desktop_cimd` 以及 `plugin-mcp-host.cjs`（`+15.3 KB`）资源 URL 安全校验（`disallowed_scheme`/`embedded_credentials`）。
- **Linux 主二进制更名（`grokbuild`）、`molten` 模块化拆分与冻结的工具/远控/安全基线**
  - Linux 主二进制更名为 `usr/share/cursor/grokbuild`（`linuxExecutableName: "grokbuild"`，桌面入口/`bin`/`AppRun` 全同步；Electron `43.8.9` / Chromium `150.0.7871.250` `224,775,416` B 逐字节未变）；`molten/engine.cjs`（`−268.7 KB`，拆出 `10` 模块）与 `electron-main/host.cjs`（`−438.0 KB`，拆出 `browser-views.cjs`/`theme-yaml.cjs`/`10` 语言包含 `pt-PT`/`sv`）模块化拆分，移除 `dune-devtools` 与 `@pierre/highlights`；特性开关 `1,126 → 1,139`（`+45` 默认 `false` / `−32`，含原默认 `true` 的 `mcp_input_schema_json` 与 `auth_desktop_dpop_login`）、动态配置 `298 → 305`（`+hybrid_tls_canary_probe_config`）、NLS `14,660 → 14,680`（`+32/−12`）、原生 `file_service`（`spawn crepectl`）/`crepectl` 更新；`ToolCall`（`77`）、`ClientSideToolV2`（`55`）、远控协议、`77` 个 HTTPS 主机、`x-cursor-*`（`29`）、`x-cursor-checksum` 与窗口加固计数全部冻结。

---

## 较早收录版本：3.32.25（2026-12-02）

详细改动见 [cursor/2026-12-02_3.32.25.md](cursor/2026-12-02_3.32.25.md)。_（官方 CDN `Last-Modified`：Win User `2026-12-01 22:02:08` GMT / 北京时间 `2026-12-02 06:02:08`，Win System 与 macOS `22:02:07` GMT / `06:02:07`，Linux `22:06:25` GMT / `06:06:25`；三端统一构建 `d3b7354f6e7809088c6623719f50cfbdf33a048f`；官方尚未发布更新说明。本篇对比 **`3.32.24 → 3.32.25`**；Linux `x86_64` AppImage 为全维度代码级静态 diff 载体，Win/Mac 仅作包身份核验，iOS 不在覆盖范围。）_

- **SSH Askpass 安全重构、Windows DACL 加固与退出日志脱敏（`molten/engine.cjs` `+51,744` B）**
  - 废弃环境变量 `MOLTEN_GLASS_ASKPASS_SECRET` 明文传参，改为受控文件 `MOLTEN_GLASS_ASKPASS_SECRET_FILE`（`O_RDONLY | O_NOFOLLOW` + `fstatSync(fd).isFile()`）+ 16 字节随机 `nonce` + 双向 `HMAC-SHA256`（`crypto.timingSafeEqual`）+ `MAX_REPLY = 64 KiB`。Windows 侧经 PowerShell（`-noprofile -noninteractive`，15 秒超时）强制对 `MG_ASKPASS_DIR` 与命名管道 `MG_ASKPASS_PIPE` 拒绝 `ReparsePoint`、校验 Owner SID、剥离继承 ACL（`SetAccessRuleProtection($true, $false)`）并强断言单条 Allow 规则（`Assert-SingleAllow`）；同步新增 8 项环境变量净化、按 PID 存活清理遗留 `askpass-/ap-<pid>-*` 及守护进程异常退出日志脱敏（`lifecycle/last-exit.json` + 尾 8 行/每行 ≤200 字符，`<|SECRET_TEXT_OMITTED|>` 及 IP/主机/用户擦除）。
- **守护进程系统根证书/代理栈、导入器预算与远端宿主/MCP 修复**
  - `daemon.cjs`（`+7,448` B）新增 `src/net/system-certificates.ts`（独立 `worker_threads` 线程 + 5 秒超时读取 `tls.getCACertificates("system")` 并注入 `tls.setDefaultCACertificates`，失败安全降级）、`routeNodeHttpThroughEnvProxy`（`HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY`）、迁移 spool 批处理上限（`128` blobs / `1 MiB`）与 `outputSuppressionOptions`。`import-process.cjs`（`+18,953` B）引入按 V8 堆缩放的 `CheckpointReadBudget`（`omitForBudget`）、`ENOSPC`/`SQLITE_FULL` 检测、`inFlight` 恢复、反复崩溃会话暂时搁置（`forgetExpiredImporterCrashes`）与 Windows `file://localhost/...` 路径修复（`out/main.js` `−59` B 修复 `state === "done" && remaining !== 0` 误拒续导）。`workbench.desktop`/`glass.main.js`（`+5,350`/`+5,345` B）新增远端扩展宿主 5 分钟 3 次失联熔断（唯一新增 NLS 键 `extensionService.remoteConnectionLossExhausted` + `waitForAgentHostBridgeBounded` 快速失败）与 `checkAllowedToInstall` 拦截分类（`sharedProcessMain.js`/`cliProcessMain.js` 同步引入连带打入 `marked`，各 `+37,491` B）；`molten/plugin-mcp-host.cjs`（`+1,603` B）新增 `applyRestMcpCursorAuthHeader`（匹配 `restMcpHost` 时自动附带 `Bearer <cursorAccessToken>` + `restartCursorHosted`）。
- **协议/开关/工具基线近全冻结与原生二进制微调**
  - 服务（`82`）、Unary RPC（`2,811`）、总方法（`2,951`）、消息（`desktop` `8,758` / `glass` `9,018`）、枚举（`766`/`96`）、特性开关（`1,126`，零翻转）、动态配置（`298`，零默认值变更）、`ToolCall`（`74`）、Electron `43.8.9` / Chromium `150.0.7871.250`、窗口加固计数、`x-cursor-checksum`（`Huf → Vuf`）、`x-cursor-*` 头（`28`）、API 主机与 DPoP/DBSC（`30`/`2`）全部不变；唯一协议字段扩展为 `aiserver.v1.BackgroundComposer + no:91 windows_workspace_root_path`（`cloudWindowsRoot`）。原生二进制更新：`file_service.linux-x64-gnu.node`（`+36,864` B，浅克隆 merge-base 临时目录、`--submodule=diff`、`bare_cleanup.rs`）与 `crepectl`（`+1,984` B，索引 `u32` 偏移边界校验）；归档总文件数 `12,659 → 12,659`（零增删）。

---

## 较早收录版本：3.32.24（2026-12-01）

详细改动见 [cursor/2026-12-01_3.32.24.md](cursor/2026-12-01_3.32.24.md)。_（官方 CDN `Last-Modified`：Win User `2026-11-30 19:48:13` GMT / 北京时间 `2026-12-01 03:48:13`，Win System 与 macOS `19:48:12` GMT / `03:48:12`，Linux `19:52:10` GMT / `03:52:10`；三端统一构建 `35373c21b6adbc9abeeaff77fdc78e2c008ba8a2`；官方尚未发布更新说明。本篇对比 **`3.32.10 → 3.32.24`**；Linux `x86_64` AppImage 为全维度代码级静态 diff 载体，Win/Mac 仅作包身份核验，iOS 不在覆盖范围。）_

- **Grok Build 品牌迁移落地、双轨 CLI 与 Mac 分发信号**
  - `/usr/share/applications/cursor.desktop` 将 `Name=Cursor → Name=Grok Build`（`Exec`/`Icon`/`StartupWMClass`/`cursor-url-handler.desktop` 保留原身份）；`product.json` 将 `displayBrand` 与 `cliCommandName` 翻转为 `grok-build`（`applicationName: "cursor"` / `nameShort: "Cursor"` 不变）；新增逐字节同 `bin/cursor` 的 `usr/share/cursor/bin/grok-build`（`6,117` B）+ 3 份 bash/zsh 补全，扩展 `shellCommandMigration`（`+repaired`/`+repairNeedsPrivileges` 与悬空链接 Repair 提示），macOS 官方 CDN 包名改为 `GrokBuild-darwin-universal.dmg`，并迁移默认关闭的开箱弹窗素材（`−14` 旧 PNG → `grokBuildUnboxing/media/` `+7` 新素材、侧边栏重放键、四卡片含 *"OpenAI models are back alongside Grok, Claude, and more"*、新增 `glass_grok_build_unboxing_via_in_app_ads` 与 `glass_grok_build_unboxing_config` fallback `launch_at: 2026-11-30T00:00:00Z`——开关均默认 `false`）。
- **协议计数冻结（仅 6 条可选字段扩展）与 `+4` 默认 `false` 开关（`1,122 → 1,126`）**
  - 服务数（`82`）、Unary RPC（`2,811`）、总方法数（`2,951`）、消息定义（`desktop` `8,758` / `glass` `9,018`；`aiserver.v1` `6,421`、`agent.v1` `1,141`）与枚举（`766`/`96`）全部冻结。新增字段：`AgentHostTurnOptions.host_fires_turn_hooks`、`SendAgentHostActionRequest.base_history_known_turns`、`glass` 独有 `AgentHostSessionMigrationSourceBegin.{yield_to_turns,lacks_blobs}` 及 `HasSeenAdRequest`/`MarkAdAsSeenRequest.for_auth_id`。新增 4 个默认 `false` 开关（零翻转）：`grok_rebrand_helper_sites_enabled`（bundle 零用点）、`glass_grok_build_unboxing_via_in_app_ads`、`cursor_vscode_db_import_remote`（配套 `out/main.js` `[AgentHostImport]` 远程记账）与 `agent_host_import_lacking_pieces`（配套 `agentHostImportGate.js` + daemon `lacking-pieces.js`）；`out/nls.keys.json` 新增 `+33 / −0` 键（`13,810 → 13,843`），其中 `30` 条为扩展签名拦截解释与操作文案。
- **Bundle 增量、守护进程新模块与冻结的运行时/工具/安全基线**
  - Electron `43.8.9` / Chromium `150.0.7871.250` / VS Code `1.147.0` 未变；`workbench.desktop.main.js` `+98,746` B、`workbench.glass.main.js` `+69,776` B、`out/main.js` `+10,900` B、`daemon.cjs` `+22,213` B（新增 `turn-hooks.js`、`async-event-fanout.js`、`subagent-learned-root.js`、`lacking-pieces.js`、`durable-session-store.js`、`session-catalog-index.js` 等）、`molten` `engine.cjs` `+47,716` B / `host.cjs` `+6,049` B；`cursor-mcp`、`anysphere-ui-automations` 与 `xai-commerce-prepaid` 功能层逐字节相同（`mcpProcessMain.js` `+25` B 重打包）；`ToolCall`、Remote Control（`17` RPC）、`x-cursor-checksum`（`raf → Huf`）、`x-` 头（`14`）、窗口加固、API 端点主机（`21`）与 DPoP/DBSC（`45`/`2`）全部未变。

---

## 较早收录版本：3.32.10（2026-11-26）

详细改动见 [cursor/2026-11-26_3.32.10.md](cursor/2026-11-26_3.32.10.md)。_（官方 CDN `Last-Modified`：Win/macOS `2026-11-26 06:23:54` GMT / 北京时间 `14:23:54`，Linux `06:28:03` GMT / 北京时间 `14:28:03`；三端统一构建 `0d3b96e46ce65af82ed74bc6f14883b33e1a0597`；官方尚未发布更新说明。本篇严格对比 **`3.32.4 → 3.32.10`**，**`3.30.14` 并非对比基线**；Linux `x86_64` AppImage 为全维度代码级静态 diff 载体，Win/Mac 仅作包身份核验。）_

- **Connect-RPC 协议面几乎全冻结，仅 3 条云端语音消息字段扩展（零新 RPC）**
  - 服务数（`82`）、Unary RPC（`2,811`）、总方法数（`2,951`）、消息定义（`6,421`）、`aiserver.v1`/`agent.v1` 枚举（`714`/`95`）与动态配置（`297`）全部未变。唯一协议增量为 3 条既有语音消息的可选/重复字段扩展：`ExecuteCloudAgentVoiceToolRequest`（`+no:5 prefer_steer`、`+no:6 idempotency_key`）、`ExecuteCloudAgentVoiceToolResponse`（`+no:2 message_id`、`+no:3 handover`、`+no:4 parked`）与 `RealtimeVoiceSessionPlan`（`+no:15 situation_brief`、`+no:16 situation_open_ask`、`+no:17 recent_conversation`、`+no:18 keyterms`）。
- **三个默认 `false` 预埋开关（`1,119 → 1,122`）与 `+10` 条 Agents 窗口切换 NLS**
  - 新增 `composer_stored_chat_guard`（新工作台模块 `storedChatGuard.js`，含 `renderer.composer.stored_chat_guard.{conflict,daemon_behind}` 埋点与 `"Chat has newer messages elsewhere"` / `"Continue from the last saved message"` 提示文案）、`cursor_vscode_db_import`（工作台开关表注册，配套守护进程新增 `storage/session/import-lineage.js` + `POST_IMPORT_CHECKPOINT_KEY` 与 `storage/manifest/legacy-migration-provenance.js`，内嵌模块 `2,496 → 2,498`）及 `desktop_windows_unattended_update`（同步至应用存储并接入 `out/main.js`）。`out/nls.messages.json`（`11,998 → 12,008`）新增的 `10` 条文案全部用于 Beta/内置 Agents 窗口重启切换。
- **收敛型 Bundle 增量与冻结的运行时/工具/安全面**
  - Electron `43.8.9` / Chromium `150.0.7871.250` / VS Code `1.147.0` 未变；四个次级 bundle（`mcpProcessMain.js`、`cursor-mcp/dist/main.js`、`workbench.anysphere-ui-automations.js`、`workbench.xai-commerce-prepaid.js`）功能层逐字节相同（仅尾部 37 字节 sourcemap commit 串变化）；`workbench.desktop.main.js` `+52,505` B、`workbench.glass.main.js` `+55,277` B、`out/main.js` `+12,042` B（`827 → 827` 模块引用）、`daemon.cjs` `+35,136` B、`molten` `engine.cjs` `+23,260` B / `host.cjs` `+3,114` B；`ToolCall`（`77`）、Remote Control（`17` 个 RPC、`pairing_proof`）、`x-cursor-checksum`、请求头（`30`）、窗口加固计数及默认 `false` 的 DPoP/DBSC 开关均未变化。

---

## 较早收录版本：3.30.14（2026-11-14）

详细改动见 [cursor/2026-11-14_3.30.14.md](cursor/2026-11-14_3.30.14.md)。_（CDN 发布时间：北京时间 `2026-11-14 04:27` / `2026-11-13 20:27:26` GMT；三端同一生产构建 `5f54c817…`；官方 changelog 尚未收录。）_

- **默认关闭的「Deploy App」在线应用发布（Unary RPC `+1`；特性开关 `+2`；动态配置 `+5`）**
  - 新增全协议唯一新方法 `AppPublishService.getAppsEligibility`（Unary RPC `2,555 → 2,556`，消息 `5,923 → 5,925`）、默认关闭的 `cloud_agent_apps` 与 `glass_deploy_with_cursor_pill`、`glass_apps_growth_config`（部署意图关键词表与云端仓库根 `publish-app` 提示词）、`molten` `apps-publish-CtW5oKQc.js` 发布提案确认流与状态机（`submitting`/`published`/`refused`）及 `dev-server-open.ts`/`preview-card.tsx`/`forwarded-port.ts`，以及 `21` 条桌面 NLS 文案（工程上云时明确排除依赖、构建产物与 `.env` 文件）。
- **守护进程仓库路径 Glob 规则、调用窗口识别与 `SideChatInfo` 子代理字段**
  - `daemon.cjs`（`+4.2 KB`）新增 `../local-exec/dist/services/team-repo-rules.js`，将 `getTeamRepos()` 团队黑白名单从整仓 URL 匹配细化为默认阻断（fail-closed）的 `{url, patterns[]}` Glob 规则（`picomatch` `{dot: true}` + `2,048` 项 LRU 缓存、支持 `*` 通配仓与 `org-*` URL 通配、`inCursorDataDir` 豁免），并新增 `src/identity/caller-window.ts`（解析 `x-cursor-client-layout` / `x-cursor-glass-renderer` 标记 `isGlassRoot`）、`SideChatInfo.subagent_type`（`no:3`）及 MCP placement 路由错误分类（`needs_auth`/`not_reachable`/`tool_not_found`）。
- **主进程 `grokConfigFiles.js`、Electron `43.8.9` 升级与冻结的工具/远控/安全面**
  - `out/main.js` 新增跨平台模块 `grokConfigFiles.js` 读取 `GROK_HOME` 或 `~/.grok/{managed_config,config,requirements}.toml`、校验 `trace_upload_credentials_file`（绝对路径且 `≤64 KB`）并支持提交 Grok 反馈；三端同步升级 Electron `43.8.4 → 43.8.9`（重编 `@parcel/watcher` 与 `tree-sitter`），`agent.v1.ToolCall`、`mcpProcessMain.js`、`cursor-mcp`、Remote Control（`17` + `59` RPC、`pairing_proof`）、`x-cursor-checksum` 与窗口加固计数均零变化。

---

## 较早收录版本：3.30.8（2026-11-12）

详细改动见 [cursor/2026-11-12_3.30.8.md](cursor/2026-11-12_3.30.8.md)。_（安装包发布时间：Win/macOS 北京时间 `2026-11-12 06:23`，Linux 北京时间 `2026-11-12 10:26`；三端同一生产构建 `4a44c846…`；官方 changelog 尚未收录。）_

- **协议与后台安全治理扩张（Unary RPC `+111`；消息 `+200`）**
  - `DashboardService` 新增 `56` 个 RPC（Step-Up 二次认证、第三方 OAuth 应用全生命周期、`staff*` API Key 盘点、成员会话吊销、Grok 积分包计费与 Sand 出站/预算控制）；`GrokBotService` 新增 `48` 个 RPC（日历流式监听、购物车、试穿、短信绑定，配合默认关闭的 `glass_grok_build_unboxing` *"Cursor is now Grok Build"* 弹窗）；新增 QUIC 探测 `https://cursor-cdn.com/cdn-cgi/trace` 与 `voiceCallReachability.js`（`https://api.x.ai/v1/realtime`）。
- **智能体工具面与客户端 MCP 策略落地**
  - `agent.v1.ToolCall`（`72 → 74`）新增 `manage_access_tool_call`（`no:95`）与服务端下发代码兜底 `execute_tool_call`（`no:1000`，含 `rejected` 拒绝分支）；客户端新增 `McpError.policy_blocked_reason` + `mcpSurfaceAccess.js` + `mcpRepoScope.js` 落地管理员 MCP 黑白名单与跨 Worktree 状态共享；`mcpProcessMain.js` 新增 OAuth discovery `429`/`503` 退避、禁用 V8 编译缓存与备用 PowerShell 预热池，新增 `McpSuccess.mcp_app_document`、`mcp_event` 自动化触发器与 `kalshi` 连接器（移除旧 Outlook/OneDrive/Teams 屏蔽集合）。
- **远控 `pairing_proof`、`molten` Worker 与主进程加固**
  - `TrustControllerRequest` / `PendingControllerApproval` 新增 P-256 `pairing_proof` 配对证明，`AgentHostService` 扩充 `10` 个方法（`RestoreFileCheckpoints`、`ListMcpServers`、`UpdateMcpServer`、会话归档/置顶/未读及 `WatchDaemonReports`）；`molten` 新增 `ai-tracking-worker.cjs`（本地 SQLite `~/.cursor/ai-tracking/ai-code-tracking.db`），主进程新增 `27` 个模块涵盖 `airlockEngine.js`（Docker/Podman）+ `admitOrbitAirlockLocalTurn`、守护进程 `--environment-file` 严格校验后即读即删及 `6` 个空闲更新重启模块。

---

## 近期架构基线版本：3.28.7（2026-11-03）

详细改动见 [cursor/2026-11-03_3.28.7.md](cursor/2026-11-03_3.28.7.md)。

### 版本概览

Cursor Desktop `3.28.7`（commit `25b52e7`，基于 VS Code `1.128.0`）采用双工作台包架构（经典 IDE `workbench.desktop.main.js` 与独立 **Agents / Glass** 窗口 `workbench.glass.main.js`），由云端承载智能体主循环并向本地派发 **70+ 种强类型 `agent.v1.ToolCall` 客户端工具**，通过基于 ECDSA P-256 DPoP 密钥证明与 6 位配对码挑战签名的 HTTP/2 Connect 双向出站隧道（`aiserver.v1.RemoteAgentHostPresenceService`）实现 **Remote Control（「Steer from Phone」手机远程控本机）**，并延续 `3.24.x` 引入的独立 Electron `utilityProcess` MCP 沙箱宿主架构（详见 [cursor/2026-10-09_3.24.12.md](cursor/2026-10-09_3.24.12.md)）。

### Remote Control 出站中继隧道与密码学配对机制

- **「推理上云、工具留本机」混合执行模型**：
  - 在 Agents 窗口开启 Remote Control 后，智能体会话循环迁移至 Cursor 云端运行，而文件读写、Ripgrep 搜索与终端命令仍经出站隧道回落至用户本机执行，无需开放任何入站端口或 P2P 打洞；支持开启防休眠（`Keep this computer awake`）及一键将本地会话迁移至云端虚拟机（`Move to Cloud`）。
- **`aiserver.v1.RemoteAgentHostPresenceService`（17 个 Connect-RPC 方法）**：
  - 客户端主动向 `https://api2.cursor.sh` 建立 `ConnectTarget` HTTP/2 Connect 持久双向流，复用承载反向工具调用、Git 状态同步、主机注册、心跳续租、配对审批与唤醒在线状态管理。
- **ECDSA P-256 主机密钥、`x-cursor-agent-host-proof` DPoP 证明与 6 位配对码**：
  - 本机生成持久化 ECDSA P-256 密钥对并经 Electron `safeStorage`（前缀 `cursor-safe-storage:v1:`）加密存储，每次隧道与在线状态请求均签发短期 DPoP 风格 JWT 写入 `x-cursor-agent-host-proof` 请求头。
  - 手机控制端配对时展示 6 位字母数字配对码，对移动端会话与本机公钥执行挑战签名绑定。

### 网络拓扑、桌面登录流与移动端会话契约

- **多域名服务分工（`aiserver.v1.*` 与 `origin.v1.*`）**：
  - 常规 Connect-RPC 默认发往 `api2.cursor.sh`；Cursor Tab 补全与指标走 `api3.cursor.sh` 及区域节点 `api4.cursor.sh`；按隐私模式分流的 Agent 流式请求走 `agent*.api5.cursor.sh`；代码库索引与遥测走带独立 `repo42AuthToken` 的 `repo42.cursor.sh`；云端 Agent、沙箱 SCM 与托管 `cursor-origin` MCP（`https://api.origin.cursor.com/mcp`）走 `api.origin.cursor.com`；认证走 `prod.authentication.cursor.sh` 与 `authenticator.cursor.sh`。
- **Challenge/Verifier 轮询登录与自定义请求头**：
  - 桌面端登录拉起 `/loginDeepControl?challenge=...&uuid=...`（Agents 窗口附加 `&surface=glass`）并以 500 ms 间隔轮询 `/auth/poll`（辅以 `cursor://cursorAuth` 深链兜底），签发的标准三段式 JWT 存入 `safeStorage`。
  - 统一通过 `setCommonHeaders` 注入 `x-cursor-checksum`（链式 XOR 混淆时间戳 + `machineId` + 网卡 MAC 的 SHA-256）、`x-cursor-client-version`、`x-cursor-client-layout`、`x-cursor-glass-renderer`、`x-ghost-mode` 及企业策略头 `x-cursor-mdm-signin-policy`。
- **移动端会话与 iOS 灵动岛协议契约**：
  - 协议层共享 `aiserver.v1.AuthService` 的 5 个移动端专属会话 RPC（`CreateMobileSession`、`UpgradeMobileSession`、`RefreshMobileSession`、`RevokeMobileSessionFamily`、`ConvertMobileSessionToRefreshPair`）以及 `SyncLiveActivity` 与 `/api/auth/registerPushNotificationToken`，支撑官方 iOS 客户端（`co.anysphere.cursor`，要求 `iOS 26.0+`）最多同时在锁屏/灵动岛追踪 8 个并行 Agent。

### 三代并存的客户端内置工具体系（70+ 工具）

- **`agent.v1.ToolCall` 强类型联合体与 `ClientSideToolV2` 兼容层**：
  - 完整覆盖文件与检索（`read_file_v2`、`edit_file_v2` / `apply_patch`、`delete_file`、`list_dir_v2`、`ripgrep_raw_search`、`glob_file_search`、`semantic_search_full`、`read_lints`）、受 `@anysphere/sandbox-helper`（及 Linux `cursor-sandbox-apparmor`）沙箱保护的 `run_terminal_command_v2`、多子代理集群与后台任务编排、`write_canvas` 交互画布、PR **Code Tour** 代码导览、`computer_use` 及 `mcp_tool_call` / `get_mcp_tools`。
  - 内置 `PromptContextUsageTree` 分层统计系统提示词、规则、文件与工具结果的上下文 Token 消耗。

---

## 近期架构基线版本：3.24.12（2026-10-09）

详细改动见 [cursor/2026-10-09_3.24.12.md](cursor/2026-10-09_3.24.12.md)。

### 版本概览

Cursor Desktop `3.24.12` 奠定了 Cursor 3.x 的多进程 MCP（Model Context Protocol）核心架构：外部 MCP 服务器统一交由独立的 Electron `utilityProcess`（`out/vs/code/electron-utility/mcpProcess/mcpProcessMain.js`）托管并结合 `@anysphere/sandbox-helper` 实施沙箱隔离；同时通过内部扩展通道 `mcp-provider://` 在进程内原生提供 `cursor-ide-browser`（16 个工具）与 `cursor-computer-use`（17 个工具）两大官方自动化服务。

### 独立 `utilityProcess` MCP 宿主与协议握手

- **辅助进程隔离与沙箱化子进程派生**：
  - 主进程拉起共享的 `mcpProcessMain.js`（Electron `utilityProcess`），通过 IPC 与各工作台窗口通信。
  - 基于 `@modelcontextprotocol/sdk@1.25.1` 支持三种客户端传输：`StdioClientTransport`（按策略调用 `@anysphere/sandbox-helper` 施加文件与网络沙箱）、`StreamableHTTPClientTransport`（默认开启旧版 SSE 自动降级与 404 会话墓碑机制）以及 `SSEClientTransport`。
- **协议版本协商与 MCP Apps 交互式 UI 扩展**：
  - `initialize` 固定请求 `protocolVersion: "2025-11-25"`、`clientInfo: { name: "cursor-vscode", version: "1.0.0" }`（HTTP 传输 `User-Agent` 携带真实 `Cursor/<version> (<platform> <arch>)`），声明能力 `{ elicitation: { form: {} }, roots: { listChanged: false }, extensions: { "io.modelcontextprotocol/ui": { mimeTypes: ["text/html;profile=mcp-app"] } } }`（刻意不开放 `sampling/createMessage`）。
  - 自动翻页拉取全部 `tools/list`（`nextCursor`），支持基于 `_meta.progressToken` 的进度超时重置，并在大文本结果超阈值时自动落盘替换为文件路径摘要。

### `mcp.json` 配置体系、OAuth 2.1 认证与安全审批

- **六层配置合并与跨端自动发现**：
  - 按优先级合并 `default`、`~/.cursor/mcp.json`（写入自动 `chmod 0600`）、`<workspaceFolder>/.cursor/mcp.json`、扩展注册、插件与 `mcp-provider://`，并支持通过 `chat.mcp.discovery.enabled` 自动发现 `<folder>/.vscode/mcp.json`、Claude Desktop `claude_desktop_config.json` 与 Windsurf `mcp_config.json`（默认标记为未信任，首次调用强制弹窗确认）。
  - 运行时支持 JSONC 注释与尾逗号容错，提供 `${ENV:-default}` 与 VS Code `${workspaceFolder}` / `${userHome}` / `${command:...}` 双阶段变量插值；`stdio` 分支支持 `{command, args, env, envFile, enabledTools}`，远程分支支持 `{url, headers, auth: {CLIENT_ID, CLIENT_SECRET, scopes}, placement: "server" | "client", enabledTools}`。
- **OAuth 2.1 自动发现与托管 REST-MCP**：
  - 支持读取 `.well-known/oauth-protected-resource` 元数据（含 `cursor_client_id`、`cursor_backend_only_token_exchange` 等扩展字段）、内置 Google Workspace / Slack / Shopify / HubSpot / X 等静态 OAuth 配置，监听 `cursor://anysphere.cursor-mcp/oauth/return` 与本地回环端口回调，并对 `https://api.cursor.com/rest-mcp/<provider>/mcp` 及内置 `cursor-origin` 自动注入 `x-cursor-auth` 鉴权头。
- **项目级配置哈希重审批与权限白名单**：
  - 对项目级 `.cursor/mcp.json` 条目计算 16 位配置哈希（`<identifier>:<hash16>` 存入 `approvedProjectMcpServers`），仓库内配置一旦变更立即自动禁用并要求用户重新审批。
  - `ComposerDecisionsService` 综合评估 `composerState.mcpAllowedTools`（支持 `*` 通配符的 `serverId:toolName`）、`permissions.json`（自动将导入的 `mcp__server__tool` 转换为 `MCP:<toolName>`）、`cursor/requiresConfirmation` 注解与企业级 `allowedMcpConfiguration` 策略；在 `agent.v1.AgentRunRequest` 中以 `${serverIdentifier}-${toolName}` 命名打包 `McpToolDefinition`。

### 内置官方扩展 MCP 服务

- **`cursor-ide-browser`（16 个 `browser_*` 工具 + CDP）**：
  - 通过 `mcp-provider://cursor-ide-browser` 进程内注册，提供页面导航（`browser_navigate`、`browser_navigate_back`、`browser_reload`）、状态观测（`browser_snapshot`、`browser_take_screenshot`、`browser_console_messages`、`browser_network_requests`）、交互控制（`browser_click`、`browser_type`、`browser_hover`、`browser_drag`、`browser_select_option`、`browser_press_key`、`browser_wait_for`、`browser_resize`）与标签页管理（`browser_tabs`）。
- **`cursor-computer-use`（17 个 `computer_*` 工具，支持 macOS 与 Windows）**：
  - 通过 `mcp-provider://cursor-computer-use` 进程内注册，提供涵盖屏幕/窗口截图、光标移动、单双击/右键/中键、拖拽、滚动、文本输入、组合快捷键、光标坐标查询与等待同步的 17 项原生桌面操控工具。
