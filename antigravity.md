# Antigravity Latest Changes

English | [简体中文](zh-CN/antigravity.md) · **Highlight** | [Full Detail](full/antigravity.md)

> See [antigravity/README.md](antigravity/README.md) for the five-platform index (`mac`, `win`, `ubuntu`, `ios`, `android`) covering both Antigravity desktop tracks: **Antigravity Desktop (`antigravity-hub`, `2.41.2`)** and **Antigravity IDE (`2.10.0`)**.

## Antigravity Desktop (Hub) 2.41.2 (2026-12-15)

See [antigravity/2026-12-15_2.41.2.md](antigravity/2026-12-15_2.41.2.md) for highlights, or [full/antigravity/2026-12-15_2.41.2.md](full/antigravity/2026-12-15_2.41.2.md) for full technical details. _(Single-point maintenance patch for unexpected `"Authentication expired"` errors / sign-outs, wholly in Go `language_server`: sixth version-only Electron shell [`package.json` version line only; all ten non-LS macOS binaries `LC_UUID`/`__TEXT` identical] + same-branch Go `language_server` patch [`−32` B, build `2.41.2-6477684595884032`, `cl/1045694864` on unrebased baseline `1043649421` verified across all six targets for a 7th release]; GCS `Last-Modified` `2026-12-16 14:33:02–14:33:30 UTC+8` matches download-page release times to the second [one day after the `December 15` changelog date]; Windows inner PE signing `11/11` on `x64` / `9/9` on `arm64`; offline signature parse only.)_

### Highlights

- **Single-Point Fix for Unexpected Sign-Outs (Clearcut OAuth Token Invalidation Path Removed)**: Official `/api/changelog-details/hub.json` describes the sole fix as resolving unexpected `"Authentication expired"` errors and sign-outs during active sessions. Inside Go `language_server` (`−32` B `darwin-arm`), the complete `google3/` symbol-path diff is **`+0 / −5`** (`213,845 → 213,840`), removing the entire Clearcut OAuth token invalidation and epoch-suppression chain present in `2.41.1` (`InvalidateClearcutOAuthToken` + `.deferwrap1` + `.func1`, `suppressClearcutInvalidation`, and `setUpClients.func3`), along with its suppression log line (`Suppressing Clearcut OAuth token invalidation for credential epoch %d after post-refresh HTTP 401`) and `#clearcutInvalidationSuppressedEpoch` counter tag, with **zero new complete prose sentences** (causal attribution is a high-confidence static inference; the `"Authentication expired"` string remains at `1` hit in both versions).
- **Version-Only Shell, Zero Registry Drift & Changelog Removal of `2.41.0`**: Across all `1,194` extracted `app.asar` files (byte-identical across all six targets), only `package.json` `version` changes (`2.41.1` → `2.41.2`), and every tracked `language_server` static registry stays frozen (`415` RPCs, `135` Mendel-prefixed flags, `604` quoted kebab keys, `26` CUA actions, `66` `*ToolConfig` incl. counts, `741` `*.proto`, `34` models, Electron `44.9.1`, `chrome-devtools-mcp` `1.12.0`, and `14/15` themes `±0`, with `credential` `−1` matching the removed log sentence). On the official changelog page and details API (`2026-12-17 10:02–10:04 UTC+8`), the standalone `v2.41.0` entry has now also been removed (`releases["2.41.0"] = null`) with its `13` improvements + `24` fixes merged into `v2.41.1` (`13 + 26`), leaving `2.41.0` absent from both feed and changelog.

---

## Prior Hub Release: 2.41.1 (2026-12-15)

