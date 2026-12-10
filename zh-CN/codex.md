# ChatGPT / Codex 最新版本改动

[English](../codex.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](full/codex.md)

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 428 个统一版本索引（`26.x` 桌面端 219 个 + `1.x` 移动端及早期 macOS 209 个）见 [codex/README.md](codex/README.md)。

## 最新 macOS / Linux 桌面版：26.1204.51411（macOS / Linux，2026-12-09）

核心亮点见 [codex/2026-12-09_26.1204.51411.md](codex/2026-12-09_26.1204.51411.md)，完整技术细节见 [full/codex/2026-12-09_26.1204.51411.md](full/codex/2026-12-09_26.1204.51411.md)。_（官方 macOS Sparkle `appcast.xml` `pubDate`：`2026-12-09 03:25:16 UTC` / 北京时间 `2026-12-09 11:25:16`，构建号 `36969`，`arm64`，最低 macOS `13.0`；Ubuntu/Linux APT `latest` `.deb`：北京时间 `2026-12-09 13:05:19`，HTTP `Last-Modified` `2026-12-09 05:04:32 GMT`，`amd64`；官方未发布更新说明。基于官方 macOS `arm64` `.zip`［raw-message Ed25519 Sparkle 验签通过］与 Linux `amd64` `.deb`［`gpgv` 验签 `InRelease` → `Packages` 校验链闭合］严格对比 `26.1201.41126`［`33981`］→ `26.1204.51411`［`36969`］的静态差分。同日 Windows CDN 渠道核查确认 `windows-release.json`、`windows-store-update.json` 与固定入口 `ChatGPT-x64.msix` 仍停留在 `26.1201.5006.0` / `26.1201.41126`，`51411` Windows MSIX 尚未发布。未运行任何包体，未做完整 macOS `codesign`/公证/CMS 槽解析，静态接线不代表服务端已放量。）_

- **Codex 引擎跨整版升级（`0.176.0-alpha.10`）与 Chromium 同版重编（`158.0.8127.108`）**：中量级更新，连续缩量后首次转增（macOS `.zip` `+16.6` MB、Sparkle 增量包 `123.6` MB 约占全量包 `18.6%`；Linux `.deb` `+16.7` MB），内置 Codex CLI 引擎跳过 `0.175` 跨整版升至 **`0.176.0-alpha.10`**（macOS `+0.4%` 且 voice/GStreamer 全量重编，Linux `+0.6%`）；Chromium 维持 `158.0.8127.108` 做轻量同版重编（macOS 主 `Codex Framework` `+16.7` KB，Linux `ChatGPT` `−4` KB；双端 `.pak`/快照零变化）。
- **渲染端扩容 `+28.5` MB（42 语言听写词典、3D 模型与 Octane/Meetings 面）+ 模型 Slug 裁撤**：`webview.asar` 全量重建（双端交集 `14,744` 中 `14,742` 逐字节一致），新增 42 语言听写词典 `.dict` 族（`6.54` MB）+ `en_US.trie.gz`、`13` 个商务升级 `.glb` 3D 模型（`7.95` MB）、`graphics-prewarmer.html`、`1.65` MB 根级 CSS、`agent-live.mp4` 及 `trusted-access` AWS 附录 PDF；新增门控 `codex-app-octane-shell`（`52 → 53`）+ `data-octane-*` 属性族与 `chatgpt-meetings`，同时裁撤 `11` 个内部 `-priority`/`-ultrafast`/`-wm` 模型 slug（`68 → 57`）。
- **主进程 `app-data.js` 宿主、两条新 IPC、MCP 工具面零增减与 `cua_node` 回升**：`app.asar`（`+5` 文件，`−1.2%`）新增双端同字节的 `app-data.js`（`MessagePort` 握手宿主）、新分包 `294`/`584`/`95` 与两条 IPC `codex_desktop:connect-app-data-worker`/`record-meeting-click`（`30 → 32`），主 bundle `916` 增 `+81.5` KB；MCP 工具面**零增减**（`codex_app` `server.mjs` 仅 `+14` B 新增首句 `"Schedule reminders and automations."`），`9` 个 App 线插件统一对齐至 `26.1204.51411`（`visualize` `1.0.131`），`cua_node` 三线回升（`@oai/cua` `0.2.9`、`@oai/cua-repl` `0.1.8`、`@oai/sky` `0.8.3`）。

