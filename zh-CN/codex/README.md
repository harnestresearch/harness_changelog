# ChatGPT / Codex 版本变更历史

[English](../../codex/README.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](../full/codex/README.md)

覆盖 `mac`、`win`、`ubuntu`、`ios`、`android` 五端共 **447** 个统一版本号（`26.x` 桌面端系列 **237** 个版本 + `1.x` 移动端及早期 macOS 系列 **210** 个版本，另含独立分析文档 [android-1.2026.300](2026-10-31_android-1.2026.300.md)）的完整索引。

## 五端覆盖概览

| 平台 | 分发渠道 / 包名 | 收录版本数 | 版本范围 | 最新版本 |
|---|---|---|---|---|
| `mac` | macOS（`ChatGPT.app` / `Codex.app` Sparkle & Cask） | 314 | `1.2024.136` → `26.1215.22330` | [26.1215.22330](2026-12-18_26.1215.22330.md) |
| `win` | Windows（`OpenAI.ChatGPT` / `OpenAI.Codex` MSIX & Winget） | 25 | `26.1013.4894.0` → `26.1215.2850.0` | [26.1215.2850.0](2026-12-18_26.1215.2850.0.md) |
| `ubuntu` | Ubuntu / Debian APT（`chatgpt` `.deb`） | 84 | `26.803.81509` → `26.1215.22330` | [26.1215.22330](2026-12-18_26.1215.22330.md) |
| `ios` | iOS App Store（`com.openai.chat`） | 136 | `1.2024.233` → `1.2026.307` | [1.2026.307](2026-11-09_1.2026.307.md) |
| `android` | Android（`com.openai.chatgpt`） | 139 | `1.0.0016` → `1.2026.342` | [android-1.2026.342](2026-12-13_android-1.2026.342.md) |

## `26.x` 桌面端系列索引（`mac` / `win` / `ubuntu`，最新 → 最早）

