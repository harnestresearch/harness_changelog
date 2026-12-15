# ChatGPT / Codex 最新版本改动

[English](../codex.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](full/codex.md)

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 438 个统一版本索引（`26.x` 桌面端 228 个 + `1.x` 移动端及早期 macOS 210 个）见 [codex/README.md](codex/README.md)。

## 最新 Windows 桌面版：26.1209.5187.0（Windows，2026-12-13）

核心亮点见 [codex/2026-12-13_26.1209.5187.0.md](codex/2026-12-13_26.1209.5187.0.md)，完整技术细节见 [full/codex/2026-12-13_26.1209.5187.0.md](full/codex/2026-12-13_26.1209.5187.0.md)。_（官方 CDN 固定入口 `ChatGPT-x64.msix` `Last-Modified`：`Sun, 13 Dec 2026 06:59:19 GMT` / 北京时间 `2026-12-13 14:59:19`；版本化直链 `releases/26.1209.5187.0/ChatGPT-x64.msix` `Last-Modified`：`06:59:01 GMT`，同 `content-length: 773,705,386` B；`windows-release.json` `releaseDate`：`2026-12-13T06:59:27Z`；官方未发布更新说明。基于官方 Windows `x64` MSIX 严格对比 `26.1209.4107.0` → `26.1209.5187.0` 的静态差分，内部跨平台桌面线由 `26.1209.32027`［`39845`］推进至 `26.1209.41427`［`40556`］并闭合 `26.1209.41427` 线三端字节级对照。未运行任何包体，未做完整 MSIX/Authenticode 密码学验签，静态接线不代表服务端已放量。）_

- **Codex PE 引擎族稳定版补丁升级（`0.177.3 → 0.177.4`）**：三端同步小补丁轮（MSIX `+56,454` B / 解包 `+418,900` B；全包 `2,933 → 2,933` 零增删、`123` 变），全部 `5` 件 Codex PE 引擎真实重编（`codex.exe` `+391,168` B、`sandbox-service` `+28,160` B、`code-mode-host` `−6,144` B、`sandbox-setup`/`command-runner` 等尺寸时间戳轮换，共享 `buildCommit 58a34cde… → 50c90d2e…`），内置工具面零增减；Chromium 停留在 `159.0.8154.59` 零重编（`18` 件壳族 PE 纯重签，中级 CA `G 026 [EOC] → G 028 [EOC]`）。
- **渲染端：Onboarding 漏斗遥测下沉、推广抑制与三端 `41427` 字节级收敛**：主 chunk `448563.52dbe3f1e8`（`−1,756` B，**与 macOS `41427` 同哈希同字节**）将 `codex_onboarding` 与 `workspace_lookup_result` 下沉至 `942151`、`968828` 与换号 `295540 → 896463` 三个异步 chunk（各 `+2.2` KB），落地按 `outcome` 上报的引导遥测与 `"/"` 路由 `hideFirstNewThreadOnboardingPromos`，闭合三端对照（**Win↔macOS `14,920/14,921`**、**Win↔Linux `14,903/14,905`**）。
- **主进程与渲染端：`local-work-originator-cutoff-at-ms`、工作模式 `defaultToEveryday` 与 MCP 零变化**：主进程 `early-bootstrap-868`（`+137` B）与 `early-bootstrap-916`（`+169` B）新增全局状态键 `local-work-originator-cutoff-at-ms`（`localWorkOriginatorCutoffAtMs`）及可选 Zod 项 `defaultToEveryday`（`STEPS_PROSE` 回退，渲染端 `925098` `+68` B 同步跟进）；`app-server-host.js`/`sqlite-writer.js`/`thread-catalog-entry-worker.js`、MCP（`server.mjs` `05b114c1…`、`.mcp.json`）、技能与 `cua_node` 版本均零变化。

---

## 上一 Windows 桌面版：26.1209.4107.0（Windows，2026-12-13）