---

## 上一 macOS / Linux 桌面版：26.1201.41126（macOS / Linux，2026-12-05）

核心亮点见 [codex/2026-12-05_26.1201.41126.md](codex/2026-12-05_26.1201.41126.md)，完整技术细节见 [full/codex/2026-12-05_26.1201.41126.md](full/codex/2026-12-05_26.1201.41126.md)。_（官方 macOS Sparkle `appcast.xml` `pubDate`：`2026-12-04 23:24:41 UTC` / 北京时间 `2026-12-05 07:24:41`，构建号 `33981`，`arm64`，最低 macOS `13.0`；Ubuntu/Linux APT `latest` `.deb`：北京时间 `2026-12-05 07:25:26`，HTTP `Last-Modified` `2026-12-04 23:24:40 GMT`，`amd64`；官方未发布更新说明。基于官方 macOS `arm64` `.zip`［raw-message Ed25519 Sparkle 验签通过］与 Linux `amd64` `.deb`［`gpgv` 验签 `InRelease` → `Packages` 校验链闭合］严格对比 `26.1123.101703`［`33106`］→ `26.1201.41126`［`33981`］的静态差分。Windows `windows-store-update.json` 已指向 `26.1201.5006.0` / `26.1201.41126`，但 `windows-release.json` 仍停留在 `13983.0` / `101703`，Windows MSIX 尚未纳入。未运行任何包体，未做完整 macOS `codesign`/公证/CMS 槽解析，静态接线不代表服务端已放量。）_

- **大版本全面升级（Codex 引擎 `0.174.0-alpha.17` + Chromium `158.0.8127.108`）**：终结连续小补丁步进（macOS Sparkle 增量包 `169.6` MB 约占全量包 `26%`，`.zip` `−5.7` MB，Linux `.deb` `−6.3` MB），内置 Codex CLI 引擎跨整版升级（`0.173.0-alpha.4.1 → 0.174.0-alpha.17`，macOS `−3.8%` 且 voice/GStreamer 全量重编，Linux `−3.5%`），双端 Chromium 真实补丁重编（`158.0.8127.89 → .108`，macOS `Codex Framework` `83` 文件真实重编，Linux Electron 主二进制与全套 `65` 个 `locales/*.pak` 重编）。
- **MCP 工具面首次净增（`+set_thread_speed`）与新增 `desktop-review` 技能**：在多轮零增减后，`codex-app-tools`（`codex_app`）新增 **`set_thread_speed`**（`approval_mode: "prompt"`，env `CODEX_MCP_PARENT_BINDING_ID=app-tools-v1`）并新增 **`desktop-review` Agent 技能**（`::code-comment` + `codex://review?pr=`，双端同字节），引擎内置工具名零变化；三大插件版本线齐动（独立 `computer-use` 线首次 `1.0.1002056 → 1.0.1002118`，`visualize` `1.0.128 → 1.0.130`）。
- **主进程新 Worker、Linux 对等授权原生模块、菜单文案与渲染端全量重建**：`app.asar`（`+12` 文件）新增双端同字节的 `runtime-probe-worker.js` 与 `windows-appshot-worker.js`，`app-server-host` 分包 `2 → 3`，主进程移除 `config/mcpServer/reload`（引擎保留），`65` 份原生菜单本地化新增企业受管登录（`desktop.managedConfig.signIn.*`）与 SSH 失败重试（`native.ssh.setupFailed`/`setupRetry`），Linux 专属新增 `native/browser-use-peer-authorization.node`；`webview.asar` 全量重建（双端交集 `14,481` 中 `14,479` 同字节），主 chunk `400187 → 710843`（`−14.7%`），`581` 个仿真 JSON 转为 `.codex-gzip` 预压缩变体（`67 → 648`），退场 `gpt-6-instant`（`69 → 68`）并将 `gpt-5.6-luna-wm`/`gpt-reserve` 收敛进主 chunk。