| 版本 | 覆盖平台 | 发布日期 | 核心亮点 |
|---|---|---|---|
| [26.1215.2850.0](2026-12-18_26.1215.2850.0.md) | `win` | 2026-12-18 | 官方 Windows `x64` MSIX 静态差分（`26.1212.5555.0 → 26.1215.2850.0`，内部映射 `26.1212.42035` / `42895` → `26.1215.22330` / `43690`，MSIX `+5.12` MB / 解包 `+10.78` MB，`+13 / −0 / 209` 变）：同日大版本追平更新，在 macOS/Linux 发布后约 `6.5` 小时内闭合三端 `22330` 收敛（固定入口晚于版本化直链 `18` 秒切换）；终止 Windows 连续两版零引擎重编记录并升级 **Codex CLI `0.178.0-alpha.5 → 0.179.0-alpha.5.1`**（`codex.exe` `+5.32` MB、`TimeDateStamp 0x6b1d9c86 → 0x6b2334b2`；`sandbox-service` `−1.23` MB；`sandbox-setup` `+18.9` KB；`code-mode-host` `+504` B；`rg.exe` 等尺寸轮换）；**Chromium `159.0.8154.108`**（Electron `42.3.0`）版本号不变而 **`chrome.dll` 原地收缩 `−3.45` MB** 且 `TimeDateStamp` 维持 `0x6b2077ac`（`55` 份 `locales/*.pak`、`resources.pak` 与 V8 快照未动）；改动全部 `12` 个 `.vite/build/*.js`（`app.asar` `+154.1` KB、`app-server-host.js` `+864.8` KB ≈ `+41.6%`）、`64 / 65` 份 `native-menu-locales`（`+native.ssh.remoteJobsUnconfirmed` / `−meetings.tray.listen`）及 `windows-account.node` / `windows-updater.node`（不含 macOS 专属 `Spot.app` / `Skydive.app`）；`webview.asar` 全量重建（`+9.77` MB，主 chunk `785732.d12e4064ba → 749749.8be22a1a20` `+542.8` KB，入口脚本 `6 → 24`，CSP `+app://fs/thread-images/`，闭合 Win↔macOS `15,227/15,229` 与 Win↔Linux `15,304/15,306`）；新增 `13` 份跨平台 `captchaGuidance` / CUA 文件，`2` 份 `.mcp.json` 不变（`server.mjs` `+48` B 三端同 SHA-256 `d5b5661d…`，移除 `developer-message`），`5` 项 App 线插件升至 `26.1215.22330`（`browser-service.mjs` `+21.8` KB），独立插件 `plan`（`0.45.2`）与 `visualize`（`1.1.0`）内容更新 |
| [26.1215.22330](2026-12-18_26.1215.22330.md) | `mac`、`ubuntu` | 2026-12-18 | 官方 macOS `arm64` 与 Linux `amd64` 静态差分（`26.1212.42035` / `42895` → `26.1215.22330` / `43690`，Ed25519 与 `gpgv` 验签通过）：跨日期段大版本更新（macOS `.zip` `+27.31` MB / `+3.80%`、增量包 `150.30` MB ≈ `20.1%`；Linux `.deb` `+3.81` MB / `Installed-Size +12,048` KB），终止连续三版零引擎重编记录并升级 **Codex CLI `0.178.0-alpha.5 → 0.179.0-alpha.5.1`**（`buildCommit 9776d3c2… → 57b32ed8…`，macOS `+4.95` MB / Linux `+5.91` MB；`rg` 仅 macOS 轮换）；macOS 专属引入 **`Spot.app`**（`com.openai.sky.app`、`"ChatGPT Dot"`、`86` 文件 / `54.5` MB、`26.1216.1002597`、`LSUIElement: true`、最低 macOS `26.0`），`Skydive.app` 同线重编至 `26.1216.1002597`（`−351.5` KB、删 `3` 媒体），`Codex Computer Use.app` 及四个 macOS sky 线插件升至 `1.0.1002597`，同时退场 `native/devicecheck.node`、`devicecheck` 脚本与门控 `586806084`；**Chromium `159.0.8154.108`**（Electron `42.3.0`）版本号不变但主二进制原地收缩重编（macOS `−3.56` MB / Linux `−3.58` MB；Linux `.pak` 与快照零变化）；全部 `12` 个 `.vite/build/*.js` 主进程顶层文件均变化（`app-server-host.js` `+821.1` KB ≈ `+40%`），`64 / 65` 份 `native-menu-locales` 变动（`+native.ssh.remoteJobsUnconfirmed` / `−meetings.tray.listen`）；`webview.asar` 全量重建（macOS `+10.55` MB / Linux `+9.77` MB，双端 `15,218 / 15,220` 同字节，主 chunk `785732 → 749749`，入口脚本 `6 → 24`，CSP 新增 `app://fs/thread-images/`，静态接入多标签 app-shell 窗口壳、Dot 伴侣、钱包/积分购买、Calpico 消息房间与 `chatgptsci_*` SKU）；`.mcp.json` 不变（`server.mjs` `+48` B 移除 `developer-message`），`@oai/sky 0.8.8` / `@oai/cua 0.2.10` / `@oai/cua-repl 0.1.9` 升级并新增 `captchaGuidance` 文档及 `browser-service.mjs`（`+21.8` KB），独立插件 `plan`（`0.45.2`）与 `visualize`（`1.1.0`）内容更新（与 Windows `26.1215.2850.0` 共享 `22330` 线） |
| [26.1212.5555.0](2026-12-17_26.1212.5555.0.md) | `win` | 2026-12-17 | 官方 Windows `x64` MSIX 静态差分（`26.1212.4238.0 → 26.1212.5555.0`，跳过未挂出的 `26.1212.5073.0`；内部映射 `26.1212.32238` / `41890` → `26.1212.42035` / `42895`，MSIX `+32.9` KB / 解包 `+162.5` KB，`+1 / −1 / 186` 变更）：壳层重编两步合一追平更新，闭合三端 `42035` 线收敛（同期核查确认 macOS Sparkle 与 Linux APT 仍停留 `26.1212.42035` 逐字节未变）；**Chromium 跨 patch 升级 `159.0.8154.59 → 159.0.8154.108`**，**Electron 维持 `42.3.0`** 不变（`chrome.dll` `+268.3` KB、`ChatGPT.exe` `−33.3` KB、其余 `7` 件尺寸变化 PE 净 `−78.3` KB、`5` 件等尺寸重编 PE、`resources.pak` `+152` B、双 V8 快照、`55` 份 `locales/*.pak` `+3.1` KB、`159.0.8154.59.manifest → .108.manifest`；`4` 件微软 redistributable 纯重签；中级 CA `G 022 [AOC] → G 028 [EOC]`）；`app.asar`（`0` B 差量、`55` 变）无 `.js` 源码改动（`package.json`、`.owl-cjs-cache.json` + `49` 件再生成 `.owl-cjs-cache`、`4` 份 `.codex-native-module-build.json`）；`webview.asar` 累计轻重建（`+2,441` B、`+14/−14` 改名、`2` 份 HTML 指针变动，CSP 零变化），主 chunk `785732.d12e4064ba`（`+2,013` B）与 macOS `42035` 同字节，伴随唯一换号 `903295 → 735515`（`−858` B），累计吸收 `41233` 线 `grpc_event` 遥测扩张（主 chunk `+7` / `4`；全树 `+6` / `5`；其余 `7` 类全等），落入 `42035` 线唯一真代码变化 `832345` `getMenuPortalContainer` 预备接线（`+421` B，provider 未随包），闭合 Win↔macOS `15,104/15,106` 与 Win↔Linux `15,123/15,125`；Codex CLI 引擎（`0.178.0-alpha.5`、`buildCommit 9776d3c2…`）零重编（Windows 实包连续第二版 / 连续第四条桌面线），MCP（`9` 工具、`server.mjs` `167be62c…`）及 `@oai` 版本/文档均零变化 |
| [26.1212.42035](2026-12-16_26.1212.42035.md) | `mac`、`ubuntu` | 2026-12-16 | 官方 macOS `arm64` 与 Linux `amd64` 静态差分（`26.1212.41233` / `42490` → `26.1212.42035` / `42895`，Ed25519 与 `gpgv` 验签通过；macOS `appcast.xml` 中间条目 `26.1212.41730` / `42668` 未拆包）：双端同步壳层重编更新，**Chromium 升级 `159.0.8154.59 → 159.0.8154.108`**（自 `26.1209.21055` 以来首个实质版本变化，上游 `8154` 分支前进 `846` 提交），**Electron 维持 `42.3.0`** 不变；macOS `Codex Framework` 目录整树改名（`+280 / −280`）且主二进制重编（`+429.2` KB，全量 `.zip` `+185.7` KB，Sparkle 增量包 `22.93` MB ≈ `3.19%`），Linux 重编 `ChatGPT`（`+69.6` KB）、`4` 个共享库、`resources.pak`、`55` 个 `locales/*.pak`、crashpad 与 V8 快照（`.deb` `−7.4` KB / `Installed-Size +72` KB）；主进程 JS 源码字节零变化（`app.asar` macOS `+4` B / Linux `0` B，各 `53` 变＝`package.json`、两份 `.codex-native-module-build.json` 与 `49` 件再生成 `.owl-cjs-cache` 及索引）；`webview.asar`（双端 `+421` B，连续第三版 `15,091 / 15,093` 同字节）`8` 类字符串集合（含 `grpc_event`）全等零漂移，唯一真代码变化为 `832345`（`+421` B）的 `getMenuPortalContainer?.()` 预备接线（provider 未随包）；Codex CLI（`0.178.0-alpha.5`）连续第三版零引擎重编，`Skydive.app`、`Codex Computer Use.app`、`cua_node` 依赖与 MCP（`9` 工具、`server.mjs`）均逐字节不变（`browser-service.mjs` 仅版本串轮换；Windows Store 指针跳切 `26.1212.5555.0`/`42035`，跳过未挂出的 `5073.0`，CDN MSIX 404） |
| [26.1212.41233](2026-12-16_26.1212.41233.md) | `mac`、`ubuntu` | 2026-12-16 | 官方 macOS `arm64` 与 Linux `amd64` 静态差分（`26.1212.32238` / `41890` → `26.1212.41233` / `42490`，Ed25519 与 `gpgv` 验签通过）：极小同步更新（macOS `.zip` `+5,577` B / `+0.0008%`、增量包 `2.85` MB ≈ `0.40%`；Linux `.deb` `−12,468` B / `Installed-Size +2` KB；双端全包零增删，macOS `132` 变 / Linux `21` 变且 Linux `.deb` 无任何二进制变化件）；唯一实质变动为 `webview.asar` 渲染端遥测面扩张（双端同增 `+2,020` B，双端 `15,091 / 15,093` 同字节，主 chunk `785732` `+2,013` B，唯一换号分块 `903295 → 735515` `−858` B，CSP 零变化），七类非遥测字符串集合连出现计数均零漂移，新增 **`+11` 项 `grpc_event` 事件名**覆盖 Artifacts（`artifact_session`/`codex_artifacts`/`execute_artifact_code`/`inspect_artifact`）、Spaces Sheets / 办公文档（`create_presentation`/`create_spaces_sheet`/`create_spreadsheet`/`import_spaces_sheet`）、Desktop Routing（`desktop_routing_calls`/`desktop_routing_turn`）与 Voice Chat（`voice_chat`）；`app.asar` 全面静止（双端 `0` B 差量，唯一变化件＝`package.json` 版本/构建号两行，`65` 语种菜单零变化）；Codex CLI（`0.178.0-alpha.5`）与 Chromium（`159.0.8154.59`）连续第二版零重编，macOS 专属 `Skydive.app` / `Codex Computer Use.app` / `computer-*` 插件（`1.0.1002552`）、`@oai/cua` / `@oai/cua-repl` 文档及 MCP（`9` 工具、`server.mjs`）全部逐字节不变（`browser-service.mjs` 仅两处版本串轮换；Windows Store 指针切 `26.1212.5073.0`/`41233`，CDN MSIX 404） |
| [26.1212.4238.0](2026-12-15_26.1212.4238.0.md) | `win` | 2026-12-15 | 官方 Windows `x64` MSIX 静态差分（`26.1212.2500.0 → 26.1212.4238.0`，内部映射 `26.1212.21740` / `41015` → `26.1212.32238` / `41890`，MSIX `+457.4` KB / 解包 `+387.4` KB，零增删、`129` 变更）：小幅追平更新，闭合三端 `32238` 线收敛（同期核查确认 macOS Sparkle 与 Linux APT 仍停留 `26.1212.32238` 逐字节未变）；Windows 首次整轮零二进制重编——全部 `6` 件 Codex/rg 引擎族 PE（`0.178.0-alpha.5`、`buildCommit 9776d3c2…`，`TimeDateStamp`/`.text` 恒等）及全部 `19` 件 Chromium `159.0.8154.59` 壳 PE（`chrome.dll` 回归纯重签，中级 CA `G 024 [AOC] → G 022 [AOC]`）均为纯 Authenticode 重签；`app.asar`（`−3,689` B，与 macOS/Linux 同差）主进程 JS 零改动，全 `65` 语种 `native-menu-locales` 整体退场 `sidebarFeatureNavigation.space.newPage` 并打磨文案，另刷新 `4` 份 `.codex-native-module-build.json` 哈希清单（不含 macOS 专属 `Skydive.app` 与 `Codex Computer Use.app` `1002552` 重建）；`webview.asar` 轻重建（`+391.3` KB、`+10` 文件，主 chunk `785732.dc176e03e0` `+637` B 与 macOS `32238` 同字节、主 chunk 八类全等，全树新增 `5` 项 model-picker power-slider orbit/lenses `data-*` 属性与 `2` 项遥测 `burst_canceled`/`persistent_mode`，CSP 不变，闭合 Win↔macOS `15,104/15,106` 与 Win↔Linux `15,123/15,125`）；`@oai/cua` 从 `read_core` 裁掉 CAPTCHA 确认补充块（退场 `CONFIRMATION_ADDENDUM`）且 `@oai/cua-repl` 三平台指令增补收到 model change announcement 时调用 `await cua.rewriteDocumentation()`；MCP 零变化（`9` 工具、`server.mjs` 延续三端同哈希 `167be62c…`） |
| [26.1212.32238](2026-12-15_26.1212.32238.md) | `mac`、`ubuntu` | 2026-12-15 | 官方 macOS `arm64` 与 Linux `amd64` 静态差分（`26.1212.21740` / `41015` → `26.1212.32238` / `41890`，Ed25519 与 `gpgv` 验签通过）：双端同步小幅更新（macOS `.zip` `+525.9` KB、增量包 `55.5` MB ≈ `7.7%`；Linux `.deb` `+765.0` KB / `Installed-Size +378` KB；双端全包零增删），macOS 专属伴随应用 `Skydive.app` 独立版本线重建（`26.1213.1002518 → 26.1214.1002552`，`MacOS/Skydive` `+71.2` KB，刷新 `DockArtwork` plist 与图标），`Codex Computer Use.app` 及四个 macOS 专属 `computer-*` 插件同步轮换 `1002552`；全 `65` 语种 `native-menu-locales` 整体退场 `sidebarFeatureNavigation.space.newPage` 并打磨更新/关于页/恢复/退出文案，主进程 JS 零改动（双端 `app.asar` 同降 `−3,689` B）；`webview.asar` 轻重建维持主 chunk `785732`（`+637` B、主 chunk 八类全等，双端 `15,091/15,093` 同字节），全树口径新增 `5` 项 model-picker power-slider orbit/lenses `data-*` 属性与 `2` 项遥测（`burst_canceled`/`persistent_mode`），CSP 不变；`@oai/cua` 重构文档发射流程且 `@oai/cua-repl` 三平台指令新增收到 model change announcement 时调用 `await cua.rewriteDocumentation()`；Codex CLI（`0.178.0-alpha.5`）、Electron/Chromium（`159.0.8154.59`）与 MCP 零重编/零功能变化（Windows Store 指针切 `26.1212.4238.0`/`32238`，CDN MSIX 404） |
| [26.1212.2500.0](2026-12-15_26.1212.2500.0.md) | `win` | 2026-12-15 | 官方 Windows `x64` MSIX 静态差分（`26.1209.5187.0 → 26.1212.2500.0`，内部映射 `26.1209.41427` / `40556` → `26.1212.21740` / `41015`，MSIX `+2.38` MB / 解包 `+3.37` MB，`+217 / −24 / 270` 变更）：中大量级追平更新，闭合三端 `21740` 线收敛（同期核查确认 macOS Sparkle 与 Linux APT 仍停留 `26.1212.21740` 逐字节未变）；引入本地 PDF/XLSX 解析栈（`cmaps/` ×169 + `standard_fonts/` ×16 + `unpdf`/`ssf`/`sax` + `document-search-worker.js` `65.2` KB → `1.78` MB）并重构 `visualize` 插件（`−19` `charts/*` → `components/*` ×9 + `acorn.mjs`/`check.mjs`/`save.py`；不含 macOS 专属 `Skydive.app` 与四个 `1.0.1002518` 插件）；全部 `5` 件 Codex PE 引擎换挡重编 `0.177.4 → 0.178.0-alpha.5`（`codex.exe` `+11.09` MB、`buildCommit 50c90d2e… → 9776d3c2…`，内置工具面零增减），Chromium `159.0.8154.59` 同版壳重编（`chrome.dll` `+28.2` KB、`libEGL.dll` `−8` B；其余 `16` 件纯重签，中级 CA `G 028 [EOC] → G 024 [AOC]`）；MCP 新增 `create_side_chat`（`approval_mode: "prompt"`），`server.mjs`（`+3.4` KB，六通道 `renderModelContext` encoder）重新收敛至三端同哈希 `167be62c…`；`webview.asar` 全量重建（`+210` 文件，主 chunk `448563 → 785732.4ce485c45f` `+453.9` KB 与 macOS `21740` 同字节，入口 `5 → 6`，三端同哈希 `_octane/data-worker.js`，CSP 移除 `wss://realtime.*.com/phone`，`grpc_event +214/−83`，闭合 Win↔macOS `15,079/15,081` 与 Win↔Linux `15,113/15,115`）；主进程 `app.asar`（`+1.90` MB，`codex_desktop:*` IPC `18 ↔ 18`，新增云环境 protobuf、`codex-app-{turn-metadata,sidebar-sync}`［不含 `codex-app-skydive`］与 `65` 语种菜单）叠加 `cua_node` `sharp 0.35.6` 收编（`−12.38` MB，`bin/node_repl.exe` `−13.18` MB，`@oai/sky 0.8.6`） |
| [26.1212.21740](2026-12-15_26.1212.21740.md) | `mac`、`ubuntu` | 2026-12-15 | 官方 macOS `arm64` 与 Linux `amd64` 静态差分（`26.1209.41427` / `40556` → `26.1212.21740` / `41015`，Ed25519 与 `gpgv` 验签通过）：中大量级更新（macOS `.zip` `+30.4` MB、增量包 `174.4` MB ≈ `24.3%`；Linux `.deb` `+1.36` MB / `Installed-Size +16` MB），macOS 专属引入全新 `42` 文件伴随应用 `Skydive.app`（`com.openai.sky.dive` `26.1213.1002518`、`LiveKitWebRTC.framework`、`SkydiveHelper.plist` LaunchAgent，配套 `codex-app-skydive` RPC 并退场 `native-companion`）；双端新增本地 PDF/XLSX 解析栈（`cmaps/` ×169 + `standard_fonts/` ×16 + `unpdf`/`ssf`/`sax`）并重构 `visualize` 插件（撤除 `19` 篇单图文档 → 模块化 `components/*` + `acorn.mjs`/`check.mjs`/`save.py`）；Codex CLI 引擎切回 alpha 线 `0.177.4 → 0.178.0-alpha.5`（macOS `+6.3` MB / Linux `+7.5` MB，`buildCommit 50c90d2e… → 9776d3c2…`，无新顶层内置工具；Chromium `159.0.8154.59` 同版壳重编）；MCP 新增 `create_side_chat` 工具（`approval_mode: "prompt"`）且 `server.mjs` 引入 model-context encoder（`+3.4` KB）；主进程 `app.asar`（`+7.0%`/`+6.8%`）新增 `projectTurnMetadata`（模块 `335`）、重编 `AsbRpcClient`/`PortalProtocol`（`584 → 428`）并新增 `codex-app-{turn-metadata,sidebar-sync}` RPC；`webview.asar` 全量重建（双端 `15,066/15,068` 同字节，主 chunk `448563 → 785732` `+5.1%`，新增 `workers/` `5` 件音频 worklet、`_octane/data-worker.js`、`33` 件 `System.*` `.NET WASM` 程序集，CSP 移除 `wss://realtime.*.com/phone`，`grpc_event +214/−83`）；`@oai/sky 0.8.6`、Node `v24.24.0` 与 `sharp 0.35.6` 升级（Windows Store 指针切 `26.1212.2500.0`/`21740`，CDN MSIX 404） |
| [26.1209.5187.0](2026-12-13_26.1209.5187.0.md) | `win` | 2026-12-13 | 官方 Windows `x64` MSIX 静态差分（`26.1209.4107.0 → 26.1209.5187.0`，内部映射 `26.1209.32027` / `39845` → `26.1209.41427` / `40556`，MSIX `+56.5` KB / 解包 `+418.9` KB，零增删、`123` 变更）：三端同步小补丁轮，全部 `5` 件 Codex PE 引擎重编升至 `0.177.4`（`codex.exe` `+391.2` KB、`sandbox-service` `+28.2` KB、`code-mode-host` `−6.1` KB、`buildCommit 58a34cde… → 50c90d2e…`，引擎内置工具面零增减），Chromium 停留在 `159.0.8154.59` 零重编（`18` 件壳族 PE 纯重签，中级 CA `G 026 [EOC] → G 028 [EOC]`）；渲染端主 chunk `448563.52dbe3f1e8`（`−1,756` B，与 macOS `41427` 同哈希；闭合三端 `41427` 收敛：Win↔macOS `14,920/14,921`、Win↔Linux `14,903/14,905`）将 `codex_onboarding` 与 `workspace_lookup_result` 下沉至 `942151`、`968828` 与换号 `295540 → 896463` 三个异步 chunk（各 `+2.2` KB）并落地 `"/"` 路由 `hideFirstNewThreadOnboardingPromos`；主进程新增全局状态键 `local-work-originator-cutoff-at-ms`（`early-bootstrap-868` `+137` B / `916` `+169` B）与工作模式 `defaultToEveryday`（`STEPS_PROSE` 回退，渲染端 `925098` `+68` B 同步跟进）；MCP、技能与 `cua_node` 版本均零变化 |
| [26.1209.41427](2026-12-13_26.1209.41427.md) | `mac`、`ubuntu` | 2026-12-13 | 官方 macOS `arm64` 与 Linux `amd64` 静态差分（`26.1209.32027` / `39845` → `26.1209.41427` / `40556`，Ed25519 与 `gpgv` 验签通过）：同步小补丁偏中量更新（macOS `.zip` `+168.3` KB、增量包 `26.79` MB ≈ `3.9%`；Linux `.deb` `+92.8` KB；双端零增删），闭合 Sparkle `41427 ↔ 40556` 版本号与构建号分叉，Codex CLI 引擎补丁升级 `0.177.3 → 0.177.4`（`buildCommit 58a34cde… → 50c90d2e…`、内置工具面零增减，Chromium 停留在 `159.0.8154.59`）；渲染端主 chunk `448563`（`−1,756` B，双端 `webview.asar` `14,903/14,905` 同字节）将 `codex_onboarding` 与 `workspace_lookup_result` 下沉至 `942151`、`968828` 与换号 `295540 → 896463` 三个异步 chunk（各 `+2.2` KB），落地按 `outcome` 上报的引导漏斗遥测与 `"/"` 首新线程引导推广抑制（`hideFirstNewThreadOnboardingPromos`）；主进程新增全局状态键 `local-work-originator-cutoff-at-ms`（`early-bootstrap-868` `+137` B / `916` `+169` B）与工作模式 `defaultToEveryday`（`STEPS_PROSE` 回退，渲染端 `925098` `+68` B 同步跟进）；MCP（`server.mjs` 与 `.mcp.json`）、技能与 `cua_node` 版本均零变化 |
| [26.1209.4107.0](2026-12-13_26.1209.4107.0.md) | `win` | 2026-12-13 | 官方 Windows `x64` MSIX 静态差分（`26.1209.2770.0 → 26.1209.4107.0`，内部映射 `26.1209.22210` / `38863` → `26.1209.32027` / `39845`，MSIX `+80.9` KB / 解包 `+124.4` KB，零增删、`123` 变更）：同步小补丁追平轮，全部 `5` 件 Codex PE 引擎重编升至 `0.177.3`（跳过 `0.177.2`，`codex.exe` `+95.2` KB，引擎内置工具面零增减），Chromium 停留在 `159.0.8154.59` 零重编（`18` 件壳族 PE 纯重签，中级 CA `G 022 [AOC] → G 026 [EOC]`）；渲染端主 chunk `448563.33b4b6548c`（`+10,175` B，与 macOS `32027` 同哈希）新增 DeviceCheck 降级面（Statsig 门控 `586806084` = `deviceCheckFallbackEnabled()`、`devicecheck_native_unavailable`/`devicecheck_unsupported_device` 并由主进程主 bundle `916` `+482` B 同步承接）与 `usage_based` 席位识别，闭合三端 `32027` 收敛（Win↔macOS `14,918/14,920`、Win↔Linux `14,903/14,905`）；主进程落地 SQLite 迁移 `20261212005100`（`local_thread_catalog` 增 `originator TEXT` 并重置本地同步状态与检查点）；MCP、技能与 `cua_node` 版本均零变化（同期渠道核查观测到下一线 `26.1209.41427` 已在 macOS/Linux 上架且 `windows-store-update.json` 切 `5187.0`、CDN MSIX 404，本条目未取证） |
| [26.1209.32027](2026-12-12_26.1209.32027.md) | `mac`、`ubuntu` | 2026-12-12 | 官方 macOS `arm64` 与 Linux `amd64` 静态差分（`26.1209.22210` / `38863` → `26.1209.32027` / `39845`，Ed25519 与 `gpgv` 验签通过）：同步小补丁更新（macOS `.zip` `+51.0` KB、增量包 `19.98` MB ≈ `2.9%`；Linux `.deb` `+90.0` KB；双端零增删），Codex CLI 引擎补丁升级 `0.177.1 → 0.177.3`（跳过 `0.177.2`、`buildCommit 68bee04c… → 58a34cde…`、内置工具面零增减，Chromium 停留在 `159.0.8154.59`）；渲染端主 chunk `448563`（`+10,175` B，双端 `webview.asar` `14,903/14,905` 同字节）新增 DeviceCheck 降级冷却重试面（Statsig 门控 `586806084` = `deviceCheckFallbackEnabled()`、`retryDeviceCheckAt`/`deviceCheckCoolingDown()`、结构化 `devicecheck_*` 错误分类族并由主进程主 bundle `916` `+481` B 同步承接）与 `usage_based` seat_type 识别；主进程三处同构落地 SQLite 迁移 `20261212005100_add_local_thread_catalog_originator`，为 `local_thread_catalog` 增加 `originator TEXT` 列并重置本地同步状态；MCP（`server.mjs` 与 `.mcp.json`）、技能与 `cua_node` 版本均零变化（Windows Store 指针切 `26.1209.4107.0` / `32027`，CDN MSIX 404） |
| [26.1209.2770.0](2026-12-12_26.1209.2770.0.md) | `win` | 2026-12-12 | 官方 Windows `x64` MSIX 静态差分（`26.1209.2433.0 → 26.1209.2770.0`，内部映射 `26.1209.21633` / `38623` → `26.1209.22210` / `38863`，MSIX `−42.1` KB / 解包 `−65.6` KB，零增删、`123` 变更）：三端同步小补丁轮，全部 `5` 件 Codex PE 引擎由预发布转为稳定版重编（`0.177.0-alpha.2.1 → 0.177.1`，`codex.exe` `−78.3` KB，引擎内置工具面零增减），Chromium 停留在 `159.0.8154.59` 零重编（`18` 件壳族 PE 纯重签，中级 CA `G 023 → G 022 [AOC]`）；主进程 `app-server-host.js`（`+373` B）新增 `getRequestAuthenticatedPrincipal("transport") → getConnectedTransportPrincipal()` 并于 `app-server-host-240` 做三处翻页/恢复微调；渲染端主 chunk `448563.6989a96064`（`+688` B，与 macOS `22210` 同哈希）唯一新增 `+activity_label` 用量遥测回退并闭合三端 `22210` 收敛（Win↔macOS `14,920/14,921`、Win↔Linux `14,903/14,905`）；MCP、技能与 `cua_node` 版本均零变化 |
| [26.1209.22210](2026-12-12_26.1209.22210.md) | `mac`、`ubuntu` | 2026-12-12 | 官方 macOS `arm64` 与 Linux `amd64` 静态差分（`26.1209.21633` / `38623` → `26.1209.22210` / `38863`，Ed25519 与 `gpgv` 验签通过）：三端同步小补丁轮（macOS `.zip` `+8.8` KB、增量包 `19.9` MB ≈ `2.9%`；Linux `.deb` `−1.8` KB；双端零增删），唯一结构性变化为 Codex CLI 引擎稳定版化重编（`0.177.0-alpha.2.1 → 0.177.1`，macOS `CodexCLI.app` 全树更新、内置工具面零增减，Chromium 停留在 `159.0.8154.59`）；主进程 `app-server-host.js` 新增 transport 域鉴权主体（`getRequestAuthenticatedPrincipal("transport") → getConnectedTransportPrincipal()`）并配合 `app-server-host-691` 三处翻页/恢复微调；渲染端主 chunk `448563`（`+688` B，双端 `webview.asar` `14,903/14,905` 同字节）唯一新增 `+activity_label` token 用量遥测回退；MCP（`server.mjs` 与 `.mcp.json`）、技能与 `cua_node` 版本均零变化 |
| [26.1209.2433.0](2026-12-11_26.1209.2433.0.md) | `win` | 2026-12-11 | 官方 Windows `x64` MSIX 静态差分（`26.1201.5006.0` → `26.1209.2433.0`，内部映射 `26.1201.41126` / `33981` → `26.1209.21633` / `38623`，直接取代未上架的 `2095.0`/`21055`）：跨两轮大更新（MSIX `+45.8` MB / 解包 `+82.0` MB），`5` 件 Codex PE 引擎跨两整版升至 `0.177.0-alpha.2.1`（`codex.exe` `+2.96%`），Chromium 跨大版本升至 `159.0.8154.59`（`12` 件 PE 重编 + `55` 个 `locales/*.pak`，CA 由 `G 028 [EOC]` 切至 `G 023 [AOC]`）；`native/browser-use-peer-authorization.node` 首次进入 Windows；主进程 IPC 减半（`30 → 18`，与 Linux 等集）并补齐 `app-data.js`/`document-search-worker.js`；`webview.asar` 全量重建 `+64.2` MB（`+graphics-prewarmer.html`、Sentinel CSP，闭合三端 `21633` 收敛：Win↔macOS `14,920/14,921`、Win↔Linux `14,903/14,905` 同字节）；Windows `.mcp.json` 首获 `CODEX_MCP_PARENT_BINDING_ID`（`server.mjs` 三端同哈希，`−desktop-review`、重做 `hatch-pet`），`cua_node` 三端版本对齐 |
| [26.1209.21633](2026-12-11_26.1209.21633.md) | `mac` | 2026-12-11 | 官方 macOS `arm64` 静态差分（`26.1209.21055` / `38415` → `26.1209.21633` / `38623`，Ed25519 验签通过）：小补丁对齐更新（全量 `.zip` `+9.82` MB、增量包 `10.3` MB ≈ `1.5%`），闭合与 Linux `21633` 的版本号分叉（双端 `webview.asar` 交集 `14,905` 中 `14,903` 逐字节一致；Linux APT 确认仍停留 `21633`）；`plugin-signatures/openai-bundled/` 整树回归（`+37` 文件，反转 `21055` 移除并与 Linux 对齐）；主 chunk `448563` `+1,768` B（`+local-computer-disabled`、`+location-unavailable`、`−persistent-mode-tip-seen-v1` 实现双端持久化键全对齐）；Codex 引擎（`0.177.0-alpha.2.1`）、Chromium（`159.0.8154.59`）、`cua_node`、主进程与 MCP 工具面零功能变化，`121` 件等尺寸批量重签 |
| [26.1209.21055](2026-12-11_26.1209.21055.md) / `26.1209.21633`（`ubuntu`） | `mac`、`ubuntu` | 2026-12-11 | 官方 macOS `arm64` 与 Linux `amd64` 静态差分（`26.1204.51411` → macOS `26.1209.21055` / Linux `26.1209.21633`，构建号 `38415`，双端版本号首次分叉但构建同源）：大型更新（macOS `.zip` `+12.7` MB、增量包 `182.0` MB；Linux `.deb` `+23.3` MB），Chromium 跨大版本 `158.0.8127.108 → 159.0.8154.59`（Linux 全壳 + `55` 个 `locales/*.pak`，macOS `Codex Framework` 移除 `PrivacySandboxAttestationsPreloaded`）、Codex CLI 跨整版 `0.176.0-alpha.10 → 0.177.0-alpha.2.1`（macOS `+2.4%` / Linux `+2.25%`）；主进程 `codex_desktop:*` IPC 减半（`32 → 18`，`−15 / +1` `+connect-browser-page`，渲染端 `+app-server-window-port`）并退场多组事件族，新增常驻 `document-search-worker.js`（`65.2` KB 本地文档检索，格式抽取器懒加载分块不在包内）；`webview.asar` 全量重建并增肥 `+35.7` MB（双端 `14,591/14,594` 同字节，三 HTML CSP 显式放行 Sentinel 并增 `7` 个 token 面，`codex-app-octane-shell` 转数值门控 + `data-octane-*`，新增 `617` 文件 `orbit-character` 角色包与 `.NET WASM` 重建，模型 slug `57 → 55`）；`codex_app` `.mcp.json` 首次变更（`−omit_tools_from`、`+CODEX_APP_TOOLS_CALLER_HOST_ID`）且 `server.mjs` `+12.3` KB（扩张 `heartbeat` + `cron` 自动化，工具集净增减静态未定论待 `tools/list`）；移除 `desktop-review`、重做 `hatch-pet`（`+19 / −9`），`@oai/sky 0.8.5`、`plan 0.44.1`、`visualize 1.0.132`，`plugin-signatures` 出现平台分歧（macOS 整树移除、Linux 保留重签；Windows Store 指针已切 `26.1209.2095.0` / `21055`，CDN MSIX 404） |
| [26.1204.51411](2026-12-09_26.1204.51411.md) | `mac`、`ubuntu` | 2026-12-09 | 官方 macOS `arm64` 与 Linux `amd64` 静态差分（`26.1201.41126` → `26.1204.51411`，构建号 `36969`）：中量级更新，连续缩量后首次转增（macOS `.zip` `+16.6` MB、增量包 `123.6` MB；Linux `.deb` `+16.7` MB），Codex 引擎跳过 `0.175` 跨整版升至 `0.176.0-alpha.10`，Chromium 维持 `158.0.8127.108` 做轻量同版重编（`.pak`/快照零变化）；`webview.asar` 全量重建并扩容 `+28.5` MB（42 语言本地听写 `.dict` 词典 + `en_US.trie.gz`、`13` 个商务升级 `.glb` 3D 模型、`graphics-prewarmer.html`、`1.65` MB 根级 CSS、`agent-live.mp4`、`trusted-access` AWS PDF；新增门控 `codex-app-octane-shell` + `data-octane-*` 与 `chatgpt-meetings`；裁撤 `11` 个内部 `-priority`/`-ultrafast`/`-wm` 模型 slug `68 → 57`）；主进程新增 `app-data.js` 宿主及 `connect-app-data-worker`/`record-meeting-click` 两条 IPC（`30 → 32`）；MCP 工具面零增减（`server.mjs` `+14` B 首句 `"Schedule reminders and automations."`）；`9` 个 App 线插件统一对齐至 `26.1204.51411`（`visualize` `1.0.131`），`cua_node` 三线回升（`@oai/cua 0.2.9`/`@oai/cua-repl 0.1.8`/`@oai/sky 0.8.3`；Windows 仍停留 `26.1201.5006.0`） |
| [26.1201.5006.0](2026-12-05_26.1201.5006.0.md) | `win` | 2026-12-05 | 官方 Windows `x64` MSIX 静态差分（`26.1123.13983.0` → `26.1201.5006.0`，内部映射 `26.1123.101703` → `26.1201.41126` / 构建号 `33981`）：追平 `41126` 跨平台大版本（MSIX `−8.0` MB / 解包 `−25.6` MB），`5` 件 Codex PE 引擎跨整版升至 `0.174.0-alpha.17`（合计 `−26.6` MB），Chromium `158.0.8127.89 → .108` 壳重编（`14` PE + `53` `locales/*.pak`），MCP 工具面首次净增 `+set_thread_speed`（`codex-app-tools` 提供、证实非引擎内置）并新增 `desktop-review` 技能，新增 `runtime-probe-worker`/`windows-appshot-worker`，`computer-use-app-icons.node` 真重编，`webview.asar` 全量重建并闭合三端对照（Win↔macOS `14,496/14,497`、Win↔Linux `14,479/14,481` 同字节；macOS/Linux 维持 `26.1201.41126`） |
| [26.1201.41126](2026-12-05_26.1201.41126.md) | `mac`、`ubuntu` | 2026-12-05 | 官方 macOS `arm64` 与 Linux `amd64` 静态差分（`26.1123.101703` → `26.1201.41126`，构建号 `33981`）：大版本升级（macOS 增量包 `169.6` MB、Linux `.deb` `−6.3` MB），Codex 引擎跨整版升至 `0.174.0-alpha.17`、Chromium 重编升至 `158.0.8127.108`，MCP 工具面多轮零增减后首次净增 `+set_thread_speed`（`codex-app-tools` + `CODEX_MCP_PARENT_BINDING_ID=app-tools-v1`）并新增 `desktop-review` Agent 技能，主进程新增 `runtime-probe-worker`/`windows-appshot-worker` 及 Linux 专属 `native/browser-use-peer-authorization.node`，`65` 语种新增企业受管登录与 SSH 失败重试文案，`webview.asar` 全量重建（主 chunk `−14.7%`、`581` 仿真 JSON 转 `.codex-gzip`、退场 `gpt-6-instant`） |
| [26.1123.101703](2026-12-03_26.1123.101703.md) | `mac`、`ubuntu` | 2026-12-03 | 官方 macOS `arm64` 与 Linux `amd64` 静态差分（`26.1123.92249` → `26.1123.101703`，构建号 `33106`）：渲染端小补丁（macOS 增量包 `2.88` MB、Linux `.deb` `−7.5` KB，双端零增删），落地与 Windows `13983.0` 完全一致的四项任务/活动面板调整（按日期分组非折叠标题、排程任务 `automation_id` 不再被 `hide_scheduled` 过滤、活动 pill `isActiveSidebar`、personal-dot 准备步重构）；完成三端 `webview.asar` 逐文件对照（Win `13983.0` 与 macOS `101703` `14,517/14,517` 逐字节相同，精确定位 macOS/Linux 主 chunk 恒差 `4` B 为 `,U:o`），主进程、`65` 语种、MCP 工具面、Codex 引擎（`0.173.0-alpha.4.1`）与 Chromium（`158.0.8127.89`）均无功能变化 |
| [26.1123.13983.0](2026-12-03_26.1123.13983.0.md) | `win` | 2026-12-03 | 官方 Windows `x64` MSIX 静态差分（`26.1123.12889.0` → `26.1123.13983.0`，内部映射 `26.1123.92249` → `26.1123.101703` / 构建号 `33106`）：渲染端小补丁（MSIX `−9.2` KB，`122` 变更 / `0` 增删），活动面板分区头改为按日期分组的非折叠标题、排程任务（`automation_id`）不再被 `hide_scheduled` 过滤隐藏、活动 pill 新增 `isActiveSidebar` 侧栏态、personal-dot 准备步结构重构；主进程、`65` 语种、MCP 工具面、Codex 引擎（`0.173.0-alpha.4.1`）与 Chromium（`158.0.8127.89`）均无功能变化 |
| [26.1123.12889.0](2026-12-03_26.1123.12889.0.md) | `win` | 2026-12-03 | 官方 Windows `x64` MSIX 静态差分（`26.1120.6357.0` → `26.1123.12889.0`，内部映射 `26.1120.50957` → `26.1123.92249` / 构建号 `32874`）：渲染端拆入 `webview.asar`（`app.asar` `−93.7%`、`ChatGPT.exe` `.rsrc` 双条目完整性校验）、PE 引擎族跨版升至 `0.173.0-alpha.4.1` 并裁除依赖（`−39.5` MB）叠加 `cua_node` 去重（`−57.4` MB，解包净减 `99.6` MB）、一步并入 `50957 → 91003 → 92249` 两段语义（`dot_cua_confirmation_policy`、`/dots` `message_id`、`gpt-instant-fallback`，MCP 零增减）、`windows-account.node` 新增 `observeWallpaperChanges`（`wallpaper tint preview`），`chrome.dll` 含 ANGLE 补丁重编（`158.0.8127.89`） |
| [26.1123.92249](2026-12-02_26.1123.92249.md) | `mac`、`ubuntu` | 2026-12-02 | 官方 macOS `arm64` 与 Linux `amd64` 静态差分（`26.1123.91003` → `26.1123.92249`，构建号 `32874`）：小补丁步版（macOS 增量包 `5.3` MB、双端零增删），新增 `dot_cua_confirmation_policy` 确认策略接线（`cua_node` `append_dot_policy`，豁免 `gpt-next`、扩展 `aeon` SKU）、`/dots` 深链新增可选 `message_id` 并同步注入三本地 Worker、移除 `codex/desktopIabPreview`，恢复 `early-bootstrap-916` 跨平台逐字节锚定，Codex 引擎（`0.173.0-alpha.4.1`）、Chromium（`158.0.8127.89`）、渲染端语义与 MCP 工具面均零变化 |
| [26.1123.91003](2026-12-02_26.1123.91003.md) | `mac` | 2026-12-02 | 官方 macOS `arm64` 静态差分（`26.1120.50957` → `26.1123.91003`，构建号 `32706`）：渲染端拆入新 `webview.asar`（`app.asar` 缩减 `93.7%`、`ElectronAsarIntegrity` 变双条目）、Codex 引擎跨版升至 `0.173.0-alpha.4.1`（Chromium 维持 `158.0.8127.89`）、新增 `codex_desktop_idle_updates_default_on` / `client-session` 族 / `gpt-instant-fallback`、移除 `copy-conversation-path`，MCP 工具面零增减 |
| [26.1111.2228.0](2026-11-14_26.1111.2228.0.md) | `win` | 2026-11-14 | 官方 MSIX 静态差分（内部对应 `26.1111.21308` 线）：MSIX `StartupTask` 清单默认值由 `true` 改为 `false`、Codex 引擎 `0.169.0-alpha.11.1` 与 Chromium `157.0.8103.78`、MCP Apps Web Worker/WebSocket 预加载层、Windows `window3` 自动化 API，以及技能导入/云端预览/Worktree 等门控与字符串同步 |
| [26.1111.21308](2026-11-13_26.1111.21308.md) | `mac`、`ubuntu` | 2026-11-13 | 支持导入 Claude Code 与 Cursor 自定义技能、上线云端预览与新版 Git Worktree 设置流、自动化运行收件箱、全局搜索与 Spaces、MCP 应用多线程与细粒度权限，以及本地 MCP 懒启动 |
| [26.1106.51428](2026-11-11_26.1106.51428.md) | `mac`、`ubuntu` | 2026-11-11 | 上线多账号管理与无缝切号过渡动画、Code Review 置顶与最近 PR 记忆、Pages 协作文档、图片内文字编辑、宽屏交互图表及 gpt-5-t-mini 模型 |
| [26.1106.6628.0](2026-11-11_26.1106.6628.0.md) | `win` | 2026-11-11 | `TODO`（`win`）— _核心亮点待补充_ |
| [26.1103.7773.0](2026-11-10_26.1103.7773.0.md) | `win` | 2026-11-10 | `TODO`（`win`）— _核心亮点待补充_ |
| [26.1103.60933](2026-11-09_26.1103.60933.md) | `mac`、`ubuntu` | 2026-11-09 | 提升多账号切换时的侧栏状态安全性，细化企业策略禁用输入框提示，新增页面/工件批注引用与删除会话确认保护 |
| [26.1103.41825](2026-11-07_26.1103.41825.md) | `mac` | 2026-11-07 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.1103.4239.0](2026-11-07_26.1103.4239.0.md) | `win` | 2026-11-07 | `TODO`（`win`）— _核心亮点待补充_ |
| [26.1103.32239](2026-11-06_26.1103.32239.md) | `mac`、`ubuntu` | 2026-11-06 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.1103.3517.0](2026-11-06_26.1103.3517.0.md) | `win` | 2026-11-06 | `TODO`（`win`）— _核心亮点待补充_ |
| [26.1103.31037](2026-11-05_26.1103.31037.md) | `mac`、`ubuntu` | 2026-11-05 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.1029.70936](2026-11-04_26.1029.70936.md) | `mac` | 2026-11-04 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.1029.7803.0](2026-11-04_26.1029.7803.0.md) | `win` | 2026-11-04 | `TODO`（`win`）— _核心亮点待补充_ |
| [26.1029.61003](2026-11-03_26.1029.61003.md) | `mac`、`ubuntu` | 2026-11-03 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.1027.6604.0](2026-11-03_26.1027.6604.0.md) | `win` | 2026-11-03 | `TODO`（`win`）— _核心亮点待补充_ |
| [26.1027.61615](2026-11-02_26.1027.61615.md) | `mac` | 2026-11-02 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.1027.51404](2026-10-31_26.1027.51404.md) | `mac`、`ubuntu` | 2026-10-31 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.1027.3384.0](2026-10-30_26.1027.3384.0.md) | `win` | 2026-10-30 | `TODO`（`win`）— _核心亮点待补充_ |
| [26.1027.30824](2026-10-29_26.1027.30824.md) | `mac`、`ubuntu` | 2026-10-29 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.1023.6621.0](2026-10-29_26.1023.6621.0.md) | `win` | 2026-10-29 | `TODO`（`win`）— _核心亮点待补充_ |
| [26.1023.51421](2026-10-28_26.1023.51421.md) | `mac`、`ubuntu` | 2026-10-28 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.1023.50603](2026-10-27_26.1023.50603.md) | `mac`、`ubuntu` | 2026-10-27 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.1023.6123.0](2026-10-27_26.1023.6123.0.md) | `win` | 2026-10-27 | `TODO`（`win`）— _核心亮点待补充_ |
| [26.1021.31345](2026-10-24_26.1021.31345.md) | `mac` | 2026-10-24 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.1021.3705.0](2026-10-24_26.1021.3705.0.md) | `win` | 2026-10-24 | `TODO`（`win`）— _核心亮点待补充_ |
| [26.1021.2667.0](2026-10-24_26.1021.2667.0.md) | `win` | 2026-10-24 | `TODO`（`win`）— _核心亮点待补充_ |
| [26.1016.8622.0](2026-10-24_26.1016.8622.0.md) | `win` | 2026-10-24 | `TODO`（`win`）— _核心亮点待补充_ |
| [26.1013.4894.0](2026-10-24_26.1013.4894.0.md) | `win` | 2026-10-24 | `TODO`（`win`）— _核心亮点待补充_ |
| [26.1021.22027](2026-10-23_26.1021.22027.md) | `mac`、`ubuntu` | 2026-10-23 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.1016.62342](2026-10-22_26.1016.62342.md) | `mac` | 2026-10-22 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.1016.61520](2026-10-22_26.1016.61520.md) | `mac`、`ubuntu` | 2026-10-22 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.1016.51333](2026-10-21_26.1016.51333.md) | `mac`、`ubuntu` | 2026-10-21 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.1013.40934](2026-10-16_26.1013.40934.md) | `mac`、`ubuntu` | 2026-10-16 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.1013.31256](2026-10-15_26.1013.31256.md) | `mac`、`ubuntu` | 2026-10-15 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.1007.71326](2026-10-14_26.1007.71326.md) | `mac`、`ubuntu` | 2026-10-14 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.1007.41230](2026-10-13_26.1007.41230.md) | `mac` | 2026-10-13 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.1007.30912](2026-10-10_26.1007.30912.md) | `mac` | 2026-10-10 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.1007.21159](2026-10-08_26.1007.21159.md) | `mac` | 2026-10-08 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.1002.52244](2026-10-07_26.1002.52244.md) | `mac`、`ubuntu` | 2026-10-07 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.1002.51308](2026-10-06_26.1002.51308.md) | `mac`、`ubuntu` | 2026-10-06 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.930.61225](2026-10-06_26.930.61225.md) | `mac`、`ubuntu` | 2026-10-06 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.930.51102](2026-10-04_26.930.51102.md) | `mac`、`ubuntu` | 2026-10-04 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.930.41038](2026-10-03_26.930.41038.md) | `mac`、`ubuntu` | 2026-10-03 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.930.31730](2026-10-03_26.930.31730.md) | `mac`、`ubuntu` | 2026-10-03 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.930.31428](2026-10-03_26.930.31428.md) | `mac`、`ubuntu` | 2026-10-03 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.930.21537](2026-10-02_26.930.21537.md) | `mac`、`ubuntu` | 2026-10-02 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.928.40906](2026-10-01_26.928.40906.md) | `mac`、`ubuntu` | 2026-10-01 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.928.31416](2026-09-30_26.928.31416.md) | `mac`、`ubuntu` | 2026-09-30 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.928.21956](2026-09-30_26.928.21956.md) | `mac`、`ubuntu` | 2026-09-30 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.928.20755](2026-09-29_26.928.20755.md) | `mac`、`ubuntu` | 2026-09-29 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.924.51851](2026-09-29_26.924.51851.md) | `mac`、`ubuntu` | 2026-09-29 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.924.22138](2026-09-26_26.924.22138.md) | `mac`、`ubuntu` | 2026-09-26 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.924.20706](2026-09-25_26.924.20706.md) | `mac`、`ubuntu` | 2026-09-25 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.917.71314](2026-09-23_26.917.71314.md) | `mac`、`ubuntu` | 2026-09-23 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.917.62051](2026-09-23_26.917.62051.md) | `mac`、`ubuntu` | 2026-09-23 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.917.61114](2026-09-22_26.917.61114.md) | `mac`、`ubuntu` | 2026-09-22 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.917.51856](2026-09-22_26.917.51856.md) | `mac`、`ubuntu` | 2026-09-22 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.915.31945](2026-09-18_26.915.31945.md) | `mac`、`ubuntu` | 2026-09-18 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.915.31029](2026-09-17_26.915.31029.md) | `mac`、`ubuntu` | 2026-09-17 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.911.61220](2026-09-16_26.911.61220.md) | `mac`、`ubuntu` | 2026-09-16 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.908.70816](2026-09-14_26.908.70816.md) | `mac`、`ubuntu` | 2026-09-14 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.908.61612](2026-09-14_26.908.61612.md) | `mac`、`ubuntu` | 2026-09-14 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.908.40834](2026-09-11_26.908.40834.md) | `mac`、`ubuntu` | 2026-09-11 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.908.40401](2026-09-11_26.908.40401.md) | `mac`、`ubuntu` | 2026-09-11 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.908.31748](2026-09-11_26.908.31748.md) | `mac`、`ubuntu` | 2026-09-11 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.908.31457](2026-09-11_26.908.31457.md) | `mac` | 2026-09-11 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.903.71938](2026-09-10_26.903.71938.md) | `mac`、`ubuntu` | 2026-09-10 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.903.61454](2026-09-09_26.903.61454.md) | `mac`、`ubuntu` | 2026-09-09 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.901.51231](2026-09-05_26.901.51231.md) | `mac`、`ubuntu` | 2026-09-05 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.901.41600](2026-09-05_26.901.41600.md) | `mac`、`ubuntu` | 2026-09-05 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.901.41123](2026-09-04_26.901.41123.md) | `mac`、`ubuntu` | 2026-09-04 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.901.31953](2026-09-04_26.901.31953.md) | `mac`、`ubuntu` | 2026-09-04 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.901.22334](2026-09-03_26.901.22334.md) | `mac` | 2026-09-03 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.901.20858](2026-09-02_26.901.20858.md) | `mac`、`ubuntu` | 2026-09-02 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.831.21537](2026-09-02_26.831.21537.md) | `mac`、`ubuntu` | 2026-09-02 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.831.20005](2026-09-01_26.831.20005.md) | `mac`、`ubuntu` | 2026-09-01 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.831.11858](2026-09-01_26.831.11858.md) | `mac` | 2026-09-01 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.825.51511](2026-08-30_26.825.51511.md) | `mac`、`ubuntu` | 2026-08-30 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.825.41651](2026-08-29_26.825.41651.md) | `mac`、`ubuntu` | 2026-08-29 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.825.32147](2026-08-28_26.825.32147.md) | `mac`、`ubuntu` | 2026-08-28 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.825.31414](2026-08-27_26.825.31414.md) | `mac`、`ubuntu` | 2026-08-27 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.820.80927](2026-08-27_26.820.80927.md) | `mac`、`ubuntu` | 2026-08-27 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.820.71523](2026-08-27_26.820.71523.md) | `mac`、`ubuntu` | 2026-08-27 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.820.60940](2026-08-25_26.820.60940.md) | `mac`、`ubuntu` | 2026-08-25 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.818.61809](2026-08-24_26.818.61809.md) | `mac`、`ubuntu` | 2026-08-24 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.818.41705](2026-08-22_26.818.41705.md) | `mac`、`ubuntu` | 2026-08-22 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.818.41509](2026-08-21_26.818.41509.md) | `mac`、`ubuntu` | 2026-08-21 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.818.32112](2026-08-21_26.818.32112.md) | `mac` | 2026-08-21 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.818.31338](2026-08-20_26.818.31338.md) | `mac`、`ubuntu` | 2026-08-20 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.818.22352](2026-08-20_26.818.22352.md) | `mac`、`ubuntu` | 2026-08-20 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.818.21641](2026-08-20_26.818.21641.md) | `mac`、`ubuntu` | 2026-08-20 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.814.41957](2026-08-18_26.814.41957.md) | `mac`、`ubuntu` | 2026-08-18 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.814.41407](2026-08-18_26.814.41407.md) | `mac`、`ubuntu` | 2026-08-18 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.810.52044](2026-08-15_26.810.52044.md) | `mac`、`ubuntu` | 2026-08-15 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.810.50856](2026-08-14_26.810.50856.md) | `mac`、`ubuntu` | 2026-08-14 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.810.41047](2026-08-13_26.810.41047.md) | `mac`、`ubuntu` | 2026-08-13 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.803.81509](2026-08-11_26.803.81509.md) | `mac`、`ubuntu` | 2026-08-11 | `TODO`（`mac`、`ubuntu`）— _核心亮点待补充_ |
| [26.803.61601](2026-08-10_26.803.61601.md) | `mac` | 2026-08-10 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.803.41515](2026-08-07_26.803.41515.md) | `mac` | 2026-08-07 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.730.61639](2026-08-05_26.730.61639.md) | `mac` | 2026-08-05 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.730.61309](2026-08-05_26.730.61309.md) | `mac` | 2026-08-05 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.727.51351](2026-08-01_26.727.51351.md) | `mac` | 2026-08-01 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.727.40816](2026-07-30_26.727.40816.md) | `mac` | 2026-07-30 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.721.81911](2026-07-29_26.721.81911.md) | `mac` | 2026-07-29 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.721.41059](2026-07-24_26.721.41059.md) | `mac` | 2026-07-24 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.721.31836](2026-07-24_26.721.31836.md) | `mac` | 2026-07-24 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.721.30844](2026-07-23_26.721.30844.md) | `mac` | 2026-07-23 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.715.72359](2026-07-22_26.715.72359.md) | `mac` | 2026-07-22 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.715.72028](2026-07-22_26.715.72028.md) | `mac` | 2026-07-22 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.715.71837](2026-07-22_26.715.71837.md) | `mac` | 2026-07-22 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.715.70719](2026-07-21_26.715.70719.md) | `mac` | 2026-07-21 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.715.61943](2026-07-21_26.715.61943.md) | `mac` | 2026-07-21 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.715.52143](2026-07-20_26.715.52143.md) | `mac` | 2026-07-20 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.715.31925](2026-07-18_26.715.31925.md) | `mac` | 2026-07-18 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.715.31251](2026-07-17_26.715.31251.md) | `mac` | 2026-07-17 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.715.21425](2026-07-17_26.715.21425.md) | `mac` | 2026-07-17 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.715.21316](2026-07-17_26.715.21316.md) | `mac` | 2026-07-17 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.707.91948](2026-07-16_26.707.91948.md) | `mac` | 2026-07-16 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.707.72221](2026-07-14_26.707.72221.md) | `mac` | 2026-07-14 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.707.71524](2026-07-14_26.707.71524.md) | `mac` | 2026-07-14 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.707.62119](2026-07-13_26.707.62119.md) | `mac` | 2026-07-13 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.707.61608](2026-07-13_26.707.61608.md) | `mac` | 2026-07-13 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.707.51957](2026-07-12_26.707.51957.md) | `mac` | 2026-07-12 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.623.141536](2026-07-07_26.623.141536.md) | `mac` | 2026-07-07 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.623.101652](2026-07-03_26.623.101652.md) | `mac` | 2026-07-03 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.623.81905](2026-07-01_26.623.81905.md) | `mac` | 2026-07-01 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.623.70822](2026-06-29_26.623.70822.md) | `mac` | 2026-06-29 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.623.61825](2026-06-29_26.623.61825.md) | `mac` | 2026-06-29 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.623.42026](2026-06-27_26.623.42026.md) | `mac` | 2026-06-27 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.623.41415](2026-06-27_26.623.41415.md) | `mac` | 2026-06-27 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.623.31921](2026-06-26_26.623.31921.md) | `mac` | 2026-06-26 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.623.31443](2026-06-26_26.623.31443.md) | `mac` | 2026-06-26 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.623.30605](2026-06-25_26.623.30605.md) | `mac` | 2026-06-25 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.616.81150](2026-06-24_26.616.81150.md) | `mac` | 2026-06-24 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.616.71553](2026-06-23_26.616.71553.md) | `mac` | 2026-06-23 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.616.51431](2026-06-21_26.616.51431.md) | `mac` | 2026-06-21 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.616.41845](2026-06-20_26.616.41845.md) | `mac` | 2026-06-20 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.616.32156](2026-06-19_26.616.32156.md) | `mac` | 2026-06-19 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.616.31447](2026-06-18_26.616.31447.md) | `mac` | 2026-06-18 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.616.30709](2026-06-18_26.616.30709.md) | `mac` | 2026-06-18 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.611.62324](2026-06-17_26.611.62324.md) | `mac` | 2026-06-17 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.611.61753](2026-06-17_26.611.61753.md) | `mac` | 2026-06-17 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.611.61049](2026-06-16_26.611.61049.md) | `mac` | 2026-06-16 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.609.71450](2026-06-16_26.609.71450.md) | `mac` | 2026-06-16 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.609.41114](2026-06-15_26.609.41114.md) | `mac` | 2026-06-15 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.609.30741](2026-06-11_26.609.30741.md) | `mac` | 2026-06-11 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.608.12217](2026-06-09_26.608.12217.md) | `mac` | 2026-06-09 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.602.71036](2026-06-09_26.602.71036.md) | `mac` | 2026-06-09 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.602.40724](2026-06-05_26.602.40724.md) | `mac` | 2026-06-05 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.602.30954](2026-06-04_26.602.30954.md) | `mac` | 2026-06-04 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.601.21317](2026-06-02_26.601.21317.md) | `mac` | 2026-06-02 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.601.20914](2026-06-02_26.601.20914.md) | `mac` | 2026-06-02 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.527.60818](2026-06-01_26.527.60818.md) | `mac` | 2026-06-01 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.527.31326](2026-05-29_26.527.31326.md) | `mac` | 2026-05-29 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.527.30818](2026-05-29_26.527.30818.md) | `mac` | 2026-05-29 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.519.41501](2026-05-23_26.519.41501.md) | `mac` | 2026-05-23 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.519.31651](2026-05-22_26.519.31651.md) | `mac` | 2026-05-22 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.519.22136](2026-05-21_26.519.22136.md) | `mac` | 2026-05-21 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.513.31313](2026-05-16_26.513.31313.md) | `mac` | 2026-05-16 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.513.20950](2026-05-14_26.513.20950.md) | `mac` | 2026-05-14 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.506.31421](2026-05-08_26.506.31421.md) | `mac` | 2026-05-08 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.506.31004](2026-05-08_26.506.31004.md) | `mac` | 2026-05-08 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.506.21252](2026-05-07_26.506.21252.md) | `mac` | 2026-05-07 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.429.61741](2026-05-05_26.429.61741.md) | `mac` | 2026-05-05 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.429.30905](2026-05-01_26.429.30905.md) | `mac` | 2026-05-01 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.429.20946](2026-04-30_26.429.20946.md) | `mac` | 2026-04-30 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.422.71525](2026-04-29_26.422.71525.md) | `mac` | 2026-04-29 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.422.62136](2026-04-28_26.422.62136.md) | `mac` | 2026-04-28 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.422.30944](2026-04-24_26.422.30944.md) | `mac` | 2026-04-24 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.422.21637](2026-04-24_26.422.21637.md) | `mac` | 2026-04-24 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.422.21459](2026-04-23_26.422.21459.md) | `mac` | 2026-04-23 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.422.20832](2026-04-23_26.422.20832.md) | `mac` | 2026-04-23 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.417.41555](2026-04-20_26.417.41555.md) | `mac` | 2026-04-20 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.417.40842](2026-04-20_26.417.40842.md) | `mac` | 2026-04-20 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.415.40636](2026-04-18_26.415.40636.md) | `mac` | 2026-04-18 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.415.32059](2026-04-18_26.415.32059.md) | `mac` | 2026-04-18 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.415.30602](2026-04-17_26.415.30602.md) | `mac` | 2026-04-17 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.415.21839](2026-04-17_26.415.21839.md) | `mac` | 2026-04-17 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.415.20818](2026-04-16_26.415.20818.md) | `mac` | 2026-04-16 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.409.20454](2026-04-11_26.409.20454.md) | `mac` | 2026-04-11 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.406.40811](2026-04-10_26.406.40811.md) | `mac` | 2026-04-10 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.406.31014](2026-04-08_26.406.31014.md) | `mac` | 2026-04-08 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.325.31654](2026-03-28_26.325.31654.md) | `mac` | 2026-03-28 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.325.21211](2026-03-26_26.325.21211.md) | `mac` | 2026-03-26 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.324.21641](2026-03-26_26.324.21641.md) | `mac` | 2026-03-26 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.324.21329](2026-03-25_26.324.21329.md) | `mac` | 2026-03-25 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.323.20928](2026-03-24_26.323.20928.md) | `mac` | 2026-03-24 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.318.11754](2026-03-19_26.318.11754.md) | `mac` | 2026-03-19 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.317.21539](2026-03-19_26.317.21539.md) | `mac` | 2026-03-19 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.313.41514](2026-03-17_26.313.41514.md) | `mac` | 2026-03-17 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.313.41036](2026-03-16_26.313.41036.md) | `mac` | 2026-03-16 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.311.21342](2026-03-12_26.311.21342.md) | `mac` | 2026-03-12 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.309.31024](2026-03-12_26.309.31024.md) | `mac` | 2026-03-12 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.305.950](2026-03-05_26.305.950.md) | `mac` | 2026-03-05 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.303.1606](2026-03-04_26.303.1606.md) | `mac` | 2026-03-04 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.228.1430](2026-02-28_26.228.1430.md) | `mac` | 2026-02-28 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.227.1448](2026-02-28_26.227.1448.md) | `mac` | 2026-02-28 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.226.940](2026-02-26_26.226.940.md) | `mac` | 2026-02-26 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.224.1209](2026-02-24_26.224.1209.md) | `mac` | 2026-02-24 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.217.1959](2026-02-18_26.217.1959.md) | `mac` | 2026-02-18 | `TODO`（`mac`）— _核心亮点待补充_ |
| [26.212.1823](2026-02-13_26.212.1823.md) | `mac` | 2026-02-13 | `TODO`（`mac`）— _核心亮点待补充_ |
| [260212.1136](2026-02-12_260212.1136.md) | `mac` | 2026-02-12 | `TODO`（`mac`）— _核心亮点待补充_ |
| [260210.1703](2026-02-11_260210.1703.md) | `mac` | 2026-02-11 | `TODO`（`mac`）— _核心亮点待补充_ |
| [260208.1016](2026-02-08_260208.1016.md) | `mac` | 2026-02-08 | `TODO`（`mac`）— _核心亮点待补充_ |
| [260206.1448](2026-02-06_260206.1448.md) | `mac` | 2026-02-06 | `TODO`（`mac`）— _核心亮点待补充_ |
| [260206.1259](2026-02-06_260206.1259.md) | `mac` | 2026-02-06 | `TODO`（`mac`）— _核心亮点待补充_ |
| [260205.1301](2026-02-05_260205.1301.md) | `mac` | 2026-02-05 | `TODO`（`mac`）— _核心亮点待补充_ |
| [260205.0946](2026-02-05_260205.0946.md) | `mac` | 2026-02-05 | `TODO`（`mac`）— _核心亮点待补充_ |
| [260204.1342](2026-02-04_260204.1342.md) | `mac` | 2026-02-04 | `TODO`（`mac`）— _核心亮点待补充_ |
| [260203.1501](2026-02-03_260203.1501.md) | `mac` | 2026-02-03 | `TODO`（`mac`）— _核心亮点待补充_ |
| [260202.0859](2026-02-02_260202.0859.md) | `mac` | 2026-02-02 | `TODO`（`mac`）— _核心亮点待补充_ |

