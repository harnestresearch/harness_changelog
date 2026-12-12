# Grok Bot 最新版本改动

[English](../../full/grok-bot.md) | 简体中文 · [精简版 (Highlight)](../grok-bot.md) | **完整详情 (Full Detail)**

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 126 个历史版本索引（桌面端 99 个 + 移动端 27 个：iOS 23 个 + Android 4 个；`1.3.0`–`1.6.0` 中间桌面版本及 `1.27.0` 等更早 Android 版本尚未单独入仓，桌面端 `1.11.1` 严格覆盖 `1.11.0 → 1.11.1`，桌面端 `1.11.0` 严格覆盖 `1.10.2 → 1.11.0`，桌面端 `1.10.2` 严格覆盖 `1.10.1 → 1.10.2`，桌面端 `1.10.1` 严格覆盖 `1.10.0 → 1.10.1`，桌面端 `1.10.0` 严格覆盖 `1.9.0 → 1.10.0`，桌面端 `1.9.0` 严格覆盖 `1.7.0 → 1.9.0`，桌面端 `1.7.0` 仅覆盖 `1.6.0 → 1.7.0`，Android `1.28.0` 仅覆盖 `1.27.0 → 1.28.0`，Android `1.29.0` 覆盖 `1.28.0 → 1.29.0`，Android `1.30.0` 覆盖 `1.29.0 → 1.30.0`，Android `1.31.0` 覆盖 `1.30.0 → 1.31.0`）见 [grok-bot/README.md](grok-bot/README.md)。

## 最新桌面版本：1.11.1（2026-12-11，官方包 `Last-Modified` 北京时间）

详细改动见 [grok-bot/2026-12-11_1.11.1.md](grok-bot/2026-12-11_1.11.1.md)。

- **微补丁量级、三端核心产物一致与 macOS extent 分片边界**
  - 官方 update API 与 HTTP `HEAD` 元数据确认 `darwin-arm64`、`win32-x64-user`、`linux-x64` 统一为 `1.11.1`（`commitSha: 67ecf8bbbfe86f0920c3e9f52850c082312efed2`；API 内部 `rehUrl` 尾段错位连续第五版再现于 `…efed0` vs `…efed2`，`rehUrl` `HEAD` 仍为 `404`；`Last-Modified` 北京时间 `2026-12-11 17:08:40–17:16:21` / UTC `09:08:40–09:16:21`，无官方更新说明）。干净内容级静态差分（`1.11.0 → 1.11.1`）覆盖 **Linux `x64` `.deb`**（`+888` B、`app.asar` `−453` B）与 **Windows `x64` `Setup.exe`**（`−1,016` B、`app.asar` `−449` B，并同步独立重放 `1.11.0` `Setup.exe` 基线），而 **macOS `arm64` `.dmg`**（`+12,503` B，APFS 偏移 `1,847,296` 头部声明总长 `−451` B）因 `1.11.1` 卷内 `app.asar` 存在 extent 分片，核验口径严格收敛为 ASAR 头部文件尺寸清单（`1,159 = 1,159` 文件，唯一尺寸变化为 `main-app.cjs` `+43` B）与已 SHA 验证的核心 bundle（`AppImage` `−158` B / `.rpm` `+13,680` B 仅元数据；`package.json` `128 = 128` 零变化；未运行程序）。
  - `electron-main/proto.cjs`（`2,021,845` B）、`electron-preload/preload.cjs`（`250,216` B）、`electron-preload/preload-voice-host.cjs`（`64,016` B）、`plugin-zip-archive.cjs` 与 `screen-recording-probe.cjs` 在三端均与 `1.11.0` **逐字节一致（`mac ≡ deb ≡ win`）**：`GrokBotService` `629 = 629`、Protobuf 表 `3,358 = 3,358`（字段/枚举/类型全 `0` 变化）、`cursor:` `GrokBotService` 授权通道 `95 = 95`、preload 主边缘标识符 `730 = 730`、`main-core.cjs` 开关主数组 `228 = 228`、`grok_bot_`/`sand_`/`apps_` 前缀全 token 面 `454 = 454`、`desktop_` 开关 `10 = 10` 全部不变（`local-exec-daemon/main.cjs` 亦三端逐字节一致，仅版本串/`debugId` 轮换）。
