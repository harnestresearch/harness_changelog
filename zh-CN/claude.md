# Claude 最新版本改动

[English](../claude.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](full/claude.md)

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 550 个历史版本索引（桌面端 251 个 + 移动端 299 个）见 [claude/README.md](claude/README.md)。

## 最新桌面版本：18.57950.1（macOS / Windows，2026-12-09）

核心亮点见 [claude/2026-12-09_18.57950.1.md](claude/2026-12-09_18.57950.1.md)，完整技术细节见 [full/claude/2026-12-09_18.57950.1.md](full/claude/2026-12-09_18.57950.1.md)。_（macOS `RELEASES.json` `pub_date` 北京时间 `2026-12-09 03:51:32` / `2026-12-08T19:51:32.348Z`；Windows `RELEASES` 源北京时间 `2026-12-09 05:20:38`；共享构建产物 ID `26d9be8bf6768a2be5278b66ded4d120ac7240a7`；距 `18.57950.0` 约 12.5 小时；官方未发布更新说明。基于官方 macOS `darwin-universal` `.zip` 与 Windows `win32-x64` `.msix` 对 `18.57950.0 → 18.57950.1` 的静态对比。不含 Linux：`2026-12-09` 实拉官方 APT 索引［共 `75` 个包］最高仍为 `18.35363.2`，`18.57950.x` `.deb` 尚未发布。未执行 macOS `codesign` 信任链或 Windows Authenticode/BlockMap 全量验签，未运行任何包体，静态在场不代表已全量放量。）_

- **同日维护热修，彻底收敛双端打包分叉**：双端包成员零增零删（macOS `.zip` `+318.4 KB`，Windows `.msix` `−8.1 KB`），彻底解决 `18.57950.0` 首次出现的跨平台打包分叉——`ion-dist.asar` 在 macOS 与 Windows 恢复逐字节同件（`8,682` 个内部文件一致、构建时间戳与双端内嵌完整性哈希同值）；macOS 补齐全部 `42` 个非英语桌面语言包（约 `+380 KB`，追平至 `42 / 43` 字节一致），并将 `bundled-skills` 从 19 天回退快照（`2026-11-18`）追平并共同前推至 `2026-12-08`（恢复 `docx`/`pdf`/`pdf-reading`/`pptx`/`xlsx` Office 辅助脚本；Windows 同步更新 `draft-design-system.skill`）。
- **企业托管策略更名为“Project coordinator”（`@next` 门控）**：唯一实质产品语义变化将 `projectsEnabled`（*"Allow projects"*）更名为 `projectCoordinatorEnabled`（*"Project coordinator"*），版本门控调整为 `@next` 并关闭自托管服务端执行面（`server → none`），前端英语文案新增配套的 `2` 条说明，暂未见新增可执行 UI 面板。
- **刷新模型目录；引擎、底座与接口面全部静止**：内嵌 `model-catalog` 推进 `7210 → 7260`（无增删模型代号），内置 Claude Code CLI 清单（`2.1.337`）、Agent SDK（`0.3.337`）、Electron `45.6.1`（双端 `.text` 零字节改动、`9` 项 Fuses 不变）、`node-pty`（`1.2.0-beta.18`）、Cowork `smol-bin` 镜像（VHDX `0.0%` 扇区差）、IPC 通道、环境变量、URL 与系统权限面均保持零变化；原生层以 Rust/Go CI 工具链例行重建与少量辅助函数增量更新为主。

---

## 上一桌面版本：18.57950.0（macOS / Windows，2026-12-08）

核心亮点见 [claude/2026-12-08_18.57950.0.md](claude/2026-12-08_18.57950.0.md)，完整技术细节见 [full/claude/2026-12-08_18.57950.0.md](full/claude/2026-12-08_18.57950.0.md)。_（macOS `RELEASES.json` `pub_date` 北京时间 `2026-12-08 15:18:05` / `2026-12-08T07:18:05.345Z`；Windows `RELEASES` 源北京时间 `2026-12-08 22:36:48`；共享构建产物 ID `c454c0e7492ac348b5559823b4551e6815654124`；官方未发布更新说明。基于官方 macOS `darwin-universal` `.zip` 与 Windows `win32-x64` `.msix` 对 `18.35363.2 → 18.57950.0` 的静态对比。不含 Linux：`2026-12-08` 实拉官方 APT 索引［共 `75` 个包］最高已推进至 `18.35363.2`，`18.57950.0` `.deb` 尚未发布。未执行 macOS `codesign` 信任链或 Windows Authenticode/BlockMap 全量验签，未运行任何包体，静态在场不代表已全量放量。）_

