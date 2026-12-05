# Claude 最新版本改动

[English](../claude.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](full/claude.md)

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 543 个历史版本索引（桌面端 248 个 + 移动端 295 个）见 [claude/README.md](claude/README.md)。

## 最新桌面版本：18.35363.0（macOS / Windows，2026-12-03）

核心亮点见 [claude/2026-12-03_18.35363.0.md](claude/2026-12-03_18.35363.0.md)，完整技术细节见 [full/claude/2026-12-03_18.35363.0.md](full/claude/2026-12-03_18.35363.0.md)。_（macOS `RELEASES.json` `pub_date` 北京时间 `2026-12-03 15:23:00` / `2026-12-03T07:23:00.135Z`；Windows `RELEASES` 源北京时间 `2026-12-04 01:51:02`；共享构建产物 ID `a0139420853e30026650186c4e4b89bcad9e6f90`；官方未发布更新说明。基于官方 macOS `darwin-universal` `.zip` 与 Windows `win32-x64` `.msix` 对 `18.19841.1 → 18.35363.0` 的静态对比。不含 Linux：`2026-12-04` 实拉官方 APT 索引［共 `74` 个包］最高仍为 `18.19841.1`，`18.35363.0` `.deb` 尚未发布。未执行 macOS `codesign` 信任链或 Windows Authenticode/BlockMap 全量验签，未运行任何包体，静态在场不代表已全量放量。）_

- **接入 Google Maps / Places 地图栈与 Web 前端大改**：接入 Google Maps/Places 栈（`maps.claudeusercontent.com`/`maps.googleapis.com`/`places.googleapis.com`/`react-google-maps`）与新地图卡片视图/Shortlist 深链，整组移除 `claude_ai_hub_web_delivery` 第三方门控导入（`200+` preload 文件），并交付大规模本地化更新（`en-US` `+2,464 / −1,665` 键至 `49,811`），覆盖 Compliance API、EDR 集成、Artifact 文件操作审批、Claude Slides 推荐、动态客户端注册及 SSO/邮箱登录。
- **Remote Control、模拟器管理、语音通话痕迹与技能增强**：新增桌面端 Remote Control 跨设备授权（手机/`claude.ai` 发起会话与最长 24 小时屏幕接管）、Android 模拟器添加与 Google SDK 许可/`adb` 来源校验、macOS iOS 模拟器移除（`claude-ios-sim` `+571 KB`）、改版实验性 Code Mode 与 Drafts 草稿流；推进内置 Agent SDK（`0.3.334 → 0.3.335`）、CLI 清单（`2.1.334 → 2.1.335`）与 `model-catalog`（`6592 → 6730`）并新增 `voice_call_talk`/`set_hook_idle` 子类型；内置 Office 技能新增 Symbol/Wingdings 字形还原脚本，PDF 表单填写脚本重写（`+7.9 KB`）。
- **原生与虚拟机层大改及 macOS 字节码缓存瘦身**：`claude-native-binding.node`（Win `+3.38 MB` / macOS `+5.17 MB`）新增带背书的 `Tree*` 内容寻址文件树、`CopyStore` 工作树拷贝、`ClaudePhantomCursor` 与窗口类枚举；`cowork-svc.exe`（`−1.24 MB`）与 `smol-bin` 虚拟机镜像（`coworkd`）新增 Upwind Security 包签名信任根、吊销/不信任根清单、X.509 名称约束校验与 Hyper-V `HVSock`（并移除 802.11 解析）；macOS 通过精简 `.jsc` 预热缓存（`1,144 → 10`）使 `app.asar` 缩减 `12.3 MB`，Electron 维持 `45.4.1`，权限与 IPC 通道零扩张。

---

## 上一桌面版本：18.19841.1（macOS / Windows，2026-12-02）

核心亮点见 [claude/2026-12-02_18.19841.1.md](claude/2026-12-02_18.19841.1.md)，完整技术细节见 [full/claude/2026-12-02_18.19841.1.md](full/claude/2026-12-02_18.19841.1.md)。_（macOS `RELEASES.json` `pub_date` 北京时间 `2026-12-02 04:48:35` / `2026-12-01T20:48:35.035Z`；Windows `RELEASES` 源北京时间 `2026-12-02 05:38:05`；共享构建产物 ID `8de9990d09702d40816f7eba4cbf8cdb52d52f5b`；距 `18.19841.0` 约 13.5 小时；官方未发布更新说明。基于官方 macOS `darwin-universal` `.zip` 与 Windows `win32-x64` `.msix` 对 `18.19841.0 → 18.19841.1` 的静态对比。不含 Linux：`2026-12-02` 实拉官方 APT 索引最高仍为 `6.28899.6`。未执行 macOS `codesign` 信任链或 Windows Authenticode/BlockMap 全量验签，未运行任何包体，静态在场不代表已全量放量。）_

