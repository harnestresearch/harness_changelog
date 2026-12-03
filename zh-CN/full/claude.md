# Claude 最新版本改动

[English](../../full/claude.md) | 简体中文 · [精简版 (Highlight)](../claude.md) | **完整详情 (Full Detail)**

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 540 个历史版本索引（桌面端 247 个 + 移动端 293 个）见 [claude/README.md](claude/README.md)。

## 最新桌面版本：18.19841.1（macOS / Windows，2026-12-02）

详细改动见 [claude/2026-12-02_18.19841.1.md](claude/2026-12-02_18.19841.1.md)。基于官方 macOS（`darwin-universal` `.zip`，`413,966,225` B，`−15,968` B，SHA-256 `dd349468…`，`329` 成员）与 Windows（`win32-x64` `.msix`，`318,658,467` B，`+28,274` B，SHA-256 `48ad303e…`，`173` 成员；`AppxSignature.p7x` 5 级 DigiCert G4 证书链与 `.0` 一致）严格对比 **`18.19841.0` → `18.19841.1`** 的静态差分（共享构建 ID `8de9990d09702d40816f7eba4cbf8cdb52d52f5b`；macOS `RELEASES.json` `pub_date` `2026-12-01T20:48:35.035Z` / 北京时间 `2026-12-02 04:48:35`；Windows `RELEASES` 北京时间 `2026-12-02 05:38:05`；距 `.0` 仅约 13.5 小时；**不含 Linux**，`2026-12-02` 实拉 APT 索引最高仍为 `6.28899.6`；未做 macOS `codesign` 信任链或 Windows Authenticode/BlockMap 全量验签，未运行包体）：

- **纯粹内置 Agent SDK（`0.3.332 → 0.3.334`）增量——Desktop 本体、前端与原生二进制零代码改动**：
  - Electron 维持 `45.4.1`，聚合 URL（`+0/−0`）、`eipc` 通道（`25`，`+0/−0`）与 Desktop 可用性 gate（`+0/−0`）零变化；全量 chunk 归一化后仅 `8 → 9` 个 chunk（双端尺寸逐一相同，合计 `+38.8 KB`）与 `file-index-worker/sdk-*.js` 存在语义变化，全部归属 `@anthropic-ai/claude-agent-sdk`；`8.1 MB` 主 bundle 仅 3 处元数据更新（`appVersion`、内嵌 Claude Code CLI manifest `2.1.332 → 2.1.334`［commit `7b0da60fc41d82a38e723aa53bafa6bb7905e1e3`］与 `model-catalog/v1` 快照续期 `6538 → 6592`）。
  - `ion-dist.asar`（`+3,059` B，SHA-256 `d09506eb…`）双端字节级同件且无前端 JS 与 `en-US.json` 改动（仅 `build-timestamp` 更新、2 处 3p-gated secret 轮换［chunk 内容逐字节相同］与 7 个非英语 locale 标点/措辞微调）；Windows `19` 个变动 PE（`16` 个去校验和与签名尾后 100% 逐字节相同、`claude.exe` 仅 `124` B 版本/完整性资源、`2` 件仅 `28` B 时间戳/PDB GUID）与 macOS `27` 件二进制（均 `+0` B，差异仅落签名尾）全部零代码变动。
- **内置 SDK `0.3.332 → 0.3.334` 语义增量与 AJV 剥离（`−94,839` B）**：
  - 安全与治理：macOS 受管 plist 校验（`devicePlistStdout`、`matchesDevicePlist`、`unvouchedPlistHasGoverned`）、鉴权拒收分类（`CLI_OWNED_BEARER_REJECTED`、`HEADERS_HELPER_AUTH_REJECTED`）、`tempdir_owner_mismatch` 与 `removeTreeByDescriptor`、独立 `1.7 KB` `git worktree list` helper（禁 `core.hooksPath`/`core.fsmonitor` 并防 macOS CLT 弹窗）及权限审批细粒度字段（`managedRulesOnly`、`planFloorAskOnly`、`protectedFile`）。
  - 协议与清理：移除 `CLAUDE_CODE_CCR_WORKER_SOCKET`（`externallyClocked`、`renewSocketForNewToken`）与 SDK 内 Windows PowerShell 预热等待池；新增 SSE 令牌拒收回退（`cli_sse_request_token_refused`）、Worker 400 限断、`ccr_thinking_row_park`、`getMcpStatus`/`decideHeldPeerMessage`/`setPeerDelivery`/`updateQueuedMessage`、trigger 动作常量与全量 `CLAUDE_*` 环境变量 **`+20 / −2`**（服务端 gate 默认态不可静态判定）；`file-index-worker/sdk-*.js` 剥离全部 `5` 项 `ajv`/`ajv-formats` 依赖（`952 → 857 KB`，**`−94,839` B**）。
