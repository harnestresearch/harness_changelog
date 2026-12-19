# ChatGPT / Codex 版本变更历史

[English](../../../full/codex/README.md) | 简体中文 · [精简版 (Highlight)](../../codex/README.md) | **完整详情 (Full Detail)**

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

| 版本 | 覆盖平台 | 发布日期 | 核心变更摘要 |
|---|---|---|---|
| [26.1215.2850.0](2026-12-18_26.1215.2850.0.md) | `win` | 2026-12-18 | 官方 Windows `x64` MSIX 静态差分（`26.1212.5555.0 → 26.1215.2850.0`，内部映射 `26.1212.42035` / `42895` → `26.1215.22330` / `43690`，整包 `+5,121,470` B / `+0.66%`，解包 `+10,778,078` B / `+0.60%`，全 MSIX `3,126 → 3,139`，`+13 / −0 / 209` 变 ＝ `106` EQ + `103` SZ；固定入口晚于版本化直链 `18` 秒切换、滞后 Store 指针 `6` 小时 `12` 分）：升级 **Codex CLI `0.178.0-alpha.5 → 0.179.0-alpha.5.1`**（`codex.exe` `+5,322,752` B / `.text +4,596,064`，`TimeDateStamp 0x6b1d9c86 → 0x6b2334b2`；`sandbox-service` `−1,228,288` B；`sandbox-setup` `+18,944` B；`code-mode-host` `+504` B；`rg.exe` 与 `command-runner.exe` EQ）；**Chromium `159.0.8154.108`**（Electron `42.3.0`）同版原地收缩（`chrome.dll` `−3,448,320` B / `.text −1,397,168`，`TimeDateStamp` 维持 `0x6b2077ac`；`17` 件 EQ 壳/redistributable PE + `Codex.exe`；`55` 份 `locales/*.pak`、`resources.pak` 与 V8 快照未动）；`app.asar`（`+154,145` B，`+85/−86`，`88` 变）改动全部 `12` 个 `.vite/build/*.js`（`app-server-host.js` `+864,809` B ≈ `+41.6%`、`early-bootstrap.js` `+56,738` B）、`64 / 65` 份 `native-menu-locales`、`package.json`、`4` 份 `.codex-native-module-build.json` 与 `7` 件 owl 索引/缓存；`webview.asar` 全量重建（`+9,772,099` B，净 `+183`，`26` 项同路径变更，主 chunk `785732.d12e4064ba → 749749.8be22a1a20` `+542,825` B，入口脚本 `6 → 24`，CSP `+app://fs/thread-images/`，闭合 Win↔macOS `15,227/15,229` 与 Win↔Linux `15,304/15,306`）；新增 `+13` 份跨平台 `captchaGuidance` / CUA 文件（`%40oai` 编码）；`2` 份 `.mcp.json` 不变，`codex-app-tools/server.mjs` **`1,394,926 → 1,394,974` B（`+48` B**，SHA-256 `d5b5661d…` 三端同字节，移除 `developer-message`）；`receipt.json` `run_id 49729043314 → 50002393495`，`5` 项 App 线插件升至 `26.1215.22330`，`browser-service.mjs` `+21,845` B，`plan 0.45.2`，`visualize 1.1.0`，`7` 件 `plugin.tar.gz` 变化；`native/` 更新 `windows-account.node` `+3,072` B 与 `windows-updater.node` `+28,672` B（`6` EQ；`8` 件 `app.asar.unpacked` EQ；不含 macOS 专属 `Spot.app` / `Skydive.app`） |
| [26.1215.22330](2026-12-18_26.1215.22330.md) | `mac`、`ubuntu` | 2026-12-18 | 官方 macOS `arm64` `.zip`（Ed25519 验签，`+27,313,461` B / `+3.80%`，`43690-42895` 增量包 `150.30` MB ≈ `20.1%`，解包 `+61,847,245` B）与 Linux `amd64` `.deb`（`gpgv` 验签 `InRelease` → `Packages`，`+3,809,868` B / `+0.713%`，`Installed-Size +12,048` KB）静态差分（`26.1212.42035` / `42895` → `26.1215.22330` / `43690`）：升级 **Codex CLI `0.178.0-alpha.5 → 0.179.0-alpha.5.1`**（`buildCommit 9776d3c2… → 57b32ed8…`，macOS `MacOS/codex` `+4,949,200` B、`rg` 等尺寸轮换、`code-mode-host` `+16,240` B；Linux `codex` `+5,914,496` B、`code-mode-host` `+20,480` B、`rg`/`node` 不变）；macOS 专属新增 **`Spot.app`**（`com.openai.sky.app` `"ChatGPT Dot"`、`86` 文件 / `54,519,690` B、`26.1216.1002597`、`LSUIElement: true`、`LSMinimumSystemVersion 26.0`），`Skydive.app` 重编（`26.1216.1002597`、`MacOS/Skydive` `−351,536` B、`SkydiveHelper` `−1,936` B、`−3` 媒体），移除 `native/devicecheck.node`、`devicecheck` 脚本与门控 `586806084`；**Chromium `159.0.8154.108`**（Electron `42.3.0`）同版原地收缩重编（`Codex Framework` `−3,562,912` B + `16` EQ；Linux 仅 `ChatGPT` `−3,584,000` B，`55` 份 `locales/*.pak` / `resources.pak` / 快照不变）；`app.asar`（macOS `+149,695` B / Linux `+135,156` B，`+87/−86`，`87` 变）改动全部 `12` 个 `.vite/build/*.js`（`app-server-host.js` `+821,099` B ≈ `+40%`、`early-bootstrap.js` `+57,024` B）与 `64 / 65` 份 `native-menu-locales`（`+native.ssh.remoteJobsUnconfirmed` / `−meetings.tray.listen`）；`webview.asar` 全量重建（macOS `+10,554,589` B / Linux `+9,771,527` B，`15,218 / 15,220` 同字节，主 chunk `785732 → 749749`［macOS `+543,326` B / Linux `+542,825` B，偏移 `3,336,415` 起 `509` B 平台差］，入口脚本 `6 → 24`，CSP `+app://fs/thread-images/`，构建常量 `5699d916… → aacd2c9b…`，全树 `kebab +426/−114`、`ipc −connect-app-data-worker`、`grpc_event +635/−53`，含多标签 app-shell 窗口壳、Dot 伴侣、钱包/积分购买、Calpico 房间、`chatgptsci_*` SKU）；MCP `.mcp.json` 不变（macOS `5` / Linux `2`），`codex-app-tools/server.mjs` **`1,394,926 → 1,394,974` B（`+48` B**，SHA-256 `167be62c… → d5b5661d…`，移除 `developer-message`）；`cua_node` 升级 `@oai/sky 0.8.8`、`@oai/cua 0.2.10`、`@oai/cua-repl 0.1.9`（`+11` 文档/`.d.ts`，`Codex Computer Use.app` 三件二进制重编），`receipt.json` `run_id 49729043314 → 50002393495`，`browser-service.mjs` `+21,796` B，`plan 0.45.2`，`visualize 1.1.0`，macOS `4` 项 sky 线插件 `1.0.1002597`；macOS `3,486 → 3,581`（`+99/−4`，`305` 变）/ Linux `3,036 → 3,049`（`+13/−0`，`118` 变；与 Windows `26.1215.2850.0` 共享 `22330` 线） |
| [26.1212.5555.0](2026-12-17_26.1212.5555.0.md) | `win` | 2026-12-17 | 官方 Windows `x64` MSIX 静态差分（`26.1212.4238.0 → 26.1212.5555.0`，跳过未挂出的 `26.1212.5073.0`；内部映射 `26.1212.32238` / `41890` → `26.1212.42035` / `42895`，整包 `+32,895` B / `+0.0042%`，解包 `+162,508` B / `+0.0091%`，全 MSIX `3,126 → 3,126`，`+1 / −1 / 186` 变；同期核查确认 macOS `appcast.xml` 与 Linux `InRelease`/`Packages` 仍停留 `26.1212.42035` 逐字节不变）：壳层重编两步合一追平更新，**Chromium 跨 patch 升级 `159.0.8154.59 → 159.0.8154.108`**，**Electron 维持 `42.3.0`** 不变（`TimeDateStamp 0x6b0f627c → 0x6b2077ac`：`chrome.dll` `+268,288` B / `.text +235,808`、`ChatGPT.exe` `−33,280` B、其余 `7` 件尺寸变化 PE 净 `−78,336` B、`5` 件等尺寸重编 PE［`libEGL`/`libGLESv2`/`dxcompiler`/`chrome_wer`/`eventlog_provider`］、`resources.pak` `+152` B、双 V8 快照、`55` 份 `locales/*.pak` `+3,064` B、`159.0.8154.59.manifest → .108.manifest`、`reading_mode_gdocs_helper_manifest.json` `+1` B；`4` 件微软 redistributable 纯重签；`Codex.exe` trampoline `0x6b20e586 → 0x6b2231f3`；`ChatGPT.exe` 双 `.rsrc` SHA-256 `5a5fc529…`/`4dc5653a…` 实算吻合；`AppxSignature.p7x` `CA G 022 [AOC] → G 028 [EOC]`）；`app.asar`（`29,280,957` B，`0` B 差量、`+0/−0`、`55` 变）无 `.js` 源码改动（`package.json`、`.owl-cjs-cache.json`、`49` 件等尺寸再生成 `.owl-cjs-cache`［`early-bootstrap-868` 抽验仅头部 `7` 字节 stamp 差］、`4` 份 `.codex-native-module-build.json` 轮换 `runtimeArchiveSha aece2f35… → 5ed564d6…`）；`webview.asar` 累计轻重建（`+2,441` B ＝ `41233` `+2,020` B + `42035` `+421` B、`+14/−14` 改名［`11` JS + `3` CSS `{37,151, 81,340, 86,634}` B］、`2` 份 HTML 指针变动，CSP 不变），主 chunk `785732.d12e4064ba`（`+2,013` B，Win == macOS `42035` 同字节，MD5 `29383132…`，`unIO.z 5699d916…`），唯一换号 `903295 → 735515`（`−858` B），累计吸收 `41233` 线 `grpc_event` 扩张（主 chunk `+7` 新增 / `4` 计数变化；全树 `+6` / `5`；其余 `7` 类全等），落入 `42035` 线唯一真代码变化 `832345`（`+421` B，`getMenuPortalContainer` 预备接线，provider 未随包），闭合三端对照（Win↔macOS `15,104/15,106`、Win↔Linux `15,123/15,125`）；全部 `6` 件 Codex/rg 引擎族 PE 等尺寸且 `TimeDateStamp` 恒等纯重签（`0.178.0-alpha.5`、`buildCommit 9776d3c2…`，Windows 实包连续第二版 / 连续第四条桌面线）；MCP（`codex-app-tools/.mcp.json` `9` 工具与 `server.mjs` `167be62c…`）、`cmaps/`/`standard_fonts/`、`@oai` 版本/文档及独立插件均不变（`5` App 线插件升至 `26.1212.42035`、`11` 份 `plugin-signatures` 含 `receipt.json` `run_id 49481497129 → 49729043314` / `workflow_sha 79f1e834… → 0e21d4af…`、`browser-service.mjs` 仅两处版本串轮换、`53` 件 `cua_node` `pnpm`/重签轮换、`8` 件 `native/` 与 `8` 件 `app.asar.unpacked` 等尺寸哈希轮换） |
| [26.1212.42035](2026-12-16_26.1212.42035.md) | `mac`、`ubuntu` | 2026-12-16 | 官方 macOS `arm64` `.zip`（Ed25519 验签通过，`+185,674` B / `+0.026%`，`42895-42490` 增量包 `22.93` MB ≈ `3.19%`）与 Linux `amd64` `.deb`（`gpgv` 验签 `InRelease` → `Packages`，`−7,352` B / `−0.0014%`，`Installed-Size +72` KB）静态差分（`26.1212.41233` / `42490` → `26.1212.42035` / `42895`；macOS `appcast.xml` 中间条目 `26.1212.41730` / `42668`［`718,810,696` B］未拆包）：壳层重编更新，**Chromium 跨 patch 升级 `159.0.8154.59 → 159.0.8154.108`**（自 `26.1209.21055` 以来首个实质版本变化，`SCMRevision` `refs/branch-heads/8154@{#2443} → {#3289}`，`+846` 提交），**Electron 维持 `42.3.0`** 不变（macOS `Codex Framework` 版本目录整树改名 `+280 / −280` 且主二进制 `+429,168` B / `+0.15%`；Linux `65` 件壳族含 `ChatGPT` `+69,632` B、`libEGL`/`libGLESv2`/`libvk_swiftshader`/`libvulkan.so.1`、`resources.pak` `+152` B、`55` 个 `locales/*.pak`、`browser_crashpad_handler` 与双 V8 快照）；Codex CLI（`0.178.0-alpha.5`，`buildCommit 9776d3c2…`）连续第三版零引擎重编，`Skydive.app`、`Codex Computer Use.app`、`cua_node` 依赖与 MCP（`codex-app-tools/.mcp.json` `e9e78ce5…` `9` 工具、`server.mjs` `167be62c…`）逐字节不变；`app.asar`（macOS `+4` B / Linux `0` B，各 `53` 变）主进程 JS 源码零变化（`package.json`、两份 `.codex-native-module-build.json`、`.owl-cjs-cache.json` 与 `49` 件等尺寸再生成 `.owl-cjs-cache`；抽验 `early-bootstrap-868` 仅头部 `7` 字节 stamp 差）；`webview.asar`（双端同增 `+421` B，macOS `+9/−9` 与 `2` HTML / Linux `+8/−8` 与 `1` HTML，双端交集连续第三版 `15,091 / 15,093` 同字节）主 chunk `785732` 等尺寸（macOS `d12e4064ba` / Linux `ecbab5eec2`，仅 `unIO.z` `3d9596b3… → 5699d916…` 与 `sourceMappingURL`），`8` 类功能字符串集合（含 `grpc_event`）零增删零漂移，唯一真代码变化为 `832345`（`+421` B，目的地/探索菜单 `getMenuPortalContainer?.()` 预备接线，provider 未随包）；`4` App 线插件升至 `26.1212.42035` 并重签（`receipt.json` `run_id 49648471224 → 49729043314`、`workflow_sha e70dd9a3… → 0e21d4af…`，`browser-service.mjs` 仅版本串轮换）；macOS `3,486 → 3,486`（`+280/−280`，`117` 变）/ Linux `3,036 → 3,036`（`88` 变；Windows Store 指针跳切 `26.1212.5555.0`/`42035`，跳过未挂出的 `5073.0`，CDN MSIX 404） |
| [26.1212.41233](2026-12-16_26.1212.41233.md) | `mac`、`ubuntu` | 2026-12-16 | 官方 macOS `arm64` `.zip`（Ed25519 验签通过，`+5,577` B / `+0.0008%`，`42490-41890` 增量包 `2.85` MB ≈ `0.40%`）与 Linux `amd64` `.deb`（`gpgv` 验签 `InRelease` → `Packages`，`−12,468` B / `−0.0023%`，`Installed-Size +2` KB）静态差分（`26.1212.32238` / `41890` → `26.1212.41233` / `42490`，双端全包零增删）：Codex CLI（`0.178.0-alpha.5`，`buildCommit 9776d3c2…`）与 Chromium（`159.0.8154.59`）连续第二版零重编，Linux `.deb` 全包无任何二进制变化件（`Skydive.app`、`Codex Computer Use.app`、四项 macOS `computer-*` 插件［`1.0.1002552`］与 `cua_node` 文档全部逐字节不变）；`app.asar` 全面静止（双端 `0` B 差量、`+0/−0`，唯一变更件＝`package.json` `version`/`codexBuildNumber`，全部 `65` 份 `native-menu-locales`、`eb-868`/`eb-916`/`app-server-host`、MCP `codex-app-tools/.mcp.json` `e9e78ce5…` `9` 工具与 `server.mjs` `167be62c…` 逐字节不变）；唯一实质变动为 `webview.asar` 轻重建（双端同增 `+2,020` B、`+14/−14` 纯改名对［`8` JS + `3` 等尺寸 CSS `{81,340, 86,634, 37,151}` B + 入口/独立窗口/主 chunk 各 `1`］、`2` 份 HTML 指针变动，macOS↔Linux `15,091 / 15,093` 同字节，CSP 不变），主 chunk 维持 `785732`（`+2,013` B：macOS `8b0e2043cf` / Linux `cb4eeab1b1`，维持 `8` B 平台差），唯一换号分块 `903295 → 735515`（`−858` B），全树 `7` 类非遥测字符串集合零增删零漂移，新增 **`grpc_event +11`**（`artifact_session`、`codex_artifacts` ×3、`execute_artifact_code`、`inspect_artifact`、`create_presentation`、`create_spaces_sheet`、`create_spreadsheet`、`import_spaces_sheet`、`desktop_routing_calls`、`desktop_routing_turn` ×2、`voice_chat`）；`4` App 线插件升至 `26.1212.41233` 并重签（`receipt.json` `run_id 49481497129 → 49648471224`、`workflow_sha 79f1e834… → e70dd9a3…`、`.bundle-id 58de88b1… → b53a509b…`，`browser-service.mjs` 逐字节证实仅两处版本串轮换）；macOS `3,486 → 3,486`（`132` 变）/ Linux `3,036 → 3,036`（`21` 变，无二进制变化件；Windows Store 指针切 `26.1212.5073.0`/`41233`，CDN MSIX 404） |
| [26.1212.4238.0](2026-12-15_26.1212.4238.0.md) | `win` | 2026-12-15 | 官方 Windows `x64` MSIX 静态差分（`26.1212.2500.0 → 26.1212.4238.0`，内部映射 `26.1212.21740` / `41015` → `26.1212.32238` / `41890`，整包 `+457,357` B / `+0.059%`，解包 `+387,442` B / `+0.022%`，全 MSIX `3,126 → 3,126`，`+0 / −0 / 129` 变；同期核查确认 macOS `appcast.xml` 与 Linux `InRelease`/`Packages` 仍停留 `26.1212.32238` 逐字节不变）：Windows 首次整轮零二进制重编——全部 `6` 件 Codex/rg 引擎族 PE（`codex.exe` `400,557,360` B `0.178.0-alpha.5` / `buildCommit 9776d3c2…`，`TimeDateStamp 0x6b1d9c86` 与 `.text` 恒等；`rg.exe` `TimeDateStamp 0x6aa4fa8d`）及全部 `19` 件 Chromium `159.0.8154.59` 壳族 PE（`chrome.dll` `346,843,952` B 回归纯重签、`libEGL.dll` 签名区 `+8` B、`ChatGPT.exe` 双 `.rsrc` SHA-256 `9879ce51…`/`e679453b…` 实算吻合、`Codex.exe` trampoline 仅时间戳轮换；`AppxSignature.p7x` `CA G 024 [AOC] → G 022 [AOC]`）均为纯 Authenticode 重签（`cmaps/`/`standard_fonts/`/`resources.pri` 零变化）；`app.asar`（`29,284,646 → 29,280,957` B，`−3,689` B 与 macOS/Linux `32238` 差量逐字节一致，`+0/−0`，`70` 变）主进程 JS 零改动（`eb-868`/`eb-916`/`app-server-host`/`.mcp.json`/`server.mjs` 逐字节不变；Windows 不含 macOS 专属 `codex-app-skydive` 及 `Skydive.app` / `Codex Computer Use.app` `1002552` 重建），仅更新 `package.json`（`version`/`codexBuildNumber`）、`4` 份 `.codex-native-module-build.json` 哈希清单与全部 `65` 份 `native-menu-locales/*.json`（全语种退场 `sidebarFeatureNavigation.space.newPage` + 文案打磨）；`webview.asar` 轻重建（`+391,275` B / `+10` 文件、`+743/−733`、`3` 份 HTML 指针变动，根 CSS `8d63f1a3628f → 21d664cfe40a` 三端同名，CSP 不变），主 chunk 维持 `785732.dc176e03e0`（`+637` B，Win == macOS `32238` 同字节，MD5 `884d70ef…`，主 chunk 八类集合全等），全树口径新增 `kebab +5`（`data-model-picker-power-slider-orbit-field`/`data-lenses`/`data-has-orbit`/`data-in-field`/`data-unhighlighted`）与 `grpc_event +2`（`burst_canceled`/`persistent_mode`），闭合三端对照（Win↔macOS `15,104/15,106`、Win↔Linux `15,123/15,125`）；`cua_node`（`59` 变，四项 `@oai` 版本零升级）更新 `@oai/cua`（`tinysky_alt/create_documentation.js` `−553` B `read_core` 裁掉 CAPTCHA addendum、`test/documentation.d.ts` 退场 `CONFIRMATION_ADDENDUM`、`create_bootstrap_emitter.js` `+2` B）与 `@oai/cua-repl`（三平台 `instructions/*/output.md` 增补收到 model change announcement 时调用 `await cua.rewriteDocumentation()`）；MCP（`codex-app-tools/.mcp.json` `9` 工具与 `server.mjs` `167be62c…`）及独立插件（`deep-research`/`latex`/`plan`/`visualize`）逐字节不变（`5` App 线插件升至 `26.1212.32238`、`11` 份 `plugin-signatures` 含 `receipt.json` `run_id 49199723738 → 49481497129`、`browser-service.mjs` 仅两处版本串轮换、`native/` `8` 件与 `app.asar.unpacked` `8` 件等尺寸哈希轮换） |
| [26.1212.32238](2026-12-15_26.1212.32238.md) | `mac`、`ubuntu` | 2026-12-15 | 官方 macOS `arm64` `.zip`（Ed25519 验签通过，`+525,923` B / `+0.073%`，`41890-41015` 增量包 `55.53` MB ≈ `7.7%`）与 Linux `amd64` `.deb`（`gpgv` 验签 `InRelease` → `Packages`，`+765,000` B / `+0.143%`，`Installed-Size +378` KB）静态差分（`26.1212.21740` / `41015` → `26.1212.32238` / `41890`，双端全包零增删）：macOS 专属 `Skydive.app` 独立版本线重建 `26.1213.1002518 → 26.1214.1002552`（`16` 变，`MacOS/Skydive` `+71,184` B 唯一主件真重编、`DockArtwork` plist / `SkydiveAppIcon.icns` / `Assets.car` 更新），配套 `Codex Computer Use.app`（约 `25` 件）与四项 macOS 专属 `computer-*` 插件同号轮换 `1.0.1002518 → 1.0.1002552`；`app.asar`（双端同降 `−3,689` B、`+0/−0`、`66` 项变更完全同集）主进程 JS 零改动，仅更新 `package.json`（`version`/`codexBuildNumber`）与全部 `65` 份 `native-menu-locales/*.json`（全语种整体退场 `sidebarFeatureNavigation.space.newPage` 且零新增键 + 更新/关于页/策略恢复/退出文案打磨）；`webview.asar` 轻重建（macOS `+445,189` B / `+9` 文件、Linux `+391,295` B / `+10` 文件，双端交集 `15,091/15,093` 同字节，macOS `+743/−734` 与 `3` 份 HTML 指针变动，根 CSS `8d63f1a3628f → 21d664cfe40a`，CSP 不变），主 chunk 维持 `785732`（`+637` B，macOS `dc176e03e0` / Linux `71676b84e6`，主 chunk 八类集合全等），全树口径新增 `kebab +5`（`data-model-picker-power-slider-orbit-field`/`data-lenses`/`data-has-orbit`/`data-in-field`/`data-unhighlighted`）与 `grpc_event +2`（`burst_canceled`/`persistent_mode`）；`@oai/cua` 重构 `create_bootstrap_emitter.js`/`create_documentation.js` 且 `@oai/cua-repl` 三平台 `instructions/*/output.md` 增补收到 model change announcement 时调用 `await cua.rewriteDocumentation()`（依赖版本零升级）；Codex CLI（`0.178.0-alpha.5`，`buildCommit 9776d3c2…`）、Chromium（`159.0.8154.59`）、Electron 壳与 MCP（`codex-app-tools/.mcp.json` `9` 工具、`server.mjs`）零重编/零功能变化（`4` App 线插件重签，`receipt.json` `run_id 49199723738 → 49481497129`，`browser-service.mjs` 仅两处版本串轮换）；macOS `3,486 → 3,486`（`197` 变）/ Linux `3,036 → 3,036`（`27` 变，零二进制重编；Windows Store 指针切 `26.1212.4238.0`/`32238`，CDN MSIX 404） |
| [26.1212.2500.0](2026-12-15_26.1212.2500.0.md) | `win` | 2026-12-15 | 官方 Windows `x64` MSIX 静态差分（`26.1209.5187.0 → 26.1212.2500.0`，内部映射 `26.1209.41427` / `40556` → `26.1212.21740` / `41015`，整包 `+2,376,378` B / `+0.307%`，解包 `+3,371,150` B / `+0.189%`，全 MSIX `2,933 → 3,126`，`+217 / −24 / 270` 变；同期核查确认 macOS `appcast.xml` 与 Linux `InRelease`/`Packages` 仍停留 `26.1212.21740` 逐字节不变）：全部 `5` 件 Codex PE 引擎换挡真重编 `0.177.4 → 0.178.0-alpha.5`（`codex.exe` `+11,092,480` B / `.text +8,781,184` B、`sandbox-service` `+242,688` B、`code-mode-host` `+6,144` B、`command-runner` `+4,096` B、`sandbox-setup` `+1,024` B、`buildCommit 50c90d2e… → 9776d3c2…`；`rg.exe` 纯重签；内置工具面零增减）；Chromium `159.0.8154.59` 同版壳重编（`chrome.dll` `+28,160` B / `.text +27,072` B、`libEGL.dll` `−8` B；其余 `16` 件壳族 PE 纯重签；`ChatGPT.exe` 双 `.rsrc` SHA-256 `74e864d8…`/`f930c388…` 实算吻合；`AppxSignature.p7x` `CA G 028 [EOC] → G 024 [AOC]`）；本地 PDF/XLSX 解析栈进场（`cmaps/` ×169 `1.17` MB、`standard_fonts/` ×16 `780` KB、`[Content_Types].xml` `+bcmap`/`+pfb`、`package.json` `+unpdf`/`+ssf`/`+sax`、`document-search-worker.js` `65.2` KB → `1.78` MB `+1,714,875` B）；MCP `codex-app-tools/.mcp.json` 新增 `create_side_chat`（`approval_mode: "prompt"`，`eb-868` 同步新增）且 `server.mjs`（`+3,362` B，六通道 `renderModelContext` encoder + `35` 项 automation/sync token）重新收敛至三端同哈希 `167be62c…`；`app.asar`（`+1,899,442` B / `+6.94%`、`+80/−76`、`95` 变，`codex_desktop:*` IPC `18 ↔ 18`）新增分块 `493`（云环境 protobuf `EnvironmentSpec`/`EnvironmentConfig`/`EnvironmentInstanceService`）、`eb-916`（`+64,514` B：`codex-app-{turn-metadata,sidebar-sync}`，不含 macOS 专属 `codex-app-skydive`）与全部 `65` 语种 `native-menu-locales`；`webview.asar` 全量重建（`−15,676` B、`+210` 文件、`+10,386/−10,176`、`3` HTML 变化），主 chunk 换号 `448563 → 785732.4ce485c45f`（`+453,891` B，Win == macOS 同字节，`kebab +92/−87`、`persist +3/−21`、`grpc_event +214/−83`，其余五类等集），入口 `5 → 6`（独立窗口 `8 → 9`），新增三端同哈希 `_octane/data-worker.js`（`33aa4bd6…`），轮换 `.NET WASM`（`Walnut` `+32.3` KB），CSP 移除 `wss://realtime.*.com/phone`，闭合三端对照（Win↔macOS `15,079/15,081`、Win↔Linux `15,113/15,115`）；`cua_node` `sharp 0.35.6` 收编（`−12,384,771` B，移除 `libvips-cpp-8.18.7.dll`/`sharp-win32-x64-0.35.5.node`，`bin/node_repl.exe` `−13.18` MB，`@oai/sky 0.8.6`）；`visualize` 插件重构（`−19` `charts/*` → `components/*` ×9 + `acorn.mjs`/`check.mjs`/`save.py`；`5` App 线插件升至 `26.1212.21740`、`13` 份 `plugin-signatures`、`skills/.gitkeep` 移除；不含 macOS 专属 `Skydive.app` 与四个 `1.0.1002518` 插件） |
| [26.1212.21740](2026-12-15_26.1212.21740.md) | `mac`、`ubuntu` | 2026-12-15 | 官方 macOS `arm64` `.zip`（Ed25519 验签通过，`+30,436,080` B / `+4.42%`，`41015-40556` 增量包 `174.41` MB ≈ `24.3%`）与 Linux `amd64` `.deb`（`gpgv` 验签 `InRelease` → `Packages`，`+1,357,752` B / `Installed-Size +15,985` KB）静态差分（`26.1209.41427` / `40556` → `26.1212.21740` / `41015`）：macOS 专属引入 `Skydive.app`（`42` 文件、`com.openai.sky.dive` `26.1213.1002518`、`18.2` MB Swift 二进制、`LiveKitWebRTC.framework`、`SkydiveHelper.plist` LaunchAgent、`codex-app-skydive` RPC 并退场 `native-companion`）；双端新增本地 PDF/XLSX 解析栈（`cmaps/` ×169 `.bcmap`、`standard_fonts/` ×16、`package.json` `+unpdf`/`+ssf`/`+sax`）；Codex CLI 引擎切回 alpha 线 `0.177.4 → 0.178.0-alpha.5`（`buildCommit 50c90d2e… → 9776d3c2…`：macOS `MacOS/codex` `+6,290,736` B、`codex-voice-host` `+71,104` B + voice 轮换、等尺寸 `rg`；Linux `codex` `+7,525,888` B、`code-mode-host` `+4,096` B、`rg` `e62198eb…` 不变、`resources/node` `v24.24.0`；无新顶层内置工具）；Chromium `159.0.8154.59` 同版壳重编（macOS `Codex Framework` `+16,208` B；Linux `ChatGPT` `+24,576` B）；MCP `codex-app-tools/.mcp.json` 新增 `create_side_chat`（`approval_mode: "prompt"`、`app-server-host-817` 可选 `prompt`）且 `server.mjs` `+3,362` B 引入 model-context encoder（打破 `05b114c1…` 纪录）；`app.asar`（macOS `+7.04%` / Linux `+6.78%`、`+80/−76`、`93` 变、`32` 模块重命名）以 `428` 替换 `584`（`AsbRpcClient`/`PortalProtocol`）、新增模块 `335`（`projectTurnMetadata`）并扩容 `eb-916`（`+89.3` KB：`codex-app-{skydive,turn-metadata,sidebar-sync}`）与 `eb-868`（`+9.6` KB）；`webview.asar` 全量重建（macOS `+215` / Linux `+210` 文件、双端交集 `15,066/15,068` 同字节、主 chunk `448563 → 785732` `+453.9` KB / `+5.1%`、入口脚本 `5 → 6`、`workers/` `5` 件音频 worklet、`_octane/data-worker.js`、`33` 件 `System.*` `.NET WASM` 程序集、`index.html` CSP 移除 `wss://realtime.*.com/phone`、`grpc_event +214/−83`、`persist +3/−21`、`kebab +92/−87`）；`cua_node` 升级 `@oai/sky 0.8.6`、Node `v24.24.0`、`sharp 0.35.6`（`libvips 8.18.8`）、`corepack 0.37.0`、`semver 7.8.6`，`browser-service.mjs` `+37.2` KB，macOS `computer-use` 插件升至 `1.0.1002518`；`visualize` 插件重构（`−19` `charts/*.md` → `components/*` ×9 + `acorn.mjs`/`check.mjs`/`save.py`，`plugin.tar.gz` `+91.4` KB）；macOS `3,251 → 3,486`（`+259/−24`，`340` 变）/ Linux `2,843 → 3,036`（`+217/−24`，`164` 变；Windows Store 指针切 `26.1212.2500.0`/`21740`，CDN MSIX 404） |
| [26.1209.5187.0](2026-12-13_26.1209.5187.0.md) | `win` | 2026-12-13 | 官方 Windows `x64` MSIX 静态差分（`26.1209.4107.0 → 26.1209.5187.0`，内部映射 `26.1209.32027` / `39845` → `26.1209.41427` / `40556`，整包 `+56,454` B / 解包 `+418,900` B，全 MSIX `2,933 → 2,933`，`+0 / −0 / 123` 变）：全部 `5` 件 Codex PE 引擎重编升至 `0.177.4`（`codex.exe` `+391,168` B / `.text +315,456` B、`sandbox-service` `+28,160` B、`code-mode-host` `−6,144` B、`sandbox-setup`/`command-runner` 等尺寸时间戳轮换、`buildCommit 58a34cde… → 50c90d2e…`；`rg.exe` 纯重签；内置工具面零增减，`apply_patch_tool_type` `22 → 22`）；Chromium `159.0.8154.59` 零重编（`18` 件壳族 PE 等尺寸且 `TimeDateStamp` 恒等纯重签、`ChatGPT.exe` 双 `.rsrc` SHA-256 `f7998ef3…`/`5ff054b3…` 实算吻合；`AppxSignature.p7x` `CA G 026 [EOC] → G 028 [EOC]`）；`webview.asar`（`+4,958` B 与 macOS/Linux 差量逐字节一致、`+111/−111` 改名、`1` HTML 变化）主 chunk `448563.52dbe3f1e8`（`−1,756` B，Win == macOS `41427` 同哈希，`grpc_event −2` 将 `codex_onboarding`/`workspace_lookup_result` 挪入 `942151` `+2,208` B、`968828` `+2,208` B 与换号 `295540 → 896463` `+2,230` B［`hideFirstNewThreadOnboardingPromos` on `"/"`］，另 `925098` `+68` B 新增 `defaultToEveryday`，闭合三端 `41427` 对照：Win↔macOS `14,920/14,921`、Win↔Linux `14,903/14,905`）；`app.asar`（`+306` B、`+4/−4` `2` 对改名［`868`、`916`］、`8` 变；`app-server-host.js`/`sqlite-writer.js`/`thread-catalog-entry-worker.js` 零变化）新增全局状态键 `local-work-originator-cutoff-at-ms`（`early-bootstrap-868` `+137` B、主 bundle `916` `fbd0c8985807da7d` `+169` B 读取 `localWorkOriginatorCutoffAtMs`）及工作模式 Zod `defaultToEveryday`（`STEPS_PROSE` 回退）；MCP（`server.mjs` `05b114c1…`、`2` 份 `.mcp.json`、`artifact-template-picker/server.mjs`）、技能与 `cua_node` 版本（`@oai/cua 0.2.9`/`@oai/cua-repl 0.1.8`/`@oai/sky 0.8.5`/`@oai/browser-desktop 0.1.1`）均不变（`cua_node` `53` 项 `pnpm` 轮换、`native/` `8` 件与 `app.asar.unpacked` `8` 件等尺寸哈希轮换、`11` 份 `plugin-signatures` 重签） |
| [26.1209.41427](2026-12-13_26.1209.41427.md) | `mac`、`ubuntu` | 2026-12-13 | 官方 macOS `arm64` `.zip`（Ed25519 验签通过，`+168,255` B，`40556-39845` 增量包 `26.79` MB ≈ `3.9%`）与 Linux `amd64` `.deb`（`gpgv` 验签 `InRelease` → `Packages`，`+92,812` B）静态差分（`26.1209.32027` / `39845` → `26.1209.41427` / `40556`，双端零增删，闭合 Sparkle `41427 ↔ 40556` 分叉）：Codex CLI 引擎补丁重编 `0.177.3 → 0.177.4`（`buildCommit 58a34cde… → 50c90d2e…`：macOS `MacOS/codex` `+671,424` B、`code-mode-host` `+560` B、等尺寸 `rg` 与 voice 刷新；Linux `codex` `+248,832` B、`code-mode-host` `−4,096` B，`rg` `e62198eb…` 与 Electron 壳零变化；Chromium 停留在 `159.0.8154.59`）；`webview.asar`（双端同增 `+4,958` B，macOS `+112/−112` / Linux `+111/−111` 哈希改名，macOS↔Linux `14,903/14,905` 同字节，macOS `357055 → 246c53b848` 与 Windows 收敛）主 chunk `448563` 双端同降 `−1,756` B（macOS `52dbe3f1e8` / Linux `1b7af03fb0`，`grpc_event −2` 挪出 `codex_onboarding`/`workspace_lookup_result`，其余 `7` 类全等），由异步 chunk `942151`（`+2,208` B）、`968828`（`+2,208` B）与换号 `295540 → 896463`（`+2,230` B，`hideFirstNewThreadOnboardingPromos` on `"/"`）承接 onboarding 漏斗遥测，另 `925098`（`+68` B）新增 `defaultToEveryday`；`app.asar`（双端同增 `+314` B、`+4/−4` `2` 对改名［`868`、`916`］、`4` 变；`app-server-host.js`/`sqlite-writer.js`/`thread-catalog-entry-worker.js` 零变化）新增全局状态键 `local-work-originator-cutoff-at-ms`（`early-bootstrap-868` `+137` B、双端同哈希 `916` `d7f9461fabeceed4` `+169` B 读取 `localWorkOriginatorCutoffAtMs`）及工作模式 Zod `defaultToEveryday`（`STEPS_PROSE` 回退）；MCP（`server.mjs` `05b114c1…`、`.mcp.json`）、技能与 `cua_node` 版本（`@oai/cua 0.2.9`/`@oai/cua-repl 0.1.8`/`@oai/sky 0.8.5`/`@oai/browser-desktop 0.1.1`）均不变；macOS `3,251 → 3,251`（`433` 变含 `426` 件等尺寸）/ Linux `2,843 → 2,843`（`23` 变含 `17` 件等尺寸） |
| [26.1209.4107.0](2026-12-13_26.1209.4107.0.md) | `win` | 2026-12-13 | 官方 Windows `x64` MSIX 静态差分（`26.1209.2770.0 → 26.1209.4107.0`，内部映射 `26.1209.22210` / `38863` → `26.1209.32027` / `39845`，整包 `+80,929` B / 解包 `+124,404` B，全 MSIX `2,933 → 2,933`，`+0 / −0 / 123` 变）：全部 `5` 件 Codex PE 引擎重编升至 `0.177.3`（跳过 `0.177.2`：`codex.exe` `+95,232` B / `.text +9,984` B、`code-mode-host` `−2,048` B、`sandbox-setup` `−1,024` B、`sandbox-service` `−512` B、`command-runner` 等尺寸时间戳轮换；`rg.exe` 纯重签；引擎内置工具面零增减，`apply_patch` `+2` 预设串经 Linux `0.177.3` 旁证为全平台同增）；Chromium `159.0.8154.59` 零重编（`18` 件壳族 PE 等尺寸且 `TimeDateStamp 0x6b0f627c` 族恒等纯重签、`ChatGPT.exe` 双 `.rsrc` SHA-256 `933ae758…`/`44935760…` 实算吻合；`AppxSignature.p7x` `CA G 022 [AOC] → G 026 [EOC]`）；`webview.asar`（`+29,572` B 与 macOS 差量逐字节一致、`+128/−128` 改名、`3` HTML 变化）主 chunk `448563.33b4b6548c`（`+10,175` B，Win == macOS `32027` 同哈希，新增 `gate 586806084`［`deviceCheckFallbackEnabled()`］与 `grpc_event` `devicecheck_native_unavailable`/`devicecheck_unsupported_device`/`usage_based`，闭合三端 `32027` 对照：Win↔macOS `14,918/14,920`、Win↔Linux `14,903/14,905`）；`app.asar`（`+3,065` B、`+6/−6` `3` 对改名［`719`、`868`、`916`］、`14` 变、主 bundle `916` `+482` B `f97620819b` 扩张 `com.apple.devicecheck.error` `2 → 3`）经 `app-server-host.js`（`+369` B，重置本地同步状态与检查点）、`sqlite-writer.js`（`+740` B，`originator TEXT` 列）、`early-bootstrap-868`（`+367` B）与 `thread-catalog-entry-worker.js`（`+71` B，Zod `originator`）落地迁移 `20261212005100`；MCP（`server.mjs` `05b114c1…`、`2` 份 `.mcp.json`、`artifact-template-picker/server.mjs`）、技能与 `cua_node` 版本（`@oai/cua 0.2.9`/`@oai/cua-repl 0.1.8`/`@oai/sky 0.8.5`/`@oai/browser-desktop 0.1.1`）均不变（`cua_node` `53` 项 `pnpm` 轮换、`native/` `8` 件与 `app.asar.unpacked` `8` 件等尺寸哈希轮换、`11` 份 `plugin-signatures` 重签；同期渠道核查观测到下一线 `26.1209.41427` 已在 macOS［构建号 `40556`］/Linux 上架且 Windows Store 指针切 `5187.0`、CDN MSIX 404，本条目未取证） |
| [26.1209.32027](2026-12-12_26.1209.32027.md) | `mac`、`ubuntu` | 2026-12-12 | 官方 macOS `arm64` `.zip`（Ed25519 验签通过，`+50,993` B，`39845-38863` 增量包 `19.98` MB ≈ `2.9%`）与 Linux `amd64` `.deb`（`gpgv` 验签 `InRelease` → `Packages`，`+89,964` B）静态差分（`26.1209.22210` / `38863` → `26.1209.32027` / `39845`，双端零增删）：Codex CLI 引擎补丁重编 `0.177.1 → 0.177.3`（跳过 `0.177.2`、`buildCommit 68bee04c… → 58a34cde…`：macOS `MacOS/codex` `+122,096` B、`code-mode-host` `−624` B、等尺寸 `rg` 与 voice `.dylib` 刷新；Linux `codex` `+62,592` B、`code-mode-host` `+4,096` B，`rg` 与 Electron 壳零变化；Chromium 停留在 `159.0.8154.59`）；`webview.asar`（macOS `+29,572` B / Linux `+29,544` B、`+128/−128` 改名、`3` HTML 变化、macOS↔Linux `14,903/14,905` 同字节、根 CSS `9e999ec9564d` `+109` B）主 chunk `448563` `+10,175` B（macOS `33b4b6548c` / Linux `bcb3a3cdfd`）新增 `gate 586806084`（`deviceCheckFallbackEnabled()` + `retryDeviceCheckAt`/`deviceCheckCoolingDown()`）、`grpc_event` `+devicecheck_native_unavailable`/`+devicecheck_unsupported_device`/`+usage_based`（`account_user.seat_type === "usage_based"`）与 `7` 项 DeviceCheck 错误枚举（其余 `6` 类集合全等）；`app.asar`（双端同增 `+3,071` B、`+4/−4` `2` 对改名［`868`、`916`］、`10` 变）经 `app-server-host.js`（`+368` B，`originator TEXT` + 本地同步状态与检查点重置）、`sqlite-writer.js`（`+740` B 双端同字节）与 `thread-catalog-entry-worker.js`（`+71` B 双端同字节、Zod `originator`）落地迁移 `20261212005100_add_local_thread_catalog_originator`，主 bundle `916`（`+481` B 双端同哈希 `154008c1c4a0eeaa`）同步扩张 DeviceCheck 错误分类（`com.apple.devicecheck.error` `2 → 3`）；MCP（`server.mjs` `05b114c1…`、`.mcp.json`）、技能与 `cua_node` 版本（`@oai/cua 0.2.9`/`@oai/cua-repl 0.1.8`/`@oai/sky 0.8.5`/`@oai/browser-desktop 0.1.1`）均不变；macOS `3,251 → 3,251`（`165` 变含 `157` 件等尺寸）/ Linux `2,843 → 2,843`（`23` 变含 `15` 件等尺寸；Windows Store 指针切 `26.1209.4107.0`/`32027`，CDN MSIX 404） |
| [26.1209.2770.0](2026-12-12_26.1209.2770.0.md) | `win` | 2026-12-12 | 官方 Windows `x64` MSIX 静态差分（`26.1209.2433.0 → 26.1209.2770.0`，内部映射 `26.1209.21633` / `38623` → `26.1209.22210` / `38863`，整包 `−42,130` B / 解包 `−65,600` B，全 MSIX `2,933 → 2,933`，`+0 / −0 / 123` 变）：全部 `5` 件 Codex PE 引擎稳定版化真重编 `0.177.0-alpha.2.1 → 0.177.1`（`codex.exe` `−78,336` B / `.text −55,626`、`sandbox-service` `+27,648` B、`code-mode-host` `+2,560` B、`sandbox-setup` `+1,024` B、`command-runner` 等尺寸时间戳轮换；`rg.exe` 纯重签；内置工具名命中数逐项相同）；Chromium `159.0.8154.59` 零重编（`18` 件壳族 PE 等尺寸且 `TimeDateStamp 0x6b0f627c` 恒等纯重签、`ChatGPT.exe` 双 `.rsrc` SHA-256 `bb0c6e41…`/`4ce72489…` 实算吻合；`AppxSignature.p7x` `CA G 023 → G 022 [AOC]`）；`app.asar`（`+3,332` B、`+6/−6` `3` 对改名、`10` 变、主 bundle `916` `+2,831` B `5ea20aa3…`）于 `app-server-host.js`（`+373` B）新增 `getRequestAuthenticatedPrincipal("transport") → getConnectedTransportPrincipal()` 并于 `app-server-host-240` 做三处翻页/恢复微调（IPC/RPC 集合全等）；`webview.asar`（`−21,697` B 与 macOS 差量逐字节一致、`+136/−136` 改名、仅 `1` HTML 变化）主 chunk `448563.6989a96064`（`+688` B，与 macOS `22210` 同哈希，唯一字符串集合增量 `grpc_event +activity_label`，闭合三端 `22210` 对照：Win↔macOS `14,920/14,921`、Win↔Linux `14,903/14,905`）；MCP（`server.mjs` `05b114c1…`、`2` `.mcp.json`）、技能与 `cua_node` 版本（`@oai/cua 0.2.9`/`@oai/cua-repl 0.1.8`/`@oai/sky 0.8.5`/`@oai/browser-desktop 0.1.1`）均不变（`cua_node` `53` 项 `pnpm` 轮换、`native/` `8` 件与 `app.asar.unpacked` `8` 件等尺寸哈希轮换、`11` 份 `plugin-signatures` 重签） |
| [26.1209.22210](2026-12-12_26.1209.22210.md) | `mac`、`ubuntu` | 2026-12-12 | 官方 macOS `arm64` `.zip`（Ed25519 验签通过，`+8,755` B，`38863-38623` 增量包 `19.9` MB ≈ `2.9%`）与 Linux `amd64` `.deb`（`gpgv` 验签 `InRelease` → `Packages`，`−1,840` B）静态差分（`26.1209.21633` / `38623` → `26.1209.22210` / `38863`，双端零增删）：唯一结构性变化为 Codex CLI 引擎稳定版化重编（`0.177.0-alpha.2.1 → 0.177.1`：macOS `CodexCLI.app` `33` 文件更新［`MacOS/codex` `−3,472` B、`code-mode-host` `+144` B、`buildCommit 39d015fb… → 68bee04c…`］，Linux `codex` `+29,952` B + 等尺寸 `code-mode-host`，`rg` 与 Electron 壳零变化；Chromium 维持 `159.0.8154.59`）；`app.asar`（双端同增 `+2,949` B、`+20/−20` `10` 对改名、`18` 变、主 bundle `916` `+2,275` B 双端同哈希 `acea3364…`）于 `app-server-host.js`（`+373` B）新增 `getRequestAuthenticatedPrincipal("transport") → getConnectedTransportPrincipal()` 并于 `app-server-host-691` 做三处翻页/恢复微调（IPC/RPC 集合全等）；`webview.asar`（macOS `−21,697` B / Linux `−21,677` B、`+136/−136` 改名、仅 `1` HTML 变化、macOS↔Linux `14,903/14,905` 同字节）主 chunk `448563` `+688` B 唯一字符串集合增量 `grpc_event +activity_label`（`CodexEphemeralGenerationTokenUsage`；其余 `7` 类全等）；MCP（`server.mjs` `05b114c1…`、`.mcp.json`）、技能与 `cua_node` 版本（`@oai/cua 0.2.9`/`@oai/cua-repl 0.1.8`/`@oai/sky 0.8.5`/`@oai/browser-desktop 0.1.1`）均不变；macOS `3,251 → 3,251`（`165` 变含 `156` 件等尺寸 CMS 批次 `2026-12-11 07:24–07:26 UTC`，`Codex Framework` 尾段纯重签、`sky.node` 非尾段例外）/ Linux `2,843 → 2,843`（`23` 变，`cua_node` 二进制零变动） |
| [26.1209.2433.0](2026-12-11_26.1209.2433.0.md) | `win` | 2026-12-11 | 官方 Windows `x64` MSIX 静态差分（`26.1201.5006.0 → 26.1209.2433.0`，内部映射 `26.1201.41126` / `33981` → `26.1209.21633` / `38623`，整包 `+45,793,711` B / 解包 `+82,011,780` B，全 MSIX `2,920 → 2,933`，`+25 / −12 / 321` 变，取代未上架的 `2095.0`/`21055`）：`5` 件 Codex PE 引擎跨两整版真重编 `0.174.0-alpha.17 → 0.177.0-alpha.2.1`（`codex.exe` `+2.96%` / `+11.2` MB；`rg.exe` 重签）；Chromium 跨大版本 `158.0.8127.108 → 159.0.8154.59`（`12` 件壳族 PE 重编含 `chrome.dll` `+3.5` MB 与 `ChatGPT.exe` `+537` KB 及双 `.rsrc` SHA-256 实算吻合，`58` `.pak`［`55` 语种 + `3` 顶层］、快照/`icudtl.dat`、`2` 份 Blink `.txt`；`5` PE 与 `node.exe` 纯重签；`AppxSignature.p7x` `CA G 028 [EOC] → G 023 [AOC]`）；`webview.asar` 全量重建 `+64.2` MB（`+424` 文件，`+8,955/−8,531`，`+graphics-prewarmer.html`，Sentinel CSP，主 chunk `448563.36528c8104` 与 macOS `21633` 同哈希，闭合三端 `21633` 收敛：Win↔macOS `14,920/14,921`、Win↔Linux `14,903/14,905`）；`app.asar` `+16` 文件（`+60/−44`，`101` 变，IPC `30 → 18` `−15/+3` 与 Linux `21633` 等集，三端同哈希 `app-data.js` 与 `document-search-worker.js`，`916` `+104.2` KB）；Windows 首次带入 `native/browser-use-peer-authorization.node`（`767` KB）并重编 `windows-account.node`（`+2,048` B）；`codex-app-tools/.mcp.json` 首获 `CODEX_MCP_PARENT_BINDING_ID=app-tools-v1`（`−omit_tools_from`、`+CODEX_APP_TOOLS_CALLER_HOST_ID`）+ 三端同哈希 `server.mjs`（`05b114c1…`，`−desktop-review`、重做 `hatch-pet`、`plan 0.44.1`、`visualize 1.0.132`）；`cua_node`（`130` 变）三端收敛（`@oai/cua 0.2.9`/`@oai/cua-repl 0.1.8`/`@oai/sky 0.8.5`、`tab-cleanup-orbit.md`） |
| [26.1209.21633](2026-12-11_26.1209.21633.md) | `mac` | 2026-12-11 | 官方 macOS `arm64` `.zip` 静态差分（`26.1209.21055` / `38415` → `26.1209.21633` / `38623`，Ed25519 验签通过，`+9,823,780` B / `+1.45%`，`38623-38415` 增量包 `10.3` MB ≈ `1.5%`）：闭合 macOS / Linux 版本号分叉（macOS `21633` ↔ Linux `21633` `webview.asar` 交集 `14,905` 中 `14,903` 逐字节一致；Linux APT `InRelease`/`Packages` 证实仍停留 `26.1209.21633`）；`plugin-signatures/openai-bundled/` 整树回归（`+37/−0` 文件，反转 `21055` 移除并与 Linux 对齐）；`webview.asar`（`−13,895` B、`+324/−324` 哈希改名、`3` HTML 变更）更新主 chunk `448563.6b69e23036 → 448563.36528c8104`（`+1,768` B，SHA-256 `88eb8356…`，kebab `+local-computer-disabled`/`+location-unavailable`，persist `−persistent-mode-tip-seen-v1` 双端全等，其余 `7` 类集合全等）；`app.asar` 等尺寸（`27,274,793` B，仅 `package.json` 两键，header SHA-256 `25ad0995…` 吻合 `ElectronAsarIntegrity`，主 bundle `916` 不变）；MCP（`server.mjs` `05b114c1…` 与 `5` `.mcp.json`）、Codex CLI（`0.177.0-alpha.2.1`，`CodexCLI.app` 零变更）、Chromium（`159.0.8154.59`）与 `cua_node` 版本不变；`ChatGPT.app` `3,214 → 3,251`（`+37/−0`，`123` 变含 `121` 件等尺寸批量重签 `2026-12-11 01:11–01:14 UTC`） |
| [26.1209.21055](2026-12-11_26.1209.21055.md) / `26.1209.21633`（`ubuntu`） | `mac`、`ubuntu` | 2026-12-11 | 官方 macOS `arm64` `.zip`（Ed25519 验签通过，`+12.7` MB、`182.0` MB 增量包）与 Linux `amd64` `.deb`（`gpgv` 验签 `InRelease` → `Packages`，`+23.3` MB）静态差分（`26.1204.51411` / `36969` → macOS `26.1209.21055` & Linux `26.1209.21633` / `38415`，双端版本号首次分叉但同源构建）：Chromium 跨大版本 `158.0.8127.108 → 159.0.8154.59`（`SCMRevision` `8127@{#2964} → 8154@{#2443}`；macOS `Codex Framework` `+280/−282` 移除 `2` 份 `PrivacySandboxAttestationsPreloaded`，主二进制 `+398` KB；Linux `71` 文件全壳重编含 `ChatGPT` `+2.32` MB + `55` 个 `locales/*.pak` + `2` 份 Blink 校验 `.txt`）；Codex CLI `0.176.0-alpha.10 → 0.177.0-alpha.2.1`（macOS `+2.4%` + `25` 件 voice/GStreamer dylib 重编 + `rg` 等尺寸字节变化；Linux `+2.25%`，`rg` 不变）；`app.asar` `+11` 文件（`+3.2%`/`+3.1%`，`forge:make` → `node ./scripts/package.mjs --make`，`codex_desktop:*` IPC 减半 `32 → 18` `−15/+1` `+connect-browser-page`，新增 `document-search-worker.js` `65.2` KB［懒加载 `webpack 285` 不在包内］，`294`/`404` → `120`/`351`/`573`/`586`/`868`/`869`/`691`，`916` `+9.6` KB 与 `app-data.js` 双端同哈希）；`webview.asar` 全量重建 `+35.7` MB（`+161` 文件，`±8.6k/±8.7k` 变更，macOS↔Linux `14,591/14,594` 同字节，`448563` `+2.5%`，`buildCommitSha` 首次分平台 `50feb2af…`/`69b50380…`，三 HTML 显式放行 Sentinel CSP 并增 `7` 个 token 面，`−codex-app-octane-shell` → 数值门控 `53 → 54` + `data-octane-*`，`617` 文件 `orbit-character`，`14` 件 `.NET WASM` 重建，slug `57 → 55`，`+app-server-window-port` `3 → 4`）；`codex_app` `.mcp.json` 首次变更（`−omit_tools_from`、`+CODEX_APP_TOOLS_CALLER_HOST_ID`）且 `server.mjs` `+12.3` KB（扩张 `heartbeat` + `cron` 自动化，`6` 个 thread 工具字面量退场而 `.mcp.json` 仍列 `8` 工具，工具集净增减静态未定论待 `tools/list`）；`−desktop-review`、`hatch-pet` 重做（`+19/−9`）、`@oai/sky 0.8.5`、`plan 0.44.1`、`visualize 1.0.132`；`plugin-signatures` 平台分歧（macOS 整树移除 `−37` vs. Linux 保留重签 `13`）；macOS `3,244 → 3,214`（`+299/−329`，`245` 变）/ Linux `2,832 → 2,843`（`+21/−10`，`171` 变；Windows Store 指针切 `26.1209.2095.0`/`21055`，CDN MSIX 404） |
| [26.1204.51411](2026-12-09_26.1204.51411.md) | `mac`、`ubuntu` | 2026-12-09 | 官方 macOS `arm64` `.zip`（Ed25519 验签通过，`+16.6` MB、`123.6` MB 增量包）与 Linux `amd64` `.deb`（`gpgv` 验签 `InRelease` → `Packages`，`+16.7` MB）静态差分（`26.1201.41126` / `33981` → `26.1204.51411` / `36969`）：Codex 引擎跳过 `0.175` 跨整版 `0.174.0-alpha.17 → 0.176.0-alpha.10`（macOS `+0.4%` + `24` 件 voice/GStreamer dylib 重编，Linux `+0.6%`）；Chromium 停留在 `158.0.8127.108` 同版重编（macOS 主 `Codex Framework` `+16,672` B `89%` 字节差异，Linux 仅 `ChatGPT` `−4,096` B，`.pak`/快照零变化）；`webview.asar` 全量重建并增肥 `+28.48` MB（`+263` 文件，macOS↔Linux `14,742/14,744` 同字节，主 chunk `710843 → 952782` `−0.4%`，`buildCommitSha` `23b4f696… → 74449641…`，42 语言听写 `.dict` + `en_US.trie.gz`、`13` 商务升级 `.glb` 3D 模型、`graphics-prewarmer.html`、`1.65` MB 根级 CSS、`agent-live.mp4`、`trusted-access` AWS PDF，模型 slug `68 → 57` 裁撤 `11` 个 `-priority`/`-ultrafast`/`-wm`，门控 `+codex-app-octane-shell` `52 → 53` + `data-octane-*`，`chatgpt-meetings`）；`app.asar` `+5` 文件（双端同差量 `−318,296` B，新增 `app-data.js` 宿主 + 新分包 `294`/`584`/`95`，`early-bootstrap-916` `+81.5` KB 仍双端同哈希，IPC `30 → 32` `+connect-app-data-worker`/`+record-meeting-click`，Linux `browser-use-peer-authorization.node` 不变）；MCP 工具面零增减（`codex_app` `server.mjs` `+14` B 新增首句 `"Schedule reminders and automations."`，引擎内置工具/`9` 个协议日期全等）；`9` 个 App 线插件统一升至 `26.1204.51411`（`visualize` `1.0.131`，`.bundle-id` 轮换）；`cua_node` 三线回升（`@oai/cua 0.2.9`/`@oai/cua-repl 0.1.8`/`@oai/sky 0.8.3`，`tinysky_alt`，`tab-cleanup-cloud.md → tab-cleanup-orbit.md`）；macOS `3,243 → 3,244`（`+2/−1`，`308` 变）/ Linux `2,831 → 2,832`（`+2/−1`，`123` 变，`resources/` `122`；Windows 仍停留 `26.1201.5006.0`） |
| [26.1201.5006.0](2026-12-05_26.1201.5006.0.md) | `win` | 2026-12-05 | 官方 Windows `x64` MSIX 静态差分（`26.1123.13983.0 → 26.1201.5006.0`，内部映射 `26.1123.101703` / `33106` → `26.1201.41126` / `33981`，整包 `−8,011,321` B / 解包 `−25,562,358` B，全 MSIX `2,917 → 2,920`，`+6 / −3 / 260` 变）：`5` 件 Codex PE 引擎跨整版真重编 `0.173.0-alpha.4.1 → 0.174.0-alpha.17`（合计 `−26.65` MB：`codex.exe` `−4.45%`、`sandbox-setup` `−25.5%`；`rg.exe` 纯重签）；Chromium `158.0.8127.89 → .108` 壳重编（`14` 件壳族 PE 含 `ChatGPT.exe` `−460` KB 整体重编及双 `.rsrc` SHA-256 实算闭合、`chrome.dll` `+2.21` MB、`53` 个 `locales/*.pak`、`resources.pak` 与 V8 快照；`4` 件辅助 PE 与 `node.exe` 纯重签，`AppxSignature.p7x` `CA G 027 → G 028`）；`webview.asar` 全量重建（`−2.36` MB，主 chunk `400187 → 710843.f4148803f3` `−14.7%` 与 macOS 同哈希，`581` 仿真 JSON → `.codex-gzip`，退场 `gpt-6-instant`，三端对照闭合：Win↔macOS `14,496/14,497`、Win↔Linux `14,479/14,481`）；`app.asar` `+12` 文件（`+5.34%`，`runtime-probe-worker` `6` B 模块号变体、`windows-appshot-worker` 三端同哈希、`app-server-host` 分包 `3 → 4`、Windows 变体 `916` `+38.6` KB、移除 `config/mcpServer/reload`、`65` 语种）；MCP 工具面首次净增 `+set_thread_speed`（`codex-app-tools/server.mjs` 三端同哈希，`codex.exe` 零命中，不含 `CODEX_MCP_PARENT_BINDING_ID`；新增 `desktop-review` 技能）；`computer-use-app-icons.node`（`+8,192` B）为 Windows `native/` 唯一真重编；`cua_node`（`108` 变）三端对齐 `@oai/cua 0.2.8`/`@oai/cua-repl 0.1.7`/`@oai/sky 0.8.1`；Windows 无 `browser-use-peer-authorization.node` |
| [26.1201.41126](2026-12-05_26.1201.41126.md) | `mac`、`ubuntu` | 2026-12-05 | 官方 macOS `arm64` `.zip`（Ed25519 验签通过，`−5.7` MB、`169.6` MB 增量包）与 Linux `amd64` `.deb`（`gpgv` 验签 `InRelease` → `Packages`，`−6.3` MB）静态差分（`26.1123.101703` / `33106` → `26.1201.41126` / `33981`）：Codex 引擎跨整版 `0.173.0-alpha.4.1 → 0.174.0-alpha.17`（macOS `−3.8%` + voice/GStreamer 全量重编，Linux `−3.5%`、`code-mode-host` `−5.5%`）；Chromium `158.0.8127.89 → .108` 真实重编（macOS `Codex Framework` `83` 文件重编，Linux `ChatGPT` 主二进制 + `65` `locales/*.pak`）；`webview.asar` 全量重建（macOS↔Linux `14,479/14,481` 同字节，主 chunk `400187 → 710843` `−14.7%`，`581` 仿真 JSON → `.codex-gzip`，异步 CSS 改内容哈希命名，退场 `gpt-6-instant`、主 chunk 收敛 `gpt-5.6-luna-wm`/`gpt-reserve`，`buildCommitSha` `36522b12… → 23b4f696…`）；`app.asar` `+12` 文件（新增 `runtime-probe-worker`/`windows-appshot-worker`、`app-server-host` 分包 `2 → 3`、`early-bootstrap-916` `+43.1` KB 仍双端同哈希、移除 `config/mcpServer/reload`、`65` 语种更新）；MCP 工具面首次净增 `+set_thread_speed`（`codex-app-tools` + `CODEX_MCP_PARENT_BINDING_ID=app-tools-v1`，新增 `desktop-review` 技能，`computer-use` 插件首次滚至 `1.0.1002118`）；Linux 专属新增 `native/browser-use-peer-authorization.node`；macOS `268` 变 / Linux `171` 变（`resources/` `107`） |
| [26.1123.101703](2026-12-03_26.1123.101703.md) | `mac`、`ubuntu` | 2026-12-03 | 官方 macOS `arm64` `.zip`（Ed25519 验签通过，`−2,226` B、`2.88` MB 增量包）与 Linux `amd64` `.deb`（`gpgv` 验签 `InRelease` → `Packages`，`−7,496` B）静态差分（`26.1123.92249` / `32874` → `26.1123.101703` / `33106`）：渲染端 `webview.asar`（macOS `−1,103` B / Linux `−1,107` B，`12` 改名分块 + `index.html`）为唯一功能变化面（`796764` 非折叠按日期分组标题、`391101`/`643123` 取消 `hide_scheduled` 对 `automation_id` 过滤、`300246` `isActiveSidebar`、`436206` personal-dot 准备步重构、`400187` `buildCommitSha` `e937634f… → 36522b12…`），三端 `webview.asar` 逐文件对照证实 Win `13983.0` 与 macOS `101703` `14,517/14,517` 逐字节相同且精确定位 macOS/Linux `400187` 恒差 `4` B 为 `,U:o`，主进程（`app.asar` `+1` B，`early-bootstrap-916` `8cf69aec…` 两版双平台同哈希）、`65` 语种、MCP 工具面（`computer-use` 维持 `1.0.1002056`）、Codex 引擎（`0.173.0-alpha.4.1`）与 Chromium（`158.0.8127.89`）字节零变化；macOS `132` 变 / Linux `21` 变（`cua_node` 原生件字节不变，双端零增删） |
| [26.1123.13983.0](2026-12-03_26.1123.13983.0.md) | `win` | 2026-12-03 | 官方 Windows `x64` MSIX 静态差分（`26.1123.12889.0 → 26.1123.13983.0`，内部映射 `26.1123.92249` / `32874` → `26.1123.101703` / `33106`，整包 `−9,171` B / 解包 `−1,105` B，`122` 变更 / `0` 新增 / `0` 移除）：渲染端 `webview.asar`（`−1,103` B，`13` 改名分块 + `2` HTML 指针）为唯一功能变化面（`796764` 非折叠按日期分组标题、`391101`/`643123` 取消 `hide_scheduled` 对 `automation_id` 过滤、`300246` `isActiveSidebar`、`436206` personal-dot 准备步重构、`400187` `48` B `buildCommitSha` 轮换、`357055` 收敛至 `d4b69459eb`），主进程 `.vite/build`、`65` 语种与 MCP 工具面逐字节零变化（`app.asar` `+1` B），Codex PE 引擎（`0.173.0-alpha.4.1`）与 `17` 个 Chromium PE（`158.0.8127.89`）纯重签（`AppxSignature.p7x` `CA G 026 → G 027`、`ChatGPT.exe` 双 `.rsrc` SHA-256 吻合），`cua_node` `53` 项变更源于 `pnpm` 重装（`@oai/*` 版本不变） |
| [26.1123.12889.0](2026-12-03_26.1123.12889.0.md) | `win` | 2026-12-03 | 官方 Windows `x64` MSIX 静态差分（`26.1120.6357.0 → 26.1123.12889.0`，内部映射 `26.1120.50957` / `30866` → `26.1123.92249` / `32874`，整包 `−34.2` MB / 解包净减 `99.6` MB）：`14,534` 渲染端文件迁入 `webview.asar`（`374.8` MB，与 macOS `92249` `14,532/14,534` 逐字节同源；`app.asar` `−93.7%`；`ChatGPT.exe` `.rsrc` 双条目完整性校验）、PE 引擎族 `0.171.0-alpha.13.2 → 0.173.0-alpha.4.1`（`5` 件瘦身 `−39.5` MB，辅助执行器/沙箱裁除 `starlark-0.14.2` 与 `regex`/`aho-corasick`）、`cua_node` 清除 `−57.4` MB 重复 `codex-computer-use-swift.exe` 与 VC++ 运行库、一步合并 `50957 → 91003 → 92249` 语义（`dot_cua_confirmation_policy`/`append_dot_policy`、`/dots` `message_id`、`codex_desktop_idle_updates_default_on`、`client-session-*`、`gpt-instant-fallback`，MCP 工具面零增减）、`windows-account.node` 新增 `COMCTL32.dll` `410/412/413` `observeWallpaperChanges`、`chrome.dll` 含 ANGLE 补丁重编（`.text` `+512` B，`158.0.8127.89`，其余 `16` 个 Chromium PE/`rg.exe`/`node.exe` 纯重签），全 MSIX `2,908 → 2,917`（`+72 / −63 / 204` 变） |
| [26.1123.92249](2026-12-02_26.1123.92249.md) | `mac`、`ubuntu` | 2026-12-02 | 官方 macOS `arm64` `.zip`（Ed25519 验签通过）与 Linux `amd64` `.deb`（`92249` `gpgv` 验签、`91003` 池回补）静态差分（`26.1123.91003` / `32706` → `26.1123.92249` / `32874`，macOS 增量包 `5.3` MB）：主 bundle `early-bootstrap-916`（`+254` B，两版双平台逐字节同哈希）新增 Statsig 动态配置 `dot_cua_confirmation_policy.text` 配套 `cua_node` `append_dot_policy`（豁免 `gpt-next`、扩展 `aeon` SKU；`@oai/cua` `0.2.8 → 0.2.9`、`@oai/cua-repl` `0.1.6 → 0.1.8`），入口 `early-bootstrap.js`（`+462` B）与 `3` 个 Worker（各 `+81` B）新增 `/dots` 可选 `message_id` Zod Schema，`browser-service.mjs` 移除 `codex/desktopIabPreview`，Codex 引擎（`0.173.0-alpha.4.1`）与 Chromium（`158.0.8127.89`）字节零变化，渲染端与 MCP 工具面零语义变化，macOS `139` 变 / Linux `28` 变（双端零增删） |
| [26.1123.91003](2026-12-02_26.1123.91003.md) | `mac` | 2026-12-02 | 官方 macOS `arm64` `.zip` 静态差分（`26.1120.50957` / `30866` → `26.1123.91003` / `32706`，Ed25519 验签通过）：渲染端 `14,532` 文件拆入新 `webview.asar`（`374.5` MB，`app.asar` `−93.7%` 至 `25.4` MB，双条目 `ElectronAsarIntegrity`）、Codex 引擎 `0.171.0-alpha.13.2 → 0.173.0-alpha.4.1`（`−8.4` MB，Chromium `158.0.8127.89` 零升级）、主 bundle `916` `+29.4` KB（`+codex_desktop_idle_updates_default_on` / `−codex-app-server-custom-sections`、`client-session` 族、`app-update-observed`）、`app-server-host.js` `−219.2` KB、渲染端主 chunk `+14.9%`、模型 slug `68 → 69`（`+gpt-instant-fallback`）、MCP 工具面零增减、bundle `3,228 → 3,240`（`241` 变 / `+72` / `−60`） |
| [26.1111.2228.0](2026-11-14_26.1111.2228.0.md) | `win` | 2026-11-14 | 官方 MSIX 静态差分（`26.1106.6628.0 → 26.1111.2228.0`，内部映射 `26.1106.51428 → 26.1111.21308`）：`AppxManifest` `StartupTask` 默认值 `true → false`、Codex PE + WSL ELF `0.169.0-alpha.11.1`、Chromium `157.0.8103.78` + `shared-texture.node`、MCP Apps Web Worker/WebSocket 预加载层、`cua_node` `window3` API、95 个 MCP 工具名无增减及 `+6` 项 gate |
| [26.1111.21308](2026-11-13_26.1111.21308.md) | `mac`、`ubuntu` | 2026-11-13 | Codex 引擎跨两代升至 `0.169.0-alpha.11.1`（`-26.3` MB、`mcp_lazy_stdio_startup`）、Chromium `157.0.8103.78`、MCP Apps Web Worker 沙箱与 `application-websocket-preload.js`、Claude Code/Cursor 技能导入、云端预览、Worktree 扩展及 `cua_node` `window3` API |
| [26.1106.51428](2026-11-11_26.1106.51428.md) | `mac`、`ubuntu` | 2026-11-11 | Codex 引擎升至 `0.167.0-alpha.4.1`、多账号管理与无缝切换屏、云端 SSH Portal 状态机、`automation_update` 处理器、Code Review PR 持久化、Pages 协作文档与图片文字编辑 |
| [26.1106.6628.0](2026-11-11_26.1106.6628.0.md) | `win` | 2026-11-11 | `TODO`（`win`）— _详细技术差分待补充_ |
| [26.1103.7773.0](2026-11-10_26.1103.7773.0.md) | `win` | 2026-11-10 | `TODO`（`win`）— _详细技术差分待补充_ |
| [26.1103.60933](2026-11-09_26.1103.60933.md) | `mac`、`ubuntu` | 2026-11-09 | 渲染端账号状态世代并发守卫、网络恢复 IPC、输入框企业策略禁用态、页面/工件批注模块及 `delete_thread` 审批配置 |
| [26.1103.41825](2026-11-07_26.1103.41825.md) | `mac` | 2026-11-07 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.1103.4239.0](2026-11-07_26.1103.4239.0.md) | `win` | 2026-11-07 | `TODO`（`win`）— _详细技术差分待补充_ |
| [26.1103.32239](2026-11-06_26.1103.32239.md) | `mac`、`ubuntu` | 2026-11-06 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.1103.3517.0](2026-11-06_26.1103.3517.0.md) | `win` | 2026-11-06 | `TODO`（`win`）— _详细技术差分待补充_ |
| [26.1103.31037](2026-11-05_26.1103.31037.md) | `mac`、`ubuntu` | 2026-11-05 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.1029.70936](2026-11-04_26.1029.70936.md) | `mac` | 2026-11-04 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.1029.7803.0](2026-11-04_26.1029.7803.0.md) | `win` | 2026-11-04 | `TODO`（`win`）— _详细技术差分待补充_ |
| [26.1029.61003](2026-11-03_26.1029.61003.md) | `mac`、`ubuntu` | 2026-11-03 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.1027.6604.0](2026-11-03_26.1027.6604.0.md) | `win` | 2026-11-03 | `TODO`（`win`）— _详细技术差分待补充_ |
| [26.1027.61615](2026-11-02_26.1027.61615.md) | `mac` | 2026-11-02 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.1027.51404](2026-10-31_26.1027.51404.md) | `mac`、`ubuntu` | 2026-10-31 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.1027.3384.0](2026-10-30_26.1027.3384.0.md) | `win` | 2026-10-30 | `TODO`（`win`）— _详细技术差分待补充_ |
| [26.1027.30824](2026-10-29_26.1027.30824.md) | `mac`、`ubuntu` | 2026-10-29 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.1023.6621.0](2026-10-29_26.1023.6621.0.md) | `win` | 2026-10-29 | `TODO`（`win`）— _详细技术差分待补充_ |
| [26.1023.51421](2026-10-28_26.1023.51421.md) | `mac`、`ubuntu` | 2026-10-28 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.1023.50603](2026-10-27_26.1023.50603.md) | `mac`、`ubuntu` | 2026-10-27 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.1023.6123.0](2026-10-27_26.1023.6123.0.md) | `win` | 2026-10-27 | `TODO`（`win`）— _详细技术差分待补充_ |
| [26.1021.31345](2026-10-24_26.1021.31345.md) | `mac` | 2026-10-24 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.1021.3705.0](2026-10-24_26.1021.3705.0.md) | `win` | 2026-10-24 | `TODO`（`win`）— _详细技术差分待补充_ |
| [26.1021.2667.0](2026-10-24_26.1021.2667.0.md) | `win` | 2026-10-24 | `TODO`（`win`）— _详细技术差分待补充_ |
| [26.1016.8622.0](2026-10-24_26.1016.8622.0.md) | `win` | 2026-10-24 | `TODO`（`win`）— _详细技术差分待补充_ |
| [26.1013.4894.0](2026-10-24_26.1013.4894.0.md) | `win` | 2026-10-24 | `TODO`（`win`）— _详细技术差分待补充_ |
| [26.1021.22027](2026-10-23_26.1021.22027.md) | `mac`、`ubuntu` | 2026-10-23 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.1016.62342](2026-10-22_26.1016.62342.md) | `mac` | 2026-10-22 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.1016.61520](2026-10-22_26.1016.61520.md) | `mac`、`ubuntu` | 2026-10-22 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.1016.51333](2026-10-21_26.1016.51333.md) | `mac`、`ubuntu` | 2026-10-21 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.1013.40934](2026-10-16_26.1013.40934.md) | `mac`、`ubuntu` | 2026-10-16 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.1013.31256](2026-10-15_26.1013.31256.md) | `mac`、`ubuntu` | 2026-10-15 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.1007.71326](2026-10-14_26.1007.71326.md) | `mac`、`ubuntu` | 2026-10-14 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.1007.41230](2026-10-13_26.1007.41230.md) | `mac` | 2026-10-13 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.1007.30912](2026-10-10_26.1007.30912.md) | `mac` | 2026-10-10 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.1007.21159](2026-10-08_26.1007.21159.md) | `mac` | 2026-10-08 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.1002.52244](2026-10-07_26.1002.52244.md) | `mac`、`ubuntu` | 2026-10-07 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.1002.51308](2026-10-06_26.1002.51308.md) | `mac`、`ubuntu` | 2026-10-06 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.930.61225](2026-10-06_26.930.61225.md) | `mac`、`ubuntu` | 2026-10-06 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.930.51102](2026-10-04_26.930.51102.md) | `mac`、`ubuntu` | 2026-10-04 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.930.41038](2026-10-03_26.930.41038.md) | `mac`、`ubuntu` | 2026-10-03 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.930.31730](2026-10-03_26.930.31730.md) | `mac`、`ubuntu` | 2026-10-03 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.930.31428](2026-10-03_26.930.31428.md) | `mac`、`ubuntu` | 2026-10-03 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.930.21537](2026-10-02_26.930.21537.md) | `mac`、`ubuntu` | 2026-10-02 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.928.40906](2026-10-01_26.928.40906.md) | `mac`、`ubuntu` | 2026-10-01 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.928.31416](2026-09-30_26.928.31416.md) | `mac`、`ubuntu` | 2026-09-30 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.928.21956](2026-09-30_26.928.21956.md) | `mac`、`ubuntu` | 2026-09-30 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.928.20755](2026-09-29_26.928.20755.md) | `mac`、`ubuntu` | 2026-09-29 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.924.51851](2026-09-29_26.924.51851.md) | `mac`、`ubuntu` | 2026-09-29 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.924.22138](2026-09-26_26.924.22138.md) | `mac`、`ubuntu` | 2026-09-26 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.924.20706](2026-09-25_26.924.20706.md) | `mac`、`ubuntu` | 2026-09-25 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.917.71314](2026-09-23_26.917.71314.md) | `mac`、`ubuntu` | 2026-09-23 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.917.62051](2026-09-23_26.917.62051.md) | `mac`、`ubuntu` | 2026-09-23 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.917.61114](2026-09-22_26.917.61114.md) | `mac`、`ubuntu` | 2026-09-22 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.917.51856](2026-09-22_26.917.51856.md) | `mac`、`ubuntu` | 2026-09-22 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.915.31945](2026-09-18_26.915.31945.md) | `mac`、`ubuntu` | 2026-09-18 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.915.31029](2026-09-17_26.915.31029.md) | `mac`、`ubuntu` | 2026-09-17 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.911.61220](2026-09-16_26.911.61220.md) | `mac`、`ubuntu` | 2026-09-16 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.908.70816](2026-09-14_26.908.70816.md) | `mac`、`ubuntu` | 2026-09-14 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.908.61612](2026-09-14_26.908.61612.md) | `mac`、`ubuntu` | 2026-09-14 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.908.40834](2026-09-11_26.908.40834.md) | `mac`、`ubuntu` | 2026-09-11 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.908.40401](2026-09-11_26.908.40401.md) | `mac`、`ubuntu` | 2026-09-11 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.908.31748](2026-09-11_26.908.31748.md) | `mac`、`ubuntu` | 2026-09-11 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.908.31457](2026-09-11_26.908.31457.md) | `mac` | 2026-09-11 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.903.71938](2026-09-10_26.903.71938.md) | `mac`、`ubuntu` | 2026-09-10 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.903.61454](2026-09-09_26.903.61454.md) | `mac`、`ubuntu` | 2026-09-09 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.901.51231](2026-09-05_26.901.51231.md) | `mac`、`ubuntu` | 2026-09-05 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.901.41600](2026-09-05_26.901.41600.md) | `mac`、`ubuntu` | 2026-09-05 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.901.41123](2026-09-04_26.901.41123.md) | `mac`、`ubuntu` | 2026-09-04 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.901.31953](2026-09-04_26.901.31953.md) | `mac`、`ubuntu` | 2026-09-04 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.901.22334](2026-09-03_26.901.22334.md) | `mac` | 2026-09-03 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.901.20858](2026-09-02_26.901.20858.md) | `mac`、`ubuntu` | 2026-09-02 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.831.21537](2026-09-02_26.831.21537.md) | `mac`、`ubuntu` | 2026-09-02 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.831.20005](2026-09-01_26.831.20005.md) | `mac`、`ubuntu` | 2026-09-01 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.831.11858](2026-09-01_26.831.11858.md) | `mac` | 2026-09-01 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.825.51511](2026-08-30_26.825.51511.md) | `mac`、`ubuntu` | 2026-08-30 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.825.41651](2026-08-29_26.825.41651.md) | `mac`、`ubuntu` | 2026-08-29 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.825.32147](2026-08-28_26.825.32147.md) | `mac`、`ubuntu` | 2026-08-28 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.825.31414](2026-08-27_26.825.31414.md) | `mac`、`ubuntu` | 2026-08-27 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.820.80927](2026-08-27_26.820.80927.md) | `mac`、`ubuntu` | 2026-08-27 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.820.71523](2026-08-27_26.820.71523.md) | `mac`、`ubuntu` | 2026-08-27 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.820.60940](2026-08-25_26.820.60940.md) | `mac`、`ubuntu` | 2026-08-25 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.818.61809](2026-08-24_26.818.61809.md) | `mac`、`ubuntu` | 2026-08-24 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.818.41705](2026-08-22_26.818.41705.md) | `mac`、`ubuntu` | 2026-08-22 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.818.41509](2026-08-21_26.818.41509.md) | `mac`、`ubuntu` | 2026-08-21 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.818.32112](2026-08-21_26.818.32112.md) | `mac` | 2026-08-21 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.818.31338](2026-08-20_26.818.31338.md) | `mac`、`ubuntu` | 2026-08-20 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.818.22352](2026-08-20_26.818.22352.md) | `mac`、`ubuntu` | 2026-08-20 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.818.21641](2026-08-20_26.818.21641.md) | `mac`、`ubuntu` | 2026-08-20 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.814.41957](2026-08-18_26.814.41957.md) | `mac`、`ubuntu` | 2026-08-18 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.814.41407](2026-08-18_26.814.41407.md) | `mac`、`ubuntu` | 2026-08-18 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.810.52044](2026-08-15_26.810.52044.md) | `mac`、`ubuntu` | 2026-08-15 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.810.50856](2026-08-14_26.810.50856.md) | `mac`、`ubuntu` | 2026-08-14 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.810.41047](2026-08-13_26.810.41047.md) | `mac`、`ubuntu` | 2026-08-13 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.803.81509](2026-08-11_26.803.81509.md) | `mac`、`ubuntu` | 2026-08-11 | `TODO`（`mac`、`ubuntu`）— _详细技术差分待补充_ |
| [26.803.61601](2026-08-10_26.803.61601.md) | `mac` | 2026-08-10 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.803.41515](2026-08-07_26.803.41515.md) | `mac` | 2026-08-07 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.730.61639](2026-08-05_26.730.61639.md) | `mac` | 2026-08-05 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.730.61309](2026-08-05_26.730.61309.md) | `mac` | 2026-08-05 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.727.51351](2026-08-01_26.727.51351.md) | `mac` | 2026-08-01 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.727.40816](2026-07-30_26.727.40816.md) | `mac` | 2026-07-30 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.721.81911](2026-07-29_26.721.81911.md) | `mac` | 2026-07-29 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.721.41059](2026-07-24_26.721.41059.md) | `mac` | 2026-07-24 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.721.31836](2026-07-24_26.721.31836.md) | `mac` | 2026-07-24 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.721.30844](2026-07-23_26.721.30844.md) | `mac` | 2026-07-23 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.715.72359](2026-07-22_26.715.72359.md) | `mac` | 2026-07-22 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.715.72028](2026-07-22_26.715.72028.md) | `mac` | 2026-07-22 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.715.71837](2026-07-22_26.715.71837.md) | `mac` | 2026-07-22 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.715.70719](2026-07-21_26.715.70719.md) | `mac` | 2026-07-21 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.715.61943](2026-07-21_26.715.61943.md) | `mac` | 2026-07-21 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.715.52143](2026-07-20_26.715.52143.md) | `mac` | 2026-07-20 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.715.31925](2026-07-18_26.715.31925.md) | `mac` | 2026-07-18 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.715.31251](2026-07-17_26.715.31251.md) | `mac` | 2026-07-17 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.715.21425](2026-07-17_26.715.21425.md) | `mac` | 2026-07-17 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.715.21316](2026-07-17_26.715.21316.md) | `mac` | 2026-07-17 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.707.91948](2026-07-16_26.707.91948.md) | `mac` | 2026-07-16 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.707.72221](2026-07-14_26.707.72221.md) | `mac` | 2026-07-14 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.707.71524](2026-07-14_26.707.71524.md) | `mac` | 2026-07-14 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.707.62119](2026-07-13_26.707.62119.md) | `mac` | 2026-07-13 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.707.61608](2026-07-13_26.707.61608.md) | `mac` | 2026-07-13 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.707.51957](2026-07-12_26.707.51957.md) | `mac` | 2026-07-12 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.623.141536](2026-07-07_26.623.141536.md) | `mac` | 2026-07-07 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.623.101652](2026-07-03_26.623.101652.md) | `mac` | 2026-07-03 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.623.81905](2026-07-01_26.623.81905.md) | `mac` | 2026-07-01 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.623.70822](2026-06-29_26.623.70822.md) | `mac` | 2026-06-29 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.623.61825](2026-06-29_26.623.61825.md) | `mac` | 2026-06-29 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.623.42026](2026-06-27_26.623.42026.md) | `mac` | 2026-06-27 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.623.41415](2026-06-27_26.623.41415.md) | `mac` | 2026-06-27 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.623.31921](2026-06-26_26.623.31921.md) | `mac` | 2026-06-26 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.623.31443](2026-06-26_26.623.31443.md) | `mac` | 2026-06-26 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.623.30605](2026-06-25_26.623.30605.md) | `mac` | 2026-06-25 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.616.81150](2026-06-24_26.616.81150.md) | `mac` | 2026-06-24 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.616.71553](2026-06-23_26.616.71553.md) | `mac` | 2026-06-23 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.616.51431](2026-06-21_26.616.51431.md) | `mac` | 2026-06-21 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.616.41845](2026-06-20_26.616.41845.md) | `mac` | 2026-06-20 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.616.32156](2026-06-19_26.616.32156.md) | `mac` | 2026-06-19 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.616.31447](2026-06-18_26.616.31447.md) | `mac` | 2026-06-18 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.616.30709](2026-06-18_26.616.30709.md) | `mac` | 2026-06-18 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.611.62324](2026-06-17_26.611.62324.md) | `mac` | 2026-06-17 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.611.61753](2026-06-17_26.611.61753.md) | `mac` | 2026-06-17 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.611.61049](2026-06-16_26.611.61049.md) | `mac` | 2026-06-16 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.609.71450](2026-06-16_26.609.71450.md) | `mac` | 2026-06-16 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.609.41114](2026-06-15_26.609.41114.md) | `mac` | 2026-06-15 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.609.30741](2026-06-11_26.609.30741.md) | `mac` | 2026-06-11 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.608.12217](2026-06-09_26.608.12217.md) | `mac` | 2026-06-09 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.602.71036](2026-06-09_26.602.71036.md) | `mac` | 2026-06-09 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.602.40724](2026-06-05_26.602.40724.md) | `mac` | 2026-06-05 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.602.30954](2026-06-04_26.602.30954.md) | `mac` | 2026-06-04 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.601.21317](2026-06-02_26.601.21317.md) | `mac` | 2026-06-02 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.601.20914](2026-06-02_26.601.20914.md) | `mac` | 2026-06-02 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.527.60818](2026-06-01_26.527.60818.md) | `mac` | 2026-06-01 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.527.31326](2026-05-29_26.527.31326.md) | `mac` | 2026-05-29 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.527.30818](2026-05-29_26.527.30818.md) | `mac` | 2026-05-29 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.519.41501](2026-05-23_26.519.41501.md) | `mac` | 2026-05-23 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.519.31651](2026-05-22_26.519.31651.md) | `mac` | 2026-05-22 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.519.22136](2026-05-21_26.519.22136.md) | `mac` | 2026-05-21 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.513.31313](2026-05-16_26.513.31313.md) | `mac` | 2026-05-16 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.513.20950](2026-05-14_26.513.20950.md) | `mac` | 2026-05-14 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.506.31421](2026-05-08_26.506.31421.md) | `mac` | 2026-05-08 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.506.31004](2026-05-08_26.506.31004.md) | `mac` | 2026-05-08 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.506.21252](2026-05-07_26.506.21252.md) | `mac` | 2026-05-07 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.429.61741](2026-05-05_26.429.61741.md) | `mac` | 2026-05-05 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.429.30905](2026-05-01_26.429.30905.md) | `mac` | 2026-05-01 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.429.20946](2026-04-30_26.429.20946.md) | `mac` | 2026-04-30 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.422.71525](2026-04-29_26.422.71525.md) | `mac` | 2026-04-29 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.422.62136](2026-04-28_26.422.62136.md) | `mac` | 2026-04-28 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.422.30944](2026-04-24_26.422.30944.md) | `mac` | 2026-04-24 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.422.21637](2026-04-24_26.422.21637.md) | `mac` | 2026-04-24 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.422.21459](2026-04-23_26.422.21459.md) | `mac` | 2026-04-23 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.422.20832](2026-04-23_26.422.20832.md) | `mac` | 2026-04-23 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.417.41555](2026-04-20_26.417.41555.md) | `mac` | 2026-04-20 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.417.40842](2026-04-20_26.417.40842.md) | `mac` | 2026-04-20 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.415.40636](2026-04-18_26.415.40636.md) | `mac` | 2026-04-18 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.415.32059](2026-04-18_26.415.32059.md) | `mac` | 2026-04-18 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.415.30602](2026-04-17_26.415.30602.md) | `mac` | 2026-04-17 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.415.21839](2026-04-17_26.415.21839.md) | `mac` | 2026-04-17 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.415.20818](2026-04-16_26.415.20818.md) | `mac` | 2026-04-16 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.409.20454](2026-04-11_26.409.20454.md) | `mac` | 2026-04-11 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.406.40811](2026-04-10_26.406.40811.md) | `mac` | 2026-04-10 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.406.31014](2026-04-08_26.406.31014.md) | `mac` | 2026-04-08 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.325.31654](2026-03-28_26.325.31654.md) | `mac` | 2026-03-28 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.325.21211](2026-03-26_26.325.21211.md) | `mac` | 2026-03-26 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.324.21641](2026-03-26_26.324.21641.md) | `mac` | 2026-03-26 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.324.21329](2026-03-25_26.324.21329.md) | `mac` | 2026-03-25 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.323.20928](2026-03-24_26.323.20928.md) | `mac` | 2026-03-24 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.318.11754](2026-03-19_26.318.11754.md) | `mac` | 2026-03-19 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.317.21539](2026-03-19_26.317.21539.md) | `mac` | 2026-03-19 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.313.41514](2026-03-17_26.313.41514.md) | `mac` | 2026-03-17 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.313.41036](2026-03-16_26.313.41036.md) | `mac` | 2026-03-16 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.311.21342](2026-03-12_26.311.21342.md) | `mac` | 2026-03-12 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.309.31024](2026-03-12_26.309.31024.md) | `mac` | 2026-03-12 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.305.950](2026-03-05_26.305.950.md) | `mac` | 2026-03-05 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.303.1606](2026-03-04_26.303.1606.md) | `mac` | 2026-03-04 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.228.1430](2026-02-28_26.228.1430.md) | `mac` | 2026-02-28 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.227.1448](2026-02-28_26.227.1448.md) | `mac` | 2026-02-28 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.226.940](2026-02-26_26.226.940.md) | `mac` | 2026-02-26 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.224.1209](2026-02-24_26.224.1209.md) | `mac` | 2026-02-24 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.217.1959](2026-02-18_26.217.1959.md) | `mac` | 2026-02-18 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [26.212.1823](2026-02-13_26.212.1823.md) | `mac` | 2026-02-13 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [260212.1136](2026-02-12_260212.1136.md) | `mac` | 2026-02-12 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [260210.1703](2026-02-11_260210.1703.md) | `mac` | 2026-02-11 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [260208.1016](2026-02-08_260208.1016.md) | `mac` | 2026-02-08 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [260206.1448](2026-02-06_260206.1448.md) | `mac` | 2026-02-06 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [260206.1259](2026-02-06_260206.1259.md) | `mac` | 2026-02-06 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [260205.1301](2026-02-05_260205.1301.md) | `mac` | 2026-02-05 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [260205.0946](2026-02-05_260205.0946.md) | `mac` | 2026-02-05 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [260204.1342](2026-02-04_260204.1342.md) | `mac` | 2026-02-04 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [260203.1501](2026-02-03_260203.1501.md) | `mac` | 2026-02-03 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [260202.0859](2026-02-02_260202.0859.md) | `mac` | 2026-02-02 | `TODO`（`mac`）— _详细技术差分待补充_ |

