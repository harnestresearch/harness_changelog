# Grok Bot 最新版本改动

[English](../grok-bot.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](full/grok-bot.md)

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 128 个历史版本索引（桌面端 101 个 + 移动端 27 个：iOS 23 个 + Android 4 个；`1.3.0`–`1.6.0` 中间桌面版本及 `1.27.0` 等更早 Android 版本尚未单独入仓，桌面端 `1.11.3` 严格覆盖 `1.11.2 → 1.11.3`，桌面端 `1.11.2` 严格覆盖 `1.11.1 → 1.11.2`，桌面端 `1.11.1` 严格覆盖 `1.11.0 → 1.11.1`，桌面端 `1.11.0` 严格覆盖 `1.10.2 → 1.11.0`，桌面端 `1.10.2` 严格覆盖 `1.10.1 → 1.10.2`，桌面端 `1.10.1` 严格覆盖 `1.10.0 → 1.10.1`，桌面端 `1.10.0` 严格覆盖 `1.9.0 → 1.10.0`，桌面端 `1.9.0` 严格覆盖 `1.7.0 → 1.9.0`，桌面端 `1.7.0` 仅覆盖 `1.6.0 → 1.7.0`，Android `1.28.0` 仅覆盖 `1.27.0 → 1.28.0`，Android `1.29.0` 覆盖 `1.28.0 → 1.29.0`，Android `1.30.0` 覆盖 `1.29.0 → 1.30.0`，Android `1.31.0` 覆盖 `1.30.0 → 1.31.0`）见 [grok-bot/README.md](grok-bot/README.md)。

## 最新桌面版本：1.11.3（2026-12-15，官方包 `Last-Modified` 北京时间）

核心亮点见 [grok-bot/2026-12-15_1.11.3.md](grok-bot/2026-12-15_1.11.3.md)，完整技术细节见 [full/grok-bot/2026-12-15_1.11.3.md](full/grok-bot/2026-12-15_1.11.3.md)。

> **核验范围**：官方 update API 与 HTTP `HEAD` 元数据确认 `mac`、`win`、`ubuntu` 统一为 `1.11.3`（`commitSha: 54b433c79d03a12404eb11ca3cb74992591d2e8a`，官方包 `Last-Modified` 北京时间 `2026-12-15 02:15:59–02:25:18` / UTC `2026-12-14 18:15:59–18:25:18`，无官方更新说明），严格对比 `1.11.2 → 1.11.3` 的干净内容级静态实证完整覆盖 **macOS `arm64` `.dmg`、Windows `x64` `Setup.exe` 与 Linux `x64` `.deb` 全部三端主安装包**（macOS `.dmg` `app.asar` 连续两版恢复干净；Linux `AppImage`/`.rpm` 仅核对 API + `HEAD` 元数据，`darwin-x64` 未解包，未运行被测程序，默认关闭的静态接线不代表服务端已放量）。

- **推荐返积分（Referral Credits）静态接线（默认关闭）**：新增默认关闭的特性开关 `grok_bot_referral_credits` 与动态配置 `grok_bot_referral_credits_offer`（兜底单人上限 `$25`、好友订阅返 `$15`、好友连邮箱返 `$10`，有效期与上线时间 `launchAt` 均默认 `null`），新增本版唯一新渲染文件 `chunk-referral-credits` 供既有邀请弹窗 `chunk-bonfire-dialog`、`chunk-view` 与 `index.eager-app` 调用，并在 `10` 种语言中新增 `21` 条推荐文案（移除 `0` 条）。
- **GitHub 自动化触发事件白名单对齐（新增 `pr-closed` 与 `issue-assigned`）**：将 `electron-main/main-core.cjs` 经 constants 桥暴露的 `GITHUB_EVENT_KINDS` 白名单由 `13` 项扩充至 `15` 项，补齐 `pr-closed` 与 `issue-assigned`，与 `node-agent-coordinator`（`1.11.2` 已含完整 `15` 项）及渲染层既有引用对齐。
- **协议层、Preload 桥与其余模块全部零逻辑变化**：`proto.cjs` 与 `plugin-zip-archive.cjs` 连续四版（`1.11.0`–`1.11.3`）在三端逐字节一致（`629` 个 `GrokBotService` RPC 与 `3,358` 张 Protobuf 表不变），`preload.cjs`、`preload-voice-host.cjs` 与 `screen-recording-probe.cjs` 与 `1.11.2` 逐字节一致（`95` 条 `cursor:` 路由与 `730` 个 preload 标识符干净无变化）；其余 bundle 仅轮换构建元数据。