- **内置浏览器 1Password 防护、Chrome 扩展管线、Passkey 与桌面端工作流**：内置浏览器新增 1Password Agentic Autofill 检测与防录屏/防共享/防元素附着隐私隔离、Chrome Web Store CRX 扩展下载与公钥校验及面向 Claude 的下载隔离；macOS 新增 `webcredentials:claude.ai` 权限并配套原生 Passkey 桥（`softHarbor`）与代码 diff 解释通道（`diffOverview`）；桌面 `en-US` 刷新 `+514 / −105` 键（Android 真机/模拟器操控、远端主机命令授权、Git worktree hook 防护、完整账号导入与自动更新静默延迟）。
- **Artifact Frame 大扩充（`+7.14 MB`）、`Claude Duet` 与 Artifacts 文件夹**：`resources/frame/` 新增离线 KaTeX（`0.16.47`）、Design `video.js`、`happy-dom` `lock-worker`、C2PA `0.90.0` 内容来源凭证与 contracts `0.2.99 → 0.2.105`（`+server`/`trace`/`ui`）；`ion-dist.asar`（`en-US` `+3,233 / −1,561`）静态出现 `Claude Duet`（`/duet`）、第三组 EAP 门控模块 `cai_ancient_locket`（Artifacts 文件夹）、Auto mode 默认权限模式文案、Opus 4.5 退市与 Opus 5.5 链接、Platform 积分/支出上限及插件安全扫描拒绝。
- **冷启动革新、内置引擎升级、模拟器/终端增强与双端打包分叉**：Electron 维持 `45.6.1`（含 `3–4` 处双端同构 `.text` 微补丁）；macOS 新增零拷贝 `libScriptText.dylib`（`69.39 MB`）并恢复 `1,356` 个启动 `.jsc` 缓存（整包 `+36.15 MB`）；Windows 升级 `node-pty`（`1.2.0-beta.14 → 1.2.0-beta.18`，新增 `OpenConsole.exe` + `conpty.dll` 与 `pty.reparent`）；内置 Agent SDK（`0.3.335 → 0.3.337`，`+file_suggestions`）、CLI 清单（`2.1.335 → 2.1.337`）与 `model-catalog`（`6804 → 7210`）同步推进；iOS 模拟器新增锁屏/推送扩展/Watch/音频/外接屏，原生模块新增文件夹变更历史与 TypeScript 搜索，`smol-bin` 镜像全面更新。实证首次双端 `ion-dist.asar` 分叉（Windows 多 `+608 KB`）及 macOS `bundled-skills` CI 回退 19 天（`2026-11-18`）。

---

## 最新 Android 版本：1.261207.19（Android，2026-12-08 Play / 2026-12-09 Uptodown）

核心亮点见 [claude/2026-12-08_1.261207.19.md](claude/2026-12-08_1.261207.19.md)，完整技术细节见 [full/claude/2026-12-08_1.261207.19.md](full/claude/2026-12-08_1.261207.19.md)。_（Google Play 美区 `"Updated on"` 显示 `"Dec 7, 2026"`，内嵌 `AF_initDataCallback` 时间戳 `1796703138`［美西 `2026-12-07 20:12:18` / UTC `2026-12-08T04:12:18Z` / 北京时间 `2026-12-08 12:12:18`］，商店仍写通用修复文案但实为大型功能投放版。基于两份已归档 **Uptodown 第三方镜像**同属 Android 12L 变体族 XAPK［`minSdk 32`、`targetSdk 37`、`7` 个 DEX］的只读静态对比：`1.261205.13`［`c912b505…`，`27` 成员］→ `1.261207.19`［`498589be…`，与 `/android/download/1249852001-x` 逐字节一致；`26` 成员，base `e78150ee…`］；两版均由官方指纹 `305a1e8a…818b64a0` 签名并与 `2026-12-09` 实时 `claude.ai/.well-known/assetlinks.json` 匹配，后者延续列有未使用指纹 `ED:0B:07:…:20:CB`。分包装配组成有差异［`−x86_64`、`−mdpi`、`−bn`/`−ml`、`+fi`/`+nb`/`+uk`］，`resources.arsc`［`+50,396` B］以去重值集合［`+672 / −129`］解读。`config.arm64_v8a` 与 `config.armeabi_v7a` 双 ABI 相邻直接比对［各 `10/10` `.so` 逐字节一致；`1.261207.19` 样本无 `config.x86_64`］。未做 `apksigner` 全量校验，不涵盖 iOS 与桌面端，未运行 APK，静态在场不代表已放量。）_