- **内置 Office 技能（`agentSkillsRef` `1796081685 → 1796149837`）Windows 修复**：
  - `docx.skill`（`+67` B）、`pptx.skill`（`+94` B）、`xlsx.skill`（`+67` B）在 `scripts/office/validate.py` 新增非 UTF-8 `sys.stdout.reconfigure(errors="replace")`，并在 `scripts/office/validators/base.py` 与 `pptx/scripts/clean.py` 改用 `.as_posix()` 修复 Windows 反斜杠路径匹配。

---

## 上一桌面版本：18.19841.0（macOS / Windows，2026-12-01）

详细改动见 [claude/2026-12-01_18.19841.0.md](claude/2026-12-01_18.19841.0.md)。基于官方 macOS（`darwin-universal` `.zip`，`413,982,193` B，`+6.7 MB`，SHA-256 `87c01a63…`，`329` 成员）与 Windows（`win32-x64` `.msix`，`318,630,193` B，`+3.7 MB`，SHA-256 `76a0774e…`，`173` 成员，`−priconfig.xml`）严格对比 **`7.37095.0`（2026-11-24）→ `18.19841.0`（2026-12-01）** 的静态差分（共享构建 ID `fa9c8f30f870383dab97f3904d5d5af1ef6a790b`；macOS `RELEASES.json` `pub_date` `2026-12-01T07:16:23.913Z` / 北京时间 `15:16:23`；Windows `RELEASES` 北京时间 `2026-12-02 02:51:44`；第五次纪元切换 `7.x → 18.x`；中间 `6.x`/`7.x` 桌面版未收录于本仓库；**不含 Linux**，`2026-12-02` 实拉 APT 索引最高仍为 `6.28899.6`；未做 Authenticode/`codesign` 证书链校验，未运行包体）：

- **Electron `45.3.3 → 45.4.1`、主进程全量重排与 `compile-cache` 扩容**：
  - 连续六版锁定后首次升级 Electron；`app.asar` 在 macOS 增长 `+21.2 MB`（`108.9 → 130.1 MB`）、Windows 增长 `+12.4 MB`（`100.5 → 112.9 MB`），主因是 `.vite/build/index.chunk-*.js` 全量重排（macOS `752 → 853`、Windows `755 → 856`）后 `compile-cache` 呈精确 `2:1` 翻倍扩容（macOS `12 → 1,142` `.jsc` / `+17.21 MB` 双架构；Windows `6 → 578` / `+8.65 MB` `x64`）；移除 `.vite/build/earlyShell.js`（`15 KB`）与 `resources/claude-browser-shim.js`；frame 运行时契约 `0.2.98 → 0.2.99`，`agentSkillsRef` `1795466083 → 1796081685`。
- **双端同件 `ion-dist.asar`（`−7.0 MB`）、Web Workers 与 11 语种 `frame-shell`**：
  - macOS 与 Windows 的 `ion-dist.asar` 逐字节一致（`224,427,194` B，SHA-256 `d50d304ccd83…`；`scc.json` `6,668 → 7,121` chunks、`106,727 → 120,625` edges）；新增 `assets/engine.worker`（`168 KB`）、`assets/previewRefusalWorker`（`206 KB`）与 `monaco-workers/{editor,json}.worker.js`，并重建更新 `rumEncoder.worker`、Shiki/Oniguruma `highlightWorker`/`pierreWorker*` 及 `shader-worker`；`third-party-notices.txt` 新增 Anthropic 改写版 Datadog 浏览器监控 SDK `7.6.0`（§16.7）；`frame-shell` 首次随包本地化（`frame-shell-i18n` 声明 `11` 语种 + `i18n/frame-shell/` `10` 份非英语 JSON）；新增第三方 gate `cai_dreamy_mountain` 并将 `assets-proxy` 以 `/claude-ai/v2/assets/` 回归。