---

## 最新 Windows 桌面版：26.1201.5006.0（Windows，2026-12-05）

核心亮点见 [codex/2026-12-05_26.1201.5006.0.md](codex/2026-12-05_26.1201.5006.0.md)，完整技术细节见 [full/codex/2026-12-05_26.1201.5006.0.md](full/codex/2026-12-05_26.1201.5006.0.md)。_（官方 CDN 固定入口 `ChatGPT-x64.msix` `Last-Modified`：`Sat, 05 Dec 2026 05:55:25 GMT` / 北京时间 `2026-12-05 13:55:25`；版本化直链 `releases/26.1201.5006.0/ChatGPT-x64.msix` `Last-Modified`：`05:55:08 GMT`，同 `content-length: 727,816,422` B；`windows-release.json` `releaseDate`：`2026-12-05T05:55:33Z`；官方未发布更新说明。基于官方 Windows `x64` MSIX 严格对比 `26.1123.13983.0` → `26.1201.5006.0` 的静态差分，内部跨平台桌面线由 `26.1123.101703`［`33106`］升至 `26.1201.41126`［`33981`］并完成 `26.1201.41126` 线三端字节级对照闭合；同日渠道核查确认 macOS Sparkle `appcast.xml` 与 Linux APT `stable` 仍逐字节停留在 `26.1201.41126`。未运行任何包体，未做完整 MSIX/Authenticode 密码学验签，静态接线不代表服务端已放量。）_

- **追平 `26.1201.41126` 跨平台大版本（Codex 引擎 `0.174.0-alpha.17` + Chromium `158.0.8127.108`）**：Windows 同步追平 `26.1201.41126`（`33981`，MSIX `−8.0` MB / 解包 `−25.6` MB），内置 `5` 件 Codex PE 引擎跨整版真重编（`0.173.0-alpha.4.1 → 0.174.0-alpha.17`，合计 `−26.6` MB，`codex.exe` `−4.45%`、`codex-windows-sandbox-setup.exe` `−25.5%`），Chromium `.89 → .108` 真实补丁重编（含 `ChatGPT.exe`、`chrome.dll` 在内 `14` 件壳族 PE 重编 + 全套 `53` 个 `locales/*.pak`、`resources.pak` 与 V8 快照重出；`4` 件辅助 PE、`rg.exe`、`node.exe` 纯重签，`CA G 027 → G 028`）。
- **MCP 工具面首次净增（`+set_thread_speed`）与新增 `desktop-review` 技能**：`codex-app-tools`（`codex_app`）新增 **`set_thread_speed`**（`approval_mode: "prompt"`，`server.mjs` 三端逐字节同哈希，且证实引擎 `codex.exe` 字符串零命中）并新增 **`desktop-review` Agent 技能**（`SKILL.md` 三端同哈希）；`5` 个 App 线插件升至 `26.1201.41126`，`visualize` `1.0.128 → 1.0.130`，Windows 不含 Linux 独有的 `native/browser-use-peer-authorization.node`。
- **主进程新 Worker、渲染端全量重建与三端同源闭合**：`app.asar`（`+12` 文件，`+5.34%`）新增 `runtime-probe-worker.js` 与 `windows-appshot-worker.js`（三端同字节），`app-server-host` 分包 `3 → 4`，更新 `65` 语种并移除主进程 `config/mcpServer/reload` 引用（引擎保留）；`webview.asar` 全量重建（主 chunk `400187 → 710843` `−14.7%` 且与 macOS 同字节，`581` 仿真 JSON → `.codex-gzip`，退场 `gpt-6-instant`），三端对照闭合 Win↔macOS `14,496/14,497`、Win↔Linux `14,479/14,481` 同字节，`computer-use-app-icons.node` 为 Windows `native/` 唯一真重编，`cua_node` 三端对齐 `@oai/cua 0.2.8` / `@oai/cua-repl 0.1.7` / `@oai/sky 0.8.1`。

