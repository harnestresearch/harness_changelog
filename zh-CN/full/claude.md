# Claude 最新版本改动

[English](../../full/claude.md) | 简体中文 · [精简版 (Highlight)](../claude.md) | **完整详情 (Full Detail)**

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 537 个历史版本索引（桌面端 245 个 + 移动端 292 个）见 [claude/README.md](claude/README.md)。

## 最新 Android 版本：1.261127.19（Android，2026-11-28 Play / 2026-11-29 Uptodown）

详细改动见 [claude/2026-11-28_1.261127.19.md](claude/2026-11-28_1.261127.19.md)。基于两份已归档 **Uptodown 第三方镜像** Android 12L Play 原签分包 XAPK（`1.261126.19`［`versionCode` `26112619`］→ `1.261127.19`［`versionCode` `26112719`］；Google Play 美区 `"Updated on"` 已刷新为 `"Nov 27, 2026"`，源码附 unix `1795841543`［美西 `2026-11-27 20:52:23` / UTC `2026-11-28 04:52:23` / 北京时间 `2026-11-28 12:52:23`］；Uptodown 标注 `"Nov 29, 2026"` + `"Matches the published version"`；分析样本 SHA-256 `89059ea1…87ab2b` 与 Android 12L 变体页 `/android/download/1245523370-x` 逐字节一致，主下载页 `/android/download` 展示另一非 12L 变体；第 10 个同签 Play-split 归档版［SHA-256 `305a1e8a…818b64a0`］；未做 `apksigner` 全量校验，不含 iOS，未运行 APK）的只读静态差分：

- **打包与清单**：XAPK 成员 `31 → 29`（`config.x86_64.apk` 连续第二轮缺席，语言分包 `22 → 20`：`+fi`、`+nb`、`+sw`；`−da`、`−fil`、`−ml`、`−mr`、`−tl`）；`arm64-v8a` / `armeabi-v7a` 共 `20` 个 `.so` 连续第五轮零重建（`1.261123.19`–`1.261127.19`，外层 ABI split 容器哈希不同）；base APK `1,241` 条目（`+0 / −0`；全部 `6` 个 `META-INF/services/` 文件与 `res/raw/aboutlibraries.json`［`336,980` B］逐字节一致），`resources.arsc` `758,868 → 759,044` B（`+176` B），`baseline.prof{,m}` `+486/+68` B；全部 `6` 个 DEX 重编译合计 `+120,224` B（`61,377,160 → 61,497,384` B，`classes6.dex` `+143,088` B）；`minSdk`/`targetSdk` `32`/`37`、`66` 项 `<uses-permission>` 与 `83` 个组件名称不变（清单差异仅版本号与 2 处 widget label 资源 ID）。
- **电子表格草稿、遥测、旗标与 WebView 差分（DEX 去重池 `171,058 → 171,233`，`+1,482 / −1,307`，净 `+175`）**：`anthropic.bard.api.v1alpha.BlockDraft` 扩展为 `doc` | `sheet` 互斥并新增 `SheetDraft`、`SheetDraftWrite`、`SheetDraftRow`、`SheetDraftCell`（`text` | `number` | `formula`）、`ClientCapabilities.draws_sheet_draft=` 与 `PublishedPageBadge`（`BETA`、`STAFF_ONLY`）；新增 `claudeai.code.diff.local_changes_fallback.tapped`、`hosted_page.renderer_gone`（`is_foreground`、`did_crash`）、`chat.thinking_save`、停止失败细分码（`nothing_stopped`、`stop_failed_reply_ended`、`status_still_working`、`left_still_connecting`、`ended_as_stopped`）、旗标 `android_code_newest_turns_first`（配套 `ReadConversationRequest.newest_messages_only=` / `ReadConversationResponse.older_messages_left_out=`）与 `claudeai_artifact_new_card_draws_early`，以及 Markdown BiDi/RTL CSS 与 `prefers-reduced-motion` / `input[type=range]` WebView 辅助脚本。
- **`*.claude.com` 白名单路径、`strings.xml` 与移除面**：新增 `https://[a-z0-9.-]+\.claude\.com(/.*)?` 及固定 SHA-256 摘要校验集（用途静态不可判）；`strings.xml` 新增 `3` 条复用既有用词的条目（`8,448 → 8,451`，去重值 `6,777 → 6,777`：`"Message"`、`"Pause"`、`"Resume"`）；移除 `android_read_left_out_code_ahead` 基线预读路径并稳定保留 `1.261126.19` 全部功能。

