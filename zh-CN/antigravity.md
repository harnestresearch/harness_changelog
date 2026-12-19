# Antigravity 最新版本改动

[English](../antigravity.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](full/antigravity.md)

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）版本索引（覆盖 **Antigravity Desktop / Hub `2.42.0`** 与 **Antigravity IDE `2.10.0`** 两条独立桌面产品线）见 [antigravity/README.md](antigravity/README.md)。

## Antigravity Desktop（Hub）2.42.0（2026-12-17）

核心亮点见 [antigravity/2026-12-17_2.42.0.md](antigravity/2026-12-17_2.42.0.md)，完整技术细节见 [full/antigravity/2026-12-17_2.42.0.md](full/antigravity/2026-12-17_2.42.0.md)。_（继 `2.41.2` 单点补丁后回归壳层与 LS 双侧大功能版：Electron 壳层 `+14` 新 / `−5` 删 / `56` 改［`app.asar` `+584,321` B，六端逐字节一致；macOS `7/10` 非 LS 原生件同构建重签、`3/10` 重编译（`helper` `+24.1%`、`script` `+30.1%`、`rtc` `+0.1%`）；`windows-x64` `helper.exe` `+72.0%`］+ Go `language_server` rebase［`darwin-arm` `+11.66` MB，构建 `2.42.0-6194469217894400`，连续八版全六端核实 `cl/1047352452`，自 `2.41.0` 后首次基线 rebase `1043649421 → 1046641005`］；六端 GCS 入桶 `2026-12-17 21:42:40–21:43:16 GMT` / `2026-12-18 05:42:40–05:43:16 UTC+8` 与下载页发布时刻逐秒吻合；Windows 内层 PE `x64` `11/11` / `arm64` `9/9` 全签；签名仅离线解析。）_

### 核心亮点

- **官方 `v2.42.0` 亮点（`17` 项改进、`21` 项修复）与安全策略加固**：新增 `enable-browser-site-data-controls`（`language_server` Mendel 开关 `135 → 136`）及 vault/区域银行域清单（`1password`/`bitwarden`/`lastpass`/`dashlane` 各跳至 `13`）、`guestNetworkSanitizer.js`（`+30,355` B）与 `wcvZOrderController.js` 粘贴快捷键无条件拦截（改进 #8）；实证企业 LLM Gateway 模型目录槽位/前缀校验（改进 #13）与 `remotecontrol.(*Backend).{Complete,Disconnect}McpOAuth`（修复 #12）；更新浏览器元素选择器 `Add to Chat`（`wcvBrowserRegistry.js`，改进 #2）、图像双指缩放/实时预览（`previewManager.js` `+40,311` B + 新 `localPreviewPort.js`，改进 #3 / 修复 #15）、多文件上传审批（`preload.js` `+17,959` B，改进 #7）及 `scriptJail`（`4` 件共 `+72,341` B，含 `scriptJailLockdown.js` 与双 `scriptJailRunner.js`，与修复 #21 为推断关联）。其余 UI/插件商店条目（分区设置、交互式自动化卡片、配额自动刷新、RTL、`2000` px 图片、提速、`16` 家新伙伴插件）多位于 Hub webapp/商店，静态不可证。
- **未公告 CUA 架构重构、`browserEngine/` 撤除与 `language_server` 扩容（`RPC 415 → 426`，`+11 / −0`）**：新增 `intentFacade.js`/`intentMediator.js`/`intentPolicy.js`（`167,135` B）承载 13 动词纯后台 `Two-Mode API`（`#16934`，contract v2）及 `occludedFreezePolicy.js`（`7,317` B），以 OS 无关的 `agy-desktop-helper serve` JSON-lines stdio 驱动（`desktopHelperContract.js` + `desktopHelperDriver.js`，`105,640` B）替代被删的 `macComputerDriver.js` 与 `windowsComputerDriver.js`，整体撤除 `dist/browserEngine/` 本地 Chrome 发现栈（`3` 件，`18,179` B），新增 CUA 动作 `KEY_DOWN`/`KEY_UP`（`26 → 28`）与 `ComputerAxBaseline`/`ComputerFailedOp` proto，并加入 Windows computer-use 子代理提示词与沙箱拒绝话术。`language_server` 新增 `8` 项 RemoteControl 配对/会话 RPC + `3` 项 NUX/输入建议 RPC（`remotecontrol` `+1,243`）、`5` 项引号 kebab 键（含 `computer-subagent-default-model`）及 `1` 条真实独立模型串 `gemini-helium-medium`（其余原始正则差异系 `.rodata` 粘连/文件名噪声）；`go_lsp_dev` 升 `v0 → v1`、`golang/zap` 退役（`−762`）、`policyguardian` 重组为 `policyguardian_core`、`openai_go v3` 入列；`66` 个 `*ToolConfig` 名称（引用 `+13`）、Electron `44.9.1` 与 `chrome-devtools-mcp` `1.12.0` 保持冻结。feed 次位新现未公告中间版 **`2.41.3`**（`4519145484713984`，早于 `2.42.0` 约 1.6 小时入桶，`releases["2.41.3"] = null`），仅做 HEAD/range 探测未下载对比；`2.41.0` 在 feed 与 changelog 两处维持无独立存在。

---

## 前序 Hub 版本：2.41.2（2026-12-15）

核心亮点见 [antigravity/2026-12-15_2.41.2.md](antigravity/2026-12-15_2.41.2.md)，完整技术细节见 [full/antigravity/2026-12-15_2.41.2.md](full/antigravity/2026-12-15_2.41.2.md)。_（针对意外 `"Authentication expired"` 与掉登录的单点维护补丁，落点全在 Go `language_server`：第六个纯版本号 Electron 壳层［仅 `package.json` version 行；macOS 全部十件非 LS 原生件 `LC_UUID`/`__TEXT` 全等］+ 同基线 Go `language_server` 补丁［`−32` B，构建 `2.41.2-6477684595884032`，连续七版全六端核实 `cl/1045694864`、沿用基线 `1043649421` 未 rebase］；六端 GCS 入桶 `2026-12-16 14:33:02–14:33:30 UTC+8` 与下载页发布时刻逐秒吻合［比 changelog 日期 `December 15` 晚一天］；Windows 内层 PE `x64` `11/11` / `arm64` `9/9` 全签；签名仅离线解析。）_

### 核心亮点

