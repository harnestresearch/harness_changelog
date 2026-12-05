# Grok Bot 最新版本改动

[English](../grok-bot.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](full/grok-bot.md)

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 118 个历史版本索引（桌面端 93 个 + 移动端 25 个：iOS 23 个 + Android 2 个；`1.3.0`–`1.6.0` 中间桌面版本及 `1.27.0` 等更早 Android 版本尚未单独入仓，桌面端 `1.7.0` 仅覆盖 `1.6.0 → 1.7.0`，Android `1.28.0` 仅覆盖 `1.27.0 → 1.28.0`，Android `1.29.0` 覆盖 `1.28.0 → 1.29.0`）见 [grok-bot/README.md](grok-bot/README.md)。

## 最新桌面版本：1.7.0（2026-12-03，官方包 `Last-Modified` 北京时间）

核心亮点见 [grok-bot/2026-12-03_1.7.0.md](grok-bot/2026-12-03_1.7.0.md)，完整技术细节见 [full/grok-bot/2026-12-03_1.7.0.md](full/grok-bot/2026-12-03_1.7.0.md)。

> **核验范围**：官方 update API 与 HTTP `HEAD` 元数据确认 `mac`、`ubuntu`、`win` 统一为 `1.7.0`（`commitSha: 6a60430c0dc190e5160df6a7fc69e7d674205e1f`，官方包 `Last-Modified` 北京时间 `2026-12-03 12:15:18–12:28:01`，无官方更新说明），但**逆向静态实证仅覆盖 macOS `arm64` `.dmg` 与 Linux `x64` `.deb` 双包**并严格对比 `1.6.0 → 1.7.0`（Windows `Setup.exe` 仅核对元数据未下载，Linux `AppImage` 与 `darwin-x64` 未解包，未运行被测程序，客户端静态接线不代表服务端已放量，且多组新增协议为桌面零调用点的 proto-only 定义）。

- **团队网络 / Tailnet 阻断体系（手动 Tailscale 登录退场）**：打通特性开关（`grok_bot_network_block_notice`）、preload 策略查询/上报（`getTeamNetworkAccess` / `reportNetworkBlock`）与多语言阻断诊断文案全链路，在企业网络屏蔽 Grok Bot 或远程电脑时给出自动重连与健康提示，同期移除旧版 `"Sign in to Tailscale"` 手动浏览器登录文案族与 `DiscoverTeamTailnetSuffix` 流程。
- **应用内远程屏幕观看与接管（`box-screen-viewer` / noVNC）**：内置新 noVNC 客户端模块（引入 `@novnc/novnc`），在严格 CSP 自定义协议与独立 webview 分区下与 `EnsureSandBox` 新增屏幕套接字字段及同源 `wss` 主机校验全链路接线，支持应用内查看或接管远程屏幕（客户端接线完整，线上放量取决于服务端）。
- **应用发布条款审批、组织可见性与 Cloud Agent Live Preview**：新增发布条款同意与团队管理员审批文案、组织级应用可见性控制，以及端到端 Cloud Agent **Live preview** 预览 webview（`openCloudAgentLivePreview` / `closeCloudAgentLivePreview`，关闭清理存储），同期下线旧版 auto-publish 开关。
- **iMessage / RCS 手机联动、机票退改与 Page 按次审批**：新增 iMessage/RCS 手机短信联动文案并将短信计费阻断文案更名为 `"Grok Build account"` / `"Grok Build plan"`，新增机票取消/退款报价卡与拥有者卡担保授权提示（`FlightCancel` / `FlightBookings`），并落地 Page 运行 routine/工具按次授权（`"Is it ok for this Page to run a routine?"`）、SharePoint 团队连接提示与过期小组件遥测。
- **任务状态改版、38 语言 Canvas 组件库与 Proto-Only 协议扩容**：翻新任务状态标签（`"Waiting for you"`、`"Asked the agent"`、`"Needs review"`、`"In queue"`、`"Coming up"`），更新多机连接与 dev server/管理员初始化脚本失败提示，新增 38 语言 UI 组件目录（`kit-locales` + `@anysphere/canvas-components`），并补充 SCIM/Okta Bot 创建文案以及回复建议、外呼检查、消息编辑、金库团队指派等 proto-only 协议定义。