---

## 最新桌面版本：5.11492.5（2026-11-14）

详细改动见 [claude/2026-11-14_5.11492.5.md](claude/2026-11-14_5.11492.5.md)。覆盖 `mac`、`win`、`ubuntu` 三端的内嵌 Claude Code 引擎功能小版本、Office 技能安全加固与沙箱/原生件轮换重建（桌面 UI 层较 `5.11492.2` 零新增）：

- **引擎会话存储键 Schema 与受管文件读取配置键**
  - `index.chunk-BDY2-Sqh.js` 由 `739 B` 扩充至 `21 KB`，定义覆盖 `transcript`、`sessionJournal`、`agentMemory`、`tasks`、`drafts`、新 `jobs-root`、恢复副本、`pluginRegistry`/`pluginAssetCache` 及 `user`/`project`/`local` 三层 `settings` 的本地存储键校验层，并整合会话 API、新增 `setSessionArchived`; 新增企业受管键 `blockFileToolReadsOutsideWorkingDirectories`（与 `blockWritesOutsideWorkingDirectories` 并存），并在 `ion-dist` `c6f6cf4c2`（`454 KB`）补全机器级 `env.CLAUDE_CODE_AUTO_MODE_MODEL` 文档指引。
- **内置 Office 技能（`docx`/`pptx`/`xlsx`）校验器安全加固（`agentSkillsRef` `1794527255 → 1794592614`）**
  - 新增 `names_another_root()`（基于 `PureWindowsPath` 拒绝带盘符/根锚路径）、OOXML relationship 目标 `os.path.normpath` + `is_relative_to(unpacked_dir)` 包含校验（越界记入 `broken_refs`），并将 `redlining.py` 外部 `git diff` 子进程替换为带工作量上限（`_WorkSpent`）的 `SequenceMatcher`（附 `xlsx` `recalc.py` 小改）。
- **10 语种翻译追赶、`smol-bin` 再轮换与 Linux 最小增量印证**
  - `ion-dist` 10 个非英语 locale 各补齐约 `48` 键（内置浏览器扩展权限/CRX 校验提示与订阅/积分过期文案），全平台轮换 `smol-bin` 镜像；Linux `.deb`（`99` 成员）仅 `app.asar`、`ion-dist.asar`、`smol-bin.x64.img` 3 个文件变化，主二进制 `claude-desktop` 与全部原生模块逐 SHA-256 未变，反证 `darwin` 端 `26` 个重建二进制属重签轮换（Electron `45.2.1`、`eipc` 桥面、API 端点与权限规则零变化）。

---

## 上一 Android 版本：1.261126.19（Android，2026-11-28 Uptodown 镜像窗口）

详细改动见 [claude/2026-11-28_1.261126.19.md](claude/2026-11-28_1.261126.19.md)。基于两份已归档 **Uptodown 第三方镜像** Play 原签分包 XAPK（`1.261125.19`［`versionCode` `26112519`］→ `1.261126.19`［`versionCode` `26112619`］，不精确发布窗口 `2026-11-26/28`，精确发布时点未确认：Uptodown 标注 `"Nov 28, 2026"`，Google Play 美区仍为 `"Updated on Nov 26, 2026"` 与 `1.261125.19` 同一未刷新 unix `1795755160` 条目；本文分析样本 SHA-256 `c0c4f79e…` 与当前源页轮换后的 `40.5 MB` / `c35bc1af…` 容器**不同**；第 9 个同签 Play-split 归档版［SHA-256 `305a1e8a…818b64a0`］；未做 `apksigner` 全量校验，不含 iOS，未运行 APK）的只读静态差分：

