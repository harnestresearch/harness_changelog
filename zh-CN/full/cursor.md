# Cursor 最新版本改动

[English](../../full/cursor.md) | 简体中文 · [精简版 (Highlight)](../cursor.md) | **完整详情 (Full Detail)**

> 五端（`mac`、`win`、`ubuntu`、`ios`、`android`）完整 456 个历史版本索引（含 436 个桌面版本至 `3.35.4` 与 20 个 iOS 版本至 `ios-1.17.0`；`3.30.14` 至 `3.32.10` 之间的中间桌面版本含 `3.32.4` 尚未收录至本仓库；独立 Android 端暂未发布）见 [cursor/README.md](cursor/README.md)。

## 3.35.4（2026-12-16）

详细改动见 [cursor/2026-12-16_3.35.4.md](cursor/2026-12-16_3.35.4.md)。_（官方 CDN `Last-Modified`：Win User `2026-12-16 02:22:54` GMT / 北京时间 `10:22:54`，Win System `02:22:53` GMT / `10:22:53`，macOS DMG `02:22:52` GMT / `10:22:52` [`.pkg` 未单独 HEAD 校验，xar `creation-time` `2026-12-16T02:02:04`]，Linux `02:26:39` GMT / `10:26:39`；三端统一 API `commitSha` `212f328bc5d0111a7380463c78912885b648b440` 且 `product.json` `commit === realCommit`，回归单哈希模式；官方尚未发布更新说明。本篇对比 **`3.34.23 → 3.35.4`**；Linux `x86_64` AppImage 为全维度代码级静态 diff 载体，Win 仅作包身份核验，Mac 仅作壳层身份核验，iOS 不在覆盖范围。）_

- **协议大扩容（`+143` Unary / `+2` 流式）、GrokBot 企业化管理与旧协议退役**
  - `3.32.4` 以来最大单版 Unary RPC 增幅：服务 `82 → 82`，Unary **`2,934 → 3,077`（`+143`）**，总方法 `3,074 → 3,219`（`+streamGrokBotWorkerDirectives`、`+connectTargetSSE`）；`aiserver.v1` 消息 `6,670 → 6,874`（`+333 / −129`，约 `185` 条字段级变动），`aiserver.v1` 枚举 `836 → 894`（净增 `58`、删 `30`；`glass` `846 → 904`），`agent.v1` `+4`、`origin.v1` `+8`、`anyrun.v1` 冻结；`molten` 引擎注册表 `3,805 → 3,868`（净增 `63`；唯一名 `+90 / −27`）。新增组织/团队双层 GrokBot SCIM 目录管理（约 30 条 RPC：Okta、Passkey 供应、IP 白名单、签名钥、健康巡检）、`8` 条自定义角色 RPC、组织成员/分组与 Agentic 设置、`AccountMerge`（`6` 条 RPC + `AccountMerge*` 枚举族）、私有工作器池与流式指令/`ackGrokBotWorkerSleep`，以及 App 发布治理（`PageAccess`/`PublishedPageAccess`、`revealGeneratedAppSecret`、`AppPublicReview`）。退役 RSI（`5` RPC + 枚举）、旧索引/Merkle 同步/向量嵌入/文档爬取/上传消息（约 30 对）、旧遥测事件及 `DashboardService` 杂项（`−19` 方法），将 `5` 条 customer-hosted RPC 迁至 `GrokBotService`。
- **守护进程 `memory-sync`（`daemon.cjs` `+2,255,984` B）、`cursor_agent_host` 默认开启与 TLS 1.3 / 重拨**
  - 工作台开关 **`cursor_agent_host` 由 `false → true`**（唯一默认翻转；开关 `551 → 557`，`+44` 全 `false`，`−38` 含 `9` 条毕业默认开）。`daemon.cjs`（`+2.26 MB` 最大单体增长；`src/` `229 → 254` 正则口径；`DAEMON_CAPABILITY_*` `85 → 93`；本地开关 `28 → 45`）新增 `7` 个 `memory-sync` 模块 + `memory-access`/`memory-telemetry`/`daemon-memory-gates` + 引擎 `AgentHostMemoryService`（支持撤销删除）、`client-settings-proxy`/`client-transport-pool`、`process/remote-hybrid-tls.ts`、`team-hooks`、`plugin-import-policy`，并复加 `legacy-session-migration.ts`（webpack chunk 重切使 `cursor-agent-host/dist/main.js` `−817.7 KB`）。新增 TLS 1.3 最低要求（`agent_host_tls13_minimum`、`TLS13_REQUIRED_*` 文案）、P-384 签名开关、旧 CNSA 兼容开关与 typed-config **`remote_agent_host_redial`**（`123 → 124`；`agent_store_sync_client_config` 新增 `6` 个可选 `work_slice_ms`/`cleared_files_*` 字段；运行时配置 `66 → 63`）。另增 `getProjectInsights`、Jira/Linear/Bitbucket DC/ADO 外部任务看板（`board-loader.cjs` `+461.3 KB`）、`AiService.runFalconWebSearch`、`9` 条 `windows_computer_use_*` 开关、`cursor_conpty_dll_enabled` + `node-pty` 重做，以及 MCP 共享邮箱/工具调用审批/Bot OAuth。
- **VS Code `1.150` 重排、图标重设计、主机集与二进制增量（解包 `+128,313` B）**
  - `product.json`（`110 → 110`，`+win32ToastActivatorClsid`/`−webExtensionTips`）更新 `vscodeVersion` `1.147.0 → 1.150.0` 与 `bundledNodeVersion` `24.22.3 → 24.24.0`（`helpers/node` `+434.2 KB`），配套 `undici`/`ws`/`body-parser`/`node-pty` 升级与 `resources.pak` `−1,926,930` B。全套图标重设计（`code.png` `48.2 → 515.5 KB`、`512px` `23.0 → 62.3 KB`）。桌面 `nls.keys.json` 解冻（`1,374 → 1,367` 组，`+7 / −27` 键含 `5` 条 `darwinLegacyBundleCheck`）；`molten` `zh-CN` `14,985 → 16,853`（`+2,141 / −273`）。主机：`main.js` `29 → 28`（`−console.statsig.com`），工作台 `66 → 65`（`+bitbucket.org`、`−inference.tesla.com`、`−tokens.bottlerocket.tesla.com`）；`x-cursor-*` `12→13`/`38→38`，DPoP `32→32`/`10→13`。Electron `43.8.9` 主二进制连续第四版逐字节相同；重建 `cursor-tunnel`（`+4,096` B）、`file_service.node`（`+8,304` B）、`pty.node`（`+4,272` B）、`cursorsandbox`（`+3,824` B）与 `crepectl`（同尺寸）。文件 `5,044 → 4,940`（`304` 处实质差异）；AppImage `+417.8 KB`、Win `−352.7/−354.6 KB`（两版首次下降；版本串移位至 `1,158,404`/`1,159,024`；Authenticode 连续七版 `15,656` B）、Mac DMG `+2.96 MB`（`1,069` 个 `ULMO` 块，连续四版不可读）+ `.pkg` `+3.05 MB`（xar TOC 逐项一致）。

---

## 较早收录版本：3.34.23（2026-12-15）

详细改动见 [cursor/2026-12-15_3.34.23.md](cursor/2026-12-15_3.34.23.md)。_（官方 CDN `Last-Modified`：Win User `2026-12-14 16:33:46` GMT / 北京时间 `2026-12-15 00:33:46`，Win System `16:33:45` GMT / `00:33:45`，macOS DMG 与 `.pkg` `16:33:44` GMT / `00:33:44`，Linux `16:37:12` GMT / `00:37:12`；三端统一 API `commitSha` / `realCommit` `33714e40ca193af7d35bce37ea8f21bc8f26ec32` vs. `product.json` `commit` `33714e40…ec30`，延续双哈希模式；官方尚未发布更新说明。本篇对比 **`3.34.14 → 3.34.23`**；Linux `x86_64` AppImage 为全维度代码级静态 diff 载体，Win 仅作包身份核验，Mac 仅作壳层身份核验，iOS 不在覆盖范围。）_

