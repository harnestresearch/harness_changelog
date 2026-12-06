# Cursor 最新版本改动

[English](../cursor.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](full/cursor.md)

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 450 个历史版本索引（含 430 个桌面版本至 `3.33.23` 与 20 个 iOS 版本至 `ios-1.17.0`；`3.30.14` 至 `3.32.10` 之间的中间桌面版本含 `3.32.4` 尚未收录至本仓库；独立 Android 端暂未发布）见 [cursor/README.md](cursor/README.md)。

## 3.33.23（2026-12-04）

核心亮点见 [cursor/2026-12-04_3.33.23.md](cursor/2026-12-04_3.33.23.md)，完整技术细节见 [full/cursor/2026-12-04_3.33.23.md](full/cursor/2026-12-04_3.33.23.md)。_（官方 CDN 发布时间：Windows `x64` User Setup 北京时间 `2026-12-04 15:15:06` / `07:15:06` GMT，Windows `x64` System Setup 与 macOS `15:15:04` / `07:15:04` GMT，Ubuntu/Linux `15:19:16` / `07:19:16` GMT；官方尚未发布 `3.33.23` 更新说明。本篇对比 **`3.32.25 → 3.33.23`**；代码级静态 diff 覆盖 Linux `x86_64` AppImage，Windows/macOS 仅作包身份与同一构建核对，iOS 不在覆盖范围。）_

### 核心亮点

- **本地守护进程云端会话桥接与登录流重做**：`agent-host-daemon` 首次内置云端 `bc-` 会话桥接能力（`launch`/`attach`/`send` + GitHub/Origin 仓库提供方）；登录链路重做待定链接确认生命周期、多账号切换 `switch_proof`、Castle 反滥用评分、应用证明扩展点与活跃会话管理元数据（`last_active_at`/`last_ip`/`last_location`/`client_type`）。
- **Linux 主二进制更名 `grokbuild`、自动更新恢复提示与新界面能力**：Linux 主可执行文件由 `cursor` 更名为 `grokbuild`（底层 Electron `43.8.9` 逐字节未变，桌面入口/`bin`/`AppRun` 全同步），新增自动更新失败手动下载与 AppImage 可写目录提示；全链路接入默认关闭的消息表情反应与表情数据集，补齐会话内容搜索文案、`cursor-light-warm` 主题、`pt-PT`/`sv` 语言包、受开关门控的归因问卷/Connect 卡片及三层 VSIX 拦截提示。
- **企业管理面板扩容、MCP URL 安全校验与冻结的工具/远控基线**：企业后台大幅扩充服务账号预算、xAI Profile/已连接应用、GrokBot 属性墙与消费/ROI 报表、Tailnet 共享设备及混合托管 Bitbucket/Azure DevOps 仓库；新增 MCP 资源 URL 协议/凭据校验、URL elicitation、默认关闭 OAuth CIMD 与结构化审批原因（`AgentHostApprovalReasonKind`），并拆分 `molten` 模块（净缩约 `700 KB`，移除 `dune-devtools` 与 `@pierre/highlights`），内置智能体工具与远程控制保持冻结。

---

## 较早收录版本：3.32.25（2026-12-02）

核心亮点见 [cursor/2026-12-02_3.32.25.md](cursor/2026-12-02_3.32.25.md)，完整技术细节见 [full/cursor/2026-12-02_3.32.25.md](full/cursor/2026-12-02_3.32.25.md)。_（官方 CDN 发布时间：Windows `x64` User Setup 北京时间 `2026-12-02 06:02:08` / `2026-12-01 22:02:08` GMT，Windows `x64` System Setup 与 macOS `06:02:07` / `22:02:07` GMT，Ubuntu/Linux `06:06:25` / `22:06:25` GMT；官方尚未发布 `3.32.25` 更新说明。本篇对比 **`3.32.24 → 3.32.25`**；代码级静态 diff 覆盖 Linux `x86_64` AppImage，Windows/macOS 仅作包身份与同一构建核对，iOS 不在覆盖范围。）_

### 核心亮点

