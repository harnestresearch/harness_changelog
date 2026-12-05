# Claude 最新版本改动

[English](../../full/claude.md) | 简体中文 · [精简版 (Highlight)](../claude.md) | **完整详情 (Full Detail)**

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 543 个历史版本索引（桌面端 248 个 + 移动端 295 个）见 [claude/README.md](claude/README.md)。

## 最新桌面版本：18.35363.0（macOS / Windows，2026-12-03）

详细改动见 [claude/2026-12-03_18.35363.0.md](claude/2026-12-03_18.35363.0.md)。基于官方 macOS（`darwin-universal` `.zip`，`397,769,084` B，`−16,197,141` B，SHA-256 `82e00f3a…`，`329` 成员）与 Windows（`win32-x64` `.msix`，`322,239,124` B，`+3,580,657` B，SHA-256 `f7798c83…`，`173` 成员；`AppxSignature.p7x` 5 级 DigiCert G4 证书链与 `18.19841.1` 一致）严格对比 **`18.19841.1` → `18.35363.0`** 的静态差分（共享构建 ID `a0139420853e30026650186c4e4b89bcad9e6f90`；macOS `RELEASES.json` `pub_date` `2026-12-03T07:23:00.135Z` / 北京时间 `2026-12-03 15:23:00`；Windows `RELEASES` 北京时间 `2026-12-04 01:51:02`；**不含 Linux**，`2026-12-04` 实拉 APT 索引［共 `74` 个包］最高仍为 `18.19841.1`，`18.35363.0` `.deb` 尚未发布；未做 macOS `codesign` 信任链或 Windows Authenticode/BlockMap 全量验签，未运行包体）：

- **主进程全量重建、内置 Agent SDK `0.3.334 → 0.3.335` 与双端非对称 `.jsc` 缓存策略**：
  - Electron 维持 `45.4.1`（`Electron Framework` 仅 `11 / 105,382` 块落签名尾，Windows `app/version` 未变）；`app.asar` 全量重建（macOS `853 → 919` chunks，跨版内容哈希交集 `0`），macOS 因 `compile-cache/` 从 `1,144` 个 `.jsc`（`34.3 MB`）砍至 `10` 个（`18.2 MB`）而净减 **`−12.3 MB`**（`130.0 → 117.7 MB`），Windows 反向增长 **`+4.7 MB`**（`compile-cache/` `579 → 619`）。
  - 内嵌 CLI manifest 推进 `2.1.334 → 2.1.335`（`commit fe3dd25ac08756325bbf665f90ef57876334df49`）、`model-catalog` `6592 → 6730`、Agent SDK `0.3.334 → 0.3.335` 新增 `set_hook_idle` 与 `voice_call_talk` 控制子类型及 `3` 项 SDK 环境变量（`file-index-worker/sdk-*.js` `+1,355` B），`heavy-work-worker`（`+10.7 KB`）新增 X.509 名称约束校验（`excludedSubtrees`/`permittedSubtrees`）。`eipc` 维持 `29 → 29`，`CLAUDE_*` 环境变量集合差 `+72 / −1`（双端逐项一致，约 `45` 项属前端解析器内嵌用例），聚合 URL `1,487 → 1,495`（`+30 / −22`）。
- **双端同件 `ion-dist.asar`（`+2.97 MB`）、Google Maps 接入、Hub 移除与内置技能增强**：
  - `ion-dist.asar`（`224.4 → 227.4 MB`，SHA-256 `c70a3f95…`）接入 Google Maps/Places 栈（`maps.claudeusercontent.com`/`maps.googleapis.com`/`places.googleapis.com`/`react-google-maps`、`mapCardFrame-*.js` `1.16 MB`），整组移除 `claude_ai_hub_web_delivery` 第三方门控导入（`16 → 9`，含 `200+` preload 文件与 `2.41 MB` 主体），重建前端 Workers，并刷新 `en-US` `+2,464 / −1,665` 键（`49,012 → 49,811`：Compliance API、EDR、Artifact 文件操作审批、动态客户端注册、SSO/邮箱登录）。
  - 桌面端 `resources/i18n/`（`53/53`，`en-US` `+76 / −14`）新增 Remote Control（24h 屏幕接管）、Android 模拟器（`Add emulator`、`adb` 来源校验、Google SDK 许可）、macOS iOS 模拟器移除、改版 Code Mode 与 Drafts；`resources/bundled-skills/`（`+7.1 KB`）新增共享 `office/symbol_fonts.py` + `xlsx/scripts/symbol_rows.py` 并重写 `pdf/scripts/fill_pdf_form_with_annotations.py`（`+7,926` B，内嵌 Helvetica 度量表 + `pypdf FreeText`）；`design`/`slides` `SKILL.md` 新增不重复追问礼节。
