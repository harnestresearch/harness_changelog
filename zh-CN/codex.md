# ChatGPT / Codex 最新版本改动

[English](../codex.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](full/codex.md)

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 424 个统一版本索引（`26.x` 桌面端 216 个 + `1.x` 移动端及早期 macOS 208 个）见 [codex/README.md](codex/README.md)。

## 最新 macOS / Linux 桌面版：26.1123.101703（macOS / Linux，2026-12-03）

核心亮点见 [codex/2026-12-03_26.1123.101703.md](codex/2026-12-03_26.1123.101703.md)，完整技术细节见 [full/codex/2026-12-03_26.1123.101703.md](full/codex/2026-12-03_26.1123.101703.md)。_（官方 macOS Sparkle `appcast.xml` `pubDate`：`2026-12-03 03:13:33 UTC` / 北京时间 `11:13:33`，构建号 `33106`，`arm64`，最低 macOS `13.0`；Ubuntu/Linux APT `latest` `.deb`：北京时间 `2026-12-03 10:37:58`，HTTP `Last-Modified` `02:37:12 GMT`，`amd64`；官方未发布更新说明。基于官方 macOS `arm64` `.zip`［raw-message Ed25519 Sparkle 验签通过］与 Linux `amd64` `.deb`［`gpgv` 验签 `InRelease` → `Packages` 校验链闭合］严格对比 `26.1123.92249`［`32874`］→ `26.1123.101703`［`33106`］的静态差分，并完成与同一 `101703` 跨平台线 Windows `26.1123.13983.0` 的三端 `webview.asar` 逐文件对照。未运行任何包体，未做完整 macOS `codesign`/公证/CMS 槽解析，静态渲染改动不代表服务端已放量。）_

- **任务/活动面板体验调整（渲染端为唯一功能变化面，三端同源）**：小补丁步进（macOS `.zip` `−2,226` B、Sparkle 增量包 `2.88` MB；Linux `.deb` `−7,496` B；双端全包零增删），`webview.asar`（`12` 个改名分块 + `webview/index.html`）是唯一功能变化面，同步落地与 Windows `13983.0` 一致的四项改动：活动分区头改为按日期分组非折叠标题（`796764`）、排程任务（`automation_id`）不再被 `hide_scheduled` 过滤（`391101`/`643123`）、活动 pill 新增 `isActiveSidebar`（`300246`）及 `personal-dot` 准备步重构（`436206`）。
- **三端渲染层逐文件同源闭合与恒差 `4` B 之谜定位**：三端 `webview.asar` 共享交集 `14,517` 个文件比对证实 Windows `13983.0` 与 macOS `101703` 100% 逐字节相同（`14,517 / 14,517`，`0` 差异），全部语义异步 JS 分块与 CSS 三端同哈希，macOS/Windows 与 Linux 渲染主 chunk `400187` 的恒差 `4` B 精确定位为单个 `4` 字节平台导出项 `,U:o`（加 `sourceMappingURL`）。
- **主进程、65 语种、MCP 与引擎零变化，Linux 变化面收敛**：`app.asar` 双端仅增 `+1` B（`package.json` `92249 → 101703`、`32874 → 33106`）；主 bundle `early-bootstrap-916` 延续两版双平台逐字节同哈希，全部 `65` 语种、主 chunk `400187` 语义（仅轮换 `buildCommitSha`）、MCP 工具面（macOS/Linux 端 `computer-use` 维持独立版本 `1.0.1002056`）、Codex CLI（`0.173.0-alpha.4.1`）与 Chromium（`158.0.8127.89`）均零变化；Linux 全包变更由 `28` 项收敛至 `21` 项（全部 `cua_node` 原生件字节不变）。

---

## 最新 Windows 桌面版：26.1123.13983.0（Windows，2026-12-03）

核心亮点见 [codex/2026-12-03_26.1123.13983.0.md](codex/2026-12-03_26.1123.13983.0.md)，完整技术细节见 [full/codex/2026-12-03_26.1123.13983.0.md](full/codex/2026-12-03_26.1123.13983.0.md)。_（官方 CDN 固定入口 `ChatGPT-x64.msix` `Last-Modified`：`Thu, 03 Dec 2026 05:59:49 GMT` / 北京时间 `2026-12-03 13:59:49`；版本化直链 `releases/26.1123.13983.0/ChatGPT-x64.msix` `Last-Modified`：`05:59:29 GMT`，同 `content-length: 735,827,743` B；`windows-release.json` `releaseDate`：`2026-12-03T05:59:58Z`；官方未发布更新说明。基于官方 Windows `x64` MSIX 严格对比 `26.1123.12889.0` → `26.1123.13983.0` 的静态差分，内部跨平台桌面线由 `26.1123.92249`［`32874`］升至 `26.1123.101703`［`33106`］。macOS `appcast.xml` 与 Linux APT `stable` 同日亦已滚至 `26.1123.101703`，但 macOS/Linux `101703` 包尚未取证，不在本条目覆盖范围。未运行任何包体，未做完整 MSIX/Authenticode 密码学验签，静态渲染改动不代表服务端已放量。）_

