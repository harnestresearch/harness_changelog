# DSH (DeepSeek Harness) 最新版本改动

[English](../../full/dsh.md) | 简体中文 · [精简版 (Highlight)](../dsh.md) | **完整详情 (Full Detail)**

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）技术版本索引（当前收录预发布版 `0.3.0-rc.4`）见 [dsh/README.md](dsh/README.md)。

## 0.3.0-rc.4 — 预发布版 Prerelease（2026-12-17）

详细改动见 [dsh/2026-12-17_0.3.0-rc.4.md](dsh/2026-12-17_0.3.0-rc.4.md)。

### 版本概览

`dsh-v0.3.0-rc.4`（官方 GitHub Release `published_at` `2026-12-17 19:51:53 UTC+8` / `2026-12-17T11:51:53Z` UTC；对应 git 标签提交 `22a53e17f6b` 于 `2026-12-17 18:45:39 UTC+8`，由 PR #10727 在功能回移 PR #10729 `d775c59e6ca` / `8cf7820f06d` 之后合入升版提交 `8039a8d2a74`）是承接祖先标签 `dsh-v0.3.0-rc.3`（`181d6850adc`，官方发布于 `2026-12-16 16:22:41 UTC+8`）的第四个 `0.3.0` **候选版本（Release Candidate）**，涵盖 `4` 个提交（`2` 个 first-parent 合并提交）与 `462` 个修改文件（`+526 / -488` 行：`450` 个仅版本号升版的 `package.json` + `12` 个非清单文件，`0` 新增/删除/重命名；包总数 `509 → 509`，`vendor/*` 零升版，`pnpm-lock.yaml` 零改动，新增 `0` 条并更新 `0` 条 `docs/upgrade-guide`；严格基于只读上游 git 对比 diff 与官方 Release 元数据核验，未执行动态运行）。

### `bash` 运行时可选 `description` 与终端卡片区分逻辑

- **`@deepseek-ai/dsh-tool-bash` 模型 Schema 与执行/回放校验分离（PR #10729，回移 `#10715` `3461594f0a9`）**：将 `BashToolArgs.description` 改为可选，`validateCommandArgs()` 改为 `args.description?.trim().length === 0`，移除 `defineTool(...)` 内 `parameters.description` 的 `required: true`（使仅前台与任务注册表两个 `bashTool()` 变体在执行与软校验回放中接受 `undefined`），并在返回时保留 `{ ...tool, parameters: { ...tool.parameters, required: ['description', 'command'] } }`（面向模型 Schema 仍要求在 `command` 前提供 `description`；显式 `null`/非字符串/空白字符串仍被拒绝；`pwsh` 未改动）。`presentBashCall()` 改为接收 `BashToolArgs`，在 `description === undefined` 时省略后台 `content` 或前台 `description`。
- **`@deepseek-ai/dsh-client-ui-tool` 一次性 Bash 识别、文档/测试/快照与发版升版（PR #10729、#10727）**：`terminal-card-model.ts` 将 `shellCall(block, parsed)` 改为接收完整 `block`（同步更新 4 处调用），前移非字符串/空白 `description` 拒绝逻辑，且**仅**在 `name === 'bash' && 'kind' in block && recordedAbsolutePath(block.meta, 'cwd') !== undefined` 时将省略 `description` 的调用判定为非持久命令（渲染终端输出/退出码，含 `parentCallId` 嵌套调用，或已完成后台 `{ cwd, running: false, background: true }`；运行中、`pwsh` 及缺少绝对 `meta.cwd` 的已完成调用保持 `persistent: true` / 通用回退）。同步更新 `tool-bash` 与 `ui-tool` 双语 README（及 `README.i18n.yaml` 哈希）、单元/集成测试与 `snapshots/session/bash-tool-turn/session.v4.jsonl`；`450` 个工作区 `package.json`（根目录 `1`、`apps/*` `6`、`packages/**` `443`）升至 `0.3.0-rc.4`。

---

## 前序预发布版：0.3.0-rc.3（2026-12-16）

详细改动见 [dsh/2026-12-16_0.3.0-rc.3.md](dsh/2026-12-16_0.3.0-rc.3.md)。

### 版本概览

`dsh-v0.3.0-rc.3`（官方 GitHub Release `published_at` `2026-12-16 16:22:41 UTC+8` / `2026-12-16T08:22:41Z` UTC；对应 git 标签提交 `181d6850adc` 于 `2026-12-16 14:24:43 +0800`，其中 vendor 补丁升版 `024c564b684` 经 PR #10629、版本升版 `6ad8a335721` 经 PR #10630 先行并入，随后合入 PR #10598 与 #10635）是承接祖先标签 `dsh-v0.3.0-rc.2`（`3c8592f5417`，官方发布于 `2026-12-14 16:36:36 UTC+8`）的第三个 `0.3.0` **候选版本（Release Candidate）**，涵盖 `98` 个提交（主线 `13` 个 first-parent 提交/合并）与 `713` 个改动文件（`+6,445 / -1,665` 行：`469` 个修改的 `package.json` 清单 + `244` 个非清单文件，`0` 重命名/删除；包总数 `509 → 509`，新增 `3` 条并更新 `0` 条 `docs/upgrade-guide`；严格基于只读 git 标签对象与官方 Release 元数据核验，未执行动态运行）。

### Computer Use 默认启用、审批超时与首次提示、投屏虚拟指针、聊天工具白名单与原生修复

