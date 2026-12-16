# ZCode 版本变更历史

[English](../../../full/zcode/README.md) | 简体中文 · [精简版 (Highlight)](../../zcode/README.md) | **完整详情 (Full Detail)**

覆盖 ZCode 自 `0.1.7`（2025-11-27）至 `4.2.1`（2026-12-15）在 `mac`、`win`、`ubuntu`、`ios`、`android` 五端共 **126** 个统一版本号的演进索引（`3.18.2` 至 `4.1.2` 之间的中间桌面版本含基线 `4.0.0` 与未公开公告的 CDN `4.1.0` 暂未单独收录）。

## 五端覆盖概览

| 平台 | 分发渠道 / 包名 | 收录版本数 | 版本范围 | 最新版本 |
|---|---|---|---|---|
| `mac` | macOS（`z-code` / `ZCode.app` CDN & Homebrew Cask） | 77 | `0.1.7` → `4.2.1` | [4.2.1](2026-12-15_4.2.1.md) |
| `win` | Windows（`ZhipuAI.ZCode` Winget & CDN） | 124 | `0.1.7` → `4.2.1` | [4.2.1](2026-12-15_4.2.1.md) |
| `ubuntu` | Ubuntu / Linux（`ZCode` `.deb` & AppImage CDN / AUR） | 57 | `2.13.0` → `4.2.1` | [4.2.1](2026-12-15_4.2.1.md) |
| `ios` | 独立 ZCode iOS 客户端 | 0 | _暂无独立发布版本_ | — |
| `android` | 独立 ZCode Android 客户端 | 0 | _暂无独立发布版本_ | — |

## 桌面端版本索引（`mac` / `win` / `ubuntu`，最新 → 最早）

