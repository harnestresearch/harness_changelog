# Qoder 版本变更历史

[English](../../../full/qoder/README.md) | 简体中文 · [精简版 (Highlight)](../../qoder/README.md) | **完整详情 (Full Detail)**

覆盖 Qoder 自 `1.24.1`（2026-07-16）至 `0.6.9` 桌面端（2026-12-11）/ `2.1.0` Android（2026-12-06）在 `mac`、`win`、`ubuntu`、`ios`、`android` 五端共 **68** 个版本条目的完整演进索引（含 **36** 个桌面/跨端版本与 **32** 个移动端独立版本；中间桌面版本 `0.5.14`、`0.5.16`–`0.5.19`、无官方 changelog 条目的 `0.6.0`、`0.6.3`–`0.6.5` 与 `0.6.7` 以及 Android `0.11.0` 从未入仓，Android `2.0.0` 仅覆盖 `0.11.0 → 2.0.0`）。

## 五端覆盖概览

| 平台 | 分发渠道 / 包名 | 收录版本数 | 版本范围 | 最新版本 |
|---|---|---|---|---|
| `mac` | macOS（`Qoder.app` 官方 CDN & Homebrew Cask） | 36 | `0.1.0` → `0.6.9` | [0.6.9](2026-12-11_0.6.9.md) |
| `win` | Windows（`Alibaba.Qoder` 官方安装包 & Winget） | 34 | `0.1.0` → `0.6.9` | [0.6.9](2026-12-11_0.6.9.md) |
| `ubuntu` | Ubuntu / Linux（`Qoder-linux-amd64.deb` 与 `.rpm` 官方源） | 34 | `0.1.0` → `0.6.9` | [0.6.9](2026-12-11_0.6.9.md) |
| `ios` | iOS App Store（`com.qoder.mobile` 国际版与 `com.qoder.app.cn` 国内版） | 27 | `1.24.1` → `1.46.0` | [1.46.0](2026-11-12_1.46.0.md) |
| `android` | Android（`com.qoder.mobile` 官方 APK CDN 与 Play） | 5 | `0.9.0` → `2.1.0` | [2.1.0](2026-12-06_2.1.0.md) |

## 桌面端版本索引（`mac` / `win` / `ubuntu`，最新 → 最早）