## `1.x` 移动端与早期 macOS 系列索引（`ios` / `android` / `mac`，最新 → 最早）

| 版本 | 覆盖平台 | 发布日期 | 核心亮点 |
|---|---|---|---|
| [android-1.2026.342](2026-12-13_android-1.2026.342.md) | `android` | 2026-12-13（Play） | 归档 XAPK 静态差分（`2633521 → 2634224`，客户端静态就绪）：补齐广告个性化同意 UI（`"Choose your ads experience"`、Bazaar 同意动画、`4` 项广告事件），整面下线实时多人协同编辑器（`117` 类、`2` 个 Valdi 模块），精简 Codex Remote（`53 → 5` 类，裁除 Slingshot 传输/配对/历史遥测，保留 `codex://threads/` 与 MCP `2026-07-28`），全部 `119` 个 Valdi 模块改走 JS 混淆与 `.valdi-sha256` 完整性清单（体积约减半）并升级 `quickjs-2026-06-04-valdi-v4`/JS 字节码缓存/CSS 动画，内嵌 `libconscrypt_jni.so`（`2.83` MB，支持 MTC 与后量子算法），并静态合入 Passkeys、虚拟卡号钱包、Credits 购买流、助理代购与数据移除、Santa 节日语音、需挂 Dot 通话的屏幕读取、Workbook（`"Never infer A1"`）、Topic、社区置顶/试用、图片 Layers 编辑、Pages 回收站、`42+` 语言 KMP 听写 `.cvr` 及 `/skills` + `/persimmon/reward` 深链 |
| [android-1.2026.335](2026-12-05_android-1.2026.335.md) | `android` | 2026-12-05（Play） | 归档 XAPK 静态差分（`2632815 → 2633521`，客户端静态就绪）：`minSdkVersion 32 → 29`（降至 Android 10+），整库裁除 `kotlin-reflect`（`1,379 → 0` 类、DEX `11 → 10`、`base` `−35 KB`）并升级 Compose `1.13.0` / Material 3 `1.5.0` / Emoji2 `1.7.0`，Codex History 宿主桥进场（`codex://threads/`、`threadAccess`、Subagent 只读文案；JS 包未随包），静态合入 Community 帖子/公共档案、Team Chat + 短信审批、工作区屏幕读取授权、Dot 配色主题与云环境管理、用法洞察面板、Fast mode、Credits 购买结果事件及 SQLite `outboxRow` + `OutboxDrainWorker` |
| [android-1.2026.328](2026-11-28_android-1.2026.328.md) | `android` | 2026-11-28（Play） | 归档 XAPK 静态差分（`2632129 → 2632815`，客户端静态就绪）：Android Executor 弃用旧 `exec_server.relay`/`/system/bin/sh` 转向 `OfflineRelay` + RMCP 插件权限（`android_phone_plugin_ids`）、MCP 首次升至 `2026-07-28` 追平桌面端 + `thread/reverted` RPC、Codex Computer Use（`NOVNC`/`WEBRTC`、`DOTS`/`WORK`）全面上安卓、`chatgpt_maltese` 内嵌音频播放落地、新增 `CREDENTIAL_MANAGER_QUERY_CANDIDATE_CREDENTIALS` Passkey 预查、`chatgpt_finance_connections` `+355 KB`、Valdi 硬件密钥库/二维码/`dil_plot`、`/health` 深链、Dots V2 语音与 AI 代拨免责、图内文字编辑/Sketch/Image Checkout 及高校计划 |
| [android-1.2026.314](2026-11-16_android-1.2026.314.md) | `android` | 2026-11-16（APKPure 归档） | 归档 XAPK 静态差分（`2630718 → 2631431`，仅限客户端静态接线）：`RmcpHttp2Server` + Netty `4.1.140.Final` 与签名 RMCP grant 字符串、MCP Discovery/Skills 类型、`thread/delete` RPC 与移动端 Codex Remote 界面组件串、新增 `CALL_PHONE` / `FOREGROUND_SERVICE_MEDIA_PLAYBACK` 权限与 `DeviceNotificationListener` / `ReadAloudPlaybackService` 清单组件、扫码登录文案及 Wallet/比价/Learning/`"dot"` 静态模块与字符串 |
| [1.2026.307](2026-11-09_1.2026.307.md) | `ios`、`android` | 2026-11-09 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.300](2026-11-05_1.2026.300.md) | `ios`、`android` | 2026-11-05 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [android-1.2026.300](2026-10-31_android-1.2026.300.md) | `android` | 2026-10-31 | 支持将 Android 手机配对挂载为 Codex 远程执行环境，补全移动端交互式授权弹窗，上线 Health Connect 健康接入、购物助手与密码/验证码自动填充 |
| [1.0.0028](2026-10-30_1.0.0028.md) | `android` | 2026-10-30 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2026.286](2026-10-24_1.2026.286.md) | `ios`、`android` | 2026-10-24 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.293](2026-10-23_1.2026.293.md) | `ios`、`android` | 2026-10-23 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.279](2026-10-17_1.2026.279.md) | `ios`、`android` | 2026-10-17 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.272](2026-10-08_1.2026.272.md) | `ios`、`android` | 2026-10-08 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.267](2026-10-03_1.2026.267.md) | `ios` | 2026-10-03 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2026.266](2026-10-01_1.2026.266.md) | `ios` | 2026-10-01 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2026.265](2026-09-30_1.2026.265.md) | `ios`、`android` | 2026-09-30 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2024.094](2026-09-29_1.2024.094.md) | `android` | 2026-09-29 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2026.258](2026-09-24_1.2026.258.md) | `ios`、`android` | 2026-09-24 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.251](2026-09-20_1.2026.251.md) | `ios`、`android` | 2026-09-20 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.244](2026-09-10_1.2026.244.md) | `ios`、`android` | 2026-09-10 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.237](2026-09-03_1.2026.237.md) | `ios`、`android` | 2026-09-03 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.230](2026-08-28_1.2026.230.md) | `ios`、`android` | 2026-08-28 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.216](2026-08-28_1.2026.216.md) | `android` | 2026-08-28 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2026.224](2026-08-23_1.2026.224.md) | `ios` | 2026-08-23 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2026.223](2026-08-20_1.2026.223.md) | `ios`、`android` | 2026-08-20 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.209](2026-08-09_1.2026.209.md) | `ios`、`android` | 2026-08-09 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.174](2026-08-06_1.2026.174.md) | `android` | 2026-08-06 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2026.202](2026-07-28_1.2026.202.md) | `ios`、`android` | 2026-07-28 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.090](2026-07-25_1.2026.090.md) | `android` | 2026-07-25 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2026.195](2026-07-22_1.2026.195.md) | `ios`、`android` | 2026-07-22 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2023.285](2026-07-13_1.2023.285.md) | `android` | 2026-07-13 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2026.188](2026-07-12_1.2026.188.md) | `ios`、`android` | 2026-07-12 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.183](2026-07-09_1.2026.183.md) | `mac`、`ios` | 2026-07-09 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2026.182](2026-07-09_1.2026.182.md) | `ios` | 2026-07-09 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.0.0016](2026-07-09_1.0.0016.md) | `android` | 2026-07-09 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2026.181](2026-07-07_1.2026.181.md) | `ios`、`android` | 2026-07-07 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2024.010](2026-06-30_1.2024.010.md) | `android` | 2026-06-30 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2026.167](2026-06-21_1.2026.167.md) | `ios`、`android` | 2026-06-21 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.160](2026-06-17_1.2026.160.md) | `mac`、`ios`、`android` | 2026-06-17 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.153](2026-06-10_1.2026.153.md) | `mac`、`ios`、`android` | 2026-06-10 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.146](2026-06-02_1.2026.146.md) | `ios`、`android` | 2026-06-02 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.119](2026-06-01_1.2026.119.md) | `mac` | 2026-06-01 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2026.139](2026-05-29_1.2026.139.md) | `ios`、`android` | 2026-05-29 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.020](2026-05-27_1.2026.020.md) | `android` | 2026-05-27 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2026.132](2026-05-20_1.2026.132.md) | `ios` | 2026-05-20 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2026.125](2026-05-12_1.2026.125.md) | `ios`、`android` | 2026-05-12 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.118](2026-05-06_1.2026.118.md) | `mac`、`ios`、`android` | 2026-05-06 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.111](2026-04-27_1.2026.111.md) | `android` | 2026-04-27 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2026.104](2026-04-21_1.2026.104.md) | `mac`、`ios`、`android` | 2026-04-21 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.099](2026-04-20_1.2026.099.md) | `mac` | 2026-04-20 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2026.098](2026-04-18_1.2026.098.md) | `mac` | 2026-04-18 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2026.097](2026-04-16_1.2026.097.md) | `mac`、`ios`、`android` | 2026-04-16 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.051](2026-04-10_1.2026.051.md) | `mac` | 2026-04-10 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2026.079](2026-04-03_1.2026.079.md) | `ios` | 2026-04-03 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2026.078](2026-04-02_1.2026.078.md) | `ios` | 2026-04-02 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2026.083](2026-03-30_1.2026.083.md) | `android` | 2026-03-30 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2026.077](2026-03-28_1.2026.077.md) | `ios` | 2026-03-28 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2026.049](2026-03-27_1.2026.049.md) | `mac` | 2026-03-27 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2026.076](2026-03-25_1.2026.076.md) | `ios`、`android` | 2026-03-25 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.069](2026-03-18_1.2026.069.md) | `ios`、`android` | 2026-03-18 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.062](2026-03-11_1.2026.062.md) | `ios`、`android` | 2026-03-11 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.055](2026-03-04_1.2026.055.md) | `ios`、`android` | 2026-03-04 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2024.131](2026-03-02_1.2024.131.md) | `android` | 2026-03-02 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2025.364](2026-02-28_1.2025.364.md) | `android` | 2026-02-28 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2026.048](2026-02-25_1.2026.048.md) | `mac`、`ios`、`android` | 2026-02-25 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.041](2026-02-18_1.2026.041.md) | `mac`、`ios`、`android` | 2026-02-18 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.034](2026-02-08_1.2026.034.md) | `ios`、`android` | 2026-02-08 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2023.319](2026-02-08_1.2023.319.md) | `android` | 2026-02-08 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2023.340](2026-02-02_1.2023.340.md) | `android` | 2026-02-02 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2026.027](2026-01-30_1.2026.027.md) | `mac`、`ios`、`android` | 2026-01-30 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.014](2026-01-29_1.2026.014.md) | `mac` | 2026-01-29 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2026.013](2026-01-16_1.2026.013.md) | `mac`、`ios`、`android` | 2026-01-16 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2026.006](2026-01-09_1.2026.006.md) | `mac`、`ios`、`android` | 2026-01-09 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.358](2026-01-09_1.2025.358.md) | `ios` | 2026-01-09 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2025.357](2025-12-27_1.2025.357.md) | `ios`、`android` | 2025-12-27 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.350](2025-12-23_1.2025.350.md) | `mac`、`ios`、`android` | 2025-12-23 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2023.307](2025-12-19_1.2023.307.md) | `android` | 2025-12-19 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2025.343](2025-12-16_1.2025.343.md) | `mac`、`ios`、`android` | 2025-12-16 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.336](2025-12-13_1.2025.336.md) | `ios`、`android` | 2025-12-13 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2023.352](2025-12-11_1.2023.352.md) | `android` | 2025-12-11 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2025.330](2025-12-06_1.2025.330.md) | `mac`、`ios` | 2025-12-06 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2025.329](2025-12-03_1.2025.329.md) | `mac`、`ios`、`android` | 2025-12-03 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.322](2025-11-25_1.2025.322.md) | `mac`、`ios`、`android` | 2025-11-25 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.315](2025-11-17_1.2025.315.md) | `mac`、`ios`、`android` | 2025-11-17 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.283](2025-11-17_1.2025.283.md) | `android` | 2025-11-17 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2025.308](2025-11-10_1.2025.308.md) | `mac`、`ios`、`android` | 2025-11-10 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.301](2025-11-04_1.2025.301.md) | `mac`、`ios` | 2025-11-04 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2025.302](2025-11-03_1.2025.302.md) | `android` | 2025-11-03 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2025.294](2025-10-27_1.2025.294.md) | `mac`、`ios`、`android` | 2025-10-27 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.287](2025-10-23_1.2025.287.md) | `ios`、`android` | 2025-10-23 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.281](2025-10-18_1.2025.281.md) | `ios` | 2025-10-18 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2025.280](2025-10-15_1.2025.280.md) | `mac`、`ios` | 2025-10-15 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2025.274](2025-10-11_1.2025.274.md) | `ios` | 2025-10-11 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2025.273](2025-10-04_1.2025.273.md) | `mac`、`ios`、`android` | 2025-10-04 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.266](2025-10-01_1.2025.266.md) | `ios`、`android` | 2025-10-01 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.261](2025-09-26_1.2025.261.md) | `ios` | 2025-09-26 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2025.260](2025-09-23_1.2025.260.md) | `mac`、`ios` | 2025-09-23 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2025.259](2025-09-23_1.2025.259.md) | `ios`、`android` | 2025-09-23 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2023.256](2025-09-23_1.2023.256.md) | `android` | 2025-09-23 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2025.252](2025-09-16_1.2025.252.md) | `mac`、`ios`、`android` | 2025-09-16 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.245](2025-09-09_1.2025.245.md) | `mac`、`ios`、`android` | 2025-09-09 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.238](2025-09-03_1.2025.238.md) | `mac`、`ios` | 2025-09-03 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2025.232](2025-08-29_1.2025.232.md) | `ios` | 2025-08-29 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2025.231](2025-08-26_1.2025.231.md) | `mac`、`ios`、`android` | 2025-08-26 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.0.0031](2025-08-24_1.0.0031.md) | `android` | 2025-08-24 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2025.224](2025-08-19_1.2025.224.md) | `mac`、`ios`、`android` | 2025-08-19 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.218](2025-08-13_1.2025.218.md) | `mac` | 2025-08-13 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2025.217](2025-08-08_1.2025.217.md) | `mac`、`ios`、`android` | 2025-08-08 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.211](2025-08-08_1.2025.211.md) | `ios` | 2025-08-08 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2025.210](2025-08-05_1.2025.210.md) | `mac`、`ios`、`android` | 2025-08-05 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.204](2025-08-01_1.2025.204.md) | `ios` | 2025-08-01 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2025.203](2025-07-29_1.2025.203.md) | `mac`、`ios` | 2025-07-29 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2025.196](2025-07-22_1.2025.196.md) | `mac`、`ios`、`android` | 2025-07-22 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.189](2025-07-13_1.2025.189.md) | `mac`、`ios`、`android` | 2025-07-13 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.182](2025-07-11_1.2025.182.md) | `android` | 2025-07-11 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2025.175](2025-06-29_1.2025.175.md) | `mac`、`ios`、`android` | 2025-06-29 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.168](2025-06-23_1.2025.168.md) | `mac`、`ios`、`android` | 2025-06-23 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2024.080](2025-06-20_1.2024.080.md) | `android` | 2025-06-20 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2025.161](2025-06-17_1.2025.161.md) | `mac`、`ios`、`android` | 2025-06-17 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.155](2025-06-12_1.2025.155.md) | `ios` | 2025-06-12 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2025.154](2025-06-10_1.2025.154.md) | `mac`、`ios`、`android` | 2025-06-10 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2024.212](2025-06-10_1.2024.212.md) | `android` | 2025-06-10 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2024.066](2025-06-10_1.2024.066.md) | `android` | 2025-06-10 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2025.147](2025-06-03_1.2025.147.md) | `mac`、`ios`、`android` | 2025-06-03 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.140](2025-05-23_1.2025.140.md) | `mac`、`ios`、`android` | 2025-05-23 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.133](2025-05-19_1.2025.133.md) | `mac`、`ios`、`android` | 2025-05-19 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.126](2025-05-14_1.2025.126.md) | `mac`、`ios`、`android` | 2025-05-14 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.119](2025-05-06_1.2025.119.md) | `mac`、`ios`、`android` | 2025-05-06 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.112](2025-04-29_1.2025.112.md) | `mac`、`ios`、`android` | 2025-04-29 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.105](2025-04-16_1.2025.105.md) | `mac`、`ios`、`android` | 2025-04-16 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.098](2025-04-13_1.2025.098.md) | `mac`、`ios`、`android` | 2025-04-13 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.091](2025-04-02_1.2025.091.md) | `mac`、`ios`、`android` | 2025-04-02 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.0.0035](2025-03-30_1.0.0035.md) | `android` | 2025-03-30 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2025.084](2025-03-27_1.2025.084.md) | `mac`、`ios`、`android` | 2025-03-27 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.078](2025-03-26_1.2025.078.md) | `mac` | 2025-03-26 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2025.077](2025-03-21_1.2025.077.md) | `mac`、`ios`、`android` | 2025-03-21 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.070](2025-03-18_1.2025.070.md) | `mac`、`ios`、`android` | 2025-03-18 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2024.303](2025-03-17_1.2024.303.md) | `android` | 2025-03-17 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2024.366](2025-03-16_1.2024.366.md) | `android` | 2025-03-16 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2024.352](2025-03-16_1.2024.352.md) | `android` | 2025-03-16 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2025.028](2025-03-15_1.2025.028.md) | `android` | 2025-03-15 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2025.063](2025-03-11_1.2025.063.md) | `mac`、`ios`、`android` | 2025-03-11 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.057](2025-03-05_1.2025.057.md) | `mac`、`ios` | 2025-03-05 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2025.056](2025-03-04_1.2025.056.md) | `ios`、`android` | 2025-03-04 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.049](2025-02-21_1.2025.049.md) | `mac`、`ios`、`android` | 2025-02-21 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.043](2025-02-20_1.2025.043.md) | `mac`、`ios` | 2025-02-20 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2025.042](2025-02-20_1.2025.042.md) | `ios`、`android` | 2025-02-20 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.036](2025-02-12_1.2025.036.md) | `mac`、`ios` | 2025-02-12 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2025.035](2025-02-12_1.2025.035.md) | `ios`、`android` | 2025-02-12 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.032](2025-02-08_1.2025.032.md) | `mac` | 2025-02-08 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2025.031](2025-02-04_1.2025.031.md) | `mac`、`ios` | 2025-02-04 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2025.030](2025-02-04_1.2025.030.md) | `ios` | 2025-02-04 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2025.029](2025-02-03_1.2025.029.md) | `ios` | 2025-02-03 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2025.021](2025-01-28_1.2025.021.md) | `mac`、`ios`、`android` | 2025-01-28 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2025.014](2025-01-22_1.2025.014.md) | `mac`、`ios` | 2025-01-22 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2023.347](2025-01-22_1.2023.347.md) | `android` | 2025-01-22 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2023.279](2025-01-22_1.2023.279.md) | `android` | 2025-01-22 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.0.0023](2025-01-22_1.0.0023.md) | `android` | 2025-01-22 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.0.0022](2025-01-22_1.0.0022.md) | `android` | 2025-01-22 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2025.009](2025-01-17_1.2025.009.md) | `mac` | 2025-01-17 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2025.007](2025-01-14_1.2025.007.md) | `mac`、`ios`、`android` | 2025-01-14 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2024.348](2025-01-08_1.2024.348.md) | `mac`、`ios` | 2025-01-08 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2024.359](2025-01-06_1.2024.359.md) | `android` | 2025-01-06 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2024.347](2024-12-20_1.2024.347.md) | `ios` | 2024-12-20 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2024.346](2024-12-18_1.2024.346.md) | `mac`、`ios` | 2024-12-18 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2024.345](2024-12-17_1.2024.345.md) | `ios` | 2024-12-17 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.0.0026](2024-12-14_1.0.0026.md) | `android` | 2024-12-14 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2024.339](2024-12-12_1.2024.339.md) | `mac`、`ios` | 2024-12-12 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2024.338](2024-12-11_1.2024.338.md) | `ios` | 2024-12-11 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2024.332](2024-12-06_1.2024.332.md) | `mac`、`ios` | 2024-12-06 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2024.325](2024-11-26_1.2024.325.md) | `mac`、`ios` | 2024-11-26 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2024.324](2024-11-26_1.2024.324.md) | `ios` | 2024-11-26 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2024.318](2024-11-22_1.2024.318.md) | `ios` | 2024-11-22 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2024.317](2024-11-20_1.2024.317.md) | `mac`、`ios`、`android` | 2024-11-20 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2024.310](2024-11-14_1.2024.310.md) | `mac`、`ios`、`android` | 2024-11-14 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2024.304](2024-11-05_1.2024.304.md) | `mac`、`ios` | 2024-11-05 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2024.297](2024-10-31_1.2024.297.md) | `ios` | 2024-10-31 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.2024.296](2024-10-30_1.2024.296.md) | `mac`、`ios` | 2024-10-30 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2024.289](2024-10-22_1.2024.289.md) | `mac`、`ios` | 2024-10-22 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2024.282](2024-10-15_1.2024.282.md) | `mac`、`ios`、`android` | 2024-10-15 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2024.275](2024-10-08_1.2024.275.md) | `mac`、`ios` | 2024-10-08 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2024.268](2024-10-01_1.2024.268.md) | `mac`、`ios` | 2024-10-01 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2024.262](2024-09-26_1.2024.262.md) | `ios`、`android` | 2024-09-26 | `TODO`（`ios`、`android`）— _核心亮点待补充_ |
| [1.2024.261](2024-09-23_1.2024.261.md) | `mac`、`ios`、`android` | 2024-09-23 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2024.254](2024-09-17_1.2024.254.md) | `mac`、`ios` | 2024-09-17 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2024.247](2024-09-10_1.2024.247.md) | `mac`、`ios`、`android` | 2024-09-10 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2024.240](2024-09-05_1.2024.240.md) | `mac`、`ios`、`android` | 2024-09-05 | `TODO`（`mac`、`ios`、`android`）— _核心亮点待补充_ |
| [1.2024.233](2024-08-27_1.2024.233.md) | `mac`、`ios` | 2024-08-27 | `TODO`（`mac`、`ios`）— _核心亮点待补充_ |
| [1.2024.227](2024-08-21_1.2024.227.md) | `mac` | 2024-08-21 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2024.226](2024-08-20_1.2024.226.md) | `mac`、`android` | 2024-08-20 | `TODO`（`mac`、`android`）— _核心亮点待补充_ |
| [1.2024.219](2024-08-13_1.2024.219.md) | `mac`、`android` | 2024-08-13 | `TODO`（`mac`、`android`）— _核心亮点待补充_ |
| [1.2024.206](2024-07-31_1.2024.206.md) | `mac` | 2024-07-31 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2024.199](2024-07-23_1.2024.199.md) | `mac` | 2024-07-23 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2024.179](2024-07-08_1.2024.179.md) | `mac` | 2024-07-08 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2024.177](2024-07-05_1.2024.177.md) | `android` | 2024-07-05 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2024.171](2024-07-03_1.2024.171.md) | `mac` | 2024-07-03 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2024.170](2024-06-25_1.2024.170.md) | `mac` | 2024-06-25 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2024.163](2024-06-17_1.2024.163.md) | `mac` | 2024-06-17 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2024.157](2024-06-12_1.2024.157.md) | `mac` | 2024-06-12 | `TODO`（`mac`）— _核心亮点待补充_ |
| [2.0](2024-06-10_2.0.md) | `mac` | 2024-06-10 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2024.152](2024-06-05_1.2024.152.md) | `mac` | 2024-06-05 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2024.144](2024-05-30_1.2024.144.md) | `mac` | 2024-05-30 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2024.143](2024-05-28_1.2024.143.md) | `android` | 2024-05-28 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2024.139](2024-05-24_1.2024.139.md) | `android` | 2024-05-24 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2024.138](2024-05-23_1.2024.138.md) | `mac` | 2024-05-23 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2024.137](2024-05-22_1.2024.137.md) | `mac` | 2024-05-22 | `TODO`（`mac`）— _核心亮点待补充_ |
| [1.2024.136](2024-05-21_1.2024.136.md) | `mac`、`android` | 2024-05-21 | `TODO`（`mac`、`android`）— _核心亮点待补充_ |
| [1.2024.115](2024-04-30_1.2024.115.md) | `android` | 2024-04-30 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2024.003](2024-01-08_1.2024.003.md) | `android` | 2024-01-08 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2023.275](2023-10-03_1.2023.275.md) | `android` | 2023-10-03 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.2023.270](2023-09-28_1.2023.270.md) | `android` | 2023-09-28 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.0.0030](2023-08-09_1.0.0030.md) | `android` | 2023-08-09 | `TODO`（`android`）— _核心亮点待补充_ |
