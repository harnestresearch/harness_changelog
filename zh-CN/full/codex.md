# ChatGPT / Codex 最新版本改动

[English](../../full/codex.md) | 简体中文 · [精简版 (Highlight)](../codex.md) | **完整详情 (Full Detail)**

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 421 个统一版本索引（`26.x` 桌面端 213 个 + `1.x` 移动端及早期 macOS 208 个）见 [codex/README.md](codex/README.md)。

## Desktop 最新 macOS / Linux 版：26.1123.92249（macOS / Linux，2026-12-02）

详细改动见 [codex/2026-12-02_26.1123.92249.md](codex/2026-12-02_26.1123.92249.md)。_（基于官方 macOS `arm64` `.zip`［`654,174,868 → 654,272,830` B，`+0.01%`，SHA-256 `a67e5722…`，raw-message Ed25519 Sparkle 验签通过，`32874-32706` 增量包仅 `5.3` MB］与 Ubuntu/Debian `amd64` `.deb`［`498,451,430 → 498,642,490` B，`+0.04%`，SHA-256 `9fed7f04…`，`92249` 通过 `gpgv` `InRelease` → `Packages` 验签链，`91003` 基线经 APT 池版本化直链回补］严格对比 `26.1123.91003`［`32706`］→ `26.1123.92249`［`32874`］；macOS `pubDate` `2026-12-02 10:29:06 UTC` / 北京时间 `18:29:06`，Linux `latest` 北京时间 `18:30:12`；官方未发布更新说明。Windows `windows-store-update.json` 已指向 `26.1123.12889.0` / `26.1123.92249`，但 `26.1123.*` 版本化 MSIX 直链均 `404`、固定入口仍 `26.1120.6357.0`；未做完整 `codesign`/公证校验及运行时验证。）_

- **Dot CUA 确认策略（`dot_cua_confirmation_policy` / `append_dot_policy`）与 `/dots` `message_id`**
  - 主 bundle `early-bootstrap-916`（`4,598,555 → 4,598,809` B，`+254` B；**两版双平台逐字节同哈希**，分块哈希 `2db3a1aa932649b6 → a10132c76362bf99`、SHA-256 `6d8bbb2c… → 8cf69aec…`）`ipc`/`rpc`/`gate`/`persist`/`slug`/`kebab` 全等，仅 `grpc_event` 新增 `+1` `dot_cua_confirmation_policy`，CUA REPL 确认策略 JSON 组包新增读取 `dot_cua_confirmation_policy.text`（复用 NUL 守卫与 `≤20` KB 上限清洗）；`cua_node`（`@oai/cua` `0.2.8 → 0.2.9`、`@oai/cua-repl` `0.1.6 → 0.1.8`）在 `create_documentation.js` / `create_bootstrap_emitter.js` / `types.d.ts` 落地 `append_dot_policy(core, request_meta)`，豁免 `gpt-next` 模型并将确认策略查找范围扩展至 `aeon` `product_sku`。
  - 入口 `early-bootstrap.js`（`623,633 → 624,095` B，`+462` B）在严格校验的 `https://chatgpt.com/dots?id=…` 解析器中新增可选 `message_id`（Zod `{id, messageId?}`，`grpc_event` +`message_id` ×3），`3` 个稳定名 Worker（`chat-search`、`sqlite-writer`、`thread-catalog-entry`）各精确 `+81` B 同步注入同一 Schema；`browser-service.mjs`（`+232` B）/ `browser-service-core.mjs`（`+232` B）移除 `codex/desktopIabPreview`。
