# Antigravity 最新版本改动

[English](../../full/antigravity.md) | 简体中文 · [精简版 (Highlight)](../antigravity.md) | **完整详情 (Full Detail)**

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）技术版本索引（覆盖 **Antigravity Desktop / Hub `2.42.0`** 与 **Antigravity IDE `2.10.0`** 两条独立桌面产品线）见 [antigravity/README.md](antigravity/README.md)。

## Antigravity Desktop（Hub）2.42.0（2026-12-17）

详细改动见 [antigravity/2026-12-17_2.42.0.md](antigravity/2026-12-17_2.42.0.md)。

- **Electron 壳层 —— CUA 架构重构、`scriptJail` 加固与 `browserEngine/` 撤除（`1,194 → 1,203` 文件；`+14` 新 / `−5` 删 / `56` 改）**
  - `app.asar`（`7,675,748 → 8,260,069` B［`+584,321` B］，SHA-256 `e1544160… → bbf8e02c…`，六端逐字节一致，提取 `du -sb` `22,440,777 → 23,018,662` B［`+577,885` B］；`node_modules/`［`20` 目录］、Electron `44.9.1`、`app-update.yml`、`default_app.asar`、`icon.ico` 内容与 `chrome-devtools-mcp` `1.12.0` 不变）新增 `intentFacade.js`/`intentMediator.js`/`intentPolicy.js`（合计 `167,135` B —— 13 动词纯后台 `Two-Mode API`，`#16934`，`script_contract_version = 2`）、`occludedFreezePolicy.js`（`7,317` B，`E1_SOURCE_OCCLUDED_FROZEN` 的 Route-1 升级策略），以及 OS 无关的 `desktopHelperContract.js` + `desktopHelperDriver.js`（`105,640` B，对接 `agy-desktop-helper serve` JSON-lines stdio）替代被删的 `macComputerDriver.js`（`79,992` B）与 `windowsComputerDriver.js`（`25,076` B）；另增 `appIconCache.js`、`appIconFormat.js`、`appIdCodec.js`、`browserDeniedNotice.js` 与 `ComputerAxBaseline`/`ComputerFailedOp` proto（`computerActuatorHandler.js` `+82,294` B、`host.js` `+22,192` B、`scriptMediator.js` `+16,516` B、`rtcSender.js` `+16,043` B、`fgStage.js` `+12,212` B）。
  - 加固 `scriptJail`（`scriptJail.js` `+31,800` B + `scriptJailLockdown.js` `9,148` B + 双 `scriptJailRunner.js` `3,109`/`28,284` B —— 与修复 #21 推断关联），扩容预览/上传（`previewManager.js` `+40,311` B、`localPreviewPort.js` `8,447` B、`preload.js` `+17,959` B、`webviewUploadValidation.js` `+130` B）与浏览器安全（`guestNetworkSanitizer.js` `+30,355` B、`wcvZOrderController.js` 粘贴快捷键无条件拦截、`wcvBrowserRegistry.js` `+1,696` B），并整体删除 `dist/browserEngine/`（`3` 件，`18,179` B；`main.js` 引用清零）。macOS 离线 Mach-O 核验 `10` 件非 LS 原生件确认 `7/10` 仅同构建重签（`Antigravity`、`Electron Framework`、`4` 个 Helper、`cable_ble_scanner`）、`3/10` 真实重编译（`agy-desktop-helper` `+1,605,216` B / `+24.1%`、`agy-desktop-script` `+49,248` B / `+30.1%`、`agy-desktop-rtc` `+16,080` B / `+0.1%` 且 `__TEXT` 变化）；Windows 离线 PE 普查确认 `windows-x64` `11/11` 全签（`agy-desktop-helper.exe` `+1,532,928` B / `+72.0%`、`agy-desktop-rtc.exe` `+31,232` B / `+0.2%`）、`windows-arm64` `9/9` 全签（仍无 helper/RTC）。
- **Go `language_server` rebase（`2.42.0-6194469217894400`，`cl/1047352452`，基线 `1043649421 → 1046641005`，`darwin-arm` `+11.66` MB）**
  - 连续八版全六端同构建核实（`darwin-arm` `228,630,976` B `+11,659,840` B、`darwin-x64` `240,057,520` B `+12,074,864` B、`linux-x64` `280,519,656` B `+12,537,856` B、`linux-arm` `263,934,952` B `+12,189,696` B、`windows-x64` `251,691,160` B `+12,348,928` B、`windows-arm64` `236,017,304` B `+11,829,248` B；六端构建窗口 `2026-12-17 11:53:15–12:35:51 PST` / `19:53:15–20:35:51 UTC`，`darwin-arm` epoch `1797537967`）：`google3/` 符号路径差集 `+12,030 / −3,024`，含 `go_lsp_dev` `v0 → v1`（`+3,811 / −349`）、`golang/zap` 退役（`−762 / +0`）、`segmentio/encoding` JSON `−251`、`openai_go v3` `+344`、`policyguardian` → `policyguardian_core`（`+385` 相对 `−396`/`−84`）及 `cortex/ext/plugins/computer` `+422`（`computerpb` `+60`）。Connect-RPC 扩至 **`415 → 426`（`+11 / −0`）**：`8` 项 RemoteControl 配对/会话 RPC + `3` 项 NUX/输入建议 RPC（`SubscribeToNuxes`、`DismissNuxEvent`、`GetSuggestedUserInput`）。
  - **开关、模型、官方 `38` 条对照与 feed-only `2.41.3`**：Mendel 前缀开关 `135 → 136`（`+enable-browser-site-data-controls` + vault/银行域清单）；kebab 键 `604 → 609`（`+5`，含 `computer-subagent-default-model`）；CUA 枚举 `26 → 28`（`+KEY_DOWN`/`+KEY_UP`）；模型串新增独立 `gemini-helium-medium`（原始 `−gemini-3-flash`/`+gemini-3-flashvideo`、`+gemini-credentials`、`+gemini-pluginprocess` 系 `.rodata` 粘连 / `gemini-credentials.json` 噪声）；`*ToolConfig` 维持 `66 = 66` 名称（引用 `924 → 937`，`+13`）；`*.proto` 新增 `command_signal`、`schedule_signal`、`schedule_task`、`task_actor`、`lsp`、`search_compliance_capability_exemption`；主要主题增量 `remotecontrol` `+1,243`、`computer` `+661`、`pairing` `+402`、`nux` `+232`、`automation` `+164`、`sensitivity` `−88`。对照 `/api/changelog-details/hub.json`（`17` 项改进 + `21` 项修复）：双落点 `1` 条（改进 #8）、LS 落点 `2` 条（改进 #13、修复 #12）、壳层面级 `4` 条（改进 #2、#3、#7、修复 #21）。GCS 入桶（`2026-12-17 21:42:40–21:43:16 GMT` / `2026-12-18 05:42:40–05:43:16 UTC+8`）与下载页发布时刻逐秒吻合；feed-only **`2.41.3`**（`4519145484713984`，`releases["2.41.3"] = null`，`darwin-arm` `258,018,533` B @ `20:06:10 GMT`）位列 feed 次位（仅 HEAD/range 探测未下载）；`2.41.0` 在 feed 与 changelog 两处维持无独立存在。

---

## 前序 Hub 版本：2.41.2（2026-12-15）

详细改动见 [antigravity/2026-12-15_2.41.2.md](antigravity/2026-12-15_2.41.2.md)。

- **第六个纯版本号 Electron 壳层（`1,194` 文件，仅 `package.json` 版本行）与 macOS/Windows 签名核验**
  - `app.asar`（`7,675,748` B［相对 `2.41.1` `±0` B］，SHA-256 `e9b27e45… → e1544160…`，两版均六端逐字节一致，提取 `22,440,777` B［`±0`］；`dist/`［`93` 顶层 JS］、`node_modules/`［`20` 顶层目录］、Electron `44.9.1`、`app-update.yml`、`default_app.asar`、`app.asar.unpacked/icon.ico` 与 `chrome-devtools-mcp` `1.12.0` 均不变）唯一差异为 `package.json` `"version": "2.41.1" → "2.41.2"`。macOS 除 LS 外全部**十个**原生件（`Antigravity`、`Electron Framework`、`4` 个 Helper app 可执行件与 `bin/` 四副件）离线 Mach-O 核验 `LC_UUID` 与 `__TEXT` 哈希双一致（仅捆绑期重签名）；Windows 离线 PE 普查确认 `windows-x64` 内层应用 PE `11/11` 全签（`9` 件 Google LLC/DigiCert 每版轮换 + `2` 件微软运行库 `d3dcompiler_47.dll`/`dxil.dll` 跨版全同）与 `windows-arm64` `9/9` 全签（仍无 `agy-desktop-helper.exe`/`agy-desktop-rtc.exe`）。