- **针对意外掉登录的单点修复（整链移除 Clearcut OAuth token 失效路径）**：官方 `/api/changelog-details/hub.json` 唯一修复全文为解决活跃会话期间意外出现 `"Authentication expired"` 错误与掉登录。Go `language_server`（`darwin-arm` `−32` B）的 `google3/` 符号路径全集差集仅为 **`+0 / −5`**（`213,845 → 213,840`），整链移除 `2.41.1` 中存在的 Clearcut OAuth token 失效与按 epoch 抑制路径（`InvalidateClearcutOAuthToken` + `.deferwrap1` + `.func1`、`suppressClearcutInvalidation` 与 `setUpClients.func3`），配套抑制日志句（`Suppressing Clearcut OAuth token invalidation for credential epoch %d after post-refresh HTTP 401`）与 `#clearcutInvalidationSuppressedEpoch` 标签同步消失，**零条新增完整语义句**（因果归因为高置信静态推断；`"Authentication expired"` 错误串两版各保持 `1` 命中不变）。
- **壳层纯版本号递增、全量注册表零漂移与 changelog 撤除 `2.41.0`**：`app.asar` 全部 `1,194` 文件（六端逐字节一致）仅 `package.json` 版本号更新（`2.41.1` → `2.41.2`），全部追踪 `language_server` 静态注册表零漂移（`415` RPC、`135` Mendel 前缀开关、`604` 引号 kebab 键、`26` CUA、`66` `*ToolConfig`［含计数］、`741` proto、`34` 模型、Electron `44.9.1`、`chrome-devtools-mcp` `1.12.0`，以及 `14/15` 主题 `±0`，仅 `credential` `−1` 对应被移除日志句）。官网 changelog 页与明细接口（`2026-12-17 10:02–10:04 UTC+8` 观测）已撤除 `v2.41.0` 独立条目（`releases["2.41.0"] = null`），其 `13` 项改进 + `24` 项修复并入 `v2.41.1`（`13 + 26`），`2.41.0` 当前在 feed 与 changelog 两处均无独立存在。

---

## 前序 Hub 版本：2.41.1（2026-12-15）

核心亮点见 [antigravity/2026-12-15_2.41.1.md](antigravity/2026-12-15_2.41.1.md)，完整技术细节见 [full/antigravity/2026-12-15_2.41.1.md](full/antigravity/2026-12-15_2.41.1.md)。_（`2.40.1` 同款后台磁盘写入补丁在 `2.41.x` 分支的重落：第五个纯版本号 Electron 壳层［仅 `package.json` version 行；macOS 全部九件非 LS 原生件 `LC_UUID`/`__TEXT` 全等］+ 同基线 Go `language_server` 补丁［`+64` B，构建 `2.41.1-6030960702128128`，连续六版全六端核实 `cl/1044616450`、沿用 `2.41.0` 基线 `1043649421` 未 rebase］；六端 GCS 入桶 `2026-12-15 12:50:56–12:51:32 UTC+8` 与下载页发布时刻逐秒吻合；Windows 内层 PE `x64` `11/11` / `arm64` `9/9` 全签；签名仅离线解析。）_

### 核心亮点

- **`2.40.1` 写路径补丁逐行重落与官方 `Fixes (2)` 全文实证**：经官方 `/api/changelog-details/hub.json` 取得两条修复全文（并同步取得近乎逐字同题的 `2.40.1` 两条修复），均获 Go `language_server` 逐行复现的 `+8 / −1` `google3/` 符号路径差集（在 `2.41.0` 全 `0` 命中）实证：**`taskLogWriter`** 缓冲写三件套（`flush`/`hasOutput`/`trimPendingErrorBuffer` + `splitCompleteUTF8Bytes`）与 **`BattleModeFS.AppendFile`**（Fix #1：后台命令日志增量追加写），以及 **`dbtrajectory`** `ON CONFLICT` 步骤 upsert（`buildStepOnConflict` + `stepIndexKey` + 两条 SQL 校验断言 `LENGTH(steps.%s) IS NOT LENGTH(excluded.%s)` / `steps.%s IS NOT excluded.%s` + `saveStepToDB`/`TruncateSteps` deferwrap；Fix #2：跳过未变会话步骤的冗余本地数据库写）。
- **壳层纯版本号递增、全量注册表零漂移与中间版 `2.41.0` 撤下**：`app.asar` 全部 `1,194` 文件（六端逐字节一致）仅 `package.json` 版本号更新（`2.41.0` → `2.41.1`），全部追踪 `language_server` 静态注册表零漂移（`415` RPC、`135` Mendel 前缀开关、`604` 引号 kebab 键、`26` CUA、`66` `*ToolConfig`、`741` proto、`34` 模型、十五项主题全 `±0`、Electron `44.9.1` 与 `chrome-devtools-mcp` `1.12.0`）。中间版 `2.41.0`（`4809739280973824` —— rebase 后 LS `+8.05` MB、RPC `397 → 415`、壳层 `45` 改 / `3` 删并撤除 `certTrust.js`/`pinnedLsCert.js`/`testCerts.js`、`windows-x64` 首次随包分发 `agy-desktop-rtc.exe`，但不含该写路径补丁）在登上 feed 不足 17 小时后被撤下并由 `2.41.1` 替代。

---

## 前序 Hub 版本：2.40.1（2026-12-14）

核心亮点见 [antigravity/2026-12-14_2.40.1.md](antigravity/2026-12-14_2.40.1.md)，完整技术细节见 [full/antigravity/2026-12-14_2.40.1.md](full/antigravity/2026-12-14_2.40.1.md)。_（后台磁盘写入收敛维护补丁：第四个纯版本号 Electron 壳层［仅 `package.json` version 行；macOS 非 LS 原生件 `LC_UUID`/`__TEXT` 全等］+ 同基线 Go `language_server` 定向补丁［`+16,464` B，构建 `2.40.1-4785096906113024`，连续五版全六端核实 `cl/1044234510`、基线 `1040617935` 未 rebase］；六端 GCS 入桶 `2026-12-15 04:23:58–04:24:27 UTC+8` 与下载页发布时刻逐秒吻合；Windows 内层 PE `x64` `10/10` / `arm64` `3/3` 全签维持；签名仅离线解析。）_

### 核心亮点