- **WSL 远程主机子系统（`molten/engine.cjs` `+165,071` B）与 SOCKS 代理 / `TunnelTcp`（`daemon.cjs` `+25,131` B、`cursor-agent-host/dist/main.js` `+19,422` B）**
  - `molten/dist/engine/engine.cjs`（`+165.1 KB`，本版最大单体增长）新增完整 WSL 发行版管理（`listDistros`/`installedWslDistros`/`adoptWslWithoutConnecting`/`mirroredNetworking`/`wslconfig`/`pinnedWslHost`/`cursorRecentDistros`）、`wslrelay` 端口转发、`12` 条 `WSL_*` 错误码与 `wsl_*` 遥测，配套 `out/main.js`（`+4,043` B：`openWslWorkspace`/`isWslHostsCliHandoffEnabled`/`molten_wsl_hosts`）、`electron-main/host.cjs`（`+8,928` B：`listInstalledWslDistros`/`LxssManager`）、`import-process.cjs`（`+3,186` B：`decodeWslRemoteAuthority`/`isSafeWslDistro`）与 `molten` `i18n-locales`（`zh-CN` `+58/−0` 含明示*"WSL 1 不支持命令沙盒"*文案）。`daemon.cjs`（`src/` `220 → 224`）新增 `DAEMON_CAPABILITY_SOCKS_PROXY_V1`（`84 → 85`）与 `src/socks/socks-tunnel.ts`（`SOCKS4_GRANTED`/`SOCKS5_REFUSALS`/`RELAY_WAIT_AFTER_REFUSED_DIAL_MS`），引擎侧新增 `TunnelTcp` 四型半关协议（`TunnelTcpOpen`/`Opened`/`Request`/`Response`）、直连回环→降级隧道梯子（`probeDirectLoopback`/`demoteDirectToTunnel`）、**`verifyLoopbackOwner`** 归属校验、空闲断开计时、`cursor-files.js`（`+7,539` B）远程监听与 `anysphere-ui`（`+2,550` B，导出 `378 → 381`）`+AGENT_HOST_DAEMON_NETWORK_RELAYS`。
- **云端智能体 OS 选择器、`requires_upgrade` 升级 CTA 与守护进程 / PTY 安全加固**
  - 新增唯一新枚举 `aiserver.v1.CloudAgentPlatform`（`MACOS`/`UBUNTU`/`WINDOWS`/`UNSPECIFIED`）、`+3/−0` 条 Connect-RPC 消息（`NoRepoSource`/`RepoSource`/`RunTarget`）、`DevcontainerStartingPoint +no:21 run_target`、`pty-host.cjs`（`+5,278` B）/`host.cjs` `cloud_agent_os_picker_*` 与构建产物钉扎/签名拒收（`pin_unsigned`/`refused_bad_sig`）。扩展 `AvailableModelsRequest +no:20 include_upgrade_required_models` 与 `AvailableModel +no:52 requires_upgrade` 并配 `+2` 动态配置（`locked`/`plus_model_picker_show_all_models_2026_12`）实现锁定模型展示与升级引导。新增唯一工作台开关 `agent_host_daemon_owns_wakeups`（默认 `false`）、composer 发送连续性/会话恢复归因、`ERR_HTTP2_*` + `SQLITE_FULL`/`SQLITE_IOERR`/`ENOTCONN`、守护进程 `disk-space.ts`/`session-storage-reconciliation.ts`（移除 `legacy-session-migration.ts`）/`default-agent-links-dir.ts`/`surface-request-context.ts`、私有推理 `WebFetch` 守卫扩面、`remote-pty`/`terminal-output-worker`/`host.cjs` 环境变量消毒（`BASH_ENV`/`OPENSSL_*`/`CURSOR_*`/`GROK_BUILD_*`）及 `cursorAgentHost.networkFixAtLaunch.<gate>` 本地覆盖重构（两条 `*_no_in_process_fallback` 本地读值逻辑默认 `true`）。
- **连续第三版零 RPC 基线（解包 `+477,733` B / `+0.060%`）与 `cursor-tunnel` 真实重建**
  - 服务数（`82`）、Unary RPC（`2,934 → 2,934`，总方法 `3,074`）、`agent`/`origin`/`anyrun` 枚举、桌面 `nls.keys.json`（`472,635` B 连续两版逐字节相同）、`product.json` 键集、Electron `43.8.9` 主二进制（`224,775,416` B 逐字节相同）、全部 `.node`/`.so` 库及 `17`+`9` 个语言 `.pak`、主机（`29`/`66`）、`x-cursor-*`（逐位 `12`/`38`）、DPoP（`98`/`26`）与窗口加固均零变化；**`bin/cursor-tunnel` 真实重建（`−4,096` B ELF 节表偏移差）**。同路径实质差异 `81` 处（`+355.0 KB`；`12+`-hex 与 UUID 归一化后 `1,254` 处伪差）；开关 `550 → 551`（`+1` 默认 `false`，零翻转）、运行时配置 `64 → 66`（`+2`）、typed-config 默认值 `123 → 123`（值级一致）、守护进程本地默认表 `27 → 28`（`+1` `false`）。AppImage `+106.5 KB`、Win `+69.1/+68.6 KB`（Authenticode 连续六版维持 `15,656` B）、Mac DMG `+110.9 KB`（`ULMO`/`lzfse` 连续三版不可读）+ `.pkg` `+142.1 KB`（xar TOC 逐项一致）。

---

## 较早收录版本：3.34.14（2026-12-12）

详细改动见 [cursor/2026-12-12_3.34.14.md](cursor/2026-12-12_3.34.14.md)。_（官方 CDN `Last-Modified`：Win User `2026-12-11 23:07:37` GMT / 北京时间 `2026-12-12 07:07:37`，Win System `23:07:36` GMT / `07:07:36`，macOS DMG 与 `.pkg` `23:07:36` GMT / `07:07:36`，Linux `23:11:24` GMT / `07:11:24`；三端统一 API `commitSha` / `realCommit` `7150af14776f93fecc5aa6e07b0ad37930f6e921` vs. `product.json` `commit` `7150af14…920`，延续双哈希模式；官方尚未发布更新说明。本篇对比 **`3.34.8 → 3.34.14`**；Linux `x86_64` AppImage 为全维度代码级静态 diff 载体，Win 仅作包身份核验，Mac 仅作壳层身份核验，iOS 不在覆盖范围。）_

- **守护进程网络可观测性（`daemon.cjs` `+17,974` B、`cursor-agent-host/dist/main.js` `+16,207` B）与本地 SSRF 防护 WebFetch**
  - `daemon.cjs`（统一口径内嵌 `src/` `220 → 220`，`+src/workspace/request-context-cache.ts` 回归、`−src/stitch/workspace-gate.ts`）与五个 bundle（`desktop`/`agent-host`/`agent-exec`/`always-local`/`import-process`）铺入 POSIX errno（`EAI_NODATA`/`EAI_NONAME`/`EHOSTDOWN`/`ENONET`/`ENOPROTOOPT`/`EPROTO`）、Node 代理/TLS（`ERR_PROXY`/`ERR_SOCKET_TIMEOUT`/`ERR_SSL`/`ERR_TLS`/`UND_ERR_CONNECT_TIMEOUT`）、`transient_dns` 与分类器（`classifyErrorCode`/`classifyErrorMessage`/`classifyRemoteEgressProbeError`/`classifyAddressErrors`）。`workbench.anysphere-ui.js`（`−4,025` B，导出 `869 → 865`）新增 `4` 个守护进程遥测数组（`AGENT_HOST_DAEMON_ARCHS`/`OS`/`FATAL_KINDS`/`START_SIGNALS`）及 `PROXY_CHECKS`/`HTTP1_PROXY_KEPT` 各自的 `tls_failed`；新增 `9` 条默认 `false` 守护进程等待/重连开关（配 `AgentHostReconnectTrigger +no:14 connect_class_before_response`）。新增本地 `WebFetch` 服务（`createLocalWebFetchService`/`fetchUrlWithSsrfProtection`，IPv6 回环/私网 `BlockList` `::1`/`::`/`fe80::/10`/`fc00::/7`、`LOCAL_WEB_FETCH_MAX_REDIRECTS`、`getSafeLookupAddressForLocalWebFetch`、`cursorOwnedWebFetchHost`）、引擎 `PrivateInferenceCursorWebFetchRefusedError`（`molten/engine.cjs` `+13,150` B）与跨 worker `checkWebFetch`/`unguardedRequests` 守卫。
- **LLM Gateway 凭据中途轮换（`+4 / −0` 消息）与模型管控向服务端收敛**
  - 唯一协议语义增量：`+4` 条消息（`agent.v1.LlmGatewayCredentialRefreshRequest`/`Response`、`aiserver.v1.RunInferenceLlmGatewayCredentialRefreshRequest`/`Response`）与 `6` 处流内/能力字段（`AgentRunRequest +no:40`/`RunInferenceRunRequest +no:32 client_supports_llm_gateway_credential_refresh`、`AgentClientMessage +no:9`、`AgentServerMessage +no:9`、`RunInferenceClientMessage +no:13`、`RunInferenceServerMessage +no:6`）；守护进程经 `SeamLlmGatewayCredentialRelay` + `AttemptLlmGatewayCredential` 续期（`out/main.js` `+1,956` B，DPoP `96 → 98`）。引擎新增 `molten_free_model_server_lock`（`serverLock = held()?.lockedModel`）并预埋 `7` 条默认 `false` 用量上限/升级 CTA 开关（`model_picker_unavailable_fast_upsell`、`molten_*_usage_limit_*`、`unified_buy_credits_deep_link`、`unified_upgrade_handoff_continue_button`），同版工作台移除约 `35` 个客户端管理员模型策略/`structuredAllowlist*` token 与 `ADMIN_MODEL_SETTINGS_UNREADABLE`。同步补齐聊天导入器等待遥测（`import-process.cjs` `+2,090` B）、`endLegacySession` 刷新被拒清令牌硬化、composer `window_record_differs` 回退窗守卫、多宿主关闭原因（`deleted_by_peer`/`holder_release`）、`ListGitlabEnterpriseInstancesRequest +no:2 hostnames_only`、`FactoryVulnerabilityVerification +no:27 repo_access_refused_at` 与 `agent_host_session_event_log_byte_cap` 消费点。
