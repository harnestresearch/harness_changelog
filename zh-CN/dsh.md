# DSH (DeepSeek Harness) 最新版本改动

[English](../dsh.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](full/dsh.md)

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）版本索引（当前收录预发布版 `0.3.0-rc.4`）见 [dsh/README.md](dsh/README.md)。

## 0.3.0-rc.4 — 预发布版 Prerelease（2026-12-17）

承接 `dsh-v0.3.0-rc.3`（`2026-12-16`）的 `0.3.0` 第四个候选版本（`dsh-v0.3.0-rc.4`，官方 GitHub Release `published_at`：`2026-12-17 19:51:53 UTC+8` / `2026-12-17T11:51:53Z` UTC；对应 git 标签提交 `22a53e17f6b` 于 `2026-12-17 18:45:39 UTC+8`）。增量亮点、官方与源码对照及实证边界见 [dsh/2026-12-17_0.3.0-rc.4.md](dsh/2026-12-17_0.3.0-rc.4.md)，完整技术细节见 [full/dsh/2026-12-17_0.3.0-rc.4.md](full/dsh/2026-12-17_0.3.0-rc.4.md)。_（仅基于只读上游 git 标签 diff 与官方 Release 元数据核验，未做运行时或构建/测试验证。）_

### 核心亮点

- **Bash 工具执行时允许省略 `description`（无破坏性变化）**：`bash` 工具在仅前台与支持后台任务两种模式下，均允许执行时省略（`undefined`）`description` 并直接运行命令，同时**保留**面向模型 Schema 中 `description` 排在 `command` 之前的必填声明（显式传入 `null`、非字符串或空白字符串仍会报错拒绝；`pwsh` 未改动）。
- **省略 `description` 的终端卡片与回放展示**：前台调用卡片省略空 `description`，后台启动卡片省略说明文本块（均保留命令作为标题）；`@deepseek-ai/dsh-client-ui-tool` 在已完成 `bash` 结果带有绝对路径 `meta.cwd` 时将其识别为一次性命令（正常展示输出、解析后的退出码或后台任务确认，含嵌套调用），而运行中调用及缺少绝对 `cwd` 的已完成调用继续走持久 shell / 通用结果路径，避免为持久 shell 误推断退出状态。

---

## 前序预发布版：0.3.0-rc.3（2026-12-16）

承接 `dsh-v0.3.0-rc.2`（`2026-12-14`）的 `0.3.0` 第三个候选版本（`dsh-v0.3.0-rc.3`，官方 GitHub Release `published_at`：`2026-12-16 16:22:41 UTC+8` / `2026-12-16T08:22:41Z` UTC；对应 git 标签提交 `181d6850adc` 于 `2026-12-16 14:24:43 UTC+8`）。增量亮点、官方与源码对照、门控/平台边界与迁移要点见 [dsh/2026-12-16_0.3.0-rc.3.md](dsh/2026-12-16_0.3.0-rc.3.md)，完整技术细节见 [full/dsh/2026-12-16_0.3.0-rc.3.md](full/dsh/2026-12-16_0.3.0-rc.3.md)。_（仅基于只读 git 标签 diff 与官方 Release 元数据核验，未做运行时或构建/测试验证。）_

### 核心亮点

- **默认启用自动电脑操作与内置 `computer-use` 技能（新增 `3` 条升级指南）**：将 macOS 与 Windows 上未显式设为 `false` 的 profile 的 **自动电脑操作**（`ui-cua.enabled`）切换为**默认开启**（Linux 仍不加载；显式 `false`、已保存应用授权与默认阻止系统键鼠输入保持不变），并默认注册内置 `computer-use` 技能（`offerSkill: true`，扩充干扰分级/失败处理/审批与隐私规则，并要求调用任何 `cua` 工具前先完整阅读）。
- **首次使用一次性引导卡片与 30 秒超时自动取消**：在尚无已保存应用授权的 Web 与桌面端 profile 中，首次请求应用前于输入框展示一次性引导卡片（**新功能：自动电脑操作**，覆盖 8 种语言；macOS 突出「辅助功能」与「屏幕录制」权限及 **插件设置** 主按钮）；并为 CUA 审批与首次使用提示增加由 Host 强制执行的 **30 秒**倒计时（**拒绝 (Ns)** / **知道了 (Ns)**，鼠标移入、聚焦、按键或切入该会话永久取消；手动关闭首次使用提示时，同次调用紧随的应用授权免设超时）。
- **投屏预览虚拟指针与浮窗预览稳定性改进**：桌面端自动电脑操作投屏预览直接在画面上叠加渲染智能体虚拟指针（移动轨迹、拖拽虚线、单/双击涟漪或减弱动态静态态），无需额外视频捕获流；修复浮窗拖拽/缩放过程中指针捕获丢失（含拖过嵌入式页面）的问题；macOS 附属子窗口/表单/菜单在父窗口已有活跃预览时直接复用父预览。
- **聊天模式网页工具限定与 macOS/Windows CUA 修复**：将 Web、桌面端与 `sdk-preset` 的内置 **聊天模式** 严格限定为 `web_search` 与 `web_fetch`（其余工具返回 `UNKNOWN_TOOL`），并省略常规 `Current working directory` 行；macOS 通过 SkyLight 将点击穿透的指针/流光面板排除出截图窗口选择器；Windows 统一跟踪已入队窗口消息与系统键鼠按住状态，在失败/取消/重置/断开时按逆序释放（含展开中断的组合键、点击与拖拽），同时排除顶级临时 UWP `CoreWindow` 并移除缩放截图尺寸误报。