- **原生与 Cowork 虚拟机大改（`claude-native-binding.node`、`cowork-svc.exe`、`smol-bin`）**：
  - `claude-native-binding.node`（Win `+3.38 MB` / macOS `+5.17 MB`，Rust）新增带背书内容寻址 `Tree*`（`TreeDedupe`/`TreeVouch`/`vouchFile`/`ShareBlocks`）、`CopyStore`/`CopyLinkedWorktree`、`CuAppPolicy.askThePage`、`ClaudePhantomCursor`、窗口类枚举及扩展 Win32/NT API；macOS 同步重建 `claude-ios-sim`（`+571 KB`）、`usernet.node`（`−2.41 MB`）、`swift_addon.node`（`+136 KB`）与 `computer_use.node`（`+33 KB`）。
  - `cowork-svc.exe`（`−1.24 MB`，Go）移除 802.11 `gopacket` 解析并新增 Hyper-V HCS/`HVSock`；`smol-bin` 虚拟机镜像（macOS `84%` / Win `65.9%` 4 KB 块重写）随 `coworkd` 大改接入 Upwind Security 包签名信任根、吊销/不信任根清单、Claude Code 最低版本拒绝、`ask-claude` Unix socket 与 `cgroup`/`hidefs` 过滤挂载。

---

## 上一桌面版本：18.19841.1（macOS / Windows，2026-12-02）

详细改动见 [claude/2026-12-02_18.19841.1.md](claude/2026-12-02_18.19841.1.md)。基于官方 macOS（`darwin-universal` `.zip`，`413,966,225` B，`−15,968` B，SHA-256 `dd349468…`，`329` 成员）与 Windows（`win32-x64` `.msix`，`318,658,467` B，`+28,274` B，SHA-256 `48ad303e…`，`173` 成员；`AppxSignature.p7x` 5 级 DigiCert G4 证书链与 `.0` 一致）严格对比 **`18.19841.0` → `18.19841.1`** 的静态差分（共享构建 ID `8de9990d09702d40816f7eba4cbf8cdb52d52f5b`；macOS `RELEASES.json` `pub_date` `2026-12-01T20:48:35.035Z` / 北京时间 `2026-12-02 04:48:35`；Windows `RELEASES` 北京时间 `2026-12-02 05:38:05`；距 `.0` 仅约 13.5 小时；**不含 Linux**，`2026-12-02` 实拉 APT 索引最高仍为 `6.28899.6`；未做 macOS `codesign` 信任链或 Windows Authenticode/BlockMap 全量验签，未运行包体）：

- **纯粹内置 Agent SDK（`0.3.332 → 0.3.334`）增量——Desktop 本体、前端与原生二进制零代码改动**：
  - Electron 维持 `45.4.1`，聚合 URL（`+0/−0`）、`eipc` 通道（`25`，`+0/−0`）与 Desktop 可用性 gate（`+0/−0`）零变化；全量 chunk 归一化后仅 `8 → 9` 个 chunk（双端尺寸逐一相同，合计 `+38.8 KB`）与 `file-index-worker/sdk-*.js` 存在语义变化，全部归属 `@anthropic-ai/claude-agent-sdk`；`8.1 MB` 主 bundle 仅 3 处元数据更新（`appVersion`、内嵌 Claude Code CLI manifest `2.1.332 → 2.1.334`［commit `7b0da60fc41d82a38e723aa53bafa6bb7905e1e3`］与 `model-catalog/v1` 快照续期 `6538 → 6592`）。
  - `ion-dist.asar`（`+3,059` B，SHA-256 `d09506eb…`）双端字节级同件且无前端 JS 与 `en-US.json` 改动（仅 `build-timestamp` 更新、2 处 3p-gated secret 轮换［chunk 内容逐字节相同］与 7 个非英语 locale 标点/措辞微调）；Windows `19` 个变动 PE（`16` 个去校验和与签名尾后 100% 逐字节相同、`claude.exe` 仅 `124` B 版本/完整性资源、`2` 件仅 `28` B 时间戳/PDB GUID）与 macOS `27` 件二进制（均 `+0` B，差异仅落签名尾）全部零代码变动。