| 版本 | 覆盖平台 | 发布日期 | 核心变更摘要 |
|---|---|---|---|
| [0.6.9](2026-12-11_0.6.9.md) | `mac`、`win`、`ubuntu` | 2026-12-11 | 官方 `0.6.8 → 0.6.9` 相邻三端静态差分（Electron `43.8.4`，commit `66064d24f486b6aee69eeecd42dc839294620170`，「日常优化」/ *"Everyday Polish"*）：三端 `app.asar` `−21,412`/`−21,424`/`−21,413` B、`electronMain.js` 连续第二版收缩 `−10,590` B（`__qoder_v62_*` 恢复体系逐字节复核保留）、SQLite `167 === 167`、preload IPC `−1`（唯一删除 `byok:catalog-update-resolve`；`index.cjs −84` B / `mcpAppGuest.cjs −55` B）、主进程全口径 `UPPER_CASE` 码 `6,005 → 6,003`（`−3/+1`：`−BYOK_CATALOG_UPDATE_{CONFLICT,LIMIT_EXCEEDED}`、`−CATALOG_UPDATE_RESULT`、`+METHOD_NOT_FOUND`）；整套退役 BYOK 团队配置更新确认流（`catalogUpdate` 约 `28` 键 / `47` 条中文与 `11` 条英文、`desktopTeamModelUpdateChoices`、`byok_catalog_update_result`），新增 `BYOK background catalog load completed`、`BYOK user settings unavailable`、`reloadProviders`、明确保留现有配置的 `status.error`、个人 BYOK 编辑/删除/可见性/换 Key 文案及 `settings.byok.cloudConnection` + `directConnection`（`@` 菜单闪烁字符串级不可证）；渲染层主 bundle `BtyWvVtu.js → D3V2ty01.js`（`−4,082` B，`50` chunk 轮换）；Agent SDK `1.0.62-alpha.30 → alpha.35`、`qodercli` `1.1.107-hotfix.5 → hotfix.6`（`+7,495` B，`4dffe99f…`，`14,179 → 14,181`［`+4/−2`］，密钥 `JFFVKW7U3ttB`：`C:\Windows\System32\advapi32.dll` `RegGetValueW` MDM 直连 + `AGENT_SDK_DAEMON_IDLE_TIMEOUT_MS`）、`pdf-process.mjs` 同体积重建、`qoder-office-xlsx` 第 13 次连换（macOS `−433` B / Win `+1,034` B，Linux 沿用 `3cd9c90e…`）、Linux `.deb +314,068` B 属 FPM 重压缩（`data.tar` 仅 `6` 文件、`Installed-Size −13` KB、`Qoder` 主二进制同哈希）、Win `Qoder.exe` Authenticode `14,832` B 维持且更新清单由 `latest.yml` 提供（`latest-win.yml` 404） |
| [0.6.8](2026-12-10_0.6.8.md) | `mac`、`win`、`ubuntu` | 2026-12-10 | 官方 `0.6.6 → 0.6.8` 三端静态差分（Electron `43.8.4` 但本体重构建 `+1.14` MB，commit `4d193e84e40f85604b7deae4283767804c04584d`，跨过无公告 `0.6.7`）：三端 `app.asar` `+7.82` MB、`electronMain.js` 首次收缩 `−245,808` B（退役 `12` 条 `NETWORK_PROXY_*` 与 `9` 条 `QBOT_*` 码）、SQLite `199 → 208`（`+9`）、preload IPC `270 → 277`（`+7/−0`）、错误码 `4,691 → 4,626`（`+95/−160`，约 `130` 条库常量裁剪）；`qoder.office` `0.4.0` 内建完整 PDF Editor（约 `+14.9` MB/端：`.pdf` 预览器、`pdf`/`pdf-draft`、`office-pdf` Agent SDK 插件 `20+` 工具、`4` 套运行时、`pdfium.wasm` `4.63` MB + `hb-subset.wasm`、`pdf.js` + `169` cmaps、`pdfPrint/`、`DOCUMENT_RENDER_*` ×10）、Prompt polishing（`agent:cancel-prompt-polish`、`PROMPT_POLISH_*` ×7）、`qoder.qmind` 置顶/飞书 Drive-Wiki 与 `qoder.knowledge.wiki` `0.1.1` 联合生成/团队知识统计、`market-skill-{path,entry-identity}` + `folder_name IS NULL` SQL 隔离、HarmonyOS `0.1.7-ohos-startup.2` + `NATIVE_PEER_*` 超时 + `rc-failed-turn-{outbox,retries}`、`qoder-text` rev `12 → 13`（`Qwen3.8-Omni-Flash` `qmodel_38o` + `IMAGE_PROCESSING_FAILED`）、AES-256-GCM `LocalFileCredentialProtection`（`LOCAL_CREDENTIAL_*` ×10）、本地自动化（`4` 迁移、`LOCAL_AUTOMATION_*` ×7）、`qoder.canvas` `−7.21` MB、macOS `AoqClientSdk` `−11.18` MB 与 `dock/cursor.node` `−254,416` B、Agent SDK `1.0.62-alpha.30`、`qodercli` `1.1.107-hotfix.5`（`+70/−33`，密钥 `xXbeUvXQ6fdy`，30 分钟 deadline 封顶监视器、`cacheInterceptorV4`、Windows MDM `REG_SZ` + `policy.json`、`AGENTS.md` `24/32 KiB` 上限、放开 musl SSH）、`collab-cli` `0.1.18`、`crash-sdk` `0.2.9` + `crashBinding.cjs`、`@arms/rum-electron` `0.1.1-beta.3`、`context-plugin` `1.0.146` 与 `office-xlsx`（第 12 次连换，Linux 补换） |
| [0.6.6](2026-12-08_0.6.6.md) | `mac`、`win`、`ubuntu` | 2026-12-08 | 官方 `0.6.2 → 0.6.6` 三端静态差分（Electron `43.8.4`，commit `79a444a9a8035eb3165002efbec363cc96ae56e7`，跨过无公告 `0.6.3`–`0.6.5`）：`app.asar` `+2.54` MB（`electronMain.js` `+1.03` MB）、SQLite `163 → 174`（`+11`）、preload IPC `953 → 1,003`（`+50`）、错误码 `4,290 → 4,426`（`+160/−24`）；`17` 条 browser IPC + 约 `60` 条 `BROWSER_*` + macOS `browser_cookie_source.node`（`8` 浏览器）、三端 `5.30` MB `pdfium.esm.wasm` + `pdf-process.mjs`（替代 `poppler`）、`cloud-session:artifact-chunk-read`、`DEVICE_SETTINGS_*` ×18 + `REMOTE_CONTROL_POLICY_*`、`agent-input-publication-cancellation` + `ISSUE_STOP_*`/`ISSUE_TEAM_STOP_*`、`cursor.node` `QoderDockFrostedHostView`、`hosted_presentation_host.node` `QoderPIPAppearance`、`PLUGIN_ICON_*` ×13 与 `INSTALLED_SKILL_INVOCATION_*` ×6、`window:*` ×4（`always-on-top-set`/`move-to-adjacent-display`）、`qoder-text` rev `8 → 12`（`MiniMax-M4`/`MiMo-V2.6-Pro`/`retiring`）、`wecom.svg` IM 入口、删 `24` 条旧 Application SDK 错误码、`4` 插件换包（`forge-team` 零变化、`xlsx` Linux 未换）、`qoder.knowledge.wiki` `gitWorker.mjs` + RepoWiki-Flash、`qoder.office` `docx-refresh`/回退、`qoder.sites` `/sites/{id}/*` + `remoteManagement*`、Agent SDK `1.0.62-alpha.26`（`get_skills_dialog`/MCP 资源订阅）、`qodercli` `1.1.102-hotfix.6`（`+989/−813`，密钥 `tFL3vSf1H1sf`）、`collab-cli` `0.1.17` GA、`text-sdk` `0.10.0`、`@arms/rum-electron` `0.1.1-beta.2` |
| [0.6.2](2026-12-02_0.6.2.md) | `mac`、`win`、`ubuntu` | 2026-12-02 | 官方 `0.6.1 → 0.6.2` 三端静态差分（Electron `43.8.4`，commit `8f86161f553848381244565b31db4ea6983fa8ca`，*"Everyday Polish"*）：`app.asar` `+46,966`/`+47,066`/`+46,969` B（`electronMain.js` `+18,154` B），SQLite（`163`）/IPC（`207`）/preload API（`8`）/扩展（`13`）/`qoder-text`（`842` 键，rev `7 → 8`）全零变化；`qoder-forge-team-plugin 0.2.6` 三端换包（`−748` B，重写 4 个角色 SOP + `AskUserQuestion`），`qoder-office-xlsx` 仅 macOS/Windows 换包；macOS `Resources/dock/cursor.node` `+54,336` B（`DockThemeFamily`/`themeFamily`/`orbTint`/`viewDidMoveToWindow`）+ `externalDock.html` `data-surface="external-dock"`；Remote SSH 密码缓存（`onPasswordCacheEvent`/`passwordAttemptId`/`unverified-*`）与受限 SSH bootstrap（`SSH_BOOTSTRAP_PROTOCOL_INVALID`/`QODER_INPUT_<id>`/`exec sh -s`）；未公告 `billing.open_url` 透传（`[REDACTED]` 脱敏）、Remote Runtime 强制 HTTPS（`RUNTIME_MANIFEST_INVALID`，exit `38 → 45`）、Agent SDK `1.0.62-alpha.14 → alpha.19`（`dist/` 仅版本字面量差）与 `qodercli` `1.1.96-hotfix.11`（`−16,233` B 源于 `_$d1 → _$d` + 密钥 `8ZQMflORp0so`，`13,966 === 13,966` 零增删）；其余修复与 QBot 欢迎语静态不可证 |
| [0.6.1](2026-12-01_0.6.1.md) | `mac`、`win`、`ubuntu` | 2026-12-01 | 官方 `0.5.21 → 0.6.1` 三端静态差分（Electron `43.8.4`，commit `dcbbc677cd532225beb7e21b7a678692a9632b8f`，跨过无公告 `0.6.0`）：`app.asar` 增 `+18.03`/`+19.42`/`+23.84` MB（渲染资源 `+16.28` MB + `out/main/chunks/` 引入 Rust `@napi-rs/keyring`，Linux 含 `gnu`+`musl` 双份 `+6.34` MB）、preload IPC `+38/−1`、新增 `11` 张 SQLite 迁移（`152 → 163`）、QBot（`/api/v1/qbot`、`50+` `QBOT_*` 码、10 套 WebP）、Forge（`qoder-forge-team-plugin` `0.2.6`、`35+` 码）、统一工作台与 macOS `Resources/dock/cursor.node` + `secure_input.node`、Cursor 导入（`ItemTable`）、回答风格、设置 `+68/−36` 与 Git 三档显示、`qoder-memory-plugin` `0.1.4`（`/api/v1/memories/delete`），及未公告 `Step-5`（`jmodel`）、`ApplicationSdk`、`collaboration-cli` `0.1.17-beta.4`、`qoder.sites` `sites-management`、后台 ANR、Agent SDK `1.0.62-alpha.14` 与 `qodercli` `1.1.96-hotfix.10`（worker 仅 `+1/−1` Skill 防注入文案）；三条官方修复均静态不可证实 |
| [0.5.21](2026-11-27_0.5.21.md) | `mac`、`win`、`ubuntu` | 2026-11-27 | 官方 `0.5.20 → 0.5.21` 三端静态差分（Electron `43.8.4`，commit `eb36b7b303185facdb2ef70f0eaf9f8199b2c413`）：渲染层新增 `appHubError`/`loadingSyncSources`/`streamable_http`，主进程新增 `cloud-configuration:{list-apphub-items,sync-apphub-vault}` 与 2 条 `SDK JobToken` 遥测，Agent SDK `1.0.62-alpha.9 → alpha.10`、`qoderCliVersion` `1.1.96-hotfix.8 → hotfix.9`，worker 字符串表 `13,966` 条零增删；报告记录 `app.asar` `+13,300` B（`electronMain.js` `+9,814` B）与 `context-plugin`/`office-xlsx` 换包；代理诊断重跑提示与四项官方修复静态无法核验 |
| [0.5.20](2026-11-25_0.5.20.md) | `mac`、`win`、`ubuntu` | 2026-11-25 | 官方 `0.5.18 → 0.5.20` 三端静态差分（Electron `43.8.4`；跨过未分析的 `0.5.19`；中间 `0.5.14`/`0.5.16`–`0.5.18` 尚未入仓）：`14` 条 `cloud-session:*` IPC + 扩展 `automations.*` IPC 与 `+6` `AUTOMATION_TASK_*` 错误码（`2 → 8`）、`19` 条 `automationPeer.*` 键 + `automations.read.v1`/`manage.v1` + `file-transfer.cjs`、`chat-session-recovery:*` + `20261119-00-chat-session-restart-resumption.sql`、`auth.deviceAccountBlocked.*` + `"Enterprise VPC sign-in"`、归档按组文案与 `fontSizeExtraLarge`/`uiScaleExtraLarge`、`20261121-00`/`01` 自动化迁移与 `20261123-01-async-question-order-clock`、`qodercli` `1.1.86-hotfix.19 → 1.1.96-hotfix.8`（`−826,457` B）、Agent SDK `1.0.62-alpha.2 → alpha.9`、`qoder.knowledge.center` 拆为 `wiki`+`qmind`、`@ali/qoder-text-sdk` `0.5.2`、`@qoder-space/in-app-browser` 及未公告的 Qwen/`statusline`/图标改动 |
| [0.5.13](2026-11-16_0.5.13.md) | `mac` | 2026-11-16 | 官方 macOS `arm64` 双包静态差分（`0.5.12 → 0.5.13`，Electron `43.8.4`）：`ApplicationTransport.subscribe`（`Dta6yTTQ.js` → `BHeyMntc.js`）在保持 `64` 订阅上限下新增等待 `releaseRequested` 在途释放再复检及 30 秒 `"Application subscription limit reached"` 诊断日志、worker 解码字符串 `14,169 → 14,175`（`+6` 条 Bash 风险自评与 Auto 门控/黑名单/策略版本提示词及说明）、Agent SDK `1.0.60-alpha.50 → 1.0.60-alpha.62`、`qodercli` `1.1.86-hotfix.5 → 1.1.86-hotfix.5.2`、`qoder-office-xlsx` `xlsx-sidecar` 重编及官方其余 5 项分层对照 |
| [0.5.12](2026-11-14_0.5.12.md) | `mac` | 2026-11-14 | 官方 macOS `arm64` 双包静态差分（`0.5.11 → 0.5.12`，Electron `43.8.4`）：Agent SDK `1.0.60-alpha.36 → 1.0.60-alpha.50`、`qodercli` `1.1.86-hotfix.4 → 1.1.86-hotfix.5`、worker 解密表新增 4 条 `transcript.resume.*` 字符串、`qoder-office-xlsx` `xlsx-sidecar` 重编、渲染层零字节变化及官方其余 4 项分栏对照 |
| [0.5.7](2026-11-09_0.5.7.md) | `mac`、`win`、`ubuntu` | 2026-11-09 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.5.6](2026-11-06_0.5.6.md) | `mac`、`win`、`ubuntu` | 2026-11-06 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.5.5](2026-11-05_0.5.5.md) | `mac`、`win`、`ubuntu` | 2026-11-05 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.5.3](2026-11-02_0.5.3.md) | `mac`、`win`、`ubuntu` | 2026-11-02 | `Qoder.app` `0.5.3`（`@qoder-ai/qoder-agent-sdk@1.0.59-alpha.9` / `qodercli` `1.1.79-hotfix.11`，协议 `1.5.0`，MCP SDK `2.0.0`+`1.30.0`）：35+ 核心内置工具 + 4 路 MCP 体系（`qoder-context` 语义索引、`repowiki` 14 + `qoder-qmind` 15 知识工具、`qoder.phone-use` 50 个真机操控工具、`qoder_sites` 33 个全栈建站工具及 `event-stream` 原生录制桥） |
| [0.5.2](2026-11-02_0.5.2.md) | `mac`、`win`、`ubuntu` | 2026-11-02 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.5.1](2026-10-30_0.5.1.md) | `mac`、`win`、`ubuntu` | 2026-10-30 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.4.11](2026-10-23_0.4.11.md) | `mac`、`win`、`ubuntu` | 2026-10-23 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.4.9](2026-10-22_0.4.9.md) | `mac`、`win`、`ubuntu` | 2026-10-22 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.4.8](2026-10-14_0.4.8.md) | `mac`、`win`、`ubuntu` | 2026-10-14 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.4.7](2026-10-14_0.4.7.md) | `mac`、`win`、`ubuntu` | 2026-10-14 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.4.4](2026-10-10_0.4.4.md) | `mac`、`win`、`ubuntu` | 2026-10-10 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.4.3](2026-09-24_0.4.3.md) | `mac`、`win`、`ubuntu` | 2026-09-24 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.4.2](2026-09-24_0.4.2.md) | `mac`、`win`、`ubuntu` | 2026-09-24 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.4.1](2026-09-23_0.4.1.md) | `mac`、`win`、`ubuntu` | 2026-09-23 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.3.4](2026-09-18_0.3.4.md) | `mac`、`win`、`ubuntu` | 2026-09-18 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.3.3](2026-09-18_0.3.3.md) | `mac`、`win`、`ubuntu` | 2026-09-18 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.2.5](2026-09-12_0.2.5.md) | `mac`、`win`、`ubuntu` | 2026-09-12 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.2.3](2026-09-10_0.2.3.md) | `mac`、`win`、`ubuntu` | 2026-09-10 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.2.2](2026-09-09_0.2.2.md) | `mac`、`win`、`ubuntu` | 2026-09-09 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.2.1](2026-09-08_0.2.1.md) | `mac`、`win`、`ubuntu` | 2026-09-08 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.1.8](2026-09-05_0.1.8.md) | `mac`、`win`、`ubuntu` | 2026-09-05 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.1.6](2026-09-03_0.1.6.md) | `mac`、`win`、`ubuntu` | 2026-09-03 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.1.4](2026-09-01_0.1.4.md) | `mac`、`win`、`ubuntu` | 2026-09-01 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.1.3](2026-08-31_0.1.3.md) | `mac`、`win`、`ubuntu` | 2026-08-31 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.1.2](2026-08-28_0.1.2.md) | `mac`、`win`、`ubuntu` | 2026-08-28 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.1.1](2026-08-27_0.1.1.md) | `mac`、`win`、`ubuntu` | 2026-08-27 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |
| [0.1.0](2026-08-27_0.1.0.md) | `mac`、`win`、`ubuntu` | 2026-08-27 | `TODO`（`mac`、`win`、`ubuntu`）— _详细技术差分待补充_ |