核心亮点见 [codex/2026-12-13_26.1209.4107.0.md](codex/2026-12-13_26.1209.4107.0.md)，完整技术细节见 [full/codex/2026-12-13_26.1209.4107.0.md](full/codex/2026-12-13_26.1209.4107.0.md)。_（官方 CDN 固定入口 `ChatGPT-x64.msix` `Last-Modified`：`Sat, 12 Dec 2026 22:54:58 GMT` / 北京时间 `2026-12-13 06:54:58`；版本化直链 `releases/26.1209.4107.0/ChatGPT-x64.msix` `Last-Modified`：`22:54:39 GMT`，同 `content-length: 773,648,932` B；`windows-release.json` `releaseDate`：`2026-12-12T22:55:07Z`；官方未发布更新说明。基于官方 Windows `x64` MSIX 严格对比 `26.1209.2770.0` → `26.1209.4107.0` 的静态差分，内部跨平台桌面线由 `26.1209.22210`［`38863`］推进至 `26.1209.32027`［`39845`］并闭合 `26.1209.32027` 线三端字节级对照；同期 `2026-12-13` 渠道核查观测到下一线 `26.1209.41427` 已在 macOS Sparkle［构建号 `40556`］与 Ubuntu/Debian APT 上架且 `windows-store-update.json` 已切至 `26.1209.5187.0`［CDN MSIX 404］，均未下载取证。未运行任何包体，未做完整 MSIX/Authenticode 密码学验签，静态接线不代表服务端已放量。）_

- **Codex PE 引擎族稳定版补丁升级（`0.177.1 → 0.177.3`，跳过 `0.177.2`）**：小补丁追平轮（MSIX `+80,929` B / 解包 `+124,404` B；全包 `2,933 → 2,933` 零增删、`123` 变），全部 `5` 件 Codex PE 引擎真实重编（`codex.exe` `+95,232` B、`code-mode-host` `−2,048` B、`sandbox-setup` `−1,024` B、`sandbox-service` `−512` B、`command-runner` 等尺寸时间戳轮换），内置工具面零增减（`apply_patch` 预设串 `+2` 经 Linux `0.177.3` 对照证实为全平台同增）；Chromium 停留在 `159.0.8154.59` 零重编（`18` 件壳族 PE 纯重签，中级 CA `G 022 [AOC] → G 026 [EOC]`）。
- **渲染端与主进程：DeviceCheck 降级面、`usage_based` 席位识别与三端 `32027` 字节级收敛**：主 chunk `448563.33b4b6548c`（`+10,175` B，**与 macOS `32027` 同哈希同字节**）引入 Statsig 门控 **`586806084`**（`deviceCheckFallbackEnabled()`）、`devicecheck_native_unavailable`/`devicecheck_unsupported_device` 错误事件（主进程主 bundle `916` `+482` B 同步承接，`com.apple.devicecheck.error` `2 → 3`）与 `usage_based` 席位识别，闭合三端对照（**Win↔macOS `14,918/14,920`**、**Win↔Linux `14,903/14,905`**）。
- **主进程本地线程目录 `originator` 迁移与 MCP 零变化**：SQLite 迁移 **`20261212005100`** 于 `app-server-host.js`（`+369` B）、`sqlite-writer.js`（`+740` B）、`early-bootstrap-868`（`+367` B）与 `thread-catalog-entry-worker.js`（`+71` B，Zod `originator`）同构落地，为 `local_thread_catalog` 增加 `originator TEXT` 列并重置本地同步状态与扫描检查点；MCP（`server.mjs` `05b114c1…`、`.mcp.json`）、技能与 `cua_node` 版本均零变化。

---

## 最新 macOS / Linux 桌面版：26.1209.41427（macOS / Linux，2026-12-13）

