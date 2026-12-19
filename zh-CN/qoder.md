# Qoder 最新版本改动

[English](../qoder.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](full/qoder.md)

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 70 个历史版本索引（桌面端 `mac`/`win`/`ubuntu` 最新 `0.6.11`、iOS 最新 `1.46.0`、Android 最新 `2.2.0`；`0.5.13` 至 `0.5.20` 之间的中间桌面版本、无官方 changelog 条目的 `0.6.0`、`0.6.3`–`0.6.5`、`0.6.7` 与 `0.6.10` 以及 Android `0.11.0` 从未入仓，Android `2.0.0` 仅覆盖 `0.11.0 → 2.0.0`）见 [qoder/README.md](qoder/README.md)。

## 最新桌面版本：0.6.11（macOS / Windows / Linux，2026-12-18）

核心亮点见 [qoder/2026-12-18_0.6.11.md](qoder/2026-12-18_0.6.11.md)，完整技术细节见 [full/qoder/2026-12-18_0.6.11.md](full/qoder/2026-12-18_0.6.11.md)。_（官方 changelog `2026-12-18` *"Custom Instructions and Sites in the Cloud"*；三端更新清单 `releaseDate` 为 macOS `2026-12-18T04:34:33.057Z` / Windows `04:45:58.088Z`［`latest.yml`］/ Linux `04:26:48.784Z`，三端共享构建提交 `129ce44bd8d15f038b50eeb23099e0a98e9921db`。覆盖 `releases/0.6.11/` 的 `0.6.9 → 0.6.11` 跨版本三端双包静态差分，跳过无官方 changelog 条目的 `0.6.10`［`2026-12-17`，仅记清单］；`.rpm` 仅记清单 SHA-256，macOS `x64`、Windows `arm64` 与 Linux `arm64` 未分析，NSIS 未反汇编，不涵盖 Android/iOS，未运行验证。）_

### 核心亮点

- **六大官方 Feature 全部静态命中**：**Custom Instructions**（`11` 条 `CUSTOM_INSTRUCTIONS_*` 码、`AGENTS.md` `×16`、设备/工作区双层 `24 KiB` 编辑面）；**Sites in the Cloud**（`CLOUD_INVALID_BROWSER_ANNOTATION` + `26` 条批注错误文案 + `plugin:sites:qoder_sites` MCP 白名单；`/sites` `0.6.9` 已有）；**Device Mentions**（`DEVICE_REFERENCES_*`、`2` 条遥测、takeover 引用 `17 → 31`）；**一键百炼授权**（`6` 条新 preload 通道 `byok:integration-*`、`byok.integrationAuth` 能力声明、`14` 条 `INTEGRATION_*` 码、SDK `byok_catalog_strict_errors_v1`/`byok_enterprise_multimodal`）；**企业代理认证**（三端 `proxy_tunnel.node`、Windows `qoder_proxy_curl.dll`、Linux `.deb` `Depends` 新增 `libcurl4 | libcurl4t64`、`NETWORK_PROXY_*` 码族换代支持 Negotiate/Digest/NTLMv2/Basic 与系统凭据存储）；**Qoder Bot 企业可信云电脑**（渲染层 `ClIt9L5o.js` 完整 UI 流程，服务端主导）。
- **官方优化、修复与证据边界**：强/中等证据覆盖 Agent 重命名任务与互发消息（`rename_chat_session`、`SendMessage` 部分进度协议、`--forward-subagent-text`）、Helper 添加本地文件夹工作区（`WORKSPACE_ROOT_*`、`workspace_creation_trust`）、跟进建议 Tab 接受（`SUPPORTS_PROMPT_SUGGESTION_APPEND`）、自定义模型切换失败报错、图片生成（`imageGen`/`image_understand`）、JPEG 校验（`validate_image_format`）与云任务上传（`NATIVE_HTTP_UPLOAD_*`）。移动端 Steer/Queue 桌面侧仅见 `default_dispatch_mode`；侧任务标签拖拽、Git 提交信息缺失（`daemon.record_ai_code_modification` 非该修复证据）与连续 `@` 丢提及**字符串级不可证**。
- **大型功能版包体、底层换代与未公告变化**：三端包体增 `+7.93`～`+10.44` MB（`electronMain.js +236,819` B、macOS `app.asar +1,017,141` B、preload IPC `+6/−0`、SQLite `167 === 167`、`exposeInMainWorld` `8 === 8`）。Electron 维持 `43.8.4`（macOS `Electron Framework` 收缩型重构建 `−1,137,216` B、`dock/cursor.node` 约 `3.6` 倍；Linux `Qoder` 主二进制连续三版零变化）；Agent SDK 升至 `1.0.63-alpha.8`、`qodercli` `1.1.112-hotfix.6`（解码串 `+200/−187`，OTEL 换 `ProtobufWriter`，模型下线提醒）、`cu-sdk` `2.0.0-dev.0`（配套 `qoder.computer-control` CU host wire 协议）、`browser-use-sdk` `0.5.0`、`sharp` `0.35.5`（`libvips` `8.18.7`）与 `semver` `7.8.6`。同期重做 MCP 托管认证码族（`−19/+3`），`qoder.canvas` 新增 `170+` 等轴示例，内置插件 `4/5` 换包（`office-xlsx` 第 14 次连换、`forge-team` 零变化），更新 `DeepSeek-V4.1-Flash` 文案（`-1017 → -1214`）并新增 `QODER_DISABLE_REMOTE_CAPABILITIES`。

---

## 最新 Android 版本：2.2.0（Android，2026-12-14）

核心亮点见 [qoder/2026-12-14_2.2.0.md](qoder/2026-12-14_2.2.0.md)，完整技术细节见 [full/qoder/2026-12-14_2.2.0.md](full/qoder/2026-12-14_2.2.0.md)。_（日期取自官方滚动 CDN `qoder.apk` HTTP `Last-Modified`：`2026-12-13 16:21:07` UTC / 北京时间 `2026-12-14 00:21:07`。官方移动端 changelog 仍停在 `0.11.0`［`2026-11-25`］未收录 `2.x`，Google Play 显示 `"Updated on Dec 13, 2026"` 与通用更新文案且不显示版本号。相邻双包纯静态差分 `2.1.0`［`versionCode` `78`］→ `2.2.0`［`versionCode` `81`］，`+708,733` B，跳过 `79`–`80`，同官方发布证书，权限与组件零变化，无正式功能回退；不涵盖桌面端与 iOS，未运行验证。）_

### 核心亮点

