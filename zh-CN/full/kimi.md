# Kimi 最新版本改动

[English](../../full/kimi.md) | 简体中文 · [精简版 (Highlight)](../kimi.md) | **完整详情 (Full Detail)**

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 190 个历史版本索引（桌面端 `mac`/`win` 最新 `3.2.33`、Android 最新 `3.2.1`、iOS 最新 `3.1.8`，独立 Linux 端暂未发布；`3.2.25` 至 `3.2.29` 之间的中间桌面版本、`3.2.32` 及 Android `3.1.9`/`3.2.0` 尚未全部入录——桌面端 `3.2.33` 折叠覆盖 `3.2.31 → 3.2.33`，Android `3.2.1` 严格对比 `3.2.0 → 3.2.1`）见 [kimi/README.md](kimi/README.md)。

## 最新桌面端深度解析版本：3.2.33（2026-12-10，`mac`、`win`）

详细改动见 [kimi/2026-12-10_3.2.33.md](kimi/2026-12-10_3.2.33.md)。基于官方带版本直链的 macOS `arm64`（`com.moonshot.kimichat`，`3.2.31.39 → 3.2.33.46`）与 Windows `x64`（PE `FileVersion` `3.2.31.42 → 3.2.33.50`）双包进行的 **`3.2.31`（2026-12-04）→ `3.2.33`（2026-12-10）** 静态差分，折叠覆盖 CDN 存在的中间版本 `3.2.32`（`2026-12-09`，仅 HEAD 探测未下载；跨端 Sentry 构建指纹 `3.2.31+9670f8df8d → 3.2.33+a2e66150e7`；macOS Intel 未取样；官方无 Linux 包，记为「无」；iOS/Android 不在范围；未运行目标二进制）：

- **官方未提及的技能录制（Record-to-Skill）、组织级指令与 `Kimi Computer Use.app` 更名**：`out/build-manifest.json` 新增 `recordToSkillEntry: true`（同时从 `flavor.features` 移除 `enterpriseIpAllowlist`/`enterpriseWorkspace`），新增 `19` 个 `recording.*` `zh-CN` 键、`5` 条 IPC 通道（`recording-start`、`recording-control`、`recording-permission-get`、`recording-permission-settings`、`read-skill-file`）、代码级 `platform === "darwin" && parseInt(osMajorVersion) >= 14` 门槛、`rr-events`/`rr-capability` 内置工具引用、`18` 条技能文件路径/大小/深度/导出安全闸与 `SkillPreviewModal` 更新。同步新增企业 `<organizationInstructions>` 优先级提示、Work 自供工具文案、`LEGACY_APP_NAME="KimiCU.app" → NEW_APP_NAME="Kimi Computer Use.app"`（含 ZIP SHA-256/`codesign`/Team ID 校验）、`externalLinkConfirm.*` 外链未加密警示（`4` 键）与文件原子替换权限守卫；全量下线 `44` 个 `preview.modelComponents.*` CAD 分件 UI 键（保留 `occt` 引擎）与 `26` 个 `appsHome.*` 键（键值型 `zh-CN` `+41 / −88 / ~0`）。
- **官方 `3.2.33` / `3.2.32` 条目分层对照**：串级坐实（双端解码全文 `0 ↔ N` 镜像计数）——`3.2.33` DOCX 在线编辑/自动保存/修订处理/历史版本恢复（新增 `16` 个 `preview.*` 键覆盖 4 类保存失败分支、只读降级、逐条修订写回、未落盘守卫与 `historyRestoreReadOnly`；移除 `5` 个旧修订视图键与 `xlsxStreamingReadonlyBanner`；主进程 ObjC `readApplication` 改为 `argv[1] === 'editors'`；`file-history-client` 更新）。模块级对应——HTML 切回源码视图（`HtmlNode`/`HtmlConfiguration`/`html`，无新键）、长会话分页（`historyLoading`/`historyLoadFailed`、`MessageList`/`SessionsView`）与工作台工具栏（`WorkbenchFileSurface`/`WorkbenchPanel` + `24` 类 × `6` 尺寸文件图标家族［新增 `150` 张 SVG］）。未静态锁定——`3.2.32` 历史会话发送失败（`send failed` `14 → 13`，无新增诊断串）。
- **内核、网关、IPC、归档与签名核验边界**：`daimon` 升至 `1.0.19 → 1.0.22`（`kernelCommit` `b48cd2aed → ed8d874bb`，`kernel-bundle.mjs` `+3,809` B；macOS `cpython-3.12.16+20261208`、bundle 树 `2,350 → 2,410`；Windows `daimon-core.tar.gz` `+91.6` KB、`daimon-python.tar.gz` `+41.0` KB）；`gateway.asar` 双端同步增长 `+1.8` MB（`+1,825,808` / `+1,828,121` B）；`restic` `0.19.1` 连续第二版双端重建；Electron `43.7.7` / Chromium `150.0.7871.250` 不变；IPC 通道字面量 `841 → 842`（`+6 / −5`，双端同表）；`app.asar` 原始计数一致（`924` 删 / `1,070` 增 / `37` 改；归一化 `816`/`819` 模块）；`package.json` 仅更新 `@doc-k/embed-sdk`（`0.12.0 → 0.13.0`）并将 `@kimi-ascii/runtime` 改为 vendored `.tgz`（`file:vendor/kimi-ascii-runtime-0.1.0.tgz`）。签名边界：macOS 主二进制 Team ID `2J9472RW75`，CodeDirectory SHA-256 页哈希重算 `3/3` 吻合（未做 Apple 根信任与公证核验）；Windows 双包指向同一 Sectigo EV 链（北京月之暗面科技有限公司）并带 RFC3161 会签 OID（`1.3.6.1.4.1.311.3.3.1`），未重算 Authenticode PE 摘要。