- **保存登录三级 Passkey 锁模型、Cronet 网络编排与 Code GitHub 发布/网络密钥**：保存登录升级为“Locked with passkey”/“Only you can access”/单向交钥 Anthropic“Always allow”三级模型，补齐 Apple passkey 提示、约 30 条密码管理器引导、SMS 跳过门、`SignInKeyAssertion`、Bouncy Castle 依赖与 `DETECT_SCREEN_RECORDING` 权限（`67 → 68`），撤下 180 天过期文案；投放 Cronet 编排与 QUIC 旁路旗标族（`android_os_cronet`、`android_cronet_direct_engine_v2`、`android_cronet_carries_calls`、`android_hub_on_cronet`、`android_{file_downloads,large_uploads}_without_quic`）；Claude Code 新增发布到 GitHub（`claudeai_code_publish_to_github`、`UnpublishedFiles.PublishOffer`）、代理注入型 **Network secrets**、`network_security_config.xml` `localhost` 本地端口预览配置、`/fork` 确认/干净检出流（`claudeai_cloud_session_fork`）及 `ULTRAREVIEW`/`AUTO_FIX` 会话动作。
- **8 个新 Slash 命令、用量/上下文窗口可视化、置顶服务端化与 `ServedDisplay` 重构**：slash 命令由 `10` 扩至 `18`（`/tasks`、`/copy`、`/help`、`/skills`、`/status`、`/artifacts`、`/plan`、`/permissions`）并重写权限模式说明；新增 `SessionCard.Usage` 与按路径分组 `SessionCard.ContextWindow` 卡片、近限额遥测及新版自动充值文案；聊天置顶升级为 `ChatPinService/SetChatsPinned` 服务端 RPC；消息富卡片由 `ClassicCardResult` 换代为 20 类型 `ServedDisplay`，并新增 `ConversationService/{PrepareSend,WatchConversationList}`。
- **语音签名音频脉冲校验、What's New、应用内更新通知与旧面退役**：在 Kotlin/协议层落地语音签名音频脉冲校验（`SignedVoiceCallApiImpl`、`anthropic.ccr.voice_call_audio.v1`），双 ABI `20` 个 `.so` 原生库零重建；新增项目语音模式与听写断连保词、`WhatsNew`、`claudeai_app_update_ready_notification`、任务排程/静默时段、聊天 Bad/Fine/Good 反馈、Artifact 举报与 Anthropic 下架状态、项目记忆管理及 `3` 套新 Made widget 模板（`7 → 10`），同时退役 routines/recents/PR 聚合面、Cowork 无人监督同意与项目摘要设置（base `−1.74` MB、`7` 个 DEX `−1,876,252` B、`1,320 → 1,331` 条目、旗标 `+63 / −34`、遥测 `+18 / −2`、`cai_*` `+10 / −4`、`<application>` 组件不变）。

---

## 上一 Android 版本：1.261205.13（Android，2026-12-06 Play / 2026-12-07 Uptodown）

核心亮点见 [claude/2026-12-06_1.261205.13.md](claude/2026-12-06_1.261205.13.md)，完整技术细节见 [full/claude/2026-12-06_1.261205.13.md](full/claude/2026-12-06_1.261205.13.md)。_（Google Play 美区 `"Updated on"` 显示 `"Dec 5, 2026"`，内嵌 `AF_initDataCallback` 时间戳 `[1796509942, 402000000]`［美西 `2026-12-05 14:32:22` / UTC `2026-12-05T22:32:22Z` / 北京时间 `2026-12-06 06:32:22`］，仅展示通用修复文案。基于两份已归档 **Uptodown 第三方镜像**跨 Play 变体 XAPK 的只读静态对比：`1.261204.19` `"Android + 10"`［`e4a3a846…`，`12` 成员、`minSdk 29`］→ `1.261205.13` Android 12L［`c912b505…`，与 `/android/download/1248875490-x` 逐字节一致；`27` 成员，base `a1dacc19…`，`minSdk 32`、`targetSdk 37`、`7` 个 DEX］；两版均由官方指纹 `305a1e8a…818b64a0` 签名并与 `2026-12-07` 实时 `claude.ai/.well-known/assetlinks.json` 匹配，后者延续列有未使用指纹 `ED:0B:07:…:20:CB` 及 `com.anthropic.claude.debug`、`com.anthropic.aibo`。暂缺 `minSdk 29` 变体样本；`minSdk 29 → 32`、分包扩张与 `resources.arsc` 缩小 `182.4` KB 属跨变体分包效应而非产品删减。`config.arm64_v8a` 与 `config.armeabi_v7a` 双 ABI 相邻直接比对［各 `10/10` `.so` 逐字节一致；`config.x86_64` 无基线未比对］。未做 `apksigner` 全量校验，不涵盖 iOS 与桌面端，未运行 APK，静态在场不代表已放量。）_

