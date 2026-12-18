# Grok Bot 最新版本改动

[English](../../full/grok-bot.md) | 简体中文 · [精简版 (Highlight)](../grok-bot.md) | **完整详情 (Full Detail)**

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 129 个历史版本索引（桌面端 102 个 + 移动端 27 个：iOS 23 个 + Android 4 个；`1.3.0`–`1.6.0` 中间桌面版本及 `1.27.0` 等更早 Android 版本尚未单独入仓，桌面端 `1.12.1` 严格覆盖 `1.11.3 → 1.12.1`［未发布 `1.12.0`］，桌面端 `1.11.3` 严格覆盖 `1.11.2 → 1.11.3`，桌面端 `1.11.2` 严格覆盖 `1.11.1 → 1.11.2`，桌面端 `1.11.1` 严格覆盖 `1.11.0 → 1.11.1`，桌面端 `1.11.0` 严格覆盖 `1.10.2 → 1.11.0`，桌面端 `1.10.2` 严格覆盖 `1.10.1 → 1.10.2`，桌面端 `1.10.1` 严格覆盖 `1.10.0 → 1.10.1`，桌面端 `1.10.0` 严格覆盖 `1.9.0 → 1.10.0`，桌面端 `1.9.0` 严格覆盖 `1.7.0 → 1.9.0`，桌面端 `1.7.0` 仅覆盖 `1.6.0 → 1.7.0`，Android `1.28.0` 仅覆盖 `1.27.0 → 1.28.0`，Android `1.29.0` 覆盖 `1.28.0 → 1.29.0`，Android `1.30.0` 覆盖 `1.29.0 → 1.30.0`，Android `1.31.0` 覆盖 `1.30.0 → 1.31.0`）见 [grok-bot/README.md](grok-bot/README.md)。

## 最新桌面版本：1.12.1（2026-12-17，官方包 `Last-Modified` 北京时间）

详细改动见 [grok-bot/2026-12-17_1.12.1.md](grok-bot/2026-12-17_1.12.1.md)。

- **三端内容级闭合、打包重构与 RPC Stub 瘦身（授权面无回归）**
  - 官方 update API 与 HTTP `HEAD` 元数据确认 `darwin-arm64`、`win32-x64-user`、`linux-x64` 统一为 `1.12.1`（`commitSha: b7c6a05d82b157970fbf2382ac471b2de739bf00`，跳过 `1.12.0`；API 内部 `rehUrl` 尾段已与 `commitSha` `…bf00` 一致，结束 `1.10.0`–`1.11.3` 连续七版错位，`rehUrl` `HEAD` 仍为 `404`；`Last-Modified` 北京时间 `2026-12-17 10:04:57–10:07:12` / UTC `02:04:57–02:07:12`；Windows 最早构建与发布；无官方更新说明）。干净内容级静态差分（`1.11.3 → 1.12.1`）完整覆盖 **macOS `arm64` `.dmg`（`+5,291,442` B，偏移 `1,847,296` 处 `app.asar` `+1,893,977` B，连续三版恢复干净：`740` 个同名文件与 `.deb` 逐字节一致，`5` 个 >50% NUL 文件仍为合法 WAV 资产）、Windows `x64` `Setup.exe`（`+938,944` B，NSIS+7z `@507,713`，`app.asar` `+1,889,201` B）与 Linux `x64` `.deb`（`+2,818,856` B，`app.asar` `+1,892,330` B）** 全部三大主包（`1,161 → 1,201` 文件；`AppImage` `+3,373,995` B / `.rpm` `+2,448,460` B 仅元数据；`package.json` `128 → 129`；未运行程序；全部新开关默认 `false`）。
  - 瘦身 `electron-main/proto.cjs`（`2,021,845 → 1,471,434` B，`−550,411` B，`9b6bec266156a836…`）：`GrokBotService` `629 → 350`（`+42` `Unary` / `−321`；`349` `Unary` + `1` `ServerStreaming`），Protobuf 表 `3,358 → 2,356`（`+127 / −1,129`），抽检被移除 stub（`Admin*`/`*Internal*`、`SendGrokBotAgentMessage` 等）在新 `app.asar` 中 `0` 命中（服务端未观察）。与此同时，授权 `cursor:aiserver.v1.GrokBotService/*` wire 白名单**由 `95 → 121`（`+26 / −0`；全服务 `cursor:aiserver.v1.*` `123 → 151`）扩张**，并从薄壳化 `preload.cjs`（`251,073 → 37,798` B）迁入 `main-core.cjs`（`+25,072` B）；`preload-voice-host.cjs` 收缩 `65,155 → 12,385` B，`node-agent-coordinator/main.cjs` 收缩 `1,795,251 → 921,284` B（`mac` `+220` B 常量），`local-exec-daemon/main.cjs`（`4,052,068 → 1,063,194` B）拆出 `local-exec-machine-runtime.cjs`（`2,050,528` B）、`jimp-minimal.cjs`（`425,963` B）与 `sentry-runtime.cjs`（`283,580` B）。`box:` 通道维持 `44 = 44`；`main.cjs`、`local-meeting-recorder.cjs`、`screen-recording-probe.cjs` 与 `plugin-zip-archive.cjs` 四份小产物经核对仅为 `debugId` + 格式化变化。