- **引擎/运行时/渲染端/MCP 零语义变化与双端文件总账**
  - Codex CLI 引擎（`0.173.0-alpha.4.1`）在 macOS（`290,115,168` B，SHA-256 `07d2b5b3…`）与 Linux（`302,656,696` B，SHA-256 `d4ecbfd7…`；`codex-code-mode-host` `62,282,264` B 不变）均逐字节不变；Chromium 维持 `158.0.8127.89`，Linux `usr/lib/chatgpt/ChatGPT` 与 `cua_node` 原生件逐字节不变，直接旁证 macOS `Codex Framework` 及原生件变化属例行重签。
  - Linux 首次取证确认双 ASAR 拆分（`webview.asar` `370,386,625 → 370,637,934` B；双端 `app.asar` 均精确 `+1,652` B）；渲染端主 chunk `400187`（双端均 `−3,737` B）`ipc`/`rpc`/`gate`/`date`/`slug`/`persist`/`grpc_event` 集合严格全等（`kebab` 仅 `−3` CSS 工具类），`65/65` 语种与全树模型 slug（`70 ↔ 70`）零变化，MCP 工具面（`5` 个 `.mcp.json` 未变动）零增减，全包总账双端均**零增删**（macOS `3,240 → 3,240`、`139` 变；Linux `2,827 → 2,827`、`28` 变且全部位于 `resources/`）。

---

## Desktop 上一 macOS 版：26.1123.91003（macOS，2026-12-02）

详细改动见 [codex/2026-12-02_26.1123.91003.md](codex/2026-12-02_26.1123.91003.md)。_（基于官方 macOS `arm64` `.zip` 严格对比 `26.1120.50957`［`30866`，`662,370,089` B，SHA-256 `2c16671f…`］→ `26.1123.91003`［`32706`，`654,174,868` B，`−1.2%`，SHA-256 `3de6412f…`］；Sparkle `appcast.xml` `pubDate` `2026-12-02 01:08:26 UTC` / 北京时间 `09:08:26`，经 `SUPublicEDKey` 通过 raw-message Ed25519 全文件验签，离线 CMS 签名身份同 `OpenAI OpCo, LLC (2DC432GLL2)`；官方未发布更新说明。`26.1111.21308` 与 `26.1120.50957` 间的中间 macOS 版本未收录，`26.1111.21308` 非基线。Windows `windows-store-update.json` 已指向 `26.1123.12123.0` / `26.1123.91003`［MSIX 未取证］，Linux APT `dists/stable` 仍为 `26.1120.50957`，本次缺失 `91003` 跨平台同哈希锚定；未做完整 `codesign`/公证校验及运行时验证。）_

- **ASAR 架构拆分（`app.asar` + `webview.asar`）与 Codex 引擎跨整版升级（`0.171.0-alpha.13.2 → 0.173.0-alpha.4.1`）**
  - 将渲染端 `14,532` 个文件从 `Resources/app.asar`（`402,834,301` B → `25,384,933` B，`−93.7%`，`15,607 → 773` 文件）迁入新增 `Resources/webview.asar`（`374,521,443` B，SHA-256 `8e36d10c…`，双 ASAR 合计 `−0.7%`），`Contents/Info.plist` 的 `ElectronAsarIntegrity` 扩展为双条目（`Resources/app.asar` + `Resources/webview.asar`），`package.json` 新增 `"@oai/analytics": "file:../../../lib/js/oai_js_analytics"`；`11,943` 个 `webview/` 同路径文件中 `11,941` 个字节级不变（仅 `index.html` 与 `detached-window.html` 变化，`+2,589 / −2,891` 个哈希改名分块）。
  - `aarch64-apple-darwin` `codex` 引擎跳过 `0.172.x` 升至 `0.173.0-alpha.4.1`（`298,503,808 → 290,115,168` B / `−2.8%`），同步重编 `codex-code-mode-host`、`rg` 与 GStreamer 语音宿主栈（20+ dylib）；Chromium 零升级维持 `158.0.8127.89`（`SCMRevision` 不变，`Codex Framework` 主二进制同尺寸 `286,409,936` B 重编重签）；`ChatGPT.app` 全 bundle `3,228 → 3,240`（`241` 变 / `+72` / `−60`，移除 `app.icns` 与 `icon-chatgpt.icns`）。
