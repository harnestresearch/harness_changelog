# DSH (DeepSeek Harness) 版本变更历史

[English](../../dsh/README.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](../full/dsh/README.md)

覆盖 **DSH (DeepSeek Harness)**（`@deepseek-ai/dsh` CLI/Web 与 `@deepseek-ai/dsh-desktop`，`https://github.com/deepseek-ai/deepseek-harness`）在 `mac`、`win`、`ubuntu`、`ios`、`android` 五端的版本演进索引，当前已收录 **7** 个预发布版本（`0.2.2-rc.3` – `0.2.3-alpha.4`，2026-11-13 至 2026-12-05）。

## 五端覆盖概览

| 平台 | 分发渠道 / 包名 | 收录版本数 | 版本范围 | 最新版本 |
|---|---|---|---|---|
| `mac` | macOS（`@deepseek-ai/dsh` npm CLI/Web 与 `@deepseek-ai/dsh-desktop` `mac-arm64` / `mac-x64`） | 7 | `0.2.2-rc.3` – `0.2.3-alpha.4` | [0.2.3-alpha.4](2026-12-05_0.2.3-alpha.4.md)（预发布） |
| `win` | Windows（`@deepseek-ai/dsh` npm CLI/Web 与 `@deepseek-ai/dsh-desktop` `win-x64` NSIS） | 7 | `0.2.2-rc.3` – `0.2.3-alpha.4` | [0.2.3-alpha.4](2026-12-05_0.2.3-alpha.4.md)（预发布） |
| `ubuntu` | Ubuntu / Linux（`@deepseek-ai/dsh` npm CLI/Web） | 7 | `0.2.2-rc.3` – `0.2.3-alpha.4` | [0.2.3-alpha.4](2026-12-05_0.2.3-alpha.4.md)（预发布） |
| `ios` | 独立 DSH iOS 客户端 | 0 | _暂无独立移动端版本_ | — |
| `android` | 独立 DSH Android 客户端 | 0 | _暂无独立移动端版本_ | — |

## 桌面端与 CLI/Web 版本索引（`mac` / `win` / `ubuntu`，最新 → 最早）

