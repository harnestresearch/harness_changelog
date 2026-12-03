# ChatGPT / Codex 最新版本改动

[English](../codex.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](full/codex.md)

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 421 个统一版本索引（`26.x` 桌面端 213 个 + `1.x` 移动端及早期 macOS 208 个）见 [codex/README.md](codex/README.md)。

## 最新 macOS / Linux 桌面版：26.1123.92249（macOS / Linux，2026-12-02）

核心亮点见 [codex/2026-12-02_26.1123.92249.md](codex/2026-12-02_26.1123.92249.md)，完整技术细节见 [full/codex/2026-12-02_26.1123.92249.md](full/codex/2026-12-02_26.1123.92249.md)。_（官方 macOS Sparkle `appcast.xml` `pubDate`：`2026-12-02 10:29:06 UTC` / 北京时间 `18:29:06`，构建号 `32874`，`arm64`，最低 macOS `13.0`；Ubuntu/Linux APT `latest` `.deb`：北京时间 `2026-12-02 18:30:12`，HTTP `Last-Modified` `10:29:27 GMT`，`amd64`；官方未发布更新说明。基于官方 macOS `arm64` `.zip`［raw-message Ed25519 Sparkle 验签通过］与 Linux `amd64` `.deb`［`92249` 通过 `gpgv` `InRelease` → `Packages` 校验链，`91003` 基线经 APT 池版本化直链回补］严格对比 `26.1123.91003`［`32706`］→ `26.1123.92249`［`32874`］的静态差分；Linux `26.1111.21308` 与 `26.1123.91003` 间版本未单独收录。Windows `windows-store-update.json` 已切至 `26.1123.12889.0` / `92249`，但版本化 MSIX CDN 直链均 `404`、固定入口仍 `26.1120.6357.0`。未运行任何包体，未做完整 `codesign` 与公证校验，静态接线不代表服务端已放量。）_

- **Dot CUA 确认策略接线（静态接线，macOS & Linux 同步）**：主 bundle `early-bootstrap-916`（`+254` B，两版双平台逐字节同哈希）在 `dot_cua_captcha_policy` 之外新增第二个 Statsig 动态配置 `dot_cua_confirmation_policy.text`，配套 `cua_node` 新增 `append_dot_policy`（`@oai/cua` `0.2.8 → 0.2.9`、`@oai/cua-repl` `0.1.6 → 0.1.8`）向 `cua.core` / `cua.browser.*` 文档注入确认策略文本，豁免 `gpt-next` 模型并将策略查找范围扩展至 `aeon` 产品 SKU。
- **`/dots` 深链新增可选 `message_id` 与移除 `codex/desktopIabPreview`**：入口 `early-bootstrap.js`（`+462` B）为严格校验的 `https://chatgpt.com/dots?id=…` 解析器新增 `{id, messageId?}` Zod 校验，并将同一 Schema 同步注入三个本地 Worker（`chat-search`、`sqlite-writer`、`thread-catalog-entry`，各 `+81` B）；同时从 `browser-service.mjs` / `browser-service-core.mjs` 移除 `codex/desktopIabPreview`。
- **小补丁步进（`5.3` MB 增量包），引擎、运行时、渲染端语义与 MCP 零变化**：双端全包文件均零增删（macOS `3,240` 中 `139` 变，Linux `2,827` 中 `28` 变），Codex CLI（`0.173.0-alpha.4.1`）与 Chromium（`158.0.8127.89`，Linux Electron 主二进制逐字节不变）均无升级，首次在 Linux 端取证确认双 ASAR（`app.asar` + `webview.asar`）拆分，渲染端主 chunk IPC/RPC/gate/persist/遥测集合、全部 `65` 语种、模型 slug 与 MCP 工具面均零变化。

---

## 上一 macOS 桌面版：26.1123.91003（macOS，2026-12-02）