- **后端 `language_server` 后台磁盘写入收敛补丁（与官方 `v2.40.1` 摘要逐句对应）**：全部实质代码改动（`google3/` 符号路径差集 `+8 / −1`）精准收敛于三面写路径，与官方摘要（*“reduces background disk I/O during active sessions and long-running background commands”*）逐句对应：**`taskLogWriter`** 缓冲写三件套（`flush`/`hasOutput`/`trimPendingErrorBuffer` + `splitCompleteUTF8Bytes`，对应长时后台命令日志）、**`dbtrajectory`** `ON CONFLICT` 步骤 upsert（`buildStepOnConflict` + `stepIndexKey` + SQL 校验串 `LENGTH(steps.%s) IS NOT LENGTH(excluded.%s)` + `TruncateSteps`/`saveStepToDB` deferwrap，对应活跃会话步骤落盘），以及 **`BattleModeFS.AppendFile`**（具体刷新阈值与降耗数字为运行时行为、静态不证；官方页面懒加载的 `Fixes (2)` 逐条文案静态不可得）。
- **壳层纯版本号递增与全量注册表零漂移**：`app.asar` 全部 `1,197` 文件（六端逐字节一致）仅 `package.json` 版本号更新（`2.40.0` → `2.40.1`），`2.40.0` 全部壳层能力原样冻结；`language_server` 全部静态注册表零变化（`397` 项 RPC、`135` 项 Mendel 前缀开关、`601` 项引号 kebab 键、`26` 项 CUA 动作、`67` 项 `*ToolConfig`［消息式 `55` 连续九版冻结］、`731` 个 `*.proto` 文件、十五项追踪主题计数全 `±0`、模型目录、Electron `44.9.1` 与 `chrome-devtools-mcp` `1.12.0` 均冻结）。

---

## 前序 Hub 版本：2.40.0（2026-12-11）

核心亮点见 [antigravity/2026-12-11_2.40.0.md](antigravity/2026-12-11_2.40.0.md)，完整技术细节见 [full/antigravity/2026-12-11_2.40.0.md](full/antigravity/2026-12-11_2.40.0.md)。_（本地链路架构迁移 + 桌面控制壳层连续第五轮扩容［`+3` 新文件 / `53` 修改；`windows-x64` 首次随包分发 `agy-desktop-helper.exe`；macOS helper `+59%`、RTC `+40%`］+ 后端 Go `language_server` rebase［`+4.50` MB，构建 `2.40.0-5902526466359296`，六端均核实 `cl/1042482837`］；六端 GCS 入桶 `2026-12-12 08:07:33–08:08:06 UTC+8` 与下载页发布时刻逐秒吻合；Windows 内层 PE `x64` `10/10` / `arm64` 点测 `3/3` 全签；签名仅离线解析。）_

### 核心亮点

- **本地链路迁移、证书信任持久化与官方 `v2.40.0` 实证（`10` 项改进 + `24` 项修复）**：LS 本地通信拆分为 Hub 渲染（`WINDOW_ORIGIN`）与 Mendel 同步转明文 `http://127.0.0.1`（`--http_server_port`）、主进程 `ActuatorService` 暂留 TLS（配套新 `actuator/rendererProxy.js` 代理），撤除旧全局回环放行（`setupLocalCertTrust`）并由新 `certTrust.js` 按 session 持久化 verify proc 且在 `NetworkService` 重启后自动重绑（壳层实锤官方修复 #24）；完成内置浏览器 guest 由 `<webview>` 向 `WebContentsView` 迁移并落地 `antigravity://` 应用内深链路由与宿主聚焦（修复 #23）；落地远程 SSH 旧 server 自动重启升级（改进 #9）并撤除 `remoteActivity` 探测；LS 侧扩容 `AdminControls`（`+257`）、远程权限预设天花板、MDM 消费者登录禁逐出、`BlockedSkills`、`9` 项远程智能体状态/配额 RPC 与 `2` 项远程插件令牌/会话 RPC（改进 #6–#8）；标签静音按钮 UI、回到顶部、侧栏内联 `Plugins`、大图封顶、diff 提速与七个新合作方插件归属 Hub webapp/Marketplace。
- **官方未单列的桌面控制第五轮扩容（Windows `agy-desktop-helper.exe` 首次入包）与背景记忆整理器（RPC `379 → 397`，净 `+18 / −0`）**：`app.asar`（`1,194 → 1,197` 文件，六端逐字节一致）新增 `resolve_apps` 只读预检（`ComputerResolvedApp`/`ComputerRunningAppCandidate`）、`OPEN_FILE`（拒收 Finder）、`MENU`（`ax_menu`）、`middle_click`/`triple_click`/`hold_ms`（LS CUA 枚举 `22 → 26`）、`0` ms 前台归还、Insiders 免重启实时激活/拆除（`syncComputerUseRegistration()`）、纯内存会话域 `finalScreenshots.js`、H.264 预览能力协商、macOS helper `+59%` / RTC `+40%`，并**首次在 `windows-x64` `resources/bin/` 随包分发已签名的 `agy-desktop-helper.exe`（`657.6` KB，仅 `x64`）**；`language_server`（按 `_Handler` 唯一标记净 `+18 / −0` RPC）落地未公告的**自主背景记忆整理器**（`memory` `+781`、`NativeMemory` `19 → 269` + `5` 项 RPC、`MEMORY.md`/`preferences.md`/`topics/<slug>.md`、anti-wipeout 保护、`knowledge/archive/`）、Claude 前缀优先提示词缓存（`PingPromptCache`）、`SetProjectArchived` 与 `+5 / −1` Mendel 前缀开关（具名化 `2.39.0` `/feedback` 与 `Move to Project`，撤出 `enable-inline-personal-whisper`）；消息式 `*ToolConfig`（`55 = 55`，八连冻结）、模型目录、Electron `44.9.1` 与 `chrome-devtools-mcp` `1.12.0` 冻结。

---

## 前序 Hub 版本：2.39.0（2026-12-08）

核心亮点见 [antigravity/2026-12-08_2.39.0.md](antigravity/2026-12-08_2.39.0.md)，完整技术细节见 [full/antigravity/2026-12-08_2.39.0.md](full/antigravity/2026-12-08_2.39.0.md)。_（桌面控制壳层连续第四轮扩容［`+2` 新文件 / `33` 修改，macOS helper `+53.2%`］+ 后端 Go `language_server` rebase［`+2.89` MB，构建 `2.39.0-6460267027103744`，六端均核实 `cl/1038497264`］；六端 GCS 入桶 `2026-12-08 09:47:49–09:48:15 UTC+8` 与下载页发布时刻逐秒吻合；Windows 内层 PE 维持 `9/9` 全签；签名仅离线解析。）_

### 核心亮点