- **主进程/渲染端语义差分与 MCP 工具面零增减**
  - 主 bundle `916`（`+29,359` B）gate 翻转（`+codex_desktop_idle_updates_default_on` / `−codex-app-server-custom-sections`），新增 `client-session` 族（`client-session-checkpoint` ×6、`client-session-enabled` ×3、`chatgpt_client_session_started` / `inactivity_timeout` / `maximum_duration_reached`）、`idle-update-installer`、跨平台 `app-update-observed`（取代 `windows-update-observed`）、`hosted-git-chunked-output`、`chatgpt_dictation_session_started` 与 `worktree_snapshot`（gRPC 事件 `+26 / −0`），移除 `dictation-keys` 与 `copy-conversation-path`（65 个 `native-menu-locales` 同步更新，`zh-CN` `245 → 244`）；`early-bootstrap.js`（`+2,621` B）新增中继请求头（`cf-ray`、`x-oai-request-id`、`x-request-id`、`original-fs`）与 `web_search_indexed_default`；`app-server-host.js` 重构收缩 `−219,210` B 且分片重排（`611/818/844 → 266/485/580`）。
  - 渲染端主 chunk（`async/49792 → async/400187`，`8,828,120 → 10,144,581` B，`+14.9%`）新增 `codex-statsig-bootstrap-v1`/`hast-ops-v1`、`artifact-shared-pages`、`app-connect-mfa-requirement`、`genui_widget_voice_session` 与轮次引导遥测（gRPC 事件 `+95 / −11`），全树模型 slug `68 → 69`（唯一新增 `gpt-instant-fallback`）。**MCP 工具面零增减**：工具目录装配窗口（`codex_app`/`codex_apps`/`create_thread` 与 `update_running_summary` `"pet activity pill"`）两版逐字一致，主/渲染端 IPC/RPC 集合全等，全部 `5` 个插件 `.mcp.json` 零变化，引擎 `0.173.0-alpha.4.1` 内置工具名字符串集合与 `26.1120.50957` 一致。

---

## Android 最新版：1.2026.328（Android，2026-11-28 Play）

详细改动见 [codex/2026-11-28_android-1.2026.328.md](codex/2026-11-28_android-1.2026.328.md)。_（Google Play 美区确认 `com.openai.chatgpt` `1.2026.328`，展示 `"Updated on Nov 27, 2026"`、内嵌时间戳 `1795802002` = `2026-11-27T17:53:22Z` / 北京时间 `2026-11-28 01:53:22`；APKPure 归档日 `2026-11-28`，`versionCode 2632815` 对比基线 `1.2026.321` / `2632129`［归档日 `2026-11-22`］；Play 无 What's New，官方更新日志无 Android 条目。仅限四 split 归档 XAPK 全量 `10 → 11` 个 DEX 只读静态差分，未运行 APK、未做 `apksigner` 完整 RSA 验签，全部 4 个 APK 静态签名块均通过 v2+v3 SHA-512 摘要自洽并与当日新抓 `chatgpt.com/.well-known/assetlinks.json` 证书指纹一致。）_

- **Android Executor 换挡、MCP `2026-07-28` 追平桌面端与 Codex Computer Use**
  - 移除全部 7 个 `codex.exec_server.relay.v1.*` protobuf 类型串、`[mcp_servers.android_native]`、`http://127.0.0.1:39801/android-executor/mcp`、`/executor-relay`、`/flora/cca/executor` 与 `/system/bin/sh`；换入 `com.openai.feature.deviceexecutor.impl.OfflineRelay`、简化本地地址 `http://127.0.0.1:39801`、`MCP-Protocol-Version`/`Mcp-Method`/`Mcp-Name` 请求头、`openai/elicitation`、`RmcpEnvironmentId` 及 `android_phone_plugin_ids` / `LocalPluginAccessState` 工作区手机授权模型。MCP 协议版本首次新增 `2026-07-28`（`7 → 8`，追平桌面引擎），app-server RPC 新增 `thread/reverted`（`91 → 92`）。
  - Codex Computer Use 首次全面静态上安卓：新增 `+3` 顶层 protobuf 事件（`CodexComputerUse{ControlAction,TakeoverSession,ViewerAction}`）与 `+14` 枚举类（区分 `NOVNC`/`WEBRTC` 传输与 `DOTS`/`WORK` 体验），配套云电脑休眠/主人唤醒异常类（`DotComputer{Asleep,HandoffUnavailable,OwnerWakeRequired}Exception`）、`/messaging/rooms/{room_id}/browser-activity`、`CalpicoBrowserActivity*` Compose 组件、指针图标与全套接管文案。