---

## 前序预发布版：0.3.0-rc.2（2026-12-14）

承接 `dsh-v0.3.0-rc.1`（`2026-12-12`）的 `0.3.0` 第二个候选版本（`dsh-v0.3.0-rc.2`，官方 GitHub Release `published_at`：`2026-12-14 16:36:36 UTC+8` / `2026-12-14T08:36:36Z` UTC；对应 git 标签提交 `3c8592f5417` 于 `2026-12-14 15:17:45 UTC+8`）。增量亮点、官方与源码对照、门控/平台边界与迁移要点见 [dsh/2026-12-14_0.3.0-rc.2.md](dsh/2026-12-14_0.3.0-rc.2.md)，完整技术细节见 [full/dsh/2026-12-14_0.3.0-rc.2.md](full/dsh/2026-12-14_0.3.0-rc.2.md)。_（仅基于只读 git 标签 diff 与官方 Release 元数据核验，未做运行时或构建/测试验证。）_

### 核心亮点

- **自动电脑操作（Computer Use）移入「内置插件配置」（新增 `2` 条、更新 `7` 条升级指南）**：将 **自动电脑操作** 从实验组合包 `@deepseek-ai/dsh-cua-bundle`（退役并支持首次启动自动迁移；**自动评审** 恢复至插件主列表）转入 macOS 与 Windows 的 **插件 → 内置插件配置**（`ui-cua.enabled`，仍**默认关闭**，Linux 不展示）。关闭后卸载原生驱动、预览与动画并保留已保存的应用授权，同时浏览器 Web 端隐藏仅限桌面端的 **显示实时预览** 开关。
- **官方 `cua-mcp` Profile 模板与双语官网指南**：在 `PROFILE_TEMPLATES` 内置 `cua-mcp` 模板，外部 MCP 客户端可直接通过 `dsh --profile cua-mcp` 启动独立 Computer Use MCP stdio 服务而无需手写 profile 清单（首次使用自动初始化，支持 `DSH_CUA_CONSENT` 与 `DSH_CUA_WORKSPACE`），同步新增中英双语 **自动电脑操作** 与 **自动电脑操作 MCP** 官方指南（含纯 npm 安装 macOS 授权步骤）。
- **经 npm 发布的 Windows CUA 辅助程序签名与 CUA 稳定性修复**：为经 npm 发布的 Windows `win-x64` CUA 辅助程序新增 Authenticode 签名与发布前 SHA-256 校验（对齐既有 macOS 签名流）；修复 Windows `toggleMouse` 释放已按住系统鼠标、子智能体委派应用的父会话面板活动与图标跟踪，以及双端拖拽动画时机（200 ms 握持结束滑动开始即投递输入，后续冷却顺延至长按/滑动结束 + 200 ms）。
- **兼容旧版 `agents` 配置、修复会话面板折叠预算与日志/IM 优化**：启动时容忍并忽略旧版 profile 弃用的 `agents` 配置（空数组/假值静默，非空值每次加载报一次告警）；会话面板手动展开的活动分区继续计入 10 项自动折叠预算，不再误展开其他分区；DeepSeek 模型列表后台刷新仅在列表变化时打日志；修复飞书/Lark 适配器 CommonMark 行内强调侧翼空格。

---

## 前序预发布版：0.3.0-rc.1（2026-12-12）

承接 `dsh-v0.3.0-alpha.1`（`2026-12-11`）的 `0.3.0` 首个候选版本（`dsh-v0.3.0-rc.1`，官方 GitHub Release `published_at`：`2026-12-12 20:06:13 UTC+8` / `2026-12-12T12:06:13Z` UTC；早先 git 合并提交 `bb6cdc38265` 于 `2026-12-12 18:18:00 UTC+8`）。官方 RC1 说明累计汇总了自 `dsh-v0.2.2-rc.5` 以来的演进；本版增量亮点、实验门控/平台边界与迁移要点见 [dsh/2026-12-12_0.3.0-rc.1.md](dsh/2026-12-12_0.3.0-rc.1.md)，完整技术细节见 [full/dsh/2026-12-12_0.3.0-rc.1.md](full/dsh/2026-12-12_0.3.0-rc.1.md)。_（仅基于只读 git 标签 diff 与官方 Release 元数据核验，未做运行时或构建/测试验证。）_