- **官方 `v2.39.0` 四大头条（`23` 项改进 + `21` 项修复）—— 会话分叉、个人 Gemini API Key、侧栏重设计、权限预设合并、`Save Image` 与 Windows 图标/托盘修复**：四大官方头条全部获 `language_server` 落点（`5` 个 fork 开关 + 快照/Git worktree/`jj`/子代理 fork 安全提示全链、`gemini_api_key_*` 遥测 + `commit_message` 路由、`enable-sidebar-redesign` 与 `consolidate-permission-presets`），同步实证 **OpenTelemetry 导出**（`OTEL_*` + `ANTIGRAVITY_OTEL_*`）、**Agent Plugins 1.1.0**（`hooks.json` 校验族 + 新增 `SetDefaultRemotePlugin` RPC）、**企业 MCP Store 允许清单**、**企业新装默认 `Auto` 注册流**与**远程会话桌面工具**（`4` 开关 + Swarm 数据面 `+170`）；壳层直接实证右键 **`Save Image`**（`webview:download-image` + `11` 种 MIME 补扩展名）与 **Windows 多 DPI `icon.ico` + 托盘销毁重建**（`destroyTray`/`syncTray` 修复关闭 *Run in background* 后托盘残留）。
- **官方未单列的桌面控制第四轮扩容（`fgStage.js`、`bg-passthrough`、`ax_type`、Insiders kill-switch）与后端变更（RPC `379 → 380`、`gemini-4-hydrogen-sonar` 撤除）**：`app.asar`（`1,192 → 1,194` 文件，六端逐字节一致）新增前台 Side-by-Side Stage 模式（`fgStage.js` `38/62` 平铺 + transient bounds 保护）、前台屏指示器、默认开启的 **`bg-passthrough`**（后台锁窗放行用户输入）、`bg-permissive`、`tray`/`bg-input`/`ax-diff` 转 Insiders 默认开 + Mendel kill-switch、`ax_type` + 混合定位 + `drag` 路点（`ComputerPoint` proto、LS `COMPUTER_ACTION_TYPE_AX_TYPE`）、Safari/Orion Web App 硬拒、`app:relaunch` 及未公告的 Unified Google Login `flexible-api` scope；`language_server` RPC 净 `+1`（`SetDefaultRemotePlugin`，零撤除）、真开关键 `+19 / −0`（首次收编 `5` 个壳层 CUA/窗控开关）、新增 `RemoteControlCache`（`remotecontrol` `+485`）与 `AGY_LLM_GATEWAY_EXTRA_MODELS`，未公告撤除 **`gemini-4-hydrogen-sonar`** 且 `policyguardian`（`−101`）/`monitor`（`−86`）首现收缩，`*ToolConfig`（`65`）、Electron `44.9.1` 与 `chrome-devtools-mcp` `1.12.0` 不变。

---

## Antigravity IDE 2.10.0（2026-12-04）

核心亮点见 [antigravity/2026-12-04_ide-2.10.0.md](antigravity/2026-12-04_ide-2.10.0.md)，完整技术细节见 [full/antigravity/2026-12-04_ide-2.10.0.md](full/antigravity/2026-12-04_ide-2.10.0.md)。_（全部代码改动仍集中于 `extensions/agy` `1.13.0 → 1.14.0`［`5` 文件 `+798.7` KB，`vscode/extension.js` `+771.5` KB 整库引入 JSZip + zlib/pako］；Code OSS `1.107.0` 基座连续五版冻结，构建号 `2.10.0-5643617398816768`，edgedl `Last-Modified` `2026-12-05 10:09 UTC+8`；`darwin-arm` 主分析 + `linux-x64`/`windows-x64` 核对。）_

### 核心亮点

- **导出支持诊断日志（`Antigravity: Download Logs for Support`）**：`extensions/agy` 整库引入 JSZip + zlib/pako（获 `ThirdPartyNotices.txt` 首次实质变更许可段互证），汇总 `extension.log`、CLI 磁盘日志（`ANTIGRAVITY_CLI_LOG_DIR`）与聊天 webview 控制台日志（新 `GetConsoleLogs` iframe RPC）生成本地脱敏 zip 归档，支持缺失源记账、远端 Explorer **“Download...”** 取回提示及 `download_logs` 结果遥测。
- **未公告的 `antigravity.serverArgs` 安全加固与反馈/卡顿诊断**：为 `antigravity.serverArgs` 新增 `"scope": "machine"`（仅 User / Remote machine 设置生效，忽略工作区/文件夹设置，防恶意工作区注入服务端参数）；新增 `feedback.provide` 遥测与同版本 24 小时诊断上报去重，以及 `view_request` / `stalledView` webview 卡顿诊断族。
- **未公告 Proto 扩展（`+13` 消息 / `+9` 枚举）与官方 `v2.10.0` 说明对照（`6` 项改进 + `24` 项修复）**：`31` 个 iframe proto blob 中 `13` 个字节变化（`8` 个类型集变化：`1,909 → 1,922` 消息、`369 → 378` 枚举），合入 PolicyGuardian 敏感度/技能扫描/覆盖执法枚举、`CustomizationScope` / `ResolvedCustomSkill` / `ResolvedCustomSubagent`、`CliSettings` / `CliAgentMode`、`DictationLanguagesConfig`、`RunCommandToolConfig` 沙箱代理 RPC 与 `AudioTiming`；**Download Logs** 获全链包内实证，子代理折叠/反馈可靠性/语音听写/编辑器评论具静态线索或弱旁证，其余 `4` 项改进与 `21` 项 webview 滚动/渲染修复不在静态包面内。

---

## 前序 Hub 版本：2.38.0（2026-12-03）

核心亮点见 [antigravity/2026-12-03_2.38.0.md](antigravity/2026-12-03_2.38.0.md)，完整技术细节见 [full/antigravity/2026-12-03_2.38.0.md](full/antigravity/2026-12-03_2.38.0.md)。_（Electron 壳层迎来大功能版［`+23` 新文件 / `41` 修改］+ 后端 Go `language_server` rebase 大扩容［`+4.24` MB，构建 `2.38.0-4725664708952064`］；`darwin-arm` 主分析 + 六端同构建点测 + Windows 内层 PE 签名普查［`2/9` → `9/9`］；六端 GCS 入桶 `2026-12-04 07:17 UTC+8` 晚于下载页标注 `2026-12-03 14:09 UTC+8` 约 17 小时；签名仅离线解析。）_

### 核心亮点