---

## 最新 Android 版本：1.31.0（Android，2026-12-08 Play）

核心亮点见 [grok-bot/2026-12-08_1.31.0.md](grok-bot/2026-12-08_1.31.0.md)，完整技术细节见 [full/grok-bot/2026-12-08_1.31.0.md](full/grok-bot/2026-12-08_1.31.0.md)。_（Google Play 记录发布时刻为北京时间 `2026-12-08 15:40:34`，商店网页自取核对显示美西日期 `"Updated on December 7, 2026"` 与笼统模板 `"Bug fixes and improvements"`，页面不展示 `versionName` 与 `versionCode`。仅基于 APKPure CDN 第三方归档拆分 XAPK `1.30.0`［`versionCode 3527`，`armeabi-v7a` split］→ `1.31.0`［`versionCode 3590`，`arm64-v8a` split；基础 APK 架构无关］只读静态对比；原生 `.so` 仅做库名清单对比未跨架构比对哈希，签名核验为结构级未执行密码学验签，桌面端与 iOS 不在范围，未运行 APK，客户端静态接线不代表服务端已放量。）_

- **Android 主屏小组件原生与 JS 全链路落地（默认关闭，待服务端放量）**：清单唯一新增组件 `GrokBotStatusWidgetProvider`（声明 `enabled=false`），配套 `14` 个 `sand_widget_*` 矢量图/布局/Provider XML 资源（涵盖新手引导、加载、单条状态与不可用四态），并在 JS 侧完成可用性订阅与交互回应接线（`bindWidgetAvailability`、`offersWidgets`、`answerWidget` / `respondToWidget`），由默认关闭的 gate `sand_mobile_android_home_widgets` 动态控制。
- **例程购买单（Routine Purchase）与自动批准开关**：新增 `Get`/`Set`/`ClearGrokBotRoutinePurchase` 三条 RPC 及完整 `RoutinePurchase*` 界面家族（排期、收货地址、支付方式、商品行、摘要与移动端 `OrderAutoApproveSwitch*` 开关），支持 Bot 例程代为下单购买实体商品，并同步接线签名商品照片证明（`grok_bot_signed_product_photos`）与购物建议遥测。
- **可信消息群组（Trusted Groups）与 Android SMS 草稿卡**：新增 `ListGrokBotMessagingTrustedGroups` / `RevokeGrokBotMessagingTrustedGroup` 两条 RPC 与 8 态群组共享状态机（`TrustedGroupChats`、`MessagingTrustedGroupRevokePrompt`），配套 Android SMS 草稿卡片（`AndroidSmsDraft*`）与 Vault 手机号绑定提示文案。
- **Bot 技能修订历史与回滚、支付方式团队归属及 Page/商业扩展**：新增双路由 `./bot/[agentId]/skill-history/[skillName].tsx` 与 `./profile/[agentId]/skill-history/[skillName].tsx`，配套 diff 视图与回滚接口（`ListGrokBotSkillRevisions`、`RevertGrokBotSkill`）；新增支付方式团队归属/清理接口（`AssignGrokBotPaymentsTeam`、`DiscardGrokBotPaymentsNeedingATeam`）、`DashboardService/ResolvePageAddress`、Benefits 商店卡、Places 来源署名与 Bot 自主例程迁移引导。
- **三块旧机制撤下、机票下单收敛与 OTA 断档**：撤下输入框语音 **Talk Pill**（`sand_mobile_composer_talk_pill`）、**MCP App WebView 池**、`1.30.0` 刚接入的 `NativeHelpers.scanDocument` 文档扫描桥及 `SkillEditorPrewarm`；机票预订面收敛为订单管理与取消确认；备份规则新增 `grok-bot.attest.pending`；Expo `runtimeVersion` 双键变更造成 OTA 断档，`1.30.0` 旧版须通过原生更新升级。

---

## 上一已收录桌面版本：1.11.2（2026-12-12，官方包 `Last-Modified` 北京时间）

核心亮点见 [grok-bot/2026-12-12_1.11.2.md](grok-bot/2026-12-12_1.11.2.md)，完整技术细节见 [full/grok-bot/2026-12-12_1.11.2.md](full/grok-bot/2026-12-12_1.11.2.md)。