- **硬件认证原生模块、`sand-*` 清理与 Linux `cursorsandbox`**
  - 引入 `@anysphere/auth-{darwin,win32,linux}`（`darwin-arm64` `742,816` B、`win32-x64-msvc` `577,832` B、`linux-x64-gnu` `501,304` B 并导出 `LINUX_ENCLAVE_PROVIDERS = ["linux-tpm2"]`）、默认关闭的 `desktop_dpop_force_software_keys` 与 `agent_host_*` 安全遥测（`harness_signature_p384(_required)`、`tls13_minimum`、`remote_hybrid_tls_disabled`）。将 `6` 项 `sand-*` 依赖由 `file:native/* → workspace:*` 重构为 `darwin-only` N-API 包并配非 Darwin stub 加载器——`.deb` 移除全部 `5` 个 `sand-*.node`，Windows 保留 `sand_window_capture.node` 与 `sand_notification_settings.node`；`.deb` 另新增 `resources/helpers/cursorsandbox`（`5,357,208` B，x86_64 PIE ELF）。升级 `@tanstack/react-query` `5.100.9 → 5.108.4` 与 `ws` `8.21.3 → 8.23.1`。
- **One-Tap 商业充值与默认关闭新功能接线（开关 `+28 / −9`，文案 `+5,801 / −1,334`）**
  - 新增 `@anysphere/xai-commerce-one-tap: "workspace:*"`、`grok_bot_one_tap_top_up_enabled`（`default: false`、`requiresAuthenticatedBootstrap`）、动态配置 `grok_bot_one_tap_buy_credits` / `grok_bot_one_tap_upgrade`、渲染层预付界面引用及 `main-app.cjs` 中的 `oneTapTopUp`/`oneTapUpgrade`/`oneTapUpgradeCart`。
  - `main-core.cjs` 开关主数组 `229 → 248`（`+28 / −9`，新增全部 `default: false`）、全 token 面 `456 → 507`（`+65 / −14`）、`desktop_` `10 → 12`（`desktop_dpop_force_software_keys` 开关 + `desktop_mcp_op` 枚举）、动态配置 `15 → 19`（`+grok_bot_action_card_context`、`+grok_bot_desktop_mcp_servers_poll` 与 `2` 项 one-tap）、chunk 基名 `516 → 552`（`+57 / −21`）、剔除 UUID 后渲染层字符串 `+5,801 / −1,334`（跨 `10+` 语言）。接线 floating prompt（`floatingPrompt`/`sandFloatingPrompt`）、活动收件箱、技能文件/来源、Outlook 共享邮箱（`rest_mcp_outlook_shared_mailbox`，`cursorDesktopClient: false`）、团队分享/所有权转移、行为规则、房间任务、turn 定义变更回滚、`SandMachine` 机队、MCP 工具执行、本地执行风险确认（需登录）、语音/会议发言控制及 `4` 张 `bot-snowflake` 托盘头像（`sand_snowflake_2026`）。