- **本地自动化完整管理与会话分组**：本版最大主功能（新增 `70+` 条 `automation.*` 文案、`3` 条接口与 `4` 对 DTO）——支持在移动端对桌面端本地自动化进行新建/编辑/启停/立即运行/删除，具备异步回执核对、乐观覆盖与 `local_automation.{tasks,runs}_synced` SSE 同步，新增每小时/隔周/年调度、独立/合并输出、四城市时区与首页会话分组（`RemoteLocalAutomationSessionGroupDTO`），并清理下线 `2.1.0` 遗留的 `11` 条 Debug/示例模拟数据文案（`automation.fixture*` / `automation.example_*`）。
- **远程设备删除、连接桌面端引导与云会话输入图片**：新增 `/api/v1/remote/devices/{device_id}/removals` 与旧版主机名删除接口（`DeviceRemovalReceipt` 含 `PENDING_CLOSE` 与 revision 冲突校验、`RemoteDevice.deviceSettingsContractVersion` 及远程控制设置/策略拒绝遥测族），新增连接桌面端引导流与插画 `desktop_connection_computer.png`（`710×444`，`9` 条文案），并新增云会话输入图片附件上传/预览/下载授权与远程文件配置接口（`/api/v1/qcloud/cloud-sessions/{attachment_operation}`、`.../input-images/{file_id}/download-url`、`/api/v1/remote/files/config`、`CloudInputImageConfig`/`Grant`、`X-QAS-Input-Image-Preview` 与挂载路径提示注入）。
- **企业屏幕水印、`QBot → Bot` 更名与模型下线提醒**：在 `SashMobilePolicy.watermark` 下新增 `MobileWatermarkPolicy`（`remote.mobile.watermark.*`，支持 `ACTIVITY`/`DIALOG`/`WINDOW` 层级、`DATE_CHANGED` 跨日刷新与 WebView 深浅背景自适应）；将 `35+` 条双语文案由 `QBot`/`Qbot` 统一更名为 **`Bot`**（新增 `qbot.settings_device_allowed`）并将 `4` 张授权引导 GIF 升级至 `1074×744`（`+371` KB）；`AvailableModelDTO` 新增 `retireAt` 与「即将下线 / Retiring」停用切换提示，配套 SSE 通知埋点与 VM 卡片延迟加载/恢复期只读缓存。

---

## 前序桌面版本：0.6.9（macOS / Windows / Linux，2026-12-11）

核心亮点见 [qoder/2026-12-11_0.6.9.md](qoder/2026-12-11_0.6.9.md)，完整技术细节见 [full/qoder/2026-12-11_0.6.9.md](full/qoder/2026-12-11_0.6.9.md)。_（官方 changelog `2026-12-11`「日常优化」/ *"Everyday Polish"*；三端更新清单 `releaseDate` 为 macOS `2026-12-11T11:20:16.395Z` / Windows `10:50:51.970Z`［`latest.yml`，`latest-win.yml` 返回 404］/ Linux `10:19:55.800Z`，三端共享构建提交 `66064d24f486b6aee69eeecd42dc839294620170`。覆盖 `releases/0.6.9/` 的严格相邻 `0.6.8 → 0.6.9` 三端双包静态差分；`.rpm` 仅记清单 SHA-256，macOS `x64`、Windows `arm64` 与 Linux `arm64` 未分析，NSIS 未反汇编，不涵盖 Android/iOS，未运行验证。）_

### 核心亮点

- **自定义团队模型修改自动生效与添加失败对话框内重试**：本版唯一实质功能簇——整体退役 BYOK 团队模型配置前台确认流（删 `catalogUpdate` i18n 子树约 `28` 键 / `47` 条中文文案、`BYOK_CATALOG_UPDATE_*` ×2 + `CATALOG_UPDATE_RESULT`、唯一删除的 preload 通道 `byok:catalog-update-resolve`、`desktopTeamModelUpdateChoices` 与 `byok_catalog_update_result`），改为后台静默加载（`BYOK background catalog load completed`），使团队模型名称/上下文长度修改自动生效。添加模型失败新增 `reloadProviders`（「重新加载」）重试按钮、强调保留现有配置的新 `status.error` 文案与 `BYOK user settings unavailable` 遥测，并补齐个人模型编辑/删除/可见性/换 Key 文案面。
- **官方修复与证据边界**：强静态证据覆盖「Cloud connection」标签语言修复（补齐 `settings.byok.cloudConnection`［`Cloud connection`/`云端连接`/`雲端連線`］与 `directConnection`）。主屏幕 `@` 菜单后台刷新闪烁修复**字符串级不可证**（除上述 `4` 条模型文案外渲染层文案零变化、项目选择组件逻辑一致、无新通道/新码，落点在混淆渲染代码层）。
- **轻量热修包体、Worker Windows MDM 直连 `advapi32.dll` 与运行时更新**：三端 `app.asar` 一致净缩 `−21.4` KB（`electronMain.js` 连续第二版收缩 `−10,590` B，逐字节复核确认 `__qoder_v62_*` 恢复体系完整保留；SQLite `167 === 167` 零变化；Linux `.deb` `+314` KB 纯为 FPM 重压缩差异，`Installed-Size −13` KB 且 `Qoder` 主二进制同哈希）。Electron 维持 `43.8.4`，Agent SDK 升至 `1.0.62-alpha.35`（带入 `METHOD_NOT_FOUND`），`qodercli` 升至 `1.1.107-hotfix.6`（`+7,495` B，`+4/−2` 解码串：Windows MDM 改为直连 `C:\Windows\System32\advapi32.dll` `RegGetValueW` 并细化报错 + 新增 `AGENT_SDK_DAEMON_IDLE_TIMEOUT_MS`），`qoder-office-xlsx` 在 macOS/Windows 完成第 13 次连换（Linux 未换）。

---

## 前序桌面版本：0.6.8（macOS / Windows / Linux，2026-12-10）

核心亮点见 [qoder/2026-12-10_0.6.8.md](qoder/2026-12-10_0.6.8.md)，完整技术细节见 [full/qoder/2026-12-10_0.6.8.md](full/qoder/2026-12-10_0.6.8.md)。_（官方 changelog `2026-12-10` *"PDF Editor"*；三端更新清单 `releaseDate` 为 macOS `2026-12-10T03:41:27.419Z` / Windows `03:51:16.899Z` / Linux `03:27:24.876Z`，三端共享构建提交 `4d193e84e40f85604b7deae4283767804c04584d`。覆盖 `releases/0.6.8/` 的 `0.6.6 → 0.6.8` 三端双包静态差分，跨过无官方 changelog 条目的 `0.6.7`；`.rpm` 仅记清单 SHA-256，macOS `x64`、Windows `arm64` 与 Linux `arm64` 未分析，NSIS 未反汇编，不涵盖 Android/iOS，未运行验证。）_