- **SSH Askpass 安全重做与守护进程退出日志脱敏**：废弃环境变量直传明文密钥，改为防符号链接劫持的受控密钥文件 + 随机 nonce + HMAC-SHA256 恒定时间校验，在 Windows 端强制目录与命名管道单主体 ACL 并拒绝重解析点，并新增守护进程异常退出日志自动脱敏（`<|SECRET_TEXT_OMITTED|>`）。
- **企业系统根证书/代理路由与聊天导入器可靠性加固**：本地 `agent-host-daemon` 新增独立工作线程异步加载系统根证书（5 秒超时安全降级）、`HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY` 环境代理路由、迁移 spool 批处理上限及 Shell 背压抑制；聊天导入器引入按 V8 堆动态缩放的检查点预算、磁盘满检测（`ENOSPC`/SQLite 满）、中断恢复与反复崩溃会话暂时搁置。
- **远端扩展宿主熔断、REST MCP 鉴权与冻结基线**：远端扩展宿主 5 分钟内失联 3 次即触发熔断提示（本版唯一新增 NLS 词条）并令 Agent Host 桥接快速失败；跨共享/CLI 进程统一扩展安装拦截分类；Cursor 托管 REST MCP 自动附加 Bearer 令牌；Electron `43.8.9`、RPC（`2,951`）、开关（`1,126`）、动态配置（`298`）、工具（`74`）与品牌面整体冻结（唯一新增协议字段：`BackgroundComposer.windows_workspace_root_path`）。

---

## 较早收录版本：3.32.24（2026-12-01）

核心亮点见 [cursor/2026-12-01_3.32.24.md](cursor/2026-12-01_3.32.24.md)，完整技术细节见 [full/cursor/2026-12-01_3.32.24.md](full/cursor/2026-12-01_3.32.24.md)。_（官方 CDN 发布时间：Windows `x64` User Setup 北京时间 `2026-12-01 03:48:13` / `2026-11-30 19:48:13` GMT，Windows `x64` System Setup 与 macOS `03:48:12` / `19:48:12` GMT，Ubuntu/Linux `03:52:10` / `19:52:10` GMT；官方尚未发布 `3.32.24` 更新说明。本篇对比 **`3.32.10 → 3.32.24`**；代码级静态 diff 覆盖 Linux `x86_64` AppImage，Windows/macOS 仅作包身份与同一构建核对，iOS 不在覆盖范围。）_

### 核心亮点

- **Grok Build 品牌迁移落地与双轨 CLI**：将桌面可见品牌切换为 **`Grok Build`**（Linux 桌面入口改为 `Name=Grok Build`，`product.json` 中 `displayBrand`/`cliCommandName` 翻转为 `grok-build`），同时保留 `cursor` 运行时身份（应用名、可执行路径、图标、WMClass、数据目录与协议处理器不变）；新增 `grok-build` CLI 与 bash/zsh 补全、悬空壳层命令符号链接 Repair 修复提示，并将官方 macOS 下载包名改为 `GrokBuild-darwin-universal.dmg`。
- **开箱引导弹窗更新（默认关闭）与扩展签名拦截细粒度文案**：刷新默认关闭的 Grok Build 开箱弹窗（自注 *"Cursor is the app's old name"*，四张卡片提及 *"OpenAI models are back alongside Grok, Claude, and more"*，新增侧边栏重放入口与可选站内广告投放通道），并新增 `+30` 条扩展签名拦截细粒度解释与快捷操作文案（覆盖时钟偏移、损坏下载、自定义/企业市场、离线、HTTP 407 代理认证、TLS、权限/杀软锁、扫描错误及 Remote 远程宿主变体）。
- **向后兼容的 Agent 宿主字段扩展与冻结基线**：零新 RPC/服务/枚举，仅扩展 6 条可选字段（宿主侧触发 turn hooks、增量历史轮数、迁移让位与缺失 blob 信号、按账号隔离广告已读），配套 `+4` 个默认 `false` 开关（零翻转）与守护进程新存储/事件模块；Electron `43.8.9`、工具面、`cursor-mcp`、远程控制、移动契约及安全策略均保持不变。

---

## 较早收录版本：3.32.10（2026-11-26）