- **Corbel 协议面大扩展与 Made Widgets 仪表盘重构**：将 Corbel 扩展为完整的代理操作—信号—回执协议族（`bard` 新增 `32` 类型：`CorbelAct`［`ApplySetup`/`AskSession`/`ChangeThread`/`ChooseDecision`/`ConnectorsSignedIn`］、`CorbelDeleteMessage`、`CorbelSignal`、`CorbelViewed`/`Viewing`/`RowsRead`、`CorbelComposed`、`CorbelCardDraftEdit`、`CorbelDeviceSignature`；客户端→服务端 `oneof` `52 → 54`）；新增 `make_dashboard_widget` 工具并将仪表盘卡片重构为 `DashboardKind`、`DashboardBlock.WeekBars.series`、`DashboardMeterRow` 与 `DashboardSecondBar.past_zero`（取代 `figures_await_bank`/`DashboardInOutBars`）。
- **FCM 通知远程清除、远程浏览器无障碍树投影 v1 与 Code CLI/VSCode 会话面**：新增 FCM 远程撤除通知机制（`notif_clear` + `notif_clear_targets` + `ITEM_ID`，`claudeai.push.notification_clear.received`）；远程浏览器接管新增 `remote-browser-takeover-accessibility-nodes-v1`（替代 `tab-stop-v1`），引入完整 ARIA 角色/状态投影（`PageNodes`、`accessibility_nodes_level`）与屏幕阅读器引导；`VoiceCallSurface` 与会话类型新增 `CODE_CLI`/`CODE_VSCODE`（`RECOMMENDED_APP_ID_CLAUDE_CODE_VSCODE`）、`SdkWakeEnvelope`、频道库检索与 `claudeai_code_warm_start_without_repo`。
- **语音 Call-Object 路径转正、崩溃报告 CA 拒绝列表与例行维护**：退役两枚语音迁移旗标（`android_voice_media_on_call_object`、`android_voice_media_leg_close_off_caller`），定值化 8 秒 DTLS-in-STUN 丢包判据并新增 `SpeechCheckpoint`，同时 `arm64-v8a`/`armeabi-v7a` 共 `20` 个 `.so` 全部逐字节一致（零原生重建）；新增崩溃报告服务器证书链 refused-CA 检查（`crash_reports_refused`）、Asana 创建任务连接器描述、提醒协议、Artifact 文本检索、多成员发言者/分组枚举、Passkey 文案参数化、`assets/word/` 预览脚本重建与 Play Age Signals `0.0.4 → 0.0.6`（base `+132.0` KB、`7` 个 DEX 净增 `+317,940` B、`resources.arsc` 去重值 `+20 / −5`、旗标 `+9 / −2`、遥测 `+2 / −0`、`cai_*` `+1 / −1`、`1,320` 条目、`67` 项权限及全部清单组件不变）。

---

## 近期大版本基线：5.1231.0（2026-11-10，`4.x → 5.x`）

核心亮点见 [claude/2026-11-10_5.1231.0.md](claude/2026-11-10_5.1231.0.md)，完整技术细节见 [full/claude/2026-11-10_5.1231.0.md](full/claude/2026-11-10_5.1231.0.md)。

- **内置浏览器支持安装 Chrome 扩展**：支持在内置浏览器中直接访问 Chrome 应用商店浏览、安装、管理与卸载扩展程序。
- **1Password 登录凭据自动填充**：支持在浏览器自动化操作中授权调用 1Password 完成账号自动填充。
- **交互式 3D Artifact 渲染与运行时升级**：Artifact 新增三维模型与场景渲染能力，支持加载 Cowork 插件，并完成桌面底层运行时大版本升级。