- **内置 Agent SDK 与 CLI 增量推进（`0.3.332 → 0.3.334`），Desktop 本体与前端零功能改动**：将内置 `@anthropic-ai/claude-agent-sdk` 升级至 `0.3.334`、内嵌 Claude Code CLI 清单推进至 `2.1.334` 并例行续期 `model-catalog` 快照（`6538 → 6592`）；Electron 维持 `45.4.1`，客户端外壳、Web 前端、网络端点、IPC 通道、可用性 gate 与原生二进制均零功能代码变动。
- **安全治理、Git Worktree 与事件流加固**：强化 macOS 受管 plist 校验，细化鉴权拒收分类与权限审批上下文，新增临时目录属主校验与描述符递归删除防竞态风险，独立封装 `git worktree list`（禁 hooks/fsmonitor 并防 macOS CLT 弹窗），补充 SSE 令牌拒收回退与 Worker 400 限断，移除旧版 CCR worker socket 与 SDK 内 Windows PowerShell 预热池，并剥离文件索引 Worker 的全部 AJV 依赖（缩减约 `95 KB`）。
- **内置 Office 技能（`docx`、`pptx`、`xlsx`）三项 Windows 兼容修复**：修复非 UTF-8 标准输出编码异常（`validate.py`），并将主题校验（`validators/base.py`）与 PowerPoint 清理（`pptx/scripts/clean.py`）改用 POSIX 路径以解决 Windows 反斜杠匹配失效。

---

## 最新 Android 版本：1.261202.19（Android，2026-12-03 Play / 2026-12-04 Uptodown）

核心亮点见 [claude/2026-12-03_1.261202.19.md](claude/2026-12-03_1.261202.19.md)，完整技术细节见 [full/claude/2026-12-03_1.261202.19.md](full/claude/2026-12-03_1.261202.19.md)。_（Google Play 美区 `"Updated on"` 刷新为 `"Dec 2, 2026"`，内嵌 `AF_initDataCallback` 时间戳 `[1796275967, …]`［美西 `2026-12-02 21:32:47` / UTC `2026-12-03 05:32:47` / 北京时间 `2026-12-03 13:32:47`］，未发布版本专属官方说明。基于已归档**第三方镜像**包体严格对比 `1.261201.19` Aptoide 纯 base APK［`b4502c89…`，`minSdk 32`、`7` 个 DEX］→ `1.261202.19` Uptodown Android 12L Play 原签分包 XAPK［`b89cde5c…`，与 `/android/download/1247716284-x` 逐字节一致；base `cd104b7c…`，`minSdk 32`、`7` 个 DEX］；两版均由官方指纹 `305a1e8a…818b64a0` 签名并与 `claude.ai/.well-known/assetlinks.json` 匹配，同期该文件新列第二枚未使用指纹 `ED:0B:07:…:20:CB`。因基线无 split 不做分包集合增删结论，原生 `.so` 连续性相对 `1.261130.19` 跨版本核对。未做 `apksigner` 全量校验，不涵盖 iOS 与桌面端，未运行 APK，静态在场不代表已放量。）_

