# Antigravity Latest Changes

English | [简体中文](../zh-CN/full/antigravity.md) · [Highlight](../antigravity.md) | **Full Detail**

> See [antigravity/README.md](antigravity/README.md) for the five-platform technical index (`mac`, `win`, `ubuntu`, `ios`, `android`) covering both Antigravity desktop tracks: **Antigravity Desktop (`antigravity-hub`, `2.40.1`)** and **Antigravity IDE (`2.10.0`)**.

## Antigravity Desktop (Hub) 2.40.1 (2026-12-14)

See [antigravity/2026-12-14_2.40.1.md](antigravity/2026-12-14_2.40.1.md) for full details.

- **Fourth Version-Only Electron Shell (`1,197` Files, `package.json` Version Line Only) & macOS Same-Build Re-Signing**
  - `app.asar` (`7,635,095` B [`±0` B], SHA-256 `2b9919d7… → 83737eca…`, byte-identical across all six targets, extracted `21,772,668` B [`±0`]; Electron `44.9.1`, `app-update.yml`, `node_modules/`, and `chrome-devtools-mcp` `1.12.0` unchanged) differs solely in `package.json` `"version": "2.40.0" → "2.40.1"`, freezing all `2.40.0` shell surfaces byte-for-byte. Offline Mach-O verification across all eight non-LS macOS native binaries confirms identical `LC_UUID` and `__TEXT` section hashes (bundle-time re-signing only; Helper `Info.plist` updates `CFBundleVersion` only); Windows offline PE audit maintains `10/10` signed inner application PEs on `windows-x64` (`8` Google LLC/DigiCert rotated per release + `2` byte-identical Microsoft redistributables) and `3/3` core executables on `windows-arm64` (no `agy-desktop-helper.exe`).
- **Same-Branch Go `language_server` Write-Path Patch (`2.40.1-4785096906113024`, `cl/1044234510`, Unrebased Baseline `1040617935`, `+16,464` B `darwin-arm`) & Frozen Registries**
  - Verified at `cl/1044234510` across all six targets for a 5th consecutive release (`darwin-arm` `208,921,104` B `+16,464` B, `darwin-x64` `219,418,960` B `+8,320` B, `linux-x64` `250,876,928` B `+12,288` B, `linux-arm` `235,557,888` B `+65,536` B, `windows-x64` `230,508,696` B `+12,800` B, `windows-arm64` `215,897,240` B `+12,288` B; `Built on Dec 14 2026 10:54:07` PST / epoch `1797274447`): full `google3/` symbol-path diff (`+8 / −1`, `208,528 → 208,535`) converges exclusively on three write paths matching both halves of official `v2.40.1` (*"active sessions and long-running background commands"*): **`taskLogWriter`** (`flush`/`hasOutput`/`trimPendingErrorBuffer` + `splitCompleteUTF8Bytes`), **`dbtrajectory`** (`buildStepOnConflict` + `stepIndexKey` + SQL `LENGTH(steps.%s) IS NOT LENGTH(excluded.%s)` + `saveStepToDB`/`TruncateSteps` deferwraps, removing `Close.deferwrap1`), and **`BattleModeFS.AppendFile`**.
  - **Zero unannounced feature drift & coverage notes**: Connect-RPCs (`397 = 397`), Mendel-prefixed flags (`135 = 135`), quoted kebab keys (`601 = 601`), CUA enum (`26 = 26`), `*ToolConfig` (`67 = 67`, message-style `55` frozen for a 9th release), `*.proto` files (`731 = 731`), and all `15` tracked themes (`±0`) stay frozen; six-target GCS `Last-Modified` (`2026-12-15 04:23:58–04:24:27 UTC+8`) matches download-page release times to the second; lazy-loaded `Fixes (2)` descriptions were not retrievable statically, and `2.41.0` in the releases feed (no changelog entry yet) was left out of scope.

---

## Prior Hub Release: 2.40.0 (2026-12-11)

See [antigravity/2026-12-11_2.40.0.md](antigravity/2026-12-11_2.40.0.md) for full details.

