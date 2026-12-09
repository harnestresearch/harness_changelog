# Claude 最新版本改动

[English](../claude.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](full/claude.md)

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 548 个历史版本索引（桌面端 250 个 + 移动端 298 个）见 [claude/README.md](claude/README.md)。

## 最新桌面版本：18.57950.0（macOS / Windows，2026-12-08）

核心亮点见 [claude/2026-12-08_18.57950.0.md](claude/2026-12-08_18.57950.0.md)，完整技术细节见 [full/claude/2026-12-08_18.57950.0.md](full/claude/2026-12-08_18.57950.0.md)。_（macOS `RELEASES.json` `pub_date` 北京时间 `2026-12-08 15:18:05` / `2026-12-08T07:18:05.345Z`；Windows `RELEASES` 源北京时间 `2026-12-08 22:36:48`；共享构建产物 ID `c454c0e7492ac348b5559823b4551e6815654124`；官方未发布更新说明。基于官方 macOS `darwin-universal` `.zip` 与 Windows `win32-x64` `.msix` 对 `18.35363.2 → 18.57950.0` 的静态对比。不含 Linux：`2026-12-08` 实拉官方 APT 索引［共 `75` 个包］最高已推进至 `18.35363.2`，`18.57950.0` `.deb` 尚未发布。未执行 macOS `codesign` 信任链或 Windows Authenticode/BlockMap 全量验签，未运行任何包体，静态在场不代表已全量放量。）_

- **内置浏览器 1Password 防护、Chrome 扩展管线、Passkey 与桌面端工作流**：内置浏览器新增 1Password Agentic Autofill 检测与防录屏/防共享/防元素附着隐私隔离、Chrome Web Store CRX 扩展下载与公钥校验及面向 Claude 的下载隔离；macOS 新增 `webcredentials:claude.ai` 权限并配套原生 Passkey 桥（`softHarbor`）与代码 diff 解释通道（`diffOverview`）；桌面 `en-US` 刷新 `+514 / −105` 键（Android 真机/模拟器操控、远端主机命令授权、Git worktree hook 防护、完整账号导入与自动更新静默延迟）。
- **Artifact Frame 大扩充（`+7.14 MB`）、`Claude Duet` 与 Artifacts 文件夹**：`resources/frame/` 新增离线 KaTeX（`0.16.47`）、Design `video.js`、`happy-dom` `lock-worker`、C2PA `0.90.0` 内容来源凭证与 contracts `0.2.99 → 0.2.105`（`+server`/`trace`/`ui`）；`ion-dist.asar`（`en-US` `+3,233 / −1,561`）静态出现 `Claude Duet`（`/duet`）、第三组 EAP 门控模块 `cai_ancient_locket`（Artifacts 文件夹）、Auto mode 默认权限模式文案、Opus 4.5 退市与 Opus 5.5 链接、Platform 积分/支出上限及插件安全扫描拒绝。
- **冷启动革新、内置引擎升级、模拟器/终端增强与双端打包分叉**：Electron 维持 `45.6.1`（含 `3–4` 处双端同构 `.text` 微补丁）；macOS 新增零拷贝 `libScriptText.dylib`（`69.39 MB`）并恢复 `1,356` 个启动 `.jsc` 缓存（整包 `+36.15 MB`）；Windows 升级 `node-pty`（`1.2.0-beta.14 → 1.2.0-beta.18`，新增 `OpenConsole.exe` + `conpty.dll` 与 `pty.reparent`）；内置 Agent SDK（`0.3.335 → 0.3.337`，`+file_suggestions`）、CLI 清单（`2.1.335 → 2.1.337`）与 `model-catalog`（`6804 → 7210`）同步推进；iOS 模拟器新增锁屏/推送扩展/Watch/音频/外接屏，原生模块新增文件夹变更历史与 TypeScript 搜索，`smol-bin` 镜像全面更新。实证首次双端 `ion-dist.asar` 分叉（Windows 多 `+608 KB`）及 macOS `bundled-skills` CI 回退 19 天（`2026-11-18`）。

---

## 上一桌面版本：18.35363.2（macOS / Windows，2026-12-04）