核心亮点见 [codex/2026-12-13_26.1209.41427.md](codex/2026-12-13_26.1209.41427.md)，完整技术细节见 [full/codex/2026-12-13_26.1209.41427.md](full/codex/2026-12-13_26.1209.41427.md)。_（官方 macOS Sparkle `appcast.xml` `pubDate`：`2026-12-13 00:27:44 UTC` / 北京时间 `2026-12-13 08:27:44`，构建号 `40556`，`arm64`，最低 macOS `13.0`，HTTP `Last-Modified` `00:30:06 GMT`；Ubuntu/Debian APT `stable` `.deb`：`InRelease` `Date` `2026-12-12 23:35:14 UTC` / `2026-12-13 07:35:14` UTC+8，池直链 HTTP `Last-Modified` `00:29:23 GMT` / `08:29:23` UTC+8，`amd64`；官方未发布更新说明。基于官方 macOS `arm64` `.zip`［raw-message Ed25519 Sparkle 验签通过］与 Linux `amd64` `.deb`［`gpgv` 验签 `InRelease` → `Packages` 校验链闭合］严格对比 `26.1209.32027`［`39845`］→ `26.1209.41427`［`40556`］的静态差分，闭合 Sparkle `41427 ↔ 40556` 版本号与构建号分叉，并与 Windows `26.1209.5187.0` 共享 `41427`/`40556` 跨平台线。未运行任何包体，静态接线不代表服务端已放量。）_

- **Codex CLI 引擎稳定版补丁升级（`0.177.3 → 0.177.4`）**：小补丁偏中量更新（macOS `.zip` `+168,255` B、Sparkle 增量包 `26.79` MB ≈ `3.9%`；Linux `.deb` `+92,812` B；双端全包零增删），内置 Codex CLI 引擎双端真重编（macOS `MacOS/codex` `+671.4` KB；Linux `codex` `+248.8` KB、`code-mode-host` `−4` KB；共享 `buildCommit 58a34cde… → 50c90d2e…`），内置工具面零增减，Chromium 停留在 `159.0.8154.59`。
- **渲染端：Onboarding 漏斗遥测下沉与首新线程引导抑制（静态接线）**：渲染端主 chunk `448563`（双端 `−1,756` B，双端 `webview.asar` 共享交集 `14,903/14,905` 同字节）将 `codex_onboarding` 与 `workspace_lookup_result` 下沉至 `942151`、`968828` 与换号 `295540 → 896463` 三个异步 chunk（各 `+2.2` KB），落地按 `outcome` 上报的引导遥测（`authLoading`/`authMethod`/`projectlessOnboardingCompleted`/`workspaceRootsCount`）与 `"/"` 路由 `hideFirstNewThreadOnboardingPromos` 抑制入口。
- **主进程与渲染端：`local-work-originator-cutoff-at-ms`、工作模式 `defaultToEveryday` 与 MCP 零变化**：主进程 `early-bootstrap-868`（`+137` B）与 `early-bootstrap-916`（`+169` B，双端同哈希）新增全局状态键 `local-work-originator-cutoff-at-ms`（`localWorkOriginatorCutoffAtMs`）及可选 Zod 项 `defaultToEveryday`（`STEPS_PROSE` 回退，渲染端 `925098` `+68` B 同步跟进）；MCP（`server.mjs` `05b114c1…`、`.mcp.json`）、技能与 `cua_node` 版本均零变化。

---

## 上一 macOS / Linux 桌面版：26.1209.32027（macOS / Linux，2026-12-12）

核心亮点见 [codex/2026-12-12_26.1209.32027.md](codex/2026-12-12_26.1209.32027.md)，完整技术细节见 [full/codex/2026-12-12_26.1209.32027.md](full/codex/2026-12-12_26.1209.32027.md)。_（官方 macOS Sparkle `appcast.xml` `pubDate`：`2026-12-12 06:57:12 UTC` / 北京时间 `2026-12-12 14:57:12`，构建号 `39845`，`arm64`，最低 macOS `13.0`，HTTP `Last-Modified` `06:59:17 GMT`；Ubuntu/Debian APT `stable` `.deb`：`InRelease` `Date` `2026-12-12 05:14:35 UTC` / `13:14:35` UTC+8，池直链 HTTP `Last-Modified` `06:57:27 GMT` / `14:57:27` UTC+8，`latest/chatgpt_amd64.deb` 观测时间 `14:58:14` UTC+8，`amd64`；官方未发布更新说明。基于官方 macOS `arm64` `.zip`［raw-message Ed25519 Sparkle 验签通过］与 Linux `amd64` `.deb`［`gpgv` 验签 `InRelease` → `Packages` 校验链闭合］严格对比 `26.1209.22210`［`38863`］→ `26.1209.32027`［`39845`］的静态差分；同日 `18:03 CST` Windows CDN 核查确认 `windows-store-update.json` 已切 `26.1209.4107.0` / `releaseVersion 26.1209.32027`，但版本化 MSIX 返回 HTTP 404 且固定入口仍停留 `26.1209.2770.0`。未运行任何包体，静态接线不代表服务端已放量。）_

