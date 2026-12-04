# ChatGPT / Codex 最新版本改动

[English](../../full/codex.md) | 简体中文 · [精简版 (Highlight)](../codex.md) | **完整详情 (Full Detail)**

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 424 个统一版本索引（`26.x` 桌面端 216 个 + `1.x` 移动端及早期 macOS 208 个）见 [codex/README.md](codex/README.md)。

## Desktop 最新 macOS / Linux 版：26.1123.101703（macOS / Linux，2026-12-03）

详细改动见 [codex/2026-12-03_26.1123.101703.md](codex/2026-12-03_26.1123.101703.md)。_（基于官方 macOS `arm64` `.zip`［`654,272,830 → 654,270,604` B，`−2,226` B / `−0.0003%`，SHA-256 `272edeae…`，raw-message Ed25519 Sparkle 验签通过，`33106-32874` 增量包仅 `2.88` MB］与 Ubuntu/Debian `amd64` `.deb`［`498,642,490 → 498,634,994` B，`−7,496` B / `−0.0015%`，SHA-256 `96e9fe1a…`，`gpgv` 验签 `InRelease` → `Packages` 校验链闭合］严格对比 `26.1123.92249`［`32874`］→ `26.1123.101703`［`33106`］；macOS `pubDate` `2026-12-03 03:13:33 UTC` / 北京时间 `11:13:33`，Linux `latest` 北京时间 `10:37:58`［`Last-Modified` `02:37:12 GMT`］；官方未发布更新说明。同步完成与 Windows `26.1123.13983.0` 的三端 `webview.asar` 逐文件字节对照；未做完整 macOS `codesign`/公证/CMS 槽解析及运行时验证。）_

- **渲染端唯一功能变化面（`webview.asar` macOS `−1,103` B / Linux `−1,107` B）与三端同源闭合**
  - `webview.asar`（`12` 个改名分块 + `webview/index.html`；因 macOS/Linux `92249` 已收敛 `357055` 至 `d4b69459eb`，本次无 `357055` 对）落地与 Windows `13983.0` 完全同源的四项 `TBO` 语义调整：`796764`（`−1,176` B，`data-activity-section` `1 → 0`）、`391101`/`643123`（各 `−34` B，移除 `hide_scheduled` 对 `automation_id` 守卫）、`300246`（`+35` B，`isActiveSidebar` `0 → 1`）与 `436206`（`+106` B，personal-dot 准备步重构且 `/tbo/create_personal_dot` 逐字不变），外加主 chunk `400187` 遥测 `buildCommitSha` 轮换（`e937634f… → 36522b12…`，`8` 类字符串集合严格全等；`3` 个改名 CSS 等尺寸；全树模型 slug `69 ↔ 69`）。
  - 三端 `webview.asar` 逐文件 MD5 交集（`14,517` 文件）实证 **Windows `13983.0` == macOS `101703`（`14,517/14,517`，`0` 差异）**，macOS 与 Linux `14,515/14,517` 相同（仅 `index.html`/`detached-window.html` 指针行不同）；其余 `7` 个异步 JS 分块与 `3` 个 CSS 三端同字节，并精确定位 macOS/Windows 与 Linux 主 chunk `400187` 恒差 `4` B（`10,140,844` vs `10,140,840` B）源于单个 `4` 字节平台导出项 `,U:o` 加 `sourceMappingURL`。
- **主进程/MCP/引擎/运行时零变化与 Linux 变化面收敛**
  - `app.asar` 双端仅 `+1` B（仅 `package.json` `92249 → 101703`、`32874 → 33106`；macOS `ElectronAsarIntegrity` `webview.asar` header `78f8aafe…` 与 Windows `13983.0` 一致）；主 bundle `early-bootstrap-916` 连续第三版跨双版本双平台同 SHA-256（`8cf69aec…`），入口/404/三 Worker/`65` 语种逐字节不变，MCP 工具面零增减（`5` 个 `.mcp.json` 未变动，`4` 个 `plugin.json` 更新而 `computer-use` 维持 `1.0.1002056`，`browser-service.mjs` 仅 `+2` B 版本串）。
  - Codex CLI（`0.173.0-alpha.4.1`：macOS `07d2b5b3…`、Linux `d4ecbfd7…`，`codex-code-mode-host` `e9fe2837…`）与 Chromium（`158.0.8127.89`，Linux Electron 主二进制逐字节不变）连续第三版零变化；全包总账双端**零增删**：macOS `3,240 → 3,240`、`132` 变（较上版 `−7`，源于 `cua_node` `15 → 8`），Linux `2,827 → 2,827`、`21` 变且全位于 `resources/`（较上版 `−7`，全部 `6` 个 `cua_node` 原生件字节不变，仅剩 `2` 个 `pnpm` 状态文件）。

