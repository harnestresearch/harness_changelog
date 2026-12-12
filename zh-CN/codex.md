# ChatGPT / Codex 最新版本改动

[English](../codex.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](full/codex.md)

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 431 个统一版本索引（`26.x` 桌面端 222 个 + `1.x` 移动端及早期 macOS 209 个）见 [codex/README.md](codex/README.md)。

## 最新 Windows 桌面版：26.1209.2433.0（Windows，2026-12-11）

核心亮点见 [codex/2026-12-11_26.1209.2433.0.md](codex/2026-12-11_26.1209.2433.0.md)，完整技术细节见 [full/codex/2026-12-11_26.1209.2433.0.md](full/codex/2026-12-11_26.1209.2433.0.md)。_（官方 CDN 固定入口 `ChatGPT-x64.msix` `Last-Modified`：`Fri, 11 Dec 2026 09:56:26 GMT` / 北京时间 `2026-12-11 17:56:26`；版本化直链 `releases/26.1209.2433.0/ChatGPT-x64.msix` `Last-Modified`：`09:56:08 GMT`，同 `content-length: 773,610,133` B；`windows-release.json` `releaseDate`：`2026-12-11T09:56:34Z`；官方未发布更新说明。基于官方 Windows `x64` MSIX 严格对比 `26.1201.5006.0` → `26.1209.2433.0` 的静态差分，内部跨平台桌面线跨两轮由 `26.1201.41126`［`33981`］一步升至 `26.1209.21633`［`38623`］，直接取代早间未上架的 `26.1209.2095.0` / `21055` 指针并闭合 `26.1209.21633` 线三端收敛。未运行任何包体，未做完整 MSIX/Authenticode 密码学验签，静态接线不代表服务端已放量。）_

- **跨两线大更新追平 `26.1209.21633`（Codex `0.177.0-alpha.2.1` + Chromium `159.0.8154.59`）**：大型更新（MSIX `+45.8` MB / 解包 `+82.0` MB），`5` 件 Codex PE 引擎跨两整版升至 `0.177.0-alpha.2.1`（`codex.exe` `+2.96%` / `+11.2` MB），Chromium 跨大版本升至 `159.0.8154.59`（`chrome.dll` `+3.5` MB、`ChatGPT.exe` `+537` KB 等 `12` 件 PE 重编 + `55` 个 `locales/*.pak`、`resources.pak` 与 V8 快照；签发 CA 由 `G 028 [EOC]` 切至 `G 023 [AOC]`）。
- **`browser-use-peer-authorization.node` 首次进入 Windows、IPC 减半（`30 → 18`）与 `+64.2` MB 渲染端收敛**：Windows 首次带入 **`native/browser-use-peer-authorization.node`**（`767` KB PE `x64`），补齐三端同字节的 `app-data.js` 与 `document-search-worker.js`，主进程 `codex_desktop:*` IPC 缩减 `30 → 18`（`−15 / +3`，与 Linux `21633` 等集）；`webview.asar` 重建 `+64.2` MB（`+graphics-prewarmer.html`、Sentinel CSP、主 chunk `448563.36528c8104` 与 macOS `21633` 同哈希），闭合三端收敛（Win↔macOS `14,920/14,921`、Win↔Linux `14,903/14,905`）。
- **Windows 首获 `CODEX_MCP_PARENT_BINDING_ID`、自动化扩张、技能重做与 `cua_node` 对齐**：`codex-app-tools/.mcp.json` 移除 `omit_tools_from: ["deferred"]`、新增 `CODEX_APP_TOOLS_CALLER_HOST_ID`，并在 Windows 首次加入 **`CODEX_MCP_PARENT_BINDING_ID = "app-tools-v1"`**（`8` 工具审批不变）；`server.mjs`（`+12.3` KB，三端同哈希）扩张 `heartbeat`/`cron` 自动化（MCP 工具集净增减静态未定论待 `tools/list`），移除 `desktop-review`、重做 `hatch-pet`，`cua_node` 三端版本对齐（`@oai/cua 0.2.9`、`@oai/cua-repl 0.1.8`、`@oai/sky 0.8.5`）。

---

## 上一 Windows 桌面版：26.1201.5006.0（Windows，2026-12-05）