- **Computer Use 默认启用、默认技能、阻塞截止时间与首次使用提示（PR #10585、#10396、#10592、#10598）**：将 macOS/Windows 上 `ui-cua.enabled` 默认值由 `false` 改为 `true`（Linux 省略，`blockSystemInput: true` 不变），并将 `CuaConfigFields.offerSkill` 默认值改为 `true`（扩充 `assets/computer-use.md` `+131 / -17` 与强制阅读描述）；`dsh-user-questions` 新增 `timeoutMs` / `QuestionDeadline` / `watchTimeout` / `holdTimeout`（LiveShare 均标为 `owner-only`）与 `ASK_TIMED_OUT`，`ui-user-questions` 与 `ui-approval` 新增 `autoReject` 倒计时与 `mainView`/交互取消逻辑，`CuaConfigFields.approvalTimeoutMs` 默认 `30_000` 并门控在 `ctx.get('cuaInputPreference') !== undefined`（`web-app/cua.patch.yml` 净 diff 为 `0` 行）；新增一次性输入框引导卡片 `cua-first-use`（`isCuaFirstUseQuestion()` 宿主专属 `detail` 判别、`CuaPermissionStore` `firstUseDismissed`、`firstUseGate` 跨会话同步关闭、8 种语言、macOS 权限提醒，手动关闭免除本次紧随应用审批超时）。
- **投屏预览虚拟指针浮层、拖拽防丢失与 macOS 附属窗口复用（PR #10397、#10611、#10635）**：`dsh-app-cast` 新增 `ctx.appCastOverlays` 与键控根槽位 `app-cast.overlay`，`dsh-cua-animations/client` 注册 `key: 'cua-pointer'`（`PointerCue` Zod Schema、CSS 插值 `Pointer.tsx`、原生 `watch`/`unwatch` 与 `{"event":"cursor"}`，`native/build.mjs` 原子 `renameSync` 替换 `dsh-cua-animator`）；`Panel.tsx` 将拖拽/缩放迁移至 window 捕获阶段监听与 `blur` 并以 `data-dragging` 全屏 `::before` 遮罩隔绝嵌入式页面；macOS 经 `SLSWindowIteratorGetParentID` 与 AX（`presentationTargets`）解析活跃捕获、门控 `includeChildWindows(for:)`、子窗口离开时恢复父 `overlayTarget`，并在 `frameAttacher()` 保留隐藏 `FrameRx` 接收器直至 `channel.closed`。
- **聊天工具白名单、macOS/Windows CUA 原生修复与发版升版（PR #10622、#10556、#10506、#10553、#10629、#10630）**：`dsh-tool-registry-native` 新增 `Config.allow?: string[]`，`dsh-working-directory-context` 新增 `Config.required?: boolean`（`web-app` 与 `sdk-preset` `presets/chat.patch.yml` 均设为 `allow: [web_search, web_fetch]` 与 `required: false`）；macOS `FeedbackPanel` 显示前通过 SkyLight 设置 `IgnoreForScreencaptureWindowSelection`；Windows `HeldInputs.cs` 将已入队窗口消息按住状态与系统键鼠并轨跟踪（`mode: "system" | "window"`、STA 逆序释放、展开组合键/点击/拖拽、丢弃已销毁控件）；排除顶级 `Windows.UI.Core.CoreWindow` 句柄并移除 `WindowCapture.cs` 严格 `PixelWidth`/`PixelHeight` `WINDOW_CHANGED` 异常；新增 `3` 条升级指南（`cua-default-enabled`、`computer-use-skill`、`chat-tools`）；`18` 个 `vendor/*` 包补丁升版（零源码 diff，发布 `adapter-lark 4.0.2`），`450` 个工作区清单升至 `0.3.0-rc.3`。

---

## 前序预发布版：0.3.0-rc.2（2026-12-14）

详细改动见 [dsh/2026-12-14_0.3.0-rc.2.md](dsh/2026-12-14_0.3.0-rc.2.md)。

### 版本概览

`dsh-v0.3.0-rc.2`（官方 GitHub Release `published_at` `2026-12-14 16:36:36 UTC+8` / `2026-12-14T08:36:36Z` UTC；对应 git 标签提交 `3c8592f5417` 于 `2026-12-14 15:17:45 +0800`，其中升版提交 `694d792285d` 经 PR #10388 于 `2026-12-13 01:38:02 +0800` 并入）是承接祖先标签 `dsh-v0.3.0-rc.1`（`bb6cdc38265`，官方发布于 `2026-12-12 20:06:13 UTC+8`）的第二个 `0.3.0` **候选版本（Release Candidate）**，涵盖 `68` 个提交（主线 `17` 个 first-parent 提交/合并）与含 `-M` 重命名检测共 `4,112` 个改动文件（`+19,767 / -56,664` 行：`451` 个 `package.json` 清单 + `3,661` 个非清单文件含 `1,425` 处重命名；新增 `0` / 移除 `1` / 迁目录 `7` 个包，新增 `2` 条并更新 `7` 条 `docs/upgrade-guide`；严格基于只读 git 标签对象与官方 Release 元数据核验，未执行动态运行）。

### Computer Use 内置化、`cua-mcp` 模板、Windows npm 签名与核心/界面修复

- **Computer Use 移入内置插件配置、退役 `cua-bundle` 与桌面端专属实时预览（PR #10309、#10385）**：删除 `@deepseek-ai/dsh-cua-bundle`，将 `6` 个包迁至 `packages/computer-use/*`、`frame-forwarding` 迁至 `packages/shared-texture/frame-forwarding`，并将 `@deepseek-ai/dsh-experimental-auto-review` 恢复至 `EXTENSION_BUNDLES`；`@deepseek-ai/dsh-web-app` 导出 `./cua.patch.yml` 挂载 `ui-cua`（热更新 `enabled: false` 默认提供 `ctx.cuaEnabled`）与延迟加载的 `ComputerUseGroup`（`@deepseek-ai/dsh-cua/runtime-group`），`office-frame-forwarding-bundle` 将 `frame-forwarding` 覆写为 `inject: []` 共享帧接收器；`ui-plugin-manager` 新增键控槽位 `plugins.item.control` 与 `ctx.pluginNavigation.openItem(id)`，`app-boot` 新增 `migrateCuaBundle()`（`yaml ^2.8.1`）自动迁移旧 profile；`PermissionPanel.tsx` 以 `ctx.shortcuts.runtime === 'desktop'` 门控 **显示实时预览**。
- **官方 `cua-mcp` 模板与 Windows npm Authenticode 签名（PR #10320、#10354、#10387）**：`PROFILE_TEMPLATES` 新增 `'cua-mcp': { bundles: ['@deepseek-ai/dsh-cua-mcp'] }`（共 `7` 个随附模板，移出 `OPTIONAL_BUNDLES` 并留在 `HIDDEN_BUNDLES`）以支持 `dsh --profile cua-mcp` 直接启动，并上线双语官网指南；在自托管签名机 `dsh-win-package-trial` 新增 `sign: true` Windows `win-x64` Authenticode 签名（`cua-helper-package-windows.yml`、`sign-windows.ts`），发布脚本 `scripts/release/publish.ts` 接入 `verifyWindowsHelperTarball()` 校验清单与全文件 SHA-256，配套 `cua_windows_run_id` 产物复用。
- **旧版 `agents` 兼容、会话面板折叠预算、CUA 原生修复与仓库治理（PR #10488、#10500、#10504、#10356、#10307、#10413、#9823、#10477）**：`AgentLoop.Config` `agents` 由 `z.never()` 改为忽略的 `z.any<unknown>()`；`SessionPanel.tsx` 不再将手动展开分区移出 10 项折叠预算；`HeldInputs.IsHeld()` 修复 Windows `toggleMouse` 松开已按住系统鼠标；`dsh-cua-animations` 改为滑动开始即投递拖拽输入并将冷却顺延至长按/滑动结束 + 200 ms；`ApplicationAccess.activeApplications()` 修复子智能体委派应用在父会话面板的活动与图标显示；`ModelListingCache` 仅在列表变化时打印加载日志；`vendor/im/adapter-lark` 补齐 CommonMark 行内强调空格（`vendor/*` 零升版）；`450` 个工作区清单升至 `0.3.0-rc.2`；新增 `cua-bundle-retired` 与 `cua-native-cleanup` 两条升级指南并同步文档/快照/CI 治理提交。

---

## 前序预发布版：0.3.0-rc.1（2026-12-12）

详细改动见 [dsh/2026-12-12_0.3.0-rc.1.md](dsh/2026-12-12_0.3.0-rc.1.md)。

### 版本概览

