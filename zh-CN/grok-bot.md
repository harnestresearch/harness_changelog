# Grok Bot 最新版本改动

[English](../grok-bot.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](full/grok-bot.md)

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 126 个历史版本索引（桌面端 99 个 + 移动端 27 个：iOS 23 个 + Android 4 个；`1.3.0`–`1.6.0` 中间桌面版本及 `1.27.0` 等更早 Android 版本尚未单独入仓，桌面端 `1.11.1` 严格覆盖 `1.11.0 → 1.11.1`，桌面端 `1.11.0` 严格覆盖 `1.10.2 → 1.11.0`，桌面端 `1.10.2` 严格覆盖 `1.10.1 → 1.10.2`，桌面端 `1.10.1` 严格覆盖 `1.10.0 → 1.10.1`，桌面端 `1.10.0` 严格覆盖 `1.9.0 → 1.10.0`，桌面端 `1.9.0` 严格覆盖 `1.7.0 → 1.9.0`，桌面端 `1.7.0` 仅覆盖 `1.6.0 → 1.7.0`，Android `1.28.0` 仅覆盖 `1.27.0 → 1.28.0`，Android `1.29.0` 覆盖 `1.28.0 → 1.29.0`，Android `1.30.0` 覆盖 `1.29.0 → 1.30.0`，Android `1.31.0` 覆盖 `1.30.0 → 1.31.0`）见 [grok-bot/README.md](grok-bot/README.md)。

## 最新桌面版本：1.11.1（2026-12-11，官方包 `Last-Modified` 北京时间）

核心亮点见 [grok-bot/2026-12-11_1.11.1.md](grok-bot/2026-12-11_1.11.1.md)，完整技术细节见 [full/grok-bot/2026-12-11_1.11.1.md](full/grok-bot/2026-12-11_1.11.1.md)。

> **核验范围**：官方 update API 与 HTTP `HEAD` 元数据确认 `mac`、`win`、`ubuntu` 统一为 `1.11.1`（`commitSha: 67ecf8bbbfe86f0920c3e9f52850c082312efed2`，官方包 `Last-Modified` 北京时间 `2026-12-11 17:08:40–17:16:21` / UTC `09:08:40–09:16:21`，无官方更新说明）。严格对比 `1.11.0 → 1.11.1` 的干净内容级静态实证覆盖 **Linux `x64` `.deb`** 与 **Windows `x64` `Setup.exe`**，而 **macOS `arm64` `.dmg`** 因 `1.11.1` 卷内 `app.asar` 存在 extent 分片，核验口径收敛为 ASAR 头部文件尺寸清单（`1,159 = 1,159` 文件、唯一尺寸变化为 `main-app.cjs` `+43` B）与已 SHA 验证的核心 bundle（Linux `AppImage`/`.rpm` 仅核对 API + `HEAD` 元数据，`darwin-x64` 未解包，未运行被测程序）。

- **收紧附件上传初始化阶段的重试、取消与令牌清理逻辑**：`electron-main/main-app.cjs`（三端同增量 `+43` B，系本版唯一逻辑改动）在 `beginGrokBotAttachmentUpload` 返回后先统一捕获非空 `uploadToken`，再执行 `AbortSignal.throwIfAborted()` 与 mode 分派（在途取消仍可经异常清理路径调用 `abortGrokBotAttachmentUpload` 释放服务端会话），并改为在重试回调开头显式检查 `throwIfAborted()` 且对 `begin` RPC 固定使用 `20` 秒 `{ timeoutMs }` 常量选项。
- **微补丁版本，协议层、Preload、特性开关与文案全部零变化**：`proto.cjs`、`preload.cjs`、`preload-voice-host.cjs` 三端均与 `1.11.0` 逐字节一致（`629` 个 `GrokBotService` RPC、`3,358` 张 Protobuf 表、`95` 条 `cursor:` `GrokBotService` 路由、`730` 个 preload 标识符、`228`/`454`/`10` 三类特性开关面全部不变；渲染层非 UUID 字符串 `+0 / −0`，chunk 基名零增减）。

---

## 最新 Android 版本：1.31.0（Android，2026-12-08 Play）