- **原生件/VM 升级与功能/协议差分（`en-US` `+2,168/−886`、gate `173 → 191`、`eipc` `27 → 29`、env `+31/−4`）**：
  - `claude-native-binding.node`（macOS `+757 KB` / Win `+509 KB`）换 `rustc 0ef1bc38` 重建并新增 Rust `image` 编解码全家桶、AppleArchive 与 macOS IOKit 查询；`smol-bin`（各架构 `+1 MB`）加 `debug/elf`、`tarinsecurepath`/`zipinsecurepath`、`crypto/fips140` 与 LibreOffice `soffice` 沙箱脚本；`computer_use.node`（`+165 KB`）深化 AX 树查询；Windows 移除 `priconfig.xml`。
  - 新增 `eipc` 命名空间 `claude.dapperFinch` 与 `claude.goofyStar`（均受 gate 保护并校验 `senderFrame.url`）、`+18` 个可用性 gate（含 `saveWithoutAsking`、`mossyLadle`、`prMergeExpectedHead`、`computerUseCodeTab`、`coworkScheduledRunWaits`、`copperLarkH`）及 `+31 / −4` 环境变量（含 Windows `CLAUDE_CODE_DISABLE_POWERSHELL_LIBRARY_LOAD_GUARD` 与 `11` 个 `CLAUDE_E2E_*` 模拟器变量），支撑 Projects 对话化重构、iOS/Android 模拟器编排、Artifact 应用化权限面、后台 subagent、PR 合并队列、`unsend` 撤回开关与 Windows WSL 能力补全。

---

## 最新 Android 版本：1.261130.19（Android，2026-12-01 Play / 2026-12-02 Uptodown）

详细改动见 [claude/2026-12-01_1.261130.19.md](claude/2026-12-01_1.261130.19.md)。基于两份已归档 **Uptodown 第三方镜像** Android 12L Play 原签分包 XAPK（`1.261127.19`［`versionCode` `26112719`］→ `1.261130.19`［`versionCode` `26113019`］；Google Play 美区 `"Updated on"` 已刷新为 `"Nov 30, 2026"`，源码附 unix `1796102538`［美西 `2026-11-30 21:22:18` / UTC `2026-12-01 05:22:18` / 北京时间 `2026-12-01 13:22:18`］；Uptodown 标注 `"Dec 2, 2026"` + `"Matches the published version"`；分析样本 SHA-256 `bd63f5fc…8c48ac` 与 Android 12L 变体页 `/android/download/1246824846-x` 逐字节一致，主下载页 `/android/download/1246784640` 展示另一 API 10 变体；第 11 个同签 Play-split 归档版［SHA-256 `305a1e8a…818b64a0`］；未做 `apksigner` 全量校验，不含 iOS，未运行 APK）的只读静态差分：

