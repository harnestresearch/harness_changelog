# Claude 最新版本改动

[English](../claude.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](full/claude.md)

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 540 个历史版本索引（桌面端 247 个 + 移动端 293 个）见 [claude/README.md](claude/README.md)。

## 最新桌面版本：18.19841.1（macOS / Windows，2026-12-02）

核心亮点见 [claude/2026-12-02_18.19841.1.md](claude/2026-12-02_18.19841.1.md)，完整技术细节见 [full/claude/2026-12-02_18.19841.1.md](full/claude/2026-12-02_18.19841.1.md)。_（macOS `RELEASES.json` `pub_date` 北京时间 `2026-12-02 04:48:35` / `2026-12-01T20:48:35.035Z`；Windows `RELEASES` 源北京时间 `2026-12-02 05:38:05`；共享构建产物 ID `8de9990d09702d40816f7eba4cbf8cdb52d52f5b`；距 `18.19841.0` 约 13.5 小时；官方未发布更新说明。基于官方 macOS `darwin-universal` `.zip` 与 Windows `win32-x64` `.msix` 对 `18.19841.0 → 18.19841.1` 的静态对比。不含 Linux：`2026-12-02` 实拉官方 APT 索引最高仍为 `6.28899.6`。未执行 macOS `codesign` 信任链或 Windows Authenticode/BlockMap 全量验签，未运行任何包体，静态在场不代表已全量放量。）_

- **内置 Agent SDK 与 CLI 增量推进（`0.3.332 → 0.3.334`），Desktop 本体与前端零功能改动**：将内置 `@anthropic-ai/claude-agent-sdk` 升级至 `0.3.334`、内嵌 Claude Code CLI 清单推进至 `2.1.334` 并例行续期 `model-catalog` 快照（`6538 → 6592`）；Electron 维持 `45.4.1`，客户端外壳、Web 前端、网络端点、IPC 通道、可用性 gate 与原生二进制均零功能代码变动。
- **安全治理、Git Worktree 与事件流加固**：强化 macOS 受管 plist 校验，细化鉴权拒收分类与权限审批上下文，新增临时目录属主校验与描述符递归删除防竞态风险，独立封装 `git worktree list`（禁 hooks/fsmonitor 并防 macOS CLT 弹窗），补充 SSE 令牌拒收回退与 Worker 400 限断，移除旧版 CCR worker socket 与 SDK 内 Windows PowerShell 预热池，并剥离文件索引 Worker 的全部 AJV 依赖（缩减约 `95 KB`）。
- **内置 Office 技能（`docx`、`pptx`、`xlsx`）三项 Windows 兼容修复**：修复非 UTF-8 标准输出编码异常（`validate.py`），并将主题校验（`validators/base.py`）与 PowerPoint 清理（`pptx/scripts/clean.py`）改用 POSIX 路径以解决 Windows 反斜杠匹配失效。

---

## 上一桌面版本：18.19841.0（macOS / Windows，2026-12-01）

核心亮点见 [claude/2026-12-01_18.19841.0.md](claude/2026-12-01_18.19841.0.md)，完整技术细节见 [full/claude/2026-12-01_18.19841.0.md](full/claude/2026-12-01_18.19841.0.md)。_（macOS `RELEASES.json` `pub_date` 北京时间 `2026-12-01 15:16:23` / `2026-12-01T07:16:23.913Z`；Windows `RELEASES` 源北京时间 `2026-12-02 02:51:44`；共享构建产物 ID `fa9c8f30f870383dab97f3904d5d5af1ef6a790b`；官方未发布更新说明。基于官方 macOS `darwin-universal` `.zip` 与 Windows `win32-x64` `.msix` 对 `7.37095.0`［2026-11-24］→ `18.19841.0`［2026-12-01］的静态对比，标志着第五次纪元切换［`7.x → 18.x`］；中间 `6.x`/`7.x` 桌面版未收录于本仓库，`5.11492.5` 并非对比基线。不含 Linux：`2026-12-02` 实拉官方 APT 索引最高仍为 `6.28899.6`。未执行 Authenticode/`codesign` 证书链校验，未运行任何包体，静态在场不代表已全量放量。）_