---

## 上一 Windows 桌面版：26.1123.13983.0（Windows，2026-12-03）

核心亮点见 [codex/2026-12-03_26.1123.13983.0.md](codex/2026-12-03_26.1123.13983.0.md)，完整技术细节见 [full/codex/2026-12-03_26.1123.13983.0.md](full/codex/2026-12-03_26.1123.13983.0.md)。_（官方 CDN 固定入口 `ChatGPT-x64.msix` `Last-Modified`：`Thu, 03 Dec 2026 05:59:49 GMT` / 北京时间 `2026-12-03 13:59:49`；版本化直链 `releases/26.1123.13983.0/ChatGPT-x64.msix` `Last-Modified`：`05:59:29 GMT`，同 `content-length: 735,827,743` B；`windows-release.json` `releaseDate`：`2026-12-03T05:59:58Z`；官方未发布更新说明。基于官方 Windows `x64` MSIX 严格对比 `26.1123.12889.0` → `26.1123.13983.0` 的静态差分，内部跨平台桌面线由 `26.1123.92249`［`32874`］升至 `26.1123.101703`［`33106`］。macOS `appcast.xml` 与 Linux APT `stable` 同日亦已滚至 `26.1123.101703`，但 macOS/Linux `101703` 包尚未取证，不在本条目覆盖范围。未运行任何包体，未做完整 MSIX/Authenticode 密码学验签，静态渲染改动不代表服务端已放量。）_

- **任务/活动面板体验调整（渲染端为唯一功能变化面）**：小补丁增量（MSIX `−9,171` B、解包 `−1,105` B；全包 `122` 变更 / `0` 增删），`webview.asar`（`−1,103` B，`13` 个改名分块 + `2` 个 HTML 入口指针）是唯一功能变化面：活动面板分区头（`796764`）由可折叠筛选按钮重构为按日期分组（`day-*`）的非折叠标题，排程任务（`automation_id`）不再被 `hide_scheduled` 过滤隐藏（`391101`/`643123`），活动 pill 新增 `isActiveSidebar` 侧栏激活态（`300246`），`personal-dot` 准备步结构重构（`436206`，`/tbo/create_personal_dot` 行为保持不变）。
- **主进程、65 语种与 MCP 工具面零变化**：`app.asar` 仅增 `+1` B（`package.json` 版本 `92249 → 101703` + `4` 份原生模块构建清单）；`.vite/build` 全部主包/宿主/Worker、全部 `65` 份 `native-menu-locales`、内置 `.mcp.json`、`codex-app-tools/server.mjs` 与 MCP 工具面均逐字节不变，渲染端主 chunk `400187` 仅 `48` B 差异（遥测 `buildCommitSha` 轮换）。
- **Codex 引擎（`0.173.0-alpha.4.1`）与 Chromium（`158.0.8127.89`）零升级、纯重签边界清晰**：全部 `5` 件 Codex PE 引擎、`rg.exe`、全部 `17` 件顶层 Chromium PE 及 `cua_node` 原生二进制均实证为节表级纯 Authenticode 重签（`AppxSignature.p7x` `Microsoft Marketplace CA G 026 → G 027`），`ChatGPT.exe` `.rsrc` 双条目完整性 JSON 精确吻合两份新 ASAR header SHA-256，`cua_node` `53` 项变更源于例行 `pnpm` 重装且 `@oai/*` 版本全不变。