---

## Desktop 最新 Windows 版：26.1123.13983.0（Windows，2026-12-03）

详细改动见 [codex/2026-12-03_26.1123.13983.0.md](codex/2026-12-03_26.1123.13983.0.md)。_（基于官方 Windows `x64` MSIX［`735,836,914 → 735,827,743` B，`−9,171` B / `−0.001%`，SHA-256 `6eda3462…`，解包 `−1,105` B；固定入口 `ChatGPT-x64.msix` `Last-Modified` `Thu, 03 Dec 2026 05:59:49 GMT` / 北京时间 `2026-12-03 13:59:49`；分析包取自版本化直链 `releases/26.1123.13983.0/ChatGPT-x64.msix`，`Last-Modified` `05:59:29 GMT`，同 `content-length`］严格对比 `26.1123.12889.0` → `26.1123.13983.0`，内部 `package.json`/`owl-app.ini`/`windows-store-update.json` 由 `26.1123.92249`［`32874`］升至 `26.1123.101703`［`33106`］。macOS `appcast.xml`［`33106`，`03:13:33 UTC`］与 Linux APT `stable` 同日亦已滚至 `26.1123.101703`，但 macOS/Linux `101703` 包尚未取证。官方未发布更新说明；未做完整 MSIX/Authenticode 密码学验签及运行时验证。）_

- **渲染端唯一功能变化面（`webview.asar` `−1,103` B，`13` 改名分块 + `2` HTML 指针）**
  - `webview.asar` `14,534` 文件中 `14,519` 个逐字节不变，仅 `4` 个异步分块含真实语义变化：`796764`（`−1,176` B）将可折叠主题筛选分区头（`data-activity-section`/`aria-expanded`）重构为按日期分组（`day-${n}`）的非折叠标题，`391101` / `643123`（各 `−34` B）移除 `hide_scheduled` 对 `automation_id` 排程任务的过滤守卫，`300246`（`+35` B）为 `TBO` 活动 pill 新增 `isActiveSidebar: el && "activity" === R`，`436206`（`+106` B）将 personal-dot 准备守卫提升至外层且保持 `/tbo/create_personal_dot`（`AbortSignal.timeout(54e4)`）逐字不变。
  - 主 chunk `400187`（`10,140,844` B 等尺寸，`8` 类字符串集合全等）全文件仅 `48` B 差异（遥测 `buildCommitSha` 常量 `e937634f… → 36522b12…` + `sourceMappingURL`）；入口 `348410`（`117` B）仅更新分块哈希表；`357055`（`16,472` B）由 Windows 独有 `0dd43bacc1` 收敛至 macOS/Linux `92249` 同哈希 `d4b69459eb`；`431839`/`672840` 与 `3` CSS 为等尺寸 CSS-module 哈希搅动。