- **Local Transport Migration, Per-Session Certificate Trust, Browser `WebContentsView` & 5th Computer Use Expansion (`1,194 → 1,197` Files; `+3` New / `53` Modified)**
  - `app.asar` (`7,635,095` B [`+297,204` B], SHA-256 `5648860b… → 2b9919d7…`, byte-identical across all six targets, extracted `21,772,668` B [`+296,424` B]; `chrome-devtools-mcp` `1.12.0` unchanged) migrates Hub `WINDOW_ORIGIN` and `mendelFlagSync.js` to plaintext `http://127.0.0.1` (`--http_server_port`, dual `HTTP_PORT_PATTERN`/`HTTPS_PORT_PATTERN` while main-process `ActuatorService` stays temporarily on TLS via new `dist/actuator/rendererProxy.js` [`403` lines]) and replaces `setupLocalCertTrust` with `dist/certTrust.js` (`94` lines, per-session `setPersistentCertificateVerifyProc` + `reapplyAllCertificateVerifyProcs` on `main.js` `child-process-gone` `NetworkService` restarts — corroborating official fix #24); completes `<webview>` → `WebContentsView` browser migration (`isAllowedWebviewContents` rejects `webview`, `ipcHandlers.js` `assertMainFrameSender`/`resolveMainFrameOwnedGuest`) with in-app `antigravity://` deep-link routing & host-window focus (fix #23), and adds automatic remote SSH server upgrades in `remoteManager.js` (`isNewerRelease` → single `replace`, `SERVER_TOO_OLD` for attach-only — improvement #9) while removing `sshConnection.remoteActivity()`.
  - Unannounced 5th CUA expansion adds `resolve_apps` (`app_precheck`, `ComputerResolvedApp`/`ComputerRunningAppCandidate`), `OPEN_FILE` (rejecting Finder), `MENU` (`ax_menu`), `middle_click`/`triple_click`/`hold_ms` (`0..5000` ms) with hover-occlusion retry, `0` ms `fg_restore`, restart-free Insiders live `syncComputerUseRegistration()`, session-scoped in-memory `dist/desktopHost/finalScreenshots.js` (`683` lines + `openFinishedApp`), helper pre-warming, H.264 SPS level / multi-viewer capability negotiation (`rtcSender.js`/`previewManager.js`), `HARD_DENIED_SYSTEM_UTILITY_BUNDLE_IDS`, macOS `agy-desktop-helper` `+59.0%` (`5,846,784` B) & `agy-desktop-rtc` `+39.9%` (`14,871,104` B), and **ships `agy-desktop-helper.exe` (`657,560` B, signed) inside `windows-x64` `resources/bin/` for the first time** (`2.38.0`/`2.39.0` re-verified absent; `windows-arm64` absent).
- **Rebased Go `language_server` (`2.40.0-5902526466359296`, `cl/1042482837`, Baseline `1040617935`, `+4.50` MB) — Background Memory Consolidator & Six-Target Parity**
  - Rebased `language_server` (`darwin-arm` `208,904,640` B `+4,503,728` B, `darwin-x64` `219,410,640` B, `linux-x64` `250,864,640` B, `linux-arm` `235,492,352` B, `windows-x64` `230,495,896` B, `windows-arm64` `215,884,952` B; `strings` `+40,197 / −38,954`) verified at `cl/1042482837` across all six targets for a 4th consecutive release: expands Connect-RPCs **`379 → 397` (`+18 / −0` by unique `_Handler` markers)**: `5` `NativeMemory` RPCs (`List`/`Get`/`Put`/`Delete`/`Clear`), `9` remote-agent management/presence/invitation/membership/avatar/quota RPCs, `2` remote-plugin token/session RPCs (`GetRemotePluginAccessToken`, `ValidateRemotePluginSession`), `SetProjectArchived`, and `PingPromptCache`.
  - Lands an unannounced **autonomous background memory consolidator** (`memory` `+781`, `NativeMemory` `19 → 269`: `MEMORY.md`/`preferences.md`/`topics/<slug>.md`, `memory_{read,write,search,delete}`, `finish_consolidation`, `>40%/45%` anti-wipeout guard, `knowledge/archive/`), `AdminControls` (`+257`, remote preset ceiling + MDM consumer-login eviction), `BlockedSkills`, Claude prefix-first prompt cache (`claude-cache-prefix-first`), Swarm AI-credit quota controls, CUA enum `22 → 26`, and `+5 / −1` Mendel-prefixed flags (`131 → 135`: naming `enable-feedback-slash-command`/`enable-move-conversation-to-project`, absorbing `enable-agy-hub-cua-fg-screen-indicator`, adding `enable-agent-plugins-spec-1-1`/`enable-image-gen-delight`, retiring `enable-inline-personal-whisper`). Message-style `*ToolConfig` (`55 = 55`, 8th release) and models stay frozen; Windows PE offline audit confirms `10/10` signed on `x64` and `3/3` core executables on `arm64`; six-target GCS `Last-Modified` (`2026-12-12 08:07:33–08:08:06 UTC+8`) matches download-page times to the second.

---

## Prior Hub Release: 2.39.0 (2026-12-08)

See [antigravity/2026-12-08_2.39.0.md](antigravity/2026-12-08_2.39.0.md) for full details.

- **Fourth Consecutive Computer Use Shell Expansion (`1,192 → 1,194` Files; `+2` New / `33` Modified) + `Save Image`, Windows `icon.ico` & Unified Login Scope**
  - `app.asar` (`7,337,891` B [`+99,992` B], SHA-256 `2c503f76… → 5648860b…`, byte-identical across all six targets, extracted `21,476,244` B [`+283,759` B]; `chrome-devtools-mcp` `1.12.0` unchanged) adds `dist/computer/fgStage.js` (`264` lines: Foreground Side-by-Side Stage mode `38/62` split + `windowState.js` transient bounds protection), `fg-screen-indicator`, default-on `bg-passthrough` (kill-switch letting user input pass through background-locked windows), `bg-permissive`, promotion of `enable-agy-hub-cua-{tray,bg-input,ax-diff}` to Insiders default-on via `gate.js` + `mendelFlagSync.js` `parseMendelKillSwitchFlag`, `ax_type` (`MAX_AX_TYPE_RUNES = 1500`) + hybrid targeting (`ref` XOR `app`) + `drag` waypoints (`32`, new `ComputerPoint` proto) + screenshot-free `pureRefDrag`, Safari/Orion Web App hard-deny (`appTiers.js`), and macOS `agy-desktop-helper` `+53.2%` (`2,399,664 → 3,676,544` B).
  - Corroborates official **`Save Image`** (`webviewBrowser.js` URL allowlist/`strict-origin` Referer/`data:image/` `≤20` MB/`30` s attribution + `webviewDownloadRouting.js` `11` MIME extensions + `webview:download-image` IPC) and **Windows multi-DPI icon & tray fix** (new `icon.ico` in `app.asar` + unpacked, `getAppIconPath()` in `tray.js` & `ideInstall/wizard.js`, `destroyTray`/`syncTray`/`lastAgentCount`); also adds `app:relaunch` (`restartServerForWindow`) and unannounced Unified Google Login scope `https://www.googleapis.com/auth/flexible-api` (`scopeSets.some(...)`).
- **Rebased Go `language_server` (`2.39.0-6460267027103744`, `cl/1038497264`, Baseline `1037708544`, `+2.89` MB) & Six-Target Parity (`9/9` Win PE Signing)**
  - Rebased `language_server` (`darwin-arm` `204,400,912` B `+2,890,496` B, `darwin-x64` `213,268,128` B, `linux-x64` `245,199,848` B, `linux-arm` `230,577,128` B, `windows-x64` `223,221,400` B, `windows-arm64` `211,249,304` B; `strings` `+24,600 / −14,465`) verified at `cl/1038497264` across all six targets for a 3rd consecutive release: adds `+1` net Connect-RPC (`379 → 380`: `SetDefaultRemotePlugin`, zero removals after base-name normalization of `11` adjacency pairs), `+19 / −0` true flag keys (`134 → 153`: `5` fork flags, `enable-sidebar-redesign`, `consolidate-permission-presets`, `4` remote desktop-tool flags, `3` unannounced flags, plus `5` shell CUA/window-control flags absorbed into LS registry; `allow-experimental-monitors` flips `: true` off), full fork implementation (worktree/`jj`/subagent safety), `gemini_api_key_*` telemetry + `commit_message` routing, `OTEL_*`/`ANTIGRAVITY_OTEL_*` export, `hooks.json` validation, `mcp_allowlist`, `RemoteControlCache` (`remotecontrol` `+485`), Swarm data plane (`+170`), `AGY_LLM_GATEWAY_EXTRA_MODELS`, and CUA `COMPUTER_ACTION_TYPE_AX_TYPE` (`21 → 22`).
  - **Unannounced removals, signing & timing**: removes `gemini-4-hydrogen-sonar` (`1 → 0`) and records first contractions in `policyguardian` (`−101`) and `monitor` (`−86`), while `*ToolConfig` (`65`, 7th release) and remaining models stay frozen; Windows inner PE Authenticode audit maintains `9/9` signed PEs on `x64`/`arm64` (offline parse only); six-target GCS `Last-Modified` (`2026-12-08 09:47:49–09:48:15 UTC+8`) matches download-page release times to the second.

---

## Antigravity IDE 2.10.0 (2026-12-04)

See [antigravity/2026-12-04_ide-2.10.0.md](antigravity/2026-12-04_ide-2.10.0.md) for full details.

- **`extensions/agy` `1.13.0` → `1.14.0` (`5` Files, `+798,711` B) & Five-Release Frozen Base (`2.10.0-5643617398816768`, Edgedl `Last-Modified` `2026-12-05 10:09 UTC+8`)**
  - Across `darwin-arm` (primary diff), `linux-x64`, and `windows-x64` (Code OSS `1.107.0` / `commit: e7125479` / `languageServerCL: 1036620296` / Electron `39.2.3`), 100% of code changes stay in `extensions/agy`: `vscode/extension.js` (`+771,538` B — largest single-file jump on the IDE track, `+128 / −6` identifier literals, bundling JSZip + zlib/pako), `bridge.js` (`+22,965` B), `ThirdPartyNotices.txt` (`+3,460` B, first substantive edit adding JSZip/zlib/pako licenses), `package.json` (`+308` B), and `loading_bridge.js` (`+440` B, pure minifier variable renaming); `dist/extension.js` returns to sourcemap-only, while `out/` (`27` files), `out/jetskiAgent/main.js` (`11,837,046` B, stripped `b674d91f…`, 5th consecutive release), `3` inline LS `FileDescriptorProto` blobs (`351` methods, 4th consecutive release), `agy/package.json.patch`, and `node_modules` JS remain frozen (macOS `15` native diffs = `__LINKEDIT` relink/resign with `__TEXT` unchanged; Windows `19` native binaries + `5` MSBuild files + `microsoft-authentication` = exec-ID `5643617398816768` rebuild across `23` matched files; Linux `node_modules` zero diff).
- **Download Logs Pipeline, Unannounced `serverArgs` Hardening, Diagnostics & `+13` Messages / `+9` Enums**
  - Registers `antigravity.downloadLogs` (`42 → 43` commands, Help submenu `2_help@1`) backed by JSZip archiving (`extension.log` + `ANTIGRAVITY_CLI_LOG_DIR` on-disk CLI logs + `GetConsoleLogs` iframe RPC webview console logs, `40+` redaction refs, `download_logs` telemetry), hardens `antigravity.serverArgs` with `"scope": "machine"` (User / Remote machine settings only, ignoring Workspace/Folder), and adds `feedback.provide` (24h per-version deduplication) plus `view_request`/`stalledView` webview telemetry.
  - Updates `13` of `31` embedded per-file iframe `FileDescriptorProto` blobs (`8` with type-set changes, same `31`-file set: `1,909 → 1,922` messages [`+13`], `369 → 378` enums [`+9`]): `GetConsoleLogsRequest/Response`, PolicyGuardian sensitivity/skill-scan/coverage enums, `CustomizationScope` / `ResolvedCustomSkill` / `ResolvedCustomSubagent`, `CliSettings` / `CliAgentMode`, `RunCommandToolConfig.{EnvEntry,SandboxProxy.Rpc}`, `CitationConfig`, `PluginThemeWallpaper(s)`, `X20DirectorySnapshot`, `ElicitationResultStep.Outcome` (retiring `SystemInputStep.ClearAt` & `ChatExperimentStatus`), `AudioTiming`, `VideoOptions.AdaptiveFrameSamplingOptions`, plus `jetbox_state_pb.DictationLanguagesConfig`.
- **Official `v2.10.0` Notes (`6` Improvements + `24` Fixes) Reconciliation**
  - Only **Download Logs for Support** is corroborated end-to-end in the package; **Subagent Launch Grouping**, **Provide Feedback Reliability**, and **Voice Dictation Endings** have static cues, **Editor Comment Delivery** has weak circumstantial telemetry evidence, and the remaining `4` improvements + `21` webview scrolling/rendering fixes reside in the remotely loaded webview/runtime outside the static IDE package.

---

## Prior Hub Release: 2.38.0 (2026-12-03)

See [antigravity/2026-12-03_2.38.0.md](antigravity/2026-12-03_2.38.0.md) for full details.

- **Major Electron Shell Feature Release (`1,169 → 1,192` Files; `+23` New / `41` Modified) — Chrome Cookie Import, Browser Controls & Computer Use Overhaul**
  - `app.asar` (`7,237,899` B [`+477,834` B], SHA-256 `7781b2aa… → 2c503f76…`, byte-identical across all six targets, extracted `21,192,485` B [`+471,834` B]; `chrome-devtools-mcp` `1.12.0` unchanged) adds an unannounced `10`-file **local Chrome cookie import stack** (`chromeCookie{Cdp,Decrypt,Importer,ImportIpc,Sqlite,Writer}.js`, `chromePaths.js`, `chromeProfileGate.js`, `siteSuffixes.js`, `webviewCookieSites.js`; Mendel flag `enable-browser-chrome-cookie-import`, fail-closed personal/signed-out Chrome Stable profile gate, live CDP + SQLite/decrypt with Windows `v20` requiring live CDP, `187` `google.*` ccTLD exclusion, CHIPS-preserving import) plus official `webviewCookieSites.js` (`persist:hub-browser-*` per-site cookie list/delete/clear) and `wcvBrowserRegistry.js` three-layer tab muting.
  - Adds `13` Computer Use files (`computer/{actuatorGrants,appConsent,appPolicyHooks,appPolicyStore,appTiers,computerTray,desktopTrayController,windowsComputerDriver}.js`, `computerActuator/{appAdmission,axDiff,parkedOps}.js`, `desktopHost/{agentCursor,appLock}.js`): unannounced **Windows CUA scaffolding** (`agy-desktop-helper.exe` C++ prototype, `enable-agy-hub-cua-windows`, `confinement = 0` returning `CONFINEMENT_OUTDATED`), menu-bar tray (`enable-agy-hub-cua-tray`), three-tier app admission + HMAC-SHA256 `safeStorage` policy store + single-use consent cards, dual-authorized `parkedOps`, AX snapshot diffing (`enable-agy-hub-cua-ax-diff`), and macOS `agy-desktop-helper` (`1,296,608 → 2,399,664` B, `+85%`) `AppLock`/`AgentCursor`; also corroborates official WSL proxy (`wsl.js` `+407` lines, `AGY_WSL_ENV_EXPORTS` + `resolveProxy`) and Edit/View menu (`menu.js` `resolvePageCommandTarget`) fixes.
- **Rebased Go `language_server` (`2.38.0-4725664708952064`, `cl/1035709027`, Baseline `1034952883`, `+4.24` MB) & Quantitative Windows PE Signing Audit**
  - Rebased `language_server` (`darwin-arm` `201,510,416` B `+4,240,992` B, `darwin-x64` `210,167,104` B, `linux-x64` `241,951,720` B `+4,808,968` B, `linux-arm` `227,562,472` B `+4,522,248` B, `windows-x64` `219,926,168` B, `windows-arm64` `208,195,224` B; `strings` `+34,222 / −16,104`) verified at `cl/1035709027` across all six targets: expands Connect-RPCs `371 → 379` (`+12 / −5`: `AgentRemoteSession` attachment/participant completion, `RemoteUserCredential` CRUD incl. `SetGeminiApiKey`/`GetGeminiApiKeyStatus`, `GetChatskiNotificationCount`, `PreviewAgentRemoteTopicRoute`, `StreamModelResponse`; removes `GetCascadeMemories`, `DeleteCascadeMemory`, `GetAllCustomAgentConfigs`, `SendAllQueuedMessages`, `SendStepsToBackground`), updates flags (`+6 / −1` true keys incl. `enable-holiday-frost`, `enable-settings-search`, `enable-command-assessor → disable-command-assessor`), expands CUA enums `19 → 21` (`AX_KEY`, `CLICK_REF`), and corroborates continuing automations, `GetOrganizationName` (`×3`), and `MDMPermissionPresetCeiling` while keeping models and `*ToolConfig` (`65`) unchanged.
  - **Windows inner PE signing (`2/9` → `9/9`) & timing discrepancy**: Offline Authenticode audit across both `windows-x64` and `windows-arm64` confirms all `9/9` inner PEs (`Antigravity.exe`, `language_server.exe`, bundled DLLs/tools) now carry Google LLC / DigiCert PKCS#7 signatures (up from `2/9` Microsoft redistributables in `2.37.0`; offline parse only, no chain validation). Six-target GCS `Last-Modified` (`2026-12-04 07:17 UTC+8`) trails the listed `2026-12-03 14:09 UTC+8` download-page time by ~17h, with embedded binary timestamps at `2026-12-04 06:14–06:51 UTC+8`.

---

## Prior Hub Release: 2.37.0 (2026-11-30)

See [antigravity/2026-11-30_2.37.0.md](antigravity/2026-11-30_2.37.0.md) for full details.

- **Electron Shell Ends Three-Release Version-Only Streak (`1,167 → 1,169` Files; MCP App View Stack + Mendel Window Controls)**
  - `app.asar` (`6,760,065` B, SHA-256 `d2bc25ea… → 7781b2aa…`, byte-identical across all six targets, extracted `20,720,651` B [`+29,995` B]) adds `dist/mcpAppViews.js` (`19,442` B) and `dist/mcpAppViewPreload.js` (`1,549` B) and modifies `10` shell files plus `package.json` (`chrome-devtools-mcp` `1.12.0` unchanged): registers custom scheme `agy-mcp-app://` (bound strictly to per-MCP-server `persist:agy-mcp-app-<sha256[:32]>` partitions, never `defaultSession`) with `<webview>` guest isolation so partners such as `figma.com` can allowlist `frame-ancestors agy-mcp-app:` without exposing `127.0.0.1`, direct origin-checked JSON-RPC bridge relay (`mcp-app:message` / `mcp-app-view:create`, main process out of payload path), attach/guest clamping (`16` MB cap, `60` s TTL, clipboard-write/fullscreen only, USB/HID/serial/Bluetooth denied), and opt-in auto-enablement excluding SSH windows.
  - Migrates `customWindowControls.js` from CLI/env/Insiders checks to server-synced Mendel flag `enable-custom-window-controls` (`utils.js` `readSyncedBooleanFlag`, default off, macOS always off) and rewrites `loadingOverlay.js` (`~3.5 → ~9` KB) with scriptless, token-validated `https://agy-loading.invalid/<action>?token=<token>` window controls.
- **Rebased Incremental Go `language_server` (`2.37.0-6712985268387840`, `cl/1033035865`, Baseline `1032292068`) & Full Six-Target Coverage**
  - Rebased `language_server` (`darwin-arm` `197,269,424` B `+643,632` B, `linux-x64` `237,142,752` B `+503,832` B, `linux-arm` `223,040,224` B `+589,872` B, `darwin-x64` `205,648,880` B; `strings` `+11,517 / −9,434`) holds Connect-RPCs strictly equal at `372 = 372` (and keeps `44` models, `65` `*ToolConfig`, and `19` CUA actions frozen), updates flags `231 → 233` (`+enable-model-selector-upgrade-prompts`, `+cli-enable-transcript-mode`, `+disable-prompt_section-work_efficiently` replacing `enable-work-efficiently-reminder`), and adds `AgentRemoteSessionAttachment` (`0 → 85`) / participant / cancel-message protos, `enforcePermissionPresetCeiling` + remote `AdminControls.PermissionPreset` enforcement (`beta_management_service_go_proto` `+34`), and `TRANSCRIPT_TAIL_CACHE_MAX_BYTES` LRU caching.
  - **Six-target LS parity**: `cl/1033035865` is verified across **all six targets**, including spot-checked `windows-x64` and `windows-arm64` PEs (closing the prior Windows PE CL gap; full PE `strings` diffs not run). Official `v2.37.0` notes (`4` improvements, `7` fixes): upgrade-prompt gate and Marketplace admin enforcement are corroborated in package, whereas View Usage, drag-in links/conversations, and all `7` fixes are Hub webapp/runtime-side and not provable statically; signature inspection was offline CMS chain parsing only.

---

## Prior Hub Release: 2.36.0 (2026-11-27)

See [antigravity/2026-11-27_2.36.0.md](antigravity/2026-11-27_2.36.0.md) for full details.

- **Version-Only Shell & Rebased Go `language_server` (`2.36.0-5596661662220288`, `cl/1031268331`, Baseline `1030397722`)**
  - Third consecutive version-only Electron `44.9.1` shell: `app.asar` (`1,167` extracted files, `20,690,656` B, SHA-256 `e0571155… → d2bc25ea…`, byte-identical across all six targets including first-time `windows-arm64` [`$PLUGINSDIR/app-arm64.7z`]) differs solely in `package.json` `version`; macOS `agy-desktop-rtc` grows `+22,592` B (`10,573,520 → 10,596,112` B).
  - Rebased `language_server` (`darwin-arm` `196,625,792` B `−717,648` B, `linux-x64` `236,638,920` B `+6.6` MB, `linux-arm` `222,450,352` B; `strings` `+58,899 / −58,470`) expands Connect-RPCs `338 → 372` (`+34`, parallel `JetskiRemoteAgentProxyService` for remote agent lifecycle, files/permissions, sidecars, triggers, and blueprints), adds RemoteControl **Mesh** transport (`remotecontrol/meshclient`, WebChannel fallback), `policyguardian/sensitivity` (`+442` refs), Proctor J1/C8 supply-chain/firewall rules (`deps.dev`/GitHub advisories), `getsentry/sentry_go` (`523` symbols), `+4` named flags (`225 → 231` pairs, incl. `enable-resume-conversations-from-restart` and `enable-sidecar-pill-auto-open`), and `gemini-4-neonccpa → gemini-4-neondefault` (`44` models, `65` `*ToolConfig`, and `19` CUA actions unchanged).
- **Official `v2.36.0` Notes (`13` Improvements + `26` Fixes) & Six-Target Coverage Boundaries**
  - Remote-agent cloud automation triggers (RPC/service layer) and `~/.agents/skills` discovery (`~/.gemini` precedence) are corroborated statically in `language_server`; headline UI/Auto mode/voice-context/OAuth offline-access items and the `26` fixes are predominantly Hub webapp/server-side and not provable statically. `cl/1031268331` matches across all four macOS/Linux builds; **Windows `x64` and `arm64` `language_server` PEs remain uncovered**, and signature inspection was offline CMS chain parsing only.

---

## Prior IDE Release: Antigravity IDE 2.9.0 (2026-11-25)

See [antigravity/2026-11-25_ide-2.9.0.md](antigravity/2026-11-25_ide-2.9.0.md) for full details.

- **All `5` `extensions/agy` Files Substantively Updated (`1.12.0` → `1.13.0`, `+146,535` B) on a 4-Release Frozen Base (`2.9.0-4671306730438656`, Edgedl `Last-Modified` `2026-11-29`)**
  - Across `darwin-arm` (primary diff), `linux-x64`, and `windows-x64` (Code OSS `1.107.0` / `commit: 02182075` / `languageServerCL: 1029435495` / Electron `39.2.3`), 100% of code changes live in all `5` `extensions/agy` files: `vscode/extension.js` (`+100,309` B, `+91 / −1` short literals), `bridge.js` (`+39,503` B), `package.json` (`+5,940` B), `loading_bridge.js` (`+130` B, `configure-server-button`), and the first substantive edit to `dist/extension.js` (`+653` B, `SUPERCOMPLETE_ACCEPTED` / `TAB_JUMP_ACCEPTED`); `out/` (`27` files), `out/jetskiAgent/main.js` (`11,837,046` B, stripped `b674d91f…`, 4th consecutive release), `3` inline LS `FileDescriptorProto` blobs (`351` methods), `agy/package.json.patch`, and `node_modules` JS remain frozen (macOS `13` native diffs = `LC_UUID` relink / CMS resign `2026-11-19 → 11-25`; Windows native/`microsoft-authentication` = exec-ID `4671306730438656` build-path rebuild, Linux `node_modules` zero diff).
- **Dual Keybinding Scheme, `HostMicServer` Voice Bridge, Auth/Proxy Hardening & `+61` Proto Messages**
  - Adds `antigravity.keybindingScheme` (`"vscode"` vs. `"agy"`), `+8` commands (`34 → 42`, incl. `addFileToChat`, `inlineDiff.undo/redo`, `searchConversations`, `toggleModelSelector`, `conversation.selectPrevious/Next`), `+26 / −9` keybindings (`21 → 38`, removing global `alt+enter`/`alt+shift+enter` step bindings), `HostMicServer` (`agy` CLI `mic-serve --addr 127.0.0.1:0` WebSocket `agy-mic.v1`, constant-time `agy-mic-token.`, `MIN_AGY_VERSION="1.1.11"`), `NODE_EXTRA_CA_CERTS` / `SSL_CERT_FILE` / `NODE_USE_SYSTEM_CA` fallback chain, `3` auth telemetry events (`16 → 19`), `AGY_REQUIRE_AUTHENTICATED_UI_BOOTSTRAP=1`, and `ANTIGRAVITY_CLI_LOG_DIR` CLI log reading.
  - Expands `11` of `31` embedded per-file iframe `FileDescriptorProto` blobs (`1,848 → 1,909` messages [`+61`], `356 → 369` enums [`+13`]): `GlicActuatorFrame` (`+11` msgs / `+1` enum), `LiveVideo` remote browser stream & input (`+18` msgs / `+6` enums), new `agent_tools.proto` (`+12` msgs / `+2` enums), `content.proto` video/image edit regions (`+5` msgs / `+3` enums), grouped models / thinking levels (`+3`), Sidecar/Coordinator (`+4` msgs / `+1` enum), plus `Get/SetKeybindingScheme`, `OpenKeyboardShortcuts`, and `Acquire/GetHostMic*` (consumers reside in webview/runtime).
- **Official `v2.9.0` Notes (`7` Improvements + `18` Fixes) Reconciliation**
  - `4` improvements + `2` fixes are corroborated directly in package, `1` improvement has host-wiring proof (voice dictation; capture/UI in runtime `agy` CLI `≥1.1.11` and webview), `1` improvement is partially corroborated (`Ctrl+Alt+[` turn-navigation chord has `0` package hits vs. `conversation.selectPrevious/Next` on `alt+up/down` and `agy`-scheme `ctrl+[/]`), `4` fixes have static cues, and remaining webview/runtime UI items lie outside the static package.

---

## Prior Hub Release: 2.35.2 (2026-11-25, Package `Last-Modified`)

See [antigravity/2026-11-25_2.35.2.md](antigravity/2026-11-25_2.35.2.md) for full details.

- **Pure Maintenance Rebuild Over `2.35.1` (`2.35.2-4585983447007232`) — Version-Only Shell & Same-Size Backend Recompile**
  - `app.asar` (`1,167` extracted files, `20,690,656` B, SHA-256 `9f0aad72… → e0571155…`, byte-identical across all five downloaded targets: `darwin-arm`, `darwin-x64`, `linux-x64`, `linux-arm` [`Antigravity-arm64/`], and embedded `windows-x64`) differs solely in `package.json` `version` (`2.35.1` → `2.35.2`), with `dist/`, `node_modules/`, `7` deps, and `chrome-devtools-mcp` `1.12.0` unchanged (prior `2.35.0`/`2.35.1` changes are not attributed to `2.35.2`).
  - Go `language_server` recompiles at identical byte size (`darwin-arm` `197,343,440` B, `linux-x64` `230,003,400` B; `linux-arm` spot-check `216,421,040` B) on shared baseline `1027784732` (`cl/1029194470 → cl/1029311855`, ~2.5h later; `strings` `+6,466 / −6,307` `.rodata`/closure noise only) with zero diff across RPC (`338`), flag-pair (`225`), model (`44`), `*ToolConfig` (`65`), and CUA (`19`) inventories and zero new semantic copy; all four macOS helpers recompile at identical sizes.
- **Official Single Fix ("Switch models while a turn is running") & Coverage Boundaries**
  - The sole official `v2.35.2` fix recorded in a prior `2026-11-26` snapshot (not re-opened live here) belongs to the Hub webapp UI and **is not provable statically from client packages** (zero unannounced package-level capabilities detected). `cl/1029311855` matches across all four macOS/Linux targets (`darwin-x64` & `linux-arm` spot-checked without full `strings` diffs); **Windows `language_server` PE/CL remains uncovered**, and signature inspection was offline CMS chain parsing only.

---

## Prior Hub Release: 2.35.1 (2026-11-25, Package `Last-Modified`)

See [antigravity/2026-11-25_2.35.1.md](antigravity/2026-11-25_2.35.1.md) for full details.

- **Stage 2 (`2.35.0` → `2.35.1`, `execution_id` `4615540875067392`) — Maintenance Rebuild & Unverifiable Official `v2.35.1` Webapp Claims**
  - `app.asar` (`1,167` extracted files, `20,690,656` B, SHA-256 `99ff7f6c… → 9f0aad72…`, byte-identical across `darwin-arm`, `linux-x64`, and embedded `windows-x64`) differs solely in `package.json` `version` (`2.35.0` → `2.35.1`); Go `language_server` recompiles on shared baseline `1027784732` (`cl/1028447422 → cl/1029194470`, `darwin-arm` `+16,528` B, `linux-x64` same CL; `strings` `+799 / −792` build-metadata/closure/rodata noise only) with zero diff across RPC (`338`), flag-pair (`225`), model (`44`), `*ToolConfig` (`65`), and CUA (`19`) inventories, while macOS helper binaries recompile at identical sizes. All three official `v2.35.1` items (from a `2026-11-25` snapshot, not re-opened live) have **zero static footprint** in client packages.
- **Stage 1 (`2.34.0` → `2.35.0`, `execution_id` `6394266482769920`) — Shell Reorganization & Rebased `language_server` Refactor (Attributed to `2.35.0`, Not `2.35.1`)**
  - Shell adds `appChannel.js`, `customWindowControls.js`, `computer/idleProbe.js`, `computer/permissionGuide.js`, and macOS `bin/agy-desktop-rtc` (`10,573,520` B), removing `computer/{hud,hudAgents,hudState}.js` (`chrome-devtools-mcp` `1.12.0` unchanged). Rebased `language_server` (`1025139341 → 1027784732`, `cl/1026637980 → cl/1028447422`, `+428,288` B, `strings` `+30,776 / −29,097`) contracts RPCs `380 → 338` (removing `GetUserMemories`, `GetKnowledgeItems`, `GetUnleashData`, `ImportFromCursor`, etc.), adds `AgentRemoteSession` CRUD/watch/reaction RPCs, `ListPluginPermissionGrants`/`RevokePluginPermissionGrant`, `ListRemoteAgents`, `agentapi` conversation CLI subcommands, `openai/openai_go` (`10,475` symbols), `enable-mcp-apps` / orchestrator / swarm flags (`204 → 225`), and `Gemini 4` suffix updates (`42 → 44`). Windows `language_server` PE/CL and `darwin-x64` were not covered; signature inspection was offline CMS chain parsing only.

---

## Prior IDE Release: Antigravity IDE 2.8.0 (2026-11-19)

See [antigravity/2026-11-19_ide-2.8.0.md](antigravity/2026-11-19_ide-2.8.0.md) for full details.

- **Concentrated `extensions/agy` Update (`1.11.0` → `1.12.0`, `+66.9` KB) & Frozen 3-Release Base (`2.8.0-6733682917113856`)**
  - Across `darwin-arm` (primary diff), `linux-x64`, and `windows-x64` (Code OSS `1.107.0` / `commit: 8dc5315a` / `languageServerCL: 1025045237` / Electron `39.2.3`), 100% of code changes live in `extensions/agy/{vscode/extension.js (+52,460 B, +74 literals / 0 deleted), bridge.js (+14,132 B), package.json (+660 B)}` plus macOS-only MSAL rebuilds (`libmsalruntime.dylib`, `msal-node-runtime.node`); `out/` (`27` files), `out/jetskiAgent/main.js` (`11,837,046` B, stripped `b674d91f…`), the `351`-method `LanguageServerService` descriptor (`a9f7b6f4…`), `agy/dist/extension.js` (`37` B), `node_modules/` (`2,628` comment-only diffs), and hub spawn mechanics remain frozen for a third consecutive release.
- **Backend Management, `SwitchLoginToAuthCode`, Custom CA / Proxy & `+26` Iframe Schemas**
  - Adds periodic update checks (`ANTIGRAVITY_PERIODIC_UPDATE_CHECK_INTERVAL_MS`, `ANTIGRAVITY_STALE_SERVER_UPGRADE_PROMPT_MS`, `"Restart Agent Server"`, `upgrade_prompt` telemetry) + `11` install-decision codes (`downgrade_skipped`, `same_version_rebuild`, `startup_background`, `check_deferred`, `staged_promoted`, etc.), direct `POST …/LanguageServerService/SwitchLoginToAuthCode` (outside the frozen `351`-method descriptor, targeting runtime `agy`) + `ANTIGRAVITY_REMOTE_OOB_AUTH` across `6` remote targets, `antigravity.caCertificates` + dual-prefix `geminicodeassist` CA & VS Code `http.proxy*` / env proxy reads, manifest `findInConversation` `ctrl+f`/`cmd+f`, and `+26` synchronized iframe schemas (`bridge.js` `2,137 → 2,163`: `Resolved*` customizations, `HarnessMessageStep`/experimental steps, model catalog, content layers).
- **Official `v2.8.0` Notes (`7` Improvements + `5` Fixes) Reconciliation**
  - `4` items are corroborated directly in `extensions/agy/`, `3` via static cues or manifest entry points, and `3` (*60s readiness timeout*, *Windows logoff recovery loop*, *Windows multi-window notification focus*) lie outside the static IDE package (in runtime `agy` CLI or remotely loaded webview).

---

## Prior Hub Patch: 2.32.2 (2026-11-17, Package `Last-Modified`)

See [antigravity/2026-11-17_2.32.2.md](antigravity/2026-11-17_2.32.2.md) for full details.

- **Electron Shell Version Bump & Cross-Platform `app.asar` Parity (`2.32.1` → `2.32.2`, `execution_id` `4665802025205760`)**
  - Primary static diff on official `darwin-arm` dual DMGs confirms the `1,068`-file (`18,668,119` B) `app.asar` tree (`5,656,861` B, SHA-256 `5b493943… → 056ba838…`, Electron `44.9.1`, `7` deps) differs solely in `package.json` `version` (`2.32.1` → `2.32.2`), and `app.asar.unpacked` (`chrome-devtools-mcp` `1.9.0`) returns `diff -rq` exit `0` on both `darwin-arm` and `linux-x64` (`windows-x64` inner `app.asar` hash and `376` RPC count rely on spot-checks rather than a full unpacked tree diff; `darwin-x64` was checked via HTTP `HEAD` only; not executed or verified online).
- **Go `language_server` Static Recompile (`cl/1021296516` → `cl/1022991777`) & Unchanged Extracted Text Lists**
  - Recompiled `language_server` (`darwin-arm`: `205,328,064 → 205,328,032` B, `strings` `+765 / −703`; `linux-x64`: `239,952,296` B unchanged, `strings` `+194 / −239`) shows only build-metadata updates, a telemetry CEL helper rename (`cel.WithDefaultHTTPTimeout` → `cel.withDefaultCELHTTPTimeout`), and three disappeared `telemetryclient` / `clearcutLogger` `Shutdown` closure symbol strings (static recompilation observations only—no functional bugfix claimed). Static text extractions remain unchanged (`376` RPC prefix matches, `189` flag pairs, `65` `*ToolConfig`, `9` `gemini-4-*` model tier strings, and byte-identical `9,000`-byte `run_workflow` doc and `agy_tool_safety` blocks—static binary text observations rather than runtime or server-side proof; prior `10%` tracker rollout figure is transient feed sampling, not full rollout proof).

---

## Prior Hub Patch: 2.32.1 (2026-11-14)

See [antigravity/2026-11-14_2.32.1.md](antigravity/2026-11-14_2.32.1.md) for full details.

- **`Gemini 4 Hydrogen` Default Model Catalog Addition & Backend Rebuild (`2.32.0` → `2.32.1`)**
  - Recompiled `language_server` at the exact same byte size (`239,952,296` B, `cl/1020489536 → cl/1021296516`, SHA-256 `b9a8f18d… → 4847eb00…`; deduplicated `strings` delta `+1,085 / −1,115`), adding `gemini-4-hydrogen-{low,medium,high}` (`Gemini 4 Hydrogen (High)`, `defaultmodels.Gemini4Hydrogen`, `gemini-4-hydrogenaicode_latency_ms`) alongside `gemini-4-argon-*` and `gemini-4-carbon-*`.
- **Byte-Identical Electron Shell & Zero Protocol/Flag/Tool Drift**
  - `app.asar` (`dist/` + `node_modules/`, `1,068` files, `18,668,119` B, Electron `44.9.1`, `7` deps) and unpacked `chrome-devtools-mcp` `1.9.0` are byte-for-byte identical to `2.32.0` (only `package.json` `version` bumps to `2.32.1`); all `375` real `LanguageServerService` RPCs, `112` feature flags, `49` `*ToolConfig` types, and `agy_tool_safety` entries remain unchanged.

---

## Recent Major Hub Release: 2.32.0 (2026-11-13)

See [antigravity/2026-11-13_2.32.0.md](antigravity/2026-11-13_2.32.0.md) for full details.

- **Binary & Bundle Footprint (`2.31.2` → `2.32.0`; Three-Plane MCP Baseline Unchanged)**
  - Retains Electron `44.9.1`, `CHROME_DEVTOOLS_MCP_JS` spawn wiring, `18 + 1` built-in `chrome_devtools` injected tools, and byte-identical bundled `chrome-devtools-mcp` `1.9.0`; expands `app.asar/dist` (`59 → 70` top-level entries + `30`-file `dist/remote/`) and grows Go `language_server` `206.8 → 240.0` MB (`+33,124,376` B / `+31.6` MiB, `cl/1020489536`, ~90% in `.noptrdata` protobuf descriptors).
- **Electron Shell: SSH Remote Stack (`dist/remote/`), Catcher 3-Layer Views, Browser Guardrails & `shell-env` Removal**
  - Added a `30`-file SSH remote development stack (`--ssh-host=`, `--agy-backend=ssh`, `bootstrapScript.js` secret-marker protocol, `--persistent_mode` remote LS, `27`-channel `remoteIpcChannels.js` allowlist + `localOnly` IPC guard) and a `3`-layer guest `WebContentsView` stack (`base UI + clip view + catcher overlay`, `9` `wcv:catcher-*` channels).
  - Added cross-site subframe credential stripping (`guestCrossSiteCredentials.js` + single-pipeline `guestRequestHeaders.js`), stripped `Electron/<ver>` from guest UA (`stripGuestElectronUserAgentToken` with Google BotGuard preservation), removed `shell-env ^4.0.3` (`8 → 7` deps, `−20` `node_modules` packages) in favor of custom `loginShellEnv*.js` so `execa` no longer resets Electron `SIGTERM` `before-quit` LS shutdown, and added `StorageFullError` / `EPERM`/`EACCES` rename-replace handling.
- **Go `language_server`: `computer` CUA Plugin, `CloneGitHubRepo` RPC, `+58` Flags & Dynamic Workflows Audit**
  - Added gated `cortex/ext/plugins/computer` (`0 → 896` symbols, ~40 Go files, `ComputerViewerService`, `18` `COMPUTER_ACTION_TYPE_*` actions including `AX_*`, `computer` & `browser_eval_gate` built-in agents), `LanguageServerService/CloneGitHubRepo` (`374 → 375` real RPCs), `remote_plugin` RPCs, `AgentRemoteSessionMessages` on `WatchTopic`, `openaiResponsesConverter`, *"protected sign-in or payment page"* browser block, and `+58` feature flag keys (`54 → 112`); static audit confirms `run_workflow` and `embeddedpython` (`python-build-standalone`) are byte-identical to `2.31.2` (GA rollout of pre-shipped runtime alongside `11` official improvements and `13` fixes).

---

## Prior IDE Release: Antigravity IDE 2.7.0 (Release Date Unconfirmed; Built 2026-11-11)

See [antigravity/2026-11-11_ide-2.7.0.md](antigravity/2026-11-11_ide-2.7.0.md) for full details. _(Release time is unconfirmed; `2026-11-11 12:46` UTC+8 / `2026-11-11T04:46:27.114Z` in `product.json` is the build time, not the release time.)_

- **Concentrated `extensions/agy` Update (`0.0.1` → `1.11.0`; `4` Substantive Files)**
  - Across all 6 packages (`2.6.0` → `2.7.0` on `linux-x64`, `windows-x64`, `darwin-arm`, Code OSS `1.107.0` / Electron `39.2.3`), 100% of code-level changes reside in `extensions/agy/{package.json, package.json.patch, vscode/extension.js (+90,987 B), bridge.js (+9,333 B)}`; `out/`, `out/jetskiAgent/` (`11.8 MB`), `node_modules/`, and `101` other built-in extensions differ only in 37-byte sourcemap commit hashes (`9e3a5da5… → 71bedb45…`).
- **Auth-Aware Status Bar, Loopback `GetAuthStatus`, Diff Commands & `+35` Iframe Schemas**
  - Added three-state status bar login handling (`signedOut` → `antigravity.signIn`; `unknown`/`signedIn` → `antigravity.statusMenu`), cross-window `antigravity.authSync` secret sync, 5s post-open loopback `POST /exa.language_server_pb.LanguageServerService/GetAuthStatus` (`x-codeium-csrf-token`), GCP ToS tracking (`isGcpTos`), `25 → 33` commands (splitting *Current File* vs. *All Files* `acceptAllChanges`/`rejectAllChanges`), `antigravity.isAntigravityIde` feedback/webview host tagging (`productId` `5372208`), and `+35` synchronized iframe schemas (`ManageTask`, media processing, browser recording).
- **CDE `/usr/bin/agy` Fast Path & Port-Collision Retry**
  - Added `CDE_PREINSTALLED_BINARY_PATH = "/usr/bin/agy"` for Google Cloud Workstations / Cloud Shell (`GOOGLE_CLOUD_WORKSTATIONS` / `CLOUD_SHELL`) and `canRetryPortCollision` around `agy --hub` startup, while keeping the `351`-method `LanguageServerService` descriptor (`327` unary + `23` server-streaming + `1` client-streaming) and `45` `*ToolConfigSchema` types frozen.

---

## Antigravity Desktop (Hub) 2.31.2 (2026-11-12)

See [antigravity/2026-11-12_2.31.2.md](antigravity/2026-11-12_2.31.2.md) for full details.

### Overview

Antigravity Desktop (`antigravity-hub`, `productName: "Antigravity"`, `--subclient_type hub`) `2.31.2` upgrades the Electron host from `44.5.1` (`2.29.0`, built `2026-11-04`) to `44.9.1` and expands the monolithic Go `language_server` (`third_party/jetski/cortex/*` + embedded Rust `ripgrep`, `go1.28-20261102-RC00 cl/1012564305`) from `195.9` MB to `206.8` MB while keeping the core three-plane MCP wiring (`dist/languageServer.js`, `chrome_devtools` 18-tool injection, and bundled `chrome-devtools-mcp` `1.9.0`) byte-for-byte identical to `2.29.0`.

### Electron Shell & Guest WebMCP Bridge (`dist/` `37 → 56` Files)

- **CDP Guest WebMCP Bridge (`dist/` MCP-referencing files `1 → 6`)**:
  - Added `dist/guestWebMcpController.js` (`GuestWebMcpController`, default `enabled = false`, *"Nothing is injected into guests"*) attaching to guest `WebContents` over CDP `WebMCP.{enable,disable,invokeTool,cancelInvocation}` and listening to `WebMCP.{toolsAdded,toolsRemoved,toolResponded}`.
  - Wired `enableBlinkFeatures: 'WebMCP'` in `dist/wcvBrowserRegistry.js:336-354`, 4 IPC handlers (`webview:webmcp-{set-enabled,list-tools,call-tool,cancel-tool-call}`) in `dist/ipcHandlers.js:838-850`, preload bindings (`{set,list,call,cancel}WebviewWebMcp*`) in `dist/preload.js:261-264`, and Hub main-frame authorization gating (`webmcpEnabled` on `wcv:acquire`) in `dist/wcvIpcHandlers.js:137-142`.
  - Enforces a `64` KiB output cap, `1s–120s` timeout clamping (default `30s`), HTTPS/loopback-only URL checks (`isSecureWebMcpUrl`), and `PROTECTED_PAYMENT_HOSTS` (`IDP_OR_PAYMENT_BLOCKED` blocking Stripe, PayPal, Adyen, Google Pay, and major IDP/payment hosts).
- **Local Debugging Port Hardening**:
  - Added `tightenActivePortPermissions(userData, DevToolsActivePort)` (`dist/main.js:244` → `dist/paths.js:92-110`), restricting `userDataDir` to `0o700` and `DevToolsActivePort` to `0o600` while retaining `--remote-debugging-port=0`.

### Go `language_server` Native Tool Registry, Safety & Connect-RPC (`~50 → ~60` Tools)

- **Native Swarm, Plan-Execute, Persistent Terminals & Notebooks**:
  - Primary `ToolConverter` types grew `32 → 35` and `cortex_pb.*ToolConfig` messages grew `45 → 49` (`+4`: `FileEdit`, `GrepSearch`, `ManageTask`, `RunWorkflow`), adding compile-time `ParameterSchema() encoding/json/jsontext.Value` (`core.compileParameterSchema`) alongside `invopop/jsonschema` reflection (`exa.chat_pb.ChatToolDefinition`).
  - Replaced the static `tool_schema_swarm_manage.json` template with `cortex/core/native_swarm/` (`manage_swarm`, `post_message`, `read_board`, `swarm_wait` with `join` support).
  - Added `planexecute` `enter`/`exit` gating tools, `update_focus`, `run_workflow`, `list_plugin_accounts`, `search_marketplace`, and `notebook_execution`, renamed `edit_notebook` externally to `notebook_edit`, extended `run_command` with `RunPersistent` / `RequestedTerminalID` / `NotificationTimeoutSeconds`, rewrote `execute_browser_javascript` (`observation` + `intention` + `script` + `urls` targeting `webview_browser`), and introduced the parallel `oneharness` framework (14 tools).
- **Safety Pre-Screener, `StartMcpOAuthSignIn` & Fallback Launcher**:
  - Added `sir_flash_lite` (`MODEL_TIER_FLASH_LITE`, `mode: LOG`, threat signals A–M) alongside the unchanged `agy_tool_safety` (`version: "5a260837"`) allowlist (`30` `allowed_tools`, `43` `allowed_commands`, `3` `allowed_tool_actions`).
  - Expanded Connect-RPC `LanguageServerService` from `365` to `374` methods—adding `StartMcpOAuthSignIn` for direct remote MCP OAuth sign-in alongside `CompleteMcpOAuth`, `DisconnectMcpOAuth`, and `StartPluginAuthSignIn`—and generalized Playwright Node resolution in the embedded `chrome-devtools-mcp` fallback launcher from `ms-playwright-go/1.57.0/node` to `ms-playwright-go/*/node`.