### 核心亮点

- **内置 PDF Editor 编辑器与 Prompt 润色落地**：在 `qoder.office`（`0.4.0`）内建完整三端 PDF 工具面（约 `+15` MB/端：`.pdf` 预览器、`pdf`/`pdf-draft` 双视图、`pdf-drafts` 会话资源、含 `20+` 工具的 `office-pdf` Agent SDK 插件、`4` 套 PDF 运行时、`pdfium.wasm` + `hb-subset.wasm`、`pdf.js` 与 `169` cmaps、打印字体及 `10` 条 `DOCUMENT_RENDER_*` 错误码）；Prompt polishing 由桩串升级为全生命周期实作（`agent:cancel-prompt-polish`、`7` 条 `PROMPT_POLISH_*` 错误码）。
- **知识库、QBot、修复落点与证据边界**：强静态证据覆盖知识库（`qoder.qmind` 置顶/总览/上传错误细分/**飞书 Drive 与 Wiki 接入**，`qoder.knowledge.wiki` `0.1.1` Wiki 与知识卡联合生成/更新总览/团队知识统计）、市场 Skill 安装按目录隔离修复（`market-skill-{path,entry-identity}`、`EXTENSION_SKILL_REPLACEMENT_CONFIRMATION_REQUIRED`）与 HarmonyOS 连接修复（`0.1.7-ohos-startup.2`、`NATIVE_PEER_*` 超时、`rc-failed-turn-{outbox,retries}`）。QBot 具部分强证据（`feedback:capture-qbot-context`、云电脑忙/结果未知码、`10` 套 hover 动画图集）；Excel 脏状态、Windows 远端 PPTX 草稿与工作区搜索仅间接/弱线索；项目与 Issue 引用、受管 SSH 及 SSH 安装更新无新增字符串级证据（疑落未分析的 `0.6.7`）。
- **未公告 `Qwen3.8-Omni-Flash`、本地凭据信封加密、Windows MDM 与主进程/原生瘦身**：`qoder-text` rev `12 → 13` 上架 **`Qwen3.8-Omni-Flash`**（`qmodel_38o`，服务端灰度）；主进程新增 AES-256-GCM 本地凭据信封加密（`LOCAL_CREDENTIAL_*` ×10）与本地自动化（`4` 迁移、`7` 错误码），并首次收缩（`electronMain.js` `−245` KB，退役 `12` 条 `NETWORK_PROXY_*` 与 `9` 条 `QBOT_*` 码）；`qoder.canvas` 收缩 `−7.21` MB，macOS `AoqClientSdk` 减半（`−11.18` MB，抵消 PDF 增量使 macOS 净减 `−5.04` MB，Win/Linux 增 `+13.7`～`+13.8` MB）且 `dock/cursor.node` 回收玻璃主题族（`−254` KB）。Worker（`qodercli` `1.1.107-hotfix.5`）新增 Windows MDM 策略（注册表 `REG_SZ` + `policy.json`），将 `persistent` 监视器重做为 30 分钟 deadline 封顶 + re-arm，升级 `cacheInterceptorV3 → V4`，明确 `AGENTS.md` 注入上限（`24 KiB`/文件、`32 KiB` 总量）并放开 musl Linux SSH 限制；Agent SDK `1.0.62-alpha.30`，`Electron Framework` 在 `43.8.4` 同版本号下重构建 `+1.14` MB。

---

## 前序桌面版本：0.6.6（macOS / Windows / Linux，2026-12-08）

核心亮点见 [qoder/2026-12-08_0.6.6.md](qoder/2026-12-08_0.6.6.md)，完整技术细节见 [full/qoder/2026-12-08_0.6.6.md](full/qoder/2026-12-08_0.6.6.md)。_（官方 changelog `2026-12-08` *"Cross-Device Collaboration and an Updated Built-in Browser"*；三端更新清单 `releaseDate` 为 macOS `2026-12-08T03:26:49.416Z` / Windows `03:03:35.555Z` / Linux `03:00:01.466Z`，三端共享构建提交 `79a444a9a8035eb3165002efbec363cc96ae56e7`。覆盖 `releases/0.6.6/` 的 `0.6.2 → 0.6.6` 三端双包静态差分，跨过无官方 changelog 条目的 `0.6.3`–`0.6.5`；`.rpm` 仅记清单 SHA-256，macOS `x64`、Windows `arm64` 与 Linux `arm64` 未分析，NSIS 未反汇编，不涵盖 Android/iOS，未运行验证。）_

### 核心亮点

- **内置浏览器平台化、macOS 8 浏览器登录态导入与云任务预览**：跨 `0.6.3`–`0.6.5` 的功能大版本（包体增 `+1.55`～`+4.23` MB，`electronMain.js` `+1.03` MB，SQLite `163 → 174`，preload IPC `+50`，错误码 `+160/−24`）。新增清理缓存、90 天搜索历史与下载管理（`17` 条 browser 通道、约 `60` 条 `BROWSER_*` 码、`5` 张迁移），macOS 独占 `browser_cookie_source.node` 支持 **8 款浏览器**登录态导入（Chrome/Edge/Brave/Arc/Comet/Vivaldi/Helium 经 Keychain PBKDF 解密 + Safari `binarycookies`），并新增云任务只读预览（`cloud-session:artifact-chunk-read` + 三端内置 `5.30` MB PDFium WASM 引擎替代外部 `poppler`）。
- **跨设备协作、远程设备设置、Side Dock/扩展/Skill 控制与修复边界**：强静态证据覆盖手机修改远程控制/保持唤醒（`DEVICE_SETTINGS_*` ×18、`allow_mobile_remote_control`、`REMOTE_CONTROL_POLICY_*`）、跨设备续聊与未 `@` 回复（`agent-input-publication-cancellation`）、扩展管理迁至侧栏（`PLUGIN_ICON_*` ×13）、Skill 三档控制（`INSTALLED_SKILL_INVOCATION_*` ×6）、macOS Side Dock 毛玻璃重做（`QoderDockFrostedHostView`）、知识中心滚动记忆/`gitWorker.mjs`/**RepoWiki-Flash**，以及 Word 刷新防丢修改（`docx-refresh`/回退 UI）与远端 Sites 诊断（`remoteManagement*`）。QBot 审批卡为文案重写；置顶同步与 SSH 重连仅弱线索；文件夹关联冲突与账单链接无新增字符串证据。
- **未公告双新模型（`MiniMax-M4` 与 `MiMo-V2.6-Pro`）、IM/企微入口、窗口控制与运行时升级**：`qoder-text` rev `8 → 12` 声明 **`MiniMax-M4`**（`mmodel_latest`）与 **`MiMo-V2.6-Pro`**（`xmodel`）并新增 `即将下线`（`retiring`）标签（服务端灰度）；内置疑似灰度 IM 频道/企业微信入口（`wecom.svg`）、Qoduck 7 部件重绘 SVG、窗口置顶与跨屏移动（`window:*` ×4）、Issue/Team 停止回执协议，并删除 `24` 条旧 Application SDK 错误码。Electron 维持 `43.8.4`；Agent SDK `1.0.62-alpha.19 → alpha.26`（`get_skills_dialog`、MCP 资源订阅）、`qodercli` `1.1.96-hotfix.11 → 1.1.102-hotfix.6`（worker 解码串 `+989/−813`）、`@ali/qoder-collab-cli` `0.1.17` GA、`@ali/qoder-text-sdk` `0.10.0` 与 `@arms/rum-electron` `0.1.1-beta.2`。

---

## 前序 Android 版本：2.1.0（Android，2026-12-06）

核心亮点见 [qoder/2026-12-06_2.1.0.md](qoder/2026-12-06_2.1.0.md)，完整技术细节见 [full/qoder/2026-12-06_2.1.0.md](full/qoder/2026-12-06_2.1.0.md)。_（日期取自官方滚动 CDN `qoder.apk` HTTP `Last-Modified`：`2026-12-06 06:24:38` UTC / 北京时间 `2026-12-06 14:24:38`。官方移动端 changelog 仍停在 `0.11.0`［`2026-11-25`］未收录 `2.0.x`/`2.1.0`，Google Play 仅显示 `"Updated on Dec 5, 2026"` 且不再显示版本号，早于 `12-06` 构建的 `2.1.0`。相邻双包纯静态差分 `2.0.1`［`versionCode` `76`］→ `2.1.0`［`versionCode` `78`］，`+13,673` B，跳过 `77`，同官方发布证书，无功能回退；不涵盖桌面端与 iOS，未运行验证。）_

### 核心亮点

- **打磨/埋点版（文案束与接口全零变化）+ 新增 `AD_ID` 权限**：归档结构 `1,255 → 1,255`（`+0` / `−0` / 修改 `11`），4 份 `assets/dynamic-content/*.json` 逐字节一致、`resources.arsc` 无任何新文案、DEX `/api/` 路径（`104` 条）与 `features/qbot` DTO 类（`134` 个）零增删。唯一实质清单变化为新增 **`com.google.android.gms.permission.AD_ID`**（`<uses-permission>` `27 → 28`，组件零变化）。
- **SSE 代际清扫、目录/积分缓存复用与 QBot 工作区/前台抑制**：新增 SSE 连接清扫门控与云端拉取遥测（`sseConnectionSweepGate`、`sse_connection_sweep`、`reconnect_full`、`session_snapshot`、`cloudRouting`、`cloud_pull`/`cloud_retry`/`cloud_status`）；云环境目录、远程/旧版设备目录与积分活动列表引入代际刷新、请求合并与按龄缓存复用（`cloud_environment_catalog`、`remote_device_directory_reused`、`CreditCampaign list_coalesced`/`list_reused`、`CloudCreditsSubmitTracker`）；新增凭据世代设备绑定闩（`BindLatch`、`device_bind_skipped reason=generation_latch`）、QBot 工作区绑定生命周期遥测（`workspace_binding`）及跟进通知前台抑制（`followup_skipped reason=covered_by_foreground`）。
- **语音/首页埋点、置顶字段重构与图标/配色新增**：新增语音听写（`completedVoice`/`insertedVoice`/`onLoadMoreVoice`/`voicePage`）与首页输入条/弹窗埋点（`home_composer_surface`、`home_popup`），以 `audit_org_source` 接替 `organizationMode` 并新增 `userinfo_fallback`，`DateTaskListPinnedState` 字段由 `cloudOverview` 改为 `automation`，`qoder_icon_font.ttf` 新增 `hand2` 与 `shield-alert-line` 两字形，代码级主题色新增 `gloaming` 四档暮色标识。

---

## 前序桌面版本：0.6.2（macOS / Windows / Linux，2026-12-02）

核心亮点见 [qoder/2026-12-02_0.6.2.md](qoder/2026-12-02_0.6.2.md)，完整技术细节见 [full/qoder/2026-12-02_0.6.2.md](full/qoder/2026-12-02_0.6.2.md)。_（官方 changelog `2026-12-02` *"Everyday Polish"*；三端更新清单 `releaseDate` 为 macOS `2026-12-02T18:57:17.339Z` / Windows `18:45:33.171Z` / Linux `18:39:03.130Z`，三端共享构建提交 `8f86161f553848381244565b31db4ea6983fa8ca`。覆盖 `releases/0.6.2/` 的严格相邻 `0.6.1 → 0.6.2` 三端双包静态差分；`.rpm` 仅记清单 SHA-256，macOS `x64`、Windows `arm64` 与 Linux `arm64`/麒麟 ARM64 未分析，NSIS 未反汇编，不涵盖 Android/iOS，未运行验证。）_

### 核心亮点

- **Forge（Beta）快速交付、Remote SSH 单次密码缓存与 macOS Dock Liquid Glass**：热修/打磨型版本（包体仅 `+36`～`+478` KB，SQLite 迁移/IPC/preload API/内置扩展全部零变化）。三端更换 `qoder-forge-team-plugin` `0.2.6`（`−748` B），将 4 个角色 SOP 重写为低风险直进开发、最短路径交付与 `AskUserQuestion` 问询卡片；主进程新增 Remote SSH 单次密码认证缓存状态机（`Remote SSH password cache`、`passwordAttemptId`、`unverified-*`）；macOS `Resources/dock/cursor.node` 重建（`+54,336` B）新增 `DockThemeFamily`、`themeFamily`、`orbTint` 与 `viewDidMoveToWindow`。
- **官方修复与证据边界**：SSH 连接/通道受限服务器修复获新增多路复用 bootstrap 协议佐证（`SSH_BOOTSTRAP_PROTOCOL_INVALID`、`QODER_INPUT_<id>` heredoc 兼顾 GNU/BSD `base64`、`exec sh -s`）；Thin SSH 与受管 SSH 非 Git side task 仅弱线索；QBot 欢迎语语言匹配与首次未读分割线、QBot 附件重试、新本地任务终端中断/RC 完成及内置 Node.js MCP 启动均无新增字符串级静态证据。
- **未公告计费动作透传、Remote Runtime 强制 HTTPS 与运行时递增**：主进程在 `inputFailed` 新增 `billing.open_url` 双语动作透传及 `[REDACTED]` 遥测脱敏（与移动端 `2.0.1` 同期演化）；Remote Runtime 下载强制 HTTPS（`RUNTIME_MANIFEST_INVALID`、重写 `curl`/`wget` 探测与分阶段中继日志）；Agent SDK `1.0.62-alpha.14 → alpha.19`（`dist/` 仅版本号字面量变化）；`qodercli` `1.1.96-hotfix.10 → hotfix.11`，worker 解码字符串表 `13,966 === 13,966` 零语义差（仅密钥轮换 `8ZQMflORp0so` 与助手 `_$d1 → _$d` 改名）。

---

## 前序桌面版本：0.6.1（macOS / Windows / Linux，2026-12-01）

核心亮点见 [qoder/2026-12-01_0.6.1.md](qoder/2026-12-01_0.6.1.md)，完整技术细节见 [full/qoder/2026-12-01_0.6.1.md](full/qoder/2026-12-01_0.6.1.md)。_（官方 changelog 标题 `2026年12月1日` — `Qoder 0.6.1`：「QBot 云端搭档与 Forge 研发专家」/ *"QBot Cloud Companions and Forge Development Experts"*；三端更新清单 `releaseDate` 为 macOS `2026-12-01T06:46:42.762Z` / Windows `06:48:51.644Z` / Linux `06:33:53.771Z`，三端共享构建提交 `dcbbc677cd532225beb7e21b7a678692a9632b8f`。覆盖 `releases/0.6.1/` 的 `0.5.21 → 0.6.1` 三端双包静态差分，跨过 CDN 上无官方 changelog 条目的 `0.6.0`；`.rpm`、macOS `x64` 与 Linux `arm64`/麒麟 ARM64 未下载未分析，`Qoder-win-arm64-user.exe` 返回 404，NSIS 未反汇编，不涵盖 Android/iOS，未运行验证。）_

### 核心亮点

- **QBot 云端搭档与 Forge（Beta）研发专家**：两项旗舰功能均具强静态证据——QBot 新增 `/api/v1/qbot`、`/__qbot-avatar/`、`qoder://qbot` / `qoder://cloudpc/open`、`50+` 条 `QBOT_*` 错误码、3 张 SQLite 迁移、7 条 `qbot-*` 通道、`393` 条渲染层标识与 10 套角色 Working/Idle 动画 WebP；Forge（Beta）三端内置隐藏必装插件 `qoder-forge-team-plugin` `0.2.6`（5 角色 + 2 前端 Skill）、`forge:*` IPC、`35+` 条 `FORGE_*`/`TEAM_STAGE_*`/`LOCAL_FORGE_*` 错误码与 4 张 SQLite 迁移。
- **统一工作台、外置 Dock、Cursor 导入与默认回答风格**：移除 `workbench:product-mode-changed`、`toggleProductMode` 与 `mode:{coding,general}:*` / `settings.modeConfiguration.*`，新增 `externalDock.html`、6 条 `development-dock:*` IPC 及 macOS 独占 SwiftUI 毛玻璃原生模块 `Resources/dock/cursor.node`。另新增 Cursor 导入（`cursorMigrationMainService`、`cursor-capability:*`、读取 Cursor SQLite `ItemTable`）与新对话默认回答风格（`20261128-00-agent-response-style.sql`、`concise`/`detailed`）。
- **设置/Git/记忆优化、修复边界与未公告更新**：证实设置重分组（`+68 / −36`，`代码安全`）、Git 入口三档显示（自动/始终显示/隐藏）及按账号隔离与清云留本地（`qoder-memory-plugin` `0.1.4` 新增 `/api/v1/memories/delete`）；三条官方修复（Windows/麒麟 ARM64 启动、连续装插件卡死、内置浏览器自动审批/无效权限规则）因混淆与缺麒麟 ARM64 包仅具间接/弱线索或无新串证据。未公告项含 `bundle.json` 新增 `Step-5`（`jmodel`）、三端 Rust `@napi-rs/keyring`（导致 `app.asar` `+18.03`/`+19.42`/`+23.84` MB 分化）、macOS `Resources/bin/secure_input.node`、`ApplicationSdk` 日志、`collaboration-cli` `0.1.17-beta.4` 私密讨论、`qoder.sites` `sites-management`、后台 ANR 观测、Agent SDK `1.0.62-alpha.14` 与 `qodercli` `1.1.96-hotfix.10`。

---

## 前序 Android 版本：2.0.1（Android，2026-12-01）

核心亮点见 [qoder/2026-12-01_2.0.1.md](qoder/2026-12-01_2.0.1.md)，完整技术细节见 [full/qoder/2026-12-01_2.0.1.md](full/qoder/2026-12-01_2.0.1.md)。_（日期取自官方滚动 CDN `qoder.apk` HTTP `Last-Modified`：`2026-11-30 18:21:23` UTC / 北京时间 `2026-12-01 02:21:23`。官方移动端 changelog 仍停在 `0.11.0`［`2026-11-25`］且 Google Play 仍为 `0.11.0`，`2.0.x` 均无官方日志条目与 Play 上架。相邻双包纯静态差分 `2.0.0`［`versionCode` `75`］→ `2.0.1`［`versionCode` `76`］，`+40,209` B，同官方发布证书，无功能回退；不涵盖桌面端与 iOS，未运行验证。）_

### 核心亮点

- **QBot 付费确认与初始化计费闸门**：新增 `/api/v1/qbot/paid-confirmation`、4 个 `features/qbot` DTO/适配器类（`QbotPaidConfirmation`、`QbotInitializationBillingResponse` 及对应 Moshi 适配器）、初始化计费提醒与外跳计费页流转（`qbot.setup.billingReminder`/`billingWeb`、`open_billing_web`、`paid_confirmed`/`billing_error`）、额度校验标识（`cloud_computer_credits_insufficient`、`dedicated_credit_confirm_required`、`confirm_paid_credits`）、「继续」按钮文案（`qbot.initialize_continue`）及 `res/raw/qbot_billing_battery.svg` 插画。
- **Bot 数量上限与消息通知提示**：新增 `QbotBotCount`（`max_bots`/`total_bots`）、创建上限拦截（`reason=bot_limit`）与「Bot数量已达上限」文案；新增一次性「开启消息通知」提示（`qbot_notification_hint` 遥测与 `qbot.notification_hint.shown.v1`）及多语言通知字段 `messageI18n`/`lastMessagePreviewI18n`。
- **删除与访问范围语义反转及细节完善**：`qbot.settings_delete_message` 改写为仅删此 QBot/主对话/产物、不影响委派任务与其他 QBot 和云电脑（删除最后一个 QBot 才以 `qbot.settings_delete_last_bot_message` 警示云电脑同步释放并配「仍要删除」二次确认）；`qbot.settings_allowed` 由「QBot可以访问此设备」改写为「QBot 可以访问默认的云端环境」；另增「这里前往首页」引导条、`ic_qbot_activity_loading.xml`、`allowCloudArtifactExemption`、`<command-name>` 正则解析与 `LOCALE_CHANGED` 监听。

---

## 前序桌面版本：0.5.21（macOS / Windows / Linux，2026-11-27）

核心亮点见 [qoder/2026-11-27_0.5.21.md](qoder/2026-11-27_0.5.21.md)，完整技术细节见 [full/qoder/2026-11-27_0.5.21.md](full/qoder/2026-11-27_0.5.21.md)。_（官方 changelog 标题日期 `November 27, 2026` — 英文 *"Everyday Polish"*［无独立 `"Qoder 0.5.21"` 标题行，由 HTML 锚点 `id="0.5.21"` / `qoder-0521-everyday-polish`、中文「日常优化」、清单与包内版本绑定］；更新清单 `releaseDate` 为 macOS `2026-11-27T08:03:56.246Z` / Windows `08:14:31.290Z` / Linux `07:54:29.115Z`，三端构建提交同为 `eb36b7b303185facdb2ef70f0eaf9f8199b2c413`。覆盖相邻对 `0.5.20 → 0.5.21` 的 `releases/0.5.21/` macOS `arm64`、Windows `x64`、Linux `amd64` `.deb`；`.rpm` 仅记清单与 HEAD 散列、`Qoder-mac-x64.zip` 在 CDN 存在但未取未分析、`Qoder-win-arm64-user.exe` 返回 404、NSIS 未反汇编、不涵盖 Android/iOS、未运行验证。）_

### 核心亮点

- **新功能 — AppHub 连接器同步**：官方说明可将本地已授权的 Streamable HTTP 连接器同步上云，供云端 Agent 与自动化使用。从 macOS `arm64` 解包元数据独立核实：渲染层新增 `appHubError`、`loadingSyncSources`、`streamable_http`，主进程新增 `cloud-configuration:list-apphub-items`、`cloud-configuration:sync-apphub-vault` 及两条凭据链遥测串（`SDK JobToken callback failed`、`SDK JobToken callback returned no credential`）；云端同步执行本身未经运行验证。
- **改进与四项修复（静态无法核验）**：官方说明新增“改代理设置后登录页和 Settings 提示重跑网络诊断”及四项修复（云自动化编辑残留已删项/提前清空选择、设备时钟差误拒注册/配对/重连、系统代理下本机任务加载模型列表、Windows OpenSSH 主机校验失败）。`0.5.20` 与 `0.5.21` 的 worker 字符串表完全一致（`13,966 === 13,966`），且静态差分报告称无对应修复/提示新文案——五项均**静态无法核验**，未能在二进制中逐条证实。
- **运行时与热修包体**：Electron 保持 `43.8.4`；Agent SDK 升至 `1.0.62-alpha.10`，`qoderCliVersion` 升至 `1.1.96-hotfix.9`（依赖集合其余不变）。盘上复算体积差为 macOS `arm64` zip `−426` B、Windows `x64` `.exe` `−5,880` B、Windows `app.zip` `+8,652` B、Linux `amd64` `.deb` `+652,764` B；静态差分报告另记 `app.asar` `+13,300` B（`electronMain.js` `+9,814` B）与 `context-plugin`/`office-xlsx` 换包（未单独重新解包复现）。

---

## 前序 Android 版本：2.0.0（Android，2026-11-27）

核心亮点见 [qoder/2026-11-27_2.0.0.md](qoder/2026-11-27_2.0.0.md)，完整技术细节见 [full/qoder/2026-11-27_2.0.0.md](full/qoder/2026-11-27_2.0.0.md)。_（日期取自官方滚动 CDN `qoder.apk` HTTP `Last-Modified`：`2026-11-27 14:44:05` UTC / 北京时间 `22:44:05`。官方移动端 changelog 停在 `0.11.0`［`2026-11-25`］、无 `2.0.0` 条目；Google Play 仍为 `0.11.0`，商店 `"Updated on Nov 27, 2026"` **不得**当作 `2.0.0` 上架日或发布日。中间版本 `0.11.0` 从未入仓，`0.10.0` **并非**本对基线——本篇仅覆盖 `0.11.0`［`versionCode` `73`］→ `2.0.0`［`versionCode` `75`］；跳过 `74` 与 `1.x` 属官方版本策略。纯双包静态差分，不涵盖 iOS，未运行验证。）_

### 核心亮点

- **QBot 助手形态（`features/qbot`、`31` 条 `/api/v1/qbot*` 路径与 `335` 条 `qbot.*` 文案）**：清单新增 `qbot`/`qbot_list`，DEX 新增 `31` 条 `/api/v1/qbot*` 路径（`0 → 31`）、`/signed-artifact-download` 与 `QBOT_ARTIFACT_*` 等事件码，动态文案新增 `335` 条 `qbot.*`（`2,220 → 2,572`），配套全套 `qbot_*` 资源、抽屉双模式图标、`artifact_file_icons.ttf` 与 Figma 连接器 SVG（`qbot_connector_figma*.svg`）。`2.0.0` DEX **未检出 `streamable_http`**。
- **生物识别与本机远程控制授权（`USE_BIOMETRIC`）**：`AndroidManifest.xml` 新增 `android.permission.USE_BIOMETRIC`，配套 `device_management.remote_control.*` 认证说明（`允许 Qoder Mobile 远程控制此设备`）、`使用锁屏密码` 与运行期间 `保持此设备唤醒` 文案。
- **QBot 定时任务、自动化运行接口与引导动效**：新增 QBot `schedules`（含 `pause`/`unpause`）、`/api/v1/qcloud/cloud-automation-runs`、`/api/v1/remote/automations` 与 `/api/v1/remote/automation-runs`（其余不少 `qcloud`/`remote` 路径如 `/api/v1/qcloud/cloud-automations` 在 `0.11.0` 已存在），以及 `automation_history_empty_pendulum.webp` 和 `home_connect_editor_{en,zh}_{dark,light}.gif`。

---

## 前序桌面版本：0.5.20（macOS / Windows / Linux，2026-11-25）

核心亮点见 [qoder/2026-11-25_0.5.20.md](qoder/2026-11-25_0.5.20.md)，完整技术细节见 [full/qoder/2026-11-25_0.5.20.md](full/qoder/2026-11-25_0.5.20.md)。_（官方标题日期 `November 25, 2026` — "Cross-Device Collaboration and Cloud Tasks"；三端更新清单 `releaseDate` 为 macOS `2026-11-25T14:26:16.356Z` / Windows `14:34:35.952Z` / Linux `14:13:26.874Z`。中间桌面版本 `0.5.14` 与 `0.5.16`–`0.5.19` 尚未入仓，`0.5.13` **并非**本对基线——本篇仅覆盖 `0.5.18 → 0.5.20` 静态对比，并刻意跨过无官方 changelog 条目、未下载未分析的 `0.5.19`。macOS `arm64` 全量静态分析；Windows `x64` `exe`+`app.zip` 与 Linux `amd64` `.deb` 核验包体积/SHA-256，内部文件账与 Authenticode 核验沿用静态拆包记录、未在此重解包，NSIS 未反汇编，`.rpm` 仅记清单 SHA-256；未覆盖 macOS `x64`、Windows `arm64`、Android、iOS；未运行验证。）_

### 核心亮点

- **云端任务、跨设备协作与本地任务恢复**：官方说明引入桌面端云端任务、从已连接设备工作区下载文件及按权限管理自动化、退出/更新后恢复未完成本地任务。静态差分证实新增 `14` 条 `cloud-session:*` IPC、`automations.*` IPC 与 `+6` 条 `AUTOMATION_TASK_*` 错误码（`2 → 8`）、`19` 条 `automationPeer.*` 渲染键、`automations.read.v1`/`manage.v1`、`chatSession.fileDownload.*` / `Resources/runtime/file-transfer.cjs`，以及 `chat-session-recovery:*` / `.recoveryPhase` / `20261119-00-chat-session-restart-resumption.sql`（云端与跨设备均依赖服务端，未动态验证）。
- **受管设备登录限制、归档按组操作、超大字体与 125% 缩放**：官方说明支持企业管理员限制受管设备仅用批准组织企业账号登录、归档本地任务按组恢复/删除（搜索结果批量删除仅影响匹配项）、超大字体与 `125%` 独立缩放。静态证实新增 `auth.deviceAccountBlocked.{confirm,description}`、`"Device account policy rejected the current login"`、`"Enterprise VPC sign-in"`、`restoreGroupTasks`/`archivedGroupMore`/`deleteArchiveSearchResults*`，以及 `fontSizeExtraLarge`/`uiScaleExtraLarge` 入口串（未见明文排版参数，企业策略依赖服务端）。
- **问题修复与未公告运行时/扩展改动**：官方修复涵盖数据目录迁移后插件安装失败及受限 Windows 插件后台服务无法启动（仅局部/间接静态线索：worker 归档安全校验、`pluginHost.js` `+1,487` B、移除 `WindowsPluginJob.cs`/`windows-job.ps1`，无法逐条归因）、后台断线阻塞下一轮自动化（`20261121-00-automation-run-retry-count.sql` 与 `20261121-01-automation-manual-pending-index.sql`）、有效模型无法开始会话（仅间接登出/重选提示）与 Remote Control 消息乱序（`20261123-01-async-question-order-clock` 与 `.messageOrder`）。未公告改动包括 Electron 维持 `43.8.4`、`qodercli` 跨 minor 升至 `1.1.96-hotfix.8`（`−826,457` B）、Agent SDK `1.0.62-alpha.9`、`qoder.knowledge.center` 拆为 `qoder.knowledge.wiki` + `qoder.qmind`、`@ali/qoder-text-sdk` `0.5.2`、`@qoder-space/in-app-browser`、Qwen 登录文案、`statusline` 提示拆分及应用图标刷新。

---

## 更早入仓桌面版本：0.5.13（macOS，2026-11-16）

核心亮点见 [qoder/2026-11-16_0.5.13.md](qoder/2026-11-16_0.5.13.md)，完整技术细节见 [full/qoder/2026-11-16_0.5.13.md](full/qoder/2026-11-16_0.5.13.md)。_（发布日期依据更新清单 `0.5.13.yml` 的 `releaseDate: 2026-11-16T13:05:09.530Z`；仅基于官方 macOS `arm64` 双包 `0.5.12 → 0.5.13` 静态解包对比，未逆向 Windows 与 Linux 安装包，未运行被测程序。）_

### 核心亮点

- **渲染层 `ApplicationTransport` 触及 64 订阅上限时等待在途释放再复检**：`BHeyMntc.js` 保持单连接 `64` 订阅上限不变（未取消上限），触顶时先等待 `releaseRequested` 在途订阅释放（`waitForReleases`）并复检，仍超限才抛 `APPLICATION_RATE_LIMITED`，同时新增 30 秒节流的 `"Application subscription limit reached"` 诊断日志；对应官方“频繁切任务或通知积压后任务打不开”修复属静态行为推断，未经动态运行验证。
- **Worker 解码字符串表新增 6 条 Bash 风险自评与本地 Auto 审批词条（`14,169 → 14,175`）**：`qoder-worker-runtime.obf.mjs` 新增审批评估边界提示词、涵盖嵌套 Shell 的 Bash 风险自评指令，以及 `Bash risk input`、`First local Auto gate reason`、`First matching Auto blacklist rule identifier`、`Local Auto approval policy version` 四条遥测/字段说明——仅证明提示词与说明文本变化，不单独证明审批策略已在运行期生效。
- **Agent SDK `1.0.60-alpha.62`、`qodercli` `1.1.86-hotfix.5.2` 与官方其余说明分层对照**：`@qoder-ai/qoder-agent-sdk` / `@qoder-ai/qoder-cn-agent-sdk` 升至 `1.0.60-alpha.62`、`qoderCliVersion` 升至 `1.1.86-hotfix.5.2`（Electron `43.8.4`），并重建 `qoder-office-xlsx` 的 `xlsx-sidecar`；官方其余五项说明中，设备信息慢导致活动通知超时仅具间接关联，subagent 模型配置、`context-limit` 压缩恢复识别、切模型后用量计算及 fork/恢复压缩消息链接未找到新本地静态证据（不等于功能不存在）。

---

## 更早入仓 Android 版本：0.10.0（Android，2026-11-15）

核心亮点见 [qoder/2026-11-15_0.10.0.md](qoder/2026-11-15_0.10.0.md)，完整技术细节见 [full/qoder/2026-11-15_0.10.0.md](full/qoder/2026-11-15_0.10.0.md)。_（Google Play 显示日期 `2026-11-15`，精确发布时刻未公开；官方 CDN `qoder.apk` `Last-Modified`：`2026-11-15 10:56:40` UTC。基于 APKPure Play-split XAPK `0.9.0`（`versionCode` `67`）与官方单体 APK `0.10.0`（`versionCode` `70`）静态对比；不涵盖 iOS，未安装运行，且 `lib/`/`res/` 与签名证书差异受跨渠道/跨形态限制。）_

### 核心亮点

- **权益中心活动模型扩充与混合 WebView 桥**：在 `0.9.0` 已含 `ChannelValidity` 与 `UserPlanResponse` 的基础上，扩充 11 组 `features/credits` 活动/奖励/领取模型、新增 `assets/qoder_web_fetch.js`（`window.qoderBenefits` 原生请求桥）及“套餐与用量”“权益中心”抽屉与设置文案。
- **模型管理文案与 `ModelManagementValue` 模型（含预览/模拟提示）**：新增 `ModelManagementValue` 与 23 条 `composer.model_management.*` 文案（思考开关、6 档思考强度与上下文窗口），同时包含 `"模型管理（预览）"`、`"仅预览，不会修改 Desktop 配置。"` 与 `"模拟成功/部分成功/失败"` 词条（线上持久化范围未经动态验证）。
- **首页引导图清理、导航抽屉与 OTLP 技术批处理接口**：移除首页引导图 `ic_home_all_tasks_guidance(.dark).png`，新增空状态、导航抽屉（定时任务/已归档/设备管理/邀请好友）、远程控制、语音输入与“智能眼镜/主题”设置文案，并在既有 `OtlpTelemetryClient` 上新增 `exportTechnicalBatch`、`TechnicalSnapshot`、`TechnicalEvent` 与 `recordScrollWindow`。

---

## 前序桌面版本：0.5.12（macOS，2026-11-14）

核心亮点见 [qoder/2026-11-14_0.5.12.md](qoder/2026-11-14_0.5.12.md)，完整技术细节见 [full/qoder/2026-11-14_0.5.12.md](full/qoder/2026-11-14_0.5.12.md)。_（仅基于官方 macOS `arm64` 双包 `0.5.11 → 0.5.12` 静态解包对比；未逆向 Windows 与 Linux 包，未做运行时动态验证。）_

### 核心亮点

- **会话恢复（`transcript.resume`）新增 4 条校验字符串（静态证据）**：内置 worker 运行时解密字符串表新增 `transcript.resume.invalid_file_snapshot_skipped`、`transcript.resume.invalid_replacements_skipped`、`transcript.resume.invalid_selected_message` 与 `Transcript resume failed: unsafe (`，构成对应官方“修复会话快照/内容替换记录异常导致对话中断”说明的静态字符串证据（运行期行为未经动态验证）。
- **Agent SDK 升至 `1.0.60-alpha.50`、`qodercli` `1.1.86-hotfix.5` 与 `xlsx-sidecar` 重打包**：`@qoder-ai/qoder-agent-sdk` / `@qoder-ai/qoder-cn-agent-sdk` 由 `1.0.60-alpha.36` 升至 `1.0.60-alpha.50`，`qoderCliVersion` 及按需下载 OSS 模板由 `1.1.86-hotfix.4` 升至 `1.1.86-hotfix.5`（Electron `43.8.4`），并重编译打包 `qoder-office-xlsx` 中的 Rust `xlsx-sidecar`。
- **官方其余 4 项更新说明与本地静态证据分栏**：官方 `0.5.12` 列出的改进自动任务标题、文件变更预览 diff 摘要与增删行数、设备标识缺失初始化修复及自定义模型目录 `reasoning effort`/关闭 reasoning 识别四项，在本地 macOS `arm64` 包中未见新增静态差分（`app/out/renderer` 逐字节一致，既有 reasoning 校验提示在 `0.5.11` 与 `0.5.12` 两版中均已存在）；未检出本地新静态证据不等于不存在相关功能或修复。

---

## 近期架构基线：0.5.3（2026-11-02）

核心亮点见 [qoder/2026-11-02_0.5.3.md](qoder/2026-11-02_0.5.3.md)，完整技术细节见 [full/qoder/2026-11-02_0.5.3.md](full/qoder/2026-11-02_0.5.3.md)。

### 核心亮点

- **智能体编码工作台、Git Worktree 并行开发与多角色专家协同**：集成交互式终端、Plan 规划模式、目标（Goal）与定时任务编排、隔离式 Git Worktree 并行分支与会话分叉，并内置研究员、前后端开发、测试、UX 设计、代码审查与运维等多角色专家子代理协同。
- **跨本地/远程工作区语义检索、Repo Wiki 与 QMind 知识库**：自动为本地及 SSH/WSL 远程工作区建立语义代码索引，支持生成与可视化编辑项目 Repo Wiki 及架构知识卡片，并内置 QMind 知识笔记本（支持导入网页/本地文件与定时整理任务）。
- **Qoder Sites 全栈应用托管（数据库、云函数、对象存储与流量统计）**：支持构建并发布 `.qoder.site` 在线应用，提供受管 SQL 数据库表迁移与单行安全读写、Serverless 云函数日志诊断、对象存储、按邮箱/账号精细化访问权限控制及 24h/7d/30d 访问统计。
- **USB 连接 iOS 与 Android 真机自动化操控（Phone Use）**：支持在本机任务中自动发现、签名部署、实时预览并操控连接的 iPhone 与 Android 真机/模拟器，支持最多 20 步批处理手势编排，并在遇到人脸/指纹认证、验证码或密码输入时自动安全暂停交由人工接管。
- **桌面录制回放、外部浏览器连接器与 `0.5.3` 列表稳定性修复**：提供桌面自动操控与操作录制回放、Chrome/Edge 外部浏览器扩展连接、交互式 Canvas 可视化画布、PPTX/XLSX/CSV 原生办公预览、三级安全扫描开关及企业微信/钉钉机器人通道；同时在 `0.5.3` 中修复高频更新下工作区与近期任务列表卡在加载态的问题，以及部分历史会话缺失来源会话信息导致的任务列表加载失败。