- **同分支 Go `language_server` 移除 Clearcut 失效路径（`2.41.2-6477684595884032`，`cl/1045694864`，基线 `1043649421` 未 rebase，`darwin-arm` `−32` B）与全量注册表冻结**
  - 连续七版全六端核实 `cl/1045694864`（`darwin-arm` `216,971,136` B `−32` B、`darwin-x64` `227,982,656` B `−4,144` B、`linux-x64` `267,981,800` B `−4,096` B、`linux-arm` `251,745,256` B `±0` B［连续第二版同大小重编译，SHA-256 与 CL 切换］、`windows-x64` `239,342,232` B `−4,096` B、`windows-arm64` `224,188,056` B `−4,096` B；六端构建窗口 `2026-12-15 20:16:34–20:47:15 PST` / `2026-12-16 04:16:34–04:47:15 UTC`，`darwin-arm` epoch `1797396435`）：`google3/` 符号路径全集差集仅为 **`+0 / −5`**（`213,845 → 213,840`），移除 `(*CodeAssistClient).InvalidateClearcutOAuthToken`（含 `.deferwrap1`、`.func1`）、`(*CodeAssistClient).suppressClearcutInvalidation` 与 `language_server.setUpClients.func3`，同步消失 `Suppressing Clearcut OAuth token invalidation for credential epoch %d after post-refresh HTTP 401` 与 `#clearcutInvalidationSuppressedEpoch`（`Clearcut` `119 → 112`、小写 `clearcut` `262 → 261`，**零新增完整句**；`"Authentication expired"` 两版各保持 `1` 命中不变）。
  - **唯一 `Fixes (1)` 文案、零漂移与 `2.41.0` changelog 撤除**：官方 `/api/changelog-details/hub.json` 返回 *“Fixed an issue that could cause unexpected \"Authentication expired\" errors and sign-outs during active sessions.”*（与移除失效路径的因果对应属高置信推断）；Connect-RPC（`415 = 415`）、Mendel 前缀开关（`135 = 135`）、引号 kebab 键（`604 = 604`）、CUA 枚举（`26 = 26`，连续第七版）、`*ToolConfig`（`66 = 66` 含计数）、`*.proto`（`741 = 741`）与模型（`34 = 34`）逐字节全等（七口径均先对 `2.41.1` 重生成并复现一致），十五项主题 `14/15` 全 `±0`、仅 `credential` `1,999 → 1,998`（`−1`）；六端 GCS 入桶（`2026-12-16 06:33:02–06:33:30 GMT` / `14:33:02–14:33:30 UTC+8`）与下载页发布时刻逐秒吻合（比 changelog 日期 `December 15` 晚一天）；`v2.41.0` 独立条目已从 changelog 页撤除（`releases["2.41.0"] = null`）并并入 `v2.41.1`（`13` 项改进 + `26` 项修复），releases feed 亦维持 `2.41.0` 撤下（`2.41.2` / `2.41.1` / `2.40.1`）。

---

## 前序 Hub 版本：2.41.1（2026-12-15）

详细改动见 [antigravity/2026-12-15_2.41.1.md](antigravity/2026-12-15_2.41.1.md)。

- **第五个纯版本号 Electron 壳层（`1,194` 文件，仅 `package.json` 版本行）与 macOS/Windows 签名核验**
  - `app.asar`（`7,675,748` B［相对 `2.41.0` `±0` B］，SHA-256 `e74906a2… → e9b27e45…`，两版均六端逐字节一致，提取 `22,440,777` B［`±0`］；Electron `44.9.1`、`app-update.yml`、`default_app.asar`、`node_modules/` 与 `chrome-devtools-mcp` `1.12.0` 均不变）唯一差异为 `package.json` `"version": "2.41.0" → "2.41.1"`。macOS 除 LS 外全部九个原生件离线 Mach-O 核验 `LC_UUID` 与 `__TEXT` 哈希双一致（仅捆绑期重签名）；Windows 离线 PE 普查确认 `windows-x64` 内层应用 PE `11/11` 全签（`9` 件 Google LLC/DigiCert 每版轮换含 `resources/elevate.exe` 与 `2.41.0` 新增的 `agy-desktop-rtc.exe` + `2` 件微软运行库跨版全同）与 `windows-arm64` `9/9` 全签（仍无 `agy-desktop-helper.exe`/`agy-desktop-rtc.exe`）。
- **同分支 Go `language_server` 写路径补丁重落（`2.41.1-6030960702128128`，`cl/1044616450`，基线 `1043649421` 未 rebase，`darwin-arm` `+64` B）与全量注册表冻结**
  - 连续六版全六端核实 `cl/1044616450`（`darwin-arm` `216,971,168` B `+64` B、`darwin-x64` `227,986,800` B `+12,432` B、`linux-x64` `267,985,896` B `+12,288` B、`linux-arm` `251,745,256` B `±0` B［同大小重编译，SHA-256 与 CL 切换］、`windows-x64` `239,346,328` B `+12,800` B、`windows-arm64` `224,192,152` B `+12,288` B；`Built on Dec 14 2026 18:44:40` PST / epoch `1797302680`）：`google3/` 符号路径全集差集（`+8 / −1`，`213,838 → 213,845`）**与 `2.40.0 → 2.40.1` 逐行完全一致**且全部八项新增在 `2.41.0` 中均为 `0` 命中（`taskLogWriter` `flush`/`hasOutput`/`trimPendingErrorBuffer` + `splitCompleteUTF8Bytes` + `BattleModeFS.AppendFile`；`dbtrajectory.buildStepOnConflict` + `stepIndexKey` + 两条 SQL 断言 `LENGTH(steps.%s) IS NOT LENGTH(excluded.%s)` / `steps.%s IS NOT excluded.%s` + `saveStepToDB`/`TruncateSteps` deferwrap，移除 `Close.deferwrap1`）。
  - **官方 `Fixes (2)` 全文取得、零漂移与 `2.41.0` feed 撤下**：官方 `/api/changelog-details/hub.json` 取得 `v2.41.1` 两条修复全文（及近乎逐字同题的 `v2.40.1` 两条），三线互证跨分支重落；Connect-RPC（`415 = 415`）、Mendel 前缀开关（`135 = 135`）、引号 kebab 键（`604 = 604`）、CUA 枚举（`26 = 26`）、`*ToolConfig`（`66 = 66`）、`*.proto`（`741 = 741`）、模型（`34 = 34`）与十五项追踪主题计数（全 `±0`）全部冻结；六端 GCS 入桶（`2026-12-15 12:50:56–12:51:32 UTC+8`）与下载页发布时刻逐秒吻合；中间版 `2.41.0`（`4809739280973824` —— 详页另列边界备档：壳层 `45` 改 / `3` 删撤除 `certTrust.js`/`pinnedLsCert.js`/`testCerts.js`、LS `+8,050,000` B rebase `RPC 397 → 415`、macOS 三副件重编译、`windows-x64` 首次随包 `agy-desktop-rtc.exe`）在发布不足 17 小时后已从 releases feed 撤下。

---

## 前序 Hub 版本：2.40.1（2026-12-14）

详细改动见 [antigravity/2026-12-14_2.40.1.md](antigravity/2026-12-14_2.40.1.md)。

- **第四个纯版本号 Electron 壳层（`1,197` 文件，仅 `package.json` 版本行）与 macOS 同构建重签名**
  - `app.asar`（`7,635,095` B［`±0` B］，SHA-256 `2b9919d7… → 83737eca…`，六端逐字节一致，提取 `21,772,668` B［`±0`］；Electron `44.9.1`、`app-update.yml`、`node_modules/` 与 `chrome-devtools-mcp` `1.12.0` 均不变）唯一差异为 `package.json` `"version": "2.40.0" → "2.40.1"`，`2.40.0` 全部壳层功能面逐字节冻结。macOS 除 LS 外八个原生件离线 Mach-O 核验 `LC_UUID` 与 `__TEXT` 哈希双一致（仅捆绑期重签名；Helper `Info.plist` 仅变 `CFBundleVersion`）；Windows 离线 PE 普查维持 `windows-x64` 内层应用 PE `10/10` 全签（`8` 件 Google LLC/DigiCert 每版轮换 + `2` 件微软运行库跨版全同）与 `windows-arm64` 核心件 `3/3` 全签（仍无 `agy-desktop-helper.exe`）。