> **核验范围**：官方 update API 与 HTTP `HEAD` 元数据确认 `mac`、`win`、`ubuntu` 统一为 `1.11.2`（`commitSha: fbd6f860e21a4bbff413c1768682f7b80d35cee2`，官方包 `Last-Modified` 北京时间 `2026-12-12 12:12:51–12:19:00` / UTC `04:12:51–04:19:00`，无官方更新说明），严格对比 `1.11.1 → 1.11.2` 的干净内容级静态实证完整覆盖 **macOS `arm64` `.dmg`、Windows `x64` `Setup.exe` 与 Linux `x64` `.deb` 全部三端主安装包**（`1.11.1` 的 macOS `.dmg` `app.asar` extent 分片伪影本版未复现；Linux `AppImage`/`.rpm` 仅核对 API + `HEAD` 元数据，`darwin-x64` 未解包，未运行被测程序，无开关静态接线不代表服务端已放量）。

- **语音通话图片通道 `show-pictures` / `openingPictures` 与共享拍照复用模块**：跨 `preload.cjs`、`main-core.cjs`、`preload-voice-host.cjs` 与 `main-app.cjs` 同步静态接线语音通话传图能力（最多 `2` 张含 Apple `.heic`/`.heif`/`.hif` 的 base64 data URL 图片，`XAI_IMAGE_BUFFER = 2`，注入 xAI Realtime `input_image.update`），并将 `chunk-reference-photo-dialog` 中的画布 JPEG 捕获助手抽离为本版唯一新渲染文件 `chunk-try-on-photos` 复用至主入口、Spotlight 与 eager-app。
- **附件预上传 Store 多会话作用域重构与在途取消补完**：将 `main-app.cjs` 附件预上传 store 改为按 `(agentId, sessionId)` 会话分域存储（并发闸门计入 `parked` 条目上限 `12`），并在中止时等待已发出的 `beginGrokBotAttachmentUpload` 在途请求完成而非中途丢弃。
- **Windows 原子写 `renameSync` 专属重试修复**：在共享 fs 工具中为同步原子写新增仅 `win32` 生效的 `renameWithRetry`（`EBUSY`/`EPERM`/`EACCES` 下按 `10`/`20`/`40`/`80`/`160` ms 以 `Atomics.wait` 退避），落入 `main-core`、`local-exec-daemon`、`node-agent-coordinator`、`main` 与 `local-meeting-recorder` 五个 bundle，macOS 与 Linux 行为保持零变化。
- **结构化遥测升级、Spotlight 快捷键重注册、逐帧导航守卫与本地 CUA 容错**：将主进程约 `25` 处告警转为结构化事件并透传原始 `Error` 对象（`screen-recording-probe` 收敛为 `{ error: Error }`），新增 macOS 全局快捷键 `2` 秒轮询重注册（`spotlight.shortcut-retry`）与 `will-frame-navigate` 逐帧校验，并在 `local-exec-daemon` 本地 CUA 边车轮询中新增 `closed_without_reply` 重试分类。
- **协议层、特性开关与渲染层文案全部零变化**：`proto.cjs` 连续三版（`1.11.0`–`1.11.2`）在三端逐字节一致（`629` 个 `GrokBotService` RPC、`3,358` 张 Protobuf 表、`95` 条 `cursor:` 路由、`45` 条 `box:` 通道、`228`/`454`/`10` 三类特性开关面及 `730` 个 preload 标识符不变；渲染层非 UUID 字符串 `+0 / −0`）。

---

## 近期主版本基线：1.0.1（2026-11-11）

核心亮点见 [grok-bot/2026-11-11_1.0.1.md](grok-bot/2026-11-11_1.0.1.md)，完整技术细节见 [full/grok-bot/2026-11-11_1.0.1.md](full/grok-bot/2026-11-11_1.0.1.md)。

- **Spotlight 快捷输入面板与桌面体验升级**：新增 Spotlight 式全局快捷输入栏、窗口位置与最大化状态记忆、聊天代码块语法高亮、语言选择器国旗图标，并完成桌面底层运行时首次大版本升级。
- **状态提示音（Status Chimes）与语音连通性诊断**：支持在任务发送、结果返回、等待确认与出错时播放轻柔提示音，并在语音通话受网络、区域或证书阻断时给出明确原因诊断。
- **iMessage 群聊、电商结账与出行卡片**：支持读取与退出 iMessage 群聊、手机号短信验证码绑定，新增购物车发起/取消结账、租车卡片、机票点击预订以及虚拟试穿照片管理。
- **隐私模式、Passkey 登录、Agent Store 与团队治理合入正式版**：全面合入用户隐私模式与训练数据授权开关、Passkey 通行密钥登录、1Password 凭据接入、日历/会议与交互式审批消息卡、Agent Store 应用市场及企业消费限额与连接器管控能力。