- **Codex CLI 引擎稳定版补丁升级（`0.177.1 → 0.177.3`，跳过 `0.177.2`）**：小补丁更新（macOS `.zip` `+50,993` B、Sparkle 增量包 `19.98` MB ≈ `2.9%`；Linux `.deb` `+89,964` B；双端全包零增删），内置 Codex CLI 引擎双端真重编（macOS `MacOS/codex` `+122` KB、`buildCommit 68bee04c… → 58a34cde…`；Linux `codex` `+62.6` KB、`code-mode-host` `+4` KB），内置工具面零增减，Chromium 停留在 `159.0.8154.59`。
- **渲染端与主进程：DeviceCheck 降级冷却重试面及 `usage_based` 席位识别（静态接线）**：渲染端主 chunk `448563`（双端 `+10,175` B，双端 `webview.asar` 共享交集 `14,903/14,905` 同字节）新增 Statsig 门控 **`586806084`**（`deviceCheckFallbackEnabled()`）、冷却重试跟踪（`retryDeviceCheckAt` / `deviceCheckCoolingDown()`）与结构化 `devicecheck_*` 错误分类族，主进程主 bundle `916`（`+481` B，双端同哈希）同步扩张对应错误族与 `com.apple.devicecheck.error` 通知引用；账户选择器同步新增 `account_user.seat_type === "usage_based"` 识别。
- **主进程本地线程目录新增 `originator` 列与 MCP 零变化**：`app-server-host.js`、`sqlite-writer.js` 与 `thread-catalog-entry-worker.js` 三处同构落地 SQLite 迁移 **`20261212005100_add_local_thread_catalog_originator`**，为 `local_thread_catalog` 表增加可空 `originator TEXT` 列并重置本地同步状态与扫描检查点强制全量重对账；MCP（`server.mjs` `05b114c1…`、`.mcp.json`）、技能与 `cua_node` 版本均零变化。

---

## 最新 Android 版：1.2026.342（Android，2026-12-13 Play）

核心亮点见 [codex/2026-12-13_android-1.2026.342.md](codex/2026-12-13_android-1.2026.342.md)，完整技术细节见 [full/codex/2026-12-13_android-1.2026.342.md](full/codex/2026-12-13_android-1.2026.342.md)。_（Google Play 美区确认 `1.2026.342`，显示 `"Updated on Dec 12, 2026"`、内嵌时间戳 `1797128188` = 北京时间 `2026-12-13 10:16:28`；APKPure 归档日 `2026-12-13`，对比 `1.2026.335` / `2633521`；Play 无 What's New，官方更新日志无 Android 条目。基于同为 `20` 个 APK 拆分的归档 XAPK 样本只读静态对比，不含 iOS 与桌面端，未运行 APK、未做 `apksigner` 完整 RSA 密码学验签，客户端静态就绪不代表线上已开放。）_