核心亮点见 [codex/2026-12-02_26.1123.91003.md](codex/2026-12-02_26.1123.91003.md)，完整技术细节见 [full/codex/2026-12-02_26.1123.91003.md](full/codex/2026-12-02_26.1123.91003.md)。_（官方 macOS Sparkle `appcast.xml` `pubDate`：`2026-12-02 01:08:26 UTC` / 北京时间 `09:08:26`；构建号 `32706`，`arm64`，最低 macOS `13.0`；官方未发布更新说明。基于官方 macOS `arm64` `.zip` 严格对比 `26.1120.50957`［`30866`］→ `26.1123.91003`［`32706`］的静态差分，raw-message Ed25519 Sparkle 验签通过；`26.1111.21308` 与 `26.1120.50957` 之间的中间 macOS 版本未收录于本仓库，`26.1111.21308` 并非对比基线。Windows `windows-store-update.json` 已切至 `91003` 线［`26.1123.12123.0`，MSIX 尚未分析］，Linux APT `dists/stable` 仍停留在 `26.1120.50957`。未运行任何包体，未做完整 `codesign` 与公证校验，静态接线不代表服务端已放量。）_

- **ASAR 归档拆分（`app.asar` + 新增 `webview.asar`）**：将渲染端 `14,532` 个文件整体从 `Resources/app.asar`（`402.8` MB → `25.4` MB，`−93.7%`）迁入独立 `Resources/webview.asar`（`374.5` MB），并将 `Info.plist` 的 `ElectronAsarIntegrity` 扩展为双条目（`Resources/app.asar` + `Resources/webview.asar`），`11,943` 个 `webview/` 同路径文件中 `11,941` 个字节级不变。
- **Codex 引擎跨整版升级（`0.171.0-alpha.13.2` → `0.173.0-alpha.4.1`）与 Chromium `158.0.8127.89` 零升级**：内置 `aarch64-apple-darwin` Codex CLI 引擎跳过 `0.172.x` 升至 `0.173.0-alpha.4.1`（`−8.4` MB），同步重编 `codex-code-mode-host`、`rg` 与 GStreamer 语音宿主栈；Chromium 保持 `158.0.8127.89` 不变（同版重编重签 framework），并移除旧图标 `app.icns` 与 `icon-chatgpt.icns`。
- **空闲自动更新门控、客户端会话生命周期、`gpt-instant-fallback` 与 MCP 零增减**：新增 `codex_desktop_idle_updates_default_on`、`idle-update-installer`、跨平台 `app-update-observed`（取代 `windows-update-observed`）、`client-session` 生命周期/遥测族、听写会话、`hosted-git-chunked-output`、`worktree_snapshot`、受管 fetch 中继追踪请求头（`cf-ray`、`x-oai-request-id`、`x-request-id`）、渲染端主 chunk（`+14.9%`，含 `artifact-shared-pages`、`app-connect-mfa-requirement`、`genui_widget_voice_session`、`codex-statsig-bootstrap-v1`/`hast-ops-v1`）及唯一新增模型 slug `gpt-instant-fallback`（`68 → 69`）；移除 `codex-app-server-custom-sections`、`dictation-keys` 与全 `65` 语种菜单项 `copy-conversation-path`；MCP 工具面（装配窗口、IPC/RPC 集合、5 个插件 `.mcp.json` 与引擎内置工具名）**零增减**。

---

## 最新 Android 版：1.2026.328（Android，2026-11-28 Play）

核心亮点见 [codex/2026-11-28_android-1.2026.328.md](codex/2026-11-28_android-1.2026.328.md)，完整技术细节见 [full/codex/2026-11-28_android-1.2026.328.md](full/codex/2026-11-28_android-1.2026.328.md)。_（Google Play 美区确认 `1.2026.328`，显示 `"Updated on Nov 27, 2026"`、内嵌时间戳 `1795802002` = 北京时间 `2026-11-28 01:53:22`；APKPure 归档日 `2026-11-28`，对比 `1.2026.321` / `2632129`；Play 无 What's New，官方更新日志无 Android 条目。仅限 `base` + `arm64_v8a` + `en` + `mdpi` 四 split 归档样本只读静态对比，不含 iOS、桌面端与 `314 → 321`，未运行 APK、未做 `apksigner` 完整 RSA 密码学验签，客户端静态就绪不代表线上已开放。）_

