# Qoder 版本变更历史

[English](../../qoder/README.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](../full/qoder/README.md)

覆盖 Qoder 自 `1.24.1`（2026-07-16）至 `0.6.11` 桌面端（2026-12-18）/ `2.2.0` Android（2026-12-14）在 `mac`、`win`、`ubuntu`、`ios`、`android` 五端共 **70** 个版本条目的完整演进索引（含 **37** 个桌面/跨端版本与 **33** 个移动端独立版本；中间桌面版本 `0.5.14`、`0.5.16`–`0.5.19`、无官方 changelog 条目的 `0.6.0`、`0.6.3`–`0.6.5`、`0.6.7` 与 `0.6.10` 以及 Android `0.11.0` 从未入仓，Android `2.0.0` 仅覆盖 `0.11.0 → 2.0.0`）。

## 五端覆盖概览

| 平台 | 分发渠道 / 包名 | 收录版本数 | 版本范围 | 最新版本 |
|---|---|---|---|---|
| `mac` | macOS（`Qoder.app` 官方 CDN & Homebrew Cask） | 37 | `0.1.0` → `0.6.11` | [0.6.11](2026-12-18_0.6.11.md) |
| `win` | Windows（`Alibaba.Qoder` 官方安装包 & Winget） | 35 | `0.1.0` → `0.6.11` | [0.6.11](2026-12-18_0.6.11.md) |
| `ubuntu` | Ubuntu / Linux（`Qoder-linux-amd64.deb` 与 `.rpm` 官方源） | 35 | `0.1.0` → `0.6.11` | [0.6.11](2026-12-18_0.6.11.md) |
| `ios` | iOS App Store（`com.qoder.mobile` 国际版与 `com.qoder.app.cn` 国内版） | 27 | `1.24.1` → `1.46.0` | [1.46.0](2026-11-12_1.46.0.md) |
| `android` | Android（`com.qoder.mobile` 官方 APK CDN 与 Play） | 6 | `0.9.0` → `2.2.0` | [2.2.0](2026-12-14_2.2.0.md) |

## 桌面端版本索引（`mac` / `win` / `ubuntu`，最新 → 最早）