- **全冻结小补丁基线（解包 `+13,048` B / `+0.002%`）、动态配置值级复核与 `3.34.8` 勘误**
  - 服务数（`82`）、Unary RPC（`2,934 → 2,934`，总方法 `3,074`）、四命名空间×双 bundle 枚举、桌面 `nls.keys.json`（`1,374` 组逐字节相同）、`product.json` 键集、Electron `43.8.9` 主二进制（`224,775,416` B 逐字节相同）、全部原生库（`cursor-tunnel` 仅换版本戳）、主机（`29`/`66`）、`x-cursor-*`（`6`/`32`）与窗口加固（`setWindowOpenHandler` `10`）全部冻结（同路径实质差异 `86` 处合计 `+66,806` B；AppImage `+20.5 KB`、Win `+17.5/+16.1 KB` 且 Authenticode 连续五版维持 `15,656` B、Mac DMG `−138.3 KB` 仍为 `ULMO`/`lzfse` 不可读且 `.pkg` TOC 逐项一致）。特性开关 `534 → 550`（`+16` 全默认 `false`，零翻转）；运行时动态配置 `64 → 64` 消除压缩器改名伪差后值级完全一致；typed-config 默认值表 `122 → 123`（仅增 `agent_host_network_fixes: { fallbackValues: {} }`）。**`3.34.8` 勘误**：`3.34.8` `workbench.glass.main.js` 实测为 `40,023,590` B（较 `3.33.38` 实为 `−493,295` B 缩小而非 `41,153,532` B / `+636,647` B）；本版增至 `40,033,805` B（`+10,215` B）。

---

## 较早收录版本：3.34.8（2026-12-10）

详细改动见 [cursor/2026-12-10_3.34.8.md](cursor/2026-12-10_3.34.8.md)。_（官方 CDN `Last-Modified`：Win User `2026-12-10 07:18:27` GMT / 北京时间 `15:18:27`，Win System `07:18:26` GMT / `15:18:26`，macOS `07:18:25` GMT / `15:18:25`，Linux `07:20:54` GMT / `15:20:54`；三端统一 API `commitSha` / `realCommit` `c46d33c724e6701d300a14fedf90b9b3af416377` vs. `product.json` `commit` `…370`，回归双哈希模式；官方尚未发布更新说明。本篇对比 **`3.33.38 → 3.34.8`**；Linux `x86_64` AppImage 为全维度代码级静态 diff 载体，Win 仅作包身份核验，Mac 仅作壳层身份核验，iOS 不在覆盖范围。）_

- **可执行名品牌回退（`grokbuild → cursor`）与全线打包瘦身（解包 `−259 MB` / `−24.6%`）**
  - `product.json` 将 `linuxExecutableName` 退回 `"cursor"`（Electron `43.8.9` 主二进制 `224,775,416` B 更名回 `usr/share/cursor/cursor`，仅 1 处内嵌数字串不同）并新增 `win32ExeProductName`/`win32ExeFileDescription`/`win32UninstallDisplayName = "Cursor"`，但保持 `displayBrand`/`cliCommandName = "grok-build"`、`Name=Grok Build`、`bin/grok-build` 与 Win/macOS `GrokBuild*` 包名。Linux 文件数 `12,736 → 5,035`（`−60.5%`，同路径实质差异 `366` 个）：语言包 `55 → 17` 个 `.pak`、裁剪约 7,000 个 `node_modules` 文件（`typescript.js −5.5 MB`）、移除 `cursor-file-service` 并借 `skipPackagingLocalExtensions` 排除 `cursor-local-agent-runtime`、从 Linux 包剥离 Windows 原生件与 `BUILD.bazel`/`oxlint.config.mts`、压缩 `LICENSES.chromium.html.gz`、换装 `libvulkan.so.1`（`2.5 → 0.65 MB`）及全线缩水重建原生模块（`file_service.linux-x64-gnu.node` `−28.9 MB`/`−66%`、`cursor_proclist`/`keymapping`/`policy-watcher`/`kerberos` `−74~87%`、迁入 `agent-exec` 的 `tree-sitter` 三件套 `−50~66%`）；AppImage `−35.9 MB`、Win `−29.9 MB`（Authenticode `15,656` B 不变）、Mac DMG `−175.7 MB`（`−35.9%`，`UDZO → ULMO/lzfse`；`.pkg` heap 采用不透明 `c0 25 0e e0…` 封装，`arm64`-only 仅作推断）。
- **Origin PR/CI CodeOps（`molten/engine.cjs` `+1,153,315` B）与守护进程六大新子系统（`daemon.cjs` `+905,170` B）**
  - `molten/engine.cjs`（协议注册表 `+239` 类型）新增 Origin PR 审查全链路（评论线程/表情、评审流、变更栈、CODEOWNERS 快照与归属、`EvaluatedMergeQueue`、`PullRequestGateReport` + 个人豁免、Check-Run 批注、分支操作、`CompareCommits`、GrokBot PR 审查会话）、`OriginCi` 作业/日志/Trace 观测、会话 checkpoint/fork 历史树（`GetAgentHostHistoryTree`/`SetAgentHostHistoryTreeLabel`）、本地 agent mailbox 与订阅工具（`StreamLocalAgentMailbox`、`List`/`CallLocalSubscriptionTool`）及数百条机器可读大写诊断码。`daemon.cjs`（内嵌 `src/` `167 → 214`，`+54/−7`）新增 **Memory V2 / Dream**（`capture`/`dream`/`memory-access`/`memory-files`）、**机器级 hooks**（`/etc/cursor/hooks.json`，60s 超时，`COMMAND_BLOCKED_BY_HOOK`）、**`network-relay`**、**`surface-hub`**（`SurfaceChannelEpochs` 多端仲裁 + `PushAgentHostClientSettings`）、**`codebase-snapshots`**（9 模块 + `ConfigureAgentHostCodebaseSnapshots`）、工作区/本地项目索引、`backend-managed-mcp-oauth.ts` 与 `spacex-refresh-requests.ts`。
- **协议大扩容（Unary RPC 净增 `+60`）、开关表换代（`1,143 → 534`）、企业治理与安全基线**
  - 服务维持 `82`，Unary RPC 增至 **`2,874 → 2,934`（净增 `+60`**：`GrokBotService +33`、`GrokBotThirdPartyService +12`、`BackgroundComposerService +11`、`OriginCiSecretsService +10`、`RelayService +5`、`AppPublish`/`XaiUnification +1`，扣减 `DashboardService +35/−45`、`AiService −2`、`AgentStoreService −1`），`desktop` 消息 `8,931 → 9,092`（`+294/−133`，`237` 条变更），`glass` `9,220 → 9,403`，四命名空间枚举 `+61`（`aiserver +47`/`agent +7`/`origin +5`/`anyrun +2`）。开关/配置表去除 `name`/`client` 字段：开关 `1,143 → 534`（移除 `651` 条旧客户端开关含 `542` 条默认开启且同步清除消费点；新增 `42` 条默认 `false`，覆盖 `desktop_hybrid_tls_key_exchange`、`realtime_voice_opus`、`molten_board`/`multi_repo_terminals`/`pr_shared_release`、`orbit_airlock_required`/`spacex_*`、`origin_*`、`project_*`、`tracked_tasks_*`、`local_projects`），配置 `308 → 64`（`−244/+0`），桌面 NLS 解冻（`13` 组删/`13` 组增/`26` 组改）。`workbench.glass.main.js`（`−493.3 KB`，经 `3.34.14` 勘误更正此前 `+636.6 KB` 笔误）与 `desktop`（`+257.9 KB`）新增 LLM Gateway 状态条、Admin Setting 审批卡片/diff、约 60 条消息的团队连接器问答/预演及 Projects 侧聊；`workbench` 新增 `api.cursor.com` + `listed-mcp-servers-only.invalid`（`68→70` 主机）与 `+3` 个 `x-cursor-*` 头（`30→33`），`dbsc` `2→0`，`setWindowOpenHandler` `6→10`（`contextIsolation`/`sandbox`/`webSecurity` 不变；内置工具与远控不变；新增 Android 会话来源标记）。

---

## 较早收录版本：3.33.38（2026-12-09）