核心亮点见 [cursor/2026-11-26_3.32.10.md](cursor/2026-11-26_3.32.10.md)，完整技术细节见 [full/cursor/2026-11-26_3.32.10.md](full/cursor/2026-11-26_3.32.10.md)。_（官方 CDN 发布时间：Windows/macOS 北京时间 `2026-11-26 14:23:54` / `06:23:54` GMT，Ubuntu/Linux 北京时间 `14:28:03` / `06:28:03` GMT；官方尚未发布 `3.32.10` 更新说明。本篇严格对比 **`3.32.4 → 3.32.10`**，**`3.30.14` 并非对比基线**；代码级静态 diff 覆盖 Linux `x86_64` AppImage，Windows/macOS 仅作包身份与同一构建核对。）_

### 核心亮点

- **Agents 窗口切换文案（Beta / 内置切换）**：新增 10 条本地化界面文案（`Restart to Switch to Beta Agents Window`、`Restart to Switch to Built-in Agents Window` 及 `Restarting` 重启进行时变体），用于在 Beta（`molten`）与内置 Agents 窗口之间重启切换——为本补丁版唯一的用户可见多语言文案变化。
- **向后兼容的云端语音通话协议扩展**：不新增 RPC，仅扩展 3 条既有语音消息：云端语音工具调用新增转向偏好（`prefer_steer`）、幂等键（`idempotency_key`）、消息标识（`message_id`）及交接/挂起状态（`handover`/`parked`）；实时语音会话计划新增情境简报（`situation_brief`）、开场提问（`situation_open_ask`）、近期对话（`recent_conversation`）与关键词表（`keyterms`）。
- **三个默认关闭的预埋开关与冻结基线**：新增 `composer_stored_chat_guard`（已存储会话冲突/守护进程落后守卫）、`cursor_vscode_db_import`（VS Code 数据库状态导入开关及守护进程导入溯源与导入后检查点模块）与 `desktop_windows_unattended_update`（Windows 无人值守更新开关），全部默认 `false` 且零默认值翻转；Electron `43.8.9`、智能体工具面、MCP、远程控制、移动会话契约及安全基线均未变化。

---

## 较早收录版本：3.30.14（2026-11-14）

核心亮点见 [cursor/2026-11-14_3.30.14.md](cursor/2026-11-14_3.30.14.md)，完整技术细节见 [full/cursor/2026-11-14_3.30.14.md](full/cursor/2026-11-14_3.30.14.md)。_（CDN 发布时间：北京时间 `2026-11-14 04:27` / `2026-11-13 20:27:26` GMT；官方 changelog 尚未收录。）_

### 核心亮点

- **在线 Web 应用发布（「Deploy App」，特性开关默认关闭）**：预埋将对话内构建的原型发布为可分享在线 Web 应用的客户端支持（*"Build Live, Shareable Apps with Cursor"* / *"Deploy Folder"*），涵盖对话部署意图检测提示、项目文件上云迁移（自动排除依赖、构建产物与 `.env` 文件）、发布提案审阅确认、应用更新/重新部署/下线操作，以及本地开发服务器预览卡片。
- **企业团队仓库与仓内路径 Glob 细粒度治理**：团队仓库黑白名单规则从「整仓 URL 匹配」扩展为支持通配仓库（`*`）、组织级 URL 通配（`org-*`）及仓内相对路径 Glob 模式；启用团队允许列表后，未被规则覆盖的路径默认阻断（Cursor 自身数据目录豁免）。
- **禅模式标签栏文案、本地 Grok 配置接入与 Electron `43.8.9` 升级**：Agents 窗口新增 *"Hide Tab Bar in Zen Mode"* 文案，侧聊记录子代理类型，本地守护进程按调用窗口布局区分会话来源，主进程新增读取本机 `~/.grok` 配置与提交 Grok 反馈支持，并在 macOS、Windows、Linux 三端将 Electron 升级至 `43.8.9`。

---

## 较早收录版本：3.30.8（2026-11-12）

核心亮点见 [cursor/2026-11-12_3.30.8.md](cursor/2026-11-12_3.30.8.md)，完整技术细节见 [full/cursor/2026-11-12_3.30.8.md](full/cursor/2026-11-12_3.30.8.md)。_（安装包发布时间：Win/macOS 北京时间 `2026-11-12 06:23`，Linux 北京时间 `2026-11-12 10:26`；官方 changelog 尚未收录。）_

### 核心亮点