- **广告个性化同意层进场、多人协同编辑器下线与 Codex Remote 瘦身**：在 `1.2026.335` 广告底座上补齐用户同意 UI（`"Choose your ads experience"`、`"Your conversations are never shared with advertisers"`、Bazaar 同意动画、`4` 项广告事件）；整面移除实时多人协同编辑器（`117` 类、`2` 个 Valdi 模块、`101 → 2` 串）；将 `codexremote` 由 `53` 类精简至 `5` 类（裁除 Slingshot 传输/配对/历史遥测，并将 `CodexRemoteWidgetActivity` 转为 activity-alias），同时完整保留 `codex://threads/`、Codex 桥接类、`codex_app` 与 MCP `2026-07-28` 追平状态。
- **Valdi 构建管线换挡与内嵌 Conscrypt TLS Provider**：全部 `119` 个 Valdi 模块（`+7 / −2`）改用 JS 压缩混淆、source map 与 `.valdi-sha256` 完整性清单（平均体积约减半）；`libopenai_xplat_export.so` 新增 `quickjs-2026-06-04-valdi-v4`、JS 字节码缓存与完整 CSS 动画/过渡引擎；新增内嵌 **`libconscrypt_jni.so`**（`2.83` MB，`bundled_conscrypt_enabled`，支持 MTC 与后量子算法）；`META-INF` `137 ↔ 137` 第三方依赖零升级。
- **消费、助理与生产力功能大扩张**：静态接入 Passkeys 与安全密钥、商户侧虚拟卡号钱包（`"Merchants see a different card number"`）、Credits 购买流、助理审批代购、在线个人数据移除、Santa 节日语音、长按电源键助理引导、需挂 Dot 通话的屏幕读取、Workbook 试算表问答（`"Never infer A1"`）、Topic、社区帖子 pin/try、图片 Layers 编辑、Pages/Spaces 两段确认回收站、`42+` 语言 KMP 听写词典 `.cvr`、`/skills` + `/persimmon/reward` 深链与 `VIBRATE` 权限（`+1`；无新增 `gpt-*` 模型 slug）。

---

## 其他平台近期重点版本

- **Desktop（Windows）`26.1209.2770.0`（2026-12-12）** — [精简版](codex/2026-12-12_26.1209.2770.0.md) · [完整详情](full/codex/2026-12-12_26.1209.2770.0.md)
  - 小补丁更新（MSIX `−42.1` KB / 解包 `−65.6` KB，内部 `26.1209.22210` / `38863`，零增删、`123` 变），全部 `5` 件 Codex PE 引擎稳定版化升至 `0.177.1`（Chromium `159.0.8154.59` 纯重签，中级 CA `G 023 → G 022 [AOC]`），`app-server-host.js` 新增 `getRequestAuthenticatedPrincipal("transport") → getConnectedTransportPrincipal()` + `app-server-host-240` 三处翻页/恢复微调，主 chunk `448563.6989a96064` 唯一新增 `+activity_label` 并闭合三端 `22210` 收敛（Win↔macOS `14,920/14,921`、Win↔Linux `14,903/14,905`），MCP、技能与 `cua_node` 版本零变化。

- **Desktop（macOS / Linux）`26.1209.22210`（2026-12-12）** — [精简版](codex/2026-12-12_26.1209.22210.md) · [完整详情](full/codex/2026-12-12_26.1209.22210.md)
  - 小补丁更新（macOS `.zip` `+8.8` KB、增量包 `19.9` MB ≈ `2.9%`；Linux `.deb` `−1.8` KB；双端零增删），将 Codex CLI 引擎由预发布转为稳定版（`0.177.0-alpha.2.1 → 0.177.1`，Chromium `159.0.8154.59` 不变），在 `app-server-host.js` 新增 `getRequestAuthenticatedPrincipal("transport") → getConnectedTransportPrincipal()` 并配合 `app-server-host-691` 三处翻页/恢复微调，在渲染端主 chunk `448563`（`+688` B，双端 `14,903/14,905` 同字节）新增 `+activity_label` 用量遥测回退，MCP（`server.mjs` `05b114c1…`、`.mcp.json`）、技能与 `cua_node` 版本均零变化。