- **同分支 Go `language_server` 写路径补丁（`2.40.1-4785096906113024`，`cl/1044234510`，基线 `1040617935` 未 rebase，`darwin-arm` `+16,464` B）与全量注册表冻结**
  - 连续五版全六端核实 `cl/1044234510`（`darwin-arm` `208,921,104` B `+16,464` B、`darwin-x64` `219,418,960` B `+8,320` B、`linux-x64` `250,876,928` B `+12,288` B、`linux-arm` `235,557,888` B `+65,536` B、`windows-x64` `230,508,696` B `+12,800` B、`windows-arm64` `215,897,240` B `+12,288` B；`Built on Dec 14 2026 10:54:07` PST / epoch `1797274447`）：`google3/` 符号路径全集差集（`+8 / −1`，`208,528 → 208,535`）全部落在三面写路径，逐句呼应官方 `v2.40.1` 摘要（*“active sessions and long-running background commands”*）：**`taskLogWriter`**（`flush`/`hasOutput`/`trimPendingErrorBuffer` + `splitCompleteUTF8Bytes`）、**`dbtrajectory`**（`buildStepOnConflict` + `stepIndexKey` + SQL 断言 `LENGTH(steps.%s) IS NOT LENGTH(excluded.%s)` + `saveStepToDB`/`TruncateSteps` deferwrap，移除 `Close.deferwrap1`）及 **`BattleModeFS.AppendFile`**。
  - **零未公告功能漂移与覆盖说明**：Connect-RPC（`397 = 397`）、Mendel 前缀开关（`135 = 135`）、引号 kebab 键（`601 = 601`）、CUA 枚举（`26 = 26`）、`*ToolConfig`（`67 = 67`，消息式 `55` 连续九版冻结）、`*.proto` 文件集（`731 = 731`）与十五项追踪主题计数（全 `±0`）全部冻结；六端 GCS 入桶（`2026-12-15 04:23:58–04:24:27 UTC+8`）与下载页发布时刻逐秒吻合；懒加载 `Fixes (2)` 逐条文案静态不可得，releases feed 已列的 `2.41.0`（无 changelog 条目）不在本版范围。

---

## 前序 Hub 版本：2.40.0（2026-12-11）

详细改动见 [antigravity/2026-12-11_2.40.0.md](antigravity/2026-12-11_2.40.0.md)。

- **本地链路迁移、证书信任持久化、浏览器 `WebContentsView` 与桌面控制第五轮扩容（`1,194 → 1,197` 文件；`+3` 新文件 / `53` 修改）**
  - `app.asar`（`7,635,095` B［`+297,204` B］，SHA-256 `5648860b… → 2b9919d7…`，六端逐字节一致，提取 `21,772,668` B［`+296,424` B］；`chrome-devtools-mcp` `1.12.0` 不变）将 Hub `WINDOW_ORIGIN` 与 `mendelFlagSync.js` 迁至明文 `http://127.0.0.1`（`--http_server_port`、双模式 `HTTP_PORT_PATTERN`/`HTTPS_PORT_PATTERN`，主进程 `ActuatorService` 暂留 TLS 配新 `dist/actuator/rendererProxy.js`［`403` 行］），并撤除 `setupLocalCertTrust` 改以 `dist/certTrust.js`（`94` 行，按 session 持久化 `setPersistentCertificateVerifyProc` + `main.js` `child-process-gone` `NetworkService` 重启重绑——实锤官方修复 #24）；完成 `<webview>` → `WebContentsView` 迁移（`isAllowedWebviewContents` 拒 `webview`、`ipcHandlers.js` `assertMainFrameSender`/`resolveMainFrameOwnedGuest`）并落地 `antigravity://` 应用内深链与宿主聚焦（修复 #23）；`remoteManager.js` 落地远端 SSH 旧 server 自动重启升级（`isNewerRelease` → 单次 `replace`，attach-only 报 `SERVER_TOO_OLD`——改进 #9）并撤除 `sshConnection.remoteActivity()`。
  - 官方未单列的第五轮 CUA 扩容新增 `resolve_apps`（`app_precheck`、`ComputerResolvedApp`/`ComputerRunningAppCandidate`）、`OPEN_FILE`（拒收 Finder）、`MENU`（`ax_menu`）、`middle_click`/`triple_click`/`hold_ms`（`0..5000` ms）与悬停遮挡重试、`0` ms `fg_restore`、Insiders 免重启实时 `syncComputerUseRegistration()`、纯内存会话域 `dist/desktopHost/finalScreenshots.js`（`683` 行 + `openFinishedApp`）、helper 预热、H.264 SPS level / 多查看器能力协商（`rtcSender.js`/`previewManager.js`）、`HARD_DENIED_SYSTEM_UTILITY_BUNDLE_IDS`、macOS `agy-desktop-helper` `+59.0%`（`5,846,784` B）与 `agy-desktop-rtc` `+39.9%`（`14,871,104` B），并**首次在 `windows-x64` `resources/bin/` 随包分发已签名的 `agy-desktop-helper.exe`（`657,560` B）**（复测 `2.38.0`/`2.39.0` 均无；`windows-arm64` 仍无）。
- **Go `language_server` rebase（`2.40.0-5902526466359296`，`cl/1042482837`，基线 `1040617935`，`+4.50` MB）—— 背景记忆整理器与六端同构建核验**
  - `language_server`（`darwin-arm` `208,904,640` B `+4,503,728` B、`darwin-x64` `219,410,640` B、`linux-x64` `250,864,640` B、`linux-arm` `235,492,352` B、`windows-x64` `230,495,896` B、`windows-arm64` `215,884,952` B；`strings` `+40,197 / −38,954`）连续四版全六端核实 `cl/1042482837`：按唯一 `_Handler` 标记核实 Connect-RPC **`379 → 397`（净 `+18 / −0`）**：`5` 项 `NativeMemory` RPC（`List`/`Get`/`Put`/`Delete`/`Clear`）、`9` 项远程智能体管理/在线状态/邀请/成员/头像/配额 RPC、`2` 项远程插件令牌/会话 RPC（`GetRemotePluginAccessToken`、`ValidateRemotePluginSession`）、`SetProjectArchived` 与 `PingPromptCache`。
  - 落地未公告的**自主背景记忆整理器**（`memory` `+781`、`NativeMemory` `19 → 269`：`MEMORY.md`/`preferences.md`/`topics/<slug>.md`、`memory_{read,write,search,delete}`、`finish_consolidation`、`>40%/45%` anti-wipeout 保护、`knowledge/archive/`）、`AdminControls`（`+257`，远程预设天花板 + MDM 消费者登录禁逐出）、`BlockedSkills`、Claude 前缀优先提示词缓存（`claude-cache-prefix-first`）、Swarm AI credits 配额控制、CUA 枚举 `22 → 26` 与 `+5 / −1` Mendel 前缀开关（`131 → 135`：具名化 `enable-feedback-slash-command`/`enable-move-conversation-to-project`，收编 `enable-agy-hub-cua-fg-screen-indicator`，新增 `enable-agent-plugins-spec-1-1`/`enable-image-gen-delight`，撤出 `enable-inline-personal-whisper`）。消息式 `*ToolConfig`（`55 = 55`，八连冻结）与模型目录不变；Windows PE 离线普查确认 `x64` 内层 `10/10` 全签、`arm64` 核心件 `3/3` 全签；六端 GCS 入桶（`2026-12-12 08:07:33–08:08:06 UTC+8`）与下载页发布时刻逐秒吻合。

---

## 前序 Hub 版本：2.39.0（2026-12-08）

详细改动见 [antigravity/2026-12-08_2.39.0.md](antigravity/2026-12-08_2.39.0.md)。

- **桌面控制壳层连续第四轮扩容（`1,192 → 1,194` 文件；`+2` 新文件 / `33` 修改）+ `Save Image`、Windows `icon.ico` 与 Unified Login scope**
  - `app.asar`（`7,337,891` B［`+99,992` B］，SHA-256 `2c503f76… → 5648860b…`，六端逐字节一致，提取 `21,476,244` B［`+283,759` B］；`chrome-devtools-mcp` `1.12.0` 不变）新增 `dist/computer/fgStage.js`（`264` 行：前台 Side-by-Side Stage `38/62` 平铺 + `windowState.js` transient bounds 保护）、`fg-screen-indicator`、默认开 `bg-passthrough`（kill-switch 放行后台锁窗用户输入）、`bg-permissive`、`gate.js` + `mendelFlagSync.js` `parseMendelKillSwitchFlag` 将 `enable-agy-hub-cua-{tray,bg-input,ax-diff}` 升至 Insiders 默认开、`ax_type`（`MAX_AX_TYPE_RUNES = 1500`）+ 混合定位（`ref` XOR `app`）+ `drag` 路点（`32`，唯一新 proto `ComputerPoint`）+ 免截图 `pureRefDrag`、Safari/Orion Web App 硬拒（`appTiers.js`）及 macOS `agy-desktop-helper` `+53.2%`（`2,399,664 → 3,676,544` B）。
  - 实证官方 **`Save Image`**（`webviewBrowser.js` URL 白名单/`strict-origin` Referer/`data:image/` `≤20` MB/`30` 秒归因 + `webviewDownloadRouting.js` `11` 种 MIME 补扩展名 + `webview:download-image` IPC）与 **Windows 多 DPI 图标与托盘修复**（新增 `icon.ico`［`app.asar` + unpacked］、`tray.js`/`ideInstall/wizard.js` 改走 `getAppIconPath()`、`destroyTray`/`syncTray`/`lastAgentCount`）；另增 `app:relaunch`（`restartServerForWindow`）与未公告 Unified Google Login scope `https://www.googleapis.com/auth/flexible-api`（`scopeSets.some(...)`）。