- **Projects 对话化重构与 iOS/Android 模拟器编排**：将项目重塑为与 Claude 的对话形态（*"A project is now a conversation with Claude"*，新增项目文件夹/云项目上限、暂停项目、项目与 Library 存储管理、项目↔任务共享记忆及 `code.claude.com/docs/en/claude-projects`），并上线 iOS 模拟器与 Android 模拟器编排流（Xcode 走 Mac App Store 安装流、启动/附着/重启、Android 模拟器创建/删除/擦除/空闲关停，以及日志与屏幕元素读取授权；Windows 端对应远程 Mac 桥接语义）。
- **Artifact 应用化权限面、消息撤回、后台 Subagent 与工作区集成**：新增将 Artifact 安装为应用的权限面（通知、快捷键、菜单栏托盘、浮窗与跨机联动免再询问授权）、受控 `unsend` 消息撤回、后台 subagent 状态计数（`failed`/`completed`/`stopped`）与安全警告归属、PR 合并队列退出诊断、提醒与定时任务关停诊断、Windows WSL 能力补全（`wslLocalFiles`/`wslMcp`/`wslPreview`/`wslRoutines`/`wslTerminal`/`wslForkSession`）、Google Drive 文件/文件夹双入口、Office 审批提示、*"Add a folder Claude can use without asking"* 及企业版 Sonnet 4.5 弃用提示文案（服务端时点，仅静态文案）。
- **Electron 45.4.1、多语言 Artifact 预览壳与大规模翻译交付**：连续六版锁定后首次将 Electron 由 `45.3.3` 升级至 `45.4.1`；Artifact `frame-shell` 首次随包提供覆盖 `11` 语种的本地化目录；完成大规模翻译交付（`en-US` `+2,168 / −886` 键至 `49,012`）；新增前端 Artifact 引擎、预览拒绝变换与 Monaco Web Workers，并升级原生图像编解码、macOS 无障碍与 Cowork 虚拟机组件。

---

## 最新 Android 版本：1.261130.19（Android，2026-12-01 Play / 2026-12-02 Uptodown）

核心亮点见 [claude/2026-12-01_1.261130.19.md](claude/2026-12-01_1.261130.19.md)，完整技术细节见 [full/claude/2026-12-01_1.261130.19.md](full/claude/2026-12-01_1.261130.19.md)。_（Google Play 美区 `"Updated on"` 已刷新为 `"Nov 30, 2026"`，源码附 unix `1796102538`［美西 `2026-11-30 21:22:18` / UTC `2026-12-01 05:22:18` / 北京时间 `2026-12-01 13:22:18`］；Uptodown 标注 `"Dec 2, 2026"` + `"Matches the published version"`。基于已归档 **Uptodown 第三方镜像** Android 12L Play 原签分包 XAPK `1.261127.19 → 1.261130.19`［样本 `bd63f5fc…`，与变体页 `/android/download/1246824846-x` 逐字节一致］静态对比；Uptodown 主下载页 `/android/download/1246784640` 展示另一 API 10 变体且未分析。未做 `apksigner` 全量校验，不涵盖 iOS，未运行 APK，静态在场不代表已放量。）_

- **短信两步验证（2FA / MFA）、在线态 gRPC 服务与 `BlockDraft` `2 → 5` 变体**：新增完整客户端短信两步验证注册/校验链路（`auth/mfa`、`auth/mfa/sms/enroll/{send,verify}`、`TwoStepVerificationSetUpScreen` 及 6 位验证码/SSO/企业限制提示）；新增 `AppPresenceService/ReportAppPresence` gRPC 在线态上报服务；将 `BlockDraft` 扩至 5 种互斥变体（`doc`、`sheet`、`quiz`、`translation`、`link_preview` + 三枚 `*_while_written` 旗标），并新增 `sidebar_changes`（`ADD_TO_SECTION`/`MOVE`/`PIN`/`UNPIN`）与 `setting_change`（偏好浏览器）工具展示载荷（仅静态在场）。
- **Claude Code / Remote Control / Clawd、语音文字输入、会话已读状态与 Artifact PDF 导出**：新增 `v1/code/environment-repositories`、`v1/code/sessions/{sessionId}/voice-call-opening`、批量化 `thread_outputs`、Remote Control 桌面防休眠/CLI 引导文案（`Prefer CLI?`）与 `claudeai_code_{connect,pull}_clawd` 旗标；语音通话新增通话中文字框遥测、蓝牙/静音检测与单次通话切模型提示；接入 `"Mark as read"` / `"Mark as unread"` 会话已读状态、Artifact `"Remove from list"`（`frame/viewed/{id}`）/重命名/`"Report in browser"` 及 PDF 导出进度/取消/损坏提示。
- **年龄信号、支付核验、多窗口加固、Pegasus 语法包与原生库稳定**：深化 Google Play Age Signals 授权/状态读取并新增 `biology`/`cybersecurity`/`general safeguards` 分类文案，新增 `VerifyPurchaseNotice` + `Organization.merchant_of_record`，重构个人财务 Plaid 多银行向导，加固 `NewWindowActivity` 多窗口任务隔离，并新增 3 份 LPeg/Pegasus 语法包（`dax`、`stata`、`vb`，`38 → 41`，`aboutlibraries.json` 新增 `LPeg`/`R8`）。base APK 净增 `+676.2` KB（DEX `+673,296` B；`strings.xml` 去重值 `+116 / −44`），`arm64-v8a`/`armeabi-v7a` 共 `20` 个 `.so` 连续第六轮零重建（`1.261123.19`–`1.261130.19`），`config.x86_64.apk` 连续三轮缺席，语言分包 `20 → 17`（`+bn/gu/ml`、`−fi/hi/ko/nb/sv/sw`），`minSdk`/`targetSdk` `32`/`37`、`66` 项 `<uses-permission>` 与 `83` 个组件名称不变。