- **内置 SDK `0.3.332 → 0.3.334` 语义增量与 AJV 剥离（`−94,839` B）**：
  - 安全与治理：macOS 受管 plist 校验（`devicePlistStdout`、`matchesDevicePlist`、`unvouchedPlistHasGoverned`）、鉴权拒收分类（`CLI_OWNED_BEARER_REJECTED`、`HEADERS_HELPER_AUTH_REJECTED`）、`tempdir_owner_mismatch` 与 `removeTreeByDescriptor`、独立 `1.7 KB` `git worktree list` helper（禁 `core.hooksPath`/`core.fsmonitor` 并防 macOS CLT 弹窗）及权限审批细粒度字段（`managedRulesOnly`、`planFloorAskOnly`、`protectedFile`）。
  - 协议与清理：移除 `CLAUDE_CODE_CCR_WORKER_SOCKET`（`externallyClocked`、`renewSocketForNewToken`）与 SDK 内 Windows PowerShell 预热等待池；新增 SSE 令牌拒收回退（`cli_sse_request_token_refused`）、Worker 400 限断、`ccr_thinking_row_park`、`getMcpStatus`/`decideHeldPeerMessage`/`setPeerDelivery`/`updateQueuedMessage`、trigger 动作常量与全量 `CLAUDE_*` 环境变量 **`+20 / −2`**（服务端 gate 默认态不可静态判定）；`file-index-worker/sdk-*.js` 剥离全部 `5` 项 `ajv`/`ajv-formats` 依赖（`952 → 857 KB`，**`−94,839` B**）。
- **内置 Office 技能（`agentSkillsRef` `1796081685 → 1796149837`）Windows 修复**：
  - `docx.skill`（`+67` B）、`pptx.skill`（`+94` B）、`xlsx.skill`（`+67` B）在 `scripts/office/validate.py` 新增非 UTF-8 `sys.stdout.reconfigure(errors="replace")`，并在 `scripts/office/validators/base.py` 与 `pptx/scripts/clean.py` 改用 `.as_posix()` 修复 Windows 反斜杠路径匹配。

---

## 最新 Android 版本：1.261202.19（Android，2026-12-03 Play / 2026-12-04 Uptodown）

详细改动见 [claude/2026-12-03_1.261202.19.md](claude/2026-12-03_1.261202.19.md)。基于两份已归档**第三方镜像**包体（`1.261201.19`［`versionCode` `26120119`］Aptoide 纯 base APK `68,345,523` B，SHA-256 `b4502c89…`，MD5 `733fb71071a67062828672143777e5cb` → `1.261202.19`［`versionCode` `26120219`］Uptodown Android 12L data-only Play 原签分包 XAPK `44,772,100` B / `42.7 MB`，SHA-256 `b89cde5c…`，与 `/android/download/1247716284-x` 逐字节一致；内层 base `com.anthropic.claude.apk` `69,133,581` B［`+788,058` B / `+769.6` KB］，SHA-256 `cd104b7c…`；Google Play 美区 `"Updated on: Dec 2, 2026"`，内嵌 unix `1796275967`［美西 `2026-12-02 21:32:47` / UTC `2026-12-03T05:32:47Z` / 北京时间 `2026-12-03 13:32:47`］；两侧均 `minSdk 32` / `7` DEX 且签名指纹 `305a1e8a…818b64a0` 与 `claude.ai/.well-known/assetlinks.json` 一致，同期该文件新列第二枚未使用指纹 `ED:0B:07:…:20:CB`；未做 `apksigner` 全量校验，不含 iOS/桌面端，未运行 APK）的只读静态差分：