`dsh-v0.3.0-rc.1`（官方 GitHub Release `published_at` `2026-12-12 20:06:13 UTC+8` / `2026-12-12T12:06:13Z` UTC；早先 git 合并提交 `bb6cdc38265` 于 `2026-12-12 18:18:00 +0800`）是承接祖先标签 `dsh-v0.3.0-alpha.1`（`741a7ae1a55`，官方发布于 `2026-12-11 21:42:33 UTC+8`）的首个 `0.3.0` **候选版本（Release Candidate）**，涵盖 `21` 个提交（主线 `11` 个 first-parent 提交/合并）与 `693` 个改动文件（`+3,342 / -3,647` 行：`470` 个 `package.json` 清单 + `223` 个非清单文件；新增 `0` / 移除 `1` 个包，新增 `1` 条 `docs/upgrade-guide`；官方 RC1 说明累计汇总 `dsh-v0.2.2-rc.5...dsh-v0.3.0-rc.1`；严格基于只读 git 标签对象与官方 Release 元数据核验，未执行动态运行）。

### CUA 主列表置顶、偏好设置/动画器演进、Windows Helper Job 修复、子智能体行操作与移除 Rewind

- **CUA 主列表置顶、偏好设置改版、动画器跟踪与浮窗关闭记忆**：将 `@deepseek-ai/dsh-cua-bundle` 由 `MORE_BUNDLES` 移至 `EXTENSION_BUNDLES` 索引 `0`（仍默认关闭，`@deepseek-ai/dsh-experimental-auto-review` 移至 `MORE_BUNDLES`）；macOS/Windows 拆分独立 **偏好设置** 分区、将 `blockPreview` 界面翻转为正向 **显示实时预览**、新增热更新 `ui-cua.blockAnimations`（默认 `false`）+ `ctx.cuaAnimationPreference` + 仅限 owner `cuaAccess/animationsAvailable` 与动画器 `configure { reducedMotion }` 静态模式（按原生二进制存在门控），并明确 Level 1 禁用系统输入模型提示；`@deepseek-ai/dsh-app-cast` 新增 Host 内存 `(sessionId, windowId)` 关闭抑制（移除传输 `visit` 并简化 `dismiss(id)`/`retry(id)`）；`@deepseek-ai/dsh-cua-animations` 监听 `turn/end` 清理浮层（新增 `@deepseek-ai/dsh-session`）、将指针 `StayMs` 延至 `30_000 ms`、跳过 `<80` DIP Windows 窗口、改用 macOS SkyLight / Windows WinEvent 事件驱动跟踪并流式上报 `CUA_ANIMATOR_DIAGNOSTIC`。
- **Windows CUA 共享服务 kill-on-close Job 与会话面板子智能体行操作**：`@deepseek-ai/dsh-cua-windows` 新增 `SharedJob.cs`（原生 Windows Host 传 `--host-pid`、Medium 完整性当前用户 SDDL `O:<sid>D:P(A;;GA;;;<sid>)S:(ML;;NW;;;ME)`、不可继承 `HandTo` 与 `CREATE_BREAKAWAY_FROM_JOB`，由 `@deepseek-ai/dsh-win32-process` `JOB_OBJECT_LIMIT_BREAKAWAY_OK` 放行），在桌面端自动更新 Host 退出时由内核立即终止共享服务（WSL 省略 `--host-pid` 由连接器持有）；`@deepseek-ai/dsh-client-ui-session-panel` 新增键控槽位 `conversation.session.panel.activity.item.actions`，由 `@deepseek-ai/dsh-client-ui-subagent` `SubagentRowActions` 恢复本地子智能体行右侧栏打开按钮，并更新 `HoverCard` 在 `disabled` 恢复 `false` 时重启停留计时。
- **移除 `@deepseek-ai/dsh-client-ui-rewind` 与 Vendor `4.2.0` 家族转正（新增 `1` 条升级指南）**：删除命令行独立安装包 `@deepseek-ai/dsh-client-ui-rewind`（`62` 文件、`+67 / -2,424` 行）、`ctx.rewind` 与 `rewind` Remote，新增 `docs/upgrade-guide/v0.3.0-alpha.1/client-ui-rewind-removed/`（既有 `origin: 'rewind'` 会话保持可读）；全部 `18` 个 `vendor/*` 包（`cordis 4.2.0`、`cosmokit 1.10.0`、`schemastery 3.20.0`、`im/* 4.0.1`/`5.0.1` 等）零代码 diff 由 `*-alpha.4` 转正为稳定版本，`451` 个工作区清单升至 `0.3.0-rc.1`。

---

## 前序预发布版：0.3.0-alpha.1（2026-12-11）

详细改动见 [dsh/2026-12-11_0.3.0-alpha.1.md](dsh/2026-12-11_0.3.0-alpha.1.md)。

### 版本概览

`dsh-v0.3.0-alpha.1`（官方 GitHub Release `published_at` `2026-12-11 21:42:33 UTC+8` / `2026-12-11T13:42:33Z` UTC；早先 git 合并提交 `741a7ae1a55` 于 `2026-12-11 20:59:15 +0800`）是承接祖先标签 `dsh-v0.2.3-alpha.4`（`da0d9842537`，官方发布于 `2026-12-05 22:16:33 UTC+8`）的首个 `0.3.0` **Alpha 预发布版**，涵盖 `744` 个提交（主线 `145` 个 first-parent 提交/合并）与 `3,763` 个改动文件（`+156,644 / -34,699` 行；含 `10` 个全新 DSH 包 + `1` 个转正迁移包 + `7` 个更名包，新增 `22` 条并更新 `1` 条 `docs/upgrade-guide`；严格基于只读 git 标签对象与官方 Release 元数据核验，未执行动态运行）。

### 账号会话导入、聊天模式、Device Hub、CUA 浮窗与动效、Linux AppImage、`sdk-preset` 与核心重构

