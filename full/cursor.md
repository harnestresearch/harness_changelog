# Cursor Latest Changes

English | [简体中文](../zh-CN/full/cursor.md) · [Highlight](../cursor.md) | **Full Detail**

> See [cursor/README.md](cursor/README.md) for the complete five-platform index (`mac`, `win`, `ubuntu`, `ios`, `android`) covering all 452 releases (432 Desktop releases up to `3.33.38` + 20 iOS releases up to `ios-1.17.0`; intermediate desktop releases between `3.30.14` and `3.32.10`—including `3.32.4`—are not yet cataloged in this repository; standalone Android unreleased).

## 3.33.38 (2026-12-09)

See [cursor/2026-12-09_3.33.38.md](cursor/2026-12-09_3.33.38.md) for full details. _(Official CDN `Last-Modified`: Win user `2026-12-09 01:14:27` GMT / `09:14:27` UTC+8, Win system `01:14:25` GMT / `09:14:25` UTC+8, macOS `01:14:24` GMT / `09:14:24` UTC+8, Linux `01:19:09` GMT / `09:19:09` UTC+8; unified commit `a8bfc87b85413db79ee7568771c0de26b85f5150`, ending the `3.31+` dual-hash `commit`/`realCommit` split; no official release notes published. Compares **`3.33.34 → 3.33.38`**. Full code-level static diff on Linux `x86_64` AppImage; Win/Mac package identity only; iOS out of scope.)_

- **Smart Router Auto-Switch (`molten/engine.cjs` `+23,105` B), One-Time Cloud Default & Worktree Projects Nudges (`workbench.glass.main.js` `+25,649` B)**
  - Adds an engine-side auto-switch state machine triggered by server error `details.additionalInfo` (`autoSwitchToModel`/`autoSwitchOptimizeFor`/`autoSwitchMessage`/`autoSwitchRefreshAvailableModels`) with give-back hold tracking (`heldAutoSwitchGiveBack`/`isGiveBackEligible`/`handoffHoldMs`) and a pre-wired `SmartRouterAutoSwitchBanner` channel (`GetUsageLimitStatusAndActiveGrantsResponse +no:7`, `MidConversationModelRecommendationContext +no:6`; `0` camelCase UI hits in desktop/glass). Replaces `default_web_users_cloud_in_glass` with `glass_one_time_cloud_default` (`{variant:""}`) + default-`false` `glass_one_time_cloud_default_kill_switch` (`unset→offered→spent` state machine + `listBackgroundComposers` web-history audience check). Extends Projects nudges to Git worktrees (`glass_worktree_projects_nudge`, `PROJECTS_NUDGE_WORKTREE_CLOCK`, `ProjectsNudgeExperimentClockSchema`, `worktreeManagerService.holdWorktreeForCloudAgent` / `releaseIfConfirmedArchived`, `no_worker`/`loading`/`connected`/`disconnected` status, inline English copy).
- **Daemon Bounded Lifecycle (`daemon.cjs` `+19,583` B), Windows WMI Process Tracking & MCP SDK `windowsHide` Re-Patch**
  - `daemon.cjs` (modules `2,833 → 2,834`, `src/` `171 → 171`) adds `settleWithin` (`BOUNDED_CLEANUP_LIMIT_MS = 200`), staged `SIGTERM → SIGKILL` shell reaping (`SHELL_KILL_REAP_MS`/`SHELL_KILL_REAP_POLL_MS`), `src/identity/stop-caller.ts`, `agent/tools/core/discard-failed-worker-pool.js`, and `constants/dist/windows-process-wmi.js` (`wmisearcher` + DMTF timestamp parser replacing PowerShell `CimInstance`), removing `src/session/stale-shm.ts` and `context/dist/logger.js`. Vendored `@modelcontextprotocol/sdk@1.25.1` re-patches `client/stdio.js` with `windowsHide: process.platform === 'win32'` (upstream `1.32` backport); `cursor-mcp` adds `ReportProcessMetricsV2` telemetry disclosure; daemon adds `MCP_ADMIN_TOOL_LIMIT_REFUSAL_REASONS`.
- **Zero-RPC Protocol Freeze, Auth/Storage/Import Hardening, Frozen Native Layer & `3.33.34` Errata**
  - Services (`82`), unary RPCs (`2,874 → 2,874`, zero delta), all `4` enum namespaces, and desktop NLS (`1,374` key groups / `14,046` values, zero edits) are frozen; messages add `+1/−0` (`SmartRouterAutoSwitchBanner` + `3` field extensions incl. `StartBackgroundComposerFromSnapshotRequest.user_picked_model`), gates `1,142 → 1,143` (`+1` default-`false`), configs `307 → 308` (`+2/−1`). Adds DPoP legacy session retirement (`cursorAuth/endedLegacySessions`, `sendLegacyRefreshUnlessEnded` in `out/main.js` `+3,970` B), five-process `droppedWrites`/`persistedCallbacks` hardening (`sharedProcess`/`cliProcess`/`extensionHost`/`extensionHostWorker` `+980` B each), `ChatTimer` timeouts (`import-process.cjs` `+2,981` B) + `remoteRunRetryDelaysMs`, proxy-lookup telemetry, and `40+` CLI process-name allowlist. Only `57` same-path files differ substantively; Electron `43.8.9` (`grokbuild`), all `40` native binaries, tools, Remote Control, hosts, `x-cursor-*`, and window hardening are frozen (`+49 KB` AppImage / `+167 KB` unpacked). **Errata on `3.33.34`**: direct `WIN_CERTIFICATE` table walk confirms Windows Authenticode stays `15,656` B across `3.33.23`/`3.33.34`/`3.33.38` (not `169,512` B), and prior `3.33.34` daemon module regressions/removals were regex extraction artifacts.