详细改动见 [cursor/2026-12-09_3.33.38.md](cursor/2026-12-09_3.33.38.md)。_（官方 CDN `Last-Modified`：Win User `2026-12-09 01:14:27` GMT / 北京时间 `09:14:27`，Win System `01:14:25` GMT / `09:14:25`，macOS `01:14:24` GMT / `09:14:24`，Linux `01:19:09` GMT / `09:19:09`；三端统一构建 `a8bfc87b85413db79ee7568771c0de26b85f5150`，结束 `3.31+` 以来 `commit`/`realCommit` 双哈希模式；官方尚未发布更新说明。本篇对比 **`3.33.34 → 3.33.38`**；Linux `x86_64` AppImage 为全维度代码级静态 diff 载体，Win/Mac 仅作包身份核验，iOS 不在覆盖范围。）_

- **Smart Router 自动切换（`molten/engine.cjs` `+23,105` B）、一次性云端默认 Offer 与 Worktree Projects 引导（`workbench.glass.main.js` `+25,649` B）**
  - 在 `molten` 引擎新增由服务端错误 `details.additionalInfo`（`autoSwitchToModel`/`autoSwitchOptimizeFor`/`autoSwitchMessage`/`autoSwitchRefreshAvailableModels`）驱动的模型自动切换状态机，配套回切挂起语义（`heldAutoSwitchGiveBack`/`isGiveBackEligible`/`handoffHoldMs`）及 `SmartRouterAutoSwitchBanner` 数据通道（`GetUsageLimitStatusAndActiveGrantsResponse +no:7`、`MidConversationModelRecommendationContext +no:6`；desktop/glass UI 零 camelCase 消费点）。移除 `default_web_users_cloud_in_glass`，替换为 `glass_one_time_cloud_default`（`{variant:""}`）+ 默认 `false` 总闸 `glass_one_time_cloud_default_kill_switch`（`unset→offered→spent` 状态机 + `listBackgroundComposers` 网页端历史受众判定）。将 Projects 引导扩展至 Git worktree（`glass_worktree_projects_nudge`、`PROJECTS_NUDGE_WORKTREE_CLOCK`、`ProjectsNudgeExperimentClockSchema`、`worktreeManagerService.holdWorktreeForCloudAgent`/`releaseIfConfirmedArchived`、`no_worker`/`loading`/`connected`/`disconnected` 状态与内联英文文案）。
- **守护进程有界生命周期（`daemon.cjs` `+19,583` B）、Windows WMI 进程追踪与 MCP SDK `windowsHide` 补丁**
  - `daemon.cjs`（模块 `2,833 → 2,834`，`src/` `171 → 171`）新增 `settleWithin`（`BOUNDED_CLEANUP_LIMIT_MS = 200`）、`SIGTERM → SIGKILL` Shell 回收阶梯（`SHELL_KILL_REAP_MS`/`SHELL_KILL_REAP_POLL_MS`）、`src/identity/stop-caller.ts`、`agent/tools/core/discard-failed-worker-pool.js` 与 `constants/dist/windows-process-wmi.js`（`wmisearcher` + DMTF 时间戳解析，替代 PowerShell `CimInstance`），移除 `src/session/stale-shm.ts` 与 `context/dist/logger.js`。内嵌 `@modelcontextprotocol/sdk@1.25.1` 重打补丁在 `client/stdio.js` 补齐 `windowsHide: process.platform === 'win32'`（回溯上游 `1.32`）；`cursor-mcp` 披露清单新增 `ReportProcessMetricsV2`；daemon 新增 `MCP_ADMIN_TOOL_LIMIT_REFUSAL_REASONS`。
- **协议零 RPC 冻结、鉴权/存储/导入加固、冻结原生层与 `3.33.34` 两项勘误**
  - 服务数（`82`）、Unary RPC（`2,874 → 2,874`，零增减）、四命名空间枚举及桌面 NLS（`1,374` 组 / `14,046` 词条，零增删改）全冻结；消息 `+1/−0`（`SmartRouterAutoSwitchBanner` + `3` 字段扩展含 `StartBackgroundComposerFromSnapshotRequest.user_picked_model`），开关 `1,142 → 1,143`（`+1` 默认 `false`），配置 `307 → 308`（`+2/−1`）。新增 DPoP legacy 会话退役（`out/main.js` `+3,970` B，`cursorAuth/endedLegacySessions`/`sendLegacyRefreshUnlessEnded`）、五进程 `droppedWrites`/`persistedCallbacks` 加固（`sharedProcess`/`cliProcess`/`extensionHost`/`extensionHostWorker` 各 `+980` B）、`ChatTimer` 超时（`import-process.cjs` `+2,981` B）+ `remoteRunRetryDelaysMs`、代理查找遥测及 `40+` CLI 进程名白名单。同路径实质差异仅 `57` 文件；Electron `43.8.9`（`grokbuild`）、全部 `40` 项原生二进制、工具、远控、主机、`x-cursor-*` 与窗口加固全冻（AppImage `+49 KB` / 解包 `+167 KB`）。**`3.33.34` 勘误**：`WIN_CERTIFICATE` 逐表核实 Windows Authenticode 在 `3.33.23`/`3.33.34`/`3.33.38` 均为 `15,656` B 不变（并非 `169,512` B），且此前 `3.33.34` daemon 模块回归/移除记录系正则提取伪差。

---

## 较早收录版本：3.33.34（2026-12-08）

详细改动见 [cursor/2026-12-08_3.33.34.md](cursor/2026-12-08_3.33.34.md)。_（官方 CDN `Last-Modified`：Win User `2026-12-07 23:31:25` GMT / 北京时间 `2026-12-08 07:31:25`，Win System `23:31:24` GMT / `07:31:24`，macOS `23:31:23` GMT / `07:31:23`，Linux `23:36:04` GMT / `07:36:04`；三端统一构建 `da7d658efea8dca5259143d66fbb2bbf4d289fc2`；官方未发布带版本号更新说明，`cursor.com/changelog` 新增无版本号的 `2026-12-07` 条目 "Multiplayer Agents Everywhere you Work"。本篇对比 **`3.33.23 → 3.33.34`**；Linux `x86_64` AppImage 为全维度代码级静态 diff 载体，Win/Mac 仅作包身份核验，iOS 不在覆盖范围。）_

- **Linux AppImage GPG 自更新（`out/main.js` `+15,683` B）、macOS `arm64` 迁移与分发变更**
  - 新增 `appImageDirectDownload.js`（`directDownload` + GPG 分离签名校验：`gpg2`/`gpg`/`gpgv` `GOODSIG`/`VALIDSIG`、`trustedPublicKey`、`sha256_sig`/`sig_key`、`SIGNATURE_*` 错误码）与当前用户 bundle 属主检查（`isRunningBundleOwnedByCurrentUser`）；将 `transport.hybrid_tls_canary_probe` 纳入主进程遥测白名单；新增默认关闭的 macOS `universal → arm64` 迁移（`cursor.update.universalToArm64Migration`、`isRunningUnderArm64Translation`、`desktop_mac_migrate_universal_to_arm64`）。Windows 安装包完成 `Cursor* → GrokBuild*` 更名_（`3.33.38` 复核勘误：Authenticode 证书表保持 `15,656` B 不变）_；下载 API 改为直接返回 HTTP `200` JSON，macOS 响应新增 `pkgUrl`（`GrokBuild-darwin-universal.pkg`）。
- **守护进程出口代理（`daemon.cjs` `+24,760` B）、无开关私有推理（`engine.cjs` `+46,348` B）与 Projects Credits**
  - `daemon.cjs` 新增可热更的 `src/net/client-proxy.ts` / `client-proxy-http.ts`、`glass` 独有 `AgentHostClientProxySettings`（挂入 `UpdateAgentHostDaemonAuthRequest +proxy_settings`）及 `[250, 1000, 2500, 5000]` ms 出口决策等待梯子（`agent_host.remote_egress_decision`，由默认 `false` 开关 `agent_host_egress_wait_5s` 控制上限）_（`3.33.38` 复核勘误：此前标记的 daemon 模块回归/移除系正则提取伪差）_。`molten/engine.cjs` 引入无特性开关的 `CURSOR_PRIVATE_INFERENCE_*` BYO 模型网关（`responses`/`chat_completions`/`messages`、`MOLTEN_GLASS_STORED_PRIVATE_INFERENCE_MODE` `forced`/`can-switch`/`none`，贯通工作台/extensionHost/agent-host/search-worker）。新增唯一新 RPC `InAppAdService.getCampaignCreditEligibility` + `projects_credits_composer_nudge_2026_12`（`enabled: false`）+ `4` 条 NLS（daemon 内 Slack/Teams 计数零变化，multiplayer 本体在服务端）。