- **主进程/本地化/MCP 零变化与纯重签边界（`122` 变更 / `0` 新增 / `0` 移除）**
  - `app.asar`（`+1` B，`25,459,598 → 25,459,599` B）仅更新 `package.json`（`92249 → 101703`、`32874 → 33106`）与 `4` 份 `.codex-native-module-build.json`；`.vite/build` 全部主包/宿主/Worker、`65/65` `native-menu-locales`、`.mcp.json` 与 `codex-app-tools/server.mjs` 逐字节零变化（`browser-service.mjs` 仅 `+2` B 版本串；`11` 份 `plugin-signatures` 与 `.bundle-id` 例行轮换；MCP 工具面零增减）。
  - Codex PE 引擎族（`0.173.0-alpha.4.1`，`codex-code-mode-host.exe` 仅 `+8` B 证书表）、`rg.exe`、全部 `17` 个顶层 Chromium PE（`158.0.8127.89`，`owl-electron-app.json`/`.pak`/`.pri` 零变化）及 `cua_node` 原生件（`node.exe`、`codex-computer-use*.exe`、`sharp`、`classic-level`）均为节表级纯 Authenticode 重签（`AppxSignature.p7x` `Microsoft Marketplace CA G 026 → G 027`、`ChatGPT.exe` 双 `.rsrc` SHA-256 精确吻合 `app.asar` `184,751` B 与 `webview.asar` `3,891,907` B header）；戳级重编仅限 `node_repl.exe`（`.edata`，导出名全等）、`native/` `7` 件（`.rdata` 字符串全等）、`app/Codex.exe`（`25` B `.rdata`）、`app.asar.unpacked` `8` 件及 `chrome/extension-host.exe`；`cua_node` `53` 项变更源于例行 `pnpm` 重装（`prunedAt 2026-12-03 01:20:47 GMT`，`@oai/cua 0.2.9` / `@oai/sky 0.8.0` / `@oai/cua-repl 0.1.8` 版本不变）。

---

## Desktop 上一 Windows 版：26.1123.12889.0（Windows，2026-12-03）

详细改动见 [codex/2026-12-03_26.1123.12889.0.md](codex/2026-12-03_26.1123.12889.0.md)。_（基于官方 Windows `x64` MSIX［`770,050,306 → 735,836,914` B，`−4.4%`，SHA-256 `4d0e797e…`，解包净减 `99,632,875` B ≈ `99.6` MB / `95.0` MiB；固定入口 `ChatGPT-x64.msix` `Last-Modified` `Wed, 02 Dec 2026 16:57:29 GMT` / 北京时间 `2026-12-03 00:57:29`，与版本化直链流式校验逐字节一致］严格对比 `26.1120.6357.0` → `26.1123.12889.0`，内部映射跨平台构建线 `26.1120.50957`［`30866`］→ `26.1123.92249`［`32874`］并一步合并 `50957 → 91003 → 92249`；`26.1111.2228.0` 与 `26.1120.6357.0` 间版本未收录，macOS/Linux 仍停留在 `26.1123.92249`。官方未发布更新说明；未做完整 MSIX/Authenticode 密码学验签及运行时验证。）_

- **双 ASAR 拆分（`app.asar` + `webview.asar`）、PE 完整性校验与解包净减 `99.6` MB**
  - 将 `14,534` 个渲染端文件从 `app.asar`（`402,897,535 → 25,459,598` B，`−93.7%`，`15,533 → 699` 文件）迁入 `app/resources/webview.asar`（`374,772,732` B，**与 macOS `92249` `14,532/14,534` 文件逐字节同源**）；`ChatGPT.exe` 全部 `10` 个代码/数据节零变化，`.rsrc` 完整性 JSON 扩为双条目（`resources\app.asar` + `resources\webview.asar`）且双双与实测 ASAR header SHA-256 精确吻合。
  - Windows PE 引擎族跨整版升级（`0.171.0-alpha.13.2 → 0.173.0-alpha.4.1`，合计 **`−39,520,776` B / `−39.5` MB**）：`codex.exe` `−12.8` MB、`codex-code-mode-host.exe` `−9.7` MB（`−26` crate）、`codex-command-runner.exe` **`−74.4%`**（`−28` crate）、`codex-windows-sandbox-setup.exe` **`−41.1%`**（`−27` crate，裁除 `starlark-0.14.2` 全家及 `regex`/`aho-corasick` 等）、`codex-windows-sandbox-service.exe` `−2.3` MB；`cua_node` 清除 `−57.4` MB 重复 `@oai/cua/bin/windows/swift/x64/`（`codex-computer-use-swift.exe` `56.67` MB + VC++ 运行库），同步升级 `@oai/cua` `0.2.8 → 0.2.9`、`@oai/cua-repl` `0.1.6 → 0.1.8`、`@oai/sky` `0.7.26 → 0.8.0`。