---

## 最新 Android 端深度解析版本：3.2.1（2026-12-04，`android`）

详细改动见 [kimi/2026-12-04_android-3.2.1.md](kimi/2026-12-04_android-3.2.1.md)。基于已归档 **APKPure 第三方镜像** Play 分包 XAPK 进行的相邻版本 **`3.2.0`（`versionCode` `390`，`2026-11-26_23:47:14`，VCS `42884114…`）→ `3.2.1`（`versionCode` `393`，`2026-12-04_15:07:23`，VCS `027b7412421b04b908064afbddea940f97f0be91`，Google Play 发布时间北京时间 `2026-12-04 15:36:09`，美区页显 `"Updated on: Dec 3, 2026"`，无官方更新说明；XAPK `82,009,530` B，SHA-256 `20bf6dd1…`，base `44,261,255` B［`+804,318` B］，`minSdk 26` / `targetSdk 36`；两版全部 6 个内层 APK 携带一致的 v2 Play `12d315df…` + v3 Moonshot `ffe237c0…` 证书；未做 `apksigner`/Play 摘要全检，`x86_64` 缺席，不含桌面/iOS，未运行 APK）** 静态差分：

- **任务推荐闭环与定时任务执行模型**：新增 `TriggerService` 3 个 RPC（`GetTaskRecommendation`、`ListTaskRecommendations`、`MarkTaskRecommendationsRead`）、`12` 类 `TASK_RECOMMENDATION_TYPE_*` 枚举、生命周期/来源枚举、会话内 `AcceptedRecommendationBlock` / `AutomationExecutionBlock` proto 与 `PageRecommendationSettings` 路由；定时任务扩出 `EXECUTION_MODE_{STRAIGHT,SUBAGENT}`、`SESSION_MODE_{KEEP_SESSION,NEW_SESSION}`、`notifyOnCompletion`、`EVERY_THREE_DAYS` 及每分钟/每小时复数文案，以及 `{{plugin:([0-9]+)}}` 模板正则（与 DEX 提交串 `d67e4aec10 fix(widget)` 互证）。
- **小组件增强、未成年人休息提醒与“办公”任务栏实验**：新增唯一清单增量 `com.moonshot.kimichat.widget.DesktopWidgetEntry`（`activity-alias`，`85 → 86`）、`loadWidgetPlugin(…PluginService…)`、`/academy/widget-setup-android?embed=1`、`8` 条推荐建议语（`widget_recommend_1..8`）与翻新布局/图标/预览图；新增 `youthmode.UsageSnapshot` + `MinorModeUsageInputRecord`（`TOUCH`/`MOUSE_BUTTON`/`MOUSE_WHEEL`/`KEYBOARD`/`IME`）及“休息一下吧”中英文提示；新增 `TaskbarEntryOptimizationConfig` / `TASKBAR_TYPE_{OFFICE,RECORDING}`（“办公”入口）与 `FileMemoryService/DeleteMemoryFile`，同步新增内部测试代理端点 `dm6753-kimiapi.agent.kimi.team` 与 `dm6066-kimiapi.agent.kimi.team`。
- **账号/授权/Folio/Forge 增量与零原生改动**：新增 `SecurityService/BindThirdAccount`、`SharedLoginLandingFlow$startWechatLogin`、`"oneclick"` 登录弹窗布局、`6` 条账号迁移错误码、`PAYMENT_CHANNEL_ANTOM`、`LimitDecision`、Google Play Licensing 校验串（`startLicenseActivity`、`ITGSA`）、`FolioCommentEvent`、`13` 条 `REASON_FORGE_*` 错误码、`PUSH_PROVIDER_MTPUSH`、`AndroidVideoPostProcess` 与 `ReasoningEffortChange`，并移除 `VaultService/ResetDreamVault`（`memory.autoDream` / `ToggleDream`）。`4` 个 DEX 全部重编译（未压缩净增 `+406,304` B，`classes4.dex` `+477,528` B；DEX 去重串 `118,407 → 119,134`，`+1,538 / −811`），Compose `.cvr` `+20 / −0` 键（`2,745 → 2,765`），`35` 项权限不变，`arm64-v8a` 全部 `24` 条 `.so` 原生库逐字节一致。