- **协议近冻结（Unary RPC `+1`）、本地组件加固与冻结的原生/工具/安全基线**
  - 服务数维持 `82`，Unary `2,873 → 2,874`（`+1`），`desktop` 消息 `8,928 → 8,930`（`+2/−0`，`+GetSecuritybotResolutionStatsResponse.judged_count`），`glass` 消息 `9,216 → 9,219`（`+3/−0`），四命名空间枚举全冻结；开关 `1,139 → 1,142`（`+3` 默认 `false`），动态配置 `305 → 307`（`+customize_landing_view`、`+projects_credits_composer_nudge_2026_12`），NLS `14,680 → 14,684`（`+4`）。新增重写后的 `_anysphereActivationGates` hold/settle 状态机（`extensionHostProcess.js` `+1,774` B 含 `activationAwaitsRenderer` + `40+` 64-hex 常量）、四进程 flush 重试（`sharedProcessMain`/`cliProcessMain` 各 `+953` B）、`molten` Windows ACL PowerShell 防护与内置后量子密码迁移审计提示词、Computer Use 管道所有权协商（`+4,418` B）、导入器属主防护（`+3,996` B）、`McpApprovalStore` / `GetManagedSkills`（`cursor-mcp` `+1,291` B）及体积翻倍的 `browser-history-thread.cjs`（`11.7 → 28.3 KB`）。同路径实质差异仅 `61` 文件；Electron `43.8.9`、全部原生二进制（`file_service`/`crepectl`/`rg`/29 项 `.node`）、工具面、远控、`77` 主机、`x-cursor-*`（`29`）与窗口加固均冻结（AppImage 缩小 `30.5 MB` 纯属 squashfs 打包层，解包实增 `+236 KB`）。

---

## 较早收录版本：3.33.23（2026-12-04）

详细改动见 [cursor/2026-12-04_3.33.23.md](cursor/2026-12-04_3.33.23.md)。_（官方 CDN `Last-Modified`：Win User `2026-12-04 07:15:06` GMT / 北京时间 `15:15:06`，Win System 与 macOS `07:15:04` GMT / `15:15:04`，Linux `07:19:16` GMT / `15:19:16`；三端统一构建 `2e11a4762cfadb754c867325465bb36973a214ed`；官方尚未发布更新说明。本篇对比 **`3.32.25 → 3.33.23`**；Linux `x86_64` AppImage 为全维度代码级静态 diff 载体，Win/Mac 仅作包身份核验，iOS 不在覆盖范围。）_

- **协议大扩容（Unary RPC `+62`；消息 `+171 / −1`）与守护进程云端会话桥接（`daemon.cjs` `+602,938` B）**
  - 服务数维持 `82`，Unary RPC 增至 `2,811 → 2,873`（`DashboardService +34`、`AuthService +7`、`BackgroundComposerService +7`、`GrokBotService +7/−2`、`GkwService +3`、`AutomationsService +2`、`AiService`/`GrokBotThirdPartyService`/`OriginCiSecretsService`/`XaiUnificationPartnerService` 各 `+1`），`desktop` 消息 `8,758 → 8,928`（唯一删除：`CloudAgentVoiceCall.Hold`），`aiserver.v1` 枚举 `766 → 788`（`+24/−2`）。`daemon.cjs`（源模块 `146 → 170`）新增 `src/cloud-sessions/*`（`10` 模块）、`src/host/cloud-session-{attach,send,title}`、`src/cloud-repositories/*`（github/origin）与 `https://api.origin.cursor.com`，在本地守护进程侧实现云端 `bc-` 会话的 `launch`/`attach`/`send`（`cloudLaunchOf`、`SendAgentHostActionRequest` `delivery=QUEUE`、`attachSession`/`getSessionBlobs`）。
- **登录流重做、消息表情反应、企业面板扩容与 MCP 安全加固**
  - `AuthService` 新增 pending sign-in 生命周期 RPC（`Describe`/`Confirm`/`CompletePendingSignInLink`、挑战状态/重发及接入 Castle 反滥用 `castle_request_token` 的 `ScorePendingSignIn`）、带 `switch_proof` 的多账号切换、`attest_on_request`/`app_attest_required`、`Session` 活跃元数据及 `ViewerContext` 字段重构（`acting_team_id/kind`）。全链路接入 `SetMessageReaction` + `agent_message_reactions`（`workbench.anysphere-ui.js` `+796.8 KB` 表情数据集）、`ServiceAccountBudget`、xAI Profile/Connected Apps、GrokBot 属性墙与消费/ROI、Tailnet 共享设备、混合托管 SCM 仓库、`AgentHostApprovalReasonKind`、MCP URL elicitation（`cursor-mcp` `+4.5 KB`）、`mcp_oauth_desktop_cimd` 以及 `plugin-mcp-host.cjs`（`+15.3 KB`）资源 URL 安全校验（`disallowed_scheme`/`embedded_credentials`）。
- **Linux 主二进制更名（`grokbuild`）、`molten` 模块化拆分与冻结的工具/远控/安全基线**
  - Linux 主二进制更名为 `usr/share/cursor/grokbuild`（`linuxExecutableName: "grokbuild"`，桌面入口/`bin`/`AppRun` 全同步；Electron `43.8.9` / Chromium `150.0.7871.250` `224,775,416` B 逐字节未变）；`molten/engine.cjs`（`−268.7 KB`，拆出 `10` 模块）与 `electron-main/host.cjs`（`−438.0 KB`，拆出 `browser-views.cjs`/`theme-yaml.cjs`/`10` 语言包含 `pt-PT`/`sv`）模块化拆分，移除 `dune-devtools` 与 `@pierre/highlights`；特性开关 `1,126 → 1,139`（`+45` 默认 `false` / `−32`，含原默认 `true` 的 `mcp_input_schema_json` 与 `auth_desktop_dpop_login`）、动态配置 `298 → 305`（`+hybrid_tls_canary_probe_config`）、NLS `14,660 → 14,680`（`+32/−12`）、原生 `file_service`（`spawn crepectl`）/`crepectl` 更新；`ToolCall`（`77`）、`ClientSideToolV2`（`55`）、远控协议、`77` 个 HTTPS 主机、`x-cursor-*`（`29`）、`x-cursor-checksum` 与窗口加固计数全部冻结。

---

## 较早收录版本：3.32.25（2026-12-02）

详细改动见 [cursor/2026-12-02_3.32.25.md](cursor/2026-12-02_3.32.25.md)。_（官方 CDN `Last-Modified`：Win User `2026-12-01 22:02:08` GMT / 北京时间 `2026-12-02 06:02:08`，Win System 与 macOS `22:02:07` GMT / `06:02:07`，Linux `22:06:25` GMT / `06:06:25`；三端统一构建 `d3b7354f6e7809088c6623719f50cfbdf33a048f`；官方尚未发布更新说明。本篇对比 **`3.32.24 → 3.32.25`**；Linux `x86_64` AppImage 为全维度代码级静态 diff 载体，Win/Mac 仅作包身份核验，iOS 不在覆盖范围。）_

- **SSH Askpass 安全重构、Windows DACL 加固与退出日志脱敏（`molten/engine.cjs` `+51,744` B）**
  - 废弃环境变量 `MOLTEN_GLASS_ASKPASS_SECRET` 明文传参，改为受控文件 `MOLTEN_GLASS_ASKPASS_SECRET_FILE`（`O_RDONLY | O_NOFOLLOW` + `fstatSync(fd).isFile()`）+ 16 字节随机 `nonce` + 双向 `HMAC-SHA256`（`crypto.timingSafeEqual`）+ `MAX_REPLY = 64 KiB`。Windows 侧经 PowerShell（`-noprofile -noninteractive`，15 秒超时）强制对 `MG_ASKPASS_DIR` 与命名管道 `MG_ASKPASS_PIPE` 拒绝 `ReparsePoint`、校验 Owner SID、剥离继承 ACL（`SetAccessRuleProtection($true, $false)`）并强断言单条 Allow 规则（`Assert-SingleAllow`）；同步新增 8 项环境变量净化、按 PID 存活清理遗留 `askpass-/ap-<pid>-*` 及守护进程异常退出日志脱敏（`lifecycle/last-exit.json` + 尾 8 行/每行 ≤200 字符，`<|SECRET_TEXT_OMITTED|>` 及 IP/主机/用户擦除）。