核心亮点见 [codex/2026-12-05_26.1201.5006.0.md](codex/2026-12-05_26.1201.5006.0.md)，完整技术细节见 [full/codex/2026-12-05_26.1201.5006.0.md](full/codex/2026-12-05_26.1201.5006.0.md)。_（官方 CDN 固定入口 `ChatGPT-x64.msix` `Last-Modified`：`Sat, 05 Dec 2026 05:55:25 GMT` / 北京时间 `2026-12-05 13:55:25`；版本化直链 `releases/26.1201.5006.0/ChatGPT-x64.msix` `Last-Modified`：`05:55:08 GMT`，同 `content-length: 727,816,422` B；`windows-release.json` `releaseDate`：`2026-12-05T05:55:33Z`；官方未发布更新说明。基于官方 Windows `x64` MSIX 严格对比 `26.1123.13983.0` → `26.1201.5006.0` 的静态差分，内部跨平台桌面线由 `26.1123.101703`［`33106`］升至 `26.1201.41126`［`33981`］并完成 `26.1201.41126` 线三端字节级对照闭合；同日渠道核查确认 macOS Sparkle `appcast.xml` 与 Linux APT `stable` 仍逐字节停留在 `26.1201.41126`。未运行任何包体，未做完整 MSIX/Authenticode 密码学验签，静态接线不代表服务端已放量。）_

- **追平 `26.1201.41126` 跨平台大版本（Codex 引擎 `0.174.0-alpha.17` + Chromium `158.0.8127.108`）**：Windows 同步追平 `26.1201.41126`（`33981`，MSIX `−8.0` MB / 解包 `−25.6` MB），内置 `5` 件 Codex PE 引擎跨整版真重编（`0.173.0-alpha.4.1 → 0.174.0-alpha.17`，合计 `−26.6` MB，`codex.exe` `−4.45%`、`codex-windows-sandbox-setup.exe` `−25.5%`），Chromium `.89 → .108` 真实补丁重编（含 `ChatGPT.exe`、`chrome.dll` 在内 `14` 件壳族 PE 重编 + 全套 `53` 个 `locales/*.pak`、`resources.pak` 与 V8 快照重出；`4` 件辅助 PE、`rg.exe`、`node.exe` 纯重签，`CA G 027 → G 028`）。
- **MCP 工具面首次净增（`+set_thread_speed`）与新增 `desktop-review` 技能**：`codex-app-tools`（`codex_app`）新增 **`set_thread_speed`**（`approval_mode: "prompt"`，`server.mjs` 三端逐字节同哈希，且证实引擎 `codex.exe` 字符串零命中）并新增 **`desktop-review` Agent 技能**（`SKILL.md` 三端同哈希）；`5` 个 App 线插件升至 `26.1201.41126`，`visualize` `1.0.128 → 1.0.130`，Windows 不含 Linux 独有的 `native/browser-use-peer-authorization.node`。
- **主进程新 Worker、渲染端全量重建与三端同源闭合**：`app.asar`（`+12` 文件，`+5.34%`）新增 `runtime-probe-worker.js` 与 `windows-appshot-worker.js`（三端同字节），`app-server-host` 分包 `3 → 4`，更新 `65` 语种并移除主进程 `config/mcpServer/reload` 引用（引擎保留）；`webview.asar` 全量重建（主 chunk `400187 → 710843` `−14.7%` 且与 macOS 同字节，`581` 仿真 JSON → `.codex-gzip`，退场 `gpt-6-instant`），三端对照闭合 Win↔macOS `14,496/14,497`、Win↔Linux `14,479/14,481` 同字节，`computer-use-app-icons.node` 为 Windows `native/` 唯一真重编，`cua_node` 三端对齐 `@oai/cua 0.2.8` / `@oai/cua-repl 0.1.7` / `@oai/sky 0.8.1`。

---

## 最新 macOS 桌面版：26.1209.21633（macOS，2026-12-11）

核心亮点见 [codex/2026-12-11_26.1209.21633.md](codex/2026-12-11_26.1209.21633.md)，完整技术细节见 [full/codex/2026-12-11_26.1209.21633.md](full/codex/2026-12-11_26.1209.21633.md)。_（官方 macOS Sparkle `appcast.xml` `pubDate`：`2026-12-11 03:20:54 UTC` / 北京时间 `2026-12-11 11:20:54`，构建号 `38623`，`arm64`，最低 macOS `13.0`，HTTP `Last-Modified` `03:22:48 GMT`；官方未发布更新说明。基于官方 macOS `arm64` `.zip`［raw-message Ed25519 Sparkle 验签通过］严格对比 `26.1209.21055`［`38415`］→ `26.1209.21633`［`38623`］的静态差分，将 macOS 追平至 Linux APT `26.1209.21633` 线；同日 `20:02` UTC+8 直连核查确认 Linux APT `dists/stable/{InRelease,Packages}` 仍逐字节停留在 `26.1209.21633`。未运行任何包体，未做完整 macOS `codesign`/逐件 Mach-O UUID/公证/CMS 链校验，静态接线不代表服务端已放量。）_