## `1.x` 移动端与早期 macOS 系列索引（`ios` / `android` / `mac`，最新 → 最早）

| 版本 | 覆盖平台 | 发布日期 | 核心变更摘要 |
|---|---|---|---|
| [android-1.2026.342](2026-12-13_android-1.2026.342.md) | `android` | 2026-12-13（Play） | 归档 XAPK 静态差分（`1.2026.335` / `2633521` → `1.2026.342` / `2634224`，同为 `20` 个 APK 拆分，XAPK `+2.71` MB / `+1.8%`、`base` `−746` KB、`arm64_v8a` `+3.05` MB，全量 `10 → 11` DEX 类 `98,316 → 98,351`［`+643 / −608`］）：补齐广告个性化同意层（全套英文文案、`+4` 项 `ChatgptAds*` 事件、Bazaar 同意 Lottie、`ad_reveal_animation_enabled`/`personalization_enabled`）；整面移除多人协同编辑器（`98` 个 `collaborativeeditor` + `19` 个 `multiplayer` 类、`2` 个 Valdi 模块、原生符号、`101 → 2` 串）；`codexremote` 大瘦身（`53 → 5` 类、Slingshot `43 → 4` 串、`CodexRemoteWidgetActivity` 转 `<activity-alias>`，保留 `codex://threads/`、`38 ↔ 38` 桥接类、`codex_app` `15 ↔ 15` 与 MCP `2026-07-28`）；`119` 个 Valdi 模块全量重打包（`+7 / −2`，JS 混淆 + `.map` + `.valdi-sha256`，体积约减半，`codex_feature` 仍零命中），`libopenai_xplat_export.so` `+201.9` KB（`quickjs-2026-06-04-valdi-v4`、`Valdi::JavaScriptBytecodeCache`、CSS 动画/过渡引擎、现代 JS/选区 API），新增内嵌 `libconscrypt_jni.so`（`2.83` MB、`bundled_conscrypt_enabled`、MTC/ML-DSA/ML-KEM/X-Wing）与 `libopenai_system_properties.so`（`arm64` `.so` `11 → 13`，`META-INF` `137 ↔ 137` 零变化）；清单增 `VIBRATE`（`88 → 89`）、`DefaultAssistantHintActivity`/`AssistantUpdateReceiver`、`com.transsion.appmarket.data` 查询与 `/skills` + `/persimmon/reward` 深链（`212 → 214`）；合入 Passkeys、虚拟卡号钱包、Credits 购买流、助理代购、在线数据移除、Santa 语音、经 Dot 通话屏幕读取、Workbook（`"Never infer A1"`）、Topic、社区 pin/try、图片 Layers 编辑、Pages/Spaces 回收站、`67` 份 KMP 听写 `.cvr`（`42+` 语言）及 `+40` 项 `protobuf_analytics_events`（`791 → 831`；精确 `gpt-*` `9 ↔ 9`，宽口径 `59 → 57` 仅移除 `gpt-multiplayer`/`gpt-header`） |
| [android-1.2026.335](2026-12-05_android-1.2026.335.md) | `android` | 2026-12-05（Play） | 归档 XAPK 静态差分（`1.2026.328` / `2632815` → `1.2026.335` / `2633521`，split 由 `4` 扩为 `20` 个 APK，全量 `11 → 10` DEX 类 `99,337 → 98,316`）：整库裁除 `kotlin-reflect`（`Lkotlin/reflect/*` `1,379 → 0`，`base` `−35.7 KB`），升级 Compose `1.12.1 → 1.13.0` / `material3 1.5.0`（`+material3-ripple`）/ `emoji2 1.7.0` / `graphics-path 1.1.0` / `savedstate 1.5.0`；`minSdkVersion 32 → 29`（权限 `88 ↔ 88`、组件 `139 ↔ 139`、`<queries>` `+VIEW chatgpt`、深链 `+codex://threads/`）；Codex History 宿主桥进场（`14` 个 `codex_feature` + `3` 个 `codex.api` 类、`threadAccess`、Subagent 只读文案；`114` 个 `.valdimodule` 零命中，JS 包未随包）；MCP `2026-07-28` 与 `codex_app`（`27 ↔ 27`）零增减；`libopenai_xplat_export.so` `+66.0 KB`（Valdi DIL CSS 引擎）；`valdimodule` `113 → 114`（`+platform_native_ui`、`valdi_ui_theme` `3×`）；合入 Community 帖子/公共档案、Team Chat + 短信审批、工作区屏幕读取授权、SQLite `outboxRow` + `OutboxDrainWorker`、Fast mode、Dot 主题/云环境、用法洞察与 `+3` 项 `protobuf_analytics_events`（`788 → 791`；`gpt-*` `9 ↔ 9`） |
| [android-1.2026.328](2026-11-28_android-1.2026.328.md) | `android` | 2026-11-28（Play） | 归档四 split XAPK 静态差分（`1.2026.321` / `2632129` → `1.2026.328` / `2632815`，全量 `10 → 11` DEX 类 `97,341 → 99,337`）：移除 `codex.exec_server.relay.v1.*`（7 类）/`[mcp_servers.android_native]`/`/system/bin/sh`，换入 `OfflineRelay` + RMCP 请求头 + `android_phone_plugin_ids`；MCP 首次新增 `2026-07-28` 追平桌面端、RPC `+thread/reverted`（`91 → 92`）；Codex Computer Use（`+3` 事件 / `+14` 枚举，`NOVNC`/`WEBRTC`）；`chatgpt_maltese`（`529 B → 60.8 KB` 解压、11 类）；`+1` 权限（`CREDENTIAL_MANAGER_QUERY_CANDIDATE_CREDENTIALS`，`87 → 88`）、`+1` 查询（`VOICE_INPUT_SETTINGS`）、`/health` 深链；`valdimodule` `111 → 113`（`chatgpt_finance_connections` `+355.3 KB`、`+chatgpt_followups`、`+dil_plot`）；`libopenai_xplat_export.so` `+153.9 KB`、`protobuf_analytics_events` `739 → 745`、`gpt-*` `9 ↔ 9`（`+6 Astra`/`6 Sol` 标签） |
| [android-1.2026.314](2026-11-16_android-1.2026.314.md) | `android` | 2026-11-16（APKPure 归档） | 归档四 split XAPK 静态差分（`1.2026.307` / `2630718` → `1.2026.314` / `2631431`，仅限客户端静态接线）：`RmcpHttp2Server` + Netty `4.1.140.Final` 与 `x-codex-rmcp-grant` 字符串、MCP `DiscoverRequest*`/`mcp/skill`、RPC `+thread/delete`（`-thread/realtime/listVoices`）、移动端 `CodexRemote*` Compose 组件、`+2` 项权限（`CALL_PHONE`、`FOREGROUND_SERVICE_MEDIA_PLAYBACK`）、`DeviceNotificationListener` / `ReadAloudPlaybackService`、`valdimodule` `118 → 121`、DEX 类 `91,702 → 94,565` 及样本内 Orbit 3D 资产缩减（保留 `assets/orbit-bundled/{descriptor,metadata}.json`） |
| [1.2026.307](2026-11-09_1.2026.307.md) | `ios`、`android` | 2026-11-09 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.300](2026-11-05_1.2026.300.md) | `ios`、`android` | 2026-11-05 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [android-1.2026.300](2026-10-31_android-1.2026.300.md) | `android` | 2026-10-31 | 内嵌 `android executor` 本地 MCP 服务器、官方 MCP Kotlin SDK 与 Elicitation 闭环、Noise 加密 `exec-server` 中继、Health Connect 与设备密钥引导 |
| [1.0.0028](2026-10-30_1.0.0028.md) | `android` | 2026-10-30 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2026.286](2026-10-24_1.2026.286.md) | `ios`、`android` | 2026-10-24 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.293](2026-10-23_1.2026.293.md) | `ios`、`android` | 2026-10-23 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.279](2026-10-17_1.2026.279.md) | `ios`、`android` | 2026-10-17 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.272](2026-10-08_1.2026.272.md) | `ios`、`android` | 2026-10-08 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.267](2026-10-03_1.2026.267.md) | `ios` | 2026-10-03 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2026.266](2026-10-01_1.2026.266.md) | `ios` | 2026-10-01 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2026.265](2026-09-30_1.2026.265.md) | `ios`、`android` | 2026-09-30 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2024.094](2026-09-29_1.2024.094.md) | `android` | 2026-09-29 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2026.258](2026-09-24_1.2026.258.md) | `ios`、`android` | 2026-09-24 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.251](2026-09-20_1.2026.251.md) | `ios`、`android` | 2026-09-20 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.244](2026-09-10_1.2026.244.md) | `ios`、`android` | 2026-09-10 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.237](2026-09-03_1.2026.237.md) | `ios`、`android` | 2026-09-03 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.230](2026-08-28_1.2026.230.md) | `ios`、`android` | 2026-08-28 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.216](2026-08-28_1.2026.216.md) | `android` | 2026-08-28 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2026.224](2026-08-23_1.2026.224.md) | `ios` | 2026-08-23 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2026.223](2026-08-20_1.2026.223.md) | `ios`、`android` | 2026-08-20 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.209](2026-08-09_1.2026.209.md) | `ios`、`android` | 2026-08-09 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.174](2026-08-06_1.2026.174.md) | `android` | 2026-08-06 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2026.202](2026-07-28_1.2026.202.md) | `ios`、`android` | 2026-07-28 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.090](2026-07-25_1.2026.090.md) | `android` | 2026-07-25 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2026.195](2026-07-22_1.2026.195.md) | `ios`、`android` | 2026-07-22 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2023.285](2026-07-13_1.2023.285.md) | `android` | 2026-07-13 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2026.188](2026-07-12_1.2026.188.md) | `ios`、`android` | 2026-07-12 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.183](2026-07-09_1.2026.183.md) | `mac`、`ios` | 2026-07-09 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2026.182](2026-07-09_1.2026.182.md) | `ios` | 2026-07-09 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.0.0016](2026-07-09_1.0.0016.md) | `android` | 2026-07-09 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2026.181](2026-07-07_1.2026.181.md) | `ios`、`android` | 2026-07-07 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2024.010](2026-06-30_1.2024.010.md) | `android` | 2026-06-30 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2026.167](2026-06-21_1.2026.167.md) | `ios`、`android` | 2026-06-21 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.160](2026-06-17_1.2026.160.md) | `mac`、`ios`、`android` | 2026-06-17 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.153](2026-06-10_1.2026.153.md) | `mac`、`ios`、`android` | 2026-06-10 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.146](2026-06-02_1.2026.146.md) | `ios`、`android` | 2026-06-02 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.119](2026-06-01_1.2026.119.md) | `mac` | 2026-06-01 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2026.139](2026-05-29_1.2026.139.md) | `ios`、`android` | 2026-05-29 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.020](2026-05-27_1.2026.020.md) | `android` | 2026-05-27 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2026.132](2026-05-20_1.2026.132.md) | `ios` | 2026-05-20 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2026.125](2026-05-12_1.2026.125.md) | `ios`、`android` | 2026-05-12 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.118](2026-05-06_1.2026.118.md) | `mac`、`ios`、`android` | 2026-05-06 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.111](2026-04-27_1.2026.111.md) | `android` | 2026-04-27 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2026.104](2026-04-21_1.2026.104.md) | `mac`、`ios`、`android` | 2026-04-21 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.099](2026-04-20_1.2026.099.md) | `mac` | 2026-04-20 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2026.098](2026-04-18_1.2026.098.md) | `mac` | 2026-04-18 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2026.097](2026-04-16_1.2026.097.md) | `mac`、`ios`、`android` | 2026-04-16 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.051](2026-04-10_1.2026.051.md) | `mac` | 2026-04-10 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2026.079](2026-04-03_1.2026.079.md) | `ios` | 2026-04-03 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2026.078](2026-04-02_1.2026.078.md) | `ios` | 2026-04-02 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2026.083](2026-03-30_1.2026.083.md) | `android` | 2026-03-30 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2026.077](2026-03-28_1.2026.077.md) | `ios` | 2026-03-28 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2026.049](2026-03-27_1.2026.049.md) | `mac` | 2026-03-27 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2026.076](2026-03-25_1.2026.076.md) | `ios`、`android` | 2026-03-25 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.069](2026-03-18_1.2026.069.md) | `ios`、`android` | 2026-03-18 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.062](2026-03-11_1.2026.062.md) | `ios`、`android` | 2026-03-11 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.055](2026-03-04_1.2026.055.md) | `ios`、`android` | 2026-03-04 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2024.131](2026-03-02_1.2024.131.md) | `android` | 2026-03-02 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2025.364](2026-02-28_1.2025.364.md) | `android` | 2026-02-28 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2026.048](2026-02-25_1.2026.048.md) | `mac`、`ios`、`android` | 2026-02-25 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.041](2026-02-18_1.2026.041.md) | `mac`、`ios`、`android` | 2026-02-18 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.034](2026-02-08_1.2026.034.md) | `ios`、`android` | 2026-02-08 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2023.319](2026-02-08_1.2023.319.md) | `android` | 2026-02-08 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2023.340](2026-02-02_1.2023.340.md) | `android` | 2026-02-02 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2026.027](2026-01-30_1.2026.027.md) | `mac`、`ios`、`android` | 2026-01-30 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.014](2026-01-29_1.2026.014.md) | `mac` | 2026-01-29 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2026.013](2026-01-16_1.2026.013.md) | `mac`、`ios`、`android` | 2026-01-16 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2026.006](2026-01-09_1.2026.006.md) | `mac`、`ios`、`android` | 2026-01-09 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.358](2026-01-09_1.2025.358.md) | `ios` | 2026-01-09 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2025.357](2025-12-27_1.2025.357.md) | `ios`、`android` | 2025-12-27 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.350](2025-12-23_1.2025.350.md) | `mac`、`ios`、`android` | 2025-12-23 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2023.307](2025-12-19_1.2023.307.md) | `android` | 2025-12-19 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2025.343](2025-12-16_1.2025.343.md) | `mac`、`ios`、`android` | 2025-12-16 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.336](2025-12-13_1.2025.336.md) | `ios`、`android` | 2025-12-13 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2023.352](2025-12-11_1.2023.352.md) | `android` | 2025-12-11 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2025.330](2025-12-06_1.2025.330.md) | `mac`、`ios` | 2025-12-06 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2025.329](2025-12-03_1.2025.329.md) | `mac`、`ios`、`android` | 2025-12-03 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.322](2025-11-25_1.2025.322.md) | `mac`、`ios`、`android` | 2025-11-25 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.315](2025-11-17_1.2025.315.md) | `mac`、`ios`、`android` | 2025-11-17 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.283](2025-11-17_1.2025.283.md) | `android` | 2025-11-17 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2025.308](2025-11-10_1.2025.308.md) | `mac`、`ios`、`android` | 2025-11-10 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.301](2025-11-04_1.2025.301.md) | `mac`、`ios` | 2025-11-04 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2025.302](2025-11-03_1.2025.302.md) | `android` | 2025-11-03 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2025.294](2025-10-27_1.2025.294.md) | `mac`、`ios`、`android` | 2025-10-27 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.287](2025-10-23_1.2025.287.md) | `ios`、`android` | 2025-10-23 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.281](2025-10-18_1.2025.281.md) | `ios` | 2025-10-18 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2025.280](2025-10-15_1.2025.280.md) | `mac`、`ios` | 2025-10-15 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2025.274](2025-10-11_1.2025.274.md) | `ios` | 2025-10-11 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2025.273](2025-10-04_1.2025.273.md) | `mac`、`ios`、`android` | 2025-10-04 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.266](2025-10-01_1.2025.266.md) | `ios`、`android` | 2025-10-01 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.261](2025-09-26_1.2025.261.md) | `ios` | 2025-09-26 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2025.260](2025-09-23_1.2025.260.md) | `mac`、`ios` | 2025-09-23 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2025.259](2025-09-23_1.2025.259.md) | `ios`、`android` | 2025-09-23 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2023.256](2025-09-23_1.2023.256.md) | `android` | 2025-09-23 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2025.252](2025-09-16_1.2025.252.md) | `mac`、`ios`、`android` | 2025-09-16 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.245](2025-09-09_1.2025.245.md) | `mac`、`ios`、`android` | 2025-09-09 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.238](2025-09-03_1.2025.238.md) | `mac`、`ios` | 2025-09-03 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2025.232](2025-08-29_1.2025.232.md) | `ios` | 2025-08-29 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2025.231](2025-08-26_1.2025.231.md) | `mac`、`ios`、`android` | 2025-08-26 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.0.0031](2025-08-24_1.0.0031.md) | `android` | 2025-08-24 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2025.224](2025-08-19_1.2025.224.md) | `mac`、`ios`、`android` | 2025-08-19 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.218](2025-08-13_1.2025.218.md) | `mac` | 2025-08-13 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2025.217](2025-08-08_1.2025.217.md) | `mac`、`ios`、`android` | 2025-08-08 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.211](2025-08-08_1.2025.211.md) | `ios` | 2025-08-08 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2025.210](2025-08-05_1.2025.210.md) | `mac`、`ios`、`android` | 2025-08-05 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.204](2025-08-01_1.2025.204.md) | `ios` | 2025-08-01 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2025.203](2025-07-29_1.2025.203.md) | `mac`、`ios` | 2025-07-29 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2025.196](2025-07-22_1.2025.196.md) | `mac`、`ios`、`android` | 2025-07-22 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.189](2025-07-13_1.2025.189.md) | `mac`、`ios`、`android` | 2025-07-13 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.182](2025-07-11_1.2025.182.md) | `android` | 2025-07-11 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2025.175](2025-06-29_1.2025.175.md) | `mac`、`ios`、`android` | 2025-06-29 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.168](2025-06-23_1.2025.168.md) | `mac`、`ios`、`android` | 2025-06-23 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2024.080](2025-06-20_1.2024.080.md) | `android` | 2025-06-20 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2025.161](2025-06-17_1.2025.161.md) | `mac`、`ios`、`android` | 2025-06-17 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.155](2025-06-12_1.2025.155.md) | `ios` | 2025-06-12 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2025.154](2025-06-10_1.2025.154.md) | `mac`、`ios`、`android` | 2025-06-10 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2024.212](2025-06-10_1.2024.212.md) | `android` | 2025-06-10 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2024.066](2025-06-10_1.2024.066.md) | `android` | 2025-06-10 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2025.147](2025-06-03_1.2025.147.md) | `mac`、`ios`、`android` | 2025-06-03 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.140](2025-05-23_1.2025.140.md) | `mac`、`ios`、`android` | 2025-05-23 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.133](2025-05-19_1.2025.133.md) | `mac`、`ios`、`android` | 2025-05-19 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.126](2025-05-14_1.2025.126.md) | `mac`、`ios`、`android` | 2025-05-14 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.119](2025-05-06_1.2025.119.md) | `mac`、`ios`、`android` | 2025-05-06 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.112](2025-04-29_1.2025.112.md) | `mac`、`ios`、`android` | 2025-04-29 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.105](2025-04-16_1.2025.105.md) | `mac`、`ios`、`android` | 2025-04-16 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.098](2025-04-13_1.2025.098.md) | `mac`、`ios`、`android` | 2025-04-13 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.091](2025-04-02_1.2025.091.md) | `mac`、`ios`、`android` | 2025-04-02 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.0.0035](2025-03-30_1.0.0035.md) | `android` | 2025-03-30 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2025.084](2025-03-27_1.2025.084.md) | `mac`、`ios`、`android` | 2025-03-27 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.078](2025-03-26_1.2025.078.md) | `mac` | 2025-03-26 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2025.077](2025-03-21_1.2025.077.md) | `mac`、`ios`、`android` | 2025-03-21 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.070](2025-03-18_1.2025.070.md) | `mac`、`ios`、`android` | 2025-03-18 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2024.303](2025-03-17_1.2024.303.md) | `android` | 2025-03-17 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2024.366](2025-03-16_1.2024.366.md) | `android` | 2025-03-16 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2024.352](2025-03-16_1.2024.352.md) | `android` | 2025-03-16 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2025.028](2025-03-15_1.2025.028.md) | `android` | 2025-03-15 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2025.063](2025-03-11_1.2025.063.md) | `mac`、`ios`、`android` | 2025-03-11 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.057](2025-03-05_1.2025.057.md) | `mac`、`ios` | 2025-03-05 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2025.056](2025-03-04_1.2025.056.md) | `ios`、`android` | 2025-03-04 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.049](2025-02-21_1.2025.049.md) | `mac`、`ios`、`android` | 2025-02-21 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.043](2025-02-20_1.2025.043.md) | `mac`、`ios` | 2025-02-20 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2025.042](2025-02-20_1.2025.042.md) | `ios`、`android` | 2025-02-20 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.036](2025-02-12_1.2025.036.md) | `mac`、`ios` | 2025-02-12 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2025.035](2025-02-12_1.2025.035.md) | `ios`、`android` | 2025-02-12 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.032](2025-02-08_1.2025.032.md) | `mac` | 2025-02-08 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2025.031](2025-02-04_1.2025.031.md) | `mac`、`ios` | 2025-02-04 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2025.030](2025-02-04_1.2025.030.md) | `ios` | 2025-02-04 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2025.029](2025-02-03_1.2025.029.md) | `ios` | 2025-02-03 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2025.021](2025-01-28_1.2025.021.md) | `mac`、`ios`、`android` | 2025-01-28 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2025.014](2025-01-22_1.2025.014.md) | `mac`、`ios` | 2025-01-22 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2023.347](2025-01-22_1.2023.347.md) | `android` | 2025-01-22 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2023.279](2025-01-22_1.2023.279.md) | `android` | 2025-01-22 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.0.0023](2025-01-22_1.0.0023.md) | `android` | 2025-01-22 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.0.0022](2025-01-22_1.0.0022.md) | `android` | 2025-01-22 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2025.009](2025-01-17_1.2025.009.md) | `mac` | 2025-01-17 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2025.007](2025-01-14_1.2025.007.md) | `mac`、`ios`、`android` | 2025-01-14 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2024.348](2025-01-08_1.2024.348.md) | `mac`、`ios` | 2025-01-08 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2024.359](2025-01-06_1.2024.359.md) | `android` | 2025-01-06 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2024.347](2024-12-20_1.2024.347.md) | `ios` | 2024-12-20 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2024.346](2024-12-18_1.2024.346.md) | `mac`、`ios` | 2024-12-18 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2024.345](2024-12-17_1.2024.345.md) | `ios` | 2024-12-17 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.0.0026](2024-12-14_1.0.0026.md) | `android` | 2024-12-14 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2024.339](2024-12-12_1.2024.339.md) | `mac`、`ios` | 2024-12-12 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2024.338](2024-12-11_1.2024.338.md) | `ios` | 2024-12-11 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2024.332](2024-12-06_1.2024.332.md) | `mac`、`ios` | 2024-12-06 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2024.325](2024-11-26_1.2024.325.md) | `mac`、`ios` | 2024-11-26 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2024.324](2024-11-26_1.2024.324.md) | `ios` | 2024-11-26 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2024.318](2024-11-22_1.2024.318.md) | `ios` | 2024-11-22 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2024.317](2024-11-20_1.2024.317.md) | `mac`、`ios`、`android` | 2024-11-20 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2024.310](2024-11-14_1.2024.310.md) | `mac`、`ios`、`android` | 2024-11-14 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2024.304](2024-11-05_1.2024.304.md) | `mac`、`ios` | 2024-11-05 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2024.297](2024-10-31_1.2024.297.md) | `ios` | 2024-10-31 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.2024.296](2024-10-30_1.2024.296.md) | `mac`、`ios` | 2024-10-30 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2024.289](2024-10-22_1.2024.289.md) | `mac`、`ios` | 2024-10-22 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2024.282](2024-10-15_1.2024.282.md) | `mac`、`ios`、`android` | 2024-10-15 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2024.275](2024-10-08_1.2024.275.md) | `mac`、`ios` | 2024-10-08 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2024.268](2024-10-01_1.2024.268.md) | `mac`、`ios` | 2024-10-01 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2024.262](2024-09-26_1.2024.262.md) | `ios`、`android` | 2024-09-26 | `TODO`（`ios`、`android`）— _详细技术差分待补充_ |
| [1.2024.261](2024-09-23_1.2024.261.md) | `mac`、`ios`、`android` | 2024-09-23 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2024.254](2024-09-17_1.2024.254.md) | `mac`、`ios` | 2024-09-17 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2024.247](2024-09-10_1.2024.247.md) | `mac`、`ios`、`android` | 2024-09-10 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2024.240](2024-09-05_1.2024.240.md) | `mac`、`ios`、`android` | 2024-09-05 | `TODO`（`mac`、`ios`、`android`）— _详细技术差分待补充_ |
| [1.2024.233](2024-08-27_1.2024.233.md) | `mac`、`ios` | 2024-08-27 | `TODO`（`mac`、`ios`）— _详细技术差分待补充_ |
| [1.2024.227](2024-08-21_1.2024.227.md) | `mac` | 2024-08-21 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2024.226](2024-08-20_1.2024.226.md) | `mac`、`android` | 2024-08-20 | `TODO`（`mac`、`android`）— _详细技术差分待补充_ |
| [1.2024.219](2024-08-13_1.2024.219.md) | `mac`、`android` | 2024-08-13 | `TODO`（`mac`、`android`）— _详细技术差分待补充_ |
| [1.2024.206](2024-07-31_1.2024.206.md) | `mac` | 2024-07-31 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2024.199](2024-07-23_1.2024.199.md) | `mac` | 2024-07-23 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2024.179](2024-07-08_1.2024.179.md) | `mac` | 2024-07-08 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2024.177](2024-07-05_1.2024.177.md) | `android` | 2024-07-05 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2024.171](2024-07-03_1.2024.171.md) | `mac` | 2024-07-03 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2024.170](2024-06-25_1.2024.170.md) | `mac` | 2024-06-25 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2024.163](2024-06-17_1.2024.163.md) | `mac` | 2024-06-17 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2024.157](2024-06-12_1.2024.157.md) | `mac` | 2024-06-12 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [2.0](2024-06-10_2.0.md) | `mac` | 2024-06-10 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2024.152](2024-06-05_1.2024.152.md) | `mac` | 2024-06-05 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2024.144](2024-05-30_1.2024.144.md) | `mac` | 2024-05-30 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2024.143](2024-05-28_1.2024.143.md) | `android` | 2024-05-28 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2024.139](2024-05-24_1.2024.139.md) | `android` | 2024-05-24 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2024.138](2024-05-23_1.2024.138.md) | `mac` | 2024-05-23 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2024.137](2024-05-22_1.2024.137.md) | `mac` | 2024-05-22 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [1.2024.136](2024-05-21_1.2024.136.md) | `mac`、`android` | 2024-05-21 | `TODO`（`mac`、`android`）— _详细技术差分待补充_ |
| [1.2024.115](2024-04-30_1.2024.115.md) | `android` | 2024-04-30 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2024.003](2024-01-08_1.2024.003.md) | `android` | 2024-01-08 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2023.275](2023-10-03_1.2023.275.md) | `android` | 2023-10-03 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.2023.270](2023-09-28_1.2023.270.md) | `android` | 2023-09-28 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.0.0030](2023-08-09_1.0.0030.md) | `android` | 2023-08-09 | `TODO`（`android`）— _详细技术差分待补充_ |
