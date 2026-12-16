# ZCode Desktop 最新版本改动

[English](../../full/zcode.md) | 简体中文 · [精简版 (Highlight)](../zcode.md) | **完整详情 (Full Detail)**

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 126 个历史版本索引（`0.1.7` → `4.2.1`，覆盖桌面三端 `mac` / `win` / `ubuntu`；`3.18.2` 至 `4.1.2` 之间的中间版本含基线 `4.0.0` 及 CDN 未公开公告的 `4.1.0` 暂未单独收录；独立 `ios` / `android` 端暂未发布）见 [zcode/README.md](zcode/README.md)。

## 4.2.1（2026-12-15）

官方正式版（发布于 `2026-12-15`，静态逆向严格对比 **`4.2.0 → 4.2.1`** 覆盖 Windows `x64` `.exe`［含 NSIS 主安装脚本头部］、macOS `arm64` `.dmg`/`.zip` 与 Linux `x64` `.AppImage`/`.deb`；构建号 `4.2.0.11320 → 4.2.1.11467`，上游提交 `f472766a → 87f28184`，Electron `44.7.0` 与 `zcode-builtin.json` 不变；更新通道 `channel=1/2/3` 全部返回 `4.2.1`，同期 GitHub Releases 仍停在 `v4.0.0`）。详细改动见 [zcode/2026-12-15_4.2.1.md](zcode/2026-12-15_4.2.1.md)。

- **三端一致应用增量（`app.asar` `+129.0` KB、`zcode.cjs` `+91,310` B）**
  - 三端 `app.asar` JS/资源增删改集合完全一致（`real_add=550 / real_rem=549 / pure_rename=2,107 / JS modified=25`），`zcode.cjs`（`+91,310` B）三端及容器间逐字节相同，三端安装树均为 `added=0 / removed=0` 且共享 8 件内容变化文件（含 CUA 客户端/服务端/文档与重建的 `sshcrypto.node`），内置模型配置 `zcode-builtin.json` 与 Electron 运行时均未变化。
- **会话操作撤销/重做与工作流额度暂停全链**
  - 新增本地会话 `applyLocalSessionAction`（`pin`/`unpin`/`archive`）、`beforeRevision`/`afterRevision` 乐观并发（`host/chunk-V5Y4MGRO`）及 SQLite `tasks` 表 `pinned_revision`/`archived_revision` 列与触发器（`scheduler/index.js`，同步纳入 `cli_deleted`）；补全 36 键 `chat.workflow.quota.*`、跨进程持久化的 `quotaResume`（`reduceRunStarted`）、`setWorkflowRunAutoResume`（`extension-host/index.js`）以及 `canPurchase` 横幅购买门控（`styles-*.js`）。
- **Windows NSIS 文件关联重构与电脑操作（CUA）修复**
  - Windows NSIS 主安装脚本头部（字符串段 `+9,837` B、`+91/-65` 串）将 29 种扩展名由直写 `Software\Classes\.<ext>` 迁移至 `dev.zcode.app.*` ProgId + `OpenWithProgids`、默认关联备份恢复（`file-association-default-restored`）与 `SHChangeNotify(0x08000000)`。CUA（`computer-use-client.mjs` `+6,354` B、`mcp/server.js` `+5,721` B、`windows-helper.js` `+1,320` B）禁止无障碍写入后回退键盘重发、新增网页表单 `value_commit`（`unverified`）回执、改用增量 `StringDecoder("utf8")` 解码 Broker 响应并实施按键名显式白名单。
- **Bash 解析器重写、Git 仓库边界、诊断遥测、席位密钥与未公告发现**
  - 重写 Bash 解析器为带 `syntaxDepth` 上限的偏移扫描器（`findClosingShellDelimiter`），新增 `w5o` 复合命令目录跟踪与 `git -C` `sameAsCurrentRepository`（`dev:ino` 校验），接线 `onDetected → abort` 即时中止重复循环请求，新增 `classifyModelConnectivityFailure`（+18 键 `zcode.error.modelFailure.*`）与 `classifyIpv4/classifyIpv6 → base_url_host` 遥测净化，团队密钥强制绑定 `customerNumber`/`normalizeSeatId`/`useApiKeyUserId`，Linux AppImage 启动子进程删除 `ARGV0`（`buildDesktopChildBaseEnv`），另检出未公告的 `Bash` 重定向写入 `MEMORY.md` 拦截（`memory.index.generated`）、`pendingLastOnlineWrites`、`mapAsrErrorCode` 与 `quota_alert_expose`。