- **小补丁追平 `21633` 线，闭合 macOS / Linux 版本号分叉**：小幅增量更新（全量 `.zip` `+9.82` MB / `+1.45%`，Sparkle 增量包 `10.3` MB ≈ `1.5%`），将 macOS 由 `26.1209.21055`（`38415`）推进至 **`26.1209.21633`（`38623`）**，结束与 Linux APT `26.1209.21633` 的单版版本号分叉（macOS `21633` 与 Linux `21633` `webview.asar` 交集 `14,905` 中 `14,903` 逐字节一致）。
- **主 Chunk 窄幅文案更新（`+1,768` B）与 `plugin-signatures/` 整树回归（`+37` 文件）**：渲染端主 chunk `448563` 新增 `local-computer-disabled` 与 `location-unavailable` 并移除 macOS 独有 `persistent-mode-tip-seen-v1`（双端全树持久化键完全对齐），同时完整恢复 `plugin-signatures/openai-bundled/` 下 **`37` 个文件**（反转 `21055` 移除并与 Linux 打包对齐）。
- **引擎、Chromium、主进程与 MCP 零功能变化（批量等尺寸重签）**：内置 Codex CLI（`0.177.0-alpha.2.1`）、Chromium（`159.0.8154.59`）、`cua_node` 版本、主进程逻辑（`app.asar` 等尺寸且仅更新 `package.json` 版本/构建号两键）及 MCP 配置（`server.mjs` 与全部 `5` 份 `.mcp.json` 逐字节不变）均无功能变动，全 bundle `123` 项变更中 `121` 件为等尺寸批量重签（`2026-12-11 01:11–01:14 UTC`）。

---

## 上一 macOS / 最新 Linux 桌面版：26.1209.21055 / 26.1209.21633（macOS / Linux，2026-12-11）

核心亮点见 [codex/2026-12-11_26.1209.21055.md](codex/2026-12-11_26.1209.21055.md)，完整技术细节见 [full/codex/2026-12-11_26.1209.21055.md](full/codex/2026-12-11_26.1209.21055.md)。_（官方 macOS Sparkle `appcast.xml` `pubDate`：`2026-12-10 23:46:39 UTC` / 北京时间 `2026-12-11 07:46:39`，构建号 `38415`，`arm64`，最低 macOS `13.0`；Ubuntu/Debian APT `stable` `.deb`：`26.1209.21633`［构建号 `38415`］，`InRelease` `Date` `2026-12-11 01:16:31 UTC` / 北京时间 `09:16:31`，HTTP `Last-Modified` `01:23:37 GMT`，`amd64`；官方未发布更新说明。基于官方 macOS `arm64` `.zip`［raw-message Ed25519 Sparkle 验签通过］与 Linux `amd64` `.deb`［`gpgv` 验签 `InRelease` → `Packages` 校验链闭合］对比 `26.1204.51411`［`36969`］→ macOS `26.1209.21055` / Linux `26.1209.21633`［`38415`］的静态差分——跨平台版本号首次分叉但双端同源构建。同日 Windows CDN 核查确认 `windows-store-update.json` 已切至 `26.1209.2095.0` / `releaseVersion 26.1209.21055`，但 `windows-release.json` 仍停留 `26.1201.5006.0`，版本化直链 404，固定入口仍为 `26.1201.5006.0` blob。未运行任何包体，未做完整 macOS `codesign`/公证/CMS 槽解析，静态接线不代表服务端已放量。）_

