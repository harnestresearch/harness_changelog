# Kimi 最新版本改动

[English](../kimi.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](full/kimi.md)

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 190 个历史版本索引（桌面端 `mac`/`win` 最新 `3.2.33`、Android 最新 `3.2.1`、iOS 最新 `3.1.8`，独立 Linux 端暂未发布；`3.2.25` 至 `3.2.29` 之间的中间桌面版本、`3.2.32` 及 Android `3.1.9`/`3.2.0` 尚未全部入录——桌面端 `3.2.33` 折叠覆盖 `3.2.31 → 3.2.33`，Android `3.2.1` 严格对比 `3.2.0 → 3.2.1`）见 [kimi/README.md](kimi/README.md)。

## 最新桌面端深度解析版本：3.2.33（2026-12-10，`mac`、`win`）

核心亮点见 [kimi/2026-12-10_3.2.33.md](kimi/2026-12-10_3.2.33.md)，完整技术细节见 [full/kimi/2026-12-10_3.2.33.md](full/kimi/2026-12-10_3.2.33.md)。_（官方发布日志标题日期 `2026-12-10`；覆盖官方 macOS `arm64` + Windows `x64` 双包的 **`3.2.31 → 3.2.33`** 静态差分，折叠覆盖 CDN 存在的中间版本 `3.2.32`［`2026-12-09`，仅 HEAD 探测未下载］。macOS Intel 未取样；官方无 Linux 包，记为「无」；iOS/Android 不在范围；未运行目标二进制。）_

### 核心亮点

- **DOCX 在线编辑、自动保存、修订处理与历史版本恢复（`3.2.33` — 串级坐实）**：双端新增 `16` 个 `preview.*` 键覆盖四类保存失败/冲突分支（外部修改、被占用、磁盘满、只读）、只读降级阶梯、逐条修订写回、未落盘守卫与只读还原保护（`preview.historyRestoreReadOnly`），移除 `5` 条旧整档修订视图文案并重构默认编辑器探测（`readApplication` `editors` 模式）与 `file-history-client`。HTML 切回源码视图（`HtmlNode`/`HtmlConfiguration`）、长会话翻页（`historyLoading`/`historyLoadFailed`、`MessageList`/`SessionsView`）与工作台工具栏（`WorkbenchFileSurface`/`WorkbenchPanel` + `24` 类文件图标家族换代）为模块级对应；`3.2.32` 历史会话发送失败修复无静态锚点。
- **官方未提及的技能录制（Record-to-Skill）新子系统与组织级指令**：新增桌面工作流录制子系统（`build-manifest.json` `recordToSkillEntry: true`、`19` 个 `recording.*` 键、`5` 条 IPC 通道、代码级 macOS 14+ 门槛 `darwin && osMajorVersion >= 14`、`rr-events`/`rr-capability` 工具链及 `18` 条技能文件安全闸），并新增企业管理员组织级指令（`<organizationInstructions>`）、Work 自供工具描述、`KimiCU.app → Kimi Computer Use.app` 更名（含 SHA-256/`codesign`/Team ID 校验）与未加密外链警示（`externalLinkConfirm.*`）。
- **CAD 分件 UI 与应用中心收缩、`daimon` `1.0.22` 与 `gateway.asar` `+1.8` MB**：下线全部 `44` 个 `preview.modelComponents.*` CAD 分件 UI 键（保留 `occt` 引擎）与 `26` 个 `appsHome.*` 管理面键；`daimon` 小增量升至 `1.0.19 → 1.0.22`（`kernel-bundle.mjs` `+3.8` KB），`gateway.asar` 双端同步增长 `+1.8` MB，`restic` `0.19.1` 再次双端重建，Electron `43.7.7` 不变，IPC 通道 `841 → 842`（`+6 / −5`），依赖仅 `2` 处变更（`@doc-k/embed-sdk` `0.12.0 → 0.13.0`；`@kimi-ascii/runtime` 改为 vendored `.tgz`）。

---

## 最新 Android 端深度解析版本：3.2.1（2026-12-04，`android`）

核心亮点见 [kimi/2026-12-04_android-3.2.1.md](kimi/2026-12-04_android-3.2.1.md)，完整技术细节见 [full/kimi/2026-12-04_android-3.2.1.md](full/kimi/2026-12-04_android-3.2.1.md)。_（Google Play 发布时间北京时间 `2026-12-04 15:36:09`，美区页显 `"Updated on: Dec 3, 2026"`，无版本号与官方更新说明；包内构建 `2026-12-04_15:07:23`。覆盖已归档 APKPure 第三方镜像 Play 分包 XAPK 的相邻版本 **`3.2.0`（`versionCode` `390`）→ `3.2.1`（`versionCode` `393`）** 静态差分，两版 6 个分包 v2 Play + v3 Moonshot 签名证书全同；未做 `apksigner`/Play 摘要全检，`x86_64` 缺席，不含桌面/iOS，未运行 APK。）_