### 核心亮点

- **Computer Use 升至插件页主列表首位与偏好设置改版**：将 **自动电脑操作**（`@deepseek-ai/dsh-cua-bundle`，仍**默认关闭**）从 **插件 → 更多 → 实验性插件** 升至主列表首位（**自动评审** 移至 **更多**）；macOS 与 Windows 统一抽出独立 **偏好设置** 分区，将预览开关翻转为正向 **显示实时预览**（默认开），新增默认开启的 **显示操作动画** 开关（关闭切换为静态减弱动态模式且免除指针移动等待），润色系统键鼠审批说明，并在系统输入关闭时向模型明确提示系用户在设置中关闭。
- **CUA 浮窗会话内记住关闭、回合结束淡出与事件驱动跟踪**：桌面端关闭 Computer Use 实时预览浮窗后在当前会话内存内不再重弹直至重启；窗口边框与虚拟指针改为在 `turn/end` 回合结束即刻淡出（回合内指针停留 `10 秒 → 30 秒`，Windows 跳过 `<80` DIP 窗口），macOS 与 Windows 动画器移除空闲轮询改为事件驱动跟踪并将原生警告转发至 Host 日志。
- **修复 Windows 桌面端自动更新 CUA 辅助进程占目录与恢复子智能体右侧栏打开**：Windows CUA 共享原生服务接入由原生 Windows Host 持有句柄的 Medium 完整性命名 kill-on-close Job，桌面端自动更新退出 Host 时内核即刻终止服务释放 `.exe` 占用；会话面板新增 `conversation.session.panel.activity.item.actions` 行尾槽位，恢复本地子智能体行一键在右侧栏打开按钮。
- **移除实验性 Rewind 撤回插件与 Vendor 家族转正（新增 `1` 条升级指南）**：移除 `0.3.0-alpha.1` 引入的命令行独立实验包 `@deepseek-ai/dsh-client-ui-rewind`（既有 `origin: 'rewind'` 会话继续作为普通会话可读；安装过该包的 profile 升级前须移除），全部 `18` 个 `vendor/*` 包零代码变更由 `*-alpha.4` 转正为稳定版本号，并同步将 `451` 个工作区包升至 `0.3.0-rc.1`。

---

## 前序预发布版：0.3.0-alpha.1（2026-12-11）

承接 `dsh-v0.2.3-alpha.4`（`2026-12-05`）的 `0.3.0` 首个 Alpha 预发布版本（`dsh-v0.3.0-alpha.1`，官方 GitHub Release `published_at`：`2026-12-11 21:42:33 UTC+8` / `2026-12-11T13:42:33Z` UTC；早先 git 合并提交 `741a7ae1a55` 于 `2026-12-11 20:59:15 UTC+8`）。亮点、实验门控/平台边界与迁移要点见 [dsh/2026-12-11_0.3.0-alpha.1.md](dsh/2026-12-11_0.3.0-alpha.1.md)，完整技术细节见 [full/dsh/2026-12-11_0.3.0-alpha.1.md](full/dsh/2026-12-11_0.3.0-alpha.1.md)。_（仅基于只读 git 标签 diff 与官方 Release 元数据核验，未做运行时或构建/测试验证。）_

### 核心亮点