- **Chromium 跨大版本（`159.0.8154.59`）与 Codex 引擎跨整版（`0.177.0-alpha.2.1`），版本号首次分叉但同源构建**：大型更新（macOS `.zip` `+12.7` MB、Sparkle 增量包 `182.0` MB 约占全量包 `26.8%`；Linux `.deb` `+23.3` MB），**Chromium `158.0.8127.108 → 159.0.8154.59`**（Linux 全壳 `71` 文件重编含全套 `55` 个 `locales/*.pak`；macOS `Codex Framework` 重编并移除 `PrivacySandboxAttestationsPreloaded`）、**Codex CLI `0.176.0-alpha.10 → 0.177.0-alpha.2.1`**（macOS `+2.4%` 且 voice/GStreamer 全量重编，Linux `+2.25%`），macOS `26.1209.21055` 与 Linux `26.1209.21633` 渲染端交集 `14,594` 中 `14,591` 逐字节一致、`early-bootstrap-916` 连续第六版双端同哈希。
- **主进程 IPC 减半（`32 → 18`）、新增 `document-search-worker.js` 与 `+35.7` MB 渲染端重建**：`app.asar`（`+11` 文件，`+3.2%`/`+3.1%`）将 `codex_desktop:*` IPC 缩减至 `32 → 18`（`−15 / +1`，`+connect-browser-page`；渲染端 `+app-server-window-port`），退场 `browser-sidebar-runtime-*`/`codex-micro-*`/`global-dictation-*`/`electron-*`/`avatar-overlay-*` 等事件族（MessagePort 迁移未做运行时验证），并新增常驻 **`document-search-worker.js`**（`65.2` KB 本地文档检索；懒加载抽取器分块不在包内）；`webview.asar` 全量重建并增肥 `+35.7` MB（`+8.9%`/`+9.0%`），三份 HTML CSP 显式放行 **Sentinel**（`frame.html`/`sdk.js`/`sentinel/`）并增 `7` 个 `openai-sentinel-*` token 面，`codex-app-octane-shell` 转数值门控（`53 → 54`）+ 扩展 `data-octane-*` 内联绑定，新增 `617` 文件 `orbit-character` 角色包、重建 `14` 件 `.NET WASM` Office 模块并再裁撤 `2` 个 `-wm` slug（`57 → 55`）。
- **`codex_app` `.mcp.json` 首次变化、自动化扩张、技能重做与平台打包分歧**：`codex_app` `.mcp.json` 移除 `omit_tools_from: ["deferred"]` 并新增 `CODEX_APP_TOOLS_CALLER_HOST_ID`，`server.mjs` `+12.3` KB 扩张 `heartbeat` + `cron` 自动化（`worktree`/`local`、`ACTIVE`/`PAUSED`/`DELETED`、定时任务模型选择）；因 `6` 个 thread 工具独立字面量退场但 `.mcp.json` 仍列全部 `8` 工具，MCP 工具集净增减需运行时 `tools/list` 定论。另移除 `desktop-review`、重做 `hatch-pet`（`+19 / −9`）、`@oai/sky 0.8.5`（`plan 0.44.1`、`visualize 1.0.132`），macOS 整树移除 `plugin-signatures/openai-bundled/`（`−37`）而 Linux 保留并重签（`13`）。

---

## 最新 Android 版：1.2026.335（Android，2026-12-05 Play）

核心亮点见 [codex/2026-12-05_android-1.2026.335.md](codex/2026-12-05_android-1.2026.335.md)，完整技术细节见 [full/codex/2026-12-05_android-1.2026.335.md](full/codex/2026-12-05_android-1.2026.335.md)。_（Google Play 美区确认 `1.2026.335`，显示 `"Updated on Dec 4, 2026"`、内嵌时间戳 `1796430526` = 北京时间 `2026-12-05 08:28:46`；APKPure 归档日 `2026-12-05`，对比 `1.2026.328` / `2632815`；Play 无 What's New，官方更新日志无 Android 条目。基于由 `4` 扩至 `20` 个 APK 的归档 XAPK 样本只读静态对比，不含 iOS 与桌面端，未运行 APK、未做 `apksigner` 完整 RSA 密码学验签，客户端静态就绪不代表线上已开放。）_