- **Maltese 媒体播放、Passkey 预查、Valdi 扩展与包体差分（`10 → 11` DEX，类 `97,341 → 99,337`）**
  - `chatgpt_maltese.valdimodule` 由 `529` B 扩至 `3,522` B（解压后 `1,292 → 60,764` B）并在 DEX 落地 11 个 API 类（`MaltesePlayer`、`MalteseTrack`、`MaltesePlaybackHandoffResult`），证实为内嵌音乐/音频播放与 Handoff 模块；`<uses-permission>` 新增 `CREDENTIAL_MANAGER_QUERY_CANDIDATE_CREDENTIALS`（`87 → 88`）并接入 `PrepareGetCredentialResponse` 预查 Passkey 候选凭证及 ChatGPT Passwords / 1Password 协同，`<queries>` 新增 `android.settings.VOICE_INPUT_SETTINGS`（`78 → 79`），深链新增 `/health` 与 `/health/`（`177 → 179`）。
  - `assets/*.valdimodule` `111 → 113`（新增 `chatgpt_followups`、`dil_plot`；`chatgpt_finance_connections` `+355.3` KB / `+126.6%`），Valdi 新增硬件保护密钥桥（`AndroidProtectedKeyStore`）与原生二维码扫描（`QRCodeScannerView`）；11 个 `arm64-v8a` `.so` 仅 `libopenai_xplat_export.so` 变更（`+153,856` B，主因为 `snap::valdi_modules::dil_plot` C++ 绘图几何与 `Valdi::RuntimeProtocol`）；`protobuf_analytics_events.v1.*` `739 → 745`（`+6 / −0`，`+19` 枚举类），`gpt-*` slug 维持 `9 ↔ 9`（DEX 新增 `6 Astra` 与独立 `6 Sol` 短标签），同步接线 Dots V2 语音即时建链、AI 代拨免责、图内文字编辑 / Sketch / Image Checkout、College Plan 与 Microsoft Graph 链接。

---

## Desktop 最新 Windows 版：26.1111.2228.0（Windows，2026-11-14）

详细改动见 [codex/2026-11-14_26.1111.2228.0.md](codex/2026-11-14_26.1111.2228.0.md)。_（官方 CDN MSIX `Last-Modified`：`2026-11-14`，Microsoft Store 前台上架时间戳未确认；Store MSIX `26.1106.6628.0 → 26.1111.2228.0` 内部映射跨平台构建线 `26.1106.51428 → 26.1111.21308` / 构建号 `26605 → 27194`。仅限双官方 MSIX 静态解包对比，未安装客户端、未做运行时或 MCP 握手验证。）_

- **MSIX 清单默认值翻转、引擎与 Chromium 运行时升级**
  - `AppxManifest.xml` 中 `<uap5:StartupTask TaskId="App">` 由 `Enabled="true"` 改为 `Enabled="false"`（仅为包清单默认值变化，实际系统安装/升级表现未验证）；`windows-store-update.json` 同时给出 Store `buildVersion`（`26.1111.2228.0`）与跨平台线 `releaseVersion`（`26.1111.21308`）。
  - 原生 `resources/codex.exe`（`+8.8` MB）与逐字节同源的 WSL Linux ELF `resources/codex`（`c147ac3b…`；内置工具集与 Linux `21308` 一致系由该 ELF 副本同源**推断**）版本串同步由 `0.167.0-alpha.4.1` 升至 `0.169.0-alpha.11.1`；Chromium 升至 `157.0.8103.78`，全量重编原生模块并新增 `resources/native/shared-texture.node`（`codex-shared-texture-create`）。
- **MCP Apps 预加载层、工具名集合与 `cua_node` Windows `window3` API**
  - 引入与 Linux `26.1111.21308` 逐字节相同的 `sandbox-preload.js`（`+115,494` B，`workers-module` Web Worker RPC 与 `structured-clone` 序列化器）及新文件 `application-websocket-preload.js`（`55,745` B），在 `early-bootstrap.js` 新增 `mcp-app-permission-declarations-v2` 持久化 Schema，并在 `cua_node` 新增 36 文件 Windows `window3` 桌面自动化 API。
  - 渲染端提取的 95 个 `snake_case` MCP 工具名、8 个插件 `.mcp.json`、`codex-app-tools/server.mjs`（`f0f5230d…`）及 26 项 `codex_desktop:*` IPC 通道均零增减（未对全部 95 个接口语义与实时 MCP 握手做运行时核验）。
