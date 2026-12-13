# Claude 最新版本改动

[English](../claude.md) | 简体中文 · **精简版 (Highlight)** | [完整详情 (Full Detail)](full/claude.md)

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 554 个历史版本索引（桌面端 253 个 + 移动端 301 个）见 [claude/README.md](claude/README.md)。

## 最新桌面版本：19.9903.0（macOS / Windows，2026-12-10）

核心亮点见 [claude/2026-12-10_19.9903.0.md](claude/2026-12-10_19.9903.0.md)，完整技术细节见 [full/claude/2026-12-10_19.9903.0.md](full/claude/2026-12-10_19.9903.0.md)。_（macOS `RELEASES.json` `pub_date` 北京时间 `2026-12-10 15:16:09` / `2026-12-10T07:16:09Z`；Windows `RELEASES` 源北京时间 `2026-12-11 00:12:06` / `2026-12-10T16:12:06Z`；共享构建产物 ID `12b14dcbe79700be693fe7914cb6e58b278f80f9`；距 `18.57950.2` 在 macOS 约 11 小时、Windows 约 19.5 小时；官方未发布更新说明。基于官方 macOS `darwin-universal` `.zip` 与 Windows `win32-x64` `.msix` 对 `18.57950.2 → 19.9903.0` 的静态对比。不含 Linux：`2026-12-11` 实拉官方 APT 索引［共 `78` 个包］已收录 `claude-desktop 18.57950.2` 与 `19.9903.0` `.deb`［`204.8 MB`］，本对比未解包；后续热修 `19.9903.1` 亦未纳入。未执行 macOS `codesign` 信任链或 Windows Authenticode/BlockMap 全量验签，未运行任何包体，静态在场不代表运行时行为或已全量放量。）_

- **`18.x → 19.x` 实质版本升级：Electron `45.7.0`、原生重建潮与 `ML-KEM-768 + X25519` 后量子混合 KEM**：双端同步将 Electron 由 `45.6.1` 升级至 `45.7.0`（macOS `.zip` `+2.84 MB`、Windows `.msix` `+1.90 MB`，包成员零增删；`9` 项 Fuses、签名证书链与 macOS entitlements 不变），原生层出现全面重建潮（`claude-native-binding.node` `+461 KB` / `+631 KB`、`computer_use.node`、`swift_addon.node`、`claude-ios-sim`、`cowork-svc.exe` 及 `smol-bin` 虚拟机镜像［macOS `arm64` `+1 MB`、Win VHDX 约 `27.7 MB`］）；双端新增字节同件的 `mlkem768x25519` 后量子混合 KEM 模块及 RustCrypto PQ crate 署名（`ml-kem 0.3.4`、`x25519-dalek`、`sha3`、`keccak`），Windows `AppxManifest.xml` 新增隐藏应用入口 `ClaudeDirect`。
- **跨设备配置迁移、企业许可/托管云供应商与开发/科学新工作流**：桌面英文文案（`en-US` `+146 / −108` 键至 `2,344` 键）新增“other Claude setup”跨机迁移（批量导入 MCP、插件、扩展、skills 与 Artifacts）、组织服务器 Anthropic 许可校验、SSH 远程主机细粒度诊断、iOS 模拟器操控授权、Claude Science “your-own-compute”自带算力授权、Apple Xcode 插件接入（Xcode 27+）、Remote Control/听写/用量限额改版与 Cowork 磁盘清理，配套 `managedConfigSchemas.js`（`+16.4 KB`）新增 `anthropicAws` 与 `anthropicGoogleCloud`。
- **Web 前端大重构（`React 19.3.1`）与三处跨平台合流打破**：`ion-dist.asar` 重构（`8,682 → 6,939` 文件、React `19.2.7 → 19.3.1`、`highlightWorker` 换装、`en-US` `+1,600` 键至 `53,085` 键），`model-catalog` 推进 `7355 → 7400` 而 CLI 清单（`2.1.341`）、Agent SDK（`0.3.341`）与 `eipc`（`32` 通道）保持不变；三项跨平台一致状态被打破——`ion-dist.asar` 退回双端独立构建（Win 多 `+1.59 MB`），非英语翻译分化（Win 拉满而 macOS 每语种滞后 `48–60` 桌面键与 `1,423` Web 键），macOS `bundled-skills` 回退至 `2026-11-18`。

---

## 上一桌面版本：18.57950.2（macOS / Windows，2026-12-10）