| 版本 | 覆盖平台 | 发布日期 | 核心亮点 |
|---|---|---|---|
| [0.2.3-alpha.4](2026-12-05_0.2.3-alpha.4.md) _（预发布）_ | `mac`、`win`、`ubuntu` | 2026-12-05 | 实验性 SSH **Environment** 远端执行插件（列入 `HIDDEN_BUNDLES` 且默认关闭，在沙箱策略下将文件/搜索/Shell/PTC 路由至 `~/.ssh/config` 主机）与实验性 **会话续跑** 插件（稳定重启自动续跑、快速异常退出弹出 Web 恢复卡片）；命令行安装的 IM 包新增侧栏 **机器人** 管理（扫码/凭据接入飞书/Lark 与 QQ）、QQ 合并转发与附件解析，另新增独立 MTProto **Telegram** 适配器（未入 `im-bundle`）；Windows `x64` 桌面版与 npm 包随包附带瘦身 `.NET Framework` CUA 辅助程序，新增 Windows 后台键鼠、默认阻止系统键鼠需显式开启、macOS 用户操作仲裁与多桌面/遮挡处理及 CUA 对话操作卡片/截图；桌面端开放 `stable`/`develop`/隐藏 `nightly` 三渠道并默认启用隐藏 `remote-config` 缓存；会话日志默认限发 `deepseek.com` 且 OTel 默认按批上报；`dsh-session` 拆分 `dsh-session-store`/`dsh-session-data`、`pi-ai` 升至 `1.8.0`（Gemini `xhigh`）、可替换 `ui-react`、TS 6/7/`tsrs` 构建、插件升级修复技能、工作区「归档所有会话」、启动/界面提速、自有 Markdown 公式语法及 Cordis `ctx.emit()` 错误隔离（新增 `24` 条、更新 `1` 条升级指南） |
| [0.2.3-alpha.3](2026-11-28_0.2.3-alpha.3.md) _（预发布）_ | `mac`、`win`、`ubuntu` | 2026-11-28 | 语音输入新增 DeepSeek 云端识别（默认改为 `auto` 优先云端）并新增实验性语音朗读插件；桌面端专属实验性 Office 原生只读预览（macOS/Windows，共享纹理 + LibreOffice Kit `0.2.4`）；命令行安装实验性 IM 即时通讯插件（飞书/Lark 与 QQ）及 `/side` 侧栏对话；插件页实验性「连接器」标签（官方连接器与自定义 MCP）及默认开启的连接器推荐卡片；代码审阅页统一支持 GitHub PR 与 GitLab MR、本地文件暂存还原与链接工作树 `.git` 提交授权（macOS/Linux）；`apply_patch` 默认跟随 `edit` 开启；客户端升级至 React 19、`ui-slots`/`ui-primitives`/`ui-dockkit` 转为动态插件、按包实验性 JS/样式隔离、可组合 `tool-registry-{native,ptc}`、`document_*` 文档工具 + Poppler PDF + Linux 原生 glibc LibreOffice、Computer Use 增强、桌面端默认 `stable` 更新渠道、`sdk` 纳入 `cordis_inspect`/`mcp-manager` 及 SQLite v3 单行事件存储（新增 `30` 条、更新 `3` 条升级指南） |
| [0.2.3-alpha.2](2026-11-22_0.2.3-alpha.2.md) _（预发布）_ | `mac`、`win`、`ubuntu` | 2026-11-22 | 将 `engines.node` 由 `>=24.9.0` 提高至 `^24.22.3 \|\| >=26.13.1`（允许 `24.x >= 24.22.3` 与 `>=26.13.1` 含 semver `27+`，排除 `<24.22.3`、全部 `25.x` 与 `26.0.0`–`26.13.0`；仅清单声明无 CLI 启动拦截，严格 `=== 24.22.3` 仅限 CI `DSH_NODE_COMPAT_BUILD=1` 与内置运行时/exe 打包），同步升级 `undici` 安全固定（`6.29.1`/`7.30.2`/`8.12.4`）、桌面端 Electron `^44.11.5` + `node-addon-require-builtin ^0.1.10`、内置主运行时/Python 单文件 exe 至 Node `24.22.3`，并将 9 个 vendor 包升至 `*-alpha.1`（新增 `1` 条升级指南；相较 `alpha.1` 无产品/UI 功能变更） |
| [0.2.3-alpha.1](2026-11-22_0.2.3-alpha.1.md) _（预发布）_ | `mac`、`win`、`ubuntu` | 2026-11-22 | 插件页统一连接器账号与 MCP OAuth、按需加载 MCP 工具及 7 个独立可选连接器（**Linear**、**Notion**、**腾讯文档**、**飞书**、**企业微信**、**腾讯会议**、**钉钉**）；Web 远程登录/二维码/设备配对与默认强制鉴权 `webServer`；可停靠会话状态面板与跨端已读/未读状态；实验性 Git 仓库插件源、时间线插件、代码审阅页（GitHub PR）与 GitLab 会话 MR 支持；`workspace-write` 随会话实时 `cwd` 切换（移除 `working_directory`）、统一 `ctx.deepseekAuth`（保留 `rc.5` 搜索计费边界）、Cordis `4.0.0-rc.12`、Node PTC 持久作用域 REPL 默认启用并移除 Python PTC、实验性 Windows CUA / `cua-mcp`、`/office` 合并 + `pypdf` 及可选实验性 SQLite 会话存储（新增 `55` 条、更新 `2` 条升级指南） |
| [0.2.2-rc.5](2026-11-18_0.2.2-rc.5.md) _（预发布）_ | `mac`、`win`、`ubuntu` | 2026-11-18 | 网页搜索默认改为 **自动选择**，将 `deepseek-official` / `deepseek-account` 路由搜索分流至 **DeepSeek 服务端搜索**（8 语种由 **DeepSeek（旧版）** 更名；官方声明免按次费但消耗辅助模型 token）、其余路由及模型外调用分流至 **DeepSeek Search API**，支持提取内联 `web_search_result.snippet` 摘要，并新增 `1` 条自定义网关升级指南 |
| [0.2.2-rc.4](2026-11-18_0.2.2-rc.4.md) _（预发布）_ | `mac`、`win`、`ubuntu` | 2026-11-18（UTC+8） | DeepSeek 流式 `stop_reason: "refusal"` 改为先上报计费用量再抛不可重试的 `CONTENT_REFUSED`（附 `stop_details.explanation`，撤回 Web 半截草稿，含 `1` 条替代 `MALFORMED_RESPONSE` 的 SDK/事件升级指南），桌面端 LiveShare 网关工作进程透传 `ELECTRON_RUN_AS_NODE` 解决被单实例锁终止导致无法创建分享的问题 |
| [0.2.2-rc.3](2026-11-13_0.2.2-rc.3.md) _（预发布）_ | `mac`、`win`、`ubuntu` | 2026-11-13 | 新增实验性插件「DeepSeek 会话导入」（支持上传 `deepseek_data-*.zip` 转为所选工作区可续聊会话，覆盖 8 种语言）、`sidebar.session.action` 侧栏槽位与可复用 `workspace.picker` 选择器工厂、会话日志 ZIP 导出缺失附件容错（`attachments-missing.txt` 与流清理）、Windows NSIS 更新重启目录锁修复及 CI `bubblewrap` 校验缓存（无破坏性变化） |