---

## 最新 Android 版本：1.31.0（Android，2026-12-08 Play）

详细改动见 [grok-bot/2026-12-08_1.31.0.md](grok-bot/2026-12-08_1.31.0.md)。基于 APKPure CDN 第三方归档拆分 XAPK **`1.30.0`（`versionCode 3527`，`armeabi-v7a` split，基础 APK `95,334,353` B）→ `1.31.0`（`versionCode 3590`，`arm64-v8a` split，XAPK `145,676,737` B 与 CDN 302 `full_size` 一致，基础 APK `97,412,217` B / `+2.08` MB / `+2.2%`，SHA-256 `fc2ed958…d8bc5e64`）** 的只读静态差分（`ai.x.grok.bot`，`minSdk 28 / targetSdk 36`；Google Play 记录发布时刻北京时间 `2026-12-08 15:40:34`，商店网页展示美西日期 `"Updated on December 7, 2026"` 与笼统 `"Bug fixes and improvements"`，不展示 `versionName`/`versionCode`；APK 签名块结构级核验确认为 v2+v3、单签名者、含 Play Source Stamp `3257d599…733bbd6d`、`self_consistent: true` 且签名证书 `f68872ec…31863b74` 连续六版 `1.26.0`–`1.31.0` 逐字节一致，未执行密码学验签；`40` 个原生 `.so` 仅做库名清单对比未跨架构比对哈希；不含桌面端/iOS，未运行 APK，静态就绪 ≠ 线上放量）：