核心亮点见 [grok-bot/2026-12-08_1.31.0.md](grok-bot/2026-12-08_1.31.0.md)，完整技术细节见 [full/grok-bot/2026-12-08_1.31.0.md](full/grok-bot/2026-12-08_1.31.0.md)。_（Google Play 记录发布时刻为北京时间 `2026-12-08 15:40:34`，商店网页自取核对显示美西日期 `"Updated on December 7, 2026"` 与笼统模板 `"Bug fixes and improvements"`，页面不展示 `versionName` 与 `versionCode`。仅基于 APKPure CDN 第三方归档拆分 XAPK `1.30.0`［`versionCode 3527`，`armeabi-v7a` split］→ `1.31.0`［`versionCode 3590`，`arm64-v8a` split；基础 APK 架构无关］只读静态对比；原生 `.so` 仅做库名清单对比未跨架构比对哈希，签名核验为结构级未执行密码学验签，桌面端与 iOS 不在范围，未运行 APK，客户端静态接线不代表服务端已放量。）_

- **Android 主屏小组件原生与 JS 全链路落地（默认关闭，待服务端放量）**：清单唯一新增组件 `GrokBotStatusWidgetProvider`（声明 `enabled=false`），配套 `14` 个 `sand_widget_*` 矢量图/布局/Provider XML 资源（涵盖新手引导、加载、单条状态与不可用四态），并在 JS 侧完成可用性订阅与交互回应接线（`bindWidgetAvailability`、`offersWidgets`、`answerWidget` / `respondToWidget`），由默认关闭的 gate `sand_mobile_android_home_widgets` 动态控制。
- **例程购买单（Routine Purchase）与自动批准开关**：新增 `Get`/`Set`/`ClearGrokBotRoutinePurchase` 三条 RPC 及完整 `RoutinePurchase*` 界面家族（排期、收货地址、支付方式、商品行、摘要与移动端 `OrderAutoApproveSwitch*` 开关），支持 Bot 例程代为下单购买实体商品，并同步接线签名商品照片证明（`grok_bot_signed_product_photos`）与购物建议遥测。
- **可信消息群组（Trusted Groups）与 Android SMS 草稿卡**：新增 `ListGrokBotMessagingTrustedGroups` / `RevokeGrokBotMessagingTrustedGroup` 两条 RPC 与 8 态群组共享状态机（`TrustedGroupChats`、`MessagingTrustedGroupRevokePrompt`），配套 Android SMS 草稿卡片（`AndroidSmsDraft*`）与 Vault 手机号绑定提示文案。
- **Bot 技能修订历史与回滚、支付方式团队归属及 Page/商业扩展**：新增双路由 `./bot/[agentId]/skill-history/[skillName].tsx` 与 `./profile/[agentId]/skill-history/[skillName].tsx`，配套 diff 视图与回滚接口（`ListGrokBotSkillRevisions`、`RevertGrokBotSkill`）；新增支付方式团队归属/清理接口（`AssignGrokBotPaymentsTeam`、`DiscardGrokBotPaymentsNeedingATeam`）、`DashboardService/ResolvePageAddress`、Benefits 商店卡、Places 来源署名与 Bot 自主例程迁移引导。
- **三块旧机制撤下、机票下单收敛与 OTA 断档**：撤下输入框语音 **Talk Pill**（`sand_mobile_composer_talk_pill`）、**MCP App WebView 池**、`1.30.0` 刚接入的 `NativeHelpers.scanDocument` 文档扫描桥及 `SkillEditorPrewarm`；机票预订面收敛为订单管理与取消确认；备份规则新增 `grok-bot.attest.pending`；Expo `runtimeVersion` 双键变更造成 OTA 断档，`1.30.0` 旧版须通过原生更新升级。

---

## 上一已收录桌面版本：1.11.0（2026-12-11，官方包 `Last-Modified` 北京时间）

核心亮点见 [grok-bot/2026-12-11_1.11.0.md](grok-bot/2026-12-11_1.11.0.md)，完整技术细节见 [full/grok-bot/2026-12-11_1.11.0.md](full/grok-bot/2026-12-11_1.11.0.md)。

> **核验范围**：官方 update API 与 HTTP `HEAD` 元数据确认 `mac`、`win`、`ubuntu` 统一为 `1.11.0`（`commitSha: 01cdb5240ce35b5568f47d850ee95710c93903cf`，官方包 `Last-Modified` 北京时间 `2026-12-11 03:43:50–03:50:58` / UTC `2026-12-10 19:43:50–19:50:58`，无官方更新说明），**逆向静态实证完整覆盖 macOS `arm64` `.dmg`、Windows `x64` `Setup.exe` 与 Linux `x64` `.deb` 全部三端主安装包**并严格对比 `1.10.2 → 1.11.0`（核心协议、preload、voice-host 与 local-exec 产物已验证三端逐字节一致；Linux `AppImage`/`.rpm` 仅核对 API + `HEAD` 元数据，`darwin-x64` 未解包，未运行被测程序，客户端静态接线不代表服务端已放量）。