---

## Earlier Cataloged Release: 3.33.34 (2026-12-08)

See [cursor/2026-12-08_3.33.34.md](cursor/2026-12-08_3.33.34.md) for full details. _(Official CDN `Last-Modified`: Win user `2026-12-07 23:31:25` GMT / `2026-12-08 07:31:25` UTC+8, Win system `23:31:24` GMT / `07:31:24` UTC+8, macOS `23:31:23` GMT / `07:31:23` UTC+8, Linux `23:36:04` GMT / `07:36:04` UTC+8; unified commit `da7d658efea8dca5259143d66fbb2bbf4d289fc2`; no versioned official release notes published—`cursor.com/changelog` added unversioned `2026-12-07` entry "Multiplayer Agents Everywhere you Work". Compares **`3.33.23 → 3.33.34`**. Full code-level static diff on Linux `x86_64` AppImage; Win/Mac package identity only; iOS out of scope.)_

- **Linux AppImage GPG Self-Update (`out/main.js` `+15,683` B), macOS `arm64` Migration & Packaging Shifts**
  - Adds `appImageDirectDownload.js` with `directDownload` + detached GPG verification (`gpg2`/`gpg`/`gpgv` `GOODSIG`/`VALIDSIG`, `trustedPublicKey`, `sha256_sig`/`sig_key`, `SIGNATURE_*` error taxonomy) and current-user bundle ownership checks (`isRunningBundleOwnedByCurrentUser`), adds `transport.hybrid_tls_canary_probe` to main-process telemetry allowlist, and wires gated macOS `universal → arm64` migration (`cursor.update.universalToArm64Migration`, `isRunningUnderArm64Translation`, default-`false` `desktop_mac_migrate_universal_to_arm64`). Windows installers complete the `Cursor* → GrokBuild*` filename rename _(erratum verified in `3.33.38`: Authenticode cert table stays `15,656` B unchanged)_; download API switches to HTTP `200` JSON with macOS adding `pkgUrl` (`GrokBuild-darwin-universal.pkg`).
- **Daemon Egress Proxy (`daemon.cjs` `+24,760` B), Ungated Private Inference (`engine.cjs` `+46,348` B) & Projects Credits**
  - `daemon.cjs` adds hot-reloadable `src/net/client-proxy.ts` / `client-proxy-http.ts`, `glass`-only `AgentHostClientProxySettings` (`UpdateAgentHostDaemonAuthRequest +proxy_settings`), and staged `agent_host.remote_egress_decision` wait ladder `[250, 1000, 2500, 5000]` ms (gated by default-`false` `agent_host_egress_wait_5s`) _(erratum verified in `3.33.38`: previously flagged daemon module regressions/removals were regex extraction artifacts)_. `molten/engine.cjs` introduces ungated `CURSOR_PRIVATE_INFERENCE_*` BYO model gateway support (`responses`/`chat_completions`/`messages`, `MOLTEN_GLASS_STORED_PRIVATE_INFERENCE_MODE` `forced`/`can-switch`/`none`, wired across workbench/extensionHost/agent-host/search-worker). Adds sole new RPC `InAppAdService.getCampaignCreditEligibility` + `projects_credits_composer_nudge_2026_12` (`enabled: false`) + `4` NLS nudges (daemon Slack/Teams counts unchanged—multiplayer lives server-side).
- **Near-Frozen Protocol (`+1` Unary RPC), Local Hardening & Frozen Native/Tool/Security Layer**
  - Services stay `82`, unary `2,873 → 2,874` (`+1`), `desktop` msgs `8,928 → 8,930` (`+2/−0`, `+GetSecuritybotResolutionStatsResponse.judged_count`), `glass` msgs `9,216 → 9,219` (`+3/−0`), all `4` enum namespaces frozen, gates `1,139 → 1,142` (`+3` default-`false`), configs `305 → 307` (`+customize_landing_view`, `+projects_credits_composer_nudge_2026_12`), NLS `14,680 → 14,684` (`+4`). Adds reworked `_anysphereActivationGates` hold/settle state machine (`extensionHostProcess.js` `+1,774` B with `activationAwaitsRenderer` + `40+` 64-hex constants), four-process flush retry (`sharedProcessMain`/`cliProcessMain` `+953` B each), `molten` Windows ACL PowerShell helper + built-in post-quantum migration audit prompt, Computer Use sidecar pipe ownership (`+4,418` B), importer ownership guards (`+3,996` B), `McpApprovalStore` / `GetManagedSkills` (`cursor-mcp` `+1,291` B), and doubled `browser-history-thread.cjs` (`11.7 → 28.3 KB`). Only `61` same-path files differ substantively; Electron `43.8.9`, all native binaries (`file_service`/`crepectl`/`rg`/29 `.node`), tools, Remote Control, `77` hosts, `x-cursor-*` (`29`), and window hardening are frozen (`−30.5 MB` AppImage drop is purely squashfs packaging; `+236 KB` unpacked).

---

## Earlier Cataloged Release: 3.33.23 (2026-12-04)

See [cursor/2026-12-04_3.33.23.md](cursor/2026-12-04_3.33.23.md) for full details. _(Official CDN `Last-Modified`: Win user `2026-12-04 07:15:06` GMT / `15:15:06` UTC+8, Win system & macOS `07:15:04` GMT / `15:15:04` UTC+8, Linux `07:19:16` GMT / `15:19:16` UTC+8; unified commit `2e11a4762cfadb754c867325465bb36973a214ed`; no official release notes published. Compares **`3.32.25 → 3.33.23`**. Full code-level static diff on Linux `x86_64` AppImage; Win/Mac package identity only; iOS out of scope.)_