- **唯一逻辑变化：附件上传 `begin` 阶段重试、取消与令牌捕获加固（`electron-main/main-app.cjs`，`+43` B）**
  - 在全文件唯一的 `beginGrokBotAttachmentUpload` 调用点，`1.11.1` 不再把 `AbortSignal` `V` 传入 `runWithRetry(..., V)` 与 `s(ye)`（`{ timeoutMs: Dce, signal: ye }`），改为在每次重试回调开头显式执行 `V.throwIfAborted()` 并固定传入 `{ timeoutMs: 20_000 }`（`Dce = 2e4`）；同时将非空 `$.uploadToken` 捕获（`$.uploadToken.length > 0 && (K = $.uploadToken)`）与 `V.throwIfAborted()` 一并提升至 `switch` 头部、`$.mode` 分派之前（移除 `default:` 中冗余捕获）。若请求在途取消，`K` 会先记录服务端返回的 `uploadToken` 再抛入 `catch` 分支，从而由 `abortGrokBotAttachmentUpload` 清理服务端上传会话。
- **元数据轮换、渲染层与原生模块**
  - 其余全部为非功能性差异：版本串（×5）、内嵌 `commitSha` pin（`01cdb524… → 67ecf8bb…`）、`sandBuiltAt` / `main-core.cjs` 构建时间戳（`.deb` `09:03:06.672Z` → `mac` `09:06:55.601Z` → `win` `09:07:27.505Z`）、Sentry `debugId`/`buildId` 轮换、渲染层全量重建（`.deb` `422` 对哈希改名 chunk 过滤 UUID 后非 UUID 字符串 `+0 / −0`，chunk 基名零增减，`37` 语言目录不变）、`.deb`/`mac` 侧 `box-screen-viewer` chunk 改名（`win` 侧逐字节一致），以及 `.deb` 侧 `cursor_proclist.node` 与 `tree_sitter_runtime_binding.node` 同尺寸重编译（`win` 侧逐字节一致）。

---

## 最新 Android 版本：1.31.0（Android，2026-12-08 Play）

详细改动见 [grok-bot/2026-12-08_1.31.0.md](grok-bot/2026-12-08_1.31.0.md)。基于 APKPure CDN 第三方归档拆分 XAPK **`1.30.0`（`versionCode 3527`，`armeabi-v7a` split，基础 APK `95,334,353` B）→ `1.31.0`（`versionCode 3590`，`arm64-v8a` split，XAPK `145,676,737` B 与 CDN 302 `full_size` 一致，基础 APK `97,412,217` B / `+2.08` MB / `+2.2%`，SHA-256 `fc2ed958…d8bc5e64`）** 的只读静态差分（`ai.x.grok.bot`，`minSdk 28 / targetSdk 36`；Google Play 记录发布时刻北京时间 `2026-12-08 15:40:34`，商店网页展示美西日期 `"Updated on December 7, 2026"` 与笼统 `"Bug fixes and improvements"`，不展示 `versionName`/`versionCode`；APK 签名块结构级核验确认为 v2+v3、单签名者、含 Play Source Stamp `3257d599…733bbd6d`、`self_consistent: true` 且签名证书 `f68872ec…31863b74` 连续六版 `1.26.0`–`1.31.0` 逐字节一致，未执行密码学验签；`40` 个原生 `.so` 仅做库名清单对比未跨架构比对哈希；不含桌面端/iOS，未运行 APK，静态就绪 ≠ 线上放量）：