- **Go `language_server` rebase（`2.39.0-6460267027103744`，`cl/1038497264`，基线 `1037708544`，`+2.89` MB）与六端同构建核验（Win 内层 `9/9` 全签维持）**
  - `language_server`（`darwin-arm` `204,400,912` B `+2,890,496` B、`darwin-x64` `213,268,128` B、`linux-x64` `245,199,848` B、`linux-arm` `230,577,128` B、`windows-x64` `223,221,400` B、`windows-arm64` `211,249,304` B；`strings` `+24,600 / −14,465`）连续三版全六端核实 `cl/1038497264`：Connect-RPC 净 `+1`（`379 → 380`：`SetDefaultRemotePlugin`，基名归一化排除 `11` 对粘连重排后零撤除），真开关键 `+19 / −0`（`134 → 153`：`5` 个 fork 开关、`enable-sidebar-redesign`、`consolidate-permission-presets`、`4` 个远程工具开关、`3` 个未公告开关及首次收编的 `5` 个壳层 CUA/窗控开关；`allow-experimental-monitors` 撤 `: true`），落地 fork 全链（worktree/`jj`/子代理安全提示）、`gemini_api_key_*` 遥测 + `commit_message` 路由、`OTEL_*`/`ANTIGRAVITY_OTEL_*` 导出、`hooks.json` 校验、`mcp_allowlist`、`RemoteControlCache`（`remotecontrol` `+485`）、Swarm 数据面（`+170`）、`AGY_LLM_GATEWAY_EXTRA_MODELS` 与 CUA `COMPUTER_ACTION_TYPE_AX_TYPE`（`21 → 22`）。
  - **未公告撤除、签名与发布时间**：撤除 `gemini-4-hydrogen-sonar`（`1 → 0`），`policyguardian`（`−101`）与 `monitor`（`−86`）首现收缩，`*ToolConfig`（`65`，七连冻结）与其余模型目录冻结；Windows 内层 PE 离线 Authenticode 普查维持 `x64`/`arm64` 双端 `9/9` 全签（仅离线解析、不验链）；六端 GCS 入桶（`2026-12-08 09:47:49–09:48:15 UTC+8`）与下载页发布时刻逐秒吻合。

---

## Antigravity IDE 2.10.0（2026-12-04）

详细改动见 [antigravity/2026-12-04_ide-2.10.0.md](antigravity/2026-12-04_ide-2.10.0.md)。

- **`extensions/agy` `1.13.0` → `1.14.0`（`5` 文件，`+798,711` B）与五连版冻结基座（`2.10.0-5643617398816768`，edgedl `Last-Modified` `2026-12-05 10:09 UTC+8`）**
  - 跨 `darwin-arm`（主分析）、`linux-x64` 与 `windows-x64`（Code OSS `1.107.0` / `commit: e7125479` / `languageServerCL: 1036620296` / Electron `39.2.3`），全部业务代码改动仍集中于 `extensions/agy`：`vscode/extension.js`（`+771,538` B，创 IDE 线单文件最大增量，标识符型字面量 `+128 / −6`，整库引入 JSZip + zlib/pako）、`bridge.js`（`+22,965` B）、`ThirdPartyNotices.txt`（`+3,460` B，首次实质改动新增 JSZip/zlib/pako 许可）、`package.json`（`+308` B）与 `loading_bridge.js`（`+440` B，纯压缩器变量改名）；`dist/extension.js` 回归纯 sourcemap 差异，`out/`（`27` 文件）、`out/jetskiAgent/main.js`（`11,837,046` B，剥注释 `b674d91f…`，连续五版）、`3` 个内联 LS `FileDescriptorProto` blob（`351` 方法，连续四版）、`agy/package.json.patch` 与 `node_modules` JS 面继续冻结（macOS `15` 件原生差异为 `__LINKEDIT` 重链接/重签且 `__TEXT` 未变，Windows `19` 原生件 + `5` MSBuild 工程件 + `microsoft-authentication` 为执行 ID `5643617398816768` 重编译［`23` 文件命中］，Linux `node_modules` 零差异）。
- **Download Logs 全链、未公告 `serverArgs` 加固、诊断遥测与 `+13` 消息 / `+9` 枚举**
  - 新增 `antigravity.downloadLogs`（命令 `42 → 43`，Help 子菜单 `2_help@1`）配 JSZip 归档（`extension.log` + `ANTIGRAVITY_CLI_LOG_DIR` CLI 磁盘日志 + `GetConsoleLogs` iframe RPC webview 控制台日志、`40+` 处脱敏引用、`download_logs` 遥测）；为 `antigravity.serverArgs` 新增 `"scope": "machine"`（仅 User / Remote machine 生效、忽略 Workspace/Folder）；新增 `feedback.provide`（同版本 24h 去重）与 `view_request`/`stalledView` 卡顿遥测。
  - `31` 个内嵌 per-file iframe `FileDescriptorProto` blob 中 `13` 个字节变化（`8` 个类型集变化，文件集保持 `31` 个不变：`1,909 → 1,922` 消息［`+13`］、`369 → 378` 枚举［`+9`］）：新增 `GetConsoleLogsRequest/Response`、PolicyGuardian 敏感度/技能扫描/覆盖执法枚举、`CustomizationScope` / `ResolvedCustomSkill` / `ResolvedCustomSubagent`、`CliSettings` / `CliAgentMode`、`RunCommandToolConfig.{EnvEntry,SandboxProxy.Rpc}`、`CitationConfig`、`PluginThemeWallpaper(s)`、`X20DirectorySnapshot`、`ElicitationResultStep.Outcome`（退役 `SystemInputStep.ClearAt` 与 `ChatExperimentStatus`）、`AudioTiming`、`VideoOptions.AdaptiveFrameSamplingOptions` 及 `jetbox_state_pb.DictationLanguagesConfig`。
- **官方 `v2.10.0` 说明（`6` 项改进 + `24` 项修复）核对**
  - 仅头条 **Download Logs for Support** 获全链包内实证；**Subagent Launch Grouping**、**Provide Feedback Reliability** 与 **Voice Dictation Endings** 具静态线索，**Editor Comment Delivery** 具弱旁证，其余 `4` 项改进与 `21` 项 webview 滚动/渲染修复位于远程加载的 webview/运行时侧，不在静态安装包面内。

---

## 前序 Hub 版本：2.38.0（2026-12-03）

详细改动见 [antigravity/2026-12-03_2.38.0.md](antigravity/2026-12-03_2.38.0.md)。

- **Electron 壳层大功能版本（`1,169 → 1,192` 文件；`+23` 新文件 / `41` 修改）—— Chrome Cookie 导入栈、浏览器控制与桌面控制大版本**
  - `app.asar`（`7,237,899` B［`+477,834` B］，SHA-256 `7781b2aa… → 2c503f76…`，六端逐字节一致，提取 `21,192,485` B［`+471,834` B］；`chrome-devtools-mcp` `1.12.0` 不变）新增未公告的 `10` 文件**本地 Chrome Cookie 导入栈**（`chromeCookie{Cdp,Decrypt,Importer,ImportIpc,Sqlite,Writer}.js`、`chromePaths.js`、`chromeProfileGate.js`、`siteSuffixes.js`、`webviewCookieSites.js`；Mendel 开关 `enable-browser-chrome-cookie-import`，fail-closed 个人/未登录 Chrome Stable profile 门控、活 CDP + SQLite 解密且 Windows `v20` 需活 CDP、`187` 个 `google.*` ccTLD 排除、保留 CHIPS 导入），并实证官方 `webviewCookieSites.js`（`persist:hub-browser-*` 按站列/删/清空）与 `wcvBrowserRegistry.js` 三层标签静音模型。
  - 新增 `13` 个桌面控制文件（`computer/{actuatorGrants,appConsent,appPolicyHooks,appPolicyStore,appTiers,computerTray,desktopTrayController,windowsComputerDriver}.js`、`computerActuator/{appAdmission,axDiff,parkedOps}.js`、`desktopHost/{agentCursor,appLock}.js`）：首次落地官方未单列的 **Windows CUA 脚手架**（C++ 原型 `agy-desktop-helper.exe`、`enable-agy-hub-cua-windows`、`confinement = 0` 全拒返回 `CONFINEMENT_OUTDATED`）、菜单栏托盘（`enable-agy-hub-cua-tray`）、三档应用准入 + HMAC-SHA256 `safeStorage` 持久策略库 + 一次性同意卡、双授权 `parkedOps`、AX 快照差分（`enable-agy-hub-cua-ax-diff`）及 macOS `agy-desktop-helper`（`1,296,608 → 2,399,664` B，`+85%`）`AppLock`/`AgentCursor`；同步实证官方 WSL 代理修复（`wsl.js` `+407` 行、`AGY_WSL_ENV_EXPORTS` + `resolveProxy`）与 Edit/View 菜单误中修复（`menu.js` `resolvePageCommandTarget`）。