- **Protocol Expansion (`+62` Unary RPCs; `+171 / −1` Messages) & Daemon Cloud-Session Bridge (`daemon.cjs` `+602,938` B)**
  - Services stay at `82`, unary RPCs grow `2,811 → 2,873` (`DashboardService +34`, `AuthService +7`, `BackgroundComposerService +7`, `GrokBotService +7/−2`, `GkwService +3`, `AutomationsService +2`, `AiService`/`GrokBotThirdPartyService`/`OriginCiSecretsService`/`XaiUnificationPartnerService +1` each), `desktop` messages grow `8,758 → 8,928` (sole removal: `CloudAgentVoiceCall.Hold`), and `aiserver.v1` enums grow `766 → 788` (`+24/−2`). `daemon.cjs` (modules `146 → 170`) adds `src/cloud-sessions/*` (`10` modules), `src/host/cloud-session-{attach,send,title}`, `src/cloud-repositories/*` (github/origin), and `https://api.origin.cursor.com`, launching/attaching/queueing cloud `bc-` sessions (`cloudLaunchOf`, `SendAgentHostActionRequest` `delivery=QUEUE`, `attachSession`/`getSessionBlobs`).
- **Pending Sign-In Overhaul, Message Reactions, Enterprise Governance & MCP Hardening**
  - `AuthService` adds pending sign-in lifecycle RPCs (`Describe`/`Confirm`/`CompletePendingSignInLink`, challenge status/resend, `ScorePendingSignIn` with Castle anti-abuse `castle_request_token`), `switch_proof` account choice, `attest_on_request`/`app_attest_required`, `Session` active metadata, and reworked `ViewerContext` (`acting_team_id/kind`). Wires end-to-end `SetMessageReaction` + `agent_message_reactions` (`workbench.anysphere-ui.js` `+796.8 KB` emoji dataset), `ServiceAccountBudget`, xAI Profile/Connected Apps, GrokBot attribute wall & spend/ROI, Tailnet shared devices, mixed-host SCM repos, `AgentHostApprovalReasonKind`, MCP URL elicitation (`cursor-mcp` `+4.5 KB`), `mcp_oauth_desktop_cimd`, and `plugin-mcp-host.cjs` (`+15.3 KB`) resource URL validation (`disallowed_scheme`/`embedded_credentials`).
- **Linux Binary Rename (`grokbuild`), `molten` Modularization & Frozen Tool/Remote/Security Surfaces**
  - Renames Linux main binary `usr/share/cursor/cursor → grokbuild` (`linuxExecutableName: "grokbuild"`, desktop entries/`bin`/`AppRun` synced; Electron `43.8.9` / Chromium `150.0.7871.250` `224,775,416` B byte-identical), splits `molten/engine.cjs` (`−268.7 KB`, `10` modules) and `electron-main/host.cjs` (`−438.0 KB`, `browser-views.cjs`/`theme-yaml.cjs`/`10` locales incl. `pt-PT`/`sv`), removes `dune-devtools` and `@pierre/highlights`, and updates gates `1,126 → 1,139` (`+45` default-`false` / `−32` incl. previously default-`true` `mcp_input_schema_json` and `auth_desktop_dpop_login`), configs `298 → 305` (`+hybrid_tls_canary_probe_config`), NLS `14,660 → 14,680` (`+32/−12`), and native `file_service` (`spawn crepectl`) / `crepectl`; `ToolCall` (`77`), `ClientSideToolV2` (`55`), Remote Control, `77` HTTPS hosts, `x-cursor-*` (`29`), `x-cursor-checksum`, and window hardening are all unchanged.

---

## Earlier Cataloged Release: 3.32.25 (2026-12-02)

See [cursor/2026-12-02_3.32.25.md](cursor/2026-12-02_3.32.25.md) for full details. _(Official CDN `Last-Modified`: Win user `2026-12-01 22:02:08` GMT / `2026-12-02 06:02:08` UTC+8, Win system & macOS `22:02:07` GMT / `06:02:07` UTC+8, Linux `22:06:25` GMT / `06:06:25` UTC+8; unified commit `d3b7354f6e7809088c6623719f50cfbdf33a048f`; no official release notes published. Compares **`3.32.24 → 3.32.25`**. Full code-level static diff on Linux `x86_64` AppImage; Win/Mac package identity only; iOS out of scope.)_

- **SSH Askpass Security Rewrite, Windows DACL Enforcement & Exit-Log Redaction (`molten/engine.cjs` `+51,744` B)**
  - Replaces plaintext `MOLTEN_GLASS_ASKPASS_SECRET` env-var secret passing with `MOLTEN_GLASS_ASKPASS_SECRET_FILE` (`O_RDONLY | O_NOFOLLOW` + `fstatSync(fd).isFile()`), 16-byte random `nonce`, bidirectional `HMAC-SHA256` with `crypto.timingSafeEqual`, and `MAX_REPLY = 64 KiB`. On Windows, runs PowerShell (`-noprofile -noninteractive`, 15 s timeout) against `MG_ASKPASS_DIR` and `MG_ASKPASS_PIPE` to block `ReparsePoint`, verify owner SID, strip inherited ACLs (`SetAccessRuleProtection($true, $false)`), and assert a single Allow ACE (`Assert-SingleAllow`); adds 8-var env sanitization, PID-liveness cleanup of stale `askpass-/ap-<pid>-*` files, and daemon crash-exit log redaction (`lifecycle/last-exit.json`, tail 8 lines ≤200 chars, `<|SECRET_TEXT_OMITTED|>` + IP/host/user masking).