- **官方未单列的本地 Chrome Cookie 导入栈、内置浏览器控制与桌面控制大版本（壳层 `+23` 新文件）**：`app.asar`（`1,169` → `1,192` 文件，六端逐字节一致）新增未公告的**本地 Chrome Cookie 导入栈**（`10` 文件，由 `enable-browser-chrome-cookie-import` 门控：fail-closed 个人/未登录 Chrome Stable profile 门控、活 CDP + SQLite 解密两级提取且 Windows `v20` 需活 CDP、`187` 个 `google.*` ccTLD 排除、保留 CHIPS 分区导入）、**内置浏览器按站 Cookie 管理与三层标签静音**（官方 #4、#5，严格限定 `persist:hub-browser-*`），以及**桌面控制（Computer Use）大版本**（`13` 新文件：官方未单列的 **Windows CUA 驱动脚手架**［`windowsComputerDriver.js` + C++ `agy-desktop-helper.exe`，`confinement = 0`，`enable-agy-hub-cua-windows`］、菜单栏托盘、三档应用准入与 HMAC 持久策略库、双授权 `parkedOps`、AX 快照差分及 macOS `agy-desktop-helper`［`+85%`］`AppLock`/`AgentCursor`）。
- **官方 `v2.38.0` 说明（`12` 项改进 + `22` 项修复）与后端 rebase 扩容（`+4.24` MB，RPC `371` → `379`）**：定量实锤 **Windows 安装后文件补齐签名修复**（`x64`/`arm64` 内层 PE 签名 `2/9` → `9/9` 全签），并实证 **WSL 企业代理安装修复**（`AGY_WSL_ENV_EXPORTS` + `resolveProxy`）与 **Edit/View 菜单误中修复**（`resolvePageCommandTarget`）。后端 Go `language_server` rebase 至基线 `1034952883`（六端核实 `cl/1035709027`），Connect-RPC 增至 `379`（`+12 / −5`：补齐 `AgentRemoteSession` 附件/参与者、新增 `RemoteUserCredential` 族含自带 `SetGeminiApiKey`、`GetChatskiNotificationCount`、`PreviewAgentRemoteTopicRoute`、`StreamModelResponse`，撤除 `CascadeMemory` 族等 `5` 个），包内实证定时自动化续跑、`GetOrganizationName`（`×3`）、`MDMPermissionPresetCeiling` 及 `enable-settings-search`/`enable-holiday-frost` 门控，CUA 枚举新增 `AX_KEY`/`CLICK_REF`（`19 → 21`），模型目录、`*ToolConfig`（`65`）、Electron `44.9.1` 与 `chrome-devtools-mcp` `1.12.0` 保持不变。

---

## 前序 Hub 版本：2.37.0（2026-11-30）

核心亮点见 [antigravity/2026-11-30_2.37.0.md](antigravity/2026-11-30_2.37.0.md)，完整技术细节见 [full/antigravity/2026-11-30_2.37.0.md](full/antigravity/2026-11-30_2.37.0.md)。_（Electron 壳层结束连续三版纯版本号递增，落地 MCP App 桌面视图栈与 Mendel 门控窗控；后端 Go `language_server` 为 rebase 中增量功能版，构建 `2.37.0-6712985268387840`；`darwin-arm` 主分析 + 六端同构建点测，闭合此前 Windows `x64`/`arm64` LS PE CL 缺口；签名仅离线解析 CMS 链。）_

### 核心亮点

- **官方未单列的 MCP App 桌面视图栈与 Mendel 开关窗控**：`app.asar`（`1,167` → `1,169` 文件，六端逐字节一致）新增 **`agy-mcp-app://`** 自定义 scheme 与独立 **`<webview>` guest** 视图栈替代 `SafeContentFrame` iframe（让 `figma.com` 等合作方页面可放行 `frame-ancestors agy-mcp-app:` 而不再暴露 `127.0.0.1`），配每 MCP server 独立持久 partition、bridge 页直连 JSON-RPC 中继、`16` MB / `60` 秒 TTL / 权限白名单双层钳位，对 opt-in 本地 Hub 应用自动开启且排除 SSH 窗口。同时，Windows/Linux **自定义窗控**从 CLI/env/Insiders 判定转由服务端 Mendel 开关 `enable-custom-window-controls` 控制，加载遮罩内嵌无脚本 token 校验窗控按钮。
- **后端 rebase 增量更新与官方 `v2.37.0` 说明（`4` 项改进 + `7` 项修复）对照**：Go `language_server` rebase 至基线 `1032292068`（六端全部核实为 `cl/1033035865`，`darwin-arm` `+643,632` B），Connect-RPC `372 = 372` 零增删，模型（`44`）、`*ToolConfig`（`65`）与 CUA（`19`）不变；新增 `AgentRemoteSession` 附件/参与者族原型、远程会话组织 `PermissionPreset` 天花板执法、transcript 尾部缓存（`cli-enable-transcript-mode`）及具名开关 `enable-model-selector-upgrade-prompts`。官方条目中仅**模型选择器升级提示**（开关具名）与**组织禁用 Marketplace 管理**（执法面）包内实证，**View Usage**、**拖拽链接/会话**与全部 **7 项修复**均属 Hub webapp/运行时，静态不可证。

---

## 前序 Hub 版本：2.36.0（2026-11-27）

核心亮点见 [antigravity/2026-11-27_2.36.0.md](antigravity/2026-11-27_2.36.0.md)，完整技术细节见 [full/antigravity/2026-11-27_2.36.0.md](full/antigravity/2026-11-27_2.36.0.md)。_（壳层纯版本号变更 + 后端 Go `language_server` rebase 功能更新，构建 `2.36.0-5596661662220288`；`darwin-arm` 主分析 + 六端同构建点测，首次覆盖 `windows-arm64`，Windows `x64`/`arm64` LS PE 未覆盖；签名仅离线解析 CMS 链。）_

### 核心亮点