- **默认启用 DeepSeek 账号会话导入、内置「聊天模式」与远程连接设备管理**：`@deepseek-ai/dsh-deepseek-chat-import` 转正并默认挂载于 Web 与桌面端（入口迁至 **设置 → 通用 → 数据管理 → 导入 DeepSeek 对话**，仅限 owner，支持直接 **从账号导入** 或最大 `5 GiB` 磁盘暂存 ZIP 上传），并新增内置 **聊天模式** 智能体预设（`preset-chat` + `@deepseek-ai/dsh-latest-reminder`）及未记录预设会话续聊前的预设选择；Web 默认挂载 `@deepseek-ai/dsh-device-hub` 与 `@deepseek-ai/dsh-client-ui-device-info`，在 **设置 → 远程连接**（仅浏览器 Web 设置展示，桌面端省略）提供已登录设备列表、在线状态与远程退出登录。
- **统一会话面板活动分区、代码评审升级、终端交还与拖拽引用**：以 `ctx.sessionPanelActivities` 统一子智能体、侧边对话、共享任务、后台任务与 Computer Use 面板分区（支持标题折叠、超 10 项权重自动折叠、左侧悬停详情卡、二次确认停止与新版会话岛光晕）；代码评审支持评论跟随代码行定位、列表条件筛选、移动端折叠、右侧栏 PR 标签、`glab` 已登录主机自动服务及工作树分叉点修复；侧栏 Agent 终端支持 **交还给 Agent**，支持从侧栏拖拽会话至输入框插入引用，侧栏与右侧栏拖拽宽度刷新持久保留。
- **Computer Use 浮窗预览/动画/持久化授权与可选 CodeMirror / 连接器 / Linux AppImage**：实验性 `@deepseek-ai/dsh-cua-bundle`（默认关闭）新增桌面浮窗预览（`@deepseek-ai/dsh-app-cast`，默认 `15 fps`，提供 **阻止预览窗口** 开关）、点击穿透钴蓝窗口边框与虚拟指针（`@deepseek-ai/dsh-cua-animations`）、持久化应用授权/拒绝与 **再次询问**、子智能体共享根会话授权、Windows 输入仲裁（`USER_ACTIVE`）、macOS/Windows 30 秒窗口监视及可选 `computer-use` 行为技能（`offerSkill: false`）；新增可选 CodeMirror 代码预览（`newFilePreview: false`）、连接器预安装 SVG 详情页、Codex/Claude Code MCP 导入（仅复制名称与 URL/命令）与上游 CLI 升级，以及 Linux `x64` 桌面版 AppImage 打包（`toolsets.appimage: 1.0.3`，自动上传暂限 `test`/`nightly`）。
- **SDK `sdk-preset`、PTC `disableNodeApi`、实验性开发者工具/侧栏对话/撤回/执行宿主与核心重构（新增 `22` 条、更新 `1` 条升级指南）**：新增 `dsh --profile sdk-preset`（复用 Web 五套预设与热重载）、Node PTC `disableNodeApi`（协议 `5 → 6`）与 `run_code` 超时取消透传、`pi-ai` `1.9.0`（`-22`/`+55` ID）+ 自定义 Anthropic 工具变更支持与图片 token 估算、`libreoffice-kit 0.2.5`、IM 半开长连接 `forceReconnect()`、实验性开发者工具主线程卡顿采样/实时配置/Slots 面板、侧栏对话增强 + 命令行独立 Rewind 撤回插件、隐藏 `exec-host*` 更名与托管远端 Node 自动引导、DeepSeek 请求平台/版本头、统一 `dsh-host-environment` 与 OTel 仅按批上报、`agent-loop` → `ctx.agents` 及 `SessionData` State Map。

---

## 前序预发布版：0.2.3-alpha.4（2026-12-05）

承接 `dsh-v0.2.3-alpha.3`（`2026-11-28`）的 `0.2.3` 第四个 Alpha 预发布版本（`dsh-v0.2.3-alpha.4`，官方 GitHub Release `published_at`：`2026-12-05 22:16:33 UTC+8` / `2026-12-05T14:16:33Z` UTC；早先 git 合并提交 `da0d9842537` 于 `2026-12-05 20:54:56 UTC+8`）。亮点、实验门控/平台边界与迁移要点见 [dsh/2026-12-05_0.2.3-alpha.4.md](dsh/2026-12-05_0.2.3-alpha.4.md)，完整技术细节见 [full/dsh/2026-12-05_0.2.3-alpha.4.md](full/dsh/2026-12-05_0.2.3-alpha.4.md)。_（仅基于只读 git 标签 diff 与官方 Release 元数据核验，未做运行时或构建/测试验证。）_

### 核心亮点