- **Android 主屏 AppWidget、备份规则与 Expo OTA 断档**：唯一新增清单组件 `expo.modules.nativehelpers.widgets.GrokBotStatusWidgetProvider`（receiver，`exported=false`，声明 `enabled=false`，清单组件 `72 → 73`；同口径 `<uses-permission>` `51 = 51` 不变），配套 `14` 个 `sand_widget_*` 资源（`8` 个 drawable、`5` 个覆盖新手引导/加载/单条状态/不可用视图的 layout、`res/xml/sand_widget_status_info.xml` 且无 `configure` activity），并在 JS 侧完成 `androidHomeWidgets`、`bindWidgetAvailability`、`offersWidgets`、`WidgetSharedRoot`、`answerWidget` → `respondToWidget` 接线，由默认关闭的 `sand_mobile_android_home_widgets`（字节码交叉引用核验）门控。`classes*.dex` 净收缩 `−122,728` B（`36,418,800 → 36,296,072` B / `−0.3%`）而 DEX 类数增至 `24,396 → 24,483`（`+87`）；`sand_backup_rules.xml`（`676 → 808` B）与 `sand_data_extraction_rules.xml`（`1,240 → 1,472` B）新增 `grok-bot.attest.pending`；`app.config`（`19,551` B）除版本号与 Expo `runtimeVersion`（`d0aaff5aab8b65fd… → 136638c730404b19…` 双键切换，导致 OTA 断档须走原生商店更新）外零差异；`MobileLocalToolRegistry` `*Tool` 注册集不变。
- **客户端 RPC 面（`+10 / −0`）与 Bot 交易/消息/技能面扩张**：Hermes JS（`hbc v98`）由 `47,444,584 → 49,265,620` B（`+1.82` MB / `+3.8%`，函数 `105,152 → 109,232` / `+4,080`，唯一字符串 `131,051 → 134,606` / `+4,367 −812`）。`aiserver.v1.GrokBotService` 由 `211 → 220`（`+9 / −0`，另增裸前缀常量 `aiserver.v1.GrokBotService/`），`aiserver.v1.DashboardService` 由 `81 → 82`（`+1 / −0`：`ResolvePageAddress`）：接线例程购买单（`Get`/`Set`/`ClearGrokBotRoutinePurchase`、`RoutinePurchase*` UI 族、`OrderAutoApproveSwitch*`、`"routine purchase is unreadable by this build"`）、可信消息群组（`List`/`RevokeGrokBotMessagingTrustedGroup`、8 态 `GROK_BOT_MESSAGING_TRUSTED_GROUP_STATE_*`、`TrustedGroupChats` 及 `AndroidSmsDraft*` 卡片）、技能修订历史与回滚（`./bot/[agentId]/skill-history/[skillName].tsx`、`./profile/[agentId]/skill-history/[skillName].tsx`、`ListGrokBotSkillRevisions`、`RevertGrokBotSkill`、`SkillChangeDiff`）、支付方式团队归属（`AssignGrokBotPaymentsTeam`、`DiscardGrokBotPaymentsNeedingATeam`、5 态 `GROK_BOT_PAYMENTS_UNPLACED_CARD_STATE_*`、`can_make_payments`）、签名商品照片与吊销列表（`grok_bot_signed_product_photos` / `grok_bot_photo_proof_revocations` / `withPhotoProof`）、购物建议遥测、Benefits 商店卡、Places 来源署名、Bot 自主例程迁移（`grok_bot_bot_owned_routines`）及第三条新路由 `./chat/[agentId]/suggested/[entryId].tsx`。
- **原生库、资产变更与撤下机制甄别（`−812` 唯一串）**：`1.30.0`（`armeabi-v7a`）与 `1.31.0`（`arm64-v8a`）全部 `40` 个原生 `.so` 库名清单逐项一致；`resources.arsc`（`+12,428` B）、`babygrok-geometry.json`（`+1,691` B，新增 `swatchGradientAngle`/`swatches`/`pushAvatarSchemes`）、`30` 个 16 字符随机名资产与 `4` 个 `META-INF/services/*` 文件常规随构建更新。实质撤下包括输入框 **Talk Pill**（`TalkPill`、`talk-pill-*`、`sand_mobile_composer_talk_pill`）、**MCP App WebView 池**（`McpAppPooledWebViewSlot` / `McpAppWebViewPool` / `useMcpAppWebViewWarmup`）、`1.30.0` 新增的 `NativeHelpers.scanDocument`、`SkillEditorPrewarm*` 以及机票旅客/通行键预订字段（收敛为取消/订单管理），并移除 `sources.mobileComingSoon`、`TeamBotReviewQueue`、`PlayUpdateClient` 及约 `40` 条共享桌面 gate 词表条目。

---

## 上一已收录桌面版本：1.11.3（2026-12-15，官方包 `Last-Modified` 北京时间）

详细改动见 [grok-bot/2026-12-15_1.11.3.md](grok-bot/2026-12-15_1.11.3.md)。