核心亮点见 [claude/2026-12-04_18.35363.2.md](claude/2026-12-04_18.35363.2.md)，完整技术细节见 [full/claude/2026-12-04_18.35363.2.md](full/claude/2026-12-04_18.35363.2.md)。_（macOS `RELEASES.json` `pub_date` 北京时间 `2026-12-04 09:52:10` / `2026-12-04T01:52:10.255Z`；Windows `RELEASES` 源北京时间 `2026-12-05 01:04:31`；共享构建产物 ID `46c892d3651cef29a7cebafbbdd8b13e91f4be30`；官方未发布更新说明；`18.35363.1` 未在任何官方渠道出现。基于官方 macOS `darwin-universal` `.zip` 与 Windows `win32-x64` `.msix` 对 `18.35363.0 → 18.35363.2` 的静态对比。不含 Linux：`2026-12-05` 实拉官方 APT 索引［共 `74` 个包］最高仍为 `18.19841.1`，`18.35363.x` `.deb` 尚未发布。未执行 macOS `codesign` 信任链或 Windows Authenticode/BlockMap 全量验签，未运行任何包体，静态在场不代表已全量放量。）_

- **纯平台底座安全维护更新（Electron `45.4.1 → 45.6.1` / Chromium `156.0.8078.100 → 156.0.8078.129`）**：双端升级 Electron 与 Chromium 运行时内核（macOS `Electron Framework` `+728 KB`、4 个 Helper 各 `+16.4 KB`；Windows `claude.exe` `+828 KB`、`ffmpeg.dll`/`vulkan-1.dll`/`dxcompiler.dll`/`vk_swiftshader.dll`/`claude_wer.dll` 同步重编），并连带刷新 V8 字节码缓存。
- **非英语多语言文案润色与术语统一**：润色 `26` 个非英语桌面端语种与 `10` 个非英语 Web 语种译文（统一“surface → platform”译名并将 `Bypass permissions`/`Accept edits`/`Auto` 本地化），零键增删且 `en-US` 未变。
- **应用代码、内置引擎与原生层零功能改动**：主进程与 Web 前端零应用代码变化（归一化 chunk 内容 `100%` 复用）；内置 Agent SDK（`0.3.335`）、CLI 清单（`2.1.335`）、`model-catalog`（`6730`）、内置技能、原生模块、Cowork 虚拟机、系统权限面、`eipc` 通道（`29`）、URL（`1,531`）与 `CLAUDE_*` 环境变量（`1,273`）全部不变，其余仅为第三方门控导入密钥例行轮换与包体重新签名。

---

## 最新 Android 版本：1.261205.13（Android，2026-12-06 Play / 2026-12-07 Uptodown）

核心亮点见 [claude/2026-12-06_1.261205.13.md](claude/2026-12-06_1.261205.13.md)，完整技术细节见 [full/claude/2026-12-06_1.261205.13.md](full/claude/2026-12-06_1.261205.13.md)。_（Google Play 美区 `"Updated on"` 显示 `"Dec 5, 2026"`，内嵌 `AF_initDataCallback` 时间戳 `[1796509942, 402000000]`［美西 `2026-12-05 14:32:22` / UTC `2026-12-05T22:32:22Z` / 北京时间 `2026-12-06 06:32:22`］，仅展示通用修复文案。基于两份已归档 **Uptodown 第三方镜像**跨 Play 变体 XAPK 的只读静态对比：`1.261204.19` `"Android + 10"`［`e4a3a846…`，`12` 成员、`minSdk 29`］→ `1.261205.13` Android 12L［`c912b505…`，与 `/android/download/1248875490-x` 逐字节一致；`27` 成员，base `a1dacc19…`，`minSdk 32`、`targetSdk 37`、`7` 个 DEX］；两版均由官方指纹 `305a1e8a…818b64a0` 签名并与 `2026-12-07` 实时 `claude.ai/.well-known/assetlinks.json` 匹配，后者延续列有未使用指纹 `ED:0B:07:…:20:CB` 及 `com.anthropic.claude.debug`、`com.anthropic.aibo`。暂缺 `minSdk 29` 变体样本；`minSdk 29 → 32`、分包扩张与 `resources.arsc` 缩小 `182.4` KB 属跨变体分包效应而非产品删减。`config.arm64_v8a` 与 `config.armeabi_v7a` 双 ABI 相邻直接比对［各 `10/10` `.so` 逐字节一致；`config.x86_64` 无基线未比对］。未做 `apksigner` 全量校验，不涵盖 iOS 与桌面端，未运行 APK，静态在场不代表已放量。）_