核心亮点见 [claude/2026-12-10_18.57950.2.md](claude/2026-12-10_18.57950.2.md)，完整技术细节见 [full/claude/2026-12-10_18.57950.2.md](full/claude/2026-12-10_18.57950.2.md)。_（macOS `RELEASES.json` `pub_date` 北京时间 `2026-12-10 04:06:23` / `2026-12-09T20:06:23.018Z`；Windows `RELEASES` 源北京时间 `2026-12-10 04:46:59`；共享构建产物 ID `a2c398029e0bbd446dd069781ec3fae5d4c37b59`；距 `18.57950.1` 约 24.5 小时；官方未发布更新说明。基于官方 macOS `darwin-universal` `.zip` 与 Windows `win32-x64` `.msix` 对 `18.57950.1 → 18.57950.2` 的静态对比。不含 Linux：`2026-12-10` 实拉官方 APT 索引［共 `76` 个包］已上架 `claude-desktop 18.57950.1` `.deb`，`18.57950.2` `.deb` 尚未发布。未执行 macOS `codesign` 信任链或 Windows Authenticode/BlockMap 全量验签，未运行任何包体，静态在场不代表运行时行为或已全量放量。）_

- **隔日维护热修与非英语翻译质量复审**：双端包成员零增零删（macOS `.zip` `−93.4 KB`，Windows `.msix` `−86.5 KB`），连续第二版保持 `ion-dist.asar` 双端逐字节同件（`−21` B，`8,682` 个内部文件）；桌面端（`2,296` 键）与 Web 前端（`51,485` 键）的 `en-US` 文案及 `managedConfigSchemas.js` 均零变化，仅对桌面 `25` 个与 Web `10` 个非英语语言包做措辞与语法润色（双端保持 `42 / 43` 个桌面语言文件字节一致）。
- **内嵌引擎三件套与内置技能同步推进**：内嵌 Claude Code CLI 清单（`2.1.337 → 2.1.341`）、模型目录 `model-catalog`（`7260 → 7355`）与 Agent SDK（`0.3.337 → 0.3.341`，worker chunk `−118.9 KB`，主导双端 `app.asar` 净缩）全部更新，配套 `bundled-skills` 双端同步前进（`2026-12-09`）、`CLAUDE_*` 环境变量 `+38 / −9` 及移除 `2` 个 staging HTTPS 端点。
- **原生层与 Electron 底座全线静止**：Electron 维持 `45.6.1`（双端 `.text` 零字节改动、`9` 项 Fuses 不变），`eipc` 通道（`32` 通道，`+0 / −0`）、`node-pty`（`1.2.0-beta.18`）、系统权限/entitlements 与全部原生二进制（`claude-native-binding.node`、`cowork-svc.exe`、`smol-bin` 虚拟机镜像［VHDX 扇区差 `0.007%`］）均无代码变更，全部为纯重签。

---

## 最新 Android 版本：1.261210.19（Android，2026-12-11 Play / 2026-12-12 Uptodown）

核心亮点见 [claude/2026-12-11_1.261210.19.md](claude/2026-12-11_1.261210.19.md)，完整技术细节见 [full/claude/2026-12-11_1.261210.19.md](full/claude/2026-12-11_1.261210.19.md)。_（Google Play 美区内嵌 `AF_initDataCallback` 时间戳 `1796963257`［美西 `2026-12-10 20:27:37` / UTC `2026-12-11T04:27:37Z` / 北京时间 `2026-12-11 12:27:37`］，商店仍写通用修复文案但实为安全与语音双主线的中型功能投放版。基于两份已归档 **Uptodown 第三方镜像**跨 Play 变体 XAPK 的只读静态对比：`1.261209.19` `"Android + 10"`［`9b7f9628…`，`23` 个 APK 成员、`minSdk 29`］→ `1.261210.19` `"Android + 12L"`［`40b302a4…`，与 `/android/download/1251145572-x` 逐字节一致；`31` 个 APK 成员，base `4976abad…`，`minSdk 32`、`targetSdk 37`、`7` 个 DEX］；两版均由官方指纹 `305a1e8a…818b64a0` 签名并与 `2026-12-12` 实时 `claude.ai/.well-known/assetlinks.json` 匹配，后者延续列有未使用指纹 `ED:0B:07:C5:…`。Uptodown 目前仅提供 `1.261210.19` 的 `"Android + 12L"` 变体，故 `minSdk 29 → 32`、语言分包扩张［`14 → 22`：`+bn`/`+hi`/`+mr`/`+nb`/`+nl`/`+sv`/`+sw`/`+ta`］与 `resources.arsc`［`−172,720` B］带跨变体注记，产品侧以去重值集合［`+158 / −62`］解读。`config.arm64_v8a` 与 `config.armeabi_v7a` 双 ABI 相邻直接比对［每 ABI `.so` `15 → 16`；两侧均无 `config.x86_64`］。未做 `apksigner` 全量校验，不涵盖 iOS 与桌面端，未运行 APK，静态在场不代表已放量。）_