- **任务/活动面板体验调整（渲染端为唯一功能变化面）**：小补丁增量（MSIX `−9,171` B、解包 `−1,105` B；全包 `122` 变更 / `0` 增删），`webview.asar`（`−1,103` B，`13` 个改名分块 + `2` 个 HTML 入口指针）是唯一功能变化面：活动面板分区头（`796764`）由可折叠筛选按钮重构为按日期分组（`day-*`）的非折叠标题，排程任务（`automation_id`）不再被 `hide_scheduled` 过滤隐藏（`391101`/`643123`），活动 pill 新增 `isActiveSidebar` 侧栏激活态（`300246`），`personal-dot` 准备步结构重构（`436206`，`/tbo/create_personal_dot` 行为保持不变）。
- **主进程、65 语种与 MCP 工具面零变化**：`app.asar` 仅增 `+1` B（`package.json` 版本 `92249 → 101703` + `4` 份原生模块构建清单）；`.vite/build` 全部主包/宿主/Worker、全部 `65` 份 `native-menu-locales`、内置 `.mcp.json`、`codex-app-tools/server.mjs` 与 MCP 工具面均逐字节不变，渲染端主 chunk `400187` 仅 `48` B 差异（遥测 `buildCommitSha` 轮换）。
- **Codex 引擎（`0.173.0-alpha.4.1`）与 Chromium（`158.0.8127.89`）零升级、纯重签边界清晰**：全部 `5` 件 Codex PE 引擎、`rg.exe`、全部 `17` 件顶层 Chromium PE 及 `cua_node` 原生二进制均实证为节表级纯 Authenticode 重签（`AppxSignature.p7x` `Microsoft Marketplace CA G 026 → G 027`），`ChatGPT.exe` `.rsrc` 双条目完整性 JSON 精确吻合两份新 ASAR header SHA-256，`cua_node` `53` 项变更源于例行 `pnpm` 重装且 `@oai/*` 版本全不变。

---

## 上一 Windows 桌面版：26.1123.12889.0（Windows，2026-12-03）

核心亮点见 [codex/2026-12-03_26.1123.12889.0.md](codex/2026-12-03_26.1123.12889.0.md)，完整技术细节见 [full/codex/2026-12-03_26.1123.12889.0.md](full/codex/2026-12-03_26.1123.12889.0.md)。_（官方 CDN 固定入口 `ChatGPT-x64.msix` `Last-Modified`：`Wed, 02 Dec 2026 16:57:29 GMT` / 北京时间 `2026-12-03 00:57:29`；`windows-release.json` `releaseDate`：`2026-12-02T16:57:37Z`，与版本化直链 `releases/26.1123.12889.0/ChatGPT-x64.msix` 流式校验逐字节一致；官方未发布更新说明。基于官方 Windows `x64` MSIX 严格对比 `26.1120.6357.0` → `26.1123.12889.0` 的静态差分，内部映射跨平台构建线 `26.1120.50957`［`30866`］→ `26.1123.92249`［`32874`］，一步合并 `50957 → 91003 → 92249` 两段改动；`26.1111.2228.0` 与 `26.1120.6357.0` 间 Windows 版本未收录，macOS/Linux 仍停留在 `26.1123.92249`。未运行任何包体，未做完整 MSIX/Authenticode 密码学验签，静态接线不代表服务端已放量。）_

