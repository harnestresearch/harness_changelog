# ChatGPT / Codex 最新版本改动

[English](../../full/codex.md) | 简体中文 · [精简版 (Highlight)](../codex.md) | **完整详情 (Full Detail)**

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 419 个统一版本索引（`26.x` 桌面端 211 个 + `1.x` 移动端及早期 macOS 208 个）见 [codex/README.md](codex/README.md)。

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

## Desktop 最新 Linux / macOS 版：26.1111.21308（Linux / macOS，2026-11-13）

详细改动见 [codex/2026-11-13_26.1111.21308.md](codex/2026-11-13_26.1111.21308.md)。

- **引擎与运行时跨代升级**
  - 内置 Codex CLI 引擎连跨两个 minor 升级至 `0.169.0-alpha.11.1`（`resources/codex` 缩减 `26.3` MB、`codex-code-mode-host` 缩减 `9.2` MB，新增 `mcp_lazy_stdio_startup`、`websocket_upgrade`、`skill_namespace`、`execution_scope` 与 `approved_plan`）。
  - Chromium 运行时升级至 `157.0.8103.78`，并新增 `desktop:native:shared-texture` 原生工作区包（`codex-shared-texture-create`）。
- **MCP Apps Web Worker 沙箱与 Application WebSocket 预加载层**
  - `sandbox-preload.js` 扩容 `+115` KB，引入 `workers-module` Web Worker RPC 与完整流/Fetch 对象结构化克隆序列化；新增 `application-websocket-preload.js`（`55.7` KB）提供帧校验与 `admission_cancelled` 关闭处理；新增按来源持久化的 `mcp-app-permission-declarations-v2` 权限模型。
- **外部技能导入、云端预览与 Worktree 扩展**
  - 新增对 `claude-code` 与 `cursor` 的两级 `SKILL.md` 扫描与同步技能导入（`codex-app-synced-skill-import`）、云端预览控制（`codex_desktop_cloud_previews`）、Worktree 设置页/弹窗流（`codex_app_worktrees`）与 Git 关联检出附件、stdio MCP 懒启动，以及 Windows Store / MSIX 自更新接管遥测枚举。
- **自动化任务收件箱、全局搜索、Spaces 与内置插件**
  - 新增自动化运行收件箱、停止活跃轮次确认、`chatgpt-global-search`、Spaces 持久化、2026-11 批次 DocuSign/HubSpot/Klaviyo 连接器、43 项新 Protobuf 分析事件（`1,256 → 1,299`），以及 `cua_node` Windows `window3` 窗口自动化 API。

---

## 其他平台近期最新版本

- **Desktop（macOS）`26.1106.51428`（2026-11-11）** — 详见 [codex/2026-11-11_26.1106.51428.md](codex/2026-11-11_26.1106.51428.md)
  - Codex CLI 升至 `0.167.0-alpha.4.1`、Chromium 升至 `157.0.8103.51`；上线多账号切换与 `desktop-switch-loader`、云端 SSH Portal 响应式状态机、主进程 `automation_update` 处理器、Code Review PR 持久化、Pages 协作文档（DIL）、图片文字编辑与 `gpt-5-t-mini`。
- **Desktop（Linux）`26.1103.60933`（2026-11-09）** — 详见 [codex/2026-11-09_26.1103.60933.md](codex/2026-11-09_26.1103.60933.md)
  - 账号状态持久化引入世代计数器防切号串写，新增 `codex_desktop:network-online` 通道、`active_turn_mismatch` 错误映射、6 类策略禁用提示、页面批注模块及 `delete_thread` 弹窗确认配置。
- **Android `1.2026.314`（2026-11-16 APKPure 归档）** — 详见 [codex/2026-11-16_android-1.2026.314.md](codex/2026-11-16_android-1.2026.314.md)
  - 新增 `RmcpHttp2Server` + Netty `4.1.140.Final` HTTP/2 元数据与签名 RMCP grant 字符串、MCP Discovery/Skills 类型、`thread/delete` RPC、移动端 `CodexRemote*` Compose 组件、`CALL_PHONE`/`FOREGROUND_SERVICE_MEDIA_PLAYBACK` 权限、`DeviceNotificationListener`/`ReadAloudPlaybackService`、`valdimodule` `118 → 121` 及 `libcapture.so` `-35.6%`。
- **Android `1.2026.300`（2026-10-31）** — 详见 [codex/2026-10-31_android-1.2026.300.md](codex/2026-10-31_android-1.2026.300.md)
  - 首次内建 MCP Kotlin SDK 与本地 Streamable-HTTP MCP 服务器（`android executor`），可将手机自身挂载为 Codex 执行环境；新增 `exec-server` Noise 加密分块中继、Elicitation 作答闭环、Health Connect 集成与移除旧对外 Token 服务。