- **Windows 本地电脑控制（CUA）与元素恢复栈**：`local-exec-daemon` 新增 `16` 个 `computer_use_*` 工具、`cursor-cua-sidecar.exe`（`x86_64`/`aarch64`）边车传输与 `anysphere/element-recovery` 元素恢复，主进程绑定 `sand_enable_local_cua_windows` / `sand_local_cua_element_recovery` 开关，渲染层新增 Windows CUA 目录模块。
- **语音通话 Harness 接线、扩展 `box:` IPC 与新语音人格**：桌面 `cursor:` wire 新增 `VoiceCallHarnessSession`/`Tool`、`MintSandVoiceCallSecret` 与 `SetGrokBotAgentVoice`，同步新增 `11` 条 `box:` IPC 通道（Agent 增删查、宿主/MCP 设置、语音通话状态/录制/在线态）、`voice-call-harness-legs` 渲染模块与第 `41` 个语音人格 `claudia`。
- **购物车直连 Wire、SMS 手机号绑定与协调器新工具**：将购物车操作迁上 `cursor:` wire 直连并接入图片预描述（`StartGrokBotImagePrecaption`）；桌面接线短信验证码/二维码绑定手机号（`Send`/`ConfirmGrokBotMessagingPhoneCode`、`reportPhoneCallRecordingPlay`）；协调器新增 `FlightChange`、`OfferMessagingSetup`、`ReportEventListings`、`SetPurchaseAutoApprove` 四项工具。
- **Vault 环境变量密钥、Projects、Skill Diff 卡、STL 3D 预览与用量限额卡**：落地金库环境变量密钥（`grok_bot_vault_env_secrets`、管理弹窗与沙箱 `ShellArgs.secret_scope_ids`）、Projects（`grok_bot_projects`）、按轮次审阅的 Skill Diff 卡片（`grok_bot_skill_diff_cards`）、聊天内联 STL 3D 模型预览（`sand_desktop_stl_preview` + `stl-loader.worker`）、用量限额引导卡（`reportUsageLimitCard`）、Page 角色化访问审批、Agent 偏好试用/接收人/反馈接线及 `notify_only_me` 线程回复状态。
- **桌面端撤下多人群聊房间共享与大规模协议扩张**：客户端整体撤下多人群聊房间共享面（`main-core` 主数组移除 `grok_bot_multiplayer`、`cursor:` wire 移除 `CreateGrokBotRoom`、渲染层移除跨机房间共享文案，服务端 RPC 定义仍在 `proto.cjs` 保留），同时 `GrokBotService` 新增 `+23` 个 Unary RPC（`606 → 629`）与 `+102` 张 Protobuf 表（含桌面端 proto-only 的 Support Share、Checkpoint Trace、客户自托管 Worker 团队管理、SCIM 管理与 MCP 调用拒绝协议族）。

---

## 近期主版本基线：1.0.1（2026-11-11）

核心亮点见 [grok-bot/2026-11-11_1.0.1.md](grok-bot/2026-11-11_1.0.1.md)，完整技术细节见 [full/grok-bot/2026-11-11_1.0.1.md](full/grok-bot/2026-11-11_1.0.1.md)。

- **Spotlight 快捷输入面板与桌面体验升级**：新增 Spotlight 式全局快捷输入栏、窗口位置与最大化状态记忆、聊天代码块语法高亮、语言选择器国旗图标，并完成桌面底层运行时首次大版本升级。
- **状态提示音（Status Chimes）与语音连通性诊断**：支持在任务发送、结果返回、等待确认与出错时播放轻柔提示音，并在语音通话受网络、区域或证书阻断时给出明确原因诊断。
- **iMessage 群聊、电商结账与出行卡片**：支持读取与退出 iMessage 群聊、手机号短信验证码绑定，新增购物车发起/取消结账、租车卡片、机票点击预订以及虚拟试穿照片管理。
- **隐私模式、Passkey 登录、Agent Store 与团队治理合入正式版**：全面合入用户隐私模式与训练数据授权开关、Passkey 通行密钥登录、1Password 凭据接入、日历/会议与交互式审批消息卡、Agent Store 应用市场及企业消费限额与连接器管控能力。