- **Desktop（Windows）`26.1209.2433.0`（2026-12-11）** — [精简版](codex/2026-12-11_26.1209.2433.0.md) · [完整详情](full/codex/2026-12-11_26.1209.2433.0.md)
  - 跨两轮大更新（MSIX `+45.8` MB / 解包 `+82.0` MB，内部 `26.1209.21633` / `38623`，直接取代未上架的 `2095.0`/`21055`），`5` 件 Codex PE 引擎跨两整版升至 `0.177.0-alpha.2.1`、Chromium 跨大版本升至 `159.0.8154.59`（`12` 件 PE 重编 + `55` 个 `locales/*.pak`），Windows 首次带入 `native/browser-use-peer-authorization.node`，主进程 `codex_desktop:*` IPC 减半（`30 → 18`），`webview.asar` 重建 `+64.2` MB（闭合三端 `21633` 收敛：Win↔macOS `14,920/14,921`、Win↔Linux `14,903/14,905`），Windows `.mcp.json` 首获 `CODEX_MCP_PARENT_BINDING_ID`（`−desktop-review`、重做 `hatch-pet`），`cua_node` 三端对齐。

- **Desktop（macOS）`26.1209.21633`（2026-12-11）** — [精简版](codex/2026-12-11_26.1209.21633.md) · [完整详情](full/codex/2026-12-11_26.1209.21633.md)
  - 小补丁对齐更新（macOS `.zip` `+9.82` MB、增量包 `10.3` MB ≈ `1.5%`），闭合与 Linux `21633` 的版本号分叉（双端 `webview.asar` `14,903/14,905` 同字节），恢复 `plugin-signatures/openai-bundled/` 整树（`+37` 文件），主 chunk `448563` `+1,768` B（`+local-computer-disabled`、`+location-unavailable`、`−persistent-mode-tip-seen-v1`），Codex 引擎（`0.177.0-alpha.2.1`）、Chromium（`159.0.8154.59`）、`cua_node`、主进程与 MCP 工具面零功能变化（`121` 件等尺寸批量重签）。

- **Desktop（macOS / Linux）`26.1209.21055` / `26.1209.21633`（2026-12-11）** — [精简版](codex/2026-12-11_26.1209.21055.md) · [完整详情](full/codex/2026-12-11_26.1209.21055.md)
  - 大型更新（macOS `.zip` `+12.7` MB、增量包 `182.0` MB；Linux `.deb` `+23.3` MB，构建号 `38415`，双端版本号首次分叉但同源构建），Chromium 跨大版本 `158.0.8127.108 → 159.0.8154.59`、Codex CLI `0.176.0-alpha.10 → 0.177.0-alpha.2.1`，主进程 `codex_desktop:*` IPC 减半（`32 → 18`）并新增 `document-search-worker.js`，`webview.asar` `+35.7` MB 重建（Sentinel CSP、数值 Octane 门控、`orbit-character`），`codex_app` `.mcp.json` 首次变更且 `server.mjs` `+12.3` KB（`heartbeat`/`cron`），移除 `desktop-review`、重做 `hatch-pet`，`plugin-signatures` 出现平台分歧（macOS `−37` vs. Linux 保留）。

- **Desktop（macOS / Linux）`26.1204.51411`（2026-12-09）** — [精简版](codex/2026-12-09_26.1204.51411.md) · [完整详情](full/codex/2026-12-09_26.1204.51411.md)
  - 中量级更新（macOS `.zip` `+16.6` MB、增量包 `123.6` MB；Linux `.deb` `+16.7` MB），Codex 引擎跳过 `0.175` 跨整版升至 `0.176.0-alpha.10`、Chromium `158.0.8127.108` 同版轻重编，`webview.asar` 扩容 `+28.5` MB（42 语言听写词典 `.dict`、`13` 个商务升级 `.glb` 3D 模型、`graphics-prewarmer.html`、`codex-app-octane-shell` + `data-octane-*`、`chatgpt-meetings`，裁撤 `11` 个模型 slug `68 → 57`），主进程新增 `app-data.js` 宿主与 `2` 条 IPC（`30 → 32`），MCP 工具面零增减，`cua_node` 回升（`@oai/cua 0.2.9`/`@oai/cua-repl 0.1.8`/`@oai/sky 0.8.3`）。