- **Daemon System CA / Env Proxy Stack, Importer Budgets & Remote Host / MCP Fixes**
  - `daemon.cjs` (`+7,448` B) adds `src/net/system-certificates.ts` (worker-thread `tls.getCACertificates("system")` with 5 s timeout, merging into `tls.setDefaultCACertificates` with safe fallback), `routeNodeHttpThroughEnvProxy` (`HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY`), migration spool caps (`128` blobs / `1 MiB`), and `outputSuppressionOptions`. `import-process.cjs` (`+18,953` B) adds V8-heap-scaled `CheckpointReadBudget` (`omitForBudget`), `ENOSPC`/`SQLITE_FULL` detection, `inFlight` recovery, repeated-crash session set-aside (`forgetExpiredImporterCrashes`), and Windows `file://localhost/...` path fix (`out/main.js` `−59` B fixes resume when `state === "done" && remaining !== 0`). `workbench.desktop`/`glass.main.js` (`+5,350`/`+5,345` B) add a 3-in-5-minute remote extension host disconnect circuit breaker (sole new NLS key `extensionService.remoteConnectionLossExhausted` + fast `waitForAgentHostBridgeBounded` fail) and `checkAllowedToInstall` diagnostics (shared with `sharedProcessMain.js`/`cliProcessMain.js`, each `+37,491` B pulling in `marked`); `molten/plugin-mcp-host.cjs` (`+1,603` B) adds `applyRestMcpCursorAuthHeader` (`Bearer <cursorAccessToken>` on `restMcpHost` + `restartCursorHosted`).
- **Near-Frozen Protocol, Gates, Tools & Native/Baseline Summary**
  - Services (`82`), unary RPCs (`2,811`), total methods (`2,951`), messages (`desktop` `8,758` / `glass` `9,018`), enums (`766`/`96`), gates (`1,126`, zero flips), dynamic configs (`298`, zero fallback changes), `ToolCall` (`74`), Electron `43.8.9` / Chromium `150.0.7871.250`, window hardening, `x-cursor-checksum` (`Huf → Vuf`), `x-cursor-*` headers (`28`), API hosts, and DPoP/DBSC (`30`/`2`) are all unchanged. Sole proto addition: `aiserver.v1.BackgroundComposer + no:91 windows_workspace_root_path` (`cloudWindowsRoot`). Native updates: `file_service.linux-x64-gnu.node` (`+36,864` B, shallow merge-base temp git dir, `--submodule=diff`, `bare_cleanup.rs`) and `crepectl` (`+1,984` B, `u32` index metadata bounds checks); `12,659 → 12,659` archive files (zero added/deleted).

---

## Earlier Cataloged Release: 3.32.24 (2026-12-01)

See [cursor/2026-12-01_3.32.24.md](cursor/2026-12-01_3.32.24.md) for full details. _(Official CDN `Last-Modified`: Win user `2026-11-30 19:48:13` GMT / `2026-12-01 03:48:13` UTC+8, Win system & macOS `19:48:12` GMT / `03:48:12` UTC+8, Linux `19:52:10` GMT / `03:52:10` UTC+8; unified commit `35373c21b6adbc9abeeaff77fdc78e2c008ba8a2`; no official release notes published. Compares **`3.32.10 → 3.32.24`**. Full code-level static diff on Linux `x86_64` AppImage; Win/Mac package identity only; iOS out of scope.)_

- **Grok Build Brand Transition, Dual-Track CLI & Mac Distribution Signal**
  - `/usr/share/applications/cursor.desktop` updates `Name=Cursor → Name=Grok Build` (retaining `Exec`/`Icon`/`StartupWMClass`/`cursor-url-handler.desktop`); `product.json` flips `displayBrand` and `cliCommandName` to `grok-build` while keeping `applicationName: "cursor"` and `nameShort: "Cursor"`; adds byte-identical `usr/share/cursor/bin/grok-build` (`6,117` B) + 3 bash/zsh completion scripts, expands `shellCommandMigration` (`+repaired`/`+repairNeedsPrivileges` + Repair NLS prompt), renames the official macOS CDN download to `GrokBuild-darwin-universal.dmg`, and relocates gated Grok Build unboxing assets (`−14` legacy PNGs → `+7` assets under `grokBuildUnboxing/media/`, sidebar replay key, four cards noting *"OpenAI models are back alongside Grok, Claude, and more"*, optional in-app ads path via `glass_grok_build_unboxing_via_in_app_ads` + `glass_grok_build_unboxing_config` fallback `launch_at: 2026-11-30T00:00:00Z`—all default `false`).
- **Frozen Protocol Counts with 6 Optional Field Extensions & `+4` Dormant Gates (`1,122 → 1,126`)**
  - Services (`82`), unary RPCs (`2,811`), total methods (`2,951`), messages (`desktop` `8,758` / `glass` `9,018`; `aiserver.v1` `6,421`, `agent.v1` `1,141`), and enums (`766`/`96`) are unchanged. Field additions: `AgentHostTurnOptions.host_fires_turn_hooks`, `SendAgentHostActionRequest.base_history_known_turns`, `glass`-only `AgentHostSessionMigrationSourceBegin.{yield_to_turns,lacks_blobs}`, and `HasSeenAdRequest`/`MarkAdAsSeenRequest.for_auth_id`. Gates add `grok_rebrand_helper_sites_enabled` (zero bundle call sites), `glass_grok_build_unboxing_via_in_app_ads`, `cursor_vscode_db_import_remote` (paired with `out/main.js` `[AgentHostImport]` remote accounting), and `agent_host_import_lacking_pieces` (paired with `agentHostImportGate.js` + daemon `lacking-pieces.js`), all default `false` with zero flips; `out/nls.keys.json` adds `+33 / −0` keys (`13,810 → 13,843`), led by `30` extension-signature-block explanation/action strings.