---

## 4.2.0（2026-12-08）

官方正式版（发布于 `2026-12-08`，静态逆向严格对比 **`4.1.2 → 4.2.0`** 覆盖 Windows `x64` `.exe`［含安装/卸载器 NSIS 头部］、macOS `arm64` `.dmg`/`.zip` 与 Linux `x64` `.AppImage`/`.deb`；构建号 `4.1.2.11125 → 4.2.0.11320`，上游提交 `1452eca4 → f472766a`，Electron `44.7.0` / Chromium `152.0.7977.130` 不变；更新通道 `channel=1/2/3` 全部返回 `4.2.0`，同期 GitHub Releases 仍停在 `v4.0.0`）。详细改动见 [zcode/2026-12-08_4.2.0.md](zcode/2026-12-08_4.2.0.md)。

- **三端一致应用增量（`app.asar` `+152.0` KB、`zcode.cjs` `+193,797` B）**
  - 三端 `app.asar` JS/资源增删改集合完全一致（`real_add=39 / real_rem=39 / pure_rename=1 / JS modified=24`），`zcode.cjs` 三端及 `.deb`/`.AppImage`、`.zip`/`.dmg` 容器间逐字节相同，三端安装树均为 `added=0 / removed=0`。
- **Google 双协议 SDK、Gemini 4、MiniMax M4 与 TokenHub（`zcode-builtin.json` rev `47 → 53`，`+37,688` B）**
  - 新增 `google`（`google-interactions` + `withGoogleInteractionsStatelessOptions` `store: false`）、`opencode-{go,zen}-google`（`google-generative-ai`）、4 款 `gemini-4-{carbon,neon,hydrogen,argon}`（`1M` 上下文与全模态）、`withProtocolReplayOptions` / `normalizeGoogleReplayHistory`、`MiniMax-M4` 及腾讯 TokenHub 扩容（中国站 `15` / 国际站 `14` 款）；未公告策略收紧将 `GLM-5.3`/`GLM-5.4` 上下文 `1M → 500K`、闲时套餐移除 `GLM-5.4`、默认禁用 `MiniMax-M3` 并移除 `hy4-preview`。
- **智能体重复守卫、记忆确认、工作流白名单与认证（`zcode.cjs`）**
  - 新增 `createRepetitionLoopDetector`（`zlib.deflateSync` 4,000 字符尾窗 `< 0.08` + 单步 `>= 5` 次同参工具调用，自动重发 ≤2 次）、`detectRepeatedToolResultWarnings`、`x-zcode-anomaly-guard` 头、移除 `applyMemoryFilePermission` / `memory.file.markdown`、`UndeclaredWorldRun` + `malformedChildMessage`、即时 `exchangeZaiBusinessToken` + `project_token_http_401` 与 `truncateDescription`（超 1,024 字符截断告警）。
- **事务化迁移、Windows NSIS 清单校验、失败闭环脱敏与三端差异**
  - 新增 `migrateDesktopDataBaseDir`（`host/chunk-CT5CTCKE` `+23.1` KB、`main/chunk-DAQLLLC5` `+17.6` KB、`tasksStorageWorker.js` `+456` B，含回执核验、`PRAGMA integrity_check` / `REINDEX`、拒符号链接与 Windows 安装目录）并修正 `getProjectMemoriesRoot`；Windows 内嵌 `Uninstall ZCode.exe` NSIS 头部扩容 `+16,592` B 加入严格 UTF-8（`65001/8`）与重解析点（`0x400`）`.zcode-install-manifest` 校验；跨进程统一脱敏并使 `sanitizeDiagnosticLog` `catch` 返回 `[REDACTED]`（剔除 CLI `model-io`）；内置远端门控 `codingPlanBoosterPack.*`（`getCodingPlanCredits`）；29 种打开扩展名已注册于 macOS `Info.plist`（`+3,285` B）与 Windows NSIS（Linux `zcode.desktop` 未声明文档 MIME）；修复 Linux 静止圆角（`attachLinuxWindowTransformState`）、Windows 125% 输入框、Git 分支对比/冲突/多选展开与 SFTP `sftp-channel-closed`，另检出未公告的 `BotStorageCorruptionError` 备份恢复、`canonicalizeCuaHelperArch` 及 `interrupt_source`/`app_login_result` 遥测。