---

## 前序桌面端深度解析版本：3.2.31（2026-12-04，`mac`、`win`）

详细改动见 [kimi/2026-12-04_3.2.31.md](kimi/2026-12-04_3.2.31.md)。基于官方带版本直链的 macOS `arm64`（`com.moonshot.kimichat`，`3.2.30.36 → 3.2.31.39`）与 Windows `x64`（PE `FileVersion` `3.2.30.39 → 3.2.31.42`）双包进行的相邻版本 **`3.2.30`（2026-11-30）→ `3.2.31`（2026-12-04）** 静态差分（跨端 Sentry 构建指纹 `3.2.30+d24e90d2ad → 3.2.31+9670f8df8d`；macOS Intel 未取样；官方无 Linux 包，记为「无」；iOS/Android 不在范围；未运行目标二进制）：

- **官方未提及的 `daimon` `1.0.17 → 1.0.19` 实质升级、配额加油包与 `−7.6` MB WASM 去重**：内嵌 `daimon` 升至 `1.0.19`（`kernelCommit` `8faa0e168 → b48cd2aed`，`kernel-bundle.mjs` `+984,433` B，`sensitive` `74 → 77`、`permission mode` `15 → 18`；Windows `daimon-core.tar.gz` `+1.69` MB、`daimon-python.tar.gz` `+12` KB，`git`/`uv` 未变）。新增配额加油包（`subscriptionOpenBooster` `0 → 8`、通道 `kimi-agent:enable-booster`、`quota.enableBooster*`）、动态步数上限（`kimi-agent:step-limit-changed`、`stepLimitAbEligible`）、BYOK 断连横幅及全量解码 `zh-CN`（主分块 `+12 / −2 / ~2` + 副分块 `~3`），并下线 `TurnUsageCard` / `use-work-turn-usage`。双端移除 `app.asar` 内冗余 `out/renderer/occt/occt-import-js.wasm`（`−7,604,031` B，未打包正本不变；`kimi_3.2.31.dmg` `−2,585,324` B、`kimi_3.2.31.exe` `+402,208` B）并同版本重建 `restic` `0.19.1`。
- **官方 `3.2.31` 条目分层对照**：串级坐实（双端解码全文 `0 ↔ N` 镜像计数）——插件状态变化重载会话旧机制移除（`kimiPlugin.reloadActiveSessions` `3 → 0`、`session reload …` `4 → 0`、`plugin-local-loader` 更新）与手动改名标题同步（`onConversationTitlesChanged` `0 → 5`、`onApprovedConversationTitle` `0 → 3/4`）。模块级/串级对应——Office 预览管线（`preview-admission` 变更 + 新守卫串、macOS 默认 DOCX 编辑器探测 `declaresDocxEditor` `0 → 4`、`preview.largeTextTailWindow` 末尾 `20 MiB` 预览窗口、新增 `workbench-export-bytes`/`workbench-flush-editors-ack` 通道及唯一依赖变更 `@doc-k/embed-sdk` `0.6.1 → 0.12.0`，但 SheetJS `0.20.3` `500,063` B 本体未变）与 OAuth 回传取消重构（`oauth cancel all reason=` `1 → 2`、`Marketplace OAuth interaction` `0 → 4`、`Desktop could not deliver the marketplace OAuth result: ` `0 → 2`，另 `configureWebAuthn failed` `1 → 2`）。DOCX/XLSX 渲染兼容性修复行与 OAuth 任务级取消行为受渲染层混淆限制未锁定。
- **IPC、归档、模块与签名核验边界**：IPC 通道 `472 → 476`（`+4 / −0`，`180` 处次数漂移）；Electron `43.7.7` / Chromium `150.0.7871.250` 不变；`app.asar` 原始计数双端一致（`920` 删 / `924` 增 / `37` 相同修改路径；归一化 `814`/`815` 模块仅差 preload 哈希、`5` 个 scoped-CSS 哈希与 `3` 个拆分分块）；`gateway.asar` 双端同增 `+120,344` / `+120,352` B；`runtime/npm.asar` 逐字节未变；主进程新增 `network-probe-result`、`notebook-active-protocol`、`pptx-diff-core`、`scientific-report-references`、`zip-central-directory` 与 `zip-size-guard`。签名边界：macOS 主二进制 Team ID `2J9472RW75`，CodeDirectory SHA-256 页哈希重算 `3/3` 吻合（未做 Apple 根信任与公证核验）；Windows 双包指向同一 Sectigo EV 链（北京月之暗面科技有限公司）并带 RFC3161 会签 OID（`1.3.6.1.4.1.311.3.3.1`），未重算 Authenticode PE 摘要。