| 版本 | 覆盖平台 | 发布日期 | 核心变更摘要 |
|---|---|---|---|
| [4.2.1](2026-12-15_4.2.1.md) | `mac`、`win`、`ubuntu` | 2026-12-15 | 官方 `4.2.0 → 4.2.1` 三端真实双包静态对比（`4.2.0.11320 → 4.2.1.11467`，提交 `f472766a → 87f28184`，Electron `44.7.0` 与 `zcode-builtin.json` 不变；`app.asar` `+129.0` KB、`zcode.cjs` `+91,310` B 三端逐字节一致）：`applyLocalSessionAction` + SQLite `pinned_revision`/`archived_revision` 触发器（含 `cli_deleted`）、36 键 `chat.workflow.quota.*` + 持久化 `quotaResume`（`reduceRunStarted`）、`setWorkflowRunAutoResume`、`canPurchase` 横幅购买门控、Windows NSIS 主安装脚本头部重构（字符串段 `+9,837` B：`dev.zcode.app.*`、`OpenWithProgids`、`file-association-default-restored`、`SHChangeNotify`）、CUA `strategy` 防二次重发 + `StringDecoder("utf8")` + 按键白名单 + `value_commit` 网页回执（`computer-use-client.mjs` `+6,354` B、`mcp/server.js` `+5,721` B、`windows-helper.js` `+1,320` B）、重写偏移 Bash 扫描器（`syntaxDepth`）、`git -C` `sameAsCurrentRepository`（`dev:ino`）、`onDetected → abort`、`classifyModelConnectivityFailure`（+18 键 `zcode.error.modelFailure.*`）、`base_url_host` 遥测净化、`customerNumber`/`normalizeSeatId`/`useApiKeyUserId` 席位绑定、Linux AppImage `buildDesktopChildBaseEnv`（`ARGV0`），以及未明述的 `Bash` `MEMORY.md` 重定向拦截（`memory.index.generated`）、`pendingLastOnlineWrites`、`mapAsrErrorCode` 与 `quota_alert_expose` |
| [4.2.0](2026-12-08_4.2.0.md) | `mac`、`win`、`ubuntu` | 2026-12-08 | 官方 `4.1.2 → 4.2.0` 三端真实双包静态对比（`4.1.2.11125 → 4.2.0.11320`，提交 `1452eca4 → f472766a`，Electron `44.7.0` 不变；`app.asar` `+152.0` KB、`zcode.cjs` `+193,797` B 三端逐字节一致）：`zcode-builtin.json` rev `47 → 53`（`google-interactions` `store: false` + `google-generative-ai` + 4 款 Gemini 4、`MiniMax-M4`、TokenHub `15`/`14` 款）、`createRepetitionLoopDetector`（`deflateSync` `< 0.08` + `>= 5` 次重复调用）与 `detectRepeatedToolResultWarnings`、移除 `applyMemoryFilePermission`、`UndeclaredWorldRun`、`exchangeZaiBusinessToken`、`truncateDescription`、`migrateDesktopDataBaseDir`（`chunk-CT5CTCKE` `+23.1` KB、`PRAGMA integrity_check`/`REINDEX`、`getProjectMemoriesRoot` 修复）、Windows `Uninstall ZCode.exe` NSIS 头部 `+16,592` B（`65001/8` UTF-8 与 `0x400` 重解析点校验）、失败闭环 `[REDACTED]` 日志脱敏（`model-io`）、`codingPlanBoosterPack.*`（`getCodingPlanCredits`）、macOS `Info.plist` 与 Windows NSIS 注册 29 种打开扩展名（Linux `.desktop` 未注册）、Linux `attachLinuxWindowTransformState`、Git 分支对比/冲突/多选展开与 SFTP `sftp-channel-closed`，以及未明述的 `BotStorageCorruptionError` 备份恢复、`GLM-5.3`/`GLM-5.4` `1M → 500K` 上下文与闲时套餐移除 `GLM-5.4`、`x-zcode-anomaly-guard`、`canonicalizeCuaHelperArch` 与 `interrupt_source`/`app_login_result` 遥测 |
| [4.1.2](2026-12-01_4.1.2.md) | `mac`、`win`、`ubuntu` | 2026-12-01 | 官方 `4.0.0 → 4.1.2` 三端真实双包静态对比（`4.0.0.10870 → 4.1.2.11125`，提交 `3bc8a247 → 1452eca4`，Electron `44.7.0` 不变；`app.asar` `+3.62` MB 含 `IntlProvider` `+3.42` MB 五语增量，`zcode.cjs` `+64,461` B 三端逐字节一致）：`resources/chrome-extension/`（v0.1.3、`ChromeExtensionBridgeServer` CDP 1.3）与 `browser-use-plugin` `0.5.3`、`createManagedWorktreeRouter` + 设置「Worktrees」（`+50` 键、`unborn-head`）、`zcode-builtin.json` rev `47`（`GLM-5.4` `1M`/PDF）+ `resolveSubagentDefaultFlashSelection`（`GLM-5.3-Flash`）、`parked` 子智能体、超 10 页 PDF 分页引用、`WorkspaceFileChangeSummary`、`toWellFormedModelRequest`、Windows 独有 `zcode-update-signature.exe`（`WINTRUST`/`CRYPT32`/`KERNEL32`）、`shouldDisableGitFilters`、`zcode-html://` HMAC 与 `BrowserPreviewSourceUrl`，以及未明述的 `uniqCommandIsDangerous`、`0027_session_owner_project_path` + `verifyDeletionOwner`、`chokidar` 热补丁与 `v4/telemetry/turn-failure` |
| [3.18.2](2026-11-13_3.18.2.md) | `mac`、`win`、`ubuntu` | 2026-11-13 | 承接 `3.17.2` 的官方正式版（二进制对比基线为预览版 `3.18.1`）：数据目录迁移 `credential-key-share` 密钥共享 IPC、Linux 主进程接线 `0600` 私有文件密钥回退（`enablePrivateFileKeyFallback`）、Start Plan 材料解耦与 `zai_cn` → `bigmodel` 映射及 Windows 更新器修复 |
| [3.18.1](2026-11-11_3.18.1.md) | `mac`、`win`、`ubuntu` | 2026-11-11 | macOS `tccutil` 麦克风权限重置 IPC 与分阶段引导弹窗、macOS 字体平滑开关、CLI 有界 V8 堆内存快照归档，以及国内网页登录、点选网页元素跳视图与更新旧进程残留修复 |
| [3.18.0](2026-11-10_3.18.0.md) | `mac`、`win`、`ubuntu` | 2026-11-10 | 语音输入、受管 Worktree、MCP 扩展宿主、Design 插件与浏览器点选编辑、12 个多会话控制工具、OS 密钥环、日/韩/俄多语言 |
| [3.17.2](2026-11-02_3.17.2.md) | `mac`、`win`、`ubuntu` | 2026-11-02 | MCP `failureAdvice`（`+21` 个 i18n 键）、`zcode:browser-view-load-url` 本地预览 URL 白名单、`handOffCustomCommandShellBlocks` 脚本审批交接与子任务计划模式提醒、`validateSessionActivationWorkspace` 会话归属校验及多端修复 |
| [3.17.1](2026-10-29_3.17.1.md) | `mac`、`win`、`ubuntu` | 2026-10-29 | Electron `44.7.0` / Chromium `152` 升级、`zcode-site`（`v0.4.2`）、`sharp` 图片标注编辑器、`remoteSync.*` 与远端服务控制协议、`projectManagement.*`、内嵌 `npm 12.2.0` MCP 回退、`CronPauseSelf`、`ProviderBuiltinToolStreamRewriter` 及 `+13` 个供应商模板 |
| [3.16.3](2026-10-23_3.16.3.md) | `mac`、`win`、`ubuntu` | 2026-10-23 | 按会话隔离文档查看状态并共用单文档插件进程、限制插件后台驻留时长、缺失内置组件自动重建，以及修复多会话并发写入异常与远程会话发消息延迟 |
| [3.16.2](2026-10-19_3.16.2.md) | `mac`、`win`、`ubuntu` | 2026-10-19 | 宿主 `assertSupportedGlibc`（`glibc >= 2.28` 预检）、主进程抗锯齿任务栏/双倍率托盘未读圆点合成（`composeTrayBadgeRepresentation`），以及 CLI `withWriteLock` / `readDynamicWorkflowOfferedMode` / `isWorkflowStopFailure` |
| [3.16.1](2026-10-17_3.16.1.md) | `mac`、`win`、`ubuntu` | 2026-10-17 | `source-server` 远程设备机制与 6 张迁移台账表、`ToolSearch`（`--toolsearch-mode` / `DeferredToolCall`）、Office/PDF 侧栏查看面板（`+325` 个文件）、多文件夹 `additionalDirectories`、`xiaomi-mimo-token-plan`（默认规则升至 `1M` 上下文）及 18 项修复 |
| [3.15.3](2026-10-13_3.15.3.md) | `mac`、`win`、`ubuntu` | 2026-10-13 | 主进程自动更新安装准入四态状态机与失败自动重启恢复（`recoverFromFailedUpdateInstall`）、CLI `ClientRequestSigningV4Manager` 懒解析与 `disposed` 守卫，以及新手引导修复 |
| [3.15.2](2026-10-13_3.15.2.md) | `mac`、`win`、`ubuntu` | 2026-10-13 | 宿主业务 OAuth 路径前缀扩充（`/api/biz/` 与 `/api/pay/`）、裸令牌主动 `getCustomerInfo` 失效核验（`confirmBusinessCredentialInvalid`）、`project-token` `Bearer` 请求头修正及双键缓存会话过期校验 |
| [3.15.1](2026-10-10_3.15.1.md) | `mac`、`win`、`ubuntu` | 2026-10-10 | 新增 UI 插件（MCP App）与消息流可视化交互界面、飞书群/话题协作、工作流子代理独立指定模型与参数复跑、自主模式高危命令拦截确认、内置浏览器站点权限管控、Linux 托盘驻留及 Windows 链接启动安全修复 |
| [3.14.5](2026-09-30_3.14.5.md) | `mac`、`win`、`ubuntu` | 2026-09-30 | 修复手动执行配额重置后剩余重置机会数量未保留显示的问题 |
| [3.14.4](2026-09-29_3.14.4.md) | `mac`、`win`、`ubuntu` | 2026-09-29 | 下线免费套餐模型请求时的验证码校验拦截以提升使用体验 |
| [3.14.3](2026-09-22_3.14.3.md) | `mac`、`win`、`ubuntu` | 2026-09-22 | 纯构建身份刷新与正式发布重建（`3.14.2-7756 → 3.14.3-7762`，commit `ab4d5e6b` / GitHub `29628c9a`）：`glm/zcode.cjs` 与 `3.14.2` 逐字节一致、`app.asar` 同尺寸 `326,913,762` B 且零字面量/i18n 变化 |
| [3.14.2](2026-09-21_3.14.2.md) | `mac`、`win`、`ubuntu` | 2026-09-21 | `AmendWorkflow` 就地并发调整（`createWorkflowRunSeatGate` / `run-caps-changed`）、`428` 技能门控上下文瘦身、`bundled-skills` 内置技能包搬迁与 `/workflow` 命令合成，以及大工作流状态截断界域控制 |
| [3.14.1](2026-09-20_3.14.1.md) | `mac`、`win`、`ubuntu` | 2026-09-20 | 补丁修复：解决电脑控制启动失败、折叠计划/输入框丢失草稿与思考内容、未命名服务商丢失身份信息及新手引导重复弹出问题 |
| [3.14.0](2026-09-19_3.14.0.md) | `mac`、`win`、`ubuntu` | 2026-09-19 | 首个同步开源源码基线版本（`zai-org/ZCode`）：新增脚本化多子代理动态工作流（`/workflow`）、办公/编程模式切换、实时快捷键录制、Start Plan 独立使用与 CUA 调用优化 |
| [3.12.3](2026-09-16_3.12.3.md) | `mac`、`win`、`ubuntu` | 2026-09-16 | 计划模式与排队消息交互优化、OpenCode Go 模板与站点映射、数据库初始化与升级优化、Provider 非阻塞读取、流式中断重试、OpenRouter 连接测试优化及 Linux 自动更新修复 |
| [3.12.2](2026-09-16_3.12.2.md) | `mac`、`win`、`ubuntu` | 2026-09-16 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.12.1](2026-09-13_3.12.1.md) | `mac`、`win`、`ubuntu` | 2026-09-13 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.11.2](2026-09-04_3.11.2.md) | `mac`、`win`、`ubuntu` | 2026-09-04 | 上线对话 PDF 与音视频媒体预览、工作区级插件管理、任务间独立浏览器窗口隔离、超长命令输出自动截断防卡顿，以及远程工作区/WSL/SSH 与 Linux 大型工作区监控优化 |
| [3.11.1](2026-09-04_3.11.1.md) | `mac`、`win`、`ubuntu` | 2026-09-04 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.10.2](2026-08-31_3.10.2.md) | `mac`、`win`、`ubuntu` | 2026-08-31 | `3.10` 系列跟进维护构建（`mac-arm64` `235,495,948` B / `linux-arm64` `140,633,020` B；官网更新日志逐字复用 `3.10.1` 条目，无独立增量记录） |
| [3.10.1](2026-08-28_3.10.1.md) | `mac`、`win`、`ubuntu` | 2026-08-28 | 3.10 功能主线首发：思考轨迹全文搜索、MCP 协议版本配置、编辑消息立发、回合执行摘要与耗时、模板引用插件一键安装，以及 MCP OAuth 与 Computer Use 稳定性修复 |
| [3.10.0](2026-08-27_3.10.0.md) | `mac`、`win`、`ubuntu` | 2026-08-27 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.9.2](2026-08-26_3.9.2.md) | `mac`、`win`、`ubuntu` | 2026-08-26 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.9.1](2026-08-23_3.9.1.md) | `mac`、`win`、`ubuntu` | 2026-08-23 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.8.1](2026-08-20_3.8.1.md) | `mac`、`win`、`ubuntu` | 2026-08-20 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.7.7](2026-08-14_3.7.7.md) | `mac`、`win`、`ubuntu` | 2026-08-14 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.7.6](2026-08-10_3.7.6.md) | `mac`、`win`、`ubuntu` | 2026-08-10 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.7.5](2026-08-10_3.7.5.md) | `mac`、`win`、`ubuntu` | 2026-08-10 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.7.3](2026-08-07_3.7.3.md) | `win`、`ubuntu` | 2026-08-07 | `TODO`（`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.6.5](2026-08-03_3.6.5.md) | `mac`、`win`、`ubuntu` | 2026-08-03 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.6.2](2026-07-29_3.6.2.md) | `win` | 2026-07-29 | `TODO`（`win`）— _详细技术差分待补充_ |
| [3.5.3](2026-07-27_3.5.3.md) | `mac`、`win`、`ubuntu` | 2026-07-27 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.5.2](2026-07-26_3.5.2.md) | `mac`、`win`、`ubuntu` | 2026-07-26 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.4.2](2026-07-22_3.4.2.md) | `mac`、`win`、`ubuntu` | 2026-07-22 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.4.0](2026-07-20_3.4.0.md) | `mac` | 2026-07-20 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [3.3.6](2026-07-15_3.3.6.md) | `mac`、`win`、`ubuntu` | 2026-07-15 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.3.5](2026-07-13_3.3.5.md) | `mac`、`win`、`ubuntu` | 2026-07-13 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.3.4](2026-07-10_3.3.4.md) | `mac`、`win`、`ubuntu` | 2026-07-10 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.3.3](2026-07-08_3.3.3.md) | `mac`、`win`、`ubuntu` | 2026-07-08 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.3.2](2026-07-08_3.3.2.md) | `mac`、`win`、`ubuntu` | 2026-07-08 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.3.1](2026-07-08_3.3.1.md) | `mac`、`win` | 2026-07-08 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [3.3.0](2026-07-07_3.3.0.md) | `mac`、`win`、`ubuntu` | 2026-07-07 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.2.5](2026-07-03_3.2.5.md) | `mac`、`win`、`ubuntu` | 2026-07-03 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.2.4](2026-07-03_3.2.4.md) | `win`、`ubuntu` | 2026-07-03 | `TODO`（`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.2.3](2026-07-02_3.2.3.md) | `win`、`ubuntu` | 2026-07-02 | `TODO`（`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.2.2](2026-07-01_3.2.2.md) | `win`、`ubuntu` | 2026-07-01 | `TODO`（`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.2.1](2026-06-30_3.2.1.md) | `win`、`ubuntu` | 2026-06-30 | `TODO`（`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.2.0](2026-06-29_3.2.0.md) | `win`、`ubuntu` | 2026-06-29 | `TODO`（`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.1.8](2026-06-26_3.1.8.md) | `win`、`ubuntu` | 2026-06-26 | `TODO`（`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.1.7](2026-06-26_3.1.7.md) | `win`、`ubuntu` | 2026-06-26 | `TODO`（`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.1.6](2026-06-25_3.1.6.md) | `win` | 2026-06-25 | `TODO`（`win`）— _详细技术差分待补充_ |
| [3.1.5](2026-06-24_3.1.5.md) | `win` | 2026-06-24 | `TODO`（`win`）— _详细技术差分待补充_ |
| [3.1.4](2026-06-23_3.1.4.md) | `win`、`ubuntu` | 2026-06-23 | `TODO`（`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.1.3](2026-06-23_3.1.3.md) | `win` | 2026-06-23 | `TODO`（`win`）— _详细技术差分待补充_ |
| [3.1.2](2026-06-17_3.1.2.md) | `win`、`ubuntu` | 2026-06-17 | `TODO`（`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.1.1](2026-06-16_3.1.1.md) | `win`、`ubuntu` | 2026-06-16 | `TODO`（`win`、`ubuntu`）— _详细技术差分待补充_ |
| [3.1.0](2026-06-15_3.1.0.md) | `win` | 2026-06-15 | `TODO`（`win`）— _详细技术差分待补充_ |
| [3.0.1](2026-06-14_3.0.1.md) | `win` | 2026-06-14 | `TODO`（`win`）— _详细技术差分待补充_ |
| [3.0.0](2026-06-13_3.0.0.md) | `win` | 2026-06-13 | `TODO`（`win`）— _详细技术差分待补充_ |
| [2.13.0](2026-05-29_2.13.0.md) | `win`、`ubuntu` | 2026-05-29 | `TODO`（`win`、`ubuntu`）— _详细技术差分待补充_ |
| [2.12.0](2026-05-28_2.12.0.md) | `win` | 2026-05-28 | `TODO`（`win`）— _详细技术差分待补充_ |
| [2.11.0](2026-05-27_2.11.0.md) | `win` | 2026-05-27 | `TODO`（`win`）— _详细技术差分待补充_ |
| [2.10.0](2026-05-26_2.10.0.md) | `win` | 2026-05-26 | `TODO`（`win`）— _详细技术差分待补充_ |
| [2.9.0](2026-05-25_2.9.0.md) | `win` | 2026-05-25 | `TODO`（`win`）— _详细技术差分待补充_ |
| [2.8.0](2026-05-22_2.8.0.md) | `win` | 2026-05-22 | `TODO`（`win`）— _详细技术差分待补充_ |
| [2.7.0](2026-05-21_2.7.0.md) | `win` | 2026-05-21 | `TODO`（`win`）— _详细技术差分待补充_ |
| [2.6.0](2026-05-20_2.6.0.md) | `win` | 2026-05-20 | `TODO`（`win`）— _详细技术差分待补充_ |
| [2.5.0](2026-05-19_2.5.0.md) | `win` | 2026-05-19 | `TODO`（`win`）— _详细技术差分待补充_ |
| [2.4.1](2026-05-19_2.4.1.md) | `win` | 2026-05-19 | `TODO`（`win`）— _详细技术差分待补充_ |
| [2.4.0](2026-05-18_2.4.0.md) | `win` | 2026-05-18 | `TODO`（`win`）— _详细技术差分待补充_ |
| [2.3.1](2026-05-17_2.3.1.md) | `win` | 2026-05-17 | `TODO`（`win`）— _详细技术差分待补充_ |
| [2.3.0](2026-05-16_2.3.0.md) | `win` | 2026-05-16 | `TODO`（`win`）— _详细技术差分待补充_ |
| [2.2.0](2026-05-14_2.2.0.md) | `win` | 2026-05-14 | `TODO`（`win`）— _详细技术差分待补充_ |
| [2.1.1](2026-05-13_2.1.1.md) | `win` | 2026-05-13 | `TODO`（`win`）— _详细技术差分待补充_ |
| [2.1.0](2026-05-12_2.1.0.md) | `win` | 2026-05-12 | `TODO`（`win`）— _详细技术差分待补充_ |
| [2.0.0](2026-05-11_2.0.0.md) | `win` | 2026-05-11 | `TODO`（`win`）— _详细技术差分待补充_ |
| [1.11.0](2026-05-09_1.11.0.md) | `win` | 2026-05-09 | `TODO`（`win`）— _详细技术差分待补充_ |
| [1.10.0](2026-05-08_1.10.0.md) | `win` | 2026-05-08 | `TODO`（`win`）— _详细技术差分待补充_ |
| [1.9.0](2026-05-07_1.9.0.md) | `win` | 2026-05-07 | `TODO`（`win`）— _详细技术差分待补充_ |
| [1.8.0](2026-05-01_1.8.0.md) | `win` | 2026-05-01 | `TODO`（`win`）— _详细技术差分待补充_ |
| [1.7.0](2026-04-29_1.7.0.md) | `win` | 2026-04-29 | `TODO`（`win`）— _详细技术差分待补充_ |
| [1.6.1](2026-04-28_1.6.1.md) | `win` | 2026-04-28 | `TODO`（`win`）— _详细技术差分待补充_ |
| [1.6.0](2026-04-28_1.6.0.md) | `win` | 2026-04-28 | `TODO`（`win`）— _详细技术差分待补充_ |
| [1.5.0](2026-04-27_1.5.0.md) | `win` | 2026-04-27 | `TODO`（`win`）— _详细技术差分待补充_ |
| [1.4.0](2026-04-25_1.4.0.md) | `win` | 2026-04-25 | `TODO`（`win`）— _详细技术差分待补充_ |
| [1.3.0](2026-04-23_1.3.0.md) | `win` | 2026-04-23 | `TODO`（`win`）— _详细技术差分待补充_ |
| [1.2.1](2026-04-22_1.2.1.md) | `win` | 2026-04-22 | `TODO`（`win`）— _详细技术差分待补充_ |
| [1.2.0](2026-04-22_1.2.0.md) | `win` | 2026-04-22 | `TODO`（`win`）— _详细技术差分待补充_ |
| [1.1.1](2026-04-22_1.1.1.md) | `win` | 2026-04-22 | `TODO`（`win`）— _详细技术差分待补充_ |
| [1.0.0](2026-04-21_1.0.0.md) | `win` | 2026-04-21 | `TODO`（`win`）— _详细技术差分待补充_ |
| [0.28.1](2026-04-16_0.28.1.md) | `mac`、`win` | 2026-04-16 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.28.0](2026-04-15_0.28.0.md) | `mac`、`win` | 2026-04-15 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.27.2](2026-04-13_0.27.2.md) | `mac`、`win` | 2026-04-13 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.27.1](2026-04-10_0.27.1.md) | `mac`、`win` | 2026-04-10 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.25.1](2026-03-31_0.25.1.md) | `mac`、`win` | 2026-03-31 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.25.0](2026-03-27_0.25.0.md) | `mac`、`win` | 2026-03-27 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.24.4](2026-03-26_0.24.4.md) | `mac`、`win` | 2026-03-26 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.24.3](2026-03-25_0.24.3.md) | `mac`、`win` | 2026-03-25 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.24.1](2026-03-23_0.24.1.md) | `mac`、`win` | 2026-03-23 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.24.0](2026-03-20_0.24.0.md) | `mac`、`win` | 2026-03-20 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.23.1](2026-03-18_0.23.1.md) | `mac`、`win` | 2026-03-18 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.22.1](2026-03-14_0.22.1.md) | `mac`、`win` | 2026-03-14 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.21.1](2026-03-10_0.21.1.md) | `mac`、`win` | 2026-03-10 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.21.0](2026-03-06_0.21.0.md) | `mac`、`win` | 2026-03-06 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.20.5](2026-03-03_0.20.5.md) | `mac`、`win` | 2026-03-03 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.20.4](2026-02-13_0.20.4.md) | `mac`、`win` | 2026-02-13 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.20.2](2026-02-12_0.20.2.md) | `mac`、`win` | 2026-02-12 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.20.1](2026-02-11_0.20.1.md) | `mac`、`win` | 2026-02-11 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.15.1](2026-01-26_0.15.1.md) | `mac`、`win` | 2026-01-26 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.14.2](2026-01-16_0.14.2.md) | `mac`、`win` | 2026-01-16 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.13.3](2026-01-12_0.13.3.md) | `mac`、`win` | 2026-01-12 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.12.2](2026-01-04_0.12.2.md) | `mac`、`win` | 2026-01-04 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.12.1](2025-12-31_0.12.1.md) | `mac`、`win` | 2025-12-31 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.11.1](2025-12-29_0.11.1.md) | `mac`、`win` | 2025-12-29 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.10.0](2025-12-29_0.10.0.md) | `mac` | 2025-12-29 | `TODO`（`mac`）— _详细技术差分待补充_ |
| [0.9.1](2025-12-25_0.9.1.md) | `mac`、`win` | 2025-12-25 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.8.0](2025-12-23_0.8.0.md) | `mac`、`win` | 2025-12-23 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.2.0](2025-12-01_0.2.0.md) | `mac`、`win` | 2025-12-01 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.1.8](2025-11-28_0.1.8.md) | `mac`、`win` | 2025-11-28 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
| [0.1.7](2025-11-27_0.1.7.md) | `mac`、`win` | 2025-11-27 | `TODO`（`mac`、`win`）— _详细技术差分待补充_ |
