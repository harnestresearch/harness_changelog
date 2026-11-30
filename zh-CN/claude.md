# Claude 最新版本改动

[English](../claude.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](full/claude.md)

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 537 个历史版本索引（桌面端 245 个 + 移动端 292 个）见 [claude/README.md](claude/README.md)。

## 最新 Android 版本：1.261127.19（Android，2026-11-28 Play / 2026-11-29 Uptodown）

核心亮点见 [claude/2026-11-28_1.261127.19.md](claude/2026-11-28_1.261127.19.md)，完整技术细节见 [full/claude/2026-11-28_1.261127.19.md](full/claude/2026-11-28_1.261127.19.md)。_（Google Play 美区 `"Updated on"` 已刷新为 `"Nov 27, 2026"`，源码附 unix `1795841543`［美西 `2026-11-27 20:52:23` / UTC `2026-11-28 04:52:23` / 北京时间 `2026-11-28 12:52:23`］；Uptodown 标注 `"Nov 29, 2026"` + `"Matches the published version"`。基于已归档 **Uptodown 第三方镜像** Android 12L Play 原签分包 XAPK `1.261126.19 → 1.261127.19`［样本 `89059ea1…`，与变体页 `/android/download/1245523370-x` 逐字节一致］静态对比；Uptodown 主下载页 `/android/download` 展示另一非 12L 变体容器且未分析。未做 `apksigner` 全量校验，不涵盖 iOS，未运行 APK，静态在场不代表已放量。）_

- **电子表格草稿 / Artifact 结构进场（`BlockDraft.sheet` 与 `SheetDraft*`）**：将 `BlockDraft` 扩展为 `doc` | `sheet` 互斥联合体，新增四条 `anthropic.bard.api.v1alpha` 电子表格 protobuf 模型（`SheetDraft`、`SheetDraftWrite`、`SheetDraftRow`、`SheetDraftCell`［`text` | `number` | `formula` 互斥］）、`draws_sheet_draft=` 客户端能力标记与 `PublishedPageBadge`（`BETA`、`STAFF_ONLY`；仅静态在场）。
- **Artifact 渲染增强、最新轮次优先、停止错误细化与新遥测**：更新 Markdown Artifact 双向/RTL CSS（`unicode-bidi: plaintext`、逻辑起始边内边距与边框），新增 `prefers-reduced-motion` 与 `input[type=range]` WebView 辅助脚本，引入 `android_code_newest_turns_first`（配套 `newest_messages_only=` / `older_messages_left_out=`）与 `claudeai_artifact_new_card_draws_early`，细化停止请求错误码（`nothing_stopped`、`stop_failed_reply_ended`、`status_still_working`、`left_still_connecting`、`ended_as_stopped`），并新增 `claudeai.code.diff.local_changes_fallback.tapped`、`hosted_page.renderer_gone` 与 `chat.thinking_save`。
- **新增 `*.claude.com` 白名单路径、资源条目与打包稳定性**：新增 `https://[a-z0-9.-]+\.claude\.com(/.*)?` 正则及固定 SHA-256 摘要校验集（用途静态不可判）与 3 条复用既有用词的 `strings.xml` 条目（`"Message"`、`"Pause"`、`"Resume"`，去重值零新增），移除 `android_read_left_out_code_ahead` 并保留 `1.261126.19` 全部功能。已归档 XAPK 成员 `31 → 29`（语言分包 `22 → 20`：`+fi`、`+nb`、`+sw`；`−da`、`−fil`、`−ml`、`−mr`、`−tl`；`config.x86_64.apk` 连续第二轮缺席），`arm64-v8a` / `armeabi-v7a` 共 `20` 个 `.so` 库连续第五轮逐字节一致（`1.261123.19`–`1.261127.19`），总 DEX 净增 `+120,224` B（约 `+0.12` MB），`aboutlibraries.json` 逐字节一致，`minSdk`/`targetSdk` `32`/`37`、`66` 项 `<uses-permission>` 与 `83` 个组件名称不变。

---

## 最新桌面版本：5.11492.5（2026-11-14）

核心亮点见 [claude/2026-11-14_5.11492.5.md](claude/2026-11-14_5.11492.5.md)，完整技术细节见 [full/claude/2026-11-14_5.11492.5.md](full/claude/2026-11-14_5.11492.5.md)。

- **企业受管文件读取策略与自动模式说明完善**：新增企业受管配置键 `blockFileToolReadsOutsideWorkingDirectories` 以管控 auto-mode 下工作目录外文件读取授权提示，并在管理设置文档中补充整机级 `env.CLAUDE_CODE_AUTO_MODE_MODEL` 覆盖自动模式审阅模型的说明。
- **内置 Office 文档技能安全加固与大文档比对防耗尽**：加固内置 `docx`、`pptx`、`xlsx` 技能校验器以拦截 Windows 盘符/根路径穿越及越界 OOXML 关系引用，并将修订比对（redlining）改为带工作量上限的序列比对算法以防超大文档耗尽资源。
- **内嵌引擎会话存储键校验层与多语种翻译补齐**：在内嵌 Claude Code 引擎中建立覆盖会话记录、任务、草稿、`jobs-root` 及三层设置的存储键校验体系与 `setSessionArchived` 归档支持，轮换全端 Cowork 沙箱镜像，并为 10 个非英语语种补齐约 48 条扩展与订阅确认文案（桌面英文界面较 `5.11492.2` 无新增变化）。