- **Corbel 协议面大扩展与 Made Widgets 仪表盘重构**：将 Corbel 扩展为完整的代理操作—信号—回执协议族（`bard` 新增 `32` 类型：`CorbelAct`［`ApplySetup`/`AskSession`/`ChangeThread`/`ChooseDecision`/`ConnectorsSignedIn`］、`CorbelDeleteMessage`、`CorbelSignal`、`CorbelViewed`/`Viewing`/`RowsRead`、`CorbelComposed`、`CorbelCardDraftEdit`、`CorbelDeviceSignature`；客户端→服务端 `oneof` `52 → 54`）；新增 `make_dashboard_widget` 工具并将仪表盘卡片重构为 `DashboardKind`、`DashboardBlock.WeekBars.series`、`DashboardMeterRow` 与 `DashboardSecondBar.past_zero`（取代 `figures_await_bank`/`DashboardInOutBars`）。
- **FCM 通知远程清除、远程浏览器无障碍树投影 v1 与 Code CLI/VSCode 会话面**：新增 FCM 远程撤除通知机制（`notif_clear` + `notif_clear_targets` + `ITEM_ID`，`claudeai.push.notification_clear.received`）；远程浏览器接管新增 `remote-browser-takeover-accessibility-nodes-v1`（替代 `tab-stop-v1`），引入完整 ARIA 角色/状态投影（`PageNodes`、`accessibility_nodes_level`）与屏幕阅读器引导；`VoiceCallSurface` 与会话类型新增 `CODE_CLI`/`CODE_VSCODE`（`RECOMMENDED_APP_ID_CLAUDE_CODE_VSCODE`）、`SdkWakeEnvelope`、频道库检索与 `claudeai_code_warm_start_without_repo`。
- **语音 Call-Object 路径转正、崩溃报告 CA 拒绝列表与例行维护**：退役两枚语音迁移旗标（`android_voice_media_on_call_object`、`android_voice_media_leg_close_off_caller`），定值化 8 秒 DTLS-in-STUN 丢包判据并新增 `SpeechCheckpoint`，同时 `arm64-v8a`/`armeabi-v7a` 共 `20` 个 `.so` 全部逐字节一致（零原生重建）；新增崩溃报告服务器证书链 refused-CA 检查（`crash_reports_refused`）、Asana 创建任务连接器描述、提醒协议、Artifact 文本检索、多成员发言者/分组枚举、Passkey 文案参数化、`assets/word/` 预览脚本重建与 Play Age Signals `0.0.4 → 0.0.6`（base `+132.0` KB、`7` 个 DEX 净增 `+317,940` B、`resources.arsc` 去重值 `+20 / −5`、旗标 `+9 / −2`、遥测 `+2 / −0`、`cai_*` `+1 / −1`、`1,320` 条目、`67` 项权限及全部清单组件不变）。

---

## 上一 Android 版本：1.261204.19（Android，2026-12-05 Play / Uptodown）

核心亮点见 [claude/2026-12-05_1.261204.19.md](claude/2026-12-05_1.261204.19.md)，完整技术细节见 [full/claude/2026-12-05_1.261204.19.md](full/claude/2026-12-05_1.261204.19.md)。_（Google Play 美区 `"Updated on"` 刷新为 `"Dec 4, 2026"`，内嵌 `AF_initDataCallback` 时间戳 `[1796445743, 850000000]`［美西 `2026-12-04 20:42:23` / UTC `2026-12-05T04:42:23Z` / 北京时间 `2026-12-05 12:42:23`］，未提供版本专属官方更新说明。基于两份已归档 **Uptodown 第三方镜像**同属 `"Android + 10"` 变体族 XAPK［`minSdk 29`、`targetSdk 37`、`7` 个 DEX］的只读静态对比：`1.261203.19`［`a814b65f…`，`7` 成员］→ `1.261204.19`［`e4a3a846…`，与 `/android/download/1248476139-x` 逐字节一致；`12` 成员，base `74664fa7…`］；两版均由官方指纹 `305a1e8a…818b64a0` 签名并与 `2026-12-06` 实时 `claude.ai/.well-known/assetlinks.json` 匹配，后者延续列有未使用指纹 `ED:0B:07:…:20:CB` 及 `com.anthropic.claude.debug`、`com.anthropic.aibo`。`7 → 12` 成员变化属镜像侧组装；`config.arm64_v8a` 相邻直接比对［`3/10` 个 `.so` 重建］，`armeabi-v7a` 改与 `1.261202.19` 跨两版参考佐证。未做 `apksigner` 全量校验，不涵盖 iOS、桌面端及独立手表端 APK，未运行 APK，静态在场不代表已放量。）_