- **壳层纯版本号递增 + 后端 rebase 功能扩容（`+34` RPC 与 RemoteControl Mesh 传输）**：`app.asar`（`1,167` 文件、`20,690,656` B，六端逐字节一致）仅 `package.json` 版本号升至 `2.36.0`。Go `language_server` rebase 至分支基线 `1030397722`（`cl/1031268331`，`darwin-arm` `−717,648` B，`strings` `+58,899 / −58,470`），新增 `+34` Connect-RPC（`338` → `372`，含新服务 `JetskiRemoteAgentProxyService` 覆盖远程智能体管理、文件/权限、Sidecar 与自动化 Trigger）、RemoteControl **Mesh** 传输（WebChannel 回退，配套 macOS `agy-desktop-rtc` `+22,592` B）、`policyguardian/sensitivity`、Proctor J1/C8 规则、Sentry Go SDK、`4` 个新具名开关及 `neonccpa` → `neondefault`（模型 `44`、`*ToolConfig` `65` 与 CUA `19` 零变化）。
- **官方 `v2.36.0` 说明（`13` 项改进 + `26` 项修复）—— 包内实证与 webapp 区分**：远程智能体云端自动化桌面授权（RPC/服务面）与 `~/.agents/skills` 自定义技能发现（`~/.gemini` 优先）获 `language_server` 静态实证；标题级 UI/策略条目（*最大化面板浮动 composer*、*Auto mode 跨仓库安全编辑*、*语音通话上下文带入*、*MCP OAuth 离线访问*、*File/Zoom 子菜单*、*子代理 LaTeX 渲染*）与 `26` 项修复主要归属远程 Hub webapp/服务端，无法从静态安装包证实。

---

## 前序 IDE 版本：Antigravity IDE 2.9.0（2026-11-25）

核心亮点见 [antigravity/2026-11-25_ide-2.9.0.md](antigravity/2026-11-25_ide-2.9.0.md)，完整技术细节见 [full/antigravity/2026-11-25_ide-2.9.0.md](full/antigravity/2026-11-25_ide-2.9.0.md)。_（`extensions/agy` `1.12.0 → 1.13.0` 全部 `5` 个文件均有实质增量［`+146.5` KB］；Code OSS `1.107.0` 基座连续四版冻结，构建号 `2.9.0-4671306730438656`，edgedl `Last-Modified` `2026-11-29`；`darwin-arm` 主分析 + `linux-x64`/`windows-x64` 核对。）_

### 核心亮点

- **键位方案选择器、标准化快捷键与查找快捷键修复**：新增 `antigravity.keybindingScheme`（`"vscode"` 默认方案 vs. `"agy"` 风格方案）、`8` 条统一命名命令（`34 → 42`）、`21 → 38` 条双方案快捷键（`+26 / −9`，`agy` 方案将原生 VS Code Settings 重绑至 `Ctrl+Alt+,` / `Cmd+Option+,`）及键位方案/原生快捷键 iframe 桥，并删除全局 `Alt+Enter` / `Alt+Shift+Enter` 步进绑定以解除对查找框与终端快捷键的抢占。
- **语音听写宿主接线、文件附加菜单与代理/认证诊断**：新增 `HostMicServer`（拉起运行时 `agy` CLI `mic-serve --addr 127.0.0.1:0` WebSocket `agy-mic.v1`、`MIN_AGY_VERSION="1.1.11"`、`agy-mic-token.` 常时鉴权；采集本体与界面位于运行时 `agy` CLI/webview）、资源管理器/编辑器标签/无选区 **Add to Antigravity Chat**、`NODE_EXTRA_CA_CERTS` / `SSL_CERT_FILE` / `NODE_USE_SYSTEM_CA` 回退传播链与加载页 **“configure server”** 按钮、`3` 条登录遥测、`ANTIGRAVITY_CLI_LOG_DIR` CLI 日志读取及 `agy/dist/extension.js` 首次实质增量（`SUPERCOMPLETE_ACCEPTED` / `TAB_JUMP_ACCEPTED`）。
- **官方未单列的 Iframe 协议大扩容（`+61` 消息 / `+13` 枚举）与官方条目核对**：同步 iframe proto（`1,848 → 1,909` 消息、`356 → 369` 枚举）新增 `GlicActuatorFrame`、`LiveVideo` 远程浏览器实时画面与输入回传、`agent_tools.proto` 子代理管理协议、视频/图像编辑区元数据及分组模型/思考档位（静态包内仅见定义）；官方 `7` 项改进 + `18` 项修复中 `4` 项改进 + `2` 项修复直接包内实证，语音宿主接线实证，`Ctrl+Alt+[` 轮次跳转键位包内未命中，其余 webview/运行时 UI 项不在静态包面内。

---

## 前序 Hub 版本：2.35.2（2026-11-25，包 `Last-Modified`）

核心亮点见 [antigravity/2026-11-25_2.35.2.md](antigravity/2026-11-25_2.35.2.md)，完整技术细节见 [full/antigravity/2026-11-25_2.35.2.md](full/antigravity/2026-11-25_2.35.2.md)。_（相对 `2.35.1` 的纯维护版，构建 `2.35.2-4585983447007232`；`darwin-arm` 主分析 + 五端同构建点测，首次覆盖 `darwin-x64` 与 `linux-arm`，Windows LS PE/CL 未覆盖；签名仅离线解析 CMS 链。）_

### 核心亮点

- **相对 `2.35.1` 的纯维护版（壳层仅版本号变更 + 后端同大小同基线重编译）**：`app.asar`（`1,167` 文件、`20,690,656` B，五端逐字节一致）相对 `2.35.1` 仅 `package.json` 版本号升至 `2.35.2`，`chrome-devtools-mcp` `1.12.0` 不变（前序 `2.35.0` / `2.35.1` 变更不归因于 `2.35.2`）。Go `language_server` 同大小重编译（mac `197,343,440` B / linux-x64 `230,003,400` B，同基线 `1027784732`，`cl/1029194470 → cl/1029311855`），RPC（`338`）、开关（`225`）、模型（`44`）、`*ToolConfig`（`65`）与 CUA（`19`）五口径零 diff，零新增语义串；macOS 四件副件同大小重编译。
- **官方独立条目「Switch models while a turn is running」属 Hub webapp，包内不可证**：既有 `2026-11-26` 快照记录的官方唯一修复归属远程 Hub webapp UI，**静态安装包无法取证**；本版未检出官方未单列的包内新能力。

---

## 前序 Hub 版本：2.35.1（2026-11-25，包 `Last-Modified`）

核心亮点见 [antigravity/2026-11-25_2.35.1.md](antigravity/2026-11-25_2.35.1.md)，完整技术细节见 [full/antigravity/2026-11-25_2.35.1.md](full/antigravity/2026-11-25_2.35.1.md)。_（两段分列对比 `2.34.0 → 2.35.0` 与 `2.35.0 → 2.35.1`，不混称归属；`darwin-arm` 主轴全量对比，配合 `linux-x64` asar/LS CL 与 `windows-x64` 内嵌 asar 核对，Windows LS PE/CL 与 `darwin-x64` 未覆盖；签名仅离线解析 CMS 链。）_