- **Android 主屏 AppWidget、备份规则与 Expo OTA 断档**：唯一新增清单组件 `expo.modules.nativehelpers.widgets.GrokBotStatusWidgetProvider`（receiver，`exported=false`，声明 `enabled=false`，清单组件 `72 → 73`；同口径 `<uses-permission>` `51 = 51` 不变），配套 `14` 个 `sand_widget_*` 资源（`8` 个 drawable、`5` 个覆盖新手引导/加载/单条状态/不可用视图的 layout、`res/xml/sand_widget_status_info.xml` 且无 `configure` activity），并在 JS 侧完成 `androidHomeWidgets`、`bindWidgetAvailability`、`offersWidgets`、`WidgetSharedRoot`、`answerWidget` → `respondToWidget` 接线，由默认关闭的 `sand_mobile_android_home_widgets`（字节码交叉引用核验）门控。`classes*.dex` 净收缩 `−122,728` B（`36,418,800 → 36,296,072` B / `−0.3%`）而 DEX 类数增至 `24,396 → 24,483`（`+87`）；`sand_backup_rules.xml`（`676 → 808` B）与 `sand_data_extraction_rules.xml`（`1,240 → 1,472` B）新增 `grok-bot.attest.pending`；`app.config`（`19,551` B）除版本号与 Expo `runtimeVersion`（`d0aaff5aab8b65fd… → 136638c730404b19…` 双键切换，导致 OTA 断档须走原生商店更新）外零差异；`MobileLocalToolRegistry` `*Tool` 注册集不变。
- **客户端 RPC 面（`+10 / −0`）与 Bot 交易/消息/技能面扩张**：Hermes JS（`hbc v98`）由 `47,444,584 → 49,265,620` B（`+1.82` MB / `+3.8%`，函数 `105,152 → 109,232` / `+4,080`，唯一字符串 `131,051 → 134,606` / `+4,367 −812`）。`aiserver.v1.GrokBotService` 由 `211 → 220`（`+9 / −0`，另增裸前缀常量 `aiserver.v1.GrokBotService/`），`aiserver.v1.DashboardService` 由 `81 → 82`（`+1 / −0`：`ResolvePageAddress`）：接线例程购买单（`Get`/`Set`/`ClearGrokBotRoutinePurchase`、`RoutinePurchase*` UI 族、`OrderAutoApproveSwitch*`、`"routine purchase is unreadable by this build"`）、可信消息群组（`List`/`RevokeGrokBotMessagingTrustedGroup`、8 态 `GROK_BOT_MESSAGING_TRUSTED_GROUP_STATE_*`、`TrustedGroupChats` 及 `AndroidSmsDraft*` 卡片）、技能修订历史与回滚（`./bot/[agentId]/skill-history/[skillName].tsx`、`./profile/[agentId]/skill-history/[skillName].tsx`、`ListGrokBotSkillRevisions`、`RevertGrokBotSkill`、`SkillChangeDiff`）、支付方式团队归属（`AssignGrokBotPaymentsTeam`、`DiscardGrokBotPaymentsNeedingATeam`、5 态 `GROK_BOT_PAYMENTS_UNPLACED_CARD_STATE_*`、`can_make_payments`）、签名商品照片与吊销列表（`grok_bot_signed_product_photos` / `grok_bot_photo_proof_revocations` / `withPhotoProof`）、购物建议遥测、Benefits 商店卡、Places 来源署名、Bot 自主例程迁移（`grok_bot_bot_owned_routines`）及第三条新路由 `./chat/[agentId]/suggested/[entryId].tsx`。
- **原生库、资产变更与撤下机制甄别（`−812` 唯一串）**：`1.30.0`（`armeabi-v7a`）与 `1.31.0`（`arm64-v8a`）全部 `40` 个原生 `.so` 库名清单逐项一致；`resources.arsc`（`+12,428` B）、`babygrok-geometry.json`（`+1,691` B，新增 `swatchGradientAngle`/`swatches`/`pushAvatarSchemes`）、`30` 个 16 字符随机名资产与 `4` 个 `META-INF/services/*` 文件常规随构建更新。实质撤下包括输入框 **Talk Pill**（`TalkPill`、`talk-pill-*`、`sand_mobile_composer_talk_pill`）、**MCP App WebView 池**（`McpAppPooledWebViewSlot` / `McpAppWebViewPool` / `useMcpAppWebViewWarmup`）、`1.30.0` 新增的 `NativeHelpers.scanDocument`、`SkillEditorPrewarm*` 以及机票旅客/通行键预订字段（收敛为取消/订单管理），并移除 `sources.mobileComingSoon`、`TeamBotReviewQueue`、`PlayUpdateClient` 及约 `40` 条共享桌面 gate 词表条目。