- **Go `language_server` rebase 大功能版（`2.38.0-4725664708952064`，`cl/1035709027`，基线 `1034952883`，`+4.24` MB）与 Windows 内层 PE 全签定量实锤**
  - `language_server`（`darwin-arm` `201,510,416` B `+4,240,992` B、`darwin-x64` `210,167,104` B、`linux-x64` `241,951,720` B `+4,808,968` B、`linux-arm` `227,562,472` B `+4,522,248` B、`windows-x64` `219,926,168` B、`windows-arm64` `208,195,224` B；`strings` `+34,222 / −16,104`）六端均核实为 `cl/1035709027`：Connect-RPC 增至 `379`（`371 → 379`，`+12 / −5`：补齐 `AgentRemoteSession` 附件/参与者、新增 `RemoteUserCredential` 族含 `SetGeminiApiKey`/`GetGeminiApiKeyStatus`、`GetChatskiNotificationCount`、`PreviewAgentRemoteTopicRoute`、`StreamModelResponse`，撤除 `GetCascadeMemories`/`DeleteCascadeMemory`/`GetAllCustomAgentConfigs`/`SendAllQueuedMessages`/`SendStepsToBackground`），真开关键 `+6 / −1`（含 `enable-holiday-frost`、`enable-settings-search` 及 `enable-command-assessor → disable-command-assessor` 换极改名），CUA 枚举 `19 → 21`（`AX_KEY`、`CLICK_REF`），并实证自动化同会话续跑、`GetOrganizationName`（`×3`）与 `MDMPermissionPresetCeiling`，模型目录与 `*ToolConfig`（`65`）保持冻结。
  - **Windows 内层 PE 签名（`2/9` → `9/9`）与发布时间差异**：`windows-x64` 与 `windows-arm64` 离线 Authenticode 普查证实内层 `9/9` PE（`Antigravity.exe`、`language_server.exe` 及全部随包 DLL/工具）均带 Google LLC / DigiCert PKCS#7 签名（`2.37.0` 仅 `2/9` 微软再分发件有签；仅离线解析、不验链）。六端 GCS 入桶（`2026-12-04 07:17 UTC+8`）晚于下载页标注（`2026-12-03 14:09 UTC+8`）约 17 小时，二进制内嵌时间戳落在 `2026-12-04 06:14–06:51 UTC+8`。

---

## 前序 Hub 版本：2.37.0（2026-11-30）

详细改动见 [antigravity/2026-11-30_2.37.0.md](antigravity/2026-11-30_2.37.0.md)。

- **Electron 壳层结束连续三版纯版本号递增（`1,167 → 1,169` 文件；MCP App 桌面视图栈 + Mendel 门控窗控）**
  - `app.asar`（`6,760,065` B，SHA-256 `d2bc25ea… → 7781b2aa…`，六端逐字节一致，提取 `20,720,651` B［`+29,995` B］）新增 `dist/mcpAppViews.js`（`19,442` B）与 `dist/mcpAppViewPreload.js`（`1,549` B）并修改 `10` 个壳层文件及 `package.json`（`chrome-devtools-mcp` `1.12.0` 不变）：注册仅绑定每 MCP server `persist:agy-mcp-app-<sha256[:32]>` 分区（永不绑定 `defaultSession`）的 `agy-mcp-app://` 自定义 scheme 与 `<webview>` guest 架构，使 `figma.com` 等合作方页面可放行 `frame-ancestors agy-mcp-app:` 而不再暴露 `127.0.0.1`，配 bridge 页按 origin 校验直连中继 JSON-RPC（`mcp-app:message` / `mcp-app-view:create`，主进程不经手）、attach/guest 双层钳位（`16` MB 上限、`60` 秒 TTL、仅剪贴板写/全屏、USB/HID/串口/蓝牙全拒）及排除 SSH 窗口的 opt-in 自动启用。
  - `customWindowControls.js` 移除 CLI/env/Insiders 判定转用服务端 Mendel 开关 `enable-custom-window-controls`（`utils.js` `readSyncedBooleanFlag`，默认关、macOS 永关），`loadingOverlay.js` 重写（约 `3.5 → 9` KB）内嵌无脚本、通过 `https://agy-loading.invalid/<action>?token=<token>` 校验的窗控按钮。
- **Go `language_server` rebase 增量功能版（`2.37.0-6712985268387840`，`cl/1033035865`，基线 `1032292068`）与六端全覆盖**
  - `language_server` rebase（`darwin-arm` `197,269,424` B `+643,632` B、`linux-x64` `237,142,752` B `+503,832` B、`linux-arm` `223,040,224` B `+589,872` B、`darwin-x64` `205,648,880` B；`strings` `+11,517 / −9,434`），Connect-RPC 维持 `372 = 372` 集合全等（模型 `44`、`*ToolConfig` `65` 与 CUA `19` 全部冻结），特性开关 `231 → 233`（新增 `enable-model-selector-upgrade-prompts`、`cli-enable-transcript-mode`、`disable-prompt_section-work_efficiently` 替换 `enable-work-efficiently-reminder`），新增 `AgentRemoteSessionAttachment`（`0 → 85`）/参与者/消息撤销原型、`enforcePermissionPresetCeiling` 与远程会话 `AdminControls.PermissionPreset` 执法（`beta_management_service_go_proto` `+34`）以及 `TRANSCRIPT_TAIL_CACHE_MAX_BYTES` LRU 缓存。
  - **六端 LS 一致核验**：**六端均核实为 `cl/1033035865`**，含首次补齐点测的 `windows-x64` 与 `windows-arm64` PE（闭合此前 Windows PE CL 缺口；PE 未做全量 `strings` diff）。官方 `v2.37.0` 说明（`4` 项改进 + `7` 项修复）中升级提示开关与 Marketplace 管理执法面获包内实证，View Usage、拖拽链接/会话及全部 `7` 项修复属 Hub webapp/运行时、静态不可证；签名仅做离线 CMS 链解析。

---

## 前序 Hub 版本：2.36.0（2026-11-27）

详细改动见 [antigravity/2026-11-27_2.36.0.md](antigravity/2026-11-27_2.36.0.md)。

- **壳层纯版本号递增与 Go `language_server` rebase 更新（`2.36.0-5596661662220288`，`cl/1031268331`，基线 `1030397722`）**
  - Electron `44.9.1` 壳层连续第三版纯版本号变更：`app.asar`（`1,167` 文件、`20,690,656` B，SHA-256 `e0571155… → d2bc25ea…`，六端逐字节一致，首次覆盖 `windows-arm64`［`$PLUGINSDIR/app-arm64.7z`］）仅 `package.json` 版本号更新；macOS `agy-desktop-rtc` 增大 `+22,592` B（`10,573,520 → 10,596,112` B）。
  - `language_server` rebase（`darwin-arm` `196,625,792` B `−717,648` B、`linux-x64` `236,638,920` B `+6.6` MB、`linux-arm` `222,450,352` B；`strings` `+58,899 / −58,470`），Connect-RPC 增至 `372`（`+34`，并列新服务 `JetskiRemoteAgentProxyService`，涵盖 Agent 生命周期/文件权限/Sidecar/Trigger/Blueprint），新增 RemoteControl **Mesh** 传输（`remotecontrol/meshclient`，WebChannel 回退）、`policyguardian/sensitivity`（`+442` 引用）、Proctor J1/C8 供应链与防火墙规则（查询 `deps.dev`/GitHub）、`getsentry/sentry_go`（`523` 符号）、`+4` 具名开关（`225 → 231` 对，含 `enable-resume-conversations-from-restart` 与 `enable-sidecar-pill-auto-open`）及 `gemini-4-neonccpa → gemini-4-neondefault`（模型 `44`、`*ToolConfig` `65` 与 CUA `19` 零变化）。
- **官方 `v2.36.0` 说明（`13` 项改进 + `26` 项修复）与六端覆盖边界**
  - 远程智能体云端自动化授权（RPC/服务面）与 `~/.agents/skills` 自定义技能发现（`~/.gemini` 优先）获 `language_server` 静态实证；标题级 UI/Auto mode/语音上下文/MCP OAuth 离线访问及 `26` 项修复主要归属 Hub webapp/服务端，静态不可证。四端 macOS/Linux 均核实为 `cl/1031268331`；**Windows `x64`/`arm64` 两端 `language_server` PE 仍未覆盖**，签名仅做离线 CMS 链解析。

---

## 前序 IDE 版本：Antigravity IDE 2.9.0（2026-11-25）