### 核心亮点

- **任务推荐闭环落地与定时任务执行模型扩展**：新增 `TriggerService` 3 个 RPC（`GetTaskRecommendation`、`ListTaskRecommendations`、`MarkTaskRecommendationsRead`）、`12` 类推荐枚举、生命周期/来源枚举、会话内 `AcceptedRecommendationBlock` / `AutomationExecutionBlock` 卡片及 `PageRecommendationSettings`；定时任务扩出 `EXECUTION_MODE_{STRAIGHT,SUBAGENT}`、`SESSION_MODE_{KEEP_SESSION,NEW_SESSION}`、`notifyOnCompletion`、每 *N* 分钟/小时/每三天频率与 `{{plugin:N}}` 模板正则处理。
- **桌面小组件增强与未成年人休息提醒**：新增唯一清单组件 `DesktopWidgetEntry`（`85 → 86`），小组件接入 `PluginService` 内容源与 `/academy/widget-setup-android?embed=1` 教程并新增 `8` 条推荐建议语和翻新图标/预览图；未成年人模式新增连续使用休息提醒（`youthmode.UsageSnapshot`、`MinorModeUsageInputRecord`、“休息一下吧”中英文提示）。
- **“办公”任务栏实验、项目记忆与零原生库改动**：新增“办公”任务栏实验（`TaskbarEntryOptimizationConfig`、`TASKBAR_TYPE_{OFFICE,RECORDING}`）、`FileMemoryService/DeleteMemoryFile`、内部代理测试端点（`dm6753`/`dm6066`）、`BindThirdAccount`、微信登录流、账号迁移错误码、`PAYMENT_CHANNEL_ANTOM`、`FolioCommentEvent`、`13` 条 `REASON_FORGE_*` 错误码、`PUSH_PROVIDER_MTPUSH` 与 Google Play Licensing 校验串族，同时移除 `VaultService/ResetDreamVault`。35 项权限不变、Compose `.cvr` `+20 / −0` 键、`classes4.dex` `+477.5` KB、`arm64-v8a` 全部 `24` 条 `.so` 逐字节一致。

---

## 前序桌面端深度解析版本：3.2.31（2026-12-04，`mac`、`win`）

核心亮点见 [kimi/2026-12-04_3.2.31.md](kimi/2026-12-04_3.2.31.md)，完整技术细节见 [full/kimi/2026-12-04_3.2.31.md](full/kimi/2026-12-04_3.2.31.md)。_（官方发布日志标题日期 `2026-12-04`；覆盖官方 macOS `arm64` + Windows `x64` 双包的相邻版本 **`3.2.30 → 3.2.31`** 静态差分。macOS Intel 未取样；官方无 Linux 包，记为「无」；iOS/Android 不在范围；未运行目标二进制。）_

### 核心亮点

- **插件授权变化不再重载会话与手动改名标题同步（串级坐实）**：双端移除旧「状态变化 → 重载会话」路径（`kimiPlugin.reloadActiveSessions` `3 → 0`、`session reload …` `4 → 0`），并新增主进程标题变更广播事件（`onConversationTitlesChanged` `0 → 5`、`onApprovedConversationTitle` `0 → 3/4`）以同步多窗口与会话列表标题。
- **Office 预览管线升级与 OAuth 回传取消重构（模块级/串级对应）**：内嵌 SheetJS `0.20.3` 本体未变，变化落在 `preview-admission` 重构、新增 macOS 默认 DOCX 编辑器探测（`declaresDocxEditor` `0 → 4`）、大文件末尾 `20 MiB` 预览窗口（`preview.largeTextTailWindow`）、工作台刷盘/导出字节通道与 `@doc-k/embed-sdk` `0.6.1 → 0.12.0`；OAuth 回传重构按原因取消编排（`oauth cancel all reason=` `1 → 2`、市场 OAuth 交付串 `0 → 4`/`0 → 2`）并强化 WebAuthn 权限检查。DOCX/XLSX 渲染兼容性修复行与 OAuth 取消范围行为受混淆限制未静态锁定。
- **官方未提及的 `daimon` `1.0.17 → 1.0.19` 实质升级、配额加油包与 `−7.6` MB WASM 去重**：`kernel-bundle.mjs` 增长 `+984` KB 且 `sensitive`/`permission mode` 计数上移；新增配额加油包（`subscriptionOpenBooster` `0 → 8`、`kimi-agent:enable-booster`）、动态步数上限（`kimi-agent:step-limit-changed`）、BYOK 断连横幅及后台任务/Hook 拦截文案并下线 `TurnUsageCard`；双端移除 `app.asar` 内 `7.60` MB `occt-import-js.wasm` 冗余副本（`kimi_3.2.31.dmg` `−2.59` MB）并同版本重建 `restic` `0.19.1`（IPC `472 → 476`，`+4 / −0`；Electron `43.7.7` 不变）。