---

## 上一 Android 版本：1.261126.19（Android，2026-11-28 Uptodown 镜像窗口）

核心亮点见 [claude/2026-11-28_1.261126.19.md](claude/2026-11-28_1.261126.19.md)，完整技术细节见 [full/claude/2026-11-28_1.261126.19.md](full/claude/2026-11-28_1.261126.19.md)。_（不精确发布窗口 `2026-11-26/28`，精确发布时点未确认：Uptodown 标注 `"Nov 28, 2026"`，Google Play 美区仍显示 `"Updated on Nov 26, 2026"` 与 `1.261125.19` 同一未刷新 unix `1795755160` 条目。基于已归档 **Uptodown 第三方镜像** Play 原签分包 XAPK `1.261125.19 → 1.261126.19`［样本 `c0c4f79e…`］静态对比；当前 Uptodown 源页已轮换为另一份 `40.5 MB` / `c35bc1af…` 容器且未分析。未做 `apksigner` 全量校验，不涵盖 iOS，未运行 APK，静态在场不代表已放量。）_

- **安静的小热修（仅新增 3 条英文文案）**：`strings.xml` 仅 `+3 / −0`（按包内原样排印符号摘录）：`"To keep your words, don’t type, send, or leave this chat."`、`"You’re signed in, but your change wasn’t saved. Try it again."` 与 `"Couldn’t change mode in “^1”"`（前序静态分析分别解读为听写保词、登录后未存重试与模式切换失败提示；仅静态在场）。
- **计划面板遥测、2 个异常类与测试夹具清理**：新增 `claudeai.code.plan.opened` 遥测与两个异常类（`com.anthropic.claude.api.result.ChangeDroppedAtSignInException`、`com.anthropic.claude.bardhub.HubSendDeadlineException`），清理 DEX 池残留测试 URL（`github.com/anthropics/mobile-apps`、`docs.google.com/document/d/example/edit`、示例 artifact UUID），并稳定延续 `1.261125.19` 的全部功能。
- **分包变动与原生库稳定**：已归档 XAPK 成员 `30 → 31`，`config.x86_64.apk` 在 `1.261125.19` 回归后再次撤出，语言分包 `20 → 22`（`+da`、`+fil`、`+ml`、`+mr`、`+tl`；`−bn`、`−fi`、`−gu`），`arm64-v8a` / `armeabi-v7a` 共 `20` 个原生 `.so` 库连续第四轮逐字节一致（`1.261123.19`–`1.261126.19`，外层 ABI split APK 哈希不同），总 DEX 仅增 `+92,660` B（约 `+0.09` MB），`minSdk`/`targetSdk` `32`/`37`、`66` 项 `<uses-permission>` 权限集合与 `83` 个组件名称不变。

---

## 上一桌面版本：5.11492.2（2026-11-13）

核心亮点见 [claude/2026-11-13_5.11492.2.md](claude/2026-11-13_5.11492.2.md)，完整技术细节见 [full/claude/2026-11-13_5.11492.2.md](full/claude/2026-11-13_5.11492.2.md)。

- **企业受管配置模板导出与计量网络更新控制**：新增企业配置模板导出窗口以便在 macOS 与 Windows 上批量部署受管配置，完善强制更新重启策略与统一管理台指引，并支持在按流量计费网络下最长推迟 12 小时下载更新。
- **独立沙箱网络权限与 Chrome 细粒度动作授权**：将沙箱联网拆分为独立的 `SandboxNetworkAccess` 规则，并在 Claude for Chrome 中新增点击、输入、滚动、截图及读取页面网络请求等逐动作授权确认。
- **SSH 主机设置、大文件分块读取与安全加固**：新增 SSH 主机级配置与密钥校验诊断、本地会话大文件分块续读、MCP 连接器四类 OAuth 凭据模式及 Loom/Vimeo/YouTube/Google Drive 预览；同时加固 Windows `claude://` 参数防注入并补齐 Linux 端 Artifact CDN 白名单。

---

## 近期大版本基线：5.1231.0（2026-11-10，`4.x → 5.x`）

核心亮点见 [claude/2026-11-10_5.1231.0.md](claude/2026-11-10_5.1231.0.md)，完整技术细节见 [full/claude/2026-11-10_5.1231.0.md](full/claude/2026-11-10_5.1231.0.md)。

- **内置浏览器支持安装 Chrome 扩展**：支持在内置浏览器中直接访问 Chrome 应用商店浏览、安装、管理与卸载扩展程序。
- **1Password 登录凭据自动填充**：支持在浏览器自动化操作中授权调用 1Password 完成账号自动填充。
- **交互式 3D Artifact 渲染与运行时升级**：Artifact 新增三维模型与场景渲染能力，支持加载 Cowork 插件，并完成桌面底层运行时大版本升级。