- **设备绑定会话 / TEE 密钥与语音栈二次换代（新增 `libvoicespeaker.so`）**：承接 `1.261209.19` 的信任设备 v2，新增 TEE 设备绑定开关（`android_binding_key_in_tee`、`android_device_bound_sign_in`）、用户可见服务端错误 `session_device_binding_unavailable`、五类签名密钥操作诊断与 Manifest 权限 **`REQUEST_PASSWORD_COMPLEXITY`**（`68 → 69`，组件零增删），配套跳过 2SV 登录的 passkey/保存登录拦截；在双 ABI 同步新增 **`libvoicespeaker.so`**（无 `_rust` 孪生）并继续瘦身既有 C/C++ 语音库（`libvoiceclient` `−266` KB、`libvoice_io` `−158` KB、`libanthropic_apm` `−150` KB）同时重建 `_rust` 孪生库，落地按偏好切换的 CPP/RUST 双后端（`voice_library_next_launch`）、NAT64 媒体面（`android_voice_media_nat64`）、服务端 turn-timing（`android_voice_turn_timing`）、通话评分、语音模型选择与签名语音会话重登提示。
- **对话回退（Rewind）、可签名 Code 决策卡与 Artifact 组织共享/复制**：落地完整 **Rewind / take-back** hub/proto 状态机与 UI 文案（“Rewind to here”，删除此后消息但保留文件与 commit）；推出 **Code decision card**（13 类服务端拒绝码含 `decision_unsigned` 与 `credential_not_allowed`、修订/图表/评审评论 UI 及 diff 评论条与全屏控件）；新增 Artifact 组织共享、所有者复制、筛选、每日限额提示（“Daily artifact limit reached. Resets within 24 hours.”）、`no-incognito-chat` / `drag_file` 帧能力、重写版防提示注入边界文案与打印/LaTeX 兜底升级。
- **`DeviceFileService` 上传换代、三级 CDS 图标、记忆导出/重置与崩溃指纹表移除**：引入 `DeviceFileService/{GetUploadLink,GetFile,DeleteUploads}`、`android_session_upload_config`、五态文档转换类型降级诊断与 `play-services-appset`，退役旧 `WorkManagerUploader` 及图片上传旗标；新增 `assets/cds_icons.pack` 二进制图标包（图标包 → 字体 → 瘦身矢量图三级兜底）；新增 Web 记忆 `.zip` 导出、永久重置提示、6 类定时任务自动关闭原因、“Picture-in-picture”设置项与本地设备日历工具校验；整表移除约 150 条 Java 崩溃指纹模板与 `android_sentry_message_tag`，`aboutlibraries.json` 更新 `"BoringSSL (modified by Anthropic)"` 署名（base `+1.15` MB、`7` 个 DEX `+1,344,516` B、`1,331 → 1,333` 条目、旗标 `+31 / −19`、遥测 `+6 / −0`、`cai_*` `+4 / −4` 维持 `275`）。

---

## 上一 Android 版本：1.261209.19（Android，2026-12-10 Play / 2026-12-11 Uptodown）

核心亮点见 [claude/2026-12-10_1.261209.19.md](claude/2026-12-10_1.261209.19.md)，完整技术细节见 [full/claude/2026-12-10_1.261209.19.md](full/claude/2026-12-10_1.261209.19.md)。_（Google Play 美区内嵌 `AF_initDataCallback` 时间戳 `1796877153`［美西 `2026-12-09 20:32:33` / UTC `2026-12-10T04:32:33Z` / 北京时间 `2026-12-10 12:32:33`］，商店仍写通用修复文案但实为大型架构与功能投放版。基于两份已归档 **Uptodown 第三方镜像**跨 Play 变体 XAPK 的只读静态对比：`1.261207.19` Android 12L［`498589be…`，`26` 成员、`minSdk 32`］→ `1.261209.19` `"Android + 10"`［`9b7f9628…`，与 `/android/download/1250728641-x` 逐字节一致；`22` 成员，base `398fbbb5…`，`minSdk 29`、`targetSdk 37`、`7` 个 DEX］；两版均由官方指纹 `305a1e8a…818b64a0` 签名并与 `2026-12-11` 实时 `claude.ai/.well-known/assetlinks.json` 匹配，后者延续列有未使用指纹 `ED:0B:07:C5:…`。Uptodown 目前仅提供 `1.261209.19` 的 `"Android + 10"` 变体，且同版 `1.261207.19` `"Android + 10"` 条目［`1250718662`］采集时未能下载，故 `minSdk 32 → 29`、分包调整［`−fi`/`−fil`/`−nb`/`−nl`、`+mdpi`］与 `resources.arsc`［`+260,612` B］带跨变体注记，产品侧以去重值集合［`+1,213 / −241`］解读。`config.arm64_v8a` 与 `config.armeabi_v7a` 双 ABI 相邻直接比对［每 ABI `.so` `10 → 15`；两侧均无 `config.x86_64`］。未做 `apksigner` 全量校验，不涵盖 iOS 与桌面端，未运行 APK，静态在场不代表已放量。）_