- **最低系统要求下探（`minSdk 32 → 29`）与 `kotlin-reflect` 整库裁剪**：最低系统要求由 Android 12L 降至 **Android 10**（与 Play `"Requires Android 10.0+"` 印证），权限（`88 ↔ 88`）与组件（`139 ↔ 139`）零变化；整库裁除 `kotlin-reflect`（`1,379 → 0` 类），DEX 由 `11` 回落至 `10`（总类 `−1,021`）、`base` APK 反降 `35 KB`，同时升级 Compose（`1.12.1 → 1.13.0`）、Material 3（`1.4.0 → 1.5.0`）与 Emoji2（`1.4.0 → 1.7.0`）。
- **Codex History 宿主桥进场与 Subagent 只读提示（JS 包未随包）**：新增 `14` 个 `codex_feature` Valdi 桥接类与 `3` 个 `codex.api` 类，新增 **`codex://threads/`** 深链与远程线程 `threadAccess` 路由参数并配套 Subagent 只读文案（`"This subagent chat is read-only."`）；全部 `114` 个 `.valdimodule` 均不含 `codex_feature` JS 包（预计 OTA 或延后打包），MCP `2026-07-28` 追平状态与 `codex_app` 工具面保持不变。
- **Community 帖子、Team Chat、工作区屏幕读取、Dot 主题、用法洞察与本地 Outbox**：静态接入 `/community/posts/{post_id}` 及公共档案/封面审核文案、Team Chat + 工作区短信审批 + Google/Outlook 多插件连接引导、工作区屏幕读取授权弹窗（`"Allow this workspace to read your screen when you ask?"`）、Dot 同步配色主题与云环境管理界面、用法洞察面板（`"Token activity"`、`"Peak daily tokens"`、`"Longest streak"`）、**`Fast mode`**、Credits 购买结果事件及 SQLite `outboxRow` + `OutboxDrainWorker` 队列（`gpt-*` slug `9 ↔ 9` 零增减）。

---

## 其他平台近期重点版本

- **Desktop（macOS / Linux）`26.1204.51411`（2026-12-09）** — [精简版](codex/2026-12-09_26.1204.51411.md) · [完整详情](full/codex/2026-12-09_26.1204.51411.md)
  - 中量级更新（macOS `.zip` `+16.6` MB、增量包 `123.6` MB；Linux `.deb` `+16.7` MB），Codex 引擎跳过 `0.175` 跨整版升至 `0.176.0-alpha.10`、Chromium `158.0.8127.108` 同版轻重编，`webview.asar` 扩容 `+28.5` MB（42 语言听写词典 `.dict`、`13` 个商务升级 `.glb` 3D 模型、`graphics-prewarmer.html`、`codex-app-octane-shell` + `data-octane-*`、`chatgpt-meetings`，裁撤 `11` 个模型 slug `68 → 57`），主进程新增 `app-data.js` 宿主与 `2` 条 IPC（`30 → 32`），MCP 工具面零增减，`cua_node` 回升（`@oai/cua 0.2.9`/`@oai/cua-repl 0.1.8`/`@oai/sky 0.8.3`）。

- **Desktop（macOS / Linux）`26.1201.41126`（2026-12-05）** — [精简版](codex/2026-12-05_26.1201.41126.md) · [完整详情](full/codex/2026-12-05_26.1201.41126.md)
  - 大版本升级（macOS 增量包 `169.6` MB、Linux `.deb` `−6.3` MB），Codex 引擎跨整版升至 `0.174.0-alpha.17`、Chromium 重编升至 `158.0.8127.108`，MCP 工具面多轮零增减后首次净增 `+set_thread_speed`（`codex-app-tools`）并新增 `desktop-review` 技能，主进程新增 `runtime-probe-worker`/`windows-appshot-worker` 与 Linux 专属 `native/browser-use-peer-authorization.node`，更新 `65` 语种菜单文案，`webview.asar` 全量重建（主 chunk `−14.7%`、`581` 仿真 JSON 转 `.codex-gzip`、退场 `gpt-6-instant`）。

- **Desktop（macOS / Linux）`26.1123.101703`（2026-12-03）** — [精简版](codex/2026-12-03_26.1123.101703.md) · [完整详情](full/codex/2026-12-03_26.1123.101703.md)
  - 渲染端小补丁（macOS 增量包 `2.88` MB、Linux `.deb` `−7.5` KB，双端零增删），落地与 Windows `13983.0` 完全一致的四项任务/活动面板调整（`796764`、`391101`/`643123`、`300246`、`436206`），完成三端 `webview.asar` 逐文件同源闭合（Win `13983.0` == macOS `101703` `14,517/14,517`，定位 macOS/Linux 主 chunk 恒差 `4` B 为 `,U:o`），主进程、`65` 语种、MCP 工具面、Codex 引擎（`0.173.0-alpha.4.1`）与 Chromium（`158.0.8127.89`）均零变化。