- **默认启用账号会话导入、`chat` 预设与远程连接 Device Hub**：`@deepseek-ai/dsh-deepseek-chat-import` 迁至 `packages/account/`（列入 `RETIRED_BUNDLES`，由 `dsh-web-app` 直接挂载于 **设置 → 通用 → 数据管理**，仅限 owner，支持 **从账号导入** 导出/轮询/下载及 `$DSH_HOME/cache/deepseek-chat-import` `5 GiB` 磁盘暂存与 `archiveFd`）；内置 `preset-chat`（`@deepseek-ai/dsh-latest-reminder`）并支持未记录预设会话首次续聊时写入 `agent-preset/selected`（此后 `headless --session-id` 拒接）；`dsh-web-app` 默认挂载 `@deepseek-ai/dsh-device-hub` 与 `@deepseek-ai/dsh-client-ui-device-info` 支撑 Web **设置 → 远程连接** 设备在线状态与远程退出（桌面端 Electron 窗口省略）。
- **统一会话面板、实验性 CUA 浮窗/动效、CodeMirror 与连接器**：`ctx.sessionActivities` 更名为 `ctx.sessionPanelActivities`，支持超 10 项按权重自动折叠、左侧悬停详情卡、二次确认停止及新版会话岛光晕；实验性 `@deepseek-ai/dsh-cua-bundle`（默认关闭）新增桌面浮窗预览（`@deepseek-ai/dsh-app-cast`，默认 `15 fps`，提供 **阻止预览窗口**）、点击穿透钴蓝边框与虚拟指针（`@deepseek-ai/dsh-cua-animations`、`cua/operation-prepare`）、持久化允许/拒绝与 **再次询问**、子智能体共享根会话授权、Windows 前台输入仲裁（`USER_ACTIVE`）、macOS/Windows 30 秒一次性窗口监视及可选 `computer-use` 技能（`offerSkill: false`）；新增可选 CodeMirror 代码预览（`newFilePreview: false`）、连接器预安装 SVG 详情页、Codex/Claude Code MCP 导入（仅名称与 URL/命令）及上游 CLI 同步（`dws 1.0.71`、`@larksuite/cli 1.0.100`、`@tencentcloud/tmeet 1.1.3`、企业微信技能 `078e7e10`），Forge 支持评论锚定代码行、筛选、右侧栏 PR 标签、`glab` 已登录主机与工作树分叉点对比。
- **Linux AppImage、`sdk-preset`、PTC `disableNodeApi`、实验性开发者工具/执行宿主、`pi-ai` 1.9.0 与底层迁移（新增 `22` 条、更新 `1` 条升级指南）**：新增 `linux-x64` AppImage 打包（`toolsets.appimage: 1.0.3`、`*-linux.yml`、`desktopPlatform: 'linux'`；自动上传暂限 `test`/`nightly`）、`dsh --profile sdk-preset`（`HIDDEN_BUNDLES`，Web 五套预设与 HMR 热重载）、PTC `disableNodeApi`（拒绝 `per-call`，协议 `5 → 6`）与求值 `AbortSignal` 透传、`pi-ai` `1.8.0 → 1.9.0`（`-22`/`+55` ID、`8` 个 OpenRouter 下调容量）+ 自定义 Anthropic `supportsMidConvoToolChanges` + 图片 token 估算、`libreoffice-kit 0.2.5`、IM `WsClientBase.forceReconnect()`（vendor `4.0.1-alpha.4`）、实验性开发者工具主线程卡顿 CPU 采样/实时配置/底部标签 + `@deepseek-ai/dsh-client-ui-slot-inspector`、侧栏对话更新 + 独立命令行 `@deepseek-ai/dsh-client-ui-rewind`、隐藏 `exec-host*` 更名与托管远端 Node 引导 + `@deepseek-ai/dsh-working-directory-context`、DeepSeek `x-client-platform`/`x-client-version` 请求头、`@deepseek-ai/dsh-host-environment` + OTel 仅按批上报、`agent-loop` → `ctx.agents`（移除声明式 `agents`）、子智能体 `continuable: true` 及 `SessionData` State Map 与两阶段投影发布。

---

## 前序预发布版：0.2.3-alpha.4（2026-12-05）

详细改动见 [dsh/2026-12-05_0.2.3-alpha.4.md](dsh/2026-12-05_0.2.3-alpha.4.md)。

### 版本概览

`dsh-v0.2.3-alpha.4`（官方 GitHub Release `published_at` `2026-12-05 22:16:33 UTC+8` / `2026-12-05T14:16:33Z` UTC；早先 git 合并提交 `da0d9842537` 于 `2026-12-05 20:54:56 +0800`）是承接祖先标签 `dsh-v0.2.3-alpha.3`（`841f76d3c51`，官方发布于 `2026-11-28 20:36:49 UTC+8`）的第四个 `0.2.3` **Alpha 预发布版**，涵盖 `737` 个提交（主线 `147` 个 first-parent 提交/合并）与 `4,005` 个改动文件（`+141,102 / -30,538` 行；新增 `16` 个生产/实验 DSH 包 + `1` 个 vendor 包 + `2` 个私有辅助/夹具清单，移除 `0` 个包，新增 `24` 条并更新 `1` 条 `docs/upgrade-guide`；严格基于只读 git 标签对象与官方 Release 元数据核验，未执行动态运行）。

### SSH 远端执行环境、会话续跑、IM 机器人管理/Telegram、CUA 打包、会话拆分与 `pi-ai` 1.8.0

- **隐藏 SSH 远端环境包与实验性会话续跑**：新增 `@deepseek-ai/dsh-client-ui-environment`（`OPTIONAL_BUNDLES`/`EXPERIMENTAL_BUNDLES`/`HIDDEN_BUNDLES`——**默认关闭**且插件页无卡片，须在 `dsh.profile.bundles` 启用），挂载 `environment`、`environment-ssh-config`、`tool-environment`（`allowHostSwitch: false`）与 `client-ui-environment`，配套抽取 `dsh-fs-env`/`dsh-util-bwrap`/`dsh-util-file-operations`、`ToolDefinition.environment`、`ToolCallParent` 与协议 `1.0`（`daemon-1.js`，拒接协议 3 并报 `ENVIRONMENT_DAEMON_UPGRADE_REQUIRED`）；新增可选实验包 `@deepseek-ai/dsh-session-auto-resume`（`MORE_BUNDLES`，**默认关闭**，`policy: 'resume'`/`unsettledPolicy: 'ask'`/`settleMs: 60000` 及仅 owner 可见的 `shell.overlay` 恢复卡片）。
- **IM 运行时机器人管理、独立 Telegram MTProto 与 Computer Use 安全/打包**：命令行安装的 `@deepseek-ai/dsh-im-bundle`（仍不在 `OPTIONAL_BUNDLES`）新增 `@deepseek-ai/dsh-im-connector{,-lark,-qq}` 与 `@deepseek-ai/dsh-client-ui-im-connector` 实现飞书/Lark 与 QQ 机器人扫码/凭据管理，QQ 适配器新增 `<forward>` 合并转发解析；新增独立挂载的 `@deepseek-ai/cordis-plugin-im-adapter-telegram`（`4.0.1-alpha.3`）与 `@deepseek-ai/dsh-im-telegram-store`（`im-bundle` 与 `im-connector` 均未挂载）；Windows `x64` 桌面版与 npm 发行产物附带 `.NET Framework`（`net48`）CUA 辅助程序，macOS/Windows 默认阻止 `useSystemInput`（`cua-system-input-default`），macOS 新增前台输入仲裁（`USER_ACTIVE`）、跨桌面（`WINDOW_ON_OTHER_SPACE`）与遮挡（`WINDOW_OBSCURED`）处理，`getApp` 移除 `authorization.persistable`，对话历史支持 CUA 操作卡片与截图展开。
- **桌面远程配置/三渠道、会话日志白名单、`dsh-session` 拆分、`pi-ai` 1.8.0 与 Cordis `4.2.0-alpha.3`（新增 `24` 条、更新 `1` 条升级指南）**：隐藏 `@deepseek-ai/dsh-desktop-host` 默认启用 `@deepseek-ai/dsh-remote-config`（`harness.deepseek.com/api/v0/config` 携带 `X-Harness-Anonymous-User-Id`/`X-Harness-User-Hash` 与本地快照缓存，npm CLI 不含），桌面端直接提供 `stable` + `develop`（`nightly` 需连点 5 次，官网安装包限定 `stable`）；`dsh_session_log` 限发 `deepseek.com`（支持 `DSH_SESSION_LOG_ALLOW_CUSTOM_ENDPOINTS`）并附带宿主 `environment` 事实，`dsh-base` 将 OTel 默认设为 `recordFormat: per-batch`；将 `@deepseek-ai/dsh-session` 拆分为接口库、`@deepseek-ai/dsh-session-store` 与 `@deepseek-ai/dsh-session-data`/`-persisted`（移除 `Session.create` 等旧构造/分支接口）；`pi-ai` 由 `1.3.0 → 1.8.0`（Gemini `xhigh`、`-310`/`+362` ID、新请求默认值）并将可重试 `INVALID_TOOL_ARGUMENTS` 扩展至 DeepSeek Messages；新增可替换 `dsh-client-ui-react`、TS 6/7/`tsrs` 构建切换、内置插件升级修复技能（PR #9580）、`conversation.chat.user-actions`、`ctx.sessionActivities`、活会话消息反馈、常驻目录工厂、`models/*`/`desktopFiles/*` Remote、自有 Markdown 数学语法、启动/界面性能优化及 Cordis `4.2.0-alpha.3` `ctx.emit()` `AggregateError` 错误隔离、延迟访问错误栈与 HMR 已求值模块读取。