---

## 更早深度解析桌面版本：3.2.30（2026-11-30，`mac`、`win`）

详细改动见 [kimi/2026-11-30_3.2.30.md](kimi/2026-11-30_3.2.30.md)。基于官方带版本直链的 macOS `arm64`（`com.moonshot.kimichat`，`3.2.29.35 → 3.2.30.36`）与 Windows `x64`（PE `FileVersion` `3.2.29.38 → 3.2.30.39`）双包进行的相邻版本 **`3.2.29`（2026-11-26）→ `3.2.30`（2026-11-30）** 静态差分（跨端 Sentry 构建指纹 `3.2.29+9f88ce6cda → 3.2.30+d24e90d2ad`；macOS Intel 未取样；官方无 Linux 包，记为「无」；iOS/Android 不在范围；未运行目标二进制）：

- **官方未提及的 macOS 包瘦身与全局搜索历史管理 UI**：macOS `arm64` 移除整个 `Resources/resources/runtime/tool-node/`（含 `121,833,600` B `bin/node` + `LICENSE`），使 `kimi_3.2.30.dmg` 净减 `−38,503,935` B（`437,268,271 → 398,764,336` B；Windows 本无该目录，仅增 `+123,872` B），同时改造 `runtime/node` shim（`+62` B）清理 `KIMI_DESKTOP_TOOL_NODE_OPTIONS` 与 `NODE_OPTIONS` 以回退宿主 Node。解码 `zh-CN` 语言包（叶 key `2,862 → 2,867`：`+6 / −1 / ~9`）新增 `globalSearch.{editHistory,finishEditHistory,deleteAllHistory,markAllRead}` 与 `sidebar.{collapseAllProjects,expandAllProjects}`、移除 `globalSearch.clearHistory`、改写 `9` 处搜索文案，并新增 `search-empty.svg`、`search-failed-dark.svg`、`search-failed-light.svg`。
- **官方 `3.2.30` 条目分层对照**：已坐实（以解码全文 `0 → N` 计数为准）——禁止敏感目录设为项目目录（`protected_workspace_directory` macOS `0 → 4` / Windows `0 → 3` + `protectedRoots` `2 → 3` + `NewProjectDialog`，拦截主目录/系统目录/凭据目录/应用数据目录，与 `unsafe_project_directory` 构成两级守卫）。模块级对应——任务列表与会话导航（`SessionsView`、`TaskCenterPage`、`CanvasTaskSidebar` 等 + 侧栏折叠/展开全部项目键；性能无法静态归因）、PPT 交付与写回权限（`pptx-diff-*`、`pptx-image`、`pptx-renderer.es`、`pptx-slide-render`、`WorkbenchPanel` + 新增 `0 → 1` 父目录同名 pptx 工作区边界守卫串）及远程控制权限（`RemoteControl*`、`ApprovalPrompt`、`permission-flow`）。未锁定——Windows 安装包误用记事本打开（`$PLUGINSDIR` NSIS 载荷逐字节一致、Windows 打开方式 PowerShell 字面量一致、`UpgradePackageDownloader` 结构一致）。
- **运行时、归档、内核与签名核验边界**：IPC 通道与 `package.json` 依赖均零增删；Electron `43.7.7` / Chromium `150.0.7871.250` 不变；`daimon` `1.0.15 → 1.0.17`（`kernelCommit` `058e4dc16 → 8faa0e168`，`kernel-bundle.mjs` `+24,928` B；Windows 仅 `daimon-core.tar.gz` 更新、`644 → 652` 文件，`git`/`python`/`uv` 未变）；`gateway.asar` 双端同增 `+108,550` B；`app.asar` 增删改计数一致（`899` 删 / `901` 增 / `37` 相同修改路径；归一化模块集 `650` 个仅差 `5` 个 scoped-CSS 哈希）；`runtime/npm.asar` 逐字节未变。签名边界：macOS 主二进制 Team ID `2J9472RW75`，CodeDirectory SHA-256 页哈希重算 `3/3` 吻合（未做 Apple 根信任与公证核验）；Windows 双包指向同一 Sectigo EV 链（北京月之暗面科技有限公司）并带 RFC3161 会签 OID（`1.3.6.1.4.1.311.3.3.1`），未重算 Authenticode PE 摘要。