- **Bundle Deltas, Daemon Modules & Frozen Runtime / Tool / Security Surfaces**
  - Electron `43.8.9` / Chromium `150.0.7871.250` / VS Code `1.147.0` unchanged; `workbench.desktop.main.js` `+98,746` B, `workbench.glass.main.js` `+69,776` B, `out/main.js` `+10,900` B, `daemon.cjs` `+22,213` B (new `turn-hooks.js`, `async-event-fanout.js`, `subagent-learned-root.js`, `lacking-pieces.js`, `durable-session-store.js`, `session-catalog-index.js`, etc.), `molten` `engine.cjs` `+47,716` B / `host.cjs` `+6,049` B; `cursor-mcp`, `anysphere-ui-automations`, and `xai-commerce-prepaid` remain functionally byte-identical (`mcpProcessMain.js` `+25` B repacked); `ToolCall`, Remote Control (`17` RPCs), `x-cursor-checksum` (`raf → Huf`), `x-` headers (`14`), window hardening, API hosts (`21`), and DPoP/DBSC (`45`/`2`) all unchanged.

---

## Earlier Cataloged Release: 3.32.10 (2026-11-26)

See [cursor/2026-11-26_3.32.10.md](cursor/2026-11-26_3.32.10.md) for full details. _(Official CDN `Last-Modified`: Win/macOS `2026-11-26 06:23:54` GMT / `14:23:54` UTC+8, Linux `06:28:03` GMT / `14:28:03` UTC+8; unified commit `0d3b96e46ce65af82ed74bc6f14883b33e1a0597`; no official release notes published. Strictly compares **`3.32.4 → 3.32.10`**; `3.30.14` is **not** the baseline. Full code-level static diff on Linux `x86_64` AppImage; Win/Mac package identity only.)_

- **Near-Frozen Connect-RPC Surface with Cloud Voice-Call Field Extensions (Zero New RPCs)**
  - Services (`82`), unary RPCs (`2,811`), total methods (`2,951`), protobuf messages (`6,421`), `aiserver.v1`/`agent.v1` enums (`714`/`95`), and dynamic configs (`297`) are completely unchanged. Sole protocol delta is optional/repeated field extensions on 3 voice messages: `ExecuteCloudAgentVoiceToolRequest` (`+no:5 prefer_steer`, `+no:6 idempotency_key`), `ExecuteCloudAgentVoiceToolResponse` (`+no:2 message_id`, `+no:3 handover`, `+no:4 parked`), and `RealtimeVoiceSessionPlan` (`+no:15 situation_brief`, `+no:16 situation_open_ask`, `+no:17 recent_conversation`, `+no:18 keyterms`).
- **Three Dormant Default-`false` Feature Gates (`1,119 → 1,122`) & `+10` Agents Window Switcher NLS**
  - Added `composer_stored_chat_guard` (new workbench module `storedChatGuard.js` with `renderer.composer.stored_chat_guard.{conflict,daemon_behind}` telemetry and `"Chat has newer messages elsewhere"` / `"Continue from the last saved message"` copy), `cursor_vscode_db_import` (workbench gate registration paired with daemon `storage/session/import-lineage.js` + `POST_IMPORT_CHECKPOINT_KEY` and `storage/manifest/legacy-migration-provenance.js`, embedded modules `2,496 → 2,498`), and `desktop_windows_unattended_update` (synced to application storage and wired in `out/main.js`). `out/nls.messages.json` (`11,998 → 12,008`) adds exclusively `10` Beta/Built-in Agents Window restart-switch strings.
- **Converging Bundle Deltas & Unchanged Runtime / Tool / Security Surfaces**
  - Electron `43.8.9` / Chromium `150.0.7871.250` / VS Code `1.147.0` unchanged; four secondary bundles (`mcpProcessMain.js`, `cursor-mcp/dist/main.js`, `workbench.anysphere-ui-automations.js`, `workbench.xai-commerce-prepaid.js`) are functionally byte-identical (trailing 37-byte sourcemap commit string only); `workbench.desktop.main.js` `+52,505` B, `workbench.glass.main.js` `+55,277` B, `out/main.js` `+12,042` B (`827 → 827` module refs), `daemon.cjs` `+35,136` B, `molten` `engine.cjs` `+23,260` B / `host.cjs` `+3,114` B; `ToolCall` (`77`), Remote Control (`17` RPCs, `pairing_proof`), `x-cursor-checksum`, headers (`30`), window hardening, and default-`false` DPoP/DBSC gates all unchanged.

---

## Earlier Cataloged Release: 3.30.14 (2026-11-14)

See [cursor/2026-11-14_3.30.14.md](cursor/2026-11-14_3.30.14.md) for full details. _(CDN release time: `2026-11-14 04:27` UTC+8 / `2026-11-13 20:27:26` GMT; unified commit `5f54c817…`; not yet listed on the official Cursor changelog.)_