- **Desktop（Windows）`26.1201.5006.0`（2026-12-05）** — [精简版](codex/2026-12-05_26.1201.5006.0.md) · [完整详情](full/codex/2026-12-05_26.1201.5006.0.md)
  - 追平 `41126` 跨平台大版本（MSIX `−8.0` MB / 解包 `−25.6` MB，内部 `26.1201.41126` / `33981`），`5` 件 Codex PE 引擎跨整版升至 `0.174.0-alpha.17`（合计 `−26.6` MB），Chromium `158.0.8127.89 → .108` 壳重编，MCP 工具面首次净增 `+set_thread_speed`（插件提供）并新增 `desktop-review` 技能，新增 `runtime-probe-worker`/`windows-appshot-worker`，`computer-use-app-icons.node` 真重编，闭合三端 `41126` 对照（Win↔macOS `14,496/14,497`、Win↔Linux `14,479/14,481`）。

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
- **Android `1.2026.335`（2026-12-05 Play）** — [精简版](codex/2026-12-05_android-1.2026.335.md) · [完整详情](full/codex/2026-12-05_android-1.2026.335.md)
  - `minSdkVersion` 由 `32` 降至 `29`（Android 10+），整库裁除 `kotlin-reflect`（`1,379 → 0` 类、DEX `11 → 10`、`base` `−35 KB`）并升级 Compose `1.13.0` / Material 3 `1.5.0` / Emoji2 `1.7.0`，落地 Codex History 宿主桥（`codex://threads/`、`threadAccess`、Subagent 只读文案；JS 包未随包），静态合入 Community 帖子/公共档案、Team Chat + 短信审批、工作区屏幕读取授权、Dot 配色主题与云环境管理、用法洞察面板、Fast mode、Credits 购买结果事件及 SQLite `outboxRow` + `OutboxDrainWorker`。
- **Android `1.2026.328`（2026-11-28 Play）** — [精简版](codex/2026-11-28_android-1.2026.328.md) · [完整详情](full/codex/2026-11-28_android-1.2026.328.md)
  - Android Executor 由旧 `exec_server.relay` / `/system/bin/sh` 切换至 `OfflineRelay` + RMCP 插件权限（`android_phone_plugin_ids`），MCP 首次追平桌面端 `2026-07-28` 并新增 `thread/reverted` RPC，Codex Computer Use（`NOVNC`/`WEBRTC`、`DOTS`/`WORK`）全面静态接线，`chatgpt_maltese` 实体落地，新增 `CREDENTIAL_MANAGER_QUERY_CANDIDATE_CREDENTIALS` 预查 Passkey，`chatgpt_finance_connections` 扩容 `+355 KB`，补齐 Valdi 密钥库/扫码/`dil_plot`、`/health` 深链、Dots V2 语音与 AI 代拨免责、图内文字编辑/Sketch/Image Checkout 与高校计划。
- **Android `1.2026.314`（2026-11-16 APKPure 归档）** — [精简版](codex/2026-11-16_android-1.2026.314.md) · [完整详情](full/codex/2026-11-16_android-1.2026.314.md)
  - 引入 `RmcpHttp2Server`、Netty `4.1.140.Final` 与签名 RMCP grant 字符串、MCP Discovery/Skills 类型、`thread/delete` RPC 与移动端 Codex Remote 组件串，新增 `CALL_PHONE`/`FOREGROUND_SERVICE_MEDIA_PLAYBACK` 权限、`DeviceNotificationListener`/`ReadAloudPlaybackService` 及扫码登录、Wallet/比价/Learning/`"dot"` 静态模块。
- **Android `1.2026.300`（2026-10-31）** — [精简版](codex/2026-10-31_android-1.2026.300.md) · [完整详情](full/codex/2026-10-31_android-1.2026.300.md)
  - 支持将 Android 手机配对挂载为 Codex 加密远程执行环境并弹出移动端交互式授权确认框，同时上线 Health Connect 健康数据接入、购物助手卡片、浏览器登录接力与 1Password / 验证码自动填充。