---

## 更早深度解析桌面版本：3.2.29（2026-11-26，`mac`、`win`）

详细改动见 [kimi/2026-11-26_3.2.29.md](kimi/2026-11-26_3.2.29.md)。基于官方带版本直链的 macOS `arm64`（`com.moonshot.kimichat`，`3.2.28.27 → 3.2.29.35`）与 Windows `x64`（PE `FileVersion` `3.2.28.33 → 3.2.29.38`）双包进行的 **`3.2.28`（2026-11-18）→ `3.2.29`（2026-11-26）** 静态差分（跨端 Sentry 构建指纹 `3.2.28+e69611da7c → 3.2.29+9f88ce6cda`；`3.2.25` 之后的中间桌面版本尚未全部入仓——仓内无 `3.2.28` 条目，`3.2.26`/`3.2.27` 仍为 `win` 端 `TODO` 占位——因此 `3.2.25` **并非**本对对比基线；macOS Intel 未取样；官方无 Linux 包，记为「无」；iOS/Android 不在范围；未运行目标二进制）：

- **官方未提及的本地文件版本历史子系统（基于 `restic`）**：新增 `0 → 13` 个独立 `kimi-agent:file-history-*` IPC 通道（`list`、`read-version`、`image`、`image-cancel`、`diff`、`summary`、`restore`、`status`、`changed`、`attach`、`edit-sessions-ack`、`edit-sessions-freeze`、`edit-sessions-unfreeze`），随包内置 `restic` `0.19.1`（`darwin-arm64/restic` `29,603,376` B / `win32-x64/restic.exe` `31,670,288` B）与 `restic-bsd-2-clause.txt`，`out/main/chunks/` 新增 `18` 个模块前缀（`file-history-client`、`version-diff`、`version-summary`、`restic-resolver`、`repository-key-store`、`maintenance-scheduler`、`process-supervisor`、`lease`、`ab-gate` 等），`out/build-manifest.json` 新增 `flavor.features.fileHistory: true`，解码主进程新增 `file_history_restic`、`ResticCommandError`、`fileHistoryAbEligible`、`isFileHistoryRuntimeEnabled`；`zh-CN` 新增 `113` 个 key 中除 `2` 条全局搜索文案外，其余 `111` 条均为文件/版本历史及版本比对相关。含 A/B 开关标记，不代表对所有用户立即可见。
- **官方 `3.2.29` 条目分层对照**：已坐实——Markdown 预览大纲导航（`obsidianToc` 在 `3.2.28` 为 `0` 次、`3.2.29` 见于双端 `WorkbenchPanel` 与 `en-US`/`zh-CN` 语言包）与全局搜索 UI/交互（新增 `showMoreMatches`、`searchOlderConversations` 及双端 `GlobalSearchModal` JS 更新 + 新增 CSS）。仅模块级（未逐行验证）——工作台文件树展开收起（新增 `WorkbenchFileSurface`）、远程控制权限同步与全自动误弹审批（`preload-permission-flow.mjs`、`permission-flow*`、`RemoteControl*`、`ApprovalPrompt`）、听写误回填（`MessageList`、`ConversationView`）及市场插件授权过期（新增 `use-plugin-install-flow` 及插件页更新）。仅来自官方日志、未独立锁定包内落点——移动端键盘遮挡插件/技能列表、资料刷新侧栏跳动与图片预览缩放错目标（不将 `pinch-zoom` preload 移除作为缩放修复行级证据）。
- **运行时、归档、依赖与签名核验边界**：Electron `43.7.7` / Chromium `150.0.7871.250` 不变；`daimon` 升至 `1.0.15`（`1.0.14 → 1.0.15`）；双端 `app.asar` 增删改计数均为 `+915 / −885 / 44` 且 `44` 个修改路径完全相同（去哈希增删路径集合未独立复现同构结论）；`gateway.asar` 双端各增约 `+6.4` MB；`runtime/npm.asar` 双端逐字节未变；`package.json` 升级 `pnpm` `9.15.0 → 12.21.0`、`@doc-k/embed-sdk` `0.5.0 → 0.6.1`，新增 `geographiclib-mgrs` `1.0.7`，并移除原 `pnpm` overrides/patches 配置段。签名边界：macOS 主二进制 Team ID `2J9472RW75`、`com.moonshot.kimichat`、`Developer ID Application`（分析报告记录 CodeDirectory `3/3` 页哈希吻合，本次核验未重算页哈希，未完成 Apple 根信任与公证验证）；Windows 双包由同一 Sectigo EV 主体（叶证书组织为北京月之暗面科技有限公司）签名并带 RFC3161 时间戳，**未重算 Authenticode PE 摘要**，亦未验证 Sectigo 根信任与时间戳有效性。