### 核心亮点

- **`2.35.0` → `2.35.1`（维护版；官方 `v2.35.1` 三条无包内静态落点）**：`app.asar`（`1,167` 文件、`20,690,656` B）相对 `2.35.0` 仅 `package.json` 版本号更新；Go `language_server` 同基线（`1027784732`）重编译（`cl/1028447422 → cl/1029194470`，`+16.5` KB），RPC（`338`）、开关（`225`）、模型（`44`）、`*ToolConfig`（`65`）与 CUA（`19`）五口径零差异，macOS 副件同大小重编译。既有 `2026-11-25` 快照记录的官方 `v2.35.1` 三条说明（重启恢复会话、插件面板自动打开、诊断上传压缩）在两段包内均**无静态落点**（属 Hub webapp/运行时侧）。
- **`2.34.0` → `2.35.0`（前序功能与重构段，不归因于 `2.35.1`）**：`2.35.0` 重组桌面壳层 `computer/`（移出 `hud`/`hudAgents`/`hudState`，新增 `customWindowControls.js`、`permissionGuide.js`、`idleProbe.js`、`appChannel.js` 及 macOS `agy-desktop-rtc`），并将 `language_server` rebase 重构（`+428` KB，`strings` `+30,776/−29,097`），新增 `agentapi` 会话管理 CLI 子命令、`AgentRemoteSession` CRUD/订阅/reaction、`ListPluginPermissionGrants`/`RevokePluginPermissionGrant`、`openai/openai_go`（`10,475` 符号）及 `enable-mcp-apps`/orchestrator/swarm 等开关，同时 RPC 面由 `380` 收缩至 `338`（而无限历史与 conversations skill 资产在包内不可证）。

---

## 前序 IDE 版本：Antigravity IDE 2.8.0（2026-11-19）

核心亮点见 [antigravity/2026-11-19_ide-2.8.0.md](antigravity/2026-11-19_ide-2.8.0.md)，完整技术细节见 [full/antigravity/2026-11-19_ide-2.8.0.md](full/antigravity/2026-11-19_ide-2.8.0.md)。_（全部代码改动集中于 `extensions/agy` `1.11.0 → 1.12.0`［`+66.9` KB］与 macOS 独有 MSAL 原生库重编译；Code OSS `1.107.0` 基座连续三版冻结，构建号 `2.8.0-6733682917113856`；`darwin-arm` 主分析 + `linux-x64`/`windows-x64` 核对。）_

### 核心亮点

- **后台周期更新检查、即刻启动与防降级保护**：新增后端周期更新检查与 **“Restart Agent Server”** 重启提示、已装后端启动期延迟检查，以及 `downgrade_skipped`、`same_version_rebuild`、`staged_promoted`、`check_deferred` 等防多窗口降级与防恢复超时重复下载保护机制。
- **远程登录端口转发、授权码回退与自定义根证书 / 代理支持**：面向 `ssh-remote`、`dev-container`、`attached-container`、`cloud-shell`、`cloud-workstations`、`codespaces` 六类远程环境新增登录端口转发与 OOB 授权码回退（扩展侧直连 `SwitchLoginToAuthCode` 指向运行时 `agy`），并新增 `antigravity.caCertificates` 与企业自定义根证书/代理配置读取。
- **会话内搜索快捷键、`+26` 桥接 Schema 与官方条目核对**：新增 Agent 面板聚焦 `Ctrl+F`（macOS `Cmd+F`）会话内搜索转发与 `+26` 个同步 webview Schema（定制解析、Harness 步骤、模型目录、内容层）；官方 `v2.8.0` `12` 条中有 `3` 条（*60s 就绪超时*、*Windows 注销恢复死循环修复*、*Windows 通知聚焦修复*）不在 IDE 静态包面内（归属运行时 `agy` CLI 或远程 webview）。

---

## 前序补丁构建（Hub）：2.32.2（2026-11-17，包 `Last-Modified`）

核心亮点见 [antigravity/2026-11-17_2.32.2.md](antigravity/2026-11-17_2.32.2.md)，完整技术细节见 [full/antigravity/2026-11-17_2.32.2.md](full/antigravity/2026-11-17_2.32.2.md)。

### 核心亮点

- **桌面壳层与内置 MCP 零功能变动的维护补丁构建**：Electron `44.9.1` 桌面壳层（`app.asar` 全量提取 `1,068` 个文件、`18,668,119` B）仅 `package.json` 版本号由 `2.32.1` 升至 `2.32.2`，随包 `chrome-devtools-mcp` `1.9.0`（`app.asar.unpacked`）零差异，完整继承下方 [2.32.1](antigravity/2026-11-14_2.32.1.md) 与 [2.32.0](antigravity/2026-11-13_2.32.0.md) 既有功能与修复。
- **后端重编译与内部遥测符号级微调**：基于官方 `darwin-arm` 双 DMG 主分析（配合 `linux-x64` 同构建及 LS 点测、`windows-x64` 点测，非三端全量提取树 diff），重编译 Go `language_server`（`cl/1021296516` → `cl/1022991777`）未检出新增 UI 话术、且静态抽取的 `9` 档 `gemini-4-*` 模型预设、`376` 条 RPC 前缀、`189` 对特性开关及 `65` 项 `*ToolConfig` 清单均无变化；仅检出内部遥测 CEL 超时函数改名及 `Shutdown` 闭包符号串变化（仅属静态重编译证据，不声称功能修复或全量放量）。

---

## 前序补丁构建（Hub）：2.32.1（2026-11-14）

核心亮点见 [antigravity/2026-11-14_2.32.1.md](antigravity/2026-11-14_2.32.1.md)，完整技术细节见 [full/antigravity/2026-11-14_2.32.1.md](full/antigravity/2026-11-14_2.32.1.md)。

### 核心亮点

- **默认模型目录新增 `Gemini 4 Hydrogen` 档位**：在内置默认模型目录中新增 **Gemini 4 Hydrogen** 的低、中、高三档推理强度预设（如 `Gemini 4 Hydrogen (High)`），与既有 `Gemini 4 Argon`、`Gemini 4 Carbon` 档位并列提供。
- **延续 `2.32.0` 全量能力的次日补丁构建**：保持 Electron `44.9.1` 桌面壳层与内置浏览器 MCP 工具集与 `2.32.0` 逐字节一致，同步更新后端核心构建，完整继承下方 [2.32.0](antigravity/2026-11-13_2.32.0.md) 全部改进与修复。