---

## 更早深度解析桌面版本：3.2.30（2026-11-30，`mac`、`win`）

核心亮点见 [kimi/2026-11-30_3.2.30.md](kimi/2026-11-30_3.2.30.md)，完整技术细节见 [full/kimi/2026-11-30_3.2.30.md](full/kimi/2026-11-30_3.2.30.md)。_（官方发布日志标题日期 `2026-11-30`；覆盖官方 macOS `arm64` + Windows `x64` 双包的相邻版本 **`3.2.29 → 3.2.30`** 静态差分。macOS Intel 未取样；官方无 Linux 包，记为「无」；iOS/Android 不在范围；未运行目标二进制。）_

### 核心亮点

- **禁止将敏感目录设为项目目录（已坐实）**：主进程新增 `protected_workspace_directory` 错误码与中英文案（macOS `0 → 4` / Windows `0 → 3`，拦截用户主目录、系统目录、凭据目录与应用数据目录），伴随 `NewProjectDialog` 更新，与既有 `unsafe_project_directory` 构成两级目录守卫。
- **导航、PPT 与远控权限修复 vs. Windows 记事本修复未锁定**：任务列表与会话导航（`SessionsView`、`TaskCenterPage`、`CanvasTaskSidebar` 等更新 + 新增 `sidebar.collapseAllProjects`/`expandAllProjects`）、PPT 交付与写回权限（`pptx-*` 模块更新 + 新增父目录工作区边界守卫串）及远程控制权限（`RemoteControl*`、`ApprovalPrompt`、`permission-flow`）均为模块级/文案级对应；Windows 安装包误用记事本打开问题已系统性排除 NSIS 载荷、主进程打开方式 PowerShell 脚本与 `UpgradePackageDownloader`，未静态锁定。
- **官方未提及的 macOS 包瘦身（`−38.5` MB）与全局搜索历史管理 UI**：macOS 整体移除 `runtime/tool-node/`（`121.8` MB `bin/node` + `LICENSE`），并改造 `runtime/node` shim 清理 `KIMI_DESKTOP_TOOL_NODE_OPTIONS` / `NODE_OPTIONS`（`kimi_3.2.30.dmg` 缩减 `38.5` MB）；新增全局搜索历史管理 UI（`globalSearch.*` `+4 / −1 / ~9` 键 + 3 张搜索状态 SVG）。IPC 通道与 `package.json` 依赖均零增删，`daimon` 升至 `1.0.17`（`1.0.15 → 1.0.17`），`gateway.asar` 双端同增 `+108.6` KB。

---

## 更早深度解析桌面版本：3.2.29（2026-11-26，`mac`、`win`）

核心亮点见 [kimi/2026-11-26_3.2.29.md](kimi/2026-11-26_3.2.29.md)，完整技术细节见 [full/kimi/2026-11-26_3.2.29.md](full/kimi/2026-11-26_3.2.29.md)。_（官方发布日志标题日期 `2026-11-26`，基线 `3.2.28` 日期 `2026-11-18`。`3.2.25` 之后的中间桌面版本尚未全部入录——仓内无 `3.2.28` 条目，`3.2.26`/`3.2.27` 仍为 `win` 端 `TODO` 占位——因此 `3.2.25` **并非**本对基线，本文仅覆盖官方 macOS `arm64` + Windows `x64` 双包的 **`3.2.28 → 3.2.29`** 静态差分。macOS Intel 未取样；官方无 Linux 包，记为「无」；iOS/Android 不在范围；未运行目标二进制。）_

### 核心亮点