---

## 更早深度解析桌面版本：3.2.25（2026-11-05，macOS）

详细改动见 [kimi/2026-11-05_3.2.25.md](kimi/2026-11-05_3.2.25.md)。

### 版本概览

Kimi Desktop `3.2.25` 在 Electron `43.7.7` 宿主内整合了五大核心技术子系统：（1）内嵌智能体内核 `daimon-bundle` `v1.0.6`（封装 `kimi-code` `v0.5.1` 并自带独立 Node.js `24.15.0`、CPython `3.12` 与 `uv` 工具链）；（2）覆盖云端网关、本地子进程/HTTP、OAuth 2.1 PKCE、Chromium 150 原生 `WebMCP` CDP 域以及桌面操控 `kimi-cu` 的五路 MCP 集成架构；（3）7 个基于 Rust `napi-rs` + Swift 的 macOS 原生 `.node` 扩展；（4）体积 196 MB 的 `gateway.asar`（基于 OpenClaw 的 Desktop Claw 消息网关与 `kimiim-cli`）；以及（5）用于 LaTeX 编译、生物信息序列处理与 3D CAD 解析的沙箱 WASM 引擎。

### 内嵌智能体内核与独立运行时工具链

- **`daimon-bundle`（`v1.0.6`）与 `kimi-code`（`v0.5.1`）**
  - 随包分发 `resources/daimon-bundle/`（核心入口 `kernel-bundle.mjs`），并内置隔离的 Node.js `24.15.0`、Python `3.12` 与 `uv` 环境，使本地 Shell 执行、Python 数据分析与代码修改无需依赖宿主机全局环境。
  - 提供完整本地工作区原语（`Shell`/`Bash`、文件读写与补丁编辑、Glob/Ripgrep 检索、任务清单管理、子代理派发与网页抓取），通过本地 IPC 与 Electron 主进程协同。