- **聊天引擎 Rust 化迁移与语音栈 Rust 化（`librust_services.so` + 四枚 `_rust` 语音库）**：引入 `6` 枚 `android_rust_*` 旗标（`chat_engine`/`chat_lists`/`json_reader`/`markdown_parser`/`projects`/`sessions`）、`librust_services.so`、全新 `"hub"` 会话引擎、`SseConversationStore`、`anthropic.bard.api.v1alpha` 流式 proto 族（`SendMessage`、`StreamError`、`ContentBlock`、`Conversation`、`Message`、`ClientCapabilities`、`Elicitation`、`CorbelSignal`），及 `aboutlibraries.json` 新增 **The Rust Standard Library** / **Box2D** 与 Markdown 栈改签；终结双 ABI 原生零重建连庄，四条 C/C++ 语音 `.so` 同步重建瘦身（`libvoiceclient` `−858` KB、`libanthropic_opus` `−208` KB、`libanthropic_apm` `−131` KB、`libvoice_io` `−91` KB）并各增一枚 `_rust` 孪生库，同时投放 P-521 HPKE 语音媒体密钥（`claudeai_voice_media_p521_keys`、`DHKEM_P521_HKDF_SHA512`）、加密 `assets/tables.bin`（配套临床剂量解析 regex）、多项语音 UX 旗标/调研遥测与五态项目语音通话栏文案。
- **`.docx` 修订痕迹预览、`SamsungNewWindowActivity`、组织邀请与登出健壮性**：重写内嵌 mammoth `.docx` 转换器（`styleMap` `5 → 10` 式），支持修订增删、公式、复选框、Word 域代码、符号字体、RTL `U+200F` 方向与表格跨页打印 CSS；Manifest 新增 `com.anthropic.claude.deeplink.SamsungNewWindowActivity`（`<activity>` `30 → 31`，权限维持 `68` 项不变）；新增组织邀请漏斗（`claudeai_join_organization_invite`、`claudeai.organization_invite.prompt.*`）与设备检查联动；重构登出时的 FCM 推送 token 清理、按账号持久化的 `WebViewProfiles` 与切号/登录续接逻辑。
- **Money 银行链接（`sunnypuddle`）、信任设备 v2、通知堆叠、Code 增补与集中退役**：新增 Money 开放银行遥测/诊断面（`sunnypuddle.*`、`finish_native_link_session`）、信任设备密钥 v2（`android_trusted_device_key_v2`、`anthropic.trusted_device_request.v2`，带 v1 回退）、通知堆叠（`android_notification_stacks`）、聊天批量删除（`android_bulk_chat_delete_at_once`）、Code 项目线程只读 Web 分享链接、等待中消息“立即发送”（`claudeai_code_send_now`）、滚动至消息胶囊、会话 **spend tags** 与全量刷新的 Made widget `.txt` 示例数据；集中退役 `97` 枚旗标与 `22` 项遥测，涵盖引用回复、Dainty Nebula、`AssistantOverlay`、`BellModeService`、旧 knowledge/pane/sheet/artifact 布局旗标、毕业的 `android_nav_shell` 与 `claudeai_play_integrity_credit_purchase_attestation`（base `−524.0` KB、`7` 个 DEX `−863,840` B、`1,331` 条目、旗标 `+66 / −97`、遥测 `+30 / −22`、`cai_*` `+13 / −17`）。

---

## 近期大版本基线：5.1231.0（2026-11-10，`4.x → 5.x`）

核心亮点见 [claude/2026-11-10_5.1231.0.md](claude/2026-11-10_5.1231.0.md)，完整技术细节见 [full/claude/2026-11-10_5.1231.0.md](full/claude/2026-11-10_5.1231.0.md)。

- **内置浏览器支持安装 Chrome 扩展**：支持在内置浏览器中直接访问 Chrome 应用商店浏览、安装、管理与卸载扩展程序。
- **1Password 登录凭据自动填充**：支持在浏览器自动化操作中授权调用 1Password 完成账号自动填充。
- **交互式 3D Artifact 渲染与运行时升级**：Artifact 新增三维模型与场景渲染能力，支持加载 Cowork 插件，并完成桌面底层运行时大版本升级。