- **Default-Off "Deploy App" Live Web Publishing (`+1` Unary RPC; `+2` Gates; `+5` Dynamic Configs)**
  - Added `AppPublishService.getAppsEligibility` (`2,555 → 2,556` unary RPCs; `GetAppsEligibilityRequest/Response`, messages `5,923 → 5,925`), default-`false` gates `cloud_agent_apps` and `glass_deploy_with_cursor_pill`, `glass_apps_growth_config` (`deployIntentKeywords` + cloud repo root `publish-app` prompt), `molten` `apps-publish-CtW5oKQc.js` client store/decision state machine (`submitting`/`published`/`refused`) + `dev-server-open.ts`/`preview-card.tsx`/`forwarded-port.ts`, and `+21` desktop NLS strings (moving project files to the cloud excluding dependencies, build output, and `.env` files).
- **Daemon Repo Path Glob Governance, Caller-Window Identity & `SideChatInfo` Subagent Field**
  - Added `../local-exec/dist/services/team-repo-rules.js` in `daemon.cjs` (`+4.2 KB`), extending `getTeamRepos()` allowlist/blocklist enforcement from whole-repo URLs to fail-closed `{url, patterns[]}` glob matching (`picomatch` `{dot: true}` with `2,048`-entry LRU, `url === "*"`, `org-*` URL globs, `inCursorDataDir` exemption) and `src/identity/caller-window.ts` (`x-cursor-client-layout` / `x-cursor-glass-renderer`, `isGlassRoot`), plus `SideChatInfo.subagent_type` (`no:3`) and MCP placement error mapping (`needs_auth`/`not_reachable`/`tool_not_found`).
- **Main-Process `grokConfigFiles.js`, Electron `43.8.9` Refresh & Frozen Tool/Remote/Security Surfaces**
  - Added cross-platform `grokConfigFiles.js` in `out/main.js` reading `GROK_HOME` / `~/.grok/{managed_config,config,requirements}.toml`, validating `trace_upload_credentials_file` (absolute path, `≤64 KB`), and submitting Grok feedback; upgraded Electron `43.8.4 → 43.8.9` across `mac`, `win`, and `ubuntu` (recompiling `@parcel/watcher` & `tree-sitter`), while `agent.v1.ToolCall`, `mcpProcessMain.js`, `cursor-mcp`, Remote Control (`17` + `59` RPCs, `pairing_proof`), `x-cursor-checksum`, and window hardening remain unchanged.

---

## Earlier Cataloged Release: 3.30.8 (2026-11-12)

See [cursor/2026-11-12_3.30.8.md](cursor/2026-11-12_3.30.8.md) for full details. _(Package release times: Win/macOS `2026-11-12 06:23` UTC+8, Linux `2026-11-12 10:26` UTC+8; unified commit `4a44c846…`; not yet listed on the official Cursor changelog.)_

- **Protocol & Admin Governance (`+111` Unary RPCs; `+200` Messages)**
  - Expanded `DashboardService` (`+56/-3` RPCs: Step-Up secondary auth, third-party OAuth app management, `staff*` API key inventory, team/org session revocation, Grok credit packs, Sand spend/egress) and `GrokBotService` (`+48/-1` RPCs: calendar streaming, cart checkout, try-on, SMS binding, paired with default-off `glass_grok_build_unboxing` *"Cursor is now Grok Build"* UI); added QUIC probe `https://cursor-cdn.com/cdn-cgi/trace` and `voiceCallReachability.js` (`https://api.x.ai/v1/realtime`).
- **Agent Tools & MCP Policy Enforcement**
  - Added `manage_access_tool_call` (`no:95`) and server-dispatched `execute_tool_call` (`no:1000`, `ExecuteResult{success|error|rejected}`) to `agent.v1.ToolCall` (`72 → 74`); enforced admin MCP policies via `McpError.policy_blocked_reason` + `mcpSurfaceAccess.js` + `mcpRepoScope.js`; hardened `mcpProcessMain.js` (`429`/`503` OAuth discovery backoff, `NODE_DISABLE_COMPILE_CACHE=1`, warm PowerShell pool), added `McpSuccess.mcp_app_document` and `mcp_event` automation triggers, and added `kalshi` in `cursor-mcp` while lifting legacy Outlook/OneDrive/Teams blocks.
- **Remote Control `pairing_proof`, `molten` Workers & Main-Process Security**
  - Added ECDSA P-256 `pairing_proof` on `TrustControllerRequest` / `PendingControllerApproval` and `+10` `AgentHostService` RPCs (`RestoreFileCheckpoints`, `ListMcpServers`, `UpdateMcpServer`, session archive/pin/unread, `WatchDaemonReports`); added `molten` `ai-tracking-worker.cjs` (`~/.cursor/ai-tracking/ai-code-tracking.db`), `airlockEngine.js` (Docker/Podman) + `admitOrbitAirlockLocalTurn`, strict `O_NOFOLLOW`/`0600`/immediate-`unlink` daemon `--environment-file` loading, and `6` idle-relaunch updater modules among `+27` new main-process modules.

---

## Recent Architectural Baseline: 3.28.7 (2026-11-03)

See [cursor/2026-11-03_3.28.7.md](cursor/2026-11-03_3.28.7.md) for full details.

### Overview

Cursor Desktop `3.28.7` (commit `25b52e7`, built on VS Code `1.128.0`) ships a dual-workbench Electron architecture (`out/vs/workbench/workbench.desktop.main.js` for the classic IDE and `out/vs/workbench/workbench.glass.main.js` for the standalone **Agents / Glass** window), a cloud-hosted agent loop dispatching **70+ typed `agent.v1.ToolCall` client tools**, an outbound HTTP/2 Connect bidirectional relay (`aiserver.v1.RemoteAgentHostPresenceService`) secured by ECDSA P-256 DPoP proofs and 6-character pairing signatures for **Remote Control ("Steer from Phone")**, and the isolated Electron `utilityProcess` MCP host introduced in the `3.24.x` series (see [cursor/2026-10-09_3.24.12.md](cursor/2026-10-09_3.24.12.md)).