- **三端内容级闭合（macOS 干净回收）与协议/桥零变化**
  - 官方 update API 与 HTTP `HEAD` 元数据确认 `darwin-arm64`、`win32-x64-user`、`linux-x64` 统一为 `1.11.3`（`commitSha: 54b433c79d03a12404eb11ca3cb74992591d2e8a`；API 内部 `rehUrl` 尾段错位自 `1.10.0` 起连续第七版延续于 `…2e80` vs `…2e8a`，`rehUrl` `HEAD` 仍为 `404`；`Last-Modified` 北京时间 `2026-12-15 02:15:59–02:25:18` / UTC `2026-12-14 18:15:59–18:25:18`，无官方更新说明）。干净内容级静态差分（`1.11.2 → 1.11.3`）完整覆盖 **macOS `arm64` `.dmg`（`+8,504` B，偏移 `1,847,296` 处 `app.asar` `+18,840` B，连续两版恢复干净：`839` 个同名文件与 `.deb` 逐字节一致，仅有的 `5` 个 >50% NUL 文件全部为与 `.deb` 一致的合法 WAV 音频资产）、Windows `x64` `Setup.exe`（`+19,536` B，NSIS+7z `@507,716` `app.asar` `+18,995` B）与 Linux `x64` `.deb`（`+38,368` B，`app.asar` `+19,001` B）** 全部三大主包（`1,160 → 1,161` 文件；`AppImage` `+4,369` B / `.rpm` `+23,640` B 仅元数据；`package.json` `128 = 128` 零变化；未运行程序；默认关闭静态接线 ≠ 线上放量）。
  - `electron-main/proto.cjs`（`2,021,845` B，`3330aebef79d092a…`）与 `plugin-zip-archive.cjs`（`ac98788ab461ce80…`）在 `1.11.0`–`1.11.3` 连续四版及三端均**逐字节一致**，`preload.cjs`（`85baec97995018d2…`）、`preload-voice-host.cjs`（`72fd8208401771d5…`）与 `screen-recording-probe.cjs`（`64f0a4930e5f2a6d…`）在三端与 `1.11.2` 逐字节一致（`GrokBotService` `629 = 629`、Protobuf 表 `3,358 = 3,358`、`cursor:` `GrokBotService` 授权通道 `95 = 95`、preload 主边缘标识符 `730 = 730` 零噪声不变，`box:` 通道面美化口径 `44 = 44` 不变）。
- **推荐返积分（Referral Credits）静态接线（默认关闭）**
  - 在 `main-app.cjs`（`+601` B）注册客户端 gate `grok_bot_referral_credits`（`default: false`、`requiresAuthenticatedBootstrap: true`，`main-core.cjs` 主数组 `228 → 229`）及动态配置 `grok_bot_referral_credits_offer`（`grok_bot_`/`sand_`/`apps_` 前缀全 token 面 `454 → 456`、`desktop_` `10 = 10`；Zod schema 与兜底值 `maxCreditUsd: 25`、`paidCreditUsdCents: 1500`、`emailCreditUsdCents: 1000`、`creditTtlDays: null`、`launchAt: null`）。新增本版唯一新 ASAR 文件 `dist/renderer/assets/chunk-referral-credits-*.js`（`1,057` B；chunk 基名 `515 → 516`），导出 gate/launchAt 可见性助手供重构后的既有邀请弹窗 `chunk-bonfire-dialog-*`（`page_viewed`/`code_created`/`code_shared` 遥测与 `ineligible`/`no_code`/`has_code` 状态机）、`chunk-view-*` 与 `index.eager-app-*` 消费，并在 `10` 种语言（`en`/`de`/`nl`/`af`/`es`/`it`/`pl`/`id`/`ha`/`sw`）新增 `+21 / −0` 推荐文案。
- **自动化 `GITHUB_EVENT_KINDS` 白名单对齐（`main-core.cjs`）与其余零逻辑变化**
  - `electron-main/main-core.cjs`（`+62` B）将 `GITHUB_EVENT_KINDS` 由 `13 → 15` 补齐 `pr-closed` 与 `issue-assigned`，对齐 `node-agent-coordinator`（`1.11.2` 已有 `15` 项）与渲染层既有引用（`ORIGIN_EVENT_KINDS` `12` 项不变）。其余全部产物（`main.cjs`、`local-meeting-recorder.cjs`、`node-agent-coordinator`、`local-exec-daemon` 及 `box-screen-viewer` 底层 `300,918` B chunk）均无逻辑改动；`.deb` 同尺寸重编译 `cursor_proclist.node` 与 `tree_sitter_runtime_binding.node`。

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