- **打包与清单**：XAPK 成员 `30 → 31`，`config.x86_64.apk` 在 `1.261125.19` 回归一版后再次撤出，语言分包 `20 → 22`（`+da`、`+fil`、`+ml`、`+mr`、`+tl`；`−bn`、`−fi`、`−gu`）；`arm64-v8a` / `armeabi-v7a` 共 `20` 个 `.so` 连续第四轮零重建（`1.261123.19`–`1.261126.19`，外层 ABI split APK 容器哈希不同）；base APK `1,241` 条目（`META-INF/services/` `2` 项轮换：`p23.b3,p24.b → p24.b3,p25.b`，另 `4` 项不变），`resources.arsc` `758,616 → 758,868` B（`+252` B），`aboutlibraries.json` `336,112 → 336,980` B（`+868` B，新增 `androidx.compose:android-changed-classes`）；全部 `6` 个 DEX 体积均有变化，合计 `+92,660` B（`61,284,500 → 61,377,160` B）；`minSdk`/`targetSdk` `32`/`37`、`66` 项 `<uses-permission>` 权限集合与 `83` 个应用组件名称不变（`MessageSseService` 节点移位且两处 widget receiver `label` 资源 ID 轮换，XML 非字节级一致）。
- **安静热修代码、资源与遥测差分（DEX 去重池 `170,870 → 171,041`，`+39,035 / −38,864`，净 `+171`）**：新增 `claudeai.code.plan.opened` 遥测、两个异常类（`com.anthropic.claude.api.result.ChangeDroppedAtSignInException`、`com.anthropic.claude.bardhub.HubSendDeadlineException`）与 `strings.xml` `+3 / −0`（`"To keep your words, don’t type, send, or leave this chat."`、`"You’re signed in, but your change wasn’t saved. Try it again."`、`"Couldn’t change mode in “^1”"`），清除测试夹具 URL（`github.com/anthropics/mobile-apps`、`docs.google.com/document/d/example/edit`、示例 artifact UUID），并稳定保留 `1.261125.19` 全部功能。
- **限定采信项**：前序静态分析另称零 API 端点增删、12 项同尺寸 layout/xml 轮换与 entitlement 无变化，上述全集断言未逐项独立复现。

---

## 上一桌面版本：5.11492.2（2026-11-13）

详细改动见 [claude/2026-11-13_5.11492.2.md](claude/2026-11-13_5.11492.2.md)。覆盖 `mac`、`win`、`ubuntu` 三端的功能演进、企业治理扩面与安全加固版本（并入 `5.11492.0`）：

- **企业配置模板导出与 `SandboxNetworkAccess` 权限规则**
  - 全平台新增 `.vite/build/configTemplateWindow.js` + `.vite/renderer/config_template_window/`（约 20 文件）与 eipc `ConfigTemplateExport_$_exportTemplates(selection)`；工具权限 schema 核心白名单新增 `SandboxNetworkAccess`，将沙箱联网从 `WebFetch` 中独立拆出。
- **SSH 主机级设置、大文件分块续读与 `ion-dist` 新增面**
  - 新增 `ssh_host_settings` 与 host-key 校验豁免三态（`posture`/`redial`/`redial_unverified`）、`LocalAgentModeSessions.readOpenedFileChunk(readId)`、`ComputerUseTcc.openMicrophoneSettings`、Claude for Chrome 逐动作授权文案、MCP 连接器四类 OAuth 客户端凭据模式、按流量计费网络 12 小时推迟更新、积分购买二次核验及 Loom/Vimeo/YouTube/Google Drive 预览支持。
- **三端安全加固与沙箱镜像重建**
  - Windows `AppxManifest.xml.in` 加固 `claude://` 参数分隔（`Parameters='-- "%1"'`）；Linux `.deb` 主程序 `claude-desktop` 权限位由 `04755` 收紧为 `0755` 并补齐 `esm.sh`、`cdn.jsdelivr.net`、`cdnjs.cloudflare.com`、`unpkg.com`、`fonts.googleapis.com/gstatic` 等 Artifact CDN 白名单；全平台重建原生 MCP 组件与 Cowork `smol-bin` 虚拟机镜像。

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