- **Wear OS 手机伴侣与语音通话实时翻译（Tandem）+ 语音栈原生重建**：首次引入 `play-services-wearable` 依赖，新增 `WatchSignInService`（`<service>` `24 → 25`，8 秒手表登录握手）与 `11` 类型 `wear.protocol`/`WatchSessions` 序列化协议族（手机端 `WatchServer`）；上线 Tandem 实时翻译链路（`LiveTranslationOpenV0Input`、`tandem.screen`、`claudeai.tandem.*`、面对面模式“Put the phone between you, then start.”），并伴随 `3` 个语音栈原生库重建（`arm64-v8a`：`libvoiceclient.so`、`libvoice_io.so`、`libanthropic_apm.so`，为 `1.261202.19` 后首次原生重建）与后量子语音旗标（`claudeai_voice_media_post_quantum`、`android_voice_socket_post_quantum`）。
- **Claude Code Sessions 桌面小组件、Passkey 产品化（Placid Anvil）与 Corbel 提案**：新增 `CodeSessionsWidgetReceiver`（`<receiver>` `26 → 27`）、`14` 个小组件与状态图标资源（日/夜 WebP 预览、`code_sessions_appwidget_info.xml`、`claude_code_logotype`、`6` 个状态图标）、`claudeai_code_sessions_widget_enabled` 与 `LaunchOption`/`OfferedRuntime` 运行位置选择；新增 `SettingsAppScreen.PasskeysScreen`（`claudeai.placid_anvil.entry_passkey.step`），补齐创建/删除/重置保存登录流程并收窄至 Google 或 1Password；落地 `CorbelProjectSetupProposal`、`CorbelDecisionCard` 与 `CorbelStarterPrompts` proto。
- **后台代理消息化、组织管控、提醒、通知音效与多窗口增强**：新增 `MessageBackgroundTask` / `claudeai_chat_background_agents`（整体撤下约 15 条旧 Cowork 任务列表文案），将云浏览器断开语义改为明确登出，新增组织管理个人环境提示、SQL/`.xlsm` MIME 支持、跟进提醒、组织邀请忽略、通知渠道音效选择（`keep`/`claude`/`phone`）、`NEW_WINDOW_OPENS_ON` 多窗口状态传递及新版启动画面（`splash_cover`/`splash_stacked`；base `+785.3` KB、`7` 个 DEX 净增 `+728,756` B、类数 `+1,528`、`strings.xml` 去重值 `+118 / −49`、旗标 `+39 / −20`、`cai_*` `+2 / −5`、`<uses-permission>` `67` 项不变）。

---

## 近期大版本基线：5.1231.0（2026-11-10，`4.x → 5.x`）

核心亮点见 [claude/2026-11-10_5.1231.0.md](claude/2026-11-10_5.1231.0.md)，完整技术细节见 [full/claude/2026-11-10_5.1231.0.md](full/claude/2026-11-10_5.1231.0.md)。

- **内置浏览器支持安装 Chrome 扩展**：支持在内置浏览器中直接访问 Chrome 应用商店浏览、安装、管理与卸载扩展程序。
- **1Password 登录凭据自动填充**：支持在浏览器自动化操作中授权调用 1Password 完成账号自动填充。
- **交互式 3D Artifact 渲染与运行时升级**：Artifact 新增三维模型与场景渲染能力，支持加载 Cowork 插件，并完成桌面底层运行时大版本升级。