- **随包原生辅助工具**
  - `kimiim-cli`：负责多渠道 IM 机器人绑定与网关生命周期管理的命令行桥接工具。
  - `kimi-slides`：本地演示文稿生成、渲染与导出组件。
  - `kimi-webbridge`（状态目录 `~/.kimi-webbridge`）：本地浏览器与工作区通信桥接守护进程。
- **Desktop Claw 消息网关（`gateway.asar`）**
  - 内置独立的 `196 MB` `gateway.asar`（基于 OpenClaw 定制的 Desktop Claw），负责将外部 IM 渠道会话及移动端远程控制指令路由至本机智能体工作区。

### 五路 MCP 集成架构

- **路径 1 — 云端网关 MCP（`agent-gw.kimi.com`）**：通过带鉴权的 HTTPS/SSE 通道接入 Moonshot 云端托管连接器与远程工具。
- **路径 2 — 本地与远程自定义 MCP Server（`stdio` / `SSE` / `StreamableHTTP`）**：基于 `@modelcontextprotocol/sdk` 在主进程管理用户配置的 MCP 服务，完整支持 `initialize`、`tools/list`、`tools/call`、`resources/*`、`prompts/*` 及 `elicitation/create` 交互式审批弹窗。
- **路径 3 — `MCPOAuthService` 授权服务**：实现 OAuth 2.1 + PKCE 自动元数据发现（`.well-known/oauth-authorization-server` 与 `.well-known/oauth-protected-resource`）、本地回环/自定义协议回调捕获、安全令牌存储与自动续期。
- **路径 4 — Chromium 150 `WebMCP` CDP 域桥接**：通过 Chrome DevTools Protocol 挂载内置浏览器 `WebContents` 并启用 Chromium 150 新增的 `WebMCP` 域，自动发现网页暴露的结构化工具并注入当前对话上下文。
- **路径 5 — `kimi-cu` 桌面操控 MCP**：将底层截图、端侧 OCR 与键鼠事件封装为 `screenshot`、`click`、`double_click`、`move`、`drag`、`scroll`、`type`、`key`、`wait` 等 Computer Use 工具供模型调用。

### macOS 原生 NAPI 模块与沙箱 WASM 引擎