---

## 近期主版本基线（Hub）：2.32.0（2026-11-13）

核心亮点见 [antigravity/2026-11-13_2.32.0.md](antigravity/2026-11-13_2.32.0.md)，完整技术细节见 [full/antigravity/2026-11-13_2.32.0.md](full/antigravity/2026-11-13_2.32.0.md)。

### 核心亮点

- **Dynamic Workflows 动态工作流上线**：正式开放 **Dynamic Workflows**，支持智能体直接借助随包内置的独立 Python 运行时编写并编排多步骤任务与并行子代理（Subagents）工作流。
- **Everforest 亮/暗主题与提示词跳转快捷键**：在 `Settings > Appearance` 中新增低对比度护眼配色的 **Everforest Light** 与 **Everforest Dark** 主题；支持在输入框或阅读视图中通过快捷键跳转上/下一条提示词，支持在 `Settings > Shortcuts` 中绑定可选的 **Submit Prompt** 发送快捷键，并修复 Linux 下固定会话快捷键与 Chrome 标签组的冲突。
- **内置浏览器标签页隔离加固与站点兼容修复**：智能体控制的浏览器标签页中跨站子框架（Cross-site Frames）默认以未登录态加载（剥离跨站凭据），且在未经显式允许与指定前对智能体截图和页面快照保持隐藏；导航拦截范围由支付页扩展至受保护登录页；文件类型受阻的下载会通知智能体并在下载抽屉显示拦截状态；同时移除内置浏览器 User-Agent 中的 `Electron` 标识（保留 Google 登录兼容特判），解决部分外部网站拦截内置浏览器的问题。
- **授权码登录兜底、云端 GitHub 仓库克隆与交互改进**：新增浏览器自动回跳失败时复制登录链接或粘贴一次性授权码的登录方式；使用远程智能体时支持从工作区选择器将云端 GitHub 仓库克隆至本地并在应用内直接登录 PR 链接；模型选择菜单支持自适应屏幕高度并在加载失败时提供 **Refresh** 重试按钮；插件卡片与详情页直接展示 MCP Server 启动报错，权限菜单在宿主不支持终端沙箱时说明隐藏 Default / Auto 模式的原因。
- **退出残留进程清理、中日韩粗体渲染等 13 项修复与底层基建**：重写登录 Shell 环境变量读取逻辑以确保退出桌面端时正常关闭后台进程，增强设置保存对临时文件锁的容错，修复 CJK 粗体字重退化、长对话上滚卡顿、回退对话工具栏闪烁、草稿/排队消息列表扁平化、插件更新后全屏视图空白及 Google Drive `@` 提及登录；同时随包合入受实验开关门控的 SSH 远程主机栈（`--ssh-host`）、桌面控制（Computer Use）子代理插件与三层访客视图手势栈。

---

## 前序 IDE 版本：Antigravity IDE 2.7.0（发布时间未确认；构建于 2026-11-11）

核心亮点见 [antigravity/2026-11-11_ide-2.7.0.md](antigravity/2026-11-11_ide-2.7.0.md)，完整技术细节见 [full/antigravity/2026-11-11_ide-2.7.0.md](full/antigravity/2026-11-11_ide-2.7.0.md)。_（发布时间未确认；`product.json` 中的北京时间 `2026-11-11 12:46` 是构建时间，不是发布时间。）_

### 核心亮点

- **登录态感知状态栏与多窗口认证同步**：底部状态栏升级为登录态三态按钮（未登录时点击直接触发登录，已登录时展开快捷状态菜单），新增登录/登出命令、跨窗口登录态自动同步及 Google Cloud / 企业服务条款状态识别。
- **区分「当前文件」与「全部文件」差异操作及新快捷键**：将行内与并排 Diff 审阅标题明确为「当前文件」，拆出独立的「接受/拒绝全部文件改动」命令，新增新建对话、切换聊天焦点与插入终端输出命令，并细化终端 `Ctrl+L` / `Ctrl+Alt+L` 快捷键分工。
- **后台任务与录制桥接及云工作站预装 CLI 识别**：扩展智能体界面桥接以支持后台任务（`ManageTask`）、多媒体处理与浏览器录制；在 Google Cloud Workstations / Cloud Shell 中自动复用预装 `/usr/bin/agy`、支持本地服务端口冲突重试，并在一键反馈中标识 Antigravity IDE。

---

## Antigravity Desktop（Hub）2.31.2（2026-11-12）

核心亮点见 [antigravity/2026-11-12_2.31.2.md](antigravity/2026-11-12_2.31.2.md)，完整技术细节见 [full/antigravity/2026-11-12_2.31.2.md](full/antigravity/2026-11-12_2.31.2.md)。

### 核心亮点

- **内置浏览器页面级 WebMCP 工具桥接**：新增 Guest WebMCP 桥，支持在内置浏览器中发现、调用与取消由网页自身通过 Chromium WebMCP 暴露的结构化工具（不向页面注入额外脚本），仅限 HTTPS 与本地回环地址，内置 30 秒默认超时（1–120 秒范围）、64 KiB 结果上限，并自动拦截 Stripe、PayPal、Adyen、Google Pay 等支付与身份认证域名。
- **原生多智能体 Swarm 看板协同**：移除旧版单一静态模板，上线原生 Swarm 协同工具族，支持管理并行工作节点、向共享看板投递消息、按未读或提及筛选读取看板以及等待/汇合多节点任务。
- **远程 MCP 服务器直连 OAuth 登录**：新增面向 MCP 服务器的独立 OAuth 登录入口，与现有插件授权体系及 `~/.gemini/config/mcp_config.json` 本地/远程自定义 MCP 配置并存。
- **规划—执行门控、持久终端与 Notebook 执行**：新增规划模式进入/退出门控工具与焦点追踪，终端命令执行支持持久会话（跨轮次保留环境变量与 Shell 变量）及通知超时配置，并新增独立的 Jupyter Notebook 单元格编辑与运行工具。
- **本地调试端口权限加固与安全预筛**：收紧本地应用数据目录（`0700`）与浏览器调试端口文件（`0600`）访问权限，升级 Electron 桌面运行时，放宽内置浏览器 MCP 回退启动器的 Node 版本匹配，并在 30 项工具 / 43 条命令只读安全白名单旁新增轻量模型威胁预筛器（日志模式）。