- **打包、语音栈原生库重建与清单**：base APK `1,308 → 1,282` 条目（`+4 / −30`：轮换 `META-INF/services/{c45.g,c45.h,p65.b3,p66.b}`，移除 `26` 个 `claude_spark_*` 动画 drawable，`assets/cds_icon_symbols.ttf` `+4,412` B）；`resources.arsc` `799,292 → 799,808` B（`+516` B）；字体子集大改（`anthropic_serif.ttf` `−450,368` B、`anthropic_sans_italic.ttf` `−56,748` B、`anthropic_serif_italic.ttf` `+107,048` B）；`aboutlibraries.json`（`+29` B）将 `dd-sdk-android` 改名为 `dd-sdk-android (ported in part and changed)`；全部 `7` 个 DEX 重排净增 `+1,011,464` B（`classes3` `+777,988` B、`classes7` `+480,760` B［`570 → 1,051` KB］）；目标 XAPK 共 `30` 成员（`2` ABI + `5` 密度 + `22` 语言 split；因基线无 split 不做分包增删结论）。跨版本原生库比对（相对 `1.261130.19`）显示 4 个语音栈 `.so` 在双 ABI 同步重建（`arm64-v8a`：`libvoiceclient.so` `+83,432` B、`libanthropic_apm.so` `+31,808` B、`libanthropic_opus.so` `+8,696` B、`libvoice_io.so` `+8,392` B），终结此前连续六版零重建（`1.261123.19`–`1.261130.19`），其余 `6` 个 `.so` 逐字节一致。清单（`+232` B）：`65` 项 `<uses-permission>` 与 activity/service/receiver/provider 数量（`29/24/26/10`）不变；`<activity-alias>` `6 → 7` 新增非导出 `com.anthropic.claude.mainactivity.AppOnlyCheckedShare`。
- **全新「Dainty Nebula」gRPC 面、语音封存与 Code/Artifact 差分（DEX 池 `178,893 → 180,740`，过滤混淆后实义 `+5,017 / −3,896`；`strings.xml` 去重值 `+141 / −86`）**：新增 `anthropic.claudeai.daintynebula.v1.DaintyNebulaService`（`Aim`/`DraftPath`/`RevisePath`/`AnswerCheckIn`/`Coach`/`SuggestTopics`）+ `DaintyNebulaPlanService`（`GetPlan`/`SavePlan`/`PublishPlan`/`DeletePlan`/`TurnOffCheckIns`）、`/dainty-nebula?check-in=1` 与 `/mobile/dainty-nebula/?from=push&tap=`、`ServedWords`/`ServedCard` 及 4 枚旗标（`dainty` 计数 `0 → 24`）；新增 `VoiceClient.takeSentAudio`/`sealSentAudio`（`MAX_SENT_AUDIO_KEPT=8192`、`SENT_AUDIO_DIGEST_BYTES=32`、`STEP_SENT_AUDIO`、`getClientAudioSessionId`）+ `android_voice_uses_chat_permission_prompt`；新增 `GET v1/code/hosted-memory/status?control=v1`、`GET v1/code/sessions/{id}`、`ULTRACODE` 会话编辑维度 + `SessionExternalMetadata.ultracode_unavailable`、`MemoryAppsControl`（`/customize/memory/apps`）、`ArtifactInvitationsSignInOffer`、`claudeai_artifact_kept_copy`（`frame_kept_boot:<id>` 离线兜底）与更明确的云归档 / 30 天文件保留警告。
- **手机验证、Passkey 重写、ANR 观测、桌面小组件与旗标（`+58 / −11`）**：新增 Google Identity 电话号码提示（`IGetPhoneNumberHintIntentCallback`、3 条 `number_hint.*` 遥测）、`com.anthropic.claude.api.verification.*`、`ReportHiddenUntilPhoneVerified` 与 6 组多语言短信验证码正则；约 60 条 `strings.xml` 重写为 passkey 锁定保存登录模型（180 天过期、短信验证码前置）；新增 16 项 `anr_*` 字段、`SseKeepaliveWorker`（`process_keepalive:0/1`）、`android_tcp_no_delay`、`HubPermissionActionWorker` 凭证复核、`SignedOutAccountsCleaner` 细化、Google Play UPI 支付文案、`/android-widget-builder` 技能路由、PDF 软件渲染（`android_pdf_software_models`）与定时任务文案；移除 `11` 枚旗标、旧 `"private logins"` 文案、`"Auto-merge"` 与 GitHub PR 评审串，同时延续 `1.261130.19` 全部特性。