详细改动见 [antigravity/2026-11-25_ide-2.9.0.md](antigravity/2026-11-25_ide-2.9.0.md)。

- **`extensions/agy` 全部 `5` 文件实质增量（`1.12.0` → `1.13.0`，`+146,535` B）与四连版冻结基座（`2.9.0-4671306730438656`，edgedl `Last-Modified` `2026-11-29`）**
  - 跨 `darwin-arm`（主分析）、`linux-x64` 与 `windows-x64`（Code OSS `1.107.0` / `commit: 02182075` / `languageServerCL: 1029435495` / Electron `39.2.3`），全部业务代码改动集中于 `extensions/agy` 全部 `5` 文件：`vscode/extension.js`（`+100,309` B，短字面量 `+91 / −1`）、`bridge.js`（`+39,503` B）、`package.json`（`+5,940` B）、`loading_bridge.js`（`+130` B，`configure-server-button`）以及首次出现实质改动的 `dist/extension.js`（`+653` B，`SUPERCOMPLETE_ACCEPTED` / `TAB_JUMP_ACCEPTED`）；`out/`（`27` 文件）、`out/jetskiAgent/main.js`（`11,837,046` B，剥注释 `b674d91f…`，连续四版）、`3` 个内联 LS `FileDescriptorProto` blob（`351` 方法）、`agy/package.json.patch` 与 `node_modules` JS 面继续冻结（macOS `13` 件原生差异为 `LC_UUID` 重链接 / CMS 重签 `2026-11-19 → 11-25`，Windows 原生件及 `microsoft-authentication` 为执行 ID `4671306730438656` 构建路径重编译，Linux `node_modules` 零差异）。
- **双键位方案、`HostMicServer` 语音桥、认证/代理加固与 `+61` Proto 消息**
  - 新增 `antigravity.keybindingScheme`（`"vscode"` vs. `"agy"`）、`+8` 条命令（`34 → 42`，含 `addFileToChat`、`inlineDiff.undo/redo`、`searchConversations`、`toggleModelSelector`、`conversation.selectPrevious/Next`）、`+26 / −9` 条快捷键（`21 → 38`，移除全局 `alt+enter`/`alt+shift+enter` 步进绑定）、`HostMicServer`（拉起 `agy` CLI `mic-serve --addr 127.0.0.1:0` WebSocket `agy-mic.v1`、常时鉴权 `agy-mic-token.`、`MIN_AGY_VERSION="1.1.11"`）、`NODE_EXTRA_CA_CERTS` / `SSL_CERT_FILE` / `NODE_USE_SYSTEM_CA` 回退传播链、`3` 条认证遥测事件（`16 → 19`）、`AGY_REQUIRE_AUTHENTICATED_UI_BOOTSTRAP=1` 及 `ANTIGRAVITY_CLI_LOG_DIR` CLI 日志读取。
  - `31` 个内嵌 per-file iframe `FileDescriptorProto` blob 中 `11` 个变化（`1,848 → 1,909` 消息［`+61`］、`356 → 369` 枚举［`+13`］）：新增 `GlicActuatorFrame`（`+11` 消息 / `+1` 枚举）、`LiveVideo` 远程浏览器实时流与输入回传（`+18` 消息 / `+6` 枚举）、新文件 `agent_tools.proto`（`+12` 消息 / `+2` 枚举）、`content.proto` 视频/图像编辑区元数据（`+5` 消息 / `+3` 枚举）、分组模型/思考档位（`+3`）、Sidecar/Coordinator（`+4` 消息 / `+1` 枚举）以及 `Get/SetKeybindingScheme`、`OpenKeyboardShortcuts`、`Acquire/GetHostMic*`（消费端在 webview/运行时）。
- **官方 `v2.9.0` 说明（`7` 项改进 + `18` 项修复）核对**
  - `4` 项改进与 `2` 项修复包内直接实证，`1` 项改进获宿主接线实证（语音听写；采集与 UI 在运行时 `agy` CLI `≥1.1.11` 与 webview），`1` 项改进部分实证（`Ctrl+Alt+[` 轮次跳转键位包内 `0` 命中，包内为 `conversation.selectPrevious/Next` 绑 `alt+up/down` 及 `agy` 方案 `ctrl+[/]`），`4` 项修复获静态线索，其余 webview/运行时 UI 项不在静态包面内。

---

## 前序 Hub 版本：2.35.2（2026-11-25，包 `Last-Modified`）

详细改动见 [antigravity/2026-11-25_2.35.2.md](antigravity/2026-11-25_2.35.2.md)。

- **相对 `2.35.1` 的纯维护版（`2.35.2-4585983447007232`）—— 壳层仅版本号变更 + 后端同大小重编译**
  - `app.asar`（`1,167` 文件、`20,690,656` B，SHA-256 `9f0aad72… → e0571155…`，`darwin-arm`/`darwin-x64`/`linux-x64`/`linux-arm`［`Antigravity-arm64/`］及 Windows 内嵌五端逐字节一致）唯一变化为 `package.json` 版本号升至 `2.35.2`，`dist/`、`node_modules/`、`7` 项依赖与 `chrome-devtools-mcp` `1.12.0` 零变动（不归因 `2.35.0`/`2.35.1` 能力）。
  - Go `language_server` 同大小重编译（`darwin-arm` `197,343,440` B、`linux-x64` `230,003,400` B；`linux-arm` 点测 `216,421,040` B），沿用基线 `1027784732`（`cl/1029194470 → cl/1029311855`，间隔约 2.5 小时；`strings` `+6,466 / −6,307` 全为 `.rodata`/闭包噪声），RPC（`338`）、开关对（`225`）、模型（`44`）、`*ToolConfig`（`65`）与 CUA（`19`）五口径零 diff，零新增语义话术；macOS 四件副件同大小重编译。
- **官方唯一修复（*「Switch models while a turn is running」*）与覆盖边界**
  - 既有 `2026-11-26` 快照记录的官方唯一修复属 Hub webapp UI，**包内静态不可证**（亦无官方未公告的包内新能力）。`cl/1029311855` 在四端 macOS/Linux 均一致（`darwin-x64`/`linux-arm` 仅点测、未做全量 `strings` diff）；**Windows 端 `language_server` PE/CL 仍未覆盖**，签名仅做离线 CMS 链解析。

---

## 前序 Hub 版本：2.35.1（2026-11-25，包 `Last-Modified`）

详细改动见 [antigravity/2026-11-25_2.35.1.md](antigravity/2026-11-25_2.35.1.md)。

- **段二（`2.35.0` → `2.35.1`，构建号 `4615540875067392`）—— 维护重编译与官方 `v2.35.1` 包内零落点**
  - `app.asar`（`1,167` 文件、`20,690,656` B，SHA-256 `99ff7f6c… → 9f0aad72…`，`darwin-arm`/`linux-x64`/Windows 内嵌三端逐字节一致）相对 `2.35.0` 仅 `package.json` 版本号升至 `2.35.1`；Go `language_server` 同基线（`1027784732`）重编译（`cl/1028447422 → cl/1029194470`，`darwin-arm` `+16,528` B、`linux-x64` 同 CL；去重 `strings` `+799 / −792` 全为构建元数据/闭包/rodata 噪声），RPC（`338`）、开关对（`225`）、模型（`44`）、`*ToolConfig`（`65`）与 CUA（`19`）五口径零 diff，macOS 副件同大小重编译。既有 `2026-11-25` 快照记录的官方 `v2.35.1` 三条变更在两段安装包内均**无静态落点**（Hub webapp/运行时侧）。
- **段一（`2.34.0` → `2.35.0`，构建号 `6394266482769920`）—— 壳层重组与 `language_server` rebase 重构（归属 `2.35.0`，不归因 `2.35.1`）**
  - 壳层新增 `appChannel.js`、`customWindowControls.js`、`computer/idleProbe.js`、`computer/permissionGuide.js` 与 macOS `bin/agy-desktop-rtc`（`10,573,520` B），移出 `computer/{hud,hudAgents,hudState}.js`（`chrome-devtools-mcp` `1.12.0` 不变）。`language_server` rebase（`1025139341 → 1027784732`，`cl/1026637980 → cl/1028447422`，`+428,288` B，`strings` `+30,776 / −29,097`）收缩 RPC `380 → 338`（移除 `GetUserMemories`/`GetKnowledgeItems`/`GetUnleashData`/`ImportFromCursor` 等），新增 `AgentRemoteSession` CRUD/订阅/reaction、`ListPluginPermissionGrants`/`RevokePluginPermissionGrant`、`ListRemoteAgents`、`agentapi` 会话管理 CLI、`openai/openai_go`（`10,475` 符号）、`enable-mcp-apps`/orchestrator/swarm 开关（`204 → 225`）及模型资格后缀重排（`42 → 44`）。Windows `language_server` PE/CL 与 `darwin-x64` 未覆盖；签名仅做离线 CMS 链解析。