- **守护进程系统根证书/代理栈、导入器预算与远端宿主/MCP 修复**
  - `daemon.cjs`（`+7,448` B）新增 `src/net/system-certificates.ts`（独立 `worker_threads` 线程 + 5 秒超时读取 `tls.getCACertificates("system")` 并注入 `tls.setDefaultCACertificates`，失败安全降级）、`routeNodeHttpThroughEnvProxy`（`HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY`）、迁移 spool 批处理上限（`128` blobs / `1 MiB`）与 `outputSuppressionOptions`。`import-process.cjs`（`+18,953` B）引入按 V8 堆缩放的 `CheckpointReadBudget`（`omitForBudget`）、`ENOSPC`/`SQLITE_FULL` 检测、`inFlight` 恢复、反复崩溃会话暂时搁置（`forgetExpiredImporterCrashes`）与 Windows `file://localhost/...` 路径修复（`out/main.js` `−59` B 修复 `state === "done" && remaining !== 0` 误拒续导）。`workbench.desktop`/`glass.main.js`（`+5,350`/`+5,345` B）新增远端扩展宿主 5 分钟 3 次失联熔断（唯一新增 NLS 键 `extensionService.remoteConnectionLossExhausted` + `waitForAgentHostBridgeBounded` 快速失败）与 `checkAllowedToInstall` 拦截分类（`sharedProcessMain.js`/`cliProcessMain.js` 同步引入连带打入 `marked`，各 `+37,491` B）；`molten/plugin-mcp-host.cjs`（`+1,603` B）新增 `applyRestMcpCursorAuthHeader`（匹配 `restMcpHost` 时自动附带 `Bearer <cursorAccessToken>` + `restartCursorHosted`）。
- **协议/开关/工具基线近全冻结与原生二进制微调**
  - 服务（`82`）、Unary RPC（`2,811`）、总方法（`2,951`）、消息（`desktop` `8,758` / `glass` `9,018`）、枚举（`766`/`96`）、特性开关（`1,126`，零翻转）、动态配置（`298`，零默认值变更）、`ToolCall`（`74`）、Electron `43.8.9` / Chromium `150.0.7871.250`、窗口加固计数、`x-cursor-checksum`（`Huf → Vuf`）、`x-cursor-*` 头（`28`）、API 主机与 DPoP/DBSC（`30`/`2`）全部不变；唯一协议字段扩展为 `aiserver.v1.BackgroundComposer + no:91 windows_workspace_root_path`（`cloudWindowsRoot`）。原生二进制更新：`file_service.linux-x64-gnu.node`（`+36,864` B，浅克隆 merge-base 临时目录、`--submodule=diff`、`bare_cleanup.rs`）与 `crepectl`（`+1,984` B，索引 `u32` 偏移边界校验）；归档总文件数 `12,659 → 12,659`（零增删）。

---

## 较早收录版本：3.32.24（2026-12-01）

详细改动见 [cursor/2026-12-01_3.32.24.md](cursor/2026-12-01_3.32.24.md)。_（官方 CDN `Last-Modified`：Win User `2026-11-30 19:48:13` GMT / 北京时间 `2026-12-01 03:48:13`，Win System 与 macOS `19:48:12` GMT / `03:48:12`，Linux `19:52:10` GMT / `03:52:10`；三端统一构建 `35373c21b6adbc9abeeaff77fdc78e2c008ba8a2`；官方尚未发布更新说明。本篇对比 **`3.32.10 → 3.32.24`**；Linux `x86_64` AppImage 为全维度代码级静态 diff 载体，Win/Mac 仅作包身份核验，iOS 不在覆盖范围。）_

- **Grok Build 品牌迁移落地、双轨 CLI 与 Mac 分发信号**
  - `/usr/share/applications/cursor.desktop` 将 `Name=Cursor → Name=Grok Build`（`Exec`/`Icon`/`StartupWMClass`/`cursor-url-handler.desktop` 保留原身份）；`product.json` 将 `displayBrand` 与 `cliCommandName` 翻转为 `grok-build`（`applicationName: "cursor"` / `nameShort: "Cursor"` 不变）；新增逐字节同 `bin/cursor` 的 `usr/share/cursor/bin/grok-build`（`6,117` B）+ 3 份 bash/zsh 补全，扩展 `shellCommandMigration`（`+repaired`/`+repairNeedsPrivileges` 与悬空链接 Repair 提示），macOS 官方 CDN 包名改为 `GrokBuild-darwin-universal.dmg`，并迁移默认关闭的开箱弹窗素材（`−14` 旧 PNG → `grokBuildUnboxing/media/` `+7` 新素材、侧边栏重放键、四卡片含 *"OpenAI models are back alongside Grok, Claude, and more"*、新增 `glass_grok_build_unboxing_via_in_app_ads` 与 `glass_grok_build_unboxing_config` fallback `launch_at: 2026-11-30T00:00:00Z`——开关均默认 `false`）。
- **协议计数冻结（仅 6 条可选字段扩展）与 `+4` 默认 `false` 开关（`1,122 → 1,126`）**
  - 服务数（`82`）、Unary RPC（`2,811`）、总方法数（`2,951`）、消息定义（`desktop` `8,758` / `glass` `9,018`；`aiserver.v1` `6,421`、`agent.v1` `1,141`）与枚举（`766`/`96`）全部冻结。新增字段：`AgentHostTurnOptions.host_fires_turn_hooks`、`SendAgentHostActionRequest.base_history_known_turns`、`glass` 独有 `AgentHostSessionMigrationSourceBegin.{yield_to_turns,lacks_blobs}` 及 `HasSeenAdRequest`/`MarkAdAsSeenRequest.for_auth_id`。新增 4 个默认 `false` 开关（零翻转）：`grok_rebrand_helper_sites_enabled`（bundle 零用点）、`glass_grok_build_unboxing_via_in_app_ads`、`cursor_vscode_db_import_remote`（配套 `out/main.js` `[AgentHostImport]` 远程记账）与 `agent_host_import_lacking_pieces`（配套 `agentHostImportGate.js` + daemon `lacking-pieces.js`）；`out/nls.keys.json` 新增 `+33 / −0` 键（`13,810 → 13,843`），其中 `30` 条为扩展签名拦截解释与操作文案。
- **Bundle 增量、守护进程新模块与冻结的运行时/工具/安全基线**
  - Electron `43.8.9` / Chromium `150.0.7871.250` / VS Code `1.147.0` 未变；`workbench.desktop.main.js` `+98,746` B、`workbench.glass.main.js` `+69,776` B、`out/main.js` `+10,900` B、`daemon.cjs` `+22,213` B（新增 `turn-hooks.js`、`async-event-fanout.js`、`subagent-learned-root.js`、`lacking-pieces.js`、`durable-session-store.js`、`session-catalog-index.js` 等）、`molten` `engine.cjs` `+47,716` B / `host.cjs` `+6,049` B；`cursor-mcp`、`anysphere-ui-automations` 与 `xai-commerce-prepaid` 功能层逐字节相同（`mcpProcessMain.js` `+25` B 重打包）；`ToolCall`、Remote Control（`17` RPC）、`x-cursor-checksum`（`raf → Huf`）、`x-` 头（`14`）、窗口加固、API 端点主机（`21`）与 DPoP/DBSC（`45`/`2`）全部未变。

---

## 较早收录版本：3.32.10（2026-11-26）

详细改动见 [cursor/2026-11-26_3.32.10.md](cursor/2026-11-26_3.32.10.md)。_（官方 CDN `Last-Modified`：Win/macOS `2026-11-26 06:23:54` GMT / 北京时间 `14:23:54`，Linux `06:28:03` GMT / 北京时间 `14:28:03`；三端统一构建 `0d3b96e46ce65af82ed74bc6f14883b33e1a0597`；官方尚未发布更新说明。本篇严格对比 **`3.32.4 → 3.32.10`**，**`3.30.14` 并非对比基线**；Linux `x86_64` AppImage 为全维度代码级静态 diff 载体，Win/Mac 仅作包身份核验。）_

- **Connect-RPC 协议面几乎全冻结，仅 3 条云端语音消息字段扩展（零新 RPC）**
  - 服务数（`82`）、Unary RPC（`2,811`）、总方法数（`2,951`）、消息定义（`6,421`）、`aiserver.v1`/`agent.v1` 枚举（`714`/`95`）与动态配置（`297`）全部未变。唯一协议增量为 3 条既有语音消息的可选/重复字段扩展：`ExecuteCloudAgentVoiceToolRequest`（`+no:5 prefer_steer`、`+no:6 idempotency_key`）、`ExecuteCloudAgentVoiceToolResponse`（`+no:2 message_id`、`+no:3 handover`、`+no:4 parked`）与 `RealtimeVoiceSessionPlan`（`+no:15 situation_brief`、`+no:16 situation_open_ask`、`+no:17 recent_conversation`、`+no:18 keyterms`）。
- **三个默认 `false` 预埋开关（`1,119 → 1,122`）与 `+10` 条 Agents 窗口切换 NLS**
  - 新增 `composer_stored_chat_guard`（新工作台模块 `storedChatGuard.js`，含 `renderer.composer.stored_chat_guard.{conflict,daemon_behind}` 埋点与 `"Chat has newer messages elsewhere"` / `"Continue from the last saved message"` 提示文案）、`cursor_vscode_db_import`（工作台开关表注册，配套守护进程新增 `storage/session/import-lineage.js` + `POST_IMPORT_CHECKPOINT_KEY` 与 `storage/manifest/legacy-migration-provenance.js`，内嵌模块 `2,496 → 2,498`）及 `desktop_windows_unattended_update`（同步至应用存储并接入 `out/main.js`）。`out/nls.messages.json`（`11,998 → 12,008`）新增的 `10` 条文案全部用于 Beta/内置 Agents 窗口重启切换。