---

## 最新 Android 版：1.2026.335（Android，2026-12-05 Play）

核心亮点见 [codex/2026-12-05_android-1.2026.335.md](codex/2026-12-05_android-1.2026.335.md)，完整技术细节见 [full/codex/2026-12-05_android-1.2026.335.md](full/codex/2026-12-05_android-1.2026.335.md)。_（Google Play 美区确认 `1.2026.335`，显示 `"Updated on Dec 4, 2026"`、内嵌时间戳 `1796430526` = 北京时间 `2026-12-05 08:28:46`；APKPure 归档日 `2026-12-05`，对比 `1.2026.328` / `2632815`；Play 无 What's New，官方更新日志无 Android 条目。基于由 `4` 扩至 `20` 个 APK 的归档 XAPK 样本只读静态对比，不含 iOS 与桌面端，未运行 APK、未做 `apksigner` 完整 RSA 密码学验签，客户端静态就绪不代表线上已开放。）_

- **最低系统要求下探（`minSdk 32 → 29`）与 `kotlin-reflect` 整库裁剪**：最低系统要求由 Android 12L 降至 **Android 10**（与 Play `"Requires Android 10.0+"` 印证），权限（`88 ↔ 88`）与组件（`139 ↔ 139`）零变化；整库裁除 `kotlin-reflect`（`1,379 → 0` 类），DEX 由 `11` 回落至 `10`（总类 `−1,021`）、`base` APK 反降 `35 KB`，同时升级 Compose（`1.12.1 → 1.13.0`）、Material 3（`1.4.0 → 1.5.0`）与 Emoji2（`1.4.0 → 1.7.0`）。
- **Codex History 宿主桥进场与 Subagent 只读提示（JS 包未随包）**：新增 `14` 个 `codex_feature` Valdi 桥接类与 `3` 个 `codex.api` 类，新增 **`codex://threads/`** 深链与远程线程 `threadAccess` 路由参数并配套 Subagent 只读文案（`"This subagent chat is read-only."`）；全部 `114` 个 `.valdimodule` 均不含 `codex_feature` JS 包（预计 OTA 或延后打包），MCP `2026-07-28` 追平状态与 `codex_app` 工具面保持不变。
- **Community 帖子、Team Chat、工作区屏幕读取、Dot 主题、用法洞察与本地 Outbox**：静态接入 `/community/posts/{post_id}` 及公共档案/封面审核文案、Team Chat + 工作区短信审批 + Google/Outlook 多插件连接引导、工作区屏幕读取授权弹窗（`"Allow this workspace to read your screen when you ask?"`）、Dot 同步配色主题与云环境管理界面、用法洞察面板（`"Token activity"`、`"Peak daily tokens"`、`"Longest streak"`）、**`Fast mode`**、Credits 购买结果事件及 SQLite `outboxRow` + `OutboxDrainWorker` 队列（`gpt-*` slug `9 ↔ 9` 零增减）。

---

## 其他平台近期重点版本

- **Desktop（macOS / Linux）`26.1123.101703`（2026-12-03）** — [精简版](codex/2026-12-03_26.1123.101703.md) · [完整详情](full/codex/2026-12-03_26.1123.101703.md)
  - 渲染端小补丁（macOS 增量包 `2.88` MB、Linux `.deb` `−7.5` KB，双端零增删），落地与 Windows `13983.0` 完全一致的四项任务/活动面板调整（`796764`、`391101`/`643123`、`300246`、`436206`），完成三端 `webview.asar` 逐文件同源闭合（Win `13983.0` == macOS `101703` `14,517/14,517`，定位 macOS/Linux 主 chunk 恒差 `4` B 为 `,U:o`），主进程、`65` 语种、MCP 工具面、Codex 引擎（`0.173.0-alpha.4.1`）与 Chromium（`158.0.8127.89`）均零变化。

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