---

## 前序 IDE 版本：Antigravity IDE 2.8.0（2026-11-19）

详细改动见 [antigravity/2026-11-19_ide-2.8.0.md](antigravity/2026-11-19_ide-2.8.0.md)。

- **实质代码高度收敛于 `extensions/agy`（`1.11.0` → `1.12.0`，`+66.9` KB）与三连版冻结基座（`2.8.0-6733682917113856`）**
  - 跨 `darwin-arm`（主分析）、`linux-x64` 与 `windows-x64`（Code OSS `1.107.0` / `commit: 8dc5315a` / `languageServerCL: 1025045237` / Electron `39.2.3`），全部业务代码变更集中在 `extensions/agy/{vscode/extension.js (+52,460 B / +74 字面量 / 0 删除), bridge.js (+14,132 B), package.json (+660 B)}` 与 macOS 独有 MSAL 重编译（`libmsalruntime.dylib`、`msal-node-runtime.node`）；`out/`（`27` 文件）、`out/jetskiAgent/main.js`（`11,837,046` B，剥注释 `b674d91f…`）、`351` 方法 `LanguageServerService` 描述符（`a9f7b6f4…`）、`agy/dist/extension.js`（`37` B）、`node_modules/`（`2,628` 尾注释差异）与 hub 启动脚手架连续三版冻结。
- **后端管理面增强、`SwitchLoginToAuthCode`、自定义 CA / 代理与 `+26` Iframe Schema**
  - 新增周期更新检查（`ANTIGRAVITY_PERIODIC_UPDATE_CHECK_INTERVAL_MS`、`ANTIGRAVITY_STALE_SERVER_UPGRADE_PROMPT_MS`、`"Restart Agent Server"`、`upgrade_prompt` 遥测）+ `11` 个安装决策遥测码（`downgrade_skipped`、`same_version_rebuild`、`startup_background`、`check_deferred`、`staged_promoted` 等）、直连 `POST …/LanguageServerService/SwitchLoginToAuthCode`（冻结 `351` 描述符外方法，指向运行时 `agy`）+ `ANTIGRAVITY_REMOTE_OOB_AUTH` 与 `6` 类远端目标、`antigravity.caCertificates` + `geminicodeassist` 双前缀 CA 及 VS Code `http.proxy*`/代理环境变量读取、Manifest `findInConversation` `ctrl+f`/`cmd+f`，以及两侧同步扩容的 `+26` 个 iframe Schema（`bridge.js` `2,137 → 2,163`：`Resolved*` 定制解析、`HarnessMessageStep`/实验步骤、模型目录、内容层）。
- **官方 `v2.8.0` 说明（`7` 项改进 + `5` 项修复）核对**
  - `4` 项在 `extensions/agy/` 包内实证、`3` 项获静态线索或命令入口实证，另有 `3` 项（*60s 就绪超时*、*Windows 注销恢复死循环修复*、*Windows 多窗口通知聚焦修复*）不在 IDE 静态包面内（归属运行时 `agy` CLI 或远程 webview）。

---

## 前序补丁构建（Hub）：2.32.2（2026-11-17，包 `Last-Modified`）

详细改动见 [antigravity/2026-11-17_2.32.2.md](antigravity/2026-11-17_2.32.2.md)。

- **Electron 壳层仅版本号更新及跨端 `app.asar` 核验（`2.32.1` → `2.32.2`，构建号 `4665802025205760`）**
  - 基于官方 `darwin-arm` 双 DMG 全量解包比对确认：`app.asar`（`1,068` 个文件、`18,668,119` B，归档 `5,656,861` B，SHA-256 `5b493943… → 056ba838…`，Electron `44.9.1`，`7` 项依赖）唯一变化为 `package.json` 版本号升至 `2.32.2`，`app.asar.unpacked`（`chrome-devtools-mcp` `1.9.0`）在 `darwin-arm` 与 `linux-x64` 两端均零差异（`windows-x64` 内嵌 `app.asar` 与 `376` 条 RPC 仅来自点测而非全量解包对比，`darwin-x64` 仅 HTTP `HEAD` 探测；未运行程序且未联网验签）。
- **Go `language_server` 静态重编译（`cl/1021296516` → `cl/1022991777`）与抽取文本清单不变**
  - 重编译 `language_server`（`darwin-arm`：`205,328,064 → 205,328,032` B，去重 `strings` `+765 / −703`；`linux-x64`：`239,952,296` B 同大小，去重 `strings` `+194 / −239`）除构建元数据更新外仅检出 `cel.WithDefaultHTTPTimeout` → `cel.withDefaultCELHTTPTimeout` 改名与 3 个 `telemetryclient`/`clearcutLogger` `Shutdown` 闭包符号消失（属静态重编译证据，不臆造功能修复）；静态抽取的 `376` 条 RPC、`189` 对特性开关、`65` 项 `*ToolConfig`、`9` 档 `gemini-4-*` 模型串以及 `9,000` B `run_workflow` 文档和 `agy_tool_safety` 块均无变化（仅代表静态文本清单不变，非运行时或服务端证明；外部 `10%` rollout 仅属早期瞬态采样，不代表全量发布）。

---

## 前序补丁构建（Hub）：2.32.1（2026-11-14）

详细改动见 [antigravity/2026-11-14_2.32.1.md](antigravity/2026-11-14_2.32.1.md)。

- **默认模型目录新增 `Gemini 4 Hydrogen` 档位与后端重编译（`2.32.0` → `2.32.1`）**
  - `language_server` 同体积重编译（`239,952,296` B，`cl/1020489536 → cl/1021296516`，SHA-256 `b9a8f18d… → 4847eb00…`，去重 `strings` 差集仅 `+1,085 / −1,115`），唯一语义变更为在内置默认模型目录中新增 `gemini-4-hydrogen-{low,medium,high}`（显示名 `Gemini 4 Hydrogen (High)`，符号 `defaultmodels.Gemini4Hydrogen`，指标 `gemini-4-hydrogenaicode_latency_ms`）。
- **Electron 壳层逐字节一致且协议/开关/工具零漂移**
  - `app.asar`（`dist/` + `node_modules/`，`1,068` 个文件、`18,668,119` B，Electron `44.9.1`，`7` 项依赖）及解包 `chrome-devtools-mcp` `1.9.0` 除 `package.json` 版本号升至 `2.32.1` 外与 `2.32.0` 逐字节一致；`375` 个真实 `LanguageServerService` RPC、`112` 个特性开关、`49` 类 `*ToolConfig` 与 `agy_tool_safety` 白名单零变化。

---

## 近期主版本基线（Hub）：2.32.0（2026-11-13）

详细改动见 [antigravity/2026-11-13_2.32.0.md](antigravity/2026-11-13_2.32.0.md)。

- **体积与构建基线（`2.31.2` → `2.32.0`；三平面 MCP 基线保持不变）**
  - 维持 Electron `44.9.1`、`CHROME_DEVTOOLS_MCP_JS` 注入、内置 `chrome_devtools` `18 + 1` 工具集及逐字节相同的随包 `chrome-devtools-mcp` `1.9.0`；`app.asar/dist` 顶层由 `59` 扩至 `70` 项并新增 `30` 文件的 `dist/remote/`，Go `language_server` 由 `206.8` MB 增至 `240.0` MB（`+33,124,376` B / `+31.6` MiB，`cl/1020489536`，约 90% 增量位于 `.noptrdata` protobuf 描述符）。
- **Electron 壳层：SSH 远程开发栈、Catcher 三层视图、跨站凭据剥离与移除 `shell-env`**
  - 新增 `30` 文件 SSH 远程开发栈（`--ssh-host=`、`--agy-backend=ssh`、`bootstrapScript.js` 随机 secret marker 引导协议、断连存活 `--persistent_mode` 远端 LS、`27` 通道 `remoteIpcChannels.js` 白名单 + `localOnly` 纵深拦截）与 `base UI + clip view + catcher overlay` 三层访客视图栈（`9` 条 `wcv:catcher-*` 手势通道）。
  - 新增跨站子框架凭据剥离（`guestCrossSiteCredentials.js` + 单管线 `guestRequestHeaders.js`）与访客 UA `Electron/<ver>` 清洗（`stripGuestElectronUserAgentToken`，含 Google BotGuard 特判）；移除 `shell-env ^4.0.3`（依赖 `8 → 7`，`node_modules` `−20` 包）改用自研 `loginShellEnv*.js` 以根治 `execa` 重置 `SIGTERM` 导致退出残留 `language_server` 的问题，并补齐 `StorageFullError` 与 `EPERM`/`EACCES` 重命名容错。