## 移动端版本索引（`ios` / `android`，最新 → 最早）

| 版本 | 覆盖平台 | 发布日期 | 核心变更摘要 |
|---|---|---|---|
| [2.1.0](2026-12-06_2.1.0.md) | `android` | 2026-12-06 | 官方滚动 CDN 相邻双包静态差分（`2.0.1`（`versionCode` `76`）→ `2.1.0`（`versionCode` `78`，`+13,673` B，跳过 `77`，`gitCommit=cb91eb22f3bde5ffe8f7be512b9358def496273e`，R8 `pg-map-id` `63cf389 → 567e00c`）；官方移动端日志停在 `0.11.0`，Play 仅显示 `"Updated on Dec 5, 2026"` 无版本号）：归档 `1,255 → 1,255`（修改 `11`，动态文案与 `resources.arsc` 文案零变化，`/api/` `104 === 104`，`features/qbot` `134 === 134`），唯一实质清单变化为新增 `com.google.android.gms.permission.AD_ID`（`<uses-permission>` `27 → 28`），双 DEX 并集类 `19,320 → 19,342` / 串 `+234 / −158`（无功能回退）：`workspace_binding`（`LO0/` `108 → 109`）、`sseConnectionSweepGate`/`sse_connection_sweep`/`cloud_pull`/`session_snapshot`、`cloud_environment_catalog`/`remote_device_directory_reused`/`CreditCampaign list_{coalesced,reused}`/`CloudCreditsSubmitTracker`、`BindLatch`、语音与首页 UI 埋点、`followup_skipped reason=covered_by_foreground`、`audit_org_source`/`userinfo_fallback`、`DateTaskListPinnedState(automation=)`、`qoder_icon_font.ttf` `+2` 字形（`hand2` `U+E69B`、`shield-alert-line` `U+E699`）及 `gloaming*` 暮色标识 |
| [2.0.1](2026-12-01_2.0.1.md) | `android` | 2026-12-01 | 官方滚动 CDN 相邻双包静态差分（`2.0.0`（`versionCode` `75`）→ `2.0.1`（`versionCode` `76`，`+40,209` B，`gitCommit=3e721b3fda3ca6b03361de59efead6df3c61089c`，R8 `pg-map-id` `fd07aaa → 63cf389`）；官方移动端日志与 Play 仍为 `0.11.0`）：新增 `/api/v1/qbot/paid-confirmation`（`31 → 32`）与 +4 个 `features/qbot` DTO/适配器类（`130 → 134`）、初始化计费闸门与 `qbot_billing_battery.svg`、`QbotBotCount`（`max_bots`/`bot_limit`）、`qbot_notification_hint` 与 `messageI18n`/`lastMessagePreviewI18n`、改写 `qbot.settings_delete_message`（拆出 `settings_delete_last_bot_message` 与「仍要删除」）与 `qbot.settings_allowed`（默认云端环境）、`ic_qbot_activity_loading.xml`、`allowCloudArtifactExemption`、`<command-name>` 正则与 `LOCALE_CHANGED`（清单仅变 2 字节、双 DEX 并集 `+358 / −186`、无功能回退） |
| [2.0.0](2026-11-27_2.0.0.md) | `android` | 2026-11-27 | 官方滚动 CDN 双包静态差分（`0.11.0`（`versionCode` `73`）→ `2.0.0`（`versionCode` `75`，`+11,590,803` B，`gitCommit=f42c8de801f896f74d4ba3db746ce59427f70bdb`）；`0.11.0` 从未入仓；官方移动端 changelog 停在 `0.11.0`、Google Play 仍为 `0.11.0`）：DEX 新增 `31` 条 `/api/v1/qbot*` 路径（`0 → 31`）、动态文案新增 `335` 条 `qbot.*`（`2,220 → 2,572`）、`features/qbot` 与 `QBOT_*` 事件码、`/signed-artifact-download`、清单新增 `USE_BIOMETRIC` 与 `device_management.remote_control.*`、Figma 连接器 SVG、`artifact_file_icons.ttf`、抽屉双模式与全套 `qbot_*` 资源（`2.0.0` DEX 未检出 `streamable_http`） |
| [0.10.0](2026-11-15_0.10.0.md) | `android` | 2026-11-15 | 跨渠道静态差分（`0.9.0`（`versionCode` `67` APKPure Play XAPK）→ `0.10.0`（`versionCode` `70` 官方单 APK））：扩充 +11 组 `features/credits` 活动/奖励模型与 `assets/qoder_web_fetch.js`、`ModelManagementValue` + 23 条 `composer.model_management.*` 词条（含预览/模拟文案）、首页/抽屉/远程控制词条（`+79 / -3`）及 `OtlpTelemetryClient.exportTechnicalBatch` / `TechnicalSnapshot` / `recordScrollWindow` |
| [1.46.0](2026-11-12_1.46.0.md) | `ios` | 2026-11-12 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.45.1](2026-11-11_1.45.1.md) | `ios` | 2026-11-11 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.45.0](2026-11-09_1.45.0.md) | `ios` | 2026-11-09 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [0.9.0](2026-11-08_0.9.0.md) | `android` | 2026-11-08 | `TODO`（`android`）— _详细技术差分待补充_ |
| [1.44.0](2026-11-03_1.44.0.md) | `ios` | 2026-11-03 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.43.1](2026-10-31_1.43.1.md) | `ios` | 2026-10-31 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.43.0](2026-10-29_1.43.0.md) | `ios` | 2026-10-29 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.42.1](2026-10-24_1.42.1.md) | `ios` | 2026-10-24 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.42.0](2026-10-21_1.42.0.md) | `ios` | 2026-10-21 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.41.0](2026-10-15_1.41.0.md) | `ios` | 2026-10-15 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.40.0](2026-09-30_1.40.0.md) | `ios` | 2026-09-30 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.39.0](2026-09-27_1.39.0.md) | `ios` | 2026-09-27 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.38.0](2026-09-20_1.38.0.md) | `ios` | 2026-09-20 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.37.0](2026-09-18_1.37.0.md) | `ios` | 2026-09-18 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.36.0](2026-09-10_1.36.0.md) | `ios` | 2026-09-10 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.35.0](2026-09-08_1.35.0.md) | `ios` | 2026-09-08 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.34.0](2026-09-05_1.34.0.md) | `ios` | 2026-09-05 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.33.0](2026-08-29_1.33.0.md) | `ios` | 2026-08-29 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.32.0](2026-08-25_1.32.0.md) | `ios` | 2026-08-25 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.31.0](2026-08-22_1.31.0.md) | `ios` | 2026-08-22 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.30.0](2026-08-17_1.30.0.md) | `ios` | 2026-08-17 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.29.0](2026-08-09_1.29.0.md) | `ios` | 2026-08-09 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.28.0](2026-08-05_1.28.0.md) | `ios` | 2026-08-05 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.27.0](2026-08-03_1.27.0.md) | `ios` | 2026-08-03 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.26.0](2026-07-31_1.26.0.md) | `ios` | 2026-07-31 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.25.2](2026-07-25_1.25.2.md) | `ios` | 2026-07-25 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.25.1](2026-07-24_1.25.1.md) | `ios` | 2026-07-24 | `TODO`（`ios`）— _详细技术差分待补充_ |
| [1.24.1](2026-07-16_1.24.1.md) | `ios` | 2026-07-16 | `TODO`（`ios`）— _详细技术差分待补充_ |