### Outbound Remote Control Tunnel & Cryptographic Pairing

- **Cloud-Loop / Local-Tool Architecture**:
  - When Remote Control (`Settings > Agents`) is enabled (desktop `>= 3.9.8`), the agent reasoning loop runs in Cursor's cloud (`*.api5.cursor.sh` / `api2.cursor.sh`) while all workspace tool executions stay on the user's machine—requiring zero inbound ports or P2P NAT traversal, with optional OS sleep prevention (`Keep this computer awake`) and bidirectional `Move to Cloud` session migration.
- **`aiserver.v1.RemoteAgentHostPresenceService` (17 Connect-RPC Methods)**:
  - Opens a persistent outbound HTTP/2 Connect bidirectional stream via `ConnectTarget` to `https://api2.cursor.sh`, multiplexing reverse tool/git/file RPCs back to the local workbench alongside registration, heartbeat, lease, pairing, and wake/presence management RPCs.
- **ECDSA P-256 Host Keys, DPoP Proof Headers & Pairing Challenge**:
  - Generates a persistent per-machine ECDSA P-256 keypair stored via Electron `safeStorage` (`cursor-safe-storage:v1:`) and signs short-lived DPoP-style JWT proofs sent in `x-cursor-agent-host-proof` on tunnel and presence requests.
  - Controller pairing displays a 6-character alphanumeric verification code and performs cryptographic challenge-signature binding between the mobile controller session and the registered computer public key.

### Authentication, Network Topology & Mobile Session Contracts

- **Multi-Origin API Topology (`aiserver.v1.*` & `origin.v1.*`)**:
  - Routes general Connect-RPC traffic to `api2.cursor.sh`, Cursor Tab completions/metrics to `api3.cursor.sh` & regional `api4.cursor.sh`, privacy-partitioned agent streams to `agent*.api5.cursor.sh`, codebase indexing/telemetry to `repo42.cursor.sh` (`repo42AuthToken`), Cloud Agents / SCM / hosted MCP to `api.origin.cursor.com` (`cursor-origin` -> `https://api.origin.cursor.com/mcp`), and OAuth/AuthKit login flows to `prod.authentication.cursor.sh` & `authenticator.cursor.sh`.
- **Desktop Login Polling & Request Headers**:
  - Desktop sign-in opens `/loginDeepControl?challenge=<sha256_b64url>&uuid=<uuid>` (with `&surface=glass` from the Agents window) and polls `/auth/poll?uuid=...&verifier=...` every 500 ms (with `cursor://cursorAuth` deep-link fallback), storing JWT `cursorAuth/accessToken` and `cursorAuth/refreshToken` in `safeStorage`.
  - Attaches `x-cursor-checksum` (chained-XOR obfuscated timestamp + `telemetry.machineId` + SHA-256 of NIC MAC), `x-cursor-client-version`, `x-cursor-client-commit`, `x-cursor-client-layout`, `x-cursor-glass-renderer`, `x-ghost-mode`, and `x-cursor-mdm-signin-policy`.
- **Mobile Session & iOS Live Activity Protobuf Surface**:
  - Shares `aiserver.v1.AuthService` mobile session RPC contracts (`CreateMobileSession`, `UpgradeMobileSession`, `RefreshMobileSession`, `RevokeMobileSessionFamily`, `ConvertMobileSessionToRefreshPair`) plus `SyncLiveActivity` and `/api/auth/registerPushNotificationToken` (`PushPlatform` covering APNs and `WEB`) powering iOS `co.anysphere.cursor` (`iOS 26.0+`, up to 8 concurrent Lock Screen / Dynamic Island Live Activities).

### Three-Generation Built-in Agent Tool Surface (70+ Tools)

- **Unified `agent.v1.ToolCall` Oneof & Legacy `ClientSideToolV2` Bridge**:
  - Supports three coexisting protobuf tool generations (`aiserver.v1.ClientSideToolV2`, transitional `CallMcpToolParams`, and current `agent.v1.ToolCall` with 70+ typed `oneof` variants):
  - **Filesystem, Search & Diagnostics**: `read_file_v2`, `edit_file_v2` / `apply_patch`, `delete_file`, `list_dir_v2`, `file_search`, `ripgrep_raw_search`, `glob_file_search`, `semantic_search_full`, `read_lints`, and notebook cell edit tools.
  - **Terminal & Sandboxed Execution**: `run_terminal_command_v2` / background shell management backed by `@anysphere/sandbox-helper` (and Linux `cursor-sandbox-apparmor` profile).
  - **Subagents, Swarms, Canvas & Code Review**: Parallel subagent/swarm spawning, tracked background tasks, `write_canvas` interactive artifacts, Pull Request **Code Tour** generation, `fetch_rules`, `web_search` / `fetch_url`, `computer_use`, and `mcp_tool_call` / `get_mcp_tools`.
  - **Context Accounting**: Tracks hierarchical prompt token budgets via `PromptContextUsageTree`.

---

## Recent Architectural Baseline: 3.24.12 (2026-10-09)

See [cursor/2026-10-09_3.24.12.md](cursor/2026-10-09_3.24.12.md) for full details.

### Overview

Cursor Desktop `3.24.12` establishes Cursor 3.x's multi-process Model Context Protocol (MCP) architecture: external MCP transports execute inside a dedicated Electron `utilityProcess` (`out/vs/code/electron-utility/mcpProcess/mcpProcessMain.js`) isolated from the renderer workbench and fortified by `@anysphere/sandbox-helper`, while two first-party automation suites (`cursor-ide-browser` and `cursor-computer-use`) run as in-process extension MCP providers bridged over `vscode.cursor.registerMcpProvider`.