---

## 最新 Android 版本：1.29.0（Android，2026-12-01 Play）

核心亮点见 [grok-bot/2026-12-01_1.29.0.md](grok-bot/2026-12-01_1.29.0.md)，完整技术细节见 [full/grok-bot/2026-12-01_1.29.0.md](full/grok-bot/2026-12-01_1.29.0.md)。_（Google Play 记录发布时刻为北京时间 `2026-12-01 08:40:25`，商店网页复核缓存仍显示 `"Updated on Nov 30, 2026"` 与笼统模板 `"Bug fixes and improvements"`。仅基于 APKPure CDN 第三方归档 `arm64-v8a` 拆分 XAPK `1.28.0`［`versionCode 3371`］→ `1.29.0`［`versionCode 3473`］只读静态对比；网页触发反自动化校验导致 APKPure 公示 SHA-256 未能核对，签名核验为结构级未跑 `apksigner`，iOS/桌面端不在范围，未运行 APK，客户端静态接线不代表服务端已放量。）_

- **JS 层功能大版本与原生更新断档**：变更几乎集中在 JS 层（Hermes bundle `+1.93` MB / `+4,658` 函数），原生层近乎零变动（`classes*.dex` 净 `+2.5` KB，`50` 条权限、`70` 项清单组件与 `MobileLocalToolRegistry` 逐项不变），同时 Expo `runtimeVersion` 变更造成 OTA 断档，旧版须走原生更新。
- **旅行监控、到达/离开触发文案与地点卡片**：新增航班与包裹追踪建议模板（`"Watch flight"`、`"Watch package"`、延误/送达提醒、`"when I should leave"`）、航班与票券视图、租车详情路由、酒店完整预订提示、演出票务与 `PlaceDetailPage` 地点卡片（`"Find parking nearby"`、`"Directions"`），并在 `expo-location` 中加入“到达/离开触发任务”定位授权文案（Android 后台定位仍关）。
- **Pages 可执行化（`tools` / `routines`）与页内自动化**：移动端 Pages 支持 `definePage({ tools, routines })` 校验、routine 编辑/暂停/恢复/删除生命周期、页内连接器授权弹层与管理员关闭提示、页内触发自动化（`RunGrokBotAgentAutomationFromPage` / `ReportGrokBotPageOpened`）、页面质量反馈/摘要及挂靠具体 Bot 的技能库路由。
- **购买自动批准、试穿体检与多账号 / Intune SSO**：落地免确认税费/运费直接购买的自动批准设置（`SetGrokBotPurchaseAutoApprove` + 新 OpenIAP 购买取消插件）、Shop 试穿档案照体检（`CheckGrokBotTryOnPhotos` 与人脸聚焦引导动画）、全账号 Bot 永久共享邮箱与 ETA/先审后发邮件草稿、深链邀请同事（`/settings/invite-teammates`）、多账号与单机多团队切换及 **Microsoft Intune 经 Microsoft Edge 单点登录**、股票/加密/期权持仓卡片、线程过滤/星标/搜索，同步重编码 `28` 张天气图标并新增 `"Wintry mix"`、内置 QR 码渲染，且 `babygrok-geometry.json` 自 `1.26.0` 以来首次落地 `turkey` 形状。

---

## 上一已收录桌面版本：1.2.0（2026-11-17，官方包 `Last-Modified` 北京时间）

核心亮点见 [grok-bot/2026-11-17_1.2.0.md](grok-bot/2026-11-17_1.2.0.md)，完整技术细节见 [full/grok-bot/2026-11-17_1.2.0.md](full/grok-bot/2026-11-17_1.2.0.md)。

> **核验范围**：官方 update API 与 `HEAD` 元数据覆盖 `mac`、`ubuntu`、`win` 统一 `1.2.0`，但**逆向静态实证仅覆盖 Linux `x64` `.deb` 与 macOS `arm64` `.dmg` 双包**（Windows 安装包仅核对元数据未下载，`darwin-x64` 与 `AppImage` 未分析，且未运行被测程序——客户端协议、preload、开关与文案存在不代表后端已开放或线上可用）。