- **合并 `50957 → 91003 → 92249` 语义、Windows 原生变化与纯重签边界**
  - 主 bundle `early-bootstrap-916`（`4,654,981 → 4,691,494` B，`+36,513` B）落地 `codex_desktop_idle_updates_default_on`、`client-session-*`、`app-update-observed`（`−windows-update-observed`）、`task-completion-dot`、`dot_cua_confirmation_policy`（`cua_node` `create_documentation.js` Win/Mac/Linux 三端同哈希）以及 Windows 专属 `observeWallpaperChanges`（调用 `native/windows-account.node` `+5,120` B 新增的 `COMCTL32.dll` 序号 `410/412/413` 窗口子类化刷新 `wallpaper tint preview`）；入口 `early-bootstrap.js`（`+2,246` B）与 `3` 个 Worker 同步注入 `/dots` 可选 `message_id` Zod Schema；`app-server-host.js`（`−217.1` KB）与 `worker.js`（`−170.8` KB）打包去重；渲染端主 chunk `400187`（`+14.9%`，与 macOS `92249` 逐字节相同）新增 `gpt-instant-fallback`（`68 → 69`），`65/65` 语种移除 `copyConversationPath`，MCP 工具面**零增减**（`search_mcp`/`WebSearchProvider` 随 `0.173` 跨三端同步移除）。
  - Chromium 维持 `158.0.8127.89`，仅 `app/chrome.dll` 含 ANGLE 补丁重编（`.text` `+512` B，ANGLE `3b3a00dd4c81 → 70bb75e711b3`，刷新 `owl-electron-app.json` `runtimeArchiveSha`），其余 `16` 个顶层 Chromium PE、`rg.exe` 与 `cua_node/bin/node.exe` 实证为 100% 纯 Authenticode 重签（Azure Trusted Signing 短效 CA 轮换至 `Microsoft ID Verified CS EOC CA 03`；全 MSIX `2,908 → 2,917` 文件：`+72 / −63 / 204` 变）。

---

## Desktop 上一 macOS / Linux 版：26.1123.92249（macOS / Linux，2026-12-02）

详细改动见 [codex/2026-12-02_26.1123.92249.md](codex/2026-12-02_26.1123.92249.md)。_（基于官方 macOS `arm64` `.zip`［`654,174,868 → 654,272,830` B，`+0.01%`，SHA-256 `a67e5722…`，raw-message Ed25519 Sparkle 验签通过，`32874-32706` 增量包仅 `5.3` MB］与 Ubuntu/Debian `amd64` `.deb`［`498,451,430 → 498,642,490` B，`+0.04%`，SHA-256 `9fed7f04…`，`92249` 通过 `gpgv` `InRelease` → `Packages` 验签链，`91003` 基线经 APT 池版本化直链回补］严格对比 `26.1123.91003`［`32706`］→ `26.1123.92249`［`32874`］；macOS `pubDate` `2026-12-02 10:29:06 UTC` / 北京时间 `18:29:06`，Linux `latest` 北京时间 `18:30:12`；官方未发布更新说明。Windows `windows-store-update.json` 已指向 `26.1123.12889.0` / `26.1123.92249`，但 `26.1123.*` 版本化 MSIX 直链均 `404`、固定入口仍 `26.1120.6357.0`；未做完整 `codesign`/公证校验及运行时验证。）_