- **主进程与渲染端门控及字符串集合更新（静态门控/字符串证据）**
  - 新增与 `26.1111.21308` 同集的 6 项字面量 gate（`codex-app-synced-skill-import`、`codex_desktop_cloud_previews`、`codex_app_worktrees`、`codex-app-serial-number`、`codex-default-environment-server-settings`、`lenovo_preload_reward_device_serial`）及 `mcp_lazy_stdio_startup`、`claude-code-local-skills`、云端预览/Worktree/SSH Portal 字符串、Protobuf 事件 `+19`（`1,280 → 1,299`）、自动化收件箱/停止轮次确认/Spaces/`2026-11` 连接器串、College Plan 与 Birthday 深链路由、Quartz 图标与内联 SVG 流光屏（移除 `gpt-instant-fallback` slug 与 `aeon-*` 串；门控与字符串在场不等于已向用户开放）。

---

## 其他平台近期最新版本

- **Desktop（Linux / macOS）`26.1111.21308`（2026-11-13）** — 详见 [codex/2026-11-13_26.1111.21308.md](codex/2026-11-13_26.1111.21308.md)
  - Codex CLI 跨两代升至 `0.169.0-alpha.11.1`（`-26.3` MB、`mcp_lazy_stdio_startup`），Chromium 升至 `157.0.8103.78`（`shared-texture.node`），扩容 `sandbox-preload.js`（`+115` KB，Web Worker RPC）并新增 `application-websocket-preload.js`，接线 Claude Code/Cursor 技能导入、云端预览、Worktree 扩展、自动化收件箱、全局搜索、Spaces 及 `cua_node` Windows `window3` API。
- **Desktop（macOS）`26.1106.51428`（2026-11-11）** — 详见 [codex/2026-11-11_26.1106.51428.md](codex/2026-11-11_26.1106.51428.md)
  - Codex CLI 升至 `0.167.0-alpha.4.1`、Chromium 升至 `157.0.8103.51`；上线多账号切换与 `desktop-switch-loader`、云端 SSH Portal 响应式状态机、主进程 `automation_update` 处理器、Code Review PR 持久化、Pages 协作文档（DIL）、图片文字编辑与 `gpt-5-t-mini`。
- **Desktop（Linux）`26.1103.60933`（2026-11-09）** — 详见 [codex/2026-11-09_26.1103.60933.md](codex/2026-11-09_26.1103.60933.md)
  - 账号状态持久化引入世代计数器防切号串写，新增 `codex_desktop:network-online` 通道、`active_turn_mismatch` 错误映射、6 类策略禁用提示、页面批注模块及 `delete_thread` 弹窗确认配置。
- **Android `1.2026.314`（2026-11-16 APKPure 归档）** — 详见 [codex/2026-11-16_android-1.2026.314.md](codex/2026-11-16_android-1.2026.314.md)
  - 新增 `RmcpHttp2Server` + Netty `4.1.140.Final` HTTP/2 元数据与签名 RMCP grant 字符串、MCP Discovery/Skills 类型、`thread/delete` RPC、移动端 `CodexRemote*` Compose 组件、`CALL_PHONE`/`FOREGROUND_SERVICE_MEDIA_PLAYBACK` 权限、`DeviceNotificationListener`/`ReadAloudPlaybackService`、`valdimodule` `118 → 121` 及 `libcapture.so` `-35.6%`。
- **Android `1.2026.300`（2026-10-31）** — 详见 [codex/2026-10-31_android-1.2026.300.md](codex/2026-10-31_android-1.2026.300.md)
  - 首次内建 MCP Kotlin SDK 与本地 Streamable-HTTP MCP 服务器（`android executor`），可将手机自身挂载为 Codex 执行环境；新增 `exec-server` Noise 加密分块中继、Elicitation 作答闭环、Health Connect 集成与移除旧对外 Token 服务。