- **7 个原生 `.node` 模块（Rust `napi-rs` + Swift/Objective-C 系统框架）**：
  - `kimi-darwin.node`：macOS 窗口控制、辅助功能/屏幕录制 TCC 权限检测以及系统外观与电源状态钩子。
  - `kimi-screen-capture.node`：基于 ScreenCaptureKit / CGWindowList 的高性能屏幕与窗口采集。
  - `kimi-ocr.node`：调用 Apple Vision 框架（`VNRecognizeTextRequest`）实现端侧离线文字识别。
  - `kimi-scroll-input.node` 与 `kimi-global-input.node`：合成 CGEvent 平滑滚动、指针轨迹、键盘输入及全局快捷键监听。
  - `kimi-file-manager-selection.node`：读取当前 Finder 激活窗口路径与选中文件列表，实现「直接针对访达选中文件提问」。
  - `kimi-keyboard-environment.node`：检测当前输入法（IME）与键盘布局状态，避免中文输入法激活时合成按键串码。
- **领域专用沙箱 WASM 模块**：
  - `tectonic.wasm`：端侧沙箱化 TeX/LaTeX 排版编译引擎，直接在本地将 `.tex` 编译为 PDF。
  - `samtools.wasm`：端侧生物信息学 BAM/SAM/CRAM 序列比对分析模块。
  - `occt-import-js.wasm`：OpenCASCADE WebAssembly 几何内核，支持在客户端直接解析并三维预览 STEP/IGES/BREP 工业 CAD 模型。

---

## 更早 Android 端深度解析版本：3.1.5（2026-10-23）

详细改动见 [kimi/2026-10-23_android-3.1.5.md](kimi/2026-10-23_android-3.1.5.md)。

### 版本概览

Kimi Android `3.1.5`（`versionCode 382`）在移动端完整落地了面向桌面工作区的远程控制客户端协议栈、基于 ConnectRPC 的 `/apiv2/kimi.gateway.*` 多渠道认证矩阵、面向 Kimi Claw 的跨应用授权入口（`AuthActivity3`），以及结合设备风控签名的双令牌续期机制。

### 远程控制（Remote Control）协议与实时媒体链路

- **远控指令与状态协议（`i00.*` 包族）**：
  - 实现结构化 JSON 远控消息通道，围绕 6 类核心动作驱动远端桌面工作区：`pick`（远端文件/目标点选）、`read`（读取远端文件与工作区状态）、`upload`（将手机相册/文件上传至桌面会话）、`preview`（预览远端产物）、`release`（释放远控控制权）与 `status`（主机在线与运行状态同步）。
  - 新增 `RcReadOnlyImageActivity` 只读图像预览 Activity，专用于在手机端安全查看远端桌面截图与生成图表。
- **TRTC 实时音视频管线**：
  - 集成腾讯云实时音视频（`TRTC`）原生 SDK，承载实时语音通话及远控场景下的低延迟媒体流传输。

### 认证矩阵与会话安全续期

- **ConnectRPC 网关登录矩阵（`/apiv2/kimi.gateway.*`）**：
  - 统一通过 `/apiv2/kimi.gateway.*` ConnectRPC 服务承载短信验证码登录、运营商本机号码一键登录、微信 OpenSDK 授权登录与邮箱登录。
  - 提供 `AuthActivity3` 外部拉起授权页，专门处理 **Kimi Claw** 跨应用绑定与第三方伴生工具的 OAuth 授权确认。
- **`AccountSessionManager`、MMKV 存储与风控令牌刷新**：
  - 由 `AccountSessionManager` 将登录凭据与用户缓存持久化至 MMKV 实例 `kimi_cache_user_info`。
  - 通过 `POST /api/account.gateway.v1.AuthService/RefreshToken` 执行前置续期与 401 拦截重放，请求头强制携带设备风控载荷 `X-Msh-Shield-Data` 及 `X-Msh-Device-Id`、`X-Msh-Platform`、`X-Msh-Version`。