- **打包、原生库与清单**：XAPK 成员 `29 → 26`（`config.x86_64.apk` 连续第三轮缺席，语言分包 `20 → 17`：`+bn`、`+gu`、`+ml`；`−fi`、`−hi`、`−ko`、`−nb`、`−sv`、`−sw`）；`arm64-v8a` / `armeabi-v7a` 共 `20` 个 `.so` 连续第六轮零重建（`1.261123.19`–`1.261130.19`，外层 ABI split 容器哈希不同）；base APK `1,241 → 1,244` 条目（`+5 / −2`：`+assets/pegasus/{dax,stata,vb}.bin`［`38 → 41`］、`META-INF/services/p24.b3,p25.b → p29.b3,p30.b`），`resources.arsc` `759,044 → 764,868` B（`+5,824` B），`cds_icon_symbols.ttf` `+1,100` B，`res/raw/aboutlibraries.json` `+341` B（`325 → 327`：新增 `br.puc-rio.inf:lpeg`［MIT］与 `com.android.tools:r8-in-wire`［BSD-3-Clause］）；全部 `6` 个 DEX 重编译合计 `+673,296` B（`61,497,384 → 62,170,680` B；`classes4.dex` `−1,001,564` B、`classes6.dex` `+1,312,308` B）；`minSdk`/`targetSdk` `32`/`37`、`66` 项 `<uses-permission>` 与 `83` 个组件名称不变（`NewWindowActivity` 新增多窗口 `configChanges`、`autoRemoveFromRecents="true"` 与 `relinquishTaskIdentity="true"`）。
- **2FA/MFA、在线态 gRPC、`BlockDraft` `2 → 5`、Code/语音与已读/PDF 差分（DEX 去重池原始 `171,233 → 171,204` / 过滤 R8 混淆后实义 `+902 / −1,306`；`strings.xml` 去重值 `6,777 → 6,849`，`+116 / −44`）**：新增 SMS 2FA/MFA（`GET auth/mfa`、`POST auth/mfa/sms/enroll/{send,verify}`、`com.anthropic.claude.api.mfa.*`、`TwoStepVerificationSetUpScreen`、5 条 `two_step_verification.*` 事件）；新增 `anthropic.claudeai_presence.api.v1alpha.AppPresenceService/ReportAppPresence`；`BlockDraft` 扩至 `doc|sheet|quiz|translation|link_preview`（新增 `LinkPreviewDraft` 与三枚 `*_while_written` 旗标），`ToolDisplayContent` 新增 `SidebarChangesDisplay`/`SidebarChange` 与 `SettingChangeDisplay`；新增 `v1/code/environment-repositories`、`v1/code/sessions/{sessionId}/voice-call-opening`、批量化 `v1/code/channels/{channel_id}/thread_outputs`、Remote Control 防休眠/CLI 引导（`prefer_cli_tapped`）、`claudeai_code_{connect,pull}_clawd`、通话中文字框遥测（`voice.text_box.*` / `voice.typed_message.*`）、`ChatReadAction`/`ReadStateResponse`、`frame/viewed/{id}` 删除与 `claudeai_artifact_pdf_working_state`。
- **合规、多银行 Plaid、旗标（`+32 / −16`）与移除面**：新增 `claudeai_play_age_signals_access_enabled`（`age.sharing.consent.intent`、`age.signals.status`）与 3 类 safeguards 分类、`VerifyPurchaseNotice` + `Organization.merchant_of_record`、Plaid 多银行向导重构（`plaidscreens.opening`、`linked_institutions.*`）、`Reflect`（`ReflectionSections`/`TimeSpentFocus`）、扩写 `NewWindowActivity`（`24 → 119` 行）及合计 `32` 项新旗标；移除旧 Artifact 预览骨架（`CodeArtifactBoot`/`ReadyMadeLook`）、Cowork Auto 默认权限告知、`ProjectsLimitsConfig`、`claudeai_walkie_talkie`、4 条 thinking 进度文案与约 30 条 `@Preview`/占位串，同时延续 `1.261126.19`/`1.261127.19` 全部特性。

---

## 上一 Android 版本：1.261127.19（Android，2026-11-28 Play / 2026-11-29 Uptodown）

详细改动见 [claude/2026-11-28_1.261127.19.md](claude/2026-11-28_1.261127.19.md)。基于两份已归档 **Uptodown 第三方镜像** Android 12L Play 原签分包 XAPK（`1.261126.19`［`versionCode` `26112619`］→ `1.261127.19`［`versionCode` `26112719`］；Google Play 美区 `"Updated on"` 已刷新为 `"Nov 27, 2026"`，源码附 unix `1795841543`［美西 `2026-11-27 20:52:23` / UTC `2026-11-28 04:52:23` / 北京时间 `2026-11-28 12:52:23`］；Uptodown 标注 `"Nov 29, 2026"` + `"Matches the published version"`；分析样本 SHA-256 `89059ea1…87ab2b` 与 Android 12L 变体页 `/android/download/1245523370-x` 逐字节一致，主下载页 `/android/download` 展示另一非 12L 变体；第 10 个同签 Play-split 归档版［SHA-256 `305a1e8a…818b64a0`］；未做 `apksigner` 全量校验，不含 iOS，未运行 APK）的只读静态差分：