- **实验性 SSH 远端 Environment 与会话续跑插件**：新增 `@deepseek-ai/dsh-client-ui-environment`（**默认关闭**且列入 `HIDDEN_BUNDLES`，插件页无入口卡片，须在 `dsh.profile.bundles` 中开启），支持基于 `~/.ssh/config` 主机与远端目录在沙箱策略下执行文件/搜索/Shell/PTC 工具（缺 Linux `bwrap` 等远端沙箱运行器时拒绝执行远端 `bash`；文件树、终端与改动对比仍留本机）；在 **插件 → 更多 → 实验性插件** 新增默认关闭的 `@deepseek-ai/dsh-session-auto-resume`，正常重启后自动续跑被中断普通会话，快速异常退出则弹出 Web 恢复卡片等待确认。
- **IM 运行时机器人管理、QQ 合并转发解析与独立 Telegram 适配器**：命令行安装的 `@deepseek-ai/dsh-im-bundle`（仍未预装）新增侧栏 **机器人** 页面，支持扫码或凭据接入 **飞书 / Lark** 与 **QQ** 机器人；QQ 适配器新增合并转发与附件解析、优化纯媒体发送与被动窗口拒发说明；新增基于 MTProto 的 **Telegram** 适配器（`@deepseek-ai/cordis-plugin-im-adapter-telegram` + `@deepseek-ai/dsh-im-telegram-store`），支持机器人与用户账号及流式回复，但**未挂载于 `im-bundle` 或 `im-connector`**，需手动配置补丁组合启用。
- **Computer Use 随包分发与安全默认、桌面三渠道及远程配置缓存**：Windows `x64` 桌面版与 npm 发行产物打包瘦身后的 `.NET Framework`（`net48`）Windows CUA 辅助程序，新增 Windows 后台键鼠、macOS 与 Windows 默认阻止显式 `useSystemInput`（须手动放行）、macOS 用户操作仲裁（`USER_ACTIVE`）与多桌面/遮挡窗口处理，并在对话历史展示可读操作与可展开截图；桌面通用设置直接提供 **正式版** 与 **开发版**（**每日构建版** 仍需连点 5 次解锁），隐藏桌面宿主包默认启用 `@deepseek-ai/dsh-remote-config` 缓存拉取（`harness.deepseek.com/api/v0/config`），`dsh_session_log` 默认限发 `deepseek.com`（可经 `DSH_SESSION_LOG_ALLOW_CUSTOM_ENDPOINTS` 放行），OTel 默认按批上报。
- **核心会话拆分、`pi-ai` 1.8.0 与底层生态迁移（新增 `24` 条、更新 `1` 条升级指南）**：将 `@deepseek-ai/dsh-session` 拆分为接口库（`dsh-session`）、插件存储（`dsh-session-store`）与数据层（`dsh-session-data`/`-persisted`），移除 `Session.create` 等旧接口；`pi-ai` 升级至 `1.8.0`（Gemini `xhigh`、目录 `-310`/`+362` ID、新请求默认值）；新增可替换 `dsh-client-ui-react`、可切换 TS 6/7/`tsrs` 构建、内置插件升级修复技能、`conversation.chat.user-actions` 槽位、`ToolDefinition.environment`、工作区「归档所有会话」、启动/界面提速、自有 Markdown 公式语法、活会话消息反馈、常驻目录工厂及 Cordis `ctx.emit()` `AggregateError` 错误隔离。

---

## 前序预发布版：0.2.3-alpha.3（2026-11-28）

承接 `dsh-v0.2.3-alpha.2`（`2026-11-22`）的 `0.2.3` 第三个 Alpha 预发布版本（`dsh-v0.2.3-alpha.3`，官方 GitHub Release `published_at`：`2026-11-28 20:36:49 UTC+8` / `2026-11-28T12:36:49Z` UTC；早先 git 合并提交 `841f76d3c51` 于 `2026-11-28 19:40:37 UTC+8`）。亮点、实验门控/平台边界与迁移要点见 [dsh/2026-11-28_0.2.3-alpha.3.md](dsh/2026-11-28_0.2.3-alpha.3.md)，完整技术细节见 [full/dsh/2026-11-28_0.2.3-alpha.3.md](full/dsh/2026-11-28_0.2.3-alpha.3.md)。_（仅基于只读 git 标签 diff 与官方 Release 元数据核验，未做运行时或构建/测试验证。）_

### 核心亮点

- **语音输入云端识别与实验性语音朗读**：既有可选 **语音输入** 包新增 DeepSeek 云端识别（`/v1/tools/asr`），并将默认值由本地 SenseVoice 改为自动选择（有 DeepSeek 凭据时优先云端并按音频时长计费；保持本地识别须改选 **SenseVoiceSmall (INT8)**）；新增默认关闭的实验性 **语音朗读** 包（`@deepseek-ai/dsh-read-aloud-bundle`），调用 DeepSeek 云端 TTS（`stella`/`tide`，按播放进度分段并按提交字符计费；跳过代码块、表格与公式）。
- **桌面端 Office 原生只读预览、命令行安装 IM 插件与侧栏对话**：新增仅桌面端可见且默认关闭的 **Office 只读预览** 包（`@deepseek-ai/dsh-office-frame-forwarding-bundle`，macOS/Windows 桌面端原生浏览 DOCX/XLSX/PPTX 与全屏放映）；新增需命令行安装的实验性 `@deepseek-ai/dsh-im-bundle`（**飞书/Lark** WebSocket + 默认禁用的 **QQ**，需显式配置凭据与放行名单）以及 `@deepseek-ai/dsh-client-ui-sidechat`（`/side` 右侧栏分支续聊）。
- **「连接器」标签页、GitHub/GitLab 统一审阅与工作树提交授权**：新增默认关闭的可选实验包 **连接器** 标签页（`@deepseek-ai/dsh-client-ui-connectors`，通过默认开启的推荐卡片安装官方连接器时亦会自动启用）以管理官方连接器与自定义 MCP 服务器；`@deepseek-ai/dsh-forge-gitlab` 补齐全局 `viewer` 列表与 GitHub PR 集中展示，本地改动支持暂存/还原与跨工作树查看；启用工作树支持后，链接工作树在 **macOS 与 Linux** 上可在 `workspace-write` 模式下直接提交（Windows 进程仍忽略额外可写根目录）。
- **重大平台、工具与客户端迁移（新增 `30` 条、更新 `3` 条升级指南）**：`apply_patch` 改为默认跟随 `edit` 开启；Web 与桌面客户端升级至 **React 19**（`^19.3.1`）；`ui-slots`/`ui-primitives`/`ui-dockkit` 转为 `immediately: true` 动态插件并支持包内分片加载及按包实验性 JS/样式隔离；可组合 `tool-registry-{native,ptc}` 取代工具执行器；Office 工具更名 `document_*` 并支持 Poppler 优先的 PDF 渲染与 Linux 原生 glibc LibreOffice Kit `0.2.4`；Computer Use 增强应用启动、`showDiff` 与 Windows 跨会话授权及部分无障碍树读取；桌面端更新渠道重置为默认 `stable`（连点当前版本 5 次解锁）；默认 `sdk` 纳入 `cordis_inspect` 与 `mcp-manager`；原生 DeepSeek 推理请求附加子智能体归属标头；可选 SQLite 升级为单事件单行 schema v3 并支持 30 天闲置冷归档。