### Dedicated `utilityProcess` MCP Host & Protocol Negotiation

- **Process Isolation & Sandboxed `stdio` Spawning**:
  - Launches `mcpProcessMain.js` as a shared Electron `utilityProcess` communicating with workbench windows over IPC (`mcpprocess` output channel).
  - Supports three `@modelcontextprotocol/sdk@1.25.1` client transports: `StdioClientTransport` (wrapped with `@anysphere/sandbox-helper` for filesystem/network sandboxing when server policy requires), `StreamableHTTPClientTransport` (with automatic deprecated-SSE fallback and 404 session tombstoning), and `SSEClientTransport`.
- **Handshake, Capabilities & MCP Apps UI Extension**:
  - Sends `initialize` with `protocolVersion: "2025-11-25"`, `clientInfo: { name: "cursor-vscode", version: "1.0.0" }` (HTTP `User-Agent: Cursor/<version> (<platform> <arch>)`), and capabilities `{ elicitation: { form: {} }, roots: { listChanged: false }, extensions: { "io.modelcontextprotocol/ui": { mimeTypes: ["text/html;profile=mcp-app"] } } }` (`sampling/createMessage` is intentionally unimplemented and returns `-32601`).
  - Automatically paginates `tools/list` (`nextCursor`), resets per-call idle timeouts on progress notifications (`_meta.progressToken`), and spills oversized text tool outputs to disk (`Output has been written to: <path> (<bytes> bytes, <lines> lines)`).

### `mcp.json` Configuration Schema, OAuth & Security Governance

- **Multi-Scope Discovery & Strict Schema (`vscode://schemas/mcp`)**:
  - Merges 6 server tiers (`default` -> `~/.cursor/mcp.json` chmod `0600` -> `<workspaceFolder>/.cursor/mcp.json` -> extensions -> plugins -> `mcp-provider://<id>`), plus untrusted-by-default auto-discovery (`chat.mcp.discovery.enabled`) from `<folder>/.vscode/mcp.json`, `claude_desktop_config.json`, and `~/.codeium/windsurf/mcp_config.json`.
  - Runtime JSONC parser tolerates `//` / `/* */` comments and trailing commas; supports two-stage variable expansion (`${ENV:-default}` + VS Code `${workspaceFolder}`, `${userHome}`, `${command:...}`, etc.).
  - `stdio` entries accept `{command, args?, env?, envFile?, enabledTools?}`; remote entries accept `{url, headers?, auth?: {CLIENT_ID, CLIENT_SECRET?, scopes?}, placement?: "server" | "client", enabledTools?}`.
- **OAuth 2.1 Discovery & Hosted REST-MCP**:
  - Resolves `.well-known/oauth-protected-resource` metadata (including `cursor_client_id`, `cursor_loopback_ipv4`, `cursor_backend_only_token_exchange`), static provider profiles (Google Workspace, Slack, Shopify, HubSpot, X), and loopback/deep-link callbacks (`cursor://anysphere.cursor-mcp/oauth/return`, `localhost:8787/18787/28787/31787`), while automatically injecting `x-cursor-auth: Bearer <token>` on `https://api.cursor.com/rest-mcp/<provider>/mcp` and built-in `cursor-origin` (`https://api.origin.cursor.com/mcp`).
- **Config-Hash Project Approvals & Allowlists**:
  - Hashes `{command, args, env, envFile, url, headers, auth}` into a 16-hex digest (`<identifier>:<hash16>` in `approvedProjectMcpServers`), immediately disabling project servers if `.cursor/mcp.json` is modified until re-approved.
  - Evaluates `ComposerDecisionsService.handleMcpOperation` against `composerState.mcpAllowedTools` (`serverId:toolName` with `*` wildcards), `permissions.json` (`MCP:<toolName>`, auto-translating imported `mcp__server__tool` rules), `cursor/requiresConfirmation` annotations, and enterprise `allowedMcpConfiguration`.
  - Exposes MCP tools to `agent.v1.AgentRunRequest` as `McpToolDefinition` named `${serverIdentifier}-${toolName}` (alongside `ClientSideToolV2` ops `MCP=19`, `LIST_MCP_RESOURCES=44`, `READ_MCP_RESOURCE=45`, `CALL_MCP_TOOL=49`, `MCP_AUTH=60`, `GET_MCP_TOOLS=63`).

### Built-in First-Party Extension MCP Providers

- **`cursor-ide-browser` (16 `browser_*` Tools + CDP)**:
  - Registered in-process via `mcp-provider://cursor-ide-browser`, exposing 16 Playwright/CDP-backed tools for embedded/connected browser tabs: navigation (`browser_navigate`, `browser_navigate_back`, `browser_reload`), observation (`browser_snapshot`, `browser_take_screenshot`, `browser_console_messages`, `browser_network_requests`), interaction (`browser_click`, `browser_type`, `browser_hover`, `browser_drag`, `browser_select_option`, `browser_press_key`, `browser_wait_for`, `browser_resize`), and tab management (`browser_tabs`).
- **`cursor-computer-use` (17 `computer_*` Tools on macOS & Windows)**:
  - Registered in-process via `mcp-provider://cursor-computer-use`, providing 17 desktop GUI automation tools covering display/window capture, cursor movement, single/double/right/middle clicks, drag, scroll, text entry, key combos, cursor position queries, and wait synchronization.