- **打包与清单**：XAPK 成员 `31 → 29`（`config.x86_64.apk` 连续第二轮缺席，语言分包 `22 → 20`：`+fi`、`+nb`、`+sw`；`−da`、`−fil`、`−ml`、`−mr`、`−tl`）；`arm64-v8a` / `armeabi-v7a` 共 `20` 个 `.so` 连续第五轮零重建（`1.261123.19`–`1.261127.19`，外层 ABI split 容器哈希不同）；base APK `1,241` 条目（`+0 / −0`；全部 `6` 个 `META-INF/services/` 文件与 `res/raw/aboutlibraries.json`［`336,980` B］逐字节一致），`resources.arsc` `758,868 → 759,044` B（`+176` B），`baseline.prof{,m}` `+486/+68` B；全部 `6` 个 DEX 重编译合计 `+120,224` B（`61,377,160 → 61,497,384` B，`classes6.dex` `+143,088` B）；`minSdk`/`targetSdk` `32`/`37`、`66` 项 `<uses-permission>` 与 `83` 个组件名称不变（清单差异仅版本号与 2 处 widget label 资源 ID）。
- **电子表格草稿、遥测、旗标与 WebView 差分（DEX 去重池 `171,058 → 171,233`，`+1,482 / −1,307`，净 `+175`）**：`anthropic.bard.api.v1alpha.BlockDraft` 扩展为 `doc` | `sheet` 互斥并新增 `SheetDraft`、`SheetDraftWrite`、`SheetDraftRow`、`SheetDraftCell`（`text` | `number` | `formula`）、`ClientCapabilities.draws_sheet_draft=` 与 `PublishedPageBadge`（`BETA`、`STAFF_ONLY`）；新增 `claudeai.code.diff.local_changes_fallback.tapped`、`hosted_page.renderer_gone`（`is_foreground`、`did_crash`）、`chat.thinking_save`、停止失败细分码（`nothing_stopped`、`stop_failed_reply_ended`、`status_still_working`、`left_still_connecting`、`ended_as_stopped`）、旗标 `android_code_newest_turns_first`（配套 `ReadConversationRequest.newest_messages_only=` / `ReadConversationResponse.older_messages_left_out=`）与 `claudeai_artifact_new_card_draws_early`，以及 Markdown BiDi/RTL CSS 与 `prefers-reduced-motion` / `input[type=range]` WebView 辅助脚本。
- **`*.claude.com` 白名单路径、`strings.xml` 与移除面**：新增 `https://[a-z0-9.-]+\.claude\.com(/.*)?` 及固定 SHA-256 摘要校验集（用途静态不可判）；`strings.xml` 新增 `3` 条复用既有用词的条目（`8,448 → 8,451`，去重值 `6,777 → 6,777`：`"Message"`、`"Pause"`、`"Resume"`）；移除 `android_read_left_out_code_ahead` 基线预读路径并稳定保留 `1.261126.19` 全部功能。

---

## 近期主版本基线：5.1231.0（2026-11-10，`4.x → 5.x`）

详细改动见 [claude/2026-11-10_5.1231.0.md](claude/2026-11-10_5.1231.0.md)。

- **内置浏览器 Chrome 扩展生态**
  - 主进程新增 `extensionWindow.js`、`extensionWorker.js`、`webStorePage.js` 三个核心 Bundle，接入 `https://chromewebstore.google.com` 与 Google CRX 分发更新管线，支持在内置浏览器中直接浏览、校验并安装 Chrome 扩展。
- **扩展 Agentic 桥与 1Password 自动填充**
  - 新增 `extension-host:agentic-call` 桥接协议（`agenticMode.enable/disable`、`agenticAutofill.fillCredential`），原生支持 Claude for Chrome 扩展联动与 **1Password Agentic Autofill** 登录凭据自动填充授权。
- **Cowork 插件目录与 Three.js 3D Artifact 渲染**
  - 新增 `CLAUDE_CODE_USE_COWORK_PLUGINS`、`CLAUDE_CODE_PLUGIN_CACHE_DIR` 等插件目录控制项；Web UI（`ion-dist.asar`）引入完整 Three.js WebGL 渲染管线，支持 3D Artifact 渲染。
- **运行时升级**
  - **Electron 升级至 `45.2.1`**（自 `44.9.3` 升级）。