---

## 前序预发布版：0.2.3-alpha.2（2026-11-22）

承接 `dsh-v0.2.3-alpha.1`（`2026-11-22`）的运行时下限与依赖安全对齐 Alpha 预发布版本（`dsh-v0.2.3-alpha.2`，官方 GitHub Release `published_at`：`2026-11-22 19:00:39 UTC+8` / `2026-11-22T11:00:39Z` UTC；早先 git 合并提交 `4b399c39a6d` 于 `2026-11-22 16:50:28 UTC+8`）。精确 Node.js 版本范围、检查位置与迁移说明见 [dsh/2026-11-22_0.2.3-alpha.2.md](dsh/2026-11-22_0.2.3-alpha.2.md)，完整技术细节见 [full/dsh/2026-11-22_0.2.3-alpha.2.md](full/dsh/2026-11-22_0.2.3-alpha.2.md)。_（仅基于只读 git 标签 diff 与官方 Release 元数据核验，未做运行时或构建/测试验证。）_

### 核心亮点

- **将 Node.js 要求提高至 `^24.22.3 || >=26.13.1`（新增 `1` 条升级指南）**：在根 `package.json` 与 `@deepseek-ai/dsh`（`apps/cli/package.json`）将 `engines.node` 由 `>=24.9.0` 调整为 `^24.22.3 || >=26.13.1` 以对齐 2026 年 11 月 `undici` 安全修复——允许 `24.x` 中 `>=24.22.3`（并非严格等于 `24.22.3`）以及 `>=26.13.1`（semver 语义包含 `27+`，但 CI 仅覆盖 `24.22.3`、最新 `24` 与浮动 `26`），排除 `<24.22.3`、全部 `25.x` 与 `26.0.0`–`26.13.0`。仓库未启用 `engine-strict` 且 CLI 启动无运行时版本拦截，严格 `=== '24.22.3'` 仅作用于 CI `DSH_NODE_COMPAT_BUILD=1` 门禁及内置主运行时 / Python 单文件可执行打包。
- **同步对齐 `undici` 安全固定、Electron `^44.11.5`、内置 Node `24.22.3` 与 9 个 vendor 预发布号**：新增 `undici` 工作区 `overrides`（`6.29.1` / `7.30.2` / `8.12.4`）与直接依赖 `8.12.4`，桌面端 Electron 由 `^44.7.0` 升至 `^44.11.5`（内嵌 Node `24.22.3`）并配套升级 `node-addon-require-builtin ^0.1.10`，主运行时锁与 Python SDK 单文件可执行构建精确锁定 Node `24.22.3`，并将 9 个内部 vendor 包升至 `*-alpha.1`。相较 `0.2.3-alpha.1` 无面向用户的 UI、CLI、协议或业务功能变化。

---

## 前序预发布版：0.2.3-alpha.1（2026-11-22）