See [antigravity/2026-12-15_2.41.1.md](antigravity/2026-12-15_2.41.1.md) for highlights, or [full/antigravity/2026-12-15_2.41.1.md](full/antigravity/2026-12-15_2.41.1.md) for full technical details. _(Branch re-landing of `2.40.1`'s background disk-write patch onto `2.41.x`: fifth version-only Electron shell [`package.json` version line only; all nine non-LS macOS binaries `LC_UUID`/`__TEXT` identical] + same-branch Go `language_server` patch [`+64` B, build `2.41.1-6030960702128128`, `cl/1044616450` on unrebased `2.41.0` baseline `1043649421` verified across all six targets for a 6th release]; GCS `Last-Modified` `2026-12-15 12:50:56–12:51:32 UTC+8` matches download-page release times to the second; Windows inner PE signing `11/11` on `x64` / `9/9` on `arm64`; offline signature parse only.)_

### Highlights

- **Exact Re-Landing of `2.40.1`'s Write-Path Patch & Full `Fixes (2)` Corroboration**: Full fix descriptions retrieved from `/api/changelog-details/hub.json` (which also surfaced `2.40.1`'s near-verbatim fixes) corroborate both items directly in Go `language_server` via an identical `+8 / −1` `google3/` symbol-path diff against `2.41.0` (all `0` hits in `2.41.0`): **`taskLogWriter`** buffered command-log writing (`flush`/`hasOutput`/`trimPendingErrorBuffer` + `splitCompleteUTF8Bytes`) + **`BattleModeFS.AppendFile`** (Fix #1: incremental background command log appending) and **`dbtrajectory`** `ON CONFLICT` step upsert (`buildStepOnConflict` + `stepIndexKey` + SQL predicates `LENGTH(steps.%s) IS NOT LENGTH(excluded.%s)` / `steps.%s IS NOT excluded.%s` + `saveStepToDB`/`TruncateSteps` deferwraps; Fix #2: skipping redundant local DB writes on unchanged conversation step state).
- **Version-Only Shell, Zero Registry Drift & Intermediate `2.41.0` Pull**: Across all `1,194` extracted `app.asar` files (byte-identical across all six targets), only `package.json` `version` changes (`2.41.0` → `2.41.1`), and every tracked `language_server` static registry stays frozen (`415` RPCs, `135` Mendel-prefixed flags, `604` quoted kebab keys, `26` CUA actions, `66` `*ToolConfig`, `741` `*.proto`, `34` models, `15` themes `±0`, Electron `44.9.1`, `chrome-devtools-mcp` `1.12.0`). Intermediate `2.41.0` (`4809739280973824` — rebased `+8.05` MB LS, RPC `397 → 415`, `45` modified / `3` deleted shell files removing `certTrust.js`/`pinnedLsCert.js`/`testCerts.js`, plus first-time `windows-x64` `agy-desktop-rtc.exe`, without the write-path patch) was removed from the auto-updater feed within 17 hours and superseded by `2.41.1`.

---

## Prior Hub Release: 2.40.1 (2026-12-14)

See [antigravity/2026-12-14_2.40.1.md](antigravity/2026-12-14_2.40.1.md) for highlights, or [full/antigravity/2026-12-14_2.40.1.md](full/antigravity/2026-12-14_2.40.1.md) for full technical details. _(Targeted background disk-write maintenance patch: fourth version-only Electron shell [`package.json` version line only; macOS non-LS binaries `LC_UUID`/`__TEXT` identical] + same-branch Go `language_server` patch [`+16,464` B, build `2.40.1-4785096906113024`, `cl/1044234510` on unrebased baseline `1040617935` verified across all six targets for a 5th release]; GCS `Last-Modified` `2026-12-15 04:23:58–04:24:27 UTC+8` matches download-page release times to the second; Windows PE signing `10/10` on `x64` / `3/3` on `arm64`; offline signature parse only.)_

### Highlights

- **Background Disk-Write Convergence in `language_server` (Direct Match to Official `v2.40.1` Summary)**: All substantive code changes (`google3/` symbol-path diff `+8 / −1`) converge on three disk write paths mapping directly onto the official summary (*"reduces background disk I/O during active sessions and long-running background commands"*): **`taskLogWriter`** buffered command-log writing (`flush`/`hasOutput`/`trimPendingErrorBuffer` + `splitCompleteUTF8Bytes` in `oneharness/internal/tools`), **`dbtrajectory`** `ON CONFLICT` step upsert (`buildStepOnConflict` + `stepIndexKey` + SQL predicate `LENGTH(steps.%s) IS NOT LENGTH(excluded.%s)` + `TruncateSteps`/`saveStepToDB` deferwraps), and **`BattleModeFS.AppendFile`** (exact flush thresholds and quantitative I/O reduction figures are runtime behaviors and not verified statically; the two lazy-loaded `Fixes (2)` descriptions were not retrievable statically).
- **Version-Only Shell & Zero Registry Drift**: Across all `1,197` extracted `app.asar` files (byte-identical across all six official targets), only `package.json` `version` changes (`2.40.0` → `2.40.1`), freezing all `2.40.0` shell surfaces byte-for-byte; every tracked `language_server` static registry remains strictly unchanged (`397` RPCs, `135` Mendel-prefixed flags, `601` quoted kebab keys, `26` CUA actions, `67` `*ToolConfig` entries [message-style `55` frozen for a 9th consecutive release], `731` `*.proto` files, all `15` tracked themes `±0`, models, Electron `44.9.1`, and `chrome-devtools-mcp` `1.12.0`).

---

## Prior Hub Release: 2.40.0 (2026-12-11)

See [antigravity/2026-12-11_2.40.0.md](antigravity/2026-12-11_2.40.0.md) for highlights, or [full/antigravity/2026-12-11_2.40.0.md](full/antigravity/2026-12-11_2.40.0.md) for full technical details. _(Local transport architecture migration + fifth consecutive Computer Use shell expansion [`+3` new files / `53` modified; first shipped `windows-x64` `agy-desktop-helper.exe`; macOS helper `+59%` & RTC `+40%`] + rebased Go `language_server` [`+4.50` MB, build `2.40.0-5902526466359296`, `cl/1042482837` verified across all six targets]; GCS `Last-Modified` `2026-12-12 08:07:33–08:08:06 UTC+8` matches download-page release times to the second; Windows PE signing `10/10` on `x64` / `3/3` spot-checked on `arm64`; offline signature parse only.)_

### Highlights

- **Local Transport Migration, Per-Session Certificate Trust & Official `v2.40.0` Corroboration (`10` Improvements, `24` Fixes)**: Splits local `language_server` communication so Hub rendering (`WINDOW_ORIGIN`) and Mendel flag sync move to plaintext `http://127.0.0.1` (`--http_server_port`) while main-process `ActuatorService` streams remain temporarily on TLS (mediated by new `actuator/rendererProxy.js`), and replaces global loopback trust bypass (`setupLocalCertTrust`) with `certTrust.js` per-session verify callbacks rebound automatically on `NetworkService` restarts (corroborating official fix #24); completes the built-in browser migration off `<webview>` tags to `WebContentsView` with in-app `antigravity://` deep-link routing & host-window focus (fix #23), adds automatic remote SSH server upgrades (improvement #9) while removing `remoteActivity` probing, and expands `language_server` `AdminControls` (`+257`), remote permission-preset ceiling checks, MDM consumer-login eviction, `BlockedSkills`, `9` remote-agent presence/quota RPCs, and `2` remote-plugin token/session RPCs (improvements #6–#8); UI headlines (tab-strip mute button UI, scroll-to-top, sidebar inline `Plugins`, chat image height cap, diff tab speedups, seven new partner plugins) reside in Hub webapp/Marketplace.
- **Unannounced Computer Use 5th Expansion (First Windows `agy-desktop-helper.exe`) & Autonomous Background Memory Consolidator (`RPC 379 → 397`, `+18 / −0`)**: `app.asar` (`1,194 → 1,197` files, byte-identical across all six targets) adds read-only `resolve_apps` precheck (`ComputerResolvedApp`/`ComputerRunningAppCandidate`), `OPEN_FILE` (rejecting Finder), `MENU` (`ax_menu`), `middle_click`/`triple_click`/`hold_ms` (LS CUA enum `22 → 26`), `0` ms foreground restore, restart-free Insiders CUA activation/teardown (`syncComputerUseRegistration()`), session-scoped in-memory `finalScreenshots.js`, H.264 viewer capability negotiation, macOS helper `+59%` / RTC `+40%`, and ships **`agy-desktop-helper.exe` (`657.6` KB, signed) inside `windows-x64` `resources/bin/` for the first time** (`x64`-only); `language_server` (`+18 / −0` RPCs by unique `_Handler` markers) introduces an unannounced **background memory consolidator** (`memory` `+781`, `NativeMemory` `19 → 269` + `5` RPCs, `MEMORY.md`/`preferences.md`/`topics/<slug>.md`, anti-wipeout guard, `knowledge/archive/`), Claude prefix-first prompt caching (`PingPromptCache`), `SetProjectArchived`, and `+5 / −1` Mendel-prefixed flags (naming `2.39.0`'s `/feedback` & `Move to Project` gates, retiring `enable-inline-personal-whisper`), while message-style `*ToolConfig` (`55 = 55`, eighth release), models, Electron `44.9.1`, and `chrome-devtools-mcp` `1.12.0` remain frozen.

---

## Prior Hub Release: 2.39.0 (2026-12-08)

See [antigravity/2026-12-08_2.39.0.md](antigravity/2026-12-08_2.39.0.md) for highlights, or [full/antigravity/2026-12-08_2.39.0.md](full/antigravity/2026-12-08_2.39.0.md) for full technical details. _(Fourth consecutive Computer Use shell expansion [`+2` new files / `33` modified, macOS helper `+53.2%`] + rebased Go `language_server` [`+2.89` MB, build `2.39.0-6460267027103744`, `cl/1038497264` verified across all six targets]; GCS `Last-Modified` `2026-12-08 09:47:49–09:48:15 UTC+8` matches download-page release times to the second; Windows inner PE `9/9` signing maintained; offline signature parse only.)_

### Highlights

- **Official `v2.39.0` Headlines (`23` Improvements, `21` Fixes) — Conversation Forking, Personal Gemini API Keys, Redesigned Sidebar, Consolidated Permissions, `Save Image` & Windows Icon/Tray Fix**: All four official headlines land in `language_server` (`5` fork flags + full snapshot/Git worktree/`jj`/subagent-fork backend, `gemini_api_key_*` telemetry + `commit_message` routing, `enable-sidebar-redesign`, and `consolidate-permission-presets`), alongside full **OpenTelemetry export** (`OTEL_*` + `ANTIGRAVITY_OTEL_*`), **Agent Plugins 1.1.0** (`hooks.json` loader/validator + new `SetDefaultRemotePlugin` RPC), **enterprise MCP Store allowlists**, **enterprise fresh-install `Auto` enrollment**, and **remote conversation desktop tools** (`4` flags + `+170` Swarm data plane); shell changes directly corroborate right-click **`Save Image`** (`webview:download-image` + `11` MIME extensions) and **Windows multi-DPI `icon.ico` + tray teardown** (`destroyTray`/`syncTray` when *Run in background* is off).
- **Unannounced Computer Use 4th Expansion (`fgStage.js`, `bg-passthrough`, `ax_type`, Insiders Kill-Switch) & Backend Diff (`RPC 379 → 380`, `gemini-4-hydrogen-sonar` Removed)**: `app.asar` (`1,192 → 1,194` files, byte-identical across all six targets) adds Foreground Side-by-Side Stage mode (`fgStage.js`, `38/62` split + transient bounds protection), foreground screen indicator, default-on **`bg-passthrough`** (allowing user input through background-locked windows), `bg-permissive`, promotion of `tray`/`bg-input`/`ax-diff` to Insiders default-on with Mendel kill-switch parsing, `ax_type` + hybrid targeting + `drag` waypoints (`ComputerPoint` proto, LS `COMPUTER_ACTION_TYPE_AX_TYPE`), Safari/Orion Dock Web App hard-deny, `app:relaunch`, and unannounced Unified Google Login `flexible-api` scope; `language_server` adds `+1` net RPC (`SetDefaultRemotePlugin`, zero removals), `+19 / −0` true flag keys (absorbing `5` shell CUA/window-control flags), `RemoteControlCache` (`remotecontrol` `+485`), and `AGY_LLM_GATEWAY_EXTRA_MODELS`, while unannounced removals drop **`gemini-4-hydrogen-sonar`** and contract `policyguardian` (`−101`) / `monitor` (`−86`) with `*ToolConfig` (`65`), Electron `44.9.1`, and `chrome-devtools-mcp` `1.12.0` unchanged.

---

## Antigravity IDE 2.10.0 (2026-12-04)

See [antigravity/2026-12-04_ide-2.10.0.md](antigravity/2026-12-04_ide-2.10.0.md) for highlights, or [full/antigravity/2026-12-04_ide-2.10.0.md](full/antigravity/2026-12-04_ide-2.10.0.md) for full technical details. _(All code changes remain in `extensions/agy` `1.13.0 → 1.14.0` [`5` files, `+798.7` KB, led by `vscode/extension.js` `+771.5` KB bundling JSZip + zlib/pako]; Code OSS `1.107.0` base frozen for a 5th consecutive release, build `2.10.0-5643617398816768`, edgedl `Last-Modified` `2026-12-05 10:09 UTC+8`; `darwin-arm` primary diff + `linux-x64`/`windows-x64` cross-checks.)_

### Highlights

- **Download Logs for Support (`Antigravity: Download Logs for Support`)**: Bundles JSZip + zlib/pako inside `extensions/agy` (corroborated by the first substantive edit to `ThirdPartyNotices.txt`) to collect `extension.log`, on-disk CLI logs (`ANTIGRAVITY_CLI_LOG_DIR`), and chat webview console logs (`GetConsoleLogs` iframe RPC) into a local redacted zip archive with missing-source accounting, remote Explorer **"Download..."** retrieval prompts, and `download_logs` outcome telemetry.
- **Unannounced `antigravity.serverArgs` Hardening & Feedback / Webview Stall Diagnostics**: Restricts `antigravity.serverArgs` to `"scope": "machine"` (User / Remote machine settings only, ignoring Workspace/Folder settings to block untrusted workspace injection); adds `feedback.provide` telemetry with 24-hour per-version diagnostics-report deduplication and a new `view_request` / `stalledView` webview diagnostics family.
- **Unannounced Proto Additions (`+13` Messages / `+9` Enums) & Official `v2.10.0` Split (`6` Improvements + `24` Fixes)**: Expands `13/31` iframe proto blobs (`8` type-set changes: `1,909 → 1,922` messages, `369 → 378` enums) with PolicyGuardian sensitivity/skill-scan/coverage enums, `CustomizationScope` / `ResolvedCustomSkill` / `ResolvedCustomSubagent`, `CliSettings` / `CliAgentMode`, `DictationLanguagesConfig`, `RunCommandToolConfig` sandbox-proxy RPC, and `AudioTiming`; **Download Logs** is corroborated end-to-end, `Subagent Grouping` / `Provide Feedback` / `Voice Endings` / `Editor Comments` have static cues or weak circumstantial diagnostics, and the remaining `4` improvements + `21` webview scrolling/rendering fixes lie outside the static IDE package.

---

## Prior Hub Release: 2.38.0 (2026-12-03)

See [antigravity/2026-12-03_2.38.0.md](antigravity/2026-12-03_2.38.0.md) for highlights, or [full/antigravity/2026-12-03_2.38.0.md](full/antigravity/2026-12-03_2.38.0.md) for full technical details. _(Major Electron shell drop [`+23` new files / `41` modified] + rebased Go `language_server` [`+4.24` MB, build `2.38.0-4725664708952064`]; `darwin-arm` primary diff + six-target same-build spot-checks + Windows inner PE signing audit [`2/9` → `9/9`]; GCS `Last-Modified` `2026-12-04 07:17 UTC+8` trails listed `2026-12-03 14:09 UTC+8` download time by ~17h; offline signature parse only.)_

### Highlights

- **Unannounced Chrome Cookie Import Stack, Built-in Browser Controls & Computer Use Overhaul (`+23` New Shell Files)**: `app.asar` (`1,169` → `1,192` files, byte-identical across all six targets) lands an unannounced **local Chrome cookie import stack** (`10` files, Mendel-gated via `enable-browser-chrome-cookie-import`: fail-closed personal/signed-out Chrome Stable profile gate, live CDP + SQLite/decrypt two-tier extraction with Windows `v20` requiring live CDP, `187` `google.*` ccTLD exclusion, CHIPS-preserving import), **built-in browser per-site cookie controls & three-layer tab muting** (official #4 & #5, strictly scoped to `persist:hub-browser-*`), and a sweeping **Computer Use overhaul** (`13` new files: unannounced **Windows CUA scaffolding** [`windowsComputerDriver.js` + C++ `agy-desktop-helper.exe`, `confinement = 0`, `enable-agy-hub-cua-windows`], menu-bar tray, three-tier app admission + HMAC-signed persistent policy store, dual-authorized `parkedOps`, AX snapshot diffing, and macOS `agy-desktop-helper` [`+85%`] `AppLock`/`AgentCursor`).
- **Official `v2.38.0` Notes (`12` Improvements, `22` Fixes) & Rebased `language_server` (`+4.24` MB, RPC `371` → `379`)**: Quantitatively proves the **Windows installed-file signing fix** (`2/9` → `9/9` inner PEs signed on both `x64` & `arm64`), alongside shell fixes for **WSL corporate proxy setup** (`AGY_WSL_ENV_EXPORTS` + `resolveProxy`) and **Edit/View menu targeting** (`resolvePageCommandTarget`). Rebased Go `language_server` (baseline `1034952883`, `cl/1035709027` verified across all six targets) expands Connect-RPCs `371 → 379` (`+12 / −5`: full `AgentRemoteSession` attachment/participant RPCs, `RemoteUserCredential` CRUD incl. BYOK `SetGeminiApiKey`, `GetChatskiNotificationCount`, `PreviewAgentRemoteTopicRoute`, `StreamModelResponse`; removes `CascadeMemory` family & `3` others), corroborates continuing automations, `GetOrganizationName` (`×3`), `MDMPermissionPresetCeiling`, and flags `enable-settings-search` / `enable-holiday-frost`, adds CUA `AX_KEY`/`CLICK_REF` (`19 → 21`), and keeps models, `*ToolConfig` (`65`), Electron `44.9.1`, and `chrome-devtools-mcp` `1.12.0` unchanged.

---

## Prior Hub Release: 2.37.0 (2026-11-30)

See [antigravity/2026-11-30_2.37.0.md](antigravity/2026-11-30_2.37.0.md) for highlights, or [full/antigravity/2026-11-30_2.37.0.md](full/antigravity/2026-11-30_2.37.0.md) for full technical details. _(Electron shell ends three-release version-only streak with MCP App desktop view stack + Mendel-gated custom window controls; rebased incremental Go `language_server`, build `2.37.0-6712985268387840`; `darwin-arm` primary diff + six-target same-build spot-checks closing prior Windows `x64`/`arm64` LS PE changelist gap; offline CMS certificate-chain parse only.)_

### Highlights

- **Unannounced MCP App Desktop View Stack & Mendel-Gated Window Controls**: `app.asar` (`1,167` → `1,169` files, byte-identical across all six targets) adds an **`agy-mcp-app://`** custom scheme and isolated **`<webview>` guest** hosting stack replacing `SafeContentFrame` iframes (letting embedded partner sites like `figma.com` allowlist `frame-ancestors agy-mcp-app:` without exposing `127.0.0.1`), complete with per-MCP-server persistent partitions, direct bridge JSON-RPC relay, `16` MB / `60` s TTL / permission clamping, and automatic enablement for opted-in local Hub apps (excluded on SSH windows). Meanwhile, Windows/Linux **custom window controls** migrate from CLI/env/Insiders toggles to server-synced Mendel flag `enable-custom-window-controls` with token-authenticated frameless loading-overlay buttons.
- **Rebased Incremental `language_server` & Official `v2.37.0` Notes (`4` Improvements, `7` Fixes)**: Go `language_server` rebases onto baseline `1032292068` (`cl/1033035865` verified across all six targets, `darwin-arm` `+643,632` B) with zero Connect-RPC additions or removals (`372 = 372`) and frozen model (`44`), `*ToolConfig` (`65`), and CUA (`19`) lists, adding `AgentRemoteSession` attachment/participant protos, org `PermissionPreset` ceiling enforcement for remote conversations, transcript tail caching (`cli-enable-transcript-mode`), and named flag `enable-model-selector-upgrade-prompts`. Of the official items, **model selector upgrade prompts** (named gate) and **Marketplace-disabled admin enforcement** (enforcement plane) have package evidence, while **View Usage**, **drag-in links/conversations**, and all **7 fixes** belong to the Hub webapp/runtime and are not provable statically.

---

## Prior Hub Release: 2.36.0 (2026-11-27)

See [antigravity/2026-11-27_2.36.0.md](antigravity/2026-11-27_2.36.0.md) for highlights, or [full/antigravity/2026-11-27_2.36.0.md](full/antigravity/2026-11-27_2.36.0.md) for full technical details. _(Version-only Electron shell + rebased functional Go `language_server`, build `2.36.0-5596661662220288`; `darwin-arm` primary diff + six-target spot-checks incl. first `windows-arm64`, Windows `x64`/`arm64` LS PEs uncovered; offline CMS certificate-chain parse only.)_

### Highlights

- **Version-Only Shell Paired with Rebased Backend (`+34` RPCs & RemoteControl Mesh Transport)**: Across all `1,167` extracted `app.asar` files (`20,690,656` B, byte-identical across all six official targets), only `package.json` `version` changes (`2.35.2` → `2.36.0`). Go `language_server` rebases onto branch baseline `1030397722` (`cl/1031268331`, `darwin-arm` `−717,648` B, `strings` `+58,899 / −58,470`), adding `+34` Connect-RPCs (`338` → `372`, incl. new `JetskiRemoteAgentProxyService` for remote agent management, files/permissions, sidecars, and automation triggers), a RemoteControl **Mesh** transport with WebChannel fallback (paired with `+22,592` B macOS `agy-desktop-rtc` growth), `policyguardian/sensitivity`, Proctor J1/C8 rules, Sentry Go SDK, `4` newly named flags, and `neonccpa` → `neondefault` (`44` models, `65` `*ToolConfig`, and `19` CUA actions unchanged).
- **Official `v2.36.0` Notes (`13` Improvements, `26` Fixes) — Package Evidence vs. Hub Webapp**: Desktop authorization for remote-agent cloud automations (RPC/service layer) and `~/.agents/skills` custom skill discovery (`~/.gemini` precedence) are statically corroborated in `language_server`; headline UI/policy items (*floating composer pill in maximized panels*, *expanded Auto mode edits*, *voice-call spoken context*, *MCP OAuth offline access*, *File/Zoom submenus*, *LaTeX in subagent replies*) and the `26` fixes belong largely to the remotely served Hub webapp/server and are not provable statically from client packages.

---

## Prior IDE Release: Antigravity IDE 2.9.0 (2026-11-25)

See [antigravity/2026-11-25_ide-2.9.0.md](antigravity/2026-11-25_ide-2.9.0.md) for highlights, or [full/antigravity/2026-11-25_ide-2.9.0.md](full/antigravity/2026-11-25_ide-2.9.0.md) for full technical details. _(All `5` files in `extensions/agy` `1.12.0 → 1.13.0` [`+146.5` KB] carry substantive edits; Code OSS `1.107.0` base frozen for a 4th consecutive release, build `2.9.0-4671306730438656`, edgedl `Last-Modified` `2026-11-29`; `darwin-arm` primary diff + `linux-x64`/`windows-x64` cross-checks.)_

### Highlights

- **Keybinding Scheme Selector, Standardized Shortcuts & Find-Shortcut Fix**: Adds `antigravity.keybindingScheme` (`"vscode"` default vs. `"agy"` Antigravity Style), `8` standardized commands (`34 → 42`), `21 → 38` dual-scheme keybindings (`+26 / −9`, rebinding VS Code Settings to `Ctrl+Alt+,` / `Cmd+Option+,` under `agy` style), scheme/native-shortcuts iframe RPCs, and removes global `Alt+Enter` / `Alt+Shift+Enter` step-accept/reject bindings.
- **Voice Dictation Host Wiring, File Attachments & Proxy/Auth Diagnostics**: Adds `HostMicServer` (`agy` CLI `mic-serve --addr 127.0.0.1:0` WebSocket `agy-mic.v1`, `MIN_AGY_VERSION="1.1.11"`, constant-time `agy-mic-token.` auth; capture & UI reside in runtime `agy` CLI/webview), Explorer/editor-tab/no-selection **Add to Antigravity Chat**, `NODE_EXTRA_CA_CERTS` / `SSL_CERT_FILE` / `NODE_USE_SYSTEM_CA` fallback propagation + loading-page **"configure server"** button, `3` auth telemetry events, `ANTIGRAVITY_CLI_LOG_DIR` CLI log reading, and first substantive `agy/dist/extension.js` edit (`SUPERCOMPLETE_ACCEPTED` / `TAB_JUMP_ACCEPTED`).
- **Unannounced Iframe Proto Expansion (`+61` Messages / `+13` Enums) & Official Notes Split**: Expands synchronized iframe protos (`1,848 → 1,909` messages, `356 → 369` enums) with `GlicActuatorFrame`, `LiveVideo` remote browser streaming/input, `agent_tools.proto` subagent management, video/image edit-region metadata, and grouped model/thinking configs (definitions only in static IDE package); across `7` improvements + `18` fixes, `4` improvements + `2` fixes are directly corroborated, voice host wiring is corroborated, `Ctrl+Alt+[` turn-navigation chord is absent statically, and webview/runtime UI items lie outside the static package.

---

## Prior Hub Release: 2.35.2 (2026-11-25, Package `Last-Modified`)

See [antigravity/2026-11-25_2.35.2.md](antigravity/2026-11-25_2.35.2.md) for highlights, or [full/antigravity/2026-11-25_2.35.2.md](full/antigravity/2026-11-25_2.35.2.md) for full technical details. _(Pure maintenance rebuild over `2.35.1`, build `2.35.2-4585983447007232`; `darwin-arm` primary diff + five-target spot-checks incl. first `darwin-x64` & `linux-arm`, Windows LS PE/CL uncovered; offline CMS certificate-chain parse only.)_

### Highlights

- **Pure Maintenance Rebuild Over `2.35.1` (Version-Only Shell & Same-Size Backend Recompile)**: Across all `1,167` extracted `app.asar` files (`20,690,656` B, byte-identical across all five targets), only `package.json` `version` changes (`2.35.1` → `2.35.2`), with `chrome-devtools-mcp` `1.12.0` unchanged (prior `2.35.0` / `2.35.1` features are not attributed to `2.35.2`). Go `language_server` recompiles at the exact same byte size (`197,343,440` B mac / `230,003,400` B linux-x64) on shared baseline `1027784732` (`cl/1029194470 → cl/1029311855`) with zero diff across RPC (`338`), flag (`225`), model (`44`), `*ToolConfig` (`65`), and CUA (`19`) inventories and zero new semantic strings; all four macOS helpers recompile at identical sizes.
- **Official Fix ("Switch models while a turn is running") Is Hub Webapp-Side and Not Provable Statically**: The sole official `v2.35.2` fix recorded in a prior `2026-11-26` snapshot (not re-opened live here) belongs to the remotely served Hub webapp UI and **cannot be proven statically from client packages**; zero unannounced package-level capabilities were detected.

---

## Prior Hub Release: 2.35.1 (2026-11-25, Package `Last-Modified`)

See [antigravity/2026-11-25_2.35.1.md](antigravity/2026-11-25_2.35.1.md) for highlights, or [full/antigravity/2026-11-25_2.35.1.md](full/antigravity/2026-11-25_2.35.1.md) for full technical details. _(Two-stage static diff `2.34.0 → 2.35.0` and `2.35.0 → 2.35.1` kept strictly separate; `darwin-arm` primary axis with `linux-x64` asar/LS CL and `windows-x64` embedded asar parity—Windows LS PE/CL and `darwin-x64` uncovered; offline CMS certificate-chain parse only.)_

### Highlights

- **`2.35.0` → `2.35.1` (Maintenance Release — No Static Footprint for Official `v2.35.1` Items)**: Across all `1,167` extracted `app.asar` files (`20,690,656` B), only `package.json` `version` changes (`2.35.0` → `2.35.1`); Go `language_server` is a same-baseline (`1027784732`) recompile (`cl/1028447422` → `cl/1029194470`, `+16.5` KB) with zero diff across RPC (`338`), flag (`225`), model (`44`), `*ToolConfig` (`65`), and CUA (`19`) inventories, and macOS helper binaries are recompiled at identical sizes. The three official `v2.35.1` changelog items recorded in a prior `2026-11-25` snapshot (*resume conversations after restart*, *auto-opening plugin panels*, *compressed diagnostic uploads*) have **zero static footprint** in either `2.35.0` or `2.35.1` packages (Hub webapp/runtime-side).
- **`2.34.0` → `2.35.0` (Prior Feature & Refactor Stage — Not Attributed to `2.35.1`)**: `2.35.0` reorganized the Electron shell `computer/` subsystem (removing `hud`/`hudAgents`/`hudState`, adding `customWindowControls.js`, `permissionGuide.js`, `idleProbe.js`, `appChannel.js`, and macOS `agy-desktop-rtc`) and rebased `language_server` (`+428` KB, `strings` `+30,776/−29,097`) with `agentapi` conversation CLI subcommands, `AgentRemoteSession` CRUD/watch/reaction RPCs, `ListPluginPermissionGrants`/`RevokePluginPermissionGrant`, `openai/openai_go` (`10,475` symbols), RPC contraction (`380 → 338`), and `enable-mcp-apps` / orchestrator / swarm flags (while *unlimited conversation history* and *conversations skill* assets have no static proof in client packages).

---

## Prior IDE Release: Antigravity IDE 2.8.0 (2026-11-19)

See [antigravity/2026-11-19_ide-2.8.0.md](antigravity/2026-11-19_ide-2.8.0.md) for highlights, or [full/antigravity/2026-11-19_ide-2.8.0.md](full/antigravity/2026-11-19_ide-2.8.0.md) for full technical details. _(All code changes concentrated in `extensions/agy` `1.11.0 → 1.12.0` [`+66.9` KB] + macOS-only MSAL native rebuilds; Code OSS `1.107.0` base frozen for a 3rd consecutive release, build `2.8.0-6733682917113856`; `darwin-arm` primary diff + `linux-x64`/`windows-x64` cross-checks.)_

### Highlights

- **Background Update Checks, Instant Startup & Anti-Downgrade Protection**: Adds periodic background update checks with a **"Restart Agent Server"** prompt, non-blocking startup deferral when a backend is already installed, and update-decision guards (`downgrade_skipped`, `same_version_rebuild`, `staged_promoted`, `check_deferred`) preventing multi-window downgrades and recovery-timeout re-downloads.
- **Remote Sign-In Port Forwarding, Auth-Code Fallback & Custom CA / Proxy Support**: Adds remote sign-in port forwarding and OOB auth-code fallback (`SwitchLoginToAuthCode` direct call targeting runtime `agy`) across `6` remote environments (`ssh-remote`, `dev-container`, `attached-container`, `cloud-shell`, `cloud-workstations`, `codespaces`), plus the `antigravity.caCertificates` setting and full custom root CA / enterprise proxy resolution.
- **Find-in-Conversation Shortcut, `+26` Bridge Schemas & Official Notes Split**: Adds `Ctrl+F` (`Cmd+F` on macOS) Agent-panel Find in Conversation forwarding and `+26` synchronized webview schemas (resolved customizations, harness steps, model catalog, content layers); `3` of `12` official `v2.8.0` items (*60s readiness timeout*, *Windows logoff recovery loop fix*, *Windows notification focus fix*) lie outside the static IDE package (in runtime `agy` CLI or webview).

---

## Prior Hub Patch: 2.32.2 (2026-11-17, Package `Last-Modified`)

See [antigravity/2026-11-17_2.32.2.md](antigravity/2026-11-17_2.32.2.md) for highlights, or [full/antigravity/2026-11-17_2.32.2.md](full/antigravity/2026-11-17_2.32.2.md) for full technical details.

### Highlights

- **Maintenance Point Build with Unchanged Desktop Shell & MCP Toolset**: Across all `1,068` extracted files (`18,668,119` B) in the Electron `44.9.1` desktop shell (`app.asar`), only the `package.json` version string changes (`2.32.1` → `2.32.2`), and bundled `chrome-devtools-mcp` `1.9.0` (`app.asar.unpacked`) has zero file changes—carrying forward all [2.32.1](antigravity/2026-11-14_2.32.1.md) and [2.32.0](antigravity/2026-11-13_2.32.0.md) features below.
- **Backend Recompile with Internal Telemetry Symbol Tweaks Only**: Recompiles the Go `language_server` (`cl/1021296516` → `cl/1022991777`) on official `darwin-arm` dual DMGs (with `linux-x64` same-build/LS spot-checks and `windows-x64` spot-checks—not a full three-platform static diff), showing zero changes across extracted UI strings, `9` `gemini-4-*` model tier strings, `376` RPC prefix matches, `189` flag pairs, or `65` `*ToolConfig` entries, and only internal telemetry CEL timeout helper and `Shutdown` closure symbol changes (static recompilation observations only; no functional bugfix or full-user rollout is claimed).

---

## Prior Hub Patch: 2.32.1 (2026-11-14)

See [antigravity/2026-11-14_2.32.1.md](antigravity/2026-11-14_2.32.1.md) for highlights, or [full/antigravity/2026-11-14_2.32.1.md](full/antigravity/2026-11-14_2.32.1.md) for full technical details.

### Highlights

- **Built-in `Gemini 4 Hydrogen` Default Model Tiers**: Added **Gemini 4 Hydrogen** (`low`, `medium`, and `high` reasoning effort tiers, e.g. `Gemini 4 Hydrogen (High)`) to the built-in default model catalog alongside the existing `Gemini 4 Argon` and `Gemini 4 Carbon` model presets.
- **Next-Day Patch Build Preserving All `2.32.0` Features**: Ships a refreshed backend build with a byte-identical Electron `44.9.1` desktop shell and bundled MCP toolset vs. `2.32.0`, carrying forward all [2.32.0](antigravity/2026-11-13_2.32.0.md) additions below.

---

## Recent Major Hub Release: 2.32.0 (2026-11-13)

See [antigravity/2026-11-13_2.32.0.md](antigravity/2026-11-13_2.32.0.md) for highlights, or [full/antigravity/2026-11-13_2.32.0.md](full/antigravity/2026-11-13_2.32.0.md) for full technical details.

### Highlights

- **Dynamic Workflows with Bundled Python Runtime**: Officially launched **Dynamic Workflows**, enabling agents to orchestrate parallel subagents and multi-step execution pipelines in Python using the standalone Python runtime bundled with the app.
- **Everforest Themes & Prompt Navigation Shortcuts**: Added **Everforest Light** and **Everforest Dark** low-contrast themes under `Settings > Appearance`, keyboard shortcuts to jump between previous and next prompts from the composer or reading view, an optional customizable **Submit Prompt** shortcut under `Settings > Shortcuts`, and fixed a `Pin Conversation` shortcut conflict with Chrome tab groups on Linux.
- **Stronger Built-in Browser Tab Protections & Compatibility**: Cross-site subframes inside agent-controlled browser tabs now load signed out (stripping cross-site credentials) and remain hidden from agent screenshots and snapshots unless explicitly allowed and targeted; extended navigation blocking to protected sign-in pages alongside payment pages; added agent notifications and download-drawer status indicators for file-type-blocked downloads; and stripped the `Electron` User-Agent token (preserving Google Sign-In compatibility) so websites no longer block the built-in browser.
- **Sign-In Fallback, Cloud GitHub Cloning & UX Refinements**: Added copyable sign-in links and one-time authorization code paste fallback when automatic browser redirects do not complete, local workspace cloning for Cloud GitHub repositories and direct PR link sign-in for remote agents, height-adaptive model selector menus with a **Refresh** button on load failure, MCP server startup error surfacing on plugin cards, and host sandbox-unavailability explanations in permission menus.
- **Desktop Process Cleanup, CJK Font Weight & Stability Fixes (13 Fixes)**: Replaced the login-shell environment reader so quitting the app cleanly terminates background `language_server` processes on `SIGTERM`, hardened settings saves against temporary file locks, and fixed CJK bold text rendering at regular weight, long-conversation scroll stalls, conversation-revert toolbar flicker, draft/queue list flattening, full-page plugin tab resets after restart, and Google Drive `@` mention sign-in—alongside flag-gated SSH remote (`--ssh-host`), desktop Computer Use, and three-layer guest webview foundations.

---

## Prior IDE Release: Antigravity IDE 2.7.0 (Release Date Unconfirmed; Built 2026-11-11)

See [antigravity/2026-11-11_ide-2.7.0.md](antigravity/2026-11-11_ide-2.7.0.md) for highlights, or [full/antigravity/2026-11-11_ide-2.7.0.md](full/antigravity/2026-11-11_ide-2.7.0.md) for full technical details. _(Release time is unconfirmed; `2026-11-11 12:46` UTC+8 in `product.json` is the build time, not the release time.)_

### Highlights

- **Sign-In Status Bar & Cross-Window Auth Sync**: Upgraded the status bar button to an authentication-aware indicator (one-click sign-in when signed out, quick status menu when signed in), added Sign In / Sign Out commands, synchronized authentication state across open IDE windows, and added Google Cloud / enterprise Terms-of-Service tracking.
- **Current-File vs. All-Files Diff Actions & Terminal Shortcuts**: Clarified inline/side-by-side diff actions as applying to the **Current File**, added standalone **Accept All Changes** and **Reject All Changes** commands across **All Files**, added new conversation, chat focus, and insert-terminal-output commands, and split `Ctrl+L` / `Ctrl+Alt+L` terminal shortcuts.
- **Expanded Agent Bridge & Cloud Workstation CLI Detection**: Expanded the webview bridge for background task management (`ManageTask`), media processing, and browser recording; automatically reuses pre-installed `/usr/bin/agy` binaries in Google Cloud Workstations and Cloud Shell, retries on local hub port collisions, and identifies Antigravity IDE in one-click feedback.

---

## Antigravity Desktop (Hub) 2.31.2 (2026-11-12)

See [antigravity/2026-11-12_2.31.2.md](antigravity/2026-11-12_2.31.2.md) for highlights, or [full/antigravity/2026-11-12_2.31.2.md](full/antigravity/2026-11-12_2.31.2.md) for full technical details.

### Highlights

- **In-Page WebMCP Tool Discovery in the Built-in Browser**: Added a Guest WebMCP bridge enabling Antigravity Hub to discover, invoke, and cancel structured tools declared directly by live web pages over HTTPS or localhost—protected by a 30s default timeout (1s–120s range), a 64 KiB output cap, zero script injection into guest pages, and automatic blocking on payment and identity-provider sites (such as Stripe, PayPal, Adyen, and Google Pay).
- **Native Multi-Agent Swarm Collaboration**: Replaced the legacy single-tool swarm template with a dedicated native Swarm toolset for managing parallel workers, posting updates to a shared message board, reading recent or mentioned messages, and waiting on or joining collaborative work.
- **Direct Remote MCP OAuth Sign-In**: Added one-step OAuth sign-in support for remote MCP servers alongside existing plugin authentication and custom local/remote MCP server configurations (`~/.gemini/config/mcp_config.json`).
- **Plan-Execute Transitions, Persistent Terminals & Notebook Execution**: Added explicit plan-mode enter/exit transitions and focus tracking, persistent terminal execution that preserves working environment and shell variables across turns (with configurable notification timeouts), and dedicated Jupyter notebook cell editing and execution tools.
- **Local DevTools Port Hardening & Safety Pre-Screening**: Tightened local filesystem permissions on the user data directory (`0700`) and active browser debugging port file (`0600`), upgraded the Electron desktop runtime, broadened Playwright Node detection in the fallback browser-tool launcher, and added a lightweight model-assisted threat pre-screener in log mode alongside the read-only tool and command allowlist.