- **企业级 MCP 策略拦截、二次认证与会话治理**：桌面端正式落地团队级 MCP 服务器白名单、黑名单、Cloud Agent 白名单及只读/按工具级权限管控；后台同步新增 Step-Up 二次认证、第三方 OAuth 应用管理、API Key 资产盘点与团队成员会话吊销。
- **远程控制（Remote Control）能力扩充与配对密码学证明**：远程控制端现支持归档、置顶或标记会话未读、恢复本机文件检查点（Checkpoint）、查看与修改本机 MCP 服务器及监听守护进程报告，并在设备配对审批中引入密码学配对证明（`pairing_proof`）。
- **MCP 事件触发自动化、团队权限工具与容器门控**：支持由外部 MCP 服务器事件触发后台自动化、返回交互式 MCP 应用文档、接入 Kalshi 连接器并跨 Git Worktree 共享 MCP 状态；新增团队权限管理工具（`manage_access`）、基于 Docker/Podman 的 Orbit Airlock 本地轮次门控与空闲自动更新重启，并预埋默认关闭的 *"Cursor is now Grok Build"* 品牌引导与 `molten` Agents 窗口公测能力。

---

## 近期架构基线版本：3.28.7（2026-11-03）

核心亮点见 [cursor/2026-11-03_3.28.7.md](cursor/2026-11-03_3.28.7.md)，完整技术细节见 [full/cursor/2026-11-03_3.28.7.md](full/cursor/2026-11-03_3.28.7.md)。

### 核心亮点

- **经典 IDE 与独立 Agents 窗口双模式体验**：除完整代码编辑器外提供专为多智能体并行编排设计的独立 Agents 窗口，集中管理本地与云端会话、审阅改动与配置远程协同。
- **手机远程指挥本机任务（Steer from Phone / Remote Control）**：支持通过 6 位配对校验码将电脑与官方 iOS 客户端安全绑定，外出时用手机继续指挥本机智能体（代码检索、文件修改与终端命令仍在本机执行），并提供「保持电脑唤醒」防休眠开关及将本地会话一键迁移上云（Move to Cloud）能力。
- **子代理集群、Canvas 可视化画布与 PR 代码导览**：支持多子代理并行派发与任务进度追踪、Canvas 交互式画布创作、Pull Request 导览视图（Code Tour）生成、上下文窗口占用明细可视化及全库语义检索。
- **内置浏览器自动化与桌面 Computer Use**：内置免配置的浏览器操控与调试能力（支持点击输入、DOM 快照、截图及读取控制台与网络请求日志），并在 macOS 与 Windows 上支持受授权的桌面级应用操控。
- **iOS 锁屏实时活动同步与企业级策略管控**：支持在 iOS 锁屏与灵动岛同步追踪最多 8 个并行智能体状态，并提供细粒度工具白名单审批与团队管理员远程控制策略开关。

---

## 近期架构基线版本：3.24.12（2026-10-09）

核心亮点见 [cursor/2026-10-09_3.24.12.md](cursor/2026-10-09_3.24.12.md)，完整技术细节见 [full/cursor/2026-10-09_3.24.12.md](full/cursor/2026-10-09_3.24.12.md)。

### 核心亮点

- **独立进程隔离与系统级沙箱保护的 MCP 宿主**：将外部工具连接器放入独立的后台辅助进程运行，并支持操作系统级命令与网络沙箱限制，防止慢速或异常插件阻塞主编辑器界面。
- **零配置内置 IDE 浏览器操控与桌面自动操控**：原生内置两大自动化能力——包含 16 项操作的内置浏览器控制器（页面跳转、无障碍树快照、点击输入、标签页管理、控制台日志与网络请求检查）以及覆盖 macOS 与 Windows 的 17 项桌面级键鼠屏幕操控能力。
- **远程连接器 OAuth 登录、云/端执行位置选择与交互式卡片**：远程连接器支持自动 OAuth 授权登录、选择在云端或本机执行工具调用、按服务筛选启用工具列表、加载 `.env` 环境变量文件，并支持在对话中渲染交互式 HTML 工具界面。
- **项目级配置变更重审批与跨客户端自动发现**：对项目仓库内共享的连接器配置进行摘要校验（配置被修改后自动拦截并要求重新批准），支持细粒度工具免审白名单与企业管理员黑白名单策略，并支持从 Claude Desktop、Windsurf 及 `.vscode` 目录导入已有连接器（首次使用需手动确认信任）。