- **Android Executor 换挡（`OfflineRelay` + 插件权限）与 MCP `2026-07-28` 追平桌面端**：成批移除旧 `codex.exec_server.relay.v1.*`（7 个 Relay protobuf）、`[mcp_servers.android_native]`、`/android-executor/mcp`、`/executor-relay`、`/flora/cca/executor` 与 `/system/bin/sh`，换入 `OfflineRelay`、`MCP-Protocol-Version`/`Mcp-Method`/`Mcp-Name` 请求头、`openai/elicitation`、`RmcpEnvironmentId` 与 `android_phone_plugin_ids`；MCP 协议版本首次新增 `2026-07-28`（追平桌面引擎），app-server RPC 新增 `thread/reverted`（`91 → 92`）。
- **Codex Computer Use（远程桌面 / 云电脑接管）首次全面上安卓**：新增 3 项 `CodexComputerUse*` protobuf 事件与 14 个枚举类（区分 `NOVNC`/`WEBRTC` 传输与 `DOTS`/`WORK` 体验），配套云电脑休眠/主人唤醒异常类、`/messaging/rooms/{room_id}/browser-activity`、`CalpicoBrowserActivity*` UI 组件、指针资源与 `"Take control"` / `"Return control"` / `"Only the owner can wake this computer."` 等全套接管文案。
- **Maltese 媒体播放落地、Passkey 预查与 Valdi 原生能力扩展**：`chatgpt_maltese.valdimodule` 由 `529 B` 扩至解压后 `60.8 KB` 并落地 11 个 DEX 类（内嵌音频播放与 Handoff）；新增系统权限 `CREDENTIAL_MANAGER_QUERY_CANDIDATE_CREDENTIALS`（`87 → 88`）接入 `PrepareGetCredentialResponse` 预查 Passkey 并协同 ChatGPT Passwords / 1Password；`chatgpt_finance_connections` 扩容 `+355.3 KB`，Valdi 新增硬件密钥库、原生二维码扫描、`chatgpt_followups` 与 `dil_plot` 绘图几何（`libopenai_xplat_export.so` `+153.9 KB`），同步接线 `/health` 深链、Dots V2 语音即时建链与 AI 代拨免责、图内文字编辑/Sketch/Image Checkout 及高校计划（`gpt-*` 模型 slug `9 ↔ 9` 零增减，DEX 另增 `6 Astra` 与独立 `6 Sol` 短标签）。

---

## 最新 Windows 桌面版：26.1111.2228.0（Windows，2026-11-14）

核心亮点见 [codex/2026-11-14_26.1111.2228.0.md](codex/2026-11-14_26.1111.2228.0.md)，完整技术细节见 [full/codex/2026-11-14_26.1111.2228.0.md](full/codex/2026-11-14_26.1111.2228.0.md)。_（官方 CDN MSIX `Last-Modified`：`2026-11-14`，Microsoft Store 前台上架时间戳未确认；Store MSIX `26.1106.6628.0 → 26.1111.2228.0` 内部映射跨平台构建线 `26.1106.51428 → 26.1111.21308` / 构建号 `26605 → 27194`。仅限双官方 MSIX 静态解包对比，未安装 Windows 客户端、未做运行时或 MCP 握手验证。）_