- **双 ASAR 拆分（`app.asar` + `webview.asar`）与双条目 PE 完整性校验落地 Windows**：渲染端 `14,534` 个文件由 `app.asar`（`402.9` MB → `25.5` MB，`−93.7%`）迁入新 `app/resources/webview.asar`（`374.8` MB，与 macOS `26.1123.92249` `14,532/14,534` 文件逐字节同源），`ChatGPT.exe` `.rsrc` 完整性 JSON 扩为双条目且双双精确吻合实测 ASAR header SHA-256（全部 `10` 个代码/数据节零变化）。
- **Codex PE 引擎 `0.171.0-alpha.13.2 → 0.173.0-alpha.4.1`、依赖裁除与解包净减 `99.6` MB**：五件 PE 引擎追平 `0.173.0-alpha.4.1` 并实瘦身 `39.5` MB（`codex-command-runner.exe` `−74.4%`、`codex-windows-sandbox-setup.exe` `−41.1%` 等裁除 `starlark-0.14.2` 及 `regex`/`aho-corasick` 等 crate），`cua_node` 删去 `57.4` MB 重复打包的 `codex-computer-use-swift.exe` 与 VC++ 运行库，整包缩小 `34.2` MB（`−4.4%`）、解包净减 `99.6` MB（`95.0` MiB）。
- **一步追平 `92249` 语义、Windows 专属 `observeWallpaperChanges` 与 MCP 零增减**：同步引入 `codex_desktop_idle_updates_default_on`、`client-session` 生命周期、`app-update-observed`、`task-completion-dot`、`dot_cua_confirmation_policy` / `append_dot_policy`、`/dots` 可选 `message_id`、`gpt-instant-fallback`（`68 → 69`）及全 `65` 语种移除 `copy-conversation-path`（`zh-CN` `245 → 244`）；`native/windows-account.node` 新增 `COMCTL32.dll` 窗口子类化（序号 `410/412/413`）与 `observeWallpaperChanges` 供 `wallpaper tint preview` 使用；Chromium 维持 `158.0.8127.89` 仅 `chrome.dll` 含 ANGLE 补丁重编（`.text` `+512` B，其余 `16` 个 Chromium PE、`rg.exe`、`node.exe` 为纯重签），MCP 工具面零增减。

---

## 上一 macOS / Linux 桌面版：26.1123.92249（macOS / Linux，2026-12-02）

核心亮点见 [codex/2026-12-02_26.1123.92249.md](codex/2026-12-02_26.1123.92249.md)，完整技术细节见 [full/codex/2026-12-02_26.1123.92249.md](full/codex/2026-12-02_26.1123.92249.md)。_（官方 macOS Sparkle `appcast.xml` `pubDate`：`2026-12-02 10:29:06 UTC` / 北京时间 `18:29:06`，构建号 `32874`，`arm64`，最低 macOS `13.0`；Ubuntu/Linux APT `latest` `.deb`：北京时间 `2026-12-02 18:30:12`，HTTP `Last-Modified` `10:29:27 GMT`，`amd64`；官方未发布更新说明。基于官方 macOS `arm64` `.zip`［raw-message Ed25519 Sparkle 验签通过］与 Linux `amd64` `.deb`［`92249` 通过 `gpgv` `InRelease` → `Packages` 校验链，`91003` 基线经 APT 池版本化直链回补］严格对比 `26.1123.91003`［`32706`］→ `26.1123.92249`［`32874`］的静态差分；Linux `26.1111.21308` 与 `26.1123.91003` 间版本未单独收录。Windows `windows-store-update.json` 已切至 `26.1123.12889.0` / `92249`，但版本化 MSIX CDN 直链均 `404`、固定入口仍 `26.1120.6357.0`。未运行任何包体，未做完整 `codesign` 与公证校验，静态接线不代表服务端已放量。）_

- **Dot CUA 确认策略接线（静态接线，macOS & Linux 同步）**：主 bundle `early-bootstrap-916`（`+254` B，两版双平台逐字节同哈希）在 `dot_cua_captcha_policy` 之外新增第二个 Statsig 动态配置 `dot_cua_confirmation_policy.text`，配套 `cua_node` 新增 `append_dot_policy`（`@oai/cua` `0.2.8 → 0.2.9`、`@oai/cua-repl` `0.1.6 → 0.1.8`）向 `cua.core` / `cua.browser.*` 文档注入确认策略文本，豁免 `gpt-next` 模型并将策略查找范围扩展至 `aeon` 产品 SKU。
- **`/dots` 深链新增可选 `message_id` 与移除 `codex/desktopIabPreview`**：入口 `early-bootstrap.js`（`+462` B）为严格校验的 `https://chatgpt.com/dots?id=…` 解析器新增 `{id, messageId?}` Zod 校验，并将同一 Schema 同步注入三个本地 Worker（`chat-search`、`sqlite-writer`、`thread-catalog-entry`，各 `+81` B）；同时从 `browser-service.mjs` / `browser-service-core.mjs` 移除 `codex/desktopIabPreview`。
- **小补丁步进（`5.3` MB 增量包），引擎、运行时、渲染端语义与 MCP 零变化**：双端全包文件均零增删（macOS `3,240` 中 `139` 变，Linux `2,827` 中 `28` 变），Codex CLI（`0.173.0-alpha.4.1`）与 Chromium（`158.0.8127.89`，Linux Electron 主二进制逐字节不变）均无升级，首次在 Linux 端取证确认双 ASAR（`app.asar` + `webview.asar`）拆分，渲染端主 chunk IPC/RPC/gate/persist/遥测集合、全部 `65` 语种、模型 slug 与 MCP 工具面均零变化。

---

## 最新 Android 版：1.2026.328（Android，2026-11-28 Play）