承接 `dsh-v0.2.2-rc.5`（`2026-11-18`）的 `0.2.3` 首个 Alpha 预发布版本（`dsh-v0.2.3-alpha.1`，官方 GitHub Release `published_at`：`2026-11-22 11:19:36 UTC+8` / `2026-11-22T03:19:36Z` UTC；早先 git 合并提交 `d98f5d68519` 于 `2026-11-22 00:45:52 UTC+8`；本篇对应 `alpha.1`，不含后续 npm `alpha.2`）。亮点、实验门控/平台限制与安全迁移见 [dsh/2026-11-22_0.2.3-alpha.1.md](dsh/2026-11-22_0.2.3-alpha.1.md)，完整技术细节见 [full/dsh/2026-11-22_0.2.3-alpha.1.md](full/dsh/2026-11-22_0.2.3-alpha.1.md)。_（仅基于只读 git 标签 diff 与官方 Release 元数据核验，未做运行时或线上 OAuth/账单验证。）_

### 核心亮点

- **统一连接器账号、MCP OAuth 与 7 个独立可选连接器**：插件页支持统一连接器账号管理、显式 MCP OAuth 与后台刷新、可选按需加载 MCP 工具及共用 CLI 账号/上游技能底座；新增 **Linear**、**Notion**、**腾讯文档**、**飞书**、**企业微信**、**腾讯会议**、**钉钉** 共 7 个独立可选连接器（均未预装预启，其中**飞书**与**企业微信**仅支持 macOS 与 Windows `x64`）。
- **Web 远程登录、设备配对与会话状态界面**：Web 模式新增 **设置 → 远程连接**（一次性二维码、私有登录链接、审批配对；桌面端窗口不显示）、可插拔连接鉴权 API、`webServer` 路由默认 `auth: 'required'` 及单主机 17 端口 Cookie 上限；Web/桌面端新增可停靠拖拽排序的 **会话状态面板** 与跨端同步的 **已读/未读** 状态。
- **实验性 Git 仓库插件源、时间线与代码审阅 / GitLab**：均归属**默认关闭的可选实验包**——插件市场新增 Git 仓库索引源（含宿主 Git/SSH 凭据访问的私有仓库）；新增 **时间线** 插件（任务树、阻塞项、可点击进度条、额外耗 token 的定时报告、跟随对话语言）；代码审阅新增 **代码审阅页面**（目前仅列 GitHub PR，依赖本机 `gh`）、扩展机制与会话关联 **GitLab** MR 审阅/合并（依赖本机 `glab`）。
- **重要安全与运行时迁移（新增 `55` 条、更新 `2` 条升级指南）**：`workspace-write` 边界随会话实时 `cwd` 切换（移除 `working_directory` 与子代理 `cwd`，工作树改用 `enter_worktree`/`exit_worktree`，工作树 Git 写入需额外授权，归档清理在沙箱外执行）；统一 `ctx.deepseekAuth`（API 密钥提供方更名 **DeepSeek API**，完整保留 `rc.5` 搜索边界——免按次调用费但不等于搜索免费，仍消耗辅助模型 token）；升级 Cordis Core 至 `4.0.0-rc.12` 并在标准模式默认启用 `cordis_inspect`；Node PTC 默认切为持久作用域 REPL 并**移除 Python PTC**；Computer Use 新增实验性 Windows 支持、`cua-mcp` 与启用后标准模式/SDK/headless 默认 `cua_run_code`；个性化推荐默认开启；Office 合并为 `/office` 并内置 `pypdf`；新增需手动配置的实验性 SQLite 会话存储（默认仍为 JSONL）。

---

## 前序预发布版：0.2.2-rc.5（2026-11-18）

承接 `dsh-v0.2.2-rc.4`（`2026-11-18 UTC+8`）的预发布候选版本（`dsh-v0.2.2-rc.5`，官方 GitHub Release `published_at`：`2026-11-18 20:51:39 UTC+8` / `2026-11-18T12:51:39Z` UTC；早先 git 合并提交 `9c2670d3bce` 于 `2026-11-18 17:45:47 UTC+8`）。亮点、路由/回退/计费边界及迁移说明见 [dsh/2026-11-18_0.2.2-rc.5.md](dsh/2026-11-18_0.2.2-rc.5.md)，完整技术细节见 [full/dsh/2026-11-18_0.2.2-rc.5.md](full/dsh/2026-11-18_0.2.2-rc.5.md)。_（仅基于只读 git 标签 diff 与官方 Release 元数据核验，未做运行时或真实账单验证。）_

### 核心亮点

- **按模型路由自动选择网页搜索提供方与设置项更名** _（官方说明：「DeepSeek 模型使用 DeepSeek 服务端搜索，搜索不按次收费；其他模型默认使用 DeepSeek Search API」）_：`dsh-base` 取消写死 `web.searchProvider`，网页搜索提供方默认改为 **自动选择**，未固定时仅在内置 `'deepseek-official'` 与 `'deepseek-account'` 两条模型路由上优先选用 **DeepSeek 服务端搜索**（`deepseek-official`，全 8 语种由 **DeepSeek（旧版）** 更名），在其他模型路由（含经自定义路由接入的 DeepSeek 模型）及模型请求外默认选用 **DeepSeek Search API**（`deepseek-search-api`）；仅支持本地 `available()` 单一可用顺延，执行期零回退（含 `1` 条自定义网关升级指南；官方声明仅免按次费但每次查询仍消耗辅助模型 token，源码不证明实际账单）。
- **DeepSeek 服务端搜索支持内联 `snippet` 摘要提取**：`@deepseek-ai/dsh-web-search-deepseek` 新增优先提取 `web_search_result.snippet`，仅在缺失时回退文本块 `citations[].cited_text`，确保 `/anthropic/v1/messages` 不返回 `citations` 时仍保留网页摘要。