| 版本 | 覆盖平台 | 发布日期 | 核心亮点 |
|---|---|---|---|
| [0.6.11](2026-12-18_0.6.11.md) | `mac`、`win`、`ubuntu` | 2026-12-18 | 官方 `0.6.9 → 0.6.11` 三端静态差分（跨过无公告 `0.6.10`［`2026-12-17`］；*"Custom Instructions and Sites in the Cloud"*；包体 `+7.93`～`+10.44` MB，macOS `app.asar +1.02` MB，`electronMain.js +236.8` KB，SQLite `167 === 167`，preload IPC `+6/−0`）：**Custom Instructions**（`11` 条 `CUSTOM_INSTRUCTIONS_*` 码、`AGENTS.md` `×16`、设备/工作区双层 `24 KiB` 编辑面）、**Sites in the Cloud**（`CLOUD_INVALID_BROWSER_ANNOTATION`、`26` 条批注错误文案、`plugin:sites:qoder_sites` MCP 白名单；`/sites` `0.6.9` 已有）、**Device Mentions**（`DEVICE_REFERENCES_*`、`2` 条遥测、takeover `17 → 31`）、**一键百炼授权**（`6` 条 `byok:integration-*` preload 通道、`byok.integrationAuth`、`14` 条 `INTEGRATION_*` 码、SDK `byok_catalog_strict_errors_v1`/`byok_enterprise_multimodal`）、**Qoder Bot 企业可信云电脑**（渲染层 `ClIt9L5o.js` UI 流程）与**企业代理认证**（三端 `proxy_tunnel.node`、Win `qoder_proxy_curl.dll`、Linux `.deb` `Depends` 新增 `libcurl4 \| libcurl4t64`、`NETWORK_PROXY_*` `−8/+7` 支持 Negotiate/Digest/NTLMv2/Basic 与系统凭据存储）；优化/修复覆盖 `rename_chat_session`/`SendMessage`、`WORKSPACE_ROOT_*`、`SUPPORTS_PROMPT_SUGGESTION_APPEND`、模型切换报错、`imageGen`/`image_understand`、JPEG（`validate_image_format`）与 `NATIVE_HTTP_UPLOAD_*`（侧任务标签拖拽、Git 提交信息缺失与连续 `@` 丢提及静态不可证）；另含 Agent SDK `1.0.63-alpha.8`、`qodercli` `1.1.112-hotfix.6`（`+200/−187`，OTEL 换 `ProtobufWriter`）、`cu-sdk` `2.0.0-dev.0`（配套 `qoder.computer-control` CU host wire 协议）、`browser-use-sdk` `0.5.0`、`sharp` `0.35.5`（`libvips` `8.18.7`）、`semver` `7.8.6`、MCP 托管认证重做（`−19/+3`）、`qoder.canvas` 等轴示例、内置插件 `4/5` 换包（`office-xlsx` 第 14 次连换）、`DeepSeek-V4.1-Flash` `-1214` 文案、`QODER_DISABLE_REMOTE_CAPABILITIES`、macOS `Electron Framework −1.14` MB 与 `cursor.node` 约 `3.6` 倍，及 Linux `Qoder` 主二进制连续三版零变化 |
| [0.6.9](2026-12-11_0.6.9.md) | `mac`、`win`、`ubuntu` | 2026-12-11 | 官方 `0.6.8 → 0.6.9` 严格相邻三端静态差分（「日常优化」/ *"Everyday Polish"*；macOS zip `+11.6` KB / Win `.exe +11.1` KB / Linux `.deb +314` KB 属 FPM 重压缩差异，三端 `app.asar −21.4` KB，SQLite `167 === 167`，preload IPC `−1`）：整套退役 **BYOK 团队模型配置前台更新确认流**（`catalogUpdate` i18n 约 `28` 键 / `47` 条中文、`BYOK_CATALOG_UPDATE_*` ×2 + `CATALOG_UPDATE_RESULT`、唯一删除通道 `byok:catalog-update-resolve`、`desktopTeamModelUpdateChoices` / `byok_catalog_update_result`），改为后台静默加载（`BYOK background catalog load completed`），使团队模型名称/上下文长度修改自动生效；添加模型失败重试（`reloadProviders` + 明确保留现有配置的 `status.error` + `BYOK user settings unavailable` + 个人模型编辑/删除/可见性/换 Key 文案补齐）；「Cloud connection」标签修复（`settings.byok.cloudConnection` + `directConnection`）；主屏幕 `@` 菜单闪烁修复字符串级不可证；`electronMain.js` 连续第二版收缩（`−10,590` B，`__qoder_v62_*` 恢复体系完整保留）、worker `qodercli` `1.1.107-hotfix.6`（`+4/−2` 解码串：Windows MDM 直连 `advapi32.dll` `RegGetValueW` + `AGENT_SDK_DAEMON_IDLE_TIMEOUT_MS`）、Agent SDK `1.0.62-alpha.35`（`+METHOD_NOT_FOUND`）、`qoder-office-xlsx` 第 13 次连换（macOS/Win，Linux 未换）及 Windows 更新清单迁至 `latest.yml`（`latest-win.yml` 404） |
| [0.6.8](2026-12-10_0.6.8.md) | `mac`、`win`、`ubuntu` | 2026-12-10 | 官方 `0.6.6 → 0.6.8` 三端静态差分（跨过无公告 `0.6.7`；*"PDF Editor"*；Win `.exe +13.66` MB / Linux `.deb +13.84` MB / macOS zip `−5.04` MB，SQLite `199 → 208`、preload IPC `+7/−0`）：`qoder.office` 内建完整 **PDF Editor**（每端约 `+15` MB：`.pdf` 预览器、`pdf`/`pdf-draft` 双视图、含 `20+` 工具的 `office-pdf` Agent SDK 插件、`4` 套运行时、`pdfium.wasm`/`hb-subset.wasm`、`pdf.js` + `169` cmaps、打印字体、`DOCUMENT_RENDER_*` ×10）、**Prompt 润色**（`agent:cancel-prompt-polish`、`PROMPT_POLISH_*` ×7）、知识库（`qoder.qmind` 置顶/总览/**飞书 Drive 与 Wiki 接入**、`qoder.knowledge.wiki` `0.1.1` 联合生成/团队知识统计）、QBot（`feedback:capture-qbot-context`、云电脑忙/结果未知码、`10` 套 hover 动画图集）、市场 Skill 按目录隔离与 HarmonyOS 对端（`0.1.7-ohos-startup.2`、`NATIVE_PEER_*` 超时）修复，及未公告 **`Qwen3.8-Omni-Flash`**（`qmodel_38o`）、AES-256-GCM 本地凭据加密（`LOCAL_CREDENTIAL_*` ×10）、本地自动化（`4` 迁移、`7` 码）、Windows MDM 策略（注册表 `REG_SZ` + `policy.json`）、30 分钟 deadline 封顶 worker 监视器与 `cacheInterceptorV4`、`electronMain.js` 首次收缩（`−245` KB）、`qoder.canvas` `−7.21` MB、macOS `AoqClientSdk` `−11.18` MB 与 `cursor.node` `−254` KB、`Electron Framework` 同版本号重构建 `+1.14` MB、Agent SDK `1.0.62-alpha.30` 与 `qodercli` `1.1.107-hotfix.5`；项目/Issue 引用、受管 SSH 与 SSH 安装更新无新增字符串级证据（疑落 `0.6.7`） |
| [0.6.6](2026-12-08_0.6.6.md) | `mac`、`win`、`ubuntu` | 2026-12-08 | 官方 `0.6.2 → 0.6.6` 三端静态差分（跨过无公告 `0.6.3`–`0.6.5`；*"Cross-Device Collaboration and an Updated Built-in Browser"*；包体 `+1.55`～`+4.23` MB，SQLite `163 → 174`、preload IPC `+50`、错误码 `+160/−24`）：内置浏览器平台层（`17` 通道、约 `60` 条 `BROWSER_*`、`5` 张迁移、90 天历史/下载）+ macOS 独占 `browser_cookie_source.node`（`8` 浏览器 Keychain PBKDF/Safari 登录态导入）、云任务只读预览（`cloud-session:artifact-chunk-read`）、手机远程设备设置（`DEVICE_SETTINGS_*` ×18）、跨设备 Agent 续聊与未 `@` 回复（`agent-input-publication-cancellation`）、Side Dock 毛玻璃重做（`QoderDockFrostedHostView`）、扩展侧栏与 Skill 三档控制、Word 刷新恢复与远端 Sites 诊断，及未公告的三端内置 **`5.30` MB PDFium WASM 引擎**（替代 `poppler`）、**`MiniMax-M4`** 与 **`MiMo-V2.6-Pro`** + `即将下线` 标签、IM/企微入口、Qoduck 7 部件重绘、窗口置顶/跨屏移动、Issue 停止回执协议、删除 `24` 条旧 Application SDK 错误码、Agent SDK `1.0.62-alpha.26`、`qodercli` `1.1.102-hotfix.6`（`+989/−813`）与 `collab-cli` `0.1.17` GA；置顶同步与 SSH 重连仅弱线索，文件夹冲突与账单链接无新文案 |
| [0.6.2](2026-12-02_0.6.2.md) | `mac`、`win`、`ubuntu` | 2026-12-02 | 官方 `0.6.1 → 0.6.2` 三端静态差分（*"Everyday Polish"*；热修包体 `+36`～`+478` KB，SQLite/IPC/preload API/内置扩展零变化）：Forge（Beta）低风险直进开发与 `AskUserQuestion` 问询卡片（`qoder-forge-team-plugin` `0.2.6` 重写 4 个角色 SOP，`−748` B）、Remote SSH 同主机单次密码缓存（`Remote SSH password cache`、`passwordAttemptId`、`unverified-*` 状态机）、macOS Dock Liquid Glass 与主题色（`Resources/dock/cursor.node` `+54,336` B 新增 `DockThemeFamily`/`themeFamily`/`orbTint`/`viewDidMoveToWindow`）、连接/通道受限 SSH 服务器 bootstrap 多路复用（`SSH_BOOTSTRAP_PROTOCOL_INVALID`、`QODER_INPUT_<id>` heredoc、`exec sh -s`），及未公告 `billing.open_url` 透传与 `[REDACTED]` 脱敏、Remote Runtime 强制 HTTPS（`RUNTIME_MANIFEST_INVALID`）、Agent SDK `1.0.62-alpha.19`（`dist/` 仅版本号变化）与 `qodercli` `1.1.96-hotfix.11`（`13,966` 解码串零增删）；QBot 欢迎语/附件重试、新本地任务终端/RC、内置 Node MCP 与分割线快速设置均无新串证据，Thin SSH/side-task 仅弱线索 |
| [0.6.1](2026-12-01_0.6.1.md) | `mac`、`win`、`ubuntu` | 2026-12-01 | 官方 `0.5.21 → 0.6.1` 三端静态差分（跨过无公告的 `0.6.0`；「QBot 云端搭档与 Forge 研发专家」）：QBot 云端搭档（`/api/v1/qbot`、`50+` `QBOT_*` 错误码、10 套角色动画 WebP）、Forge（Beta）多专家研发（`qoder-forge-team-plugin` `0.2.6` 含 5 角色 + 2 前端 Skill、4 张迁移）、统一工作台与外置 Dock（移除模式切换，新增 `externalDock.html` 与 macOS `Resources/dock/cursor.node`）、Cursor 导入与默认回答风格、设置重分组（`+68/−36`、`代码安全`）、Git 入口三档显示、按账号记忆共享与清云留本地（`qoder-memory-plugin` `0.1.4`），以及未公告的 `Step-5`（`jmodel`）、Rust `@napi-rs/keyring`、macOS `secure_input.node`、`sites-management`、私密讨论、后台 ANR 与 SDK `1.0.62-alpha.14` / `qodercli` `1.1.96-hotfix.10`；三条官方修复仅具间接/弱线索或无新串证据 |
| [0.5.21](2026-11-27_0.5.21.md) | `mac`、`win`、`ubuntu` | 2026-11-27 | 官方 `0.5.20 → 0.5.21` 三端静态差分（「日常优化」/ "Everyday Polish"）：AppHub 连接器同步（Streamable HTTP 已授权连接器上云，静态核实 `appHubError`/`loadingSyncSources`/`streamable_http` 渲染层串、`cloud-configuration:{list-apphub-items,sync-apphub-vault}` 与 2 条 `SDK JobToken` 遥测）、Agent SDK `1.0.62-alpha.10` 与 `qodercli` `1.1.96-hotfix.9`（Electron `43.8.4`，worker 字符串表 `13,966` 条完全一致）；代理诊断重跑提示及四项官方修复（云自动化编辑、设备时钟差、系统代理模型列表、Windows OpenSSH 主机校验）均静态无法核验 |
| [0.5.20](2026-11-25_0.5.20.md) | `mac`、`win`、`ubuntu` | 2026-11-25 | 官方 `0.5.18 → 0.5.20` 三端静态差分（跨过未分析的 `0.5.19`；中间 `0.5.14`/`0.5.16`–`0.5.18` 尚未入仓）：桌面云端任务、跨设备协作（`automationPeer.*`、跨设备工作区文件下载、`automations.read.v1`/`manage.v1`）、退出/更新后本地任务恢复、受管设备企业账号登录限制、归档任务按组恢复/删除、超大字体与 `125%` 独立缩放入口、四项官方修复（含 Remote Control 顺序与自动化断线重试/索引，以及插件迁移/受限 Windows 局部线索），及未公告的 `qodercli` `1.1.96-hotfix.8`、`knowledge.center` 拆为 `wiki`+`qmind`、`@ali/qoder-text-sdk`、`@qoder-space/in-app-browser`、Qwen 登录文案与图标刷新 |
| [0.5.13](2026-11-16_0.5.13.md) | `mac` | 2026-11-16 | 官方 macOS `arm64` 双包静态差分（`0.5.12 → 0.5.13`）：`ApplicationTransport.subscribe` 在保持 `64` 订阅上限不变下新增等待 `releaseRequested` 在途释放再复检与 30 秒限频日志（对应切任务打不开属静态推断）、worker 解码表新增 6 条 Bash 风险自评与本地 Auto 审批提示词/说明（`14,169 → 14,175`）、Agent SDK `1.0.60-alpha.62` 与 `qodercli` `1.1.86-hotfix.5.2`、`xlsx-sidecar` 重建，并分层对照其余 5 项官方说明 |
| [0.5.12](2026-11-14_0.5.12.md) | `mac` | 2026-11-14 | 官方 macOS `arm64` 双包静态差分（`0.5.11 → 0.5.12`）：新增 4 条 `transcript.resume.*` 会话恢复校验字符串（静态证据）、Agent SDK 升至 `1.0.60-alpha.50` 与 `qodercli` `1.1.86-hotfix.5`、`qoder-office-xlsx` `xlsx-sidecar` 重编打包，并分栏对照其余 4 项无新本地静态证据的官方说明 |
| [0.5.7](2026-11-09_0.5.7.md) | `mac`、`win`、`ubuntu` | 2026-11-09 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.5.6](2026-11-06_0.5.6.md) | `mac`、`win`、`ubuntu` | 2026-11-06 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.5.5](2026-11-05_0.5.5.md) | `mac`、`win`、`ubuntu` | 2026-11-05 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.5.3](2026-11-02_0.5.3.md) | `mac`、`win`、`ubuntu` | 2026-11-02 | 独立智能体桌面工作台：集成 Git Worktree 并行开发、Plan/Experts 多代理编排、Repo Wiki 与 QMind 知识笔记本、Qoder Sites 全栈托管（数据库/云函数/存储）、iOS/Android 真机自动化操控、桌面录制回放与外部浏览器连接及企微/钉钉接入 |
| [0.5.2](2026-11-02_0.5.2.md) | `mac`、`win`、`ubuntu` | 2026-11-02 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.5.1](2026-10-30_0.5.1.md) | `mac`、`win`、`ubuntu` | 2026-10-30 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.4.11](2026-10-23_0.4.11.md) | `mac`、`win`、`ubuntu` | 2026-10-23 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.4.9](2026-10-22_0.4.9.md) | `mac`、`win`、`ubuntu` | 2026-10-22 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.4.8](2026-10-14_0.4.8.md) | `mac`、`win`、`ubuntu` | 2026-10-14 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.4.7](2026-10-14_0.4.7.md) | `mac`、`win`、`ubuntu` | 2026-10-14 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.4.4](2026-10-10_0.4.4.md) | `mac`、`win`、`ubuntu` | 2026-10-10 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.4.3](2026-09-24_0.4.3.md) | `mac`、`win`、`ubuntu` | 2026-09-24 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.4.2](2026-09-24_0.4.2.md) | `mac`、`win`、`ubuntu` | 2026-09-24 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.4.1](2026-09-23_0.4.1.md) | `mac`、`win`、`ubuntu` | 2026-09-23 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.3.4](2026-09-18_0.3.4.md) | `mac`、`win`、`ubuntu` | 2026-09-18 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.3.3](2026-09-18_0.3.3.md) | `mac`、`win`、`ubuntu` | 2026-09-18 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.2.5](2026-09-12_0.2.5.md) | `mac`、`win`、`ubuntu` | 2026-09-12 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.2.3](2026-09-10_0.2.3.md) | `mac`、`win`、`ubuntu` | 2026-09-10 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.2.2](2026-09-09_0.2.2.md) | `mac`、`win`、`ubuntu` | 2026-09-09 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.2.1](2026-09-08_0.2.1.md) | `mac`、`win`、`ubuntu` | 2026-09-08 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.1.8](2026-09-05_0.1.8.md) | `mac`、`win`、`ubuntu` | 2026-09-05 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.1.6](2026-09-03_0.1.6.md) | `mac`、`win`、`ubuntu` | 2026-09-03 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.1.4](2026-09-01_0.1.4.md) | `mac`、`win`、`ubuntu` | 2026-09-01 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.1.3](2026-08-31_0.1.3.md) | `mac`、`win`、`ubuntu` | 2026-08-31 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.1.2](2026-08-28_0.1.2.md) | `mac`、`win`、`ubuntu` | 2026-08-28 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.1.1](2026-08-27_0.1.1.md) | `mac`、`win`、`ubuntu` | 2026-08-27 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |
| [0.1.0](2026-08-27_0.1.0.md) | `mac`、`win`、`ubuntu` | 2026-08-27 | `TODO`（`mac`、`win`、`ubuntu`）— _核心亮点待补充_ |

## 移动端版本索引（`ios` / `android`，最新 → 最早）

| 版本 | 覆盖平台 | 发布日期 | 核心亮点 |
|---|---|---|---|
| [2.2.0](2026-12-14_2.2.0.md) | `android` | 2026-12-14 | 官方滚动 CDN 相邻双包静态差分（`2.1.0`（`78`）→ `2.2.0`（`81`），`+708,733` B，跳过 `79`–`80`；官方移动端日志仍停在 `0.11.0`，Play 显示 `"Updated on Dec 13, 2026"` 与通用文案且无版本号；清单权限与组件零变化）：移动端**本地自动化完整管理与会话分组**（`70+` 条 `automation.*` 文案、`3` 条接口、`4` 对 DTO、异步回执核对、`local_automation.{tasks,runs}_synced` SSE、每小时/隔周/年调度、独立/合并输出，并下线 `11` 条 Debug/示例模拟数据文案）、**远程设备删除**（`/api/v1/remote/devices/{device_id}/removals`、`DeviceRemovalReceipt` 含 `PENDING_CLOSE`、远程控制设置/策略拒绝遥测）与**连接桌面端引导**（`desktop_connection_computer.png` `710×444`）、**云会话输入图片附件**与远程文件配置（`CloudInputImageConfig`/`Grant`、`X-QAS-Input-Image-Preview`、挂载路径提示注入）、**企业移动端屏幕水印**（`SashMobilePolicy.watermark` / `MobileWatermarkPolicy`、WebView 深浅背景自适应）、**`QBot → Bot` 全量文案更名**（`35+` 条 + `4` 张授权动图升至 `1074×744`，`+371` KB）、**模型即将下线提醒**（`AvailableModelDTO.retireAt`、「即将下线 / Retiring」标签）及 SSE 通知埋点与 VM 卡片延迟加载打磨 |
| [2.1.0](2026-12-06_2.1.0.md) | `android` | 2026-12-06 | 官方滚动 CDN 相邻双包静态差分（`2.0.1`（`76`）→ `2.1.0`（`78`），跳过 `77`；官方移动端日志仍停在 `0.11.0`，Play 仅显示 `"Updated on Dec 5, 2026"` 且无版本号）：打磨/埋点版（文案束与接口全零变化）；唯一实质清单变化新增 `com.google.android.gms.permission.AD_ID`（`27 → 28`）；新增 QBot 工作区绑定遥测（`workspace_binding`）、SSE 代际清扫与云端拉取（`sse_connection_sweep`/`cloud_pull`/`session_snapshot`）、云环境/设备目录与积分活动按龄复用及 `CloudCreditsSubmitTracker`、凭据世代设备绑定闩（`BindLatch`）、语音与首页输入条/弹窗埋点、跟进通知前台抑制（`followup_skipped`）、`audit_org_source`/`userinfo_fallback`、`DateTaskListPinnedState(automation=)`、`hand2`/`shield-alert-line` 两字形及 `gloaming` 主题色标识 |
| [2.0.1](2026-12-01_2.0.1.md) | `android` | 2026-12-01 | 官方滚动 CDN 相邻双包静态差分（`2.0.0`（`75`）→ `2.0.1`（`76`）；官方移动端日志与 Play 仍停留在 `0.11.0`）：QBot 付费确认与初始化计费闸门（`/api/v1/qbot/paid-confirmation`、`QbotPaidConfirmation`/`QbotInitializationBillingResponse`、`qbot_billing_battery.svg`）、Bot 数量上限（`bot_limit`）、一次性消息通知提示与 `messageI18n`/`lastMessagePreviewI18n`、两处文案语义反转（非最后一个 QBot 删除不影响委派任务/其他 QBot/云电脑并拆分最后一个警示+「仍要删除」；授权范围改写为「默认的云端环境」）及首页返回引导/加载动效/`allowCloudArtifactExemption`/`LOCALE_CHANGED` |
| [2.0.0](2026-11-27_2.0.0.md) | `android` | 2026-11-27 | 官方滚动 CDN 双包静态差分（`0.11.0`（`73`）→ `2.0.0`（`75`）；`0.11.0` 从未入仓；官方移动端日志停在 `0.11.0`、Play 仍为 `0.11.0`）：全新 QBot 助手（`features/qbot`、`31` 条 `/api/v1/qbot*` 路径、`335` 条 `qbot.*` 文案、抽屉双模式、`artifact_file_icons.ttf`、Figma 连接器 SVG）、新增 `USE_BIOMETRIC` 与 `device_management.remote_control.*` 远程控制授权/防休眠文案，以及 QBot 定时任务与自动化运行接口 |
| [0.10.0](2026-11-15_0.10.0.md) | `android` | 2026-11-15 | 跨渠道静态对比（`0.9.0`（`67`）→ `0.10.0`（`70`））：扩充既有 `features/credits` 权益中心模型并引入 `qoder_web_fetch.js` 桥、新增 `ModelManagementValue` 与思考强度/上下文文案（含预览/模拟提示）、精简首页引导与导航抽屉，并扩充 `OtlpTelemetryClient` 技术批处理遥测 API |
| [1.46.0](2026-11-12_1.46.0.md) | `ios` | 2026-11-12 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.45.1](2026-11-11_1.45.1.md) | `ios` | 2026-11-11 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.45.0](2026-11-09_1.45.0.md) | `ios` | 2026-11-09 | `TODO`（`ios`）— _核心亮点待补充_ |
| [0.9.0](2026-11-08_0.9.0.md) | `android` | 2026-11-08 | `TODO`（`android`）— _核心亮点待补充_ |
| [1.44.0](2026-11-03_1.44.0.md) | `ios` | 2026-11-03 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.43.1](2026-10-31_1.43.1.md) | `ios` | 2026-10-31 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.43.0](2026-10-29_1.43.0.md) | `ios` | 2026-10-29 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.42.1](2026-10-24_1.42.1.md) | `ios` | 2026-10-24 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.42.0](2026-10-21_1.42.0.md) | `ios` | 2026-10-21 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.41.0](2026-10-15_1.41.0.md) | `ios` | 2026-10-15 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.40.0](2026-09-30_1.40.0.md) | `ios` | 2026-09-30 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.39.0](2026-09-27_1.39.0.md) | `ios` | 2026-09-27 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.38.0](2026-09-20_1.38.0.md) | `ios` | 2026-09-20 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.37.0](2026-09-18_1.37.0.md) | `ios` | 2026-09-18 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.36.0](2026-09-10_1.36.0.md) | `ios` | 2026-09-10 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.35.0](2026-09-08_1.35.0.md) | `ios` | 2026-09-08 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.34.0](2026-09-05_1.34.0.md) | `ios` | 2026-09-05 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.33.0](2026-08-29_1.33.0.md) | `ios` | 2026-08-29 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.32.0](2026-08-25_1.32.0.md) | `ios` | 2026-08-25 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.31.0](2026-08-22_1.31.0.md) | `ios` | 2026-08-22 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.30.0](2026-08-17_1.30.0.md) | `ios` | 2026-08-17 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.29.0](2026-08-09_1.29.0.md) | `ios` | 2026-08-09 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.28.0](2026-08-05_1.28.0.md) | `ios` | 2026-08-05 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.27.0](2026-08-03_1.27.0.md) | `ios` | 2026-08-03 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.26.0](2026-07-31_1.26.0.md) | `ios` | 2026-07-31 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.25.2](2026-07-25_1.25.2.md) | `ios` | 2026-07-25 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.25.1](2026-07-24_1.25.1.md) | `ios` | 2026-07-24 | `TODO`（`ios`）— _核心亮点待补充_ |
| [1.24.1](2026-07-16_1.24.1.md) | `ios` | 2026-07-16 | `TODO`（`ios`）— _核心亮点待补充_ |