- **全新 "Dainty Nebula" gRPC 产品面与语音发送音频封存 + 原生栈重建**：新增客户端 gRPC 产品面（`DaintyNebulaService`：`Aim`/`DraftPath`/`RevisePath`/`AnswerCheckIn`/`Coach`/`SuggestTopics`；`DaintyNebulaPlanService`：`GetPlan`/`SavePlan`/`PublishPlan`/`DeletePlan`/`TurnOffCheckIns`；打卡深链、推送路由、`dainty` DEX 命中 `0 → 24`）；`VoiceClient` 新增 `takeSentAudio`/`sealSentAudio`（8,192 帧、32 字节摘要），并伴随 4 个语音栈 `.so` 原生库在双 ABI 同步重建（`libvoiceclient`/`libanthropic_apm`/`libanthropic_opus`/`libvoice_io`，相对 `1.261130.19`，终结连续六版零重建）。
- **Claude Code 托管记忆、记忆应用控制、`ULTRACODE` 追踪与离线 Artifact 副本**：新增 `GET v1/code/hosted-memory/status?control=v1` 与 `GET v1/code/sessions/{id}`，会话编辑维度扩展 `ULTRACODE` 并新增 `ultracode_unavailable`，引入 `MemoryAppsControl` 与 `/customize/memory/apps`，新增 `ArtifactInvitationsSignInOffer` 邀请登录门与 `claudeai_artifact_kept_copy` 离线兜底副本，细化云会话归档与 30 天文件保留警告。
- **手机验证号码提示、Passkey 保存登录重写、ANR 观测与资源清理**：补充 Google Identity 号码提示（`IGetPhoneNumberHintIntentCallback`、3 条遥测、6 组多语言短信验证码正则）与 `ReportHiddenUntilPhoneVerified`，将约 60 条 `strings.xml` 重写为 passkey 锁定保存登录模型（180 天过期、短信验证码前置），Manifest 新增 `AppOnlyCheckedShare` 别名（`6 → 7`），`dd-sdk-android` 切至内嵌移植版并新增 16 项 `anr_*` 字段，新增 `SseKeepaliveWorker`、`android_tcp_no_delay`、Google Play UPI 支付文案、`/android-widget-builder` 技能路由、PDF 软件渲染回退并移除 26 个 `claude_spark_*` 动画 drawable（base `+769.6` KB、7 DEX `+1,011,464` B、`strings.xml` 去重值 `+141 / −86`、`65` 项 `<uses-permission>` 不变）。

---

## 上一 Android 版本：1.261201.19（Android，2026-12-02 Play — 待补二进制差分）

状态摘要见 [claude/2026-12-02_1.261201.19.md](claude/2026-12-02_1.261201.19.md)，完整核验与渠道取证见 [full/claude/2026-12-02_1.261201.19.md](full/claude/2026-12-02_1.261201.19.md)。_（Google Play 美区/日区 `"Updated on"` 已刷新为 `"Dec 1, 2026"`，页面 `AF_initDataCallback` 载荷确证 `1.261201.19`、`targetSdk 37`、通用文案 `"Squashed some bugs and improved the overall experience. Yours, Claude"` 与 unix `1796186561`［美西 `2026-12-01 20:42:41` / UTC `2026-12-02 04:42:41` / 北京时间 `2026-12-02 12:42:41`］；`claude.ai/.well-known/assetlinks.json` 官方签名指纹 `30:5A:1E:8A…8B:64:A0` 未变。**截至 `2026-12-03` 因暂缺官方原签 APK/XAPK 而阻塞**：未执行二进制/DEX/资源差分，不伪造任何代码差异；不涵盖 iOS、Desktop 与 Web。）_

- **Google Play 上架已独立证真（北京时间 `2026-12-02 12:42:41`）**：实查 Google Play 页面元数据确认 `1.261201.19` 已发布（`targetSdk 37`，仅显示通用 bug 修复文案，无版本专属官方更新说明）。
- **全部可核验原签渠道尚未同步**：Uptodown 仍停在 `1.261130.19`（其 12 月 3 日刷新的 Android 12L XAPK `1247254338`［`41.28 MB`］经拉取并离线逐字节核验，内嵌 base `com.anthropic.claude.apk` 与 `1.261130.19` 逐字节完全相同，仅补齐 8 个语言分包）；Malavida（`1.261130.19`）、Soft112（`1.261127.19`）、APKCombo（`1.261124.19`）均滞后，Aptoide/APKMirror/APKPure 及其他次级镜像均未收录，非官方篡改 MOD 站已明确拒绝采用。
- **解阻条件**：待 Uptodown（优先 Android 12L 分包变体）或其他可核验公开渠道收录与 `assetlinks.json` 指纹一致的 `1.261201.19` 官方原签安装包后，再相对 `1.261130.19` 补全静态差分。

---

## 近期大版本基线：5.1231.0（2026-11-10，`4.x → 5.x`）

核心亮点见 [claude/2026-11-10_5.1231.0.md](claude/2026-11-10_5.1231.0.md)，完整技术细节见 [full/claude/2026-11-10_5.1231.0.md](full/claude/2026-11-10_5.1231.0.md)。

- **内置浏览器支持安装 Chrome 扩展**：支持在内置浏览器中直接访问 Chrome 应用商店浏览、安装、管理与卸载扩展程序。
- **1Password 登录凭据自动填充**：支持在浏览器自动化操作中授权调用 1Password 完成账号自动填充。
- **交互式 3D Artifact 渲染与运行时升级**：Artifact 新增三维模型与场景渲染能力，支持加载 Cowork 插件，并完成桌面底层运行时大版本升级。