---

## 前序预发布版：0.2.3-alpha.3（2026-11-28）

详细改动见 [dsh/2026-11-28_0.2.3-alpha.3.md](dsh/2026-11-28_0.2.3-alpha.3.md)。

### 版本概览

`dsh-v0.2.3-alpha.3`（官方 GitHub Release `published_at` `2026-11-28 20:36:49 UTC+8` / `2026-11-28T12:36:49Z` UTC；早先 git 合并提交 `841f76d3c51` 于 `2026-11-28 19:40:37 +0800`）是承接祖先标签 `dsh-v0.2.3-alpha.2`（`4b399c39a6d`，官方发布于 `2026-11-22 19:00:39 UTC+8`）的第三个 `0.2.3` **Alpha 预发布版**，涵盖 `1,150` 个提交（主线 `183` 个 first-parent 提交/合并）与 `6,033` 个改动文件（`+249,458 / -32,204` 行；新增 `25` 个生产/实验 DSH 包 + `8` 个 vendor 包 + `7` 个 E2E 夹具，移除 `3` 个包，新增 `30` 条并更新 `3` 条 `docs/upgrade-guide`；严格基于只读 git 标签对象与官方 Release 元数据核验，未执行动态运行）。

### 云端语音 ASR/TTS、桌面原生 Office 预览、IM/侧栏对话、连接器、React 19 与底层迁移

- **云端语音 ASR/TTS、桌面原生 Office 预览与独立 IM / 侧栏对话**：`@deepseek-ai/dsh-experimental-voice-input-bundle` 新增 `@deepseek-ai/dsh-speech-to-text-deepseek`（`/v1/tools/asr`）并将默认识别器由 `sensevoice-local` 切为 `auto`（`[deepseek-asr, sensevoice-local]`，账号优先、按时长计费）；新增默认关闭的可选实验包 `@deepseek-ai/dsh-read-aloud-bundle`（`POST /v1/tools/tts` 24 kHz PCM，`stella`/`tide`，按提交字符计费不重试，跳过代码块/表格/公式）；新增桌面端专属可选实验包 `@deepseek-ai/dsh-office-frame-forwarding-bundle`（`DESKTOP_ONLY_BUNDLES`，macOS/Windows），串联 `@deepseek-ai/dsh-shared-texture`、`@deepseek-ai/dsh-frame-forwarding` 与 LibreOffice Kit `0.2.4` `openDocument()` 提供只读 DOCX/XLSX/PPTX 预览与全屏放映；命令行安装的 `@deepseek-ai/dsh-im-bundle`（`vendor/im/*` 飞书/Lark WebSocket + 默认禁用的 QQ）与 `@deepseek-ai/dsh-client-ui-sidechat`（`/side` 右侧栏分支）均不在 `OPTIONAL_BUNDLES` 内。
- **「连接器」标签页、独立 MCP 行、GitHub/GitLab 统一审阅与工作树 `.git` 授权**：可选实验包 `@deepseek-ai/dsh-client-ui-connectors`（**默认关闭**；通过默认开启的推荐卡片安装官方连接器时同步启用）提供插件页「连接器」标签与自定义 `mcp-manager` 独立条目的增删改测（PR #9141）；`@deepseek-ai/dsh-forge-gitlab` 补齐全局 `listForViewer`/`countForViewer` 并与 `forge-github` 同页展示，本地改动新增整文件暂存/取消暂存/还原与跨工作树 `head` 查看，`WorktreeService` 自动挂载 `@deepseek-ai/dsh-sandbox-policy-git` 在 **macOS 与 Linux** 授予链接工作树 `.git` 写权限（Windows 忽略）。
- **React 19、动态 UI 插件、客户端隔离与可组合工具注册表（新增 `30` 条、更新 `3` 条升级指南）**：`tool-fs.applyPatch` 默认继承 `edit`；Web/桌面全面升级至 **React 19**（`^19.3.1`）；`ui-slots`/`ui-primitives`/`ui-dockkit` 转为 `immediately: true` 动态插件，支持包内分片加载、`__unstable_enable_client_isolation`（`script-realm-iframe` + CSS `@scope`）、`ui-responsive`、`useTheme` 与 DOM 包裹根节点（`[data-slot-item]`/`[data-slot-children]`/`[data-slot-factory]*`）；以 `tool-registry-{native,ptc}` 取代 `tool-executor-{native,ptc}`；`dsh-tool-office` 更名 `dsh-tool-document`（`document_*`、Poppler 优先 PDF 渲染、Linux 原生 glibc LibreOffice Kit `0.2.4`）；Bundle 行按 Bundle 自身依赖路径解析（PR #9038）；默认 `sdk` 挂载 `cordis-host-runner`/`tool-cordis`/`mcp-manager`；新增实验性 `dsh-environment*`、`writeBytes`、`pi-ai` 部署路由与可重试 `INVALID_TOOL_ARGUMENTS`、OTel 批上报、`schedule` 观测数据、原生 DeepSeek 子代理标头（`x-deepseek-harness-session-type` 与 `x-deepseek-harness-subagent-parent-session-id`，关闭日志上传时仍发送）、桌面端 `stable` 渠道收敛（`settings.json` v1 + 5 连击解锁）、`workspace-changes` 3 秒超时以及 SQLite schema v3 单事件单行存储与 30 天闲置冷归档。

---

## 前序预发布版：0.2.3-alpha.2（2026-11-22）

详细改动见 [dsh/2026-11-22_0.2.3-alpha.2.md](dsh/2026-11-22_0.2.3-alpha.2.md)。

### 版本概览

`dsh-v0.2.3-alpha.2`（官方 GitHub Release `published_at` `2026-11-22 19:00:39 UTC+8` / `2026-11-22T11:00:39Z` UTC；早先 git 合并提交 `4b399c39a6d` 于 `2026-11-22 16:50:28 +0800`）是承接 `dsh-v0.2.3-alpha.1`（`d98f5d68519`，官方发布于 `2026-11-22 11:19:36 UTC+8`）的运行时下限与依赖安全对齐 **Alpha 预发布版**，涵盖 `5` 个提交（主线 `3` 个 first-parent 合并：PR #8837、PR #8960、PR #8961）与 `488` 个改动文件（新增 `3`、修改 `485`；`+806 / -707` 行；含 `413` 个 `package.json` 与 `75` 个非清单文件；严格基于只读 git 标签对象与官方 Release 元数据核验，未执行动态运行）。