- **Markdown 预览大纲导航与全局搜索 UI 优化（已坐实）**：官方说明新增 Markdown 文件预览大纲导航（`obsidianToc` 在 `3.2.28` 为 `0` 次、`3.2.29` 在 macOS/Windows 的 `WorkbenchPanel` 与中英文语言包落地）并优化全局搜索 UI/交互（新增 `showMoreMatches` 与 `searchOlderConversations` 两条文案键，双端 `GlobalSearchModal` 更新并新增独立样式）。
- **模块级对应项与仅官方日志条目**：工作台文件树展开收起（新增 `WorkbenchFileSurface`）、远程控制权限同步与全自动误弹审批（`permission-flow`、`RemoteControl*`、`ApprovalPrompt` 更新）、听写发送后误回填（`MessageList`、`ConversationView` 更新）与市场插件授权过期（新增 `use-plugin-install-flow` 及插件页更新）均仅证实至模块级，未逐行验证修复实现；移动端键盘遮挡插件/技能列表、资料刷新侧栏跳动与图片预览缩放错目标仅来自官方日志、未独立锁定包内落点（不将 preload 移除 `pinch-zoom` 作为缩放修复的行级证据）。
- **官方未提及的 `restic` 本地文件版本历史与运行时更新**：官方 changelog 未提及的最大变更是双端新增基于随包 `restic` `0.19.1` 的本地文件版本历史子系统（`0 → 13` 个 `kimi-agent:file-history-*` IPC 通道、`18` 个主进程新模块前缀、`restic-bsd-2-clause.txt`，以及 `zh-CN` 新增 `113` 个 key 中的 `111` 个，另 `2` 个为全局搜索文案），含 `fileHistoryAbEligible` / `isFileHistoryRuntimeEnabled` 灰度标记，不代表对所有用户立即可见。Electron/Chromium 维持 `43.7.7` / `150.0.7871.250`，`daimon` 升至 `1.0.15`（`1.0.14 → 1.0.15`），`gateway.asar` 双端各增约 `6.4` MB。

---

## 更早深度解析桌面版本：3.2.25（2026-11-05，macOS）

核心亮点见 [kimi/2026-11-05_3.2.25.md](kimi/2026-11-05_3.2.25.md)，完整技术细节见 [full/kimi/2026-11-05_3.2.25.md](full/kimi/2026-11-05_3.2.25.md)。

### 核心亮点

- **内置 Kimi Code 本地编程与数据分析工作台**：开箱自带独立的命令行、脚本执行与文件读写环境，无需用户手动配置外部语言运行时即可完成代码编写、数据处理与多步任务编排。
- **macOS 桌面自动操控（Computer Use）与屏幕感知**：在获得系统授权后支持屏幕截图、本地端侧 OCR 文字识别、平滑滚动与键鼠输入、访达（Finder）选中文件感知以及全局快捷唤起输入。
- **MCP 连接器生态、OAuth 授权与网页工具感知**：支持接入本地与远程连接器并内置 OAuth 一键登录与敏感操作交互确认，同时可在内置浏览器中自动识别网页声明的结构化工具。
- **Kimi Slides 演示文稿、LaTeX 排版与 3D 模型预览**：内置演示文稿本地生成与预览能力，并提供本地沙箱化的 LaTeX 学术文档编译、生物信息学序列分析及 3D CAD 模型导入预览。
- **Desktop Claw 跨渠道消息网关与远程协同**：打通桌面工作区与多端即时通讯渠道及移动端远程控制，外出时也能远程查看进度、下发指令与审阅本机文件。

---

## 更早 Android 端深度解析版本：3.1.5（2026-10-23）

核心亮点见 [kimi/2026-10-23_android-3.1.5.md](kimi/2026-10-23_android-3.1.5.md)，完整技术细节见 [full/kimi/2026-10-23_android-3.1.5.md](full/kimi/2026-10-23_android-3.1.5.md)。

### 核心亮点

- **手机端远程控制桌面工作区**：支持在 Android 手机端实时查看并操控电脑端 Kimi 工作区任务，涵盖远程浏览与点选文件、从手机向桌面会话上传附件、主动释放远控会话及实时连接状态展示。
- **远控只读图片预览与实时音视频流**：新增专用的远控只读图片预览界面，便于在手机上高清审阅电脑端生成的截图与视觉产物，并结合低延迟实时音视频流能力提升交互体验。
- **Kimi Claw 跨应用一键授权**：内置专属跨应用授权确认界面，方便 Kimi Claw 生态组件与外部集成安全调起账号授权。
- **全渠道登录与无感会话续期**：完整支持短信验证码、三大运营商本机号码一键登录、微信登录与邮箱登录，配合后台无感登录态续期与设备风控保护，保障长任务连接不中断。