---

## 上一 Android 版本：1.261127.19（Android，2026-11-28 Play / 2026-11-29 Uptodown）

核心亮点见 [claude/2026-11-28_1.261127.19.md](claude/2026-11-28_1.261127.19.md)，完整技术细节见 [full/claude/2026-11-28_1.261127.19.md](full/claude/2026-11-28_1.261127.19.md)。_（Google Play 美区 `"Updated on"` 已刷新为 `"Nov 27, 2026"`，源码附 unix `1795841543`［美西 `2026-11-27 20:52:23` / UTC `2026-11-28 04:52:23` / 北京时间 `2026-11-28 12:52:23`］；Uptodown 标注 `"Nov 29, 2026"` + `"Matches the published version"`。基于已归档 **Uptodown 第三方镜像** Android 12L Play 原签分包 XAPK `1.261126.19 → 1.261127.19`［样本 `89059ea1…`，与变体页 `/android/download/1245523370-x` 逐字节一致］静态对比；Uptodown 主下载页 `/android/download` 展示另一非 12L 变体容器且未分析。未做 `apksigner` 全量校验，不涵盖 iOS，未运行 APK，静态在场不代表已放量。）_

- **电子表格草稿 / Artifact 结构进场（`BlockDraft.sheet` 与 `SheetDraft*`）**：将 `BlockDraft` 扩展为 `doc` | `sheet` 互斥联合体，新增四条 `anthropic.bard.api.v1alpha` 电子表格 protobuf 模型（`SheetDraft`、`SheetDraftWrite`、`SheetDraftRow`、`SheetDraftCell`［`text` | `number` | `formula` 互斥］）、`draws_sheet_draft=` 客户端能力标记与 `PublishedPageBadge`（`BETA`、`STAFF_ONLY`；仅静态在场）。
- **Artifact 渲染增强、最新轮次优先、停止错误细化与新遥测**：更新 Markdown Artifact 双向/RTL CSS（`unicode-bidi: plaintext`、逻辑起始边内边距与边框），新增 `prefers-reduced-motion` 与 `input[type=range]` WebView 辅助脚本，引入 `android_code_newest_turns_first`（配套 `newest_messages_only=` / `older_messages_left_out=`）与 `claudeai_artifact_new_card_draws_early`，细化停止请求错误码（`nothing_stopped`、`stop_failed_reply_ended`、`status_still_working`、`left_still_connecting`、`ended_as_stopped`），并新增 `claudeai.code.diff.local_changes_fallback.tapped`、`hosted_page.renderer_gone` 与 `chat.thinking_save`。
- **新增 `*.claude.com` 白名单路径、资源条目与打包稳定性**：新增 `https://[a-z0-9.-]+\.claude\.com(/.*)?` 正则及固定 SHA-256 摘要校验集（用途静态不可判）与 3 条复用既有用词的 `strings.xml` 条目（`"Message"`、`"Pause"`、`"Resume"`，去重值零新增），移除 `android_read_left_out_code_ahead` 并保留 `1.261126.19` 全部功能。已归档 XAPK 成员 `31 → 29`（语言分包 `22 → 20`：`+fi`、`+nb`、`+sw`；`−da`、`−fil`、`−ml`、`−mr`、`−tl`；`config.x86_64.apk` 连续第二轮缺席），`arm64-v8a` / `armeabi-v7a` 共 `20` 个 `.so` 库连续第五轮逐字节一致（`1.261123.19`–`1.261127.19`），总 DEX 净增 `+120,224` B（约 `+0.12` MB），`aboutlibraries.json` 逐字节一致，`minSdk`/`targetSdk` `32`/`37`、`66` 项 `<uses-permission>` 与 `83` 个组件名称不变。

---

## 近期大版本基线：5.1231.0（2026-11-10，`4.x → 5.x`）

核心亮点见 [claude/2026-11-10_5.1231.0.md](claude/2026-11-10_5.1231.0.md)，完整技术细节见 [full/claude/2026-11-10_5.1231.0.md](full/claude/2026-11-10_5.1231.0.md)。

- **内置浏览器支持安装 Chrome 扩展**：支持在内置浏览器中直接访问 Chrome 应用商店浏览、安装、管理与卸载扩展程序。
- **1Password 登录凭据自动填充**：支持在浏览器自动化操作中授权调用 1Password 完成账号自动填充。
- **交互式 3D Artifact 渲染与运行时升级**：Artifact 新增三维模型与场景渲染能力，支持加载 Cowork 插件，并完成桌面底层运行时大版本升级。