---

## 上一 Android 版本：1.261201.19（Android，2026-12-02 Play — 待补二进制差分）

完整核验与渠道取证见 [claude/2026-12-02_1.261201.19.md](claude/2026-12-02_1.261201.19.md)。**`阻塞 / 待补二进制差分`**（`1.261130.19` → `1.261201.19`；不涵盖 iOS、Desktop 与 Web；未执行二进制/DEX/资源差分，亦不伪造任何代码差异）：

- **Google Play 元数据与官方签名身份（`2026-12-03` 实测）**：Google Play 美区/日区（`hl=en&gl=us`、`gl=jp`）显示 `"Updated on: Dec 1, 2026"`，原始 HTML `AF_initDataCallback` 确证版本号 `1.261201.19`、SDK 载荷 `[[[37]],[[[26,"8.0"]]]]`、通用文案 `"Squashed some bugs and improved the overall experience. Yours, Claude"` 与精确时间戳 `[1796186561, 510000000]`（美西 `2026-12-01 20:42:41` / UTC `2026-12-02T04:42:41Z` / 北京时间 `2026-12-02 12:42:41`）；`claude.ai/.well-known/assetlinks.json` 官方签名指纹 `30:5A:1E:8A…8B:64:A0` 保持不变。
- **公开镜像全渠道核验与 Uptodown 逐字节排错**：Uptodown 仍停留在 `1.261130.19`；对其 12 月 3 日刷新的 Android 12L XAPK（`file-id 1247254338`、`/android/download/1247254338-x`、`41.28 MB`、SHA-256 `3d6f9a74…a1f1`、标 `"Matches the published version"`）离线核验，其内嵌 base `com.anthropic.claude.apk` SHA-256 为 `edf79a04…76a26d2`——**与 `1.261130.19` 逐字节完全相同**，体积与条目增长（`40.14 → 41.28 MB`，`26 → 34` 成员）仅因补齐 `8` 个语言分包（`fi`、`sv`、`mr`、`da`、`fil`、`tl`、`nb`、`ta`）。Malavida（`1.261130.19`）、Soft112（`1.261127.19`）、APKCombo（`1.261124.19`）均滞后；Aptoide API 返回 `APP-1`；APKMirror/APKPure 返回 Cloudflare 挑战且公开索引对 `com.anthropic.claude` 零命中；其余次级镜像无收录；非官方篡改 MOD 站（`claude-ai.apktodo.io`）已明确拒绝采用。
- **解阻条件**：基线 `1.261130.19`（`versionCode` `26113019`、`minSdk 32`/`targetSdk 37`）就绪，仅缺 `1.261201.19` 官方原签 APK/XAPK（距 Play 上架不足 21 小时，Uptodown 历史同步滞后约 1–3 天），待原签包（优先 Uptodown Android 12L 分包变体）公开归档后补齐静态差分。

---

## 近期主版本基线：5.1231.0（2026-11-10，`4.x → 5.x`）

详细改动见 [claude/2026-11-10_5.1231.0.md](claude/2026-11-10_5.1231.0.md)。

- **内置浏览器 Chrome 扩展生态**
  - 主进程新增 `extensionWindow.js`、`extensionWorker.js`、`webStorePage.js` 三个核心 Bundle，接入 `https://chromewebstore.google.com` 与 Google CRX 分发更新管线，支持在内置浏览器中直接浏览、校验并安装 Chrome 扩展。
- **扩展 Agentic 桥与 1Password 自动填充**
  - 新增 `extension-host:agentic-call` 桥接协议（`agenticMode.enable/disable`、`agenticAutofill.fillCredential`），原生支持 Claude for Chrome 扩展联动与 **1Password Agentic Autofill** 登录凭据自动填充授权。
- **Cowork 插件目录与 Three.js 3D Artifact 渲染**
  - 新增 `CLAUDE_CODE_USE_COWORK_PLUGINS`、`CLAUDE_CODE_PLUGIN_CACHE_DIR` 等插件目录控制项；Web UI（`ion-dist.asar`）引入完整 Three.js WebGL 渲染管线，支持 3D Artifact 渲染。
- **运行时升级**
  - **Electron 升级至 `45.2.1`**（自 `44.9.3` 升级）。