- **收敛型 Bundle 增量与冻结的运行时/工具/安全面**
  - Electron `43.8.9` / Chromium `150.0.7871.250` / VS Code `1.147.0` 未变；四个次级 bundle（`mcpProcessMain.js`、`cursor-mcp/dist/main.js`、`workbench.anysphere-ui-automations.js`、`workbench.xai-commerce-prepaid.js`）功能层逐字节相同（仅尾部 37 字节 sourcemap commit 串变化）；`workbench.desktop.main.js` `+52,505` B、`workbench.glass.main.js` `+55,277` B、`out/main.js` `+12,042` B（`827 → 827` 模块引用）、`daemon.cjs` `+35,136` B、`molten` `engine.cjs` `+23,260` B / `host.cjs` `+3,114` B；`ToolCall`（`77`）、Remote Control（`17` 个 RPC、`pairing_proof`）、`x-cursor-checksum`、请求头（`30`）、窗口加固计数及默认 `false` 的 DPoP/DBSC 开关均未变化。

---

## 较早收录版本：3.30.14（2026-11-14）

详细改动见 [cursor/2026-11-14_3.30.14.md](cursor/2026-11-14_3.30.14.md)。_（CDN 发布时间：北京时间 `2026-11-14 04:27` / `2026-11-13 20:27:26` GMT；三端同一生产构建 `5f54c817…`；官方 changelog 尚未收录。）_

- **默认关闭的「Deploy App」在线应用发布（Unary RPC `+1`；特性开关 `+2`；动态配置 `+5`）**
  - 新增全协议唯一新方法 `AppPublishService.getAppsEligibility`（Unary RPC `2,555 → 2,556`，消息 `5,923 → 5,925`）、默认关闭的 `cloud_agent_apps` 与 `glass_deploy_with_cursor_pill`、`glass_apps_growth_config`（部署意图关键词表与云端仓库根 `publish-app` 提示词）、`molten` `apps-publish-CtW5oKQc.js` 发布提案确认流与状态机（`submitting`/`published`/`refused`）及 `dev-server-open.ts`/`preview-card.tsx`/`forwarded-port.ts`，以及 `21` 条桌面 NLS 文案（工程上云时明确排除依赖、构建产物与 `.env` 文件）。
- **守护进程仓库路径 Glob 规则、调用窗口识别与 `SideChatInfo` 子代理字段**
  - `daemon.cjs`（`+4.2 KB`）新增 `../local-exec/dist/services/team-repo-rules.js`，将 `getTeamRepos()` 团队黑白名单从整仓 URL 匹配细化为默认阻断（fail-closed）的 `{url, patterns[]}` Glob 规则（`picomatch` `{dot: true}` + `2,048` 项 LRU 缓存、支持 `*` 通配仓与 `org-*` URL 通配、`inCursorDataDir` 豁免），并新增 `src/identity/caller-window.ts`（解析 `x-cursor-client-layout` / `x-cursor-glass-renderer` 标记 `isGlassRoot`）、`SideChatInfo.subagent_type`（`no:3`）及 MCP placement 路由错误分类（`needs_auth`/`not_reachable`/`tool_not_found`）。
- **主进程 `grokConfigFiles.js`、Electron `43.8.9` 升级与冻结的工具/远控/安全面**
  - `out/main.js` 新增跨平台模块 `grokConfigFiles.js` 读取 `GROK_HOME` 或 `~/.grok/{managed_config,config,requirements}.toml`、校验 `trace_upload_credentials_file`（绝对路径且 `≤64 KB`）并支持提交 Grok 反馈；三端同步升级 Electron `43.8.4 → 43.8.9`（重编 `@parcel/watcher` 与 `tree-sitter`），`agent.v1.ToolCall`、`mcpProcessMain.js`、`cursor-mcp`、Remote Control（`17` + `59` RPC、`pairing_proof`）、`x-cursor-checksum` 与窗口加固计数均零变化。

---

## 较早收录版本：3.30.8（2026-11-12）

详细改动见 [cursor/2026-11-12_3.30.8.md](cursor/2026-11-12_3.30.8.md)。_（安装包发布时间：Win/macOS 北京时间 `2026-11-12 06:23`，Linux 北京时间 `2026-11-12 10:26`；三端同一生产构建 `4a44c846…`；官方 changelog 尚未收录。）_

- **协议与后台安全治理扩张（Unary RPC `+111`；消息 `+200`）**
  - `DashboardService` 新增 `56` 个 RPC（Step-Up 二次认证、第三方 OAuth 应用全生命周期、`staff*` API Key 盘点、成员会话吊销、Grok 积分包计费与 Sand 出站/预算控制）；`GrokBotService` 新增 `48` 个 RPC（日历流式监听、购物车、试穿、短信绑定，配合默认关闭的 `glass_grok_build_unboxing` *"Cursor is now Grok Build"* 弹窗）；新增 QUIC 探测 `https://cursor-cdn.com/cdn-cgi/trace` 与 `voiceCallReachability.js`（`https://api.x.ai/v1/realtime`）。
- **智能体工具面与客户端 MCP 策略落地**
  - `agent.v1.ToolCall`（`72 → 74`）新增 `manage_access_tool_call`（`no:95`）与服务端下发代码兜底 `execute_tool_call`（`no:1000`，含 `rejected` 拒绝分支）；客户端新增 `McpError.policy_blocked_reason` + `mcpSurfaceAccess.js` + `mcpRepoScope.js` 落地管理员 MCP 黑白名单与跨 Worktree 状态共享；`mcpProcessMain.js` 新增 OAuth discovery `429`/`503` 退避、禁用 V8 编译缓存与备用 PowerShell 预热池，新增 `McpSuccess.mcp_app_document`、`mcp_event` 自动化触发器与 `kalshi` 连接器（移除旧 Outlook/OneDrive/Teams 屏蔽集合）。
- **远控 `pairing_proof`、`molten` Worker 与主进程加固**
  - `TrustControllerRequest` / `PendingControllerApproval` 新增 P-256 `pairing_proof` 配对证明，`AgentHostService` 扩充 `10` 个方法（`RestoreFileCheckpoints`、`ListMcpServers`、`UpdateMcpServer`、会话归档/置顶/未读及 `WatchDaemonReports`）；`molten` 新增 `ai-tracking-worker.cjs`（本地 SQLite `~/.cursor/ai-tracking/ai-code-tracking.db`），主进程新增 `27` 个模块涵盖 `airlockEngine.js`（Docker/Podman）+ `admitOrbitAirlockLocalTurn`、守护进程 `--environment-file` 严格校验后即读即删及 `6` 个空闲更新重启模块。

---

## 近期架构基线版本：3.28.7（2026-11-03）

详细改动见 [cursor/2026-11-03_3.28.7.md](cursor/2026-11-03_3.28.7.md)。

### 版本概览

Cursor Desktop `3.28.7`（commit `25b52e7`，基于 VS Code `1.128.0`）采用双工作台包架构（经典 IDE `workbench.desktop.main.js` 与独立 **Agents / Glass** 窗口 `workbench.glass.main.js`），由云端承载智能体主循环并向本地派发 **70+ 种强类型 `agent.v1.ToolCall` 客户端工具**，通过基于 ECDSA P-256 DPoP 密钥证明与 6 位配对码挑战签名的 HTTP/2 Connect 双向出站隧道（`aiserver.v1.RemoteAgentHostPresenceService`）实现 **Remote Control（「Steer from Phone」手机远程控本机）**，并延续 `3.24.x` 引入的独立 Electron `utilityProcess` MCP 沙箱宿主架构（详见 [cursor/2026-10-09_3.24.12.md](cursor/2026-10-09_3.24.12.md)）。

### Remote Control 出站中继隧道与密码学配对机制

- **「推理上云、工具留本机」混合执行模型**：
  - 在 Agents 窗口开启 Remote Control 后，智能体会话循环迁移至 Cursor 云端运行，而文件读写、Ripgrep 搜索与终端命令仍经出站隧道回落至用户本机执行，无需开放任何入站端口或 P2P 打洞；支持开启防休眠（`Keep this computer awake`）及一键将本地会话迁移至云端虚拟机（`Move to Cloud`）。
- **`aiserver.v1.RemoteAgentHostPresenceService`（17 个 Connect-RPC 方法）**：
  - 客户端主动向 `https://api2.cursor.sh` 建立 `ConnectTarget` HTTP/2 Connect 持久双向流，复用承载反向工具调用、Git 状态同步、主机注册、心跳续租、配对审批与唤醒在线状态管理。
- **ECDSA P-256 主机密钥、`x-cursor-agent-host-proof` DPoP 证明与 6 位配对码**：
  - 本机生成持久化 ECDSA P-256 密钥对并经 Electron `safeStorage`（前缀 `cursor-safe-storage:v1:`）加密存储，每次隧道与在线状态请求均签发短期 DPoP 风格 JWT 写入 `x-cursor-agent-host-proof` 请求头。
  - 手机控制端配对时展示 6 位字母数字配对码，对移动端会话与本机公钥执行挑战签名绑定。