---

## 上一已收录桌面版本：1.11.0（2026-12-11，官方包 `Last-Modified` 北京时间）

详细改动见 [grok-bot/2026-12-11_1.11.0.md](grok-bot/2026-12-11_1.11.0.md)。

- **大版本量级、三端逐字节一致（`win ≡ deb ≡ mac`）与核验边界**
  - 官方 update API 与 HTTP `HEAD` 元数据确认 `darwin-arm64`、`win32-x64-user`、`linux-x64` 统一为 `1.11.0`（`commitSha: 01cdb5240ce35b5568f47d850ee95710c93903cf`；API 内部 `rehUrl` 尾段错位连续第四版延续于 `…93903c0` vs `…93903cf`，`vscode-reh-darwin-arm64.tar.gz` `HEAD` 仍为 `404`；`Last-Modified` 北京时间 `2026-12-11 03:43:50–03:50:58` / UTC `2026-12-10 19:43:50–19:50:58`，无官方更新说明），**逆向静态实证完整覆盖三大主安装包——macOS `arm64` `.dmg`（`+1,153,185` B，`app.asar` 自 APFS 偏移 `1,847,296` 还原 `+2,778,903` B）、Windows `x64` `Setup.exe`（`+561,912` B，NSIS+7z 解包 `app.asar` `+2,778,879` B）与 Linux `x64` `.deb`（`+544,512` B，`app.asar` `+2,778,881` B）** 并严格对比 `1.10.2 → 1.11.0`（`1,144 → 1,159` 文件；`AppImage` `+771,391` B / `.rpm` `+171,616` B 仅元数据；`package.json` `128 = 128`、`adm-zip` `^0.5.16 → ^0.6.1`；未运行程序；静态接线 ≠ 线上放量）。
  - **`proto.cjs`（`+61,738` B）、`preload.cjs`（`+33,208` B）、`preload-voice-host.cjs`（`+27,439` B）与 `local-exec-daemon/main.cjs`（`+177,956` B）在 Windows、Linux、macOS 三端逐字节一致**（`win ≡ deb ≡ mac`；`node-agent-coordinator/main.cjs` 为 `win ≡ deb` 而 `mac` 独异 `+200` B 平台常量；`main-core.cjs` 与 `main-app.cjs` 三端同尺寸），协议、开关、wire 与 local-exec 结论对三端同时成立。
- **协议、IPC Wire 通道、特性开关与协调器工具**
  - `aiserver.v1.GrokBotService` 由 `606 → 629`（`+23 / −0`，全 `Unary`；服务 `10 = 10`；`6` 核心桥 `Unary` 描述符不变），Protobuf 表 `3,257 → 3,358`（`+102`，字段 `+65 / −2`，移除 `route_scm_tokens_through_http_rules` 并接线 `ShellArgs.secret_scope_ids`；`DeleteGrokBotMeetingResponse` 报删已核验为提取器误报）；`preload.cjs` `cursor:aiserver.v1.*` 授权通道由 `98 → 123`（`+26 / −1`：`GrokBotService` `74 → 95`、`DashboardService` `17 → 19`、`AppPublishService` `5 → 6`、`AiService` `0 → 1`），`box:` IPC 通道由 `33 → 44`（`+11`），旧购物车包装迁上 wire 且下线 `4` 个宿主侧栏 helper（preload 边缘标识符 `741 → 730`，真实新增 `6` 项）。
  - `main-core.cjs` 开关主数组 `221 → 228`（`+8 / −1`，移除 `grok_bot_multiplayer`），全 token 面 `446 → 454`（`+18 / −10`，撤下 `4` 项 `sand_box_browser_*` 浏览器指纹 guard），`desktop_` 开关保持 `10 = 10`；协调器工具新增 `+4`（`FlightChange`、`OfferMessagingSetup`、`ReportEventListings`、`SetPurchaseAutoApprove`）。