### Node.js 下限 `^24.22.3 || >=26.13.1`、检查位置与内置运行时对齐

- **精确 semver 范围与检查位置（`package.json:9`、`apps/cli/package.json:191`，PR #8837）**：将 `>=24.9.0` 替换为 `^24.22.3 || >=26.13.1`（等价 `>=24.22.3 <25.0.0-0 || >=26.13.1`）——允许 `24.x` 中 `>=24.22.3`（非严格相等）及 `>=26.13.1`（semver 语义包含 `27.x+`，但 CI 仅覆盖 `24.22.3`、最新 `24` 与浮动 `26`），排除 `<24.22.3`、全部 `25.x` 及 `26.0.0`–`26.13.0`。仓库无 `.npmrc` / `engineStrict`，CLI 启动链路（`apps/cli/src/{bin,installed-bin,profile-boot}.ts`）无运行时 `process.versions.node` 拦截，Python 开发载体（`python/sdk-runtime/src/deepseek_harness_runtime/__init__.py:14,147-152`）亦只改缺 `node` 提示而不查版本；严格 `=== '24.22.3'` 仅作用于 `scripts/run-gates.ts:113,496-501`（设 `DSH_NODE_COMPAT_BUILD=1` 时）、`scripts/primary-runtime/lock.json:2` + `prepare.ts:278` 与 `scripts/build-exe-for-python-sdk.ts:33-35,112-114,127-129,412-417`（`pkg --sea --targets node24.22.3-...`；`scripts/build-exe-for-ssh-helper.ts` 仍用浮动 `node24`）。
- **安全依赖、Electron `^44.11.5`、Vendor 版本号与升级指南（PR #8837、PR #8960、PR #8961）**：在 `pnpm-workspace.yaml:19-23` 新增 `undici` `overrides`（`6.29.1` / `7.30.2` / `8.12.4`）并将 4 个直接依赖升至 `8.12.4`；桌面端 Electron 由 `^44.7.0` 升至 `^44.11.5`（`apps/desktop/package.json:76`、`verified-versions.json:3,8`），`node-addon-require-builtin` 由 `^0.1.9` 升至 `^0.1.10`（4 个清单及 `minimumReleaseAgeExclude`）；更新 `27` 个 `.github/workflows/*.yml`、`scripts/wine-windows-gates.sh` 及 3 个仅改注释的 TS 文件（`packages/boot/{app-boot,hmr}`、`packages/ptc-runtime/ptc-runtime-node`）；新增 `docs/upgrade-guide/v0.2.3-alpha.1/node-24-22-3/guide.{md,zh.md,i18n.yaml}`；PR #8960 将 `9` 个 `vendor/*` 包升至 `*-alpha.1`，PR #8961 将 `404` 个工作区清单升至 `0.2.3-alpha.2`。相较 `alpha.1` 零产品、UI、CLI、协议或插件业务逻辑改动。

---

## 前序预发布版：0.2.3-alpha.1（2026-11-22）

详细改动见 [dsh/2026-11-22_0.2.3-alpha.1.md](dsh/2026-11-22_0.2.3-alpha.1.md)。

### 版本概览

`dsh-v0.2.3-alpha.1`（官方 GitHub Release `published_at` `2026-11-22 11:19:36 UTC+8` / `2026-11-22T03:19:36Z` UTC；早先 git 合并提交 `d98f5d68519` 于 `2026-11-22 00:45:52 +0800`；对应 `alpha.1`，不含后续 npm `alpha.2`）是承接祖先标签 `dsh-v0.2.2-rc.5`（`9c2670d3bce`，官方发布于 `2026-11-18 20:51:39 UTC+8`）的首个 `0.2.3` **Alpha 预发布版**，涵盖 `2,343` 个提交（主线 `240` 个 first-parent 合并）与 `7,260` 个改动文件（`+302,202 / -83,093` 行；新增 `25` 个生产包及 `apps/desktop-publisher`，移除 `2` 个包，新增 `55` 条并更新 `2` 条 `docs/upgrade-guide`；严格基于只读 git 标签对象与官方 Release 元数据核验，未执行动态运行）。

### 连接器生态、远程鉴权、会话界面、实验组合包与安全迁移

- **连接器账号、MCP OAuth、按需加载与 7 个独立连接器**：在 `dsh-base`/`dsh-web-app` 默认挂载 `@deepseek-ai/dsh-client-ui-connector-account`、`@deepseek-ai/dsh-mcp-account`、`@deepseek-ai/dsh-cli-account` 与 `@deepseek-ai/dsh-upstream-skills`，新增显式 MCP OAuth 授权/后台刷新与可选 `toolLoading: 'on-demand'`（经 `mcp__<server>__load_tools` 加载；普通服务默认仍为 `'eager'`）；新增 7 个未入 `OPTIONAL_BUNDLES` 的独立可选连接器：MCP OAuth 类 `@deepseek-ai/dsh-{linear,notion,tencent-docs}`（默认 `'on-demand'`）及 CLI 封装类 `@deepseek-ai/dsh-{feishu,wecom,tencent-meeting,dingtalk}`（**飞书**与**企业微信**仅支持 macOS 与 Windows `x64`，`@larksuite/cli` 安装脚本需 pnpm 审批）。
- **Web 远程登录、可插拔鉴权与会话状态组件**：`dsh-web-app` 默认启用 `@deepseek-ai/dsh-client-remote-connection`（一次性二维码、私有登录链接与审批配对；桌面端窗口隐藏）、拆分后的 `@deepseek-ai/dsh-host-authentication-{token,desktop}`（桌面端私有 IPC Cookie、单主机 17 端口 Cookie 上限防 HTTP 431）、默认 `auth: 'required'` 的 `webServer` 路由、可停靠拖拽的 `@deepseek-ai/dsh-client-ui-session-panel` 与独立 `@deepseek-ai/dsh-client-ui-session-status`（Host 共享已读/未读 + `completionFailed`，插件须声明 `inject: ['uiSession.sessionStatus']`）。
- **可选实验组合包（均默认关闭）**：`@deepseek-ai/dsh-experimental-plugin-market-bundle` 新增 Git 仓库插件索引（裸部分克隆复用宿主 Git/SSH 凭据）；新增 `@deepseek-ai/dsh-timeline`（任务树、阻塞项、可点击进度条、`/timeline`、`.timeline.json`、独立模型计费定时报告、「跟随对话」语言）；`@deepseek-ai/dsh-experimental-forge-bundle` 新增 **代码审阅页面**（目前仅 `forge-github` 经本机 `gh` 实现全局列表）、扩展 API（自定义视图、行注解、槽位、`forge/review-changed`）及 `@deepseek-ai/dsh-forge-gitlab`（经本机 `glab` 支持会话关联 GitLab MR，不含全局审阅列表）；`@deepseek-ai/dsh-cua-bundle` 扩至 `["darwin", "win32"]`，新增 `@deepseek-ai/dsh-cua-windows`（暂无 `systemInput`）、更名 `@deepseek-ai/dsh-cua-macos`（`useSystemInput`）、新增隐藏可选 `@deepseek-ai/dsh-cua-mcp`，并在启用 CUA 提供方后为标准模式/SDK/headless 默认提供 `cua_run_code`。
- **安全、运行时与契约迁移（新增 `55` 条、更新 `2` 条升级指南）**：移除 `working_directory` 与子代理 `cwd`，`workspace-write` 随会话实时 `cwd` 移动（工作树 `.git` 写操作需额外审批或 `additionalWritableRoots`，Windows 忽略该项），工作树改用 `enter_worktree`/`exit_worktree`，归档清理工作树在沙箱外执行；新增 `ctx.deepseekAuth`（API 密钥提供方更名 **DeepSeek API**，并完整保留 `rc.5` 路由自动搜索与计费边界——免按次调用费但每次搜索仍额外消耗 `deepseek-v4-flash` 模型 token）；Cordis Core 升至 `4.0.0-rc.12`、Loader `1.0.0-rc.9`、Include `1.2.0`（YAML 1.2 与严格校验），新增 `dsh-client-config`、HMR `--patch` 热重载与标准模式默认 `cordis_inspect`；Node PTC 默认切为 `persistent-in-memory` 作用域 REPL 并彻底移除 `@deepseek-ai/dsh-experimental-ptc-runtime-python`；退役 `@deepseek-ai/dsh-personalized-recommendations` 并由 `dsh-web-app`/`dsh-sdk-app` 默认挂载；合并 `/office` 并内置 `pypdf`；恢复持久终端入口（默认关闭）；新增需手动配置的实验性 `@deepseek-ai/dsh-session-persistence-sqlite`（默认仍为 JSONL）。