核心亮点见 [codex/2026-11-28_android-1.2026.328.md](codex/2026-11-28_android-1.2026.328.md)，完整技术细节见 [full/codex/2026-11-28_android-1.2026.328.md](full/codex/2026-11-28_android-1.2026.328.md)。_（Google Play 美区确认 `1.2026.328`，显示 `"Updated on Nov 27, 2026"`、内嵌时间戳 `1795802002` = 北京时间 `2026-11-28 01:53:22`；APKPure 归档日 `2026-11-28`，对比 `1.2026.321` / `2632129`；Play 无 What's New，官方更新日志无 Android 条目。仅限 `base` + `arm64_v8a` + `en` + `mdpi` 四 split 归档样本只读静态对比，不含 iOS、桌面端与 `314 → 321`，未运行 APK、未做 `apksigner` 完整 RSA 密码学验签，客户端静态就绪不代表线上已开放。）_

- **Android Executor 换挡（`OfflineRelay` + 插件权限）与 MCP `2026-07-28` 追平桌面端**：成批移除旧 `codex.exec_server.relay.v1.*`（7 个 Relay protobuf）、`[mcp_servers.android_native]`、`/android-executor/mcp`、`/executor-relay`、`/flora/cca/executor` 与 `/system/bin/sh`，换入 `OfflineRelay`、`MCP-Protocol-Version`/`Mcp-Method`/`Mcp-Name` 请求头、`openai/elicitation`、`RmcpEnvironmentId` 与 `android_phone_plugin_ids`；MCP 协议版本首次新增 `2026-07-28`（追平桌面引擎），app-server RPC 新增 `thread/reverted`（`91 → 92`）。
- **Codex Computer Use（远程桌面 / 云电脑接管）首次全面上安卓**：新增 3 项 `CodexComputerUse*` protobuf 事件与 14 个枚举类（区分 `NOVNC`/`WEBRTC` 传输与 `DOTS`/`WORK` 体验），配套云电脑休眠/主人唤醒异常类、`/messaging/rooms/{room_id}/browser-activity`、`CalpicoBrowserActivity*` UI 组件、指针资源与 `"Take control"` / `"Return control"` / `"Only the owner can wake this computer."` 等全套接管文案。
- **Maltese 媒体播放落地、Passkey 预查与 Valdi 原生能力扩展**：`chatgpt_maltese.valdimodule` 由 `529 B` 扩至解压后 `60.8 KB` 并落地 11 个 DEX 类（内嵌音频播放与 Handoff）；新增系统权限 `CREDENTIAL_MANAGER_QUERY_CANDIDATE_CREDENTIALS`（`87 → 88`）接入 `PrepareGetCredentialResponse` 预查 Passkey 并协同 ChatGPT Passwords / 1Password；`chatgpt_finance_connections` 扩容 `+355.3 KB`，Valdi 新增硬件密钥库、原生二维码扫描、`chatgpt_followups` 与 `dil_plot` 绘图几何（`libopenai_xplat_export.so` `+153.9 KB`），同步接线 `/health` 深链、Dots V2 语音即时建链与 AI 代拨免责、图内文字编辑/Sketch/Image Checkout 及高校计划（`gpt-*` 模型 slug `9 ↔ 9` 零增减，DEX 另增 `6 Astra` 与独立 `6 Sol` 短标签）。

---

## 其他平台近期重点版本

- **Desktop（macOS）`26.1123.91003`（2026-12-02）** — [精简版](codex/2026-12-02_26.1123.91003.md) · [完整详情](full/codex/2026-12-02_26.1123.91003.md)
  - 渲染端 `14,532` 文件拆入独立 `webview.asar`（`app.asar` 缩减 `93.7%`、`ElectronAsarIntegrity` 扩为双条目），Codex 引擎跨版升至 `0.173.0-alpha.4.1`（Chromium `158.0.8127.89` 不变），新增 `codex_desktop_idle_updates_default_on`、`client-session` 生命周期、`app-update-observed` 与 `gpt-instant-fallback`，移除 `copy-conversation-path`，MCP 工具面零增减。
- **Desktop（Windows）`26.1111.2228.0`（2026-11-14）** — [精简版](codex/2026-11-14_26.1111.2228.0.md) · [完整详情](full/codex/2026-11-14_26.1111.2228.0.md)
  - MSIX 清单开机自启默认值调整（`Enabled="true" → "false"`），Codex PE 与 WSL ELF 引擎升至 `0.169.0-alpha.11.1`，Chromium `157.0.8103.78` + `shared-texture.node`，MCP Apps Web Worker/WebSocket 预加载层，Windows `window3` 自动化 API，以及 `26.1111.21308` 线门控与字符串同步。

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