- **MSIX 清单开机自启默认值调整（`Enabled="true"` → `"false"`）**：`AppxManifest.xml` 中 `<uap5:StartupTask TaskId="App">` 声明默认值由 `Enabled="true"` 改为 `Enabled="false"`（仅为清单默认值变化，实际安装/升级行为未经验证）。
- **Codex 引擎 `0.169.0-alpha.11.1`、Chromium `157.0.8103.78` 与 MCP Apps 预加载层**：原生 `codex.exe` 与随包 WSL Linux ELF `codex` 引擎版本串升至 `0.169.0-alpha.11.1`，Chromium 升至 `157.0.8103.78` 并重编原生模块、新增 `shared-texture.node`；扩容 `sandbox-preload.js`（Web Worker RPC 与结构化克隆序列化），新增 `application-websocket-preload.js`、`mcp-app-permission-declarations-v2` 及 `cua_node` Windows `window3` 自动化 API；渲染端 95 个 MCP 工具名与 8 个插件 `.mcp.json` 零增减（未验证全部 95 个接口语义及实时握手）。
- **技能导入、云端预览、Worktree 等门控与字符串同步（静态门控/字符串证据）**：主进程与主 UI bundle 同步引入 `claude-code-local-skills` / `codex-app-synced-skill-import`、`codex_desktop_cloud_previews`、`codex_app_worktrees`、`mcp_lazy_stdio_startup`、自动化收件箱已读操作、停止轮次确认、Spaces 缩略图、2026-11 批次连接器标识、College Plan / Birthday 深链路由、Quartz 图标及内联 SVG 启动流光屏（门控与字符串在场不代表已向用户开放）。

---

## 其他平台近期重点版本

- **Desktop（Linux / macOS）`26.1111.21308`（2026-11-13）** — [精简版](codex/2026-11-13_26.1111.21308.md) · [完整详情](full/codex/2026-11-13_26.1111.21308.md)
  - 支持导入 Claude Code 与 Cursor 自定义技能、上线云端预览与新版 Git Worktree 设置流、自动化运行收件箱、停止轮次确认、全局搜索与 Spaces、MCP 应用多线程与细粒度权限，以及本地 MCP 懒启动。
- **Desktop（macOS / Linux）`26.1106.51428`（2026-11-11）** — [精简版](codex/2026-11-11_26.1106.51428.md) · [完整详情](full/codex/2026-11-11_26.1106.51428.md)
  - 支持多账号管理与无缝工作区切换过渡屏、Code Review 置顶与最近 PR 记忆、Pages 多人协作文档、图片内文字直接编辑、宽屏交互图表与 `gpt-5-t-mini` 模型。
- **Desktop（Linux / macOS）`26.1103.60933`（2026-11-09）** — [精简版](codex/2026-11-09_26.1103.60933.md) · [完整详情](full/codex/2026-11-09_26.1103.60933.md)
  - 修复多账号快速切换时的侧栏状态串写问题，细化企业策略禁用输入框原因提示，支持回复文字批注与选中 Page 作为上下文，并为删除会话增加确认提示。
- **Android `1.2026.314`（2026-11-16 APKPure 归档）** — [精简版](codex/2026-11-16_android-1.2026.314.md) · [完整详情](full/codex/2026-11-16_android-1.2026.314.md)
  - 引入 `RmcpHttp2Server`、Netty `4.1.140.Final` 与签名 RMCP grant 字符串、MCP Discovery/Skills 类型、`thread/delete` RPC 与移动端 Codex Remote 组件串，新增 `CALL_PHONE`/`FOREGROUND_SERVICE_MEDIA_PLAYBACK` 权限、`DeviceNotificationListener`/`ReadAloudPlaybackService` 及扫码登录、Wallet/比价/Learning/`"dot"` 静态模块。
- **Android `1.2026.300`（2026-10-31）** — [精简版](codex/2026-10-31_android-1.2026.300.md) · [完整详情](full/codex/2026-10-31_android-1.2026.300.md)
  - 支持将 Android 手机配对挂载为 Codex 加密远程执行环境并弹出移动端交互式授权确认框，同时上线 Health Connect 健康数据接入、购物助手卡片、浏览器登录接力与 1Password / 验证码自动填充。