---

## 前序预发布版：0.2.2-rc.5（2026-11-18）

详细改动见 [dsh/2026-11-18_0.2.2-rc.5.md](dsh/2026-11-18_0.2.2-rc.5.md)。

### 版本概览

`dsh-v0.2.2-rc.5`（官方 GitHub Release `published_at` `2026-11-18 20:51:39 UTC+8` / `2026-11-18T12:51:39Z` UTC；早先 git 合并提交 `9c2670d3bce` 于 `2026-11-18 17:45:47 +0800`）是承接 `dsh-v0.2.2-rc.4`（`3f321d32bfe`，官方发布于 `2026-11-18 01:53:41 UTC+8`）的 **预发布候选版本（Prerelease）**，共 `5` 个提交、改动 `433` 个文件（`+917 / -594` 行：含 PR #8707 的 `53` 个非清单源码/文档/升级指南/测试/快照文件 `+537 / -214` 行、`380` 个仅升级版本号的工作区 `package.json`，以及相对 `rc.4` 净 diff 为 `0` 的重复时钟单测分支合并 PR #8595；严格基于只读 git 标签对象与官方 Release 元数据核验，未做运行时或真实账单验证）。

### 按路由自动分流搜索提供方、内联摘要提取与迁移边界

- **按模型路由 ID 自动选择搜索提供方与上下文透传（`dsh-base`、`dsh-web`、`dsh-tool-web`，PR #8707；官方说明：「DeepSeek 模型使用 DeepSeek 服务端搜索，搜索不按次收费；其他模型默认使用 DeepSeek Search API」）**：
  - 从 `packages/bundle/base/cordis.patch.yml` 移除 `searchProvider: deepseek-search-api`（`fetchProvider: http` 不变），并为 `WebSearchRequest`（`packages/web/web/src/types.ts`）新增可选 `llmProvider?: string`。未显式配置时，`WebRuntime.selectSearchProvider(llmProvider)`（`packages/web/web/src/index.ts`）仅在 `llmProvider` 命中 `DEEPSEEK_MODEL_ROUTES`（`'deepseek-official'`、`'deepseek-account'`）时优先选用 `'deepseek-official'`，其余所有路由（含经 `llm-pi-ai` 自定义路由接入的 DeepSeek 模型）及无模型请求上下文调用均优先选用 `'deepseek-search-api'`，并保持 `searchReady(modelSelection.provider)` 与 `applyWebSearchTool`（`session.requestContext()?.provider`）严格一致。
  - **回退与计费边界**：显式配置 `web.searchProvider` / `$DSH_WEB_SEARCH_PROVIDER` 对所有路由强制生效且零回退；未配置 `Automatic` 时仅在偏好 ID 未注册或本地 `available() === false` 且剩余可用项恰好为 `1` 个时顺延选用（多于 `1` 个抛 `WEB_PROVIDER_AMBIGUOUS`、`0` 个抛 `WEB_PROVIDER_UNAVAILABLE`），执行期遇到 HTTP/鉴权错误**绝不回退**。官方声明仅免除 `deepseek-official` 按次调用费，**不可泛化为搜索免费**（每次查询仍发起按模型 token 计费的 `deepseek-v4-flash` 辅助 Messages 请求，`deepseek-search-api` 仍按次计费；源码不证明远端真实账单）。
- **设置页「自动选择」、8 语种更名与内联 `snippet` 提取（`ui-settings-web-search`、`web-search-deepseek`，PR #8707）**：
  - `WebSearchCard.tsx` 与 `locales.ts` 将搜索下拉框默认项切为 **自动选择**（展示 `searchAutoHint` 与指南链接，隐藏提供方面板），并将全 8 语种 `providerLegacy` 由 `DeepSeek (legacy)` / `DeepSeek（旧版）` 更名为 `DeepSeek server-side search` / `DeepSeek 服务端搜索`；`mapAnthropicResponse()`（`packages/web/web-search-deepseek/src/provider.ts`）优先提取非空 `WebSearchResultItem.snippet`，缺失时回退文本块 `citations[].cited_text`。
- **破坏性变化（`1` 条 `docs/upgrade-guide` 记录）**：`docs/upgrade-guide/v0.2.2-rc.4/web-search-deepseek-model-default/guide.{md,zh.md}` 说明未配置搜索的 DeepSeek 路由会话切换至 `/anthropic/v1/messages`（追加 `web/deepseek-search-llm-request` 事件），且因 `web-search-deepseek` 的端点（`web-search-deepseek.baseURL` → `$DEEPSEEK_SEARCH_BASE_URL` → `https://api.deepseek.com/anthropic/v1`）不跟随聊天路由 `baseURL`，指向自定义网关的部署需同步设置 `web-search-deepseek.baseURL` / `$DEEPSEEK_SEARCH_BASE_URL` 或固定 `searchProvider: deepseek-search-api`，否则搜索将失败。

---

## 前序预发布版：0.2.2-rc.4（2026-11-18，UTC+8）

详细改动见 [dsh/2026-11-18_0.2.2-rc.4.md](dsh/2026-11-18_0.2.2-rc.4.md)。

### 版本概览

`dsh-v0.2.2-rc.4`（官方 GitHub Release `published_at` `2026-11-18 01:53:41 UTC+8` / `2026-11-17T17:53:41Z` UTC；早先 git 合并提交 `3f321d32bfe` 于 `2026-11-17 21:30:09 +0800`）是承接 `dsh-v0.2.2-rc.3`（`38a6a5c965a`，官方发布于 `2026-11-13 15:56:55 UTC+8`）的定向修复 **预发布候选版本（Prerelease）**，共 `8` 个提交、改动 `395` 个文件（`+579 / -429` 行：含 `15` 个非清单源码/文档/测试/快照文件 `+199 / -49` 行与 `380` 个仅升级版本号的工作区 `package.json`；严格基于只读 git 标签对象与官方 Release 元数据核验，未执行动态运行）。