### 网络拓扑、桌面登录流与移动端会话契约

- **多域名服务分工（`aiserver.v1.*` 与 `origin.v1.*`）**：
  - 常规 Connect-RPC 默认发往 `api2.cursor.sh`；Cursor Tab 补全与指标走 `api3.cursor.sh` 及区域节点 `api4.cursor.sh`；按隐私模式分流的 Agent 流式请求走 `agent*.api5.cursor.sh`；代码库索引与遥测走带独立 `repo42AuthToken` 的 `repo42.cursor.sh`；云端 Agent、沙箱 SCM 与托管 `cursor-origin` MCP（`https://api.origin.cursor.com/mcp`）走 `api.origin.cursor.com`；认证走 `prod.authentication.cursor.sh` 与 `authenticator.cursor.sh`。
- **Challenge/Verifier 轮询登录与自定义请求头**：
  - 桌面端登录拉起 `/loginDeepControl?challenge=...&uuid=...`（Agents 窗口附加 `&surface=glass`）并以 500 ms 间隔轮询 `/auth/poll`（辅以 `cursor://cursorAuth` 深链兜底），签发的标准三段式 JWT 存入 `safeStorage`。
  - 统一通过 `setCommonHeaders` 注入 `x-cursor-checksum`（链式 XOR 混淆时间戳 + `machineId` + 网卡 MAC 的 SHA-256）、`x-cursor-client-version`、`x-cursor-client-layout`、`x-cursor-glass-renderer`、`x-ghost-mode` 及企业策略头 `x-cursor-mdm-signin-policy`。
- **移动端会话与 iOS 灵动岛协议契约**：
  - 协议层共享 `aiserver.v1.AuthService` 的 5 个移动端专属会话 RPC（`CreateMobileSession`、`UpgradeMobileSession`、`RefreshMobileSession`、`RevokeMobileSessionFamily`、`ConvertMobileSessionToRefreshPair`）以及 `SyncLiveActivity` 与 `/api/auth/registerPushNotificationToken`，支撑官方 iOS 客户端（`co.anysphere.cursor`，要求 `iOS 26.0+`）最多同时在锁屏/灵动岛追踪 8 个并行 Agent。

### 三代并存的客户端内置工具体系（70+ 工具）

- **`agent.v1.ToolCall` 强类型联合体与 `ClientSideToolV2` 兼容层**：
  - 完整覆盖文件与检索（`read_file_v2`、`edit_file_v2` / `apply_patch`、`delete_file`、`list_dir_v2`、`ripgrep_raw_search`、`glob_file_search`、`semantic_search_full`、`read_lints`）、受 `@anysphere/sandbox-helper`（及 Linux `cursor-sandbox-apparmor`）沙箱保护的 `run_terminal_command_v2`、多子代理集群与后台任务编排、`write_canvas` 交互画布、PR **Code Tour** 代码导览、`computer_use` 及 `mcp_tool_call` / `get_mcp_tools`。
  - 内置 `PromptContextUsageTree` 分层统计系统提示词、规则、文件与工具结果的上下文 Token 消耗。

---

## 近期架构基线版本：3.24.12（2026-10-09）

详细改动见 [cursor/2026-10-09_3.24.12.md](cursor/2026-10-09_3.24.12.md)。

### 版本概览

Cursor Desktop `3.24.12` 奠定了 Cursor 3.x 的多进程 MCP（Model Context Protocol）核心架构：外部 MCP 服务器统一交由独立的 Electron `utilityProcess`（`out/vs/code/electron-utility/mcpProcess/mcpProcessMain.js`）托管并结合 `@anysphere/sandbox-helper` 实施沙箱隔离；同时通过内部扩展通道 `mcp-provider://` 在进程内原生提供 `cursor-ide-browser`（16 个工具）与 `cursor-computer-use`（17 个工具）两大官方自动化服务。

### 独立 `utilityProcess` MCP 宿主与协议握手

- **辅助进程隔离与沙箱化子进程派生**：
  - 主进程拉起共享的 `mcpProcessMain.js`（Electron `utilityProcess`），通过 IPC 与各工作台窗口通信。
  - 基于 `@modelcontextprotocol/sdk@1.25.1` 支持三种客户端传输：`StdioClientTransport`（按策略调用 `@anysphere/sandbox-helper` 施加文件与网络沙箱）、`StreamableHTTPClientTransport`（默认开启旧版 SSE 自动降级与 404 会话墓碑机制）以及 `SSEClientTransport`。
- **协议版本协商与 MCP Apps 交互式 UI 扩展**：
  - `initialize` 固定请求 `protocolVersion: "2025-11-25"`、`clientInfo: { name: "cursor-vscode", version: "1.0.0" }`（HTTP 传输 `User-Agent` 携带真实 `Cursor/<version> (<platform> <arch>)`），声明能力 `{ elicitation: { form: {} }, roots: { listChanged: false }, extensions: { "io.modelcontextprotocol/ui": { mimeTypes: ["text/html;profile=mcp-app"] } } }`（刻意不开放 `sampling/createMessage`）。
  - 自动翻页拉取全部 `tools/list`（`nextCursor`），支持基于 `_meta.progressToken` 的进度超时重置，并在大文本结果超阈值时自动落盘替换为文件路径摘要。

### `mcp.json` 配置体系、OAuth 2.1 认证与安全审批

- **六层配置合并与跨端自动发现**：
  - 按优先级合并 `default`、`~/.cursor/mcp.json`（写入自动 `chmod 0600`）、`<workspaceFolder>/.cursor/mcp.json`、扩展注册、插件与 `mcp-provider://`，并支持通过 `chat.mcp.discovery.enabled` 自动发现 `<folder>/.vscode/mcp.json`、Claude Desktop `claude_desktop_config.json` 与 Windsurf `mcp_config.json`（默认标记为未信任，首次调用强制弹窗确认）。
  - 运行时支持 JSONC 注释与尾逗号容错，提供 `${ENV:-default}` 与 VS Code `${workspaceFolder}` / `${userHome}` / `${command:...}` 双阶段变量插值；`stdio` 分支支持 `{command, args, env, envFile, enabledTools}`，远程分支支持 `{url, headers, auth: {CLIENT_ID, CLIENT_SECRET, scopes}, placement: "server" | "client", enabledTools}`。
- **OAuth 2.1 自动发现与托管 REST-MCP**：
  - 支持读取 `.well-known/oauth-protected-resource` 元数据（含 `cursor_client_id`、`cursor_backend_only_token_exchange` 等扩展字段）、内置 Google Workspace / Slack / Shopify / HubSpot / X 等静态 OAuth 配置，监听 `cursor://anysphere.cursor-mcp/oauth/return` 与本地回环端口回调，并对 `https://api.cursor.com/rest-mcp/<provider>/mcp` 及内置 `cursor-origin` 自动注入 `x-cursor-auth` 鉴权头。
- **项目级配置哈希重审批与权限白名单**：
  - 对项目级 `.cursor/mcp.json` 条目计算 16 位配置哈希（`<identifier>:<hash16>` 存入 `approvedProjectMcpServers`），仓库内配置一旦变更立即自动禁用并要求用户重新审批。
  - `ComposerDecisionsService` 综合评估 `composerState.mcpAllowedTools`（支持 `*` 通配符的 `serverId:toolName`）、`permissions.json`（自动将导入的 `mcp__server__tool` 转换为 `MCP:<toolName>`）、`cursor/requiresConfirmation` 注解与企业级 `allowedMcpConfiguration` 策略；在 `agent.v1.AgentRunRequest` 中以 `${serverIdentifier}-${toolName}` 命名打包 `McpToolDefinition`。

### 内置官方扩展 MCP 服务

- **`cursor-ide-browser`（16 个 `browser_*` 工具 + CDP）**：
  - 通过 `mcp-provider://cursor-ide-browser` 进程内注册，提供页面导航（`browser_navigate`、`browser_navigate_back`、`browser_reload`）、状态观测（`browser_snapshot`、`browser_take_screenshot`、`browser_console_messages`、`browser_network_requests`）、交互控制（`browser_click`、`browser_type`、`browser_hover`、`browser_drag`、`browser_select_option`、`browser_press_key`、`browser_wait_for`、`browser_resize`）与标签页管理（`browser_tabs`）。
- **`cursor-computer-use`（17 个 `computer_*` 工具，支持 macOS 与 Windows）**：
  - 通过 `mcp-provider://cursor-computer-use` 进程内注册，提供涵盖屏幕/窗口截图、光标移动、单双击/右键/中键、拖拽、滚动、文本输入、组合快捷键、光标坐标查询与等待同步的 17 项原生桌面操控工具。