- **Dot CUA 确认策略（`dot_cua_confirmation_policy` / `append_dot_policy`）与 `/dots` `message_id`**
  - 主 bundle `early-bootstrap-916`（`4,598,555 → 4,598,809` B，`+254` B；**两版双平台逐字节同哈希**，分块哈希 `2db3a1aa932649b6 → a10132c76362bf99`、SHA-256 `6d8bbb2c… → 8cf69aec…`）`ipc`/`rpc`/`gate`/`persist`/`slug`/`kebab` 全等，仅 `grpc_event` 新增 `+1` `dot_cua_confirmation_policy`，CUA REPL 确认策略 JSON 组包新增读取 `dot_cua_confirmation_policy.text`（复用 NUL 守卫与 `≤20` KB 上限清洗）；`cua_node`（`@oai/cua` `0.2.8 → 0.2.9`、`@oai/cua-repl` `0.1.6 → 0.1.8`）在 `create_documentation.js` / `create_bootstrap_emitter.js` / `types.d.ts` 落地 `append_dot_policy(core, request_meta)`，豁免 `gpt-next` 模型并将确认策略查找范围扩展至 `aeon` `product_sku`。
  - 入口 `early-bootstrap.js`（`623,633 → 624,095` B，`+462` B）在严格校验的 `https://chatgpt.com/dots?id=…` 解析器中新增可选 `message_id`（Zod `{id, messageId?}`，`grpc_event` +`message_id` ×3），`3` 个稳定名 Worker（`chat-search`、`sqlite-writer`、`thread-catalog-entry`）各精确 `+81` B 同步注入同一 Schema；`browser-service.mjs`（`+232` B）/ `browser-service-core.mjs`（`+232` B）移除 `codex/desktopIabPreview`。
- **引擎/运行时/渲染端/MCP 零语义变化与双端文件总账**
  - Codex CLI 引擎（`0.173.0-alpha.4.1`）在 macOS（`290,115,168` B，SHA-256 `07d2b5b3…`）与 Linux（`302,656,696` B，SHA-256 `d4ecbfd7…`；`codex-code-mode-host` `62,282,264` B 不变）均逐字节不变；Chromium 维持 `158.0.8127.89`，Linux `usr/lib/chatgpt/ChatGPT` 与 `cua_node` 原生件逐字节不变，直接旁证 macOS `Codex Framework` 及原生件变化属例行重签。
  - Linux 首次取证确认双 ASAR 拆分（`webview.asar` `370,386,625 → 370,637,934` B；双端 `app.asar` 均精确 `+1,652` B）；渲染端主 chunk `400187`（双端均 `−3,737` B）`ipc`/`rpc`/`gate`/`date`/`slug`/`persist`/`grpc_event` 集合严格全等（`kebab` 仅 `−3` CSS 工具类），`65/65` 语种与全树模型 slug（`70 ↔ 70`）零变化，MCP 工具面（`5` 个 `.mcp.json` 未变动）零增减，全包总账双端均**零增删**（macOS `3,240 → 3,240`、`139` 变；Linux `2,827 → 2,827`、`28` 变且全部位于 `resources/`）。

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

## 其他平台近期最新版本

- **Desktop（macOS）`26.1123.91003`（2026-12-02）** — 详见 [codex/2026-12-02_26.1123.91003.md](codex/2026-12-02_26.1123.91003.md)
  - 官方 macOS `arm64` `.zip` 静态差分（`26.1120.50957` / `30866` → `26.1123.91003` / `32706`，Ed25519 验签通过）：渲染端 `14,532` 文件拆入新 `webview.asar`（`374.5` MB，`app.asar` `−93.7%` 至 `25.4` MB，双条目 `ElectronAsarIntegrity`）、Codex 引擎 `0.171.0-alpha.13.2 → 0.173.0-alpha.4.1`（`−8.4` MB，Chromium `158.0.8127.89` 零升级）、新增 `codex_desktop_idle_updates_default_on`、`client-session` 族、`app-update-observed` 与 `gpt-instant-fallback`（`68 → 69`）、移除 `copy-conversation-path`，MCP 工具面零增减。
- **Desktop（Windows）`26.1111.2228.0`（2026-11-14）** — 详见 [codex/2026-11-14_26.1111.2228.0.md](codex/2026-11-14_26.1111.2228.0.md)
  - 官方 MSIX 静态差分（`26.1106.6628.0 → 26.1111.2228.0`，内部 `26.1111.21308` 线）：`AppxManifest` `StartupTask` 默认值 `Enabled="true" → "false"`，原生 PE `codex.exe` 与 WSL ELF `codex` 升至 `0.169.0-alpha.11.1`、Chromium 升至 `157.0.8103.78`（`shared-texture.node`），字节级同源的 `sandbox-preload.js` 与 `application-websocket-preload.js`、`cua_node` `window3` API、`+6` 项 gate，95 个 MCP 工具名零增减。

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