- **Desktop（Windows）`26.1123.13983.0`（2026-12-03）** — [精简版](codex/2026-12-03_26.1123.13983.0.md) · [完整详情](full/codex/2026-12-03_26.1123.13983.0.md)
  - 渲染端小补丁（MSIX `−9.2` KB，`122` 变更 / `0` 增删，内部映射 `26.1123.101703` / `33106`），落地四项任务/活动面板调整（`796764`、`391101`/`643123`、`300246`、`436206`），主进程、`65` 语种、MCP 工具面、Codex PE 引擎（`0.173.0-alpha.4.1`）与 Chromium（`158.0.8127.89`）均无功能变化（纯 Authenticode 重签，`CA G 026 → G 027`）。

- **Desktop（Windows）`26.1123.12889.0`（2026-12-03）** — [精简版](codex/2026-12-03_26.1123.12889.0.md) · [完整详情](full/codex/2026-12-03_26.1123.12889.0.md)
  - 渲染端 `14,534` 文件拆入 `webview.asar`（`app.asar` `−93.7%`、`ChatGPT.exe` `.rsrc` 双条目完整性校验），PE 引擎族 `0.171.0-alpha.13.2 → 0.173.0-alpha.4.1` 并裁除依赖（`−39.5` MB）叠加 `cua_node` 去重（`−57.4` MB，解包净减 `99.6` MB），一步合并 `50957 → 91003 → 92249` 语义（`dot_cua_confirmation_policy`、`/dots` `message_id`、`gpt-instant-fallback`，MCP 零增减），新增 `windows-account.node` `observeWallpaperChanges`，`chrome.dll` 含 ANGLE 补丁重编（`158.0.8127.89`）。
- **Desktop（macOS / Linux）`26.1123.92249`（2026-12-02）** — [精简版](codex/2026-12-02_26.1123.92249.md) · [完整详情](full/codex/2026-12-02_26.1123.92249.md)
  - 小补丁步进（macOS 增量包 `5.3` MB、双端零增删），新增 `dot_cua_confirmation_policy` 确认策略接线（`cua_node` `append_dot_policy`，豁免 `gpt-next`、扩展 `aeon` SKU）、`/dots` 深链可选 `message_id` 注入入口与三本地 Worker、移除 `codex/desktopIabPreview`，首次确认 Linux 双 ASAR 拆分，Codex 引擎（`0.173.0-alpha.4.1`）、Chromium（`158.0.8127.89`）、渲染端语义与 MCP 工具面零变化。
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
- **Android `1.2026.328`（2026-11-28 Play）** — [精简版](codex/2026-11-28_android-1.2026.328.md) · [完整详情](full/codex/2026-11-28_android-1.2026.328.md)
  - Android Executor 由旧 `exec_server.relay` / `/system/bin/sh` 切换至 `OfflineRelay` + RMCP 插件权限（`android_phone_plugin_ids`），MCP 首次追平桌面端 `2026-07-28` 并新增 `thread/reverted` RPC，Codex Computer Use（`NOVNC`/`WEBRTC`、`DOTS`/`WORK`）全面静态接线，`chatgpt_maltese` 实体落地，新增 `CREDENTIAL_MANAGER_QUERY_CANDIDATE_CREDENTIALS` 预查 Passkey，`chatgpt_finance_connections` 扩容 `+355 KB`，补齐 Valdi 密钥库/扫码/`dil_plot`、`/health` 深链、Dots V2 语音与 AI 代拨免责、图内文字编辑/Sketch/Image Checkout 与高校计划。
- **Android `1.2026.314`（2026-11-16 APKPure 归档）** — [精简版](codex/2026-11-16_android-1.2026.314.md) · [完整详情](full/codex/2026-11-16_android-1.2026.314.md)
  - 引入 `RmcpHttp2Server`、Netty `4.1.140.Final` 与签名 RMCP grant 字符串、MCP Discovery/Skills 类型、`thread/delete` RPC 与移动端 Codex Remote 组件串，新增 `CALL_PHONE`/`FOREGROUND_SERVICE_MEDIA_PLAYBACK` 权限、`DeviceNotificationListener`/`ReadAloudPlaybackService` 及扫码登录、Wallet/比价/Learning/`"dot"` 静态模块。
- **Android `1.2026.300`（2026-10-31）** — [精简版](codex/2026-10-31_android-1.2026.300.md) · [完整详情](full/codex/2026-10-31_android-1.2026.300.md)
  - 支持将 Android 手机配对挂载为 Codex 加密远程执行环境并弹出移动端交互式授权确认框，同时上线 Health Connect 健康数据接入、购物助手卡片、浏览器登录接力与 1Password / 验证码自动填充。