- **Go `language_server`：`computer` 桌面控制插件、`CloneGitHubRepo` RPC、`+58` 特性开关与 Dynamic Workflows 核验**
  - 新增受门控的 `cortex/ext/plugins/computer`（符号 `0 → 896`，约 40 个 Go 文件、`ComputerViewerService`、含 `AX_*` 在内的 `18` 项 `COMPUTER_ACTION_TYPE_*` 动作及 `computer` / `browser_eval_gate` 内置代理）、`LanguageServerService/CloneGitHubRepo`（真实 RPC `374 → 375`）、`remote_plugin` 族、`WatchTopic` `AgentRemoteSessionMessages`、`openaiResponsesConverter`、登录/支付页联合阻断话术及 `+58` 个特性开关（`54 → 112`）；静态审计证实 `run_workflow` 与 `embeddedpython` 在 `2.31.2` 已逐字节存在，本次连同官方 `11` 项改进与 `13` 项修复一并开放上线。

---

## 前序 IDE 版本：Antigravity IDE 2.7.0（发布时间未确认；构建于 2026-11-11）

详细改动见 [antigravity/2026-11-11_ide-2.7.0.md](antigravity/2026-11-11_ide-2.7.0.md)。_（发布时间未确认；`product.json` 中的北京时间 `2026-11-11 12:46` / `2026-11-11T04:46:27.114Z` 是构建时间，不是发布时间。）_

- **变更高度收敛于 `extensions/agy`（`0.0.1` → `1.11.0`；仅 4 个实质变更文件）**
  - 跨 `linux-x64`、`windows-x64`、`darwin-arm` 三端共 6 个安装包（Code OSS `1.107.0` / Electron `39.2.3`）复核确证：`2.6.0` → `2.7.0` 的全部实质代码变更仅位于 `extensions/agy/{package.json, package.json.patch, vscode/extension.js (+90,987 B), bridge.js (+9,333 B)}`；`out/`、`out/jetskiAgent/`（`11.8 MB`）、`node_modules/` 与其余 `101` 项内置扩展仅存在末尾 37 字节 sourcemap commit 哈希轮换（`9e3a5da5… → 71bedb45…`）。
- **三态登录状态栏、回环 `GetAuthStatus` 探测、Diff 命令重排与 `+35` Iframe Schema**
  - 新增三态登录状态栏（`signedOut` 直绑 `antigravity.signIn`，`unknown`/`signedIn` 绑 `antigravity.statusMenu`）、跨窗口密钥同步 `antigravity.authSync`、窗口打开 5 秒后回环探测 `POST /exa.language_server_pb.LanguageServerService/GetAuthStatus`（带 `x-codeium-csrf-token`）、GCP 条款标识 `isGcpTos`、命令 `25 → 33`（拆分单文件 *in Current File* 与跨文件 *in All Files* 的 `acceptAllChanges`/`rejectAllChanges`）、`antigravity.isAntigravityIde` 反馈与 webview 宿主分流（`productId` `5372208`），以及两侧同步新增的 `35` 个 iframe 消息 Schema（`ManageTask`、媒体处理、浏览器录制）。
- **云开发环境（CDE）`/usr/bin/agy` 优先路径与端口冲突重试**
  - 新增 `CDE_PREINSTALLED_BINARY_PATH = "/usr/bin/agy"`（检测 `GOOGLE_CLOUD_WORKSTATIONS` / `CLOUD_SHELL` 优先复用预装 CLI）及 `agy --hub` 启动 `canRetryPortCollision` 端口碰撞重试；内联 `351` 方法 `LanguageServerService` 描述符（`327` unary + `23` server-streaming + `1` client-streaming）与 `45` 类 `*ToolConfigSchema` 保持冻结。

---

## Antigravity Desktop（Hub）2.31.2（2026-11-12）

详细改动见 [antigravity/2026-11-12_2.31.2.md](antigravity/2026-11-12_2.31.2.md)。

### 版本概览

Antigravity 桌面端（`antigravity-hub`，`productName: "Antigravity"`，`--subclient_type hub`）`2.31.2` 将 Electron 宿主自 `44.5.1`（`2.29.0`，构建于 `2026-11-04`）升级至 `44.9.1`，Go 单体后端 `language_server`（`third_party/jetski/cortex/*` + 静态内嵌 Rust `ripgrep`，`go1.28-20261102-RC00 cl/1012564305`）由 `195.9` MB 扩容至 `206.8` MB，同时保持「Electron 瘦壳 `dist/languageServer.js` + 内置 `chrome_devtools` 18 工具注入 + 随包 `chrome-devtools-mcp` `1.9.0`」三平面核心接线与 `2.29.0` 逐字节一致。

### Electron 壳层与 Guest WebMCP 桥（`dist/` `37 → 56` 个文件）

- **CDP Guest WebMCP 桥（`dist/` 含 `mcp` 文件数 `1 → 6`）**：
  - 新增 `dist/guestWebMcpController.js`（`GuestWebMcpController`，默认 `enabled = false`，注释明确 *"Nothing is injected into guests"*），通过 CDP `WebMCP.{enable,disable,invokeTool,cancelInvocation}` 与事件 `WebMCP.{toolsAdded,toolsRemoved,toolResponded}` 消费内置浏览器网页通过 `window.modelcontextprotocol` 自声明的工具。
  - 配套在 `dist/wcvBrowserRegistry.js:336-354` 开启 `enableBlinkFeatures: 'WebMCP'`，在 `dist/ipcHandlers.js:838-850` 新增 4 条 `webview:webmcp-*` IPC 通道，在 `dist/preload.js:261-264` 暴露渲染端桥接接口，并在 `dist/wcvIpcHandlers.js:137-142` 的 `wcv:acquire` 中实施仅限 Hub 主框架授权的 `webmcpEnabled` 门控。
  - 安全防线涵盖单次结果 `64` KiB 截断、超时钳制 `1s–120s`（默认 `30s`）、仅限 HTTPS 或 loopback（`isSecureWebMcpUrl`），以及 `PROTECTED_PAYMENT_HOSTS` 黑名单（拦截 Stripe、PayPal、Adyen、Google Pay 等支付与身份认证域，返回 `IDP_OR_PAYMENT_BLOCKED`）。
- **本地调试端口文件权限加固**：
  - `dist/main.js:244` 新增调用 `tightenActivePortPermissions(userData, DevToolsActivePort)`（实现于 `dist/paths.js:92-110`），将 `userDataDir` 收紧至 `0o700`、`DevToolsActivePort` 收紧至 `0o600`（保留 `--remote-debugging-port=0`）。

### Go `language_server` 原生工具注册表、安全链与 Connect-RPC（`~50 → ~60` 个工具）

- **原生 Swarm、规划门控、持久终端与 Notebook 演进**：
  - 主注册表 `ToolConverter` 类型由 `32` 增至 `35`，`cortex_pb.*ToolConfig` 由 `45` 增至 `49`（新增 `FileEdit`、`GrepSearch`、`ManageTask`、`RunWorkflow`），在 `invopop/jsonschema` 结构体反射（`exa.chat_pb.ChatToolDefinition`）之外新增 `ParameterSchema() encoding/json/jsontext.Value` 编译期 Schema 校验路径（`core.compileParameterSchema`）。
  - 移除静态字面模板 `tool_schema_swarm_manage.json`，上线 `cortex/core/native_swarm/` 原生协同工具族（`manage_swarm`、`post_message`、`read_board`、`swarm_wait`，含 `join` 支持）。
  - 新增 `planexecute` `enter`/`exit` 门控工具、`update_focus`、`run_workflow`、`list_plugin_accounts`、`search_marketplace` 与 `notebook_execution`，将 `edit_notebook` 对外改名为 `notebook_edit`，为 `run_command` 新增 `RunPersistent` / `RequestedTerminalID` / `NotificationTimeoutSeconds`，重写 `execute_browser_javascript`（`observation` + `intention` + `script` + `urls`，面向 `webview_browser`），并引入包含 14 个工具的并行 `oneharness` 框架。
- **威胁预筛监视器、`StartMcpOAuthSignIn` 与回退启动器泛化**：
  - 在保持 `agy_tool_safety`（`version: "5a260837"`）`30` 项 `allowed_tools`、`43` 条 `allowed_commands` 与 `3` 项 `allowed_tool_actions` 白名单不变的基础上，新增轻量 LLM 威胁预筛器 `sir_flash_lite`（`MODEL_TIER_FLASH_LITE`，`mode: LOG`，覆盖威胁信号 A–M）。
  - Connect-RPC `LanguageServerService` 由 `365` 增至 `374` 个方法，新增 `StartMcpOAuthSignIn`（与 `CompleteMcpOAuth`、`DisconnectMcpOAuth`、`StartPluginAuthSignIn` 并列支持 MCP Server 直连 OAuth 登录），并将内嵌 `chrome-devtools-mcp` 回退启动脚本中的 Playwright Node 路径由固定 `ms-playwright-go/1.57.0/node` 泛化为通配 `ms-playwright-go/*/node`。