---

## 前序预发布版：0.2.2-rc.4（2026-11-18，UTC+8）

承接 `dsh-v0.2.2-rc.3`（`2026-11-13`）的预发布修复候选版本（`dsh-v0.2.2-rc.4`，官方 GitHub Release `published_at`：`2026-11-18 01:53:41 UTC+8` / `2026-11-17T17:53:41Z` UTC；早先 git 合并提交 `3f321d32bfe` 于 `2026-11-17 21:30:09 UTC+8`）。亮点、官方声明与源码实证对照及破坏性变化见 [dsh/2026-11-18_0.2.2-rc.4.md](dsh/2026-11-18_0.2.2-rc.4.md)，完整技术细节见 [full/dsh/2026-11-18_0.2.2-rc.4.md](full/dsh/2026-11-18_0.2.2-rc.4.md)。_（仅基于只读 git 标签 diff 与官方 Release 元数据核验，未做运行时验证。）_

### 核心亮点

- **DeepSeek 流式内容安全拒答 `CONTENT_REFUSED` 与计费用量保留** _（官方说明：「优化模型请求收到异常消息响应时的表现」）_：DeepSeek Messages 流以 `stop_reason: "refusal"` 结束时，现先产出拒答前已计费的 token 用量，再抛出不可重试的新错误码 `CONTENT_REFUSED`（保留 `stop_details.explanation`，Web 端撤回半截草稿，Session 将其保存在模型历史之外的 `assistant/attempt` 中），不再中途误抛 `MALFORMED_RESPONSE` 并丢弃用量（含 `1` 条 SDK/事件错误码升级指南；请求侧未发送 `safety_check` 字段）。
- **桌面端 LiveShare 隧道子进程透传 `ELECTRON_RUN_AS_NODE`** _（官方说明：「修复 LiveShare 在桌面端无法创建分享的问题」）_：`@deepseek-ai/dsh-experimental-liveshare` 启动 owner-gateway 网关子进程（`process.execPath`）时转发宿主 `ELECTRON_RUN_AS_NODE`，使 `mac` / `win` Electron 桌面端以 Node 模式运行子进程而非作为重复 GUI 实例被单实例锁秒退，并同步修复 `owner-credential-horizon.host.spec.ts` 硬编码日期过期问题。

---

## 前序预发布版：0.2.2-rc.3（2026-11-13）

承接 `dsh-v0.2.2-rc.2`（`2026-11-11`）的预发布候选版本（`dsh-v0.2.2-rc.3`，`2026-11-13 13:26:07 UTC+8`）。亮点、新功能、修复与破坏性变化见 [dsh/2026-11-13_0.2.2-rc.3.md](dsh/2026-11-13_0.2.2-rc.3.md)，完整技术细节见 [full/dsh/2026-11-13_0.2.2-rc.3.md](full/dsh/2026-11-13_0.2.2-rc.3.md)。

### 核心亮点

- **DeepSeek 官网对话导出导入器（实验性插件）**：新增可选实验性插件「DeepSeek 会话导入」（在 **插件 → 更多 → 实验性插件** 中开启），在「新建会话」右侧提供上传按钮，支持将 `chat.deepseek.com` 导出的 `deepseek_data-*.zip` 导入至指定工作区并转为可续聊的原生 DSH 会话（保留标题、时间戳、思考过程、网页搜索/抓取卡片、阅读链接与图片附件，支持 8 种语言），并配套开放 `sidebar.session.action` 侧栏扩展槽与可复用的 `workspace.picker` 工作区选择器工厂。
- **会话日志 ZIP 导出容错增强**：导出会话日志 ZIP 时遇到已删除、合成文件卡片或无效附件引用不再中断整个下载，改为写入 `attachments-missing.txt` 清单并在提前取消时自动关闭所有活动文件流。
- **Windows 更新重启目录占用与 CI 沙箱修复**：修复 Windows NSIS 更新重启状态窗占用安装目录导致替换受阻的问题，为 Linux CI 接入经 SHA-256 校验的 `bubblewrap` 归档缓存与有界下载，且相较 `0.2.2-rc.2` **无破坏性变化**。