### 流式拒答错误码分类、桌面端 LiveShare 工作进程修复与契约变更

- **DeepSeek SSE `stop_reason: "refusal"` → `CONTENT_REFUSED`（`@deepseek-ai/dsh-llm` 与 `@deepseek-ai/dsh-llm-deepseek`，PR #8584；官方说明：「优化模型请求收到异常消息响应时的表现」）**：
  - 在 `LLM_FAILURE_CODES`（`packages/llm/llm/src/error.ts`）新增不含 `retryChoice: true` 的 `CONTENT_REFUSED: {}`，并在 `translate()`（`packages/llm/llm-deepseek/src/translate.ts`）中捕获 `delta.stop_reason === 'refusal'` 及 `stop_details.explanation`，待 `message_stop` 先 yield 汇总后的计费 `{ type: 'usage', usage }` 再抛 `LlmError(..., 'CONTENT_REFUSED')`，取代原先在 `message_delta` 直接抛 `MALFORMED_RESPONSE` 并丢弃用量的行为。请求序列化层净 diff 为 `0`（不发送 `safety_check` 字段），Web 撤回流式草稿，Session 将其保留于模型历史之外的 `assistant/attempt`（`snapshots/session/deepseek-content-refusal/`）。
- **桌面端 LiveShare `ELECTRON_RUN_AS_NODE` 透传与时钟单测修复（`@deepseek-ai/dsh-experimental-liveshare`，PR #8634 & PR #8638；官方说明：「修复 LiveShare 在桌面端无法创建分享的问题」）**：
  - `TunnelWorker.start()`（`packages/experimental/liveshare/src/host/tunnel-worker.ts`）通过新增 `workerNodeModeEnv(process.env)` 在启动 `process.execPath`（`owner-gateway/cli.js`）时转发 `ELECTRON_RUN_AS_NODE`，消除 Electron 桌面端（`mac` / `win`）子进程作为第二个 GUI 实例被 `acquireDesktopSingleInstance()` 以退出码 `0` 终止的问题，且不影响纯 Node 宿主；`owner-credential-horizon.host.spec.ts` 将已过期的硬编码 `2026-11-14` 时间界限改为基于 `Date.now()` 的相对偏移。
- **破坏性变化（`1` 条 `docs/upgrade-guide` 记录）**：`docs/upgrade-guide/v0.2.2-rc.3/deepseek-refusal-code/guide.{md,zh.md}` 声明 DeepSeek 流式 `stop_reason: "refusal"` 在 LLM 错误终止块与失败 `turn/end` 中的错误码由 `MALFORMED_RESPONSE` 改为 `CONTENT_REFUSED`（无 Session v4 JSONL、`cordis.yml` 或 CLI 破坏性变更）。

---

## 前序预发布版：0.2.2-rc.3（2026-11-13）

详细改动见 [dsh/2026-11-13_0.2.2-rc.3.md](dsh/2026-11-13_0.2.2-rc.3.md)。

### 版本概览

`dsh-v0.2.2-rc.3`（`2026-11-13 13:26:07 +0800`，提交 `38a6a5c965a`）是承接 `dsh-v0.2.2-rc.2`（`2026-11-11 10:32:18 +0800`，提交 `ddac96760b6`）的 **预发布候选版本（Prerelease）**，共 `6` 个提交、改动 `515` 个文件（`+10,988 / -669` 行；含 `135` 个源码/测试/文档/CI 文件与 `380` 个工作区清单）。

### 实验性官网对话导入包与客户端 UI 扩展接缝

- **`@deepseek-ai/dsh-deepseek-chat-import`（`packages/experimental/deepseek-chat-import`，PR #8342）**：
  - 作为默认关闭的可选实验性 bundle（注册于 `OPTIONAL_BUNDLES`、`MORE_BUNDLES`、`EXPERIMENTAL_BUNDLES`，含 `cordis.patch.yml`、`ctx.deepseekChatImport` / `@Remote limits()` 及 8 语种元数据）提供仅限 owner 的上传路由 `POST /api/deepseek-chat-import/archive?workspaceId=…`，支持 `XMLHttpRequest` 上传进度与无 HTTP 服务环境下的 `__DSH_TRANSPORT__.fetch` 传输回退，并以 `application/x-ndjson` 流式推送进度与结果。
  - 基于 `fflate` 在内存中校验并解析 `deepseek_data-*.zip`（`export_format_version: 3`，面向 `2026-11-12` 导出结构；默认上限 `maxSessions = 1000`、`maxUploadBytes = 512 MiB`、`maxEntryBytes = 256 MiB`、`maxTitleBytes = 80`），拦截重复中央目录名与 `ZIP_STORED` 大小失配；通过两遍流式流程完成图片附件预存、按 `current_message_id` 选择分支、首轮注入受保护空 `system/message` 表面头节点 `0`（避免恢复会话触发 `SessionPersistenceCorruptionError`）、`stage_id` 步骤切分、`web_search` / `web_fetch` / Markdown `READ_LINK` / 合成文件卡片映射，并剔除 `CONTENT_FILTER` 撤回轮次。
- **客户端 UI 槽位与图标（`ui-sidebar`、`ui-workspace`、`ui-directory-picker-*`、`ui-primitives`）**：
  - 新增包裹 `.newSessionRow` 的 root 作用域 HOC 槽位 `sidebar.session.action`，发布声明 `workspace.picker.directoryFlow` 子槽的 `workspace.picker` 组件工厂（`-browse` 与 `-native` 目录选择器同步完成三槽位事务注入），并导出 `IconUploadOutlineRegular` / `IconUploadOutlineMedium`。

### 桌面端安装器、会话导出与 CI 修复（无破坏性变化）

- **Windows 重启状态窗工作目录修复（`apps/desktop/installer/restart-status.h`，PR #8385）**：NSIS 更新重启提示窗 `rundll32.exe` 改为以 `GetSystemDirectoryW` 作为 `lpCurrentDirectory` 启动，防止更新替换期间锁定应用安装目录。
- **会话日志 ZIP 导出容错（`@deepseek-ai/dsh-session-log-export`，PR #8342）**：新增 `headOf()` 预读文件首块，将 `ATTACHMENT_NOT_FOUND` 与 `INVALID_ATTACHMENT_REF` 记入 `attachments-missing.txt` 而不中断 `/api/session.export`，并在提前中止时经 `Promise.allSettled` 关闭所有打开的文件流。
- **CI 已校验 Bubblewrap 缓存（`scripts/ci-verified-download.sh`，PR #8383）**：在托管 Linux CI/E2E 任务中缓存经 SHA-256 校验的 `bubblewrap_0.12.0-1_amd64.deb`（`~/.cache/dsh-ci/bubblewrap`）并收紧 `curl` 超时与重试边界。
- **破坏性变化**：无面向用户、持久化会话或配置文件的破坏性变化（`docs/upgrade-guide/` 新增条目为 `0`；仅外部客户端插件类型 `DirectoryFlowSlotName` 扩展 `'workspace.picker.directoryFlow'`、`SidebarRootComponentProps` 扩展 `'sidebar.session.action'`）。