---

## 4.1.2（2026-12-01）

官方正式版（发布于 `2026-12-01`，静态逆向严格对比 **`4.0.0 → 4.1.2`** 覆盖 Windows `x64` `.exe`、macOS `arm64` `.dmg`/`.zip` 与 Linux `x64` `.AppImage`/`.deb`；构建号 `4.0.0.10870 → 4.1.2.11125`，上游提交 `3bc8a247 → 1452eca4`，Electron `44.7.0` / Chromium `152.0.7977.130` 不变；更新通道 `channel=1/2/3` 全部返回 `4.1.2`，同期 GitHub Releases 仍停在 `v4.0.0`）。详细改动见 [zcode/2026-12-01_4.1.2.md](zcode/2026-12-01_4.1.2.md)。

- **三端一致应用增量与 5 种新界面语言（`app.asar` `+3.62` MB、`zcode.cjs` `+64,461` B）**
  - 三端 `app.asar` JS/资源增删集合完全一致（`real_add=2,279 / real_rem=2,280 / JS modified=26`），其中 `IntlProvider` 因新增 `es-ES`/`pt-BR`/`id-ID`/`hi-IN`/`tr-TR` 占 `+3,421,646` B（界面语言 `5 → 10`）；`zcode.cjs` 三端及 `.deb`/`.AppImage`、`.zip`/`.dmg` 容器间逐字节相同。
- **随包 MV3 Chrome/Edge 扩展桥接与严格默认浏览器**
  - 三端新增 `resources/chrome-extension/`（14 文件，v0.1.3，固定 ID `ofnaepbiekfnncjlhlplgnoiogkcjhpg`，连接 `127.0.0.1:47821–47824` `/zcode-browser-bridge/v1` 中继 CDP 1.3）、主进程 `ChromeExtensionBridgeServer` + 4 条预加载 IPC 及 `browser-use-plugin` `0.5.2 → 0.5.3`（`browserUseDefaultBrowser` 选定 Chrome/Edge 且未连接时严格抛 `backend_unavailable`）。
- **远程工作树、`GLM-5.4` + `GLM-5.3-Flash` 组合与智能体运行时**
  - 移除 `worktree.local-only` 限制，新增 `createManagedWorktreeRouter` / `managedWorktreeInventoryService`、`unborn-head` 空首次提交（`ZCode <zcode@users.invalid>`）、`diagnoseExecFailure` 远端 Windows 原生命令行识别与设置「Worktrees」（`+50` 键）；`zcode-builtin.json`（rev `44 → 47`）向全系预设加入 `GLM-5.4`（`1M` 上下文与图像/视频/PDF）；`resolveSubagentDefaultFlashSelection` 在 4 个编程套餐下为 `GLM-5.4`/`GLM-5.3` 默认子智能体组合 `GLM-5.3-Flash`；新增后台子智能体 `parked` 状态机、超 10 页 PDF 分页引用、`WorkspaceFileChangeSummary` 最新一轮审查、`toWellFormedModelRequest` 孤立代理对清洗与 `node-repl-host` `0.7.2` 裸引用提示。
- **安全加固与官方未公告发现**
  - Windows 独增 DigiCert EV 签名的原生校验器 `resources/windows-update-signature/zcode-update-signature.exe`（仅导入 `WINTRUST`/`CRYPT32`/`KERNEL32`）替代旧 PowerShell 校验路径，并新增 `remote-no-longer-offers-pending-update`；`host` 与 `zcode.cjs` 在只读 Git 命令前自动探测禁用 `filter.*`；内置浏览器新增 `zcode-html://` HMAC-SHA256 与 `BrowserPreviewSourceUrl` 写回归属校验；另检出官方未明述的 `uniqCommandIsDangerous`、SQLite 迁移 `0027_session_owner_project_path` + `verifyDeletionOwner`、`chokidar` `2026-11-23` 关闭竞态热补丁及 `v4/telemetry/turn-failure` 与 token 计数免脱敏白名单。

---

## 较早收录版本：3.18.2（2026-11-13）