- **Slack 工作区安装状态机与第三方连接管理**：新增团队级 Slack 工作区查询、安装与卸载状态机及 `"Connect Slack"` / `"Return to Slack"` 文案，并支持按 Bot 维度列出或断开已授权第三方应用（配 `grok_bot_connected_apps_settings` 开关）。
- **技能版本回滚、公开 Changelog、订单状态、文件预览与航班文案**：新增 Skill 历史版本查询/回滚接口、变更对比视图与团队发布提示，上线面向客户端的公开只读 Changelog 接口、购物订单状态与消息联系人头像查询、区分 Bot 与用户存储的 Agent 文件读取解析与预览/资料库开关、5 条航班检索进度文案，并将状态兜底文案更新为 `"Grok's servers did not report a status"`。
- **MCP 安全治理、Microsoft 365 管理员审批与 Squarespace 连接器**：为 MCP 服务补充 Grok SSO 登录标记与组织拦截原因文案，落地团队 MCP 白名单字段与“仅连接器”（`grokConnectorsOnly`）受限模式，内置连接器目录新增 Squarespace（`mcp.squarespace.com`），补充 Microsoft 365 五件套图标与租户管理员审批（admin consent）引导文案，同时移除桌面端 MCP 应用 iframe `unsafe-eval` 开关与 `allowEval`。
- **Cloud Agent App Secrets 客户端接线、登出切号与安全管控**：将 `1.1.0` 协议层 **App Secrets** 子系统的 5 个方法首次接线至桌面端 preload，`logoutCursor` 支持登出后直切目标账号（`switchToAccountId`），新增可关闭的更新重启提示、团队“指定共享人”模式与企业席位授权状态、更严格的本地工具审批目标提示，以及默认关闭的沙箱系统代理自动跟随开关（`sand_system_proxy_auto`）。
- **Android 设备控制工具位与客户端资产调整**：静态代理工具注册表与本地审批枚举新增 `AndroidControlDevice`，同时从该注册表移除 `CreateTask`、`ReadTask`、`UpdateTask`、`DeleteTrackedTasks` 四个任务 CRUD 工具项（`UpdateTrackedTaskTags` 与任务状态描述字段保留，非产品全部任务功能下线）；客户端移除 `grok_bot_factories` 开关、4 个 Factory preload 遥测方法及相关前端分块（底层 Factory RPC/Protobuf 保留）；移除独立 `telegram.png` / `whatsapp.png` 图标文件但保留包内平台字符串，属静态资源重组。

---

## 近期主版本基线：1.0.1（2026-11-11）

核心亮点见 [grok-bot/2026-11-11_1.0.1.md](grok-bot/2026-11-11_1.0.1.md)，完整技术细节见 [full/grok-bot/2026-11-11_1.0.1.md](full/grok-bot/2026-11-11_1.0.1.md)。

- **Spotlight 快捷输入面板与桌面体验升级**：新增 Spotlight 式全局快捷输入栏、窗口位置与最大化状态记忆、聊天代码块语法高亮、语言选择器国旗图标，并完成桌面底层运行时首次大版本升级。
- **状态提示音（Status Chimes）与语音连通性诊断**：支持在任务发送、结果返回、等待确认与出错时播放轻柔提示音，并在语音通话受网络、区域或证书阻断时给出明确原因诊断。
- **iMessage 群聊、电商结账与出行卡片**：支持读取与退出 iMessage 群聊、手机号短信验证码绑定，新增购物车发起/取消结账、租车卡片、机票点击预订以及虚拟试穿照片管理。
- **隐私模式、Passkey 登录、Agent Store 与团队治理合入正式版**：全面合入用户隐私模式与训练数据授权开关、Passkey 通行密钥登录、1Password 凭据接入、日历/会议与交互式审批消息卡、Agent Store 应用市场及企业消费限额与连接器管控能力。