- **桌面功能接线、客户端多人群聊撤下与 Proto-Only 协议面**
  - 落地 **Windows 本地 CUA**（`local-exec-daemon` 新增 `16` 个 `computer_use_*` 工具 + `cursor-cua-sidecar.exe` `x86_64`/`aarch64` 边车 + `anysphere/element-recovery`、开关 `sand_enable_local_cua_windows`/`sand_local_cua_element_recovery`、`computer-use-catalog-windows` chunk）、**语音通话 harness**（`+4` wire、`+4` `box:` 语音通道、`voice-call-harness-legs`、语音人格 `claudia` `40 → 41`；`preload-voice-host.cjs` `+27.4` KB 主体为 vendored ICU/Moo 词法器字面量并同步铺设至 `nac`/`preload`/`main-core`）、**购物车直连 wire 与图片预描述**、**SMS/手机号绑定**、**Projects**（`grok_bot_projects`）、**Vault 环境变量密钥**（`grok_bot_vault_env_secrets` + `isEnvSecretsEnabled` + `secret_scope_ids`）、**Skill Diff 卡**、**内联 STL 3D 预览**（`stl-loader.worker`）、**用量限额卡**、**Page 访问审批**、**Agent 偏好**、`notify_only_me`/线程回复及 Darwin 钥匙串辅助。
  - **桌面客户端撤下多人群聊房间共享**（`−grok_bot_multiplayer`、`−cursor:.../CreateGrokBotRoom`、移除跨机房间共享文案；服务端 RPC 留在 `proto.cjs`）；新增桌面端 proto-only 的 Support Share（`9` RPC）、Checkpoint Trace（`10` 表）、客户自托管 Worker 团队管理（`5` RPC）、SCIM 管理、外呼 DNC 管理与 `McpCallRefusal` 协议族。渲染层增 `+2.03` MB（非 UUID 字符串 `+2,203 / −121`、组件基名 `+24 / −10`；主进程 `37` 语言目录不变）；`.deb` 同尺寸重编译 `tree_sitter_runtime_binding.node` 与 `cursor_proclist.node`。

---

## 近期主版本基线：1.0.1（2026-11-11）

详细改动见 [grok-bot/2026-11-11_1.0.1.md](grok-bot/2026-11-11_1.0.1.md)。

- **双线合并与运行时升级**
  - 将 `0.78.2 – 0.79.4` 功能分支完整合入 `1.0` 正式通道，`GrokBotService` 由 `1.0.0` 的 414 个方法扩展至 **493 个方法**（含 30 个全新方法）。
  - **Electron 升级至 `43.8.4`**（自 `42.11.16` 首次升级），同步重编译全部 13 个原生模块。
- **桌面体验与代码渲染**
  - 新增 Spotlight 式快捷输入面板（含焦点宽限与回退策略）、窗口几何状态持久化、基于 `tree-sitter` 的聊天代码语法高亮（`CodeTokenizerProvider`）以及 `country-flag-icons` 语言旗帜图标。
- **语音探测与状态提示音**
  - 新增 `api.x.ai/v1/realtime` 可达性探测与阻断原因细分（区域拒绝、隧道拒绝、证书异常等）；新增 **Status Chimes 状态提示音**（任务发送、结果返回、等待决策、出错四类事件提示音）。
- **iMessage 群聊、电商结账与租车卡片**
  - 新增 iMessage 群聊记录读取与退群接口、手机号验证码绑定流程。
  - 新增购物车结账与取消接口（`Start/CancelGrokBotCartCheckout`）、租车业务卡片（`car_rentals` / `car_rental_locations` / `car_rental_detail`）、航司图标资源、礼品送达日期校验与机票点击预订。
- **Agent 偏好层与团队治理**
  - 新增多层 Agent 偏好配置、自动审查开关、文件/技能私有化、Slack 分享治理、自动化立即运行与卡片重跑。
  - 新增管理端双模型并行对比评测（`ModelComparison`）、团队沙盒部署自检、企业消费限额、连接器封禁策略门控，以及 QuickBooks MCP 与 Tailscale 集成回归。
- **随 0.79.x 分支同步进入正式版的能力**
  - 用户隐私模式与训练数据授权弹窗、Passkey 登录仪式、日历与服务端会议协议、iMessage 交互式审批消息卡、全文转写搜索（`SearchGrokBotTranscripts`）、Agent Store 市场及 1Password 服务账户保险库连接器。