承接上一正式版 [3.17.2](zcode/2026-11-02_3.17.2.md) 的官方正式版（发布于 `2026-11-13`，官方说明累计含预览版 `3.18.0` / `3.18.1`，二进制逆向对比基线为 `3.18.1`）。详细改动见 [zcode/2026-11-13_3.18.2.md](zcode/2026-11-13_3.18.2.md)。

- **数据目录迁移凭据密钥共享（`credential-key-share` IPC）**
  - `updateDataBaseDir` 在完成数据目录拷贝后发起 `credential-key-share-request`，主进程校验 `enc:v2:os:<24hex>:` 内嵌 OS 密钥环指纹与 `credential-source` 绑定状态后，将 `base64url` 密钥写入 `<newRoot>/.zcode/v2/credentials.json.keyring`，实现迁移后免重新登录直接解密。
- **Linux 无系统密钥环私有文件密钥回退（`enablePrivateFileKeyFallback`）**
  - Linux 主进程启动时武装回退钩子，当系统密钥环（Secret Service）不可用时以 `0600` 权限原子创建 `.zcode/v2/credential-secret` 32 字节随机密钥（宿主与 CLI 副本在 `3.18.2` 中未接线、静态不可达）。
- **Start Plan 账号材料独立化与 `zai_cn` → `bigmodel` 映射**
  - 宿主新增无需完整 OAuth `accessToken` 的 `loadStartPlanMaterial` / `loadStartPlanZcodeJwt`、独立 `isStartPlanFamilyCurrent` 与 `identityOf("start-plan")` 判定，以及将 `zai_cn` 归入 `"bigmodel"` 家族的 `resolveStartPlanFamilyFromOAuthProvider`，修复国内未关联 BigModel 账号无法使用 Start 套餐权益的问题。
- **Windows 更新器修复与零重建运行时**
  - 修复 Windows 在受系统限制或路径含特殊字符时检查更新失败的问题；Linux `x64` 包内 Electron `44.7.0` / Chromium `152.0.7977.130` 运行时、依赖树、18 个内置插件与 `7,847` 个多语言键较 `3.18.1` 零变化。

---

## 3.18.1（2026-11-11）

详细改动见 [zcode/2026-11-11_3.18.1.md](zcode/2026-11-11_3.18.1.md)。

- **macOS 麦克风权限重置与字体平滑开关**：新增 `zcode:reset-microphone-access`（调用 `tccutil reset Microphone <bundleId>`）与五语分阶段权限引导弹窗，以及 macOS 桌面专属 `settings.fontSmoothing` 开关。
- **CLI 有界内存诊断与问题修复**：新增 15 秒周期 `zcode-cli-memory-v1` V8 堆内存快照并纳入「导出日志」归档，会话列最小宽度调为 `360px`，同时修复国内用户网站登录失败、内置浏览器点选元素跳完整视图及更新时残留旧进程等问题。

---

## 近期重要版本：3.18.0（2026-11-10）

`3.18.0` 功能主线完整记录见 [zcode/2026-11-10_3.18.0.md](zcode/2026-11-10_3.18.0.md)：

- **桌面与开发工作流**：聊天框语音输入、受管 Git Worktree 并行任务与消息分叉、基于 MCP 的独立扩展（Extensions）宿主子系统、内置 `design` 插件（`v0.7.2`）及内置浏览器可视化点选编辑/设备预设/PNG·PDF 导出。
- **智能体运行时与工具面**：新增 12 个多会话控制工具（`CreateSession` / `ForkSession` / `SendToSession` / `WaitSessions` 等）、`SearchPlugins` / `SuggestPluginInstall` 插件发现工具、`ReadTopicResource` 受管资源工具、子代理 `budget.webSearch` 搜索次数上限与中断后部分输出恢复、系统提示词默认注入 `<total_tokens>` 段，以及下线旧版 `ReadSessionContext`。
- **账号、安全与站点服务**：新增 `zai_cn` OAuth 提供者与多账号切换、凭据迁移至操作系统密钥环（`@napi-rs/keyring`）、更新包 `pkijs` 代码签名证书链校验、`android-emulator` 外部工具路径安全加固、归档会话批量永久删除、分享有效期与分享管理页、日语/韩语/俄语界面，以及 ZCode Sites 访问统计与实例规格翻倍。
