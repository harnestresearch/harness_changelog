# Kimi Latest Changes

English | [简体中文](../zh-CN/full/kimi.md) · [Highlight](../kimi.md) | **Full Detail**

> See [kimi/README.md](kimi/README.md) for the complete five-platform index (`mac`, `win`, `ubuntu`, `ios`, `android`) covering all 189 releases (up to `3.2.31` Desktop across `mac` and `win`, `3.2.1` on Android, and `3.1.8` on iOS; standalone Linux unreleased; intermediate desktop versions between `3.2.25` and `3.2.29` and Android `3.1.9`/`3.2.0` are not yet all cataloged in this repository—Android `3.2.1` compares strictly `3.2.0 → 3.2.1`).

## Latest Analyzed Desktop Release: 3.2.31 (2026-12-04, `mac`, `win`)

See [kimi/2026-12-04_3.2.31.md](kimi/2026-12-04_3.2.31.md) for full details. Adjacent dual-package static diff of **`3.2.30` (2026-11-30) → `3.2.31` (2026-12-04)** across official versioned macOS `arm64` (`com.moonshot.kimichat`, `3.2.30.36 → 3.2.31.39`) and Windows `x64` (PE `FileVersion` `3.2.30.39 → 3.2.31.42`) installers (shared Sentry build ID `3.2.30+d24e90d2ad → 3.2.31+9670f8df8d`; macOS Intel not sampled; Linux officially not provided; iOS/Android out of scope; not executed):

- **Unannounced `daimon` `1.0.17 → 1.0.19` Upgrade, Quota Booster & `−7.6` MB WASM Deduplication**: Embedded `daimon` advances `1.0.17 → 1.0.19` (`kernelCommit` `8faa0e168 → b48cd2aed`, `kernel-bundle.mjs` `+984,433` B, `sensitive` `74 → 77`, `permission mode` `15 → 18`; Windows `daimon-core.tar.gz` `+1.69` MB & `daimon-python.tar.gz` `+12` KB while `git`/`uv` unchanged). Adds quota booster (`subscriptionOpenBooster` `0 → 8`, IPC `kimi-agent:enable-booster`, `quota.enableBooster*`), dynamic step limits (`kimi-agent:step-limit-changed`, `stepLimitAbEligible`), BYOK disconnect banner, and `zh-CN` main-chunk `+12 / −2 / ~2` + secondary `~3` keys while retiring `TurnUsageCard` / `use-work-turn-usage`. Removes redundant `out/renderer/occt/occt-import-js.wasm` (`−7,604,031` B) inside `app.asar` on both platforms (canonical unpacked WASM unchanged; `kimi_3.2.31.dmg` `−2,585,324` B, `kimi_3.2.31.exe` `+402,208` B) and rebuilds `restic` `0.19.1` on both platforms.
- **Official `3.2.31` Release Notes Stratification**: Confirmed at string level (full-text `0 ↔ N` decoded counts mirrored on mac/win)—plugin session-reload removal (`kimiPlugin.reloadActiveSessions` `3 → 0`, `session reload …` `4 → 0`, `plugin-local-loader` updated) and manual rename title sync (`onConversationTitlesChanged` `0 → 5`, `onApprovedConversationTitle` `0 → 3/4`). Module/string corroborated—Office preview pipeline (`preview-admission` modified + new guard string, macOS default DOCX editor probe `declaresDocxEditor` `0 → 4`, `preview.largeTextTailWindow` `20 MiB` tail window, new `workbench-export-bytes` / `workbench-flush-editors-ack` IPCs, and sole dependency bump `@doc-k/embed-sdk` `0.6.1 → 0.12.0`, while SheetJS `0.20.3` `500,063` B is unchanged) and OAuth callback refactor (`oauth cancel all reason=` `1 → 2`, `Marketplace OAuth interaction` `0 → 4`, `Desktop could not deliver the marketplace OAuth result: ` `0 → 2`, plus `configureWebAuthn failed` `1 → 2`). Line-level DOCX/XLSX compatibility fixes and OAuth task-scope behavior remain unlocated statically under renderer obfuscation.
- **IPC, Archives, Modules & Signature Scope**: IPC channels expand `472 → 476` (`+4 / −0`, `180` count shifts); Electron `43.7.7` / Chromium `150.0.7871.250` unchanged; `app.asar` raw diff counts match (`920` removed / `924` added / `37` identical changed paths; normalized `814`/`815` modules differing only in preload hashes, `5` scoped-CSS hashes, and `3` split chunks); `gateway.asar` `+120,344` / `+120,352` B; `runtime/npm.asar` byte-identical; main adds `network-probe-result`, `notebook-active-protocol`, `pptx-diff-core`, `scientific-report-references`, `zip-central-directory`, and `zip-size-guard`. Signatures: macOS main binary Team ID `2J9472RW75` with `3/3` CodeDirectory SHA-256 page hashes matching (no Apple root/notarization validation); Windows installers share the same Sectigo EV chain (`北京月之暗面科技有限公司`) + RFC3161 OID (`1.3.6.1.4.1.311.3.3.1`), Authenticode PE digest not recomputed.

---

## Latest Analyzed Android Release: 3.2.1 (2026-12-04, `android`)

See [kimi/2026-12-04_android-3.2.1.md](kimi/2026-12-04_android-3.2.1.md) for full details. Strictly adjacent static diff of archived **APKPure third-party mirror** Play-split XAPKs **`3.2.0` (`versionCode` `390`, `2026-11-26_23:47:14`, VCS `42884114…`) → `3.2.1` (`versionCode` `393`, `2026-12-04_15:07:23`, VCS `027b7412421b04b908064afbddea940f97f0be91`, Google Play release `2026-12-04 15:36:09` UTC+8; US storefront `"Updated on: Dec 3, 2026"`, no official release notes; XAPK `82,009,530` B, SHA-256 `20bf6dd1…`, base `44,261,255` B [`+804,318` B], `minSdk 26` / `targetSdk 36`; identical v2 Play `12d315df…` + v3 Moonshot `ffe237c0…` certs across all 6 inner APKs; full `apksigner`/Play digest checks not performed, `x86_64` absent, Desktop/iOS out of scope, not executed)**:

- **Task Recommendation Loop & Scheduled-Task Execution Model**: Adds `3` `TriggerService` RPCs (`GetTaskRecommendation`, `ListTaskRecommendations`, `MarkTaskRecommendationsRead`), `12` `TASK_RECOMMENDATION_TYPE_*` categories, lifecycle/source enums, `AcceptedRecommendationBlock`/`AutomationExecutionBlock` chat protos, and `PageRecommendationSettings` route; expands scheduled tasks with `EXECUTION_MODE_{STRAIGHT,SUBAGENT}`, `SESSION_MODE_{KEEP_SESSION,NEW_SESSION}`, `notifyOnCompletion`, `EVERY_THREE_DAYS` + per-minute/per-hour plurals, and `{{plugin:([0-9]+)}}` template regex handling (corroborated by in-DEX `d67e4aec10 fix(widget)` commit string).
- **Widget Expansion, Minor-Mode Rest Reminder & Office Taskbar Experiment**: Adds sole manifest delta `com.moonshot.kimichat.widget.DesktopWidgetEntry` (`activity-alias`, `85 → 86`), `loadWidgetPlugin(…PluginService…)`, `/academy/widget-setup-android?embed=1`, `8` starter suggestion prompts (`widget_recommend_1..8`), and updated layouts/icons/previews; adds `youthmode.UsageSnapshot` + `MinorModeUsageInputRecord` (`TOUCH`/`MOUSE_BUTTON`/`MOUSE_WHEEL`/`KEYBOARD`/`IME`) with localized *"Time for a Break"* / *"休息一下吧"* prompts; adds `TaskbarEntryOptimizationConfig` / `TASKBAR_TYPE_{OFFICE,RECORDING}` (`"Office"` / `"办公"`) and `FileMemoryService/DeleteMemoryFile` alongside internal agent staging endpoints `dm6753-kimiapi.agent.kimi.team` and `dm6066-kimiapi.agent.kimi.team`.
- **Account/Licensing/Folio/Forge Deltas & Zero Native Rebuilds**: Adds `SecurityService/BindThirdAccount`, `SharedLoginLandingFlow$startWechatLogin`, `"oneclick"` login dialog layouts, `6` account-migration error codes, `PAYMENT_CHANNEL_ANTOM`, `LimitDecision`, Google Play Licensing check strings (`startLicenseActivity`, `ITGSA`), `FolioCommentEvent`, `13` `REASON_FORGE_*` error codes, `PUSH_PROVIDER_MTPUSH`, `AndroidVideoPostProcess`, and `ReasoningEffortChange`, while removing `VaultService/ResetDreamVault` (`memory.autoDream` / `ToggleDream`). All `4` DEX files recompile (`+406,304` B net uncompressed; `classes4.dex` `+477,528` B; DEX unique strings `118,407 → 119,134`, `+1,538 / −811`), Compose `.cvr` adds `+20 / −0` keys (`2,745 → 2,765`), `35` permissions remain unchanged, and all `24` `arm64-v8a` `.so` libraries remain byte-identical.

---

## Previous Analyzed Desktop Release: 3.2.30 (2026-11-30, `mac`, `win`)

See [kimi/2026-11-30_3.2.30.md](kimi/2026-11-30_3.2.30.md) for full details. Adjacent dual-package static diff of **`3.2.29` (2026-11-26) → `3.2.30` (2026-11-30)** across official versioned macOS `arm64` (`com.moonshot.kimichat`, `3.2.29.35 → 3.2.30.36`) and Windows `x64` (PE `FileVersion` `3.2.29.38 → 3.2.30.39`) installers (shared Sentry build ID `3.2.29+9f88ce6cda → 3.2.30+d24e90d2ad`; macOS Intel not sampled; Linux officially not provided; iOS/Android out of scope; not executed):

- **Unannounced macOS Package Slimming & Global Search History UI**: Removes `Resources/resources/runtime/tool-node/` (`121,833,600` B `bin/node` + `LICENSE`) on macOS `arm64`, cutting `kimi_3.2.30.dmg` by `−38,503,935` B (`437,268,271 → 398,764,336` B; Windows never shipped `tool-node` and changes `+123,872` B), while updating `runtime/node` (`+62` B) to unset `KIMI_DESKTOP_TOOL_NODE_OPTIONS` and `NODE_OPTIONS` when falling back to host Node. Decoded `zh-CN` locale diff (`2,862 → 2,867` leaf keys: `+6 / −1 / ~9`) adds `globalSearch.{editHistory,finishEditHistory,deleteAllHistory,markAllRead}` and `sidebar.{collapseAllProjects,expandAllProjects}`, removes `globalSearch.clearHistory`, revises `9` `globalSearch.*` strings, and adds `search-empty.svg`, `search-failed-dark.svg`, and `search-failed-light.svg`.
- **Official `3.2.30` Release Notes Stratification**: Confirmed statically (via full-text `0 → N` decoded counts)—sensitive directory guard (`protected_workspace_directory` `0 → 4` macOS / `0 → 3` Windows + `protectedRoots` `2 → 3` + `NewProjectDialog`, blocking home/system/credential/app-data folders alongside `unsafe_project_directory`). Module-level corroborated—task list/session navigation (`SessionsView`, `TaskCenterPage`, `CanvasTaskSidebar`, etc. + sidebar collapse/expand all keys; performance not statically attributable), PPT delivery/write-back (`pptx-diff-*`, `pptx-image`, `pptx-renderer.es`, `pptx-slide-render`, `WorkbenchPanel` + new `0 → 1` parent-directory workspace-boundary guard string), and remote control permissions (`RemoteControl*`, `ApprovalPrompt`, `permission-flow`). Not located—Windows installer Notepad fix (byte-identical `$PLUGINSDIR` NSIS payload, identical Windows Open-With PowerShell literals, structurally unchanged `UpgradePackageDownloader`).
- **Runtime, Archives, Kernel & Signature Scope**: Zero IPC channel additions/removals and zero `package.json` dependency changes; Electron `43.7.7` / Chromium `150.0.7871.250` unchanged; `daimon` `1.0.15 → 1.0.17` (`kernelCommit` `058e4dc16 → 8faa0e168`, `kernel-bundle.mjs` `+24,928` B; Windows `daimon-core.tar.gz` `644 → 652` files while `git`/`python`/`uv` unchanged); `gateway.asar` `+108,550` B identically on both platforms; `app.asar` diff counts match (`899` removed / `901` added / `37` identical changed paths; normalized module set `650` differing in only `5` scoped-CSS hashes); `runtime/npm.asar` byte-identical. Signatures: macOS main binary Team ID `2J9472RW75` with `3/3` CodeDirectory SHA-256 page hashes recomputed and matching (no Apple root/notarization validation); Windows installers carry the same Sectigo EV chain (`北京月之暗面科技有限公司`) + RFC3161 OID (`1.3.6.1.4.1.311.3.3.1`), Authenticode PE digest not recomputed.

---

## Earlier Analyzed Desktop Release: 3.2.29 (2026-11-26, `mac`, `win`)

See [kimi/2026-11-26_3.2.29.md](kimi/2026-11-26_3.2.29.md) for full details. Static dual-package diff of **`3.2.28` (2026-11-18) → `3.2.29` (2026-11-26)** across official versioned macOS `arm64` (`com.moonshot.kimichat`, `3.2.28.27 → 3.2.29.35`) and Windows `x64` (`PE FileVersion` `3.2.28.33 → 3.2.29.38`) installers (shared Sentry build ID `3.2.28+e69611da7c → 3.2.29+9f88ce6cda`; intermediate desktop versions after `3.2.25` are not all cataloged—`3.2.28` has no entry yet and `3.2.26`/`3.2.27` remain Windows-only `TODO` placeholders—so `3.2.25` is **not** the baseline; macOS Intel not sampled; Linux officially not provided; iOS/Android out of scope; not executed):

- **Unannounced `restic`-Backed Local File Version History (Not in Official Changelog)**: Adds `0 → 13` distinct `kimi-agent:file-history-*` IPC channels (`list`, `read-version`, `image`, `image-cancel`, `diff`, `summary`, `restore`, `status`, `changed`, `attach`, `edit-sessions-ack`, `edit-sessions-freeze`, `edit-sessions-unfreeze`), bundled `restic` `0.19.1` (`darwin-arm64/restic` `29,603,376` B / `win32-x64/restic.exe` `31,670,288` B) + `restic-bsd-2-clause.txt`, `18` new `out/main/chunks/` stems (`file-history-client`, `version-diff`, `version-summary`, `restic-resolver`, `repository-key-store`, `maintenance-scheduler`, `process-supervisor`, `lease`, `ab-gate`, etc.), `out/build-manifest.json` `flavor.features.fileHistory: true`, main-process strings (`file_history_restic`, `ResticCommandError`, `fileHistoryAbEligible`, `isFileHistoryRuntimeEnabled`), and `111` of the `113` new `zh-CN` locale keys (the other `2` are global search keys). A/B markers indicate rollout may be gated and not immediately visible to all users.
- **Official `3.2.29` Release Notes Stratification**: Confirmed statically—Markdown preview outline navigation (`obsidianToc` `0 → present` in `WorkbenchPanel` & `en-US`/`zh-CN` locales) and global search UI/interaction (`showMoreMatches`, `searchOlderConversations`, updated `GlobalSearchModal` JS + new CSS). Module-level only (not line-by-line verified)—workbench file tree (`WorkbenchFileSurface`), remote-control permission sync & full-auto approval (`preload-permission-flow.mjs`, `permission-flow*`, `RemoteControl*`, `ApprovalPrompt`), dictation post-send refill (`MessageList`, `ConversationView`), and marketplace plugin authorization expiry (`use-plugin-install-flow`, `Plugin*`). Official-only without independently located in-package targets—mobile keyboard obscuring plugin/skill list, sidebar order jumping on profile refresh, and image preview zooming wrong target (`pinch-zoom` preload removal is not cited as line-level zoom-fix evidence).
- **Runtime, Archives, Dependencies & Signature Scope**: Electron `43.7.7` / Chromium `150.0.7871.250` unchanged; `daimon` `1.0.14 → 1.0.15`; `app.asar` diff counts match on macOS and Windows (`+915 / −885 / 44`, with identical `44` changed paths; de-hashed path-set isomorphism not independently reproduced); `gateway.asar` `+6.4` MB on both platforms; `runtime/npm.asar` byte-identical; `package.json` bumps `pnpm` `9.15.0 → 12.21.0`, `@doc-k/embed-sdk` `0.5.0 → 0.6.1`, adds `geographiclib-mgrs` `1.0.7`, and removes the `pnpm` overrides/patches block. Signatures: macOS main binary Team ID `2J9472RW75` (`com.moonshot.kimichat`, `Developer ID Application`, prior report's `3/3` CodeDirectory page-hash match not recomputed here, no Apple root/notarization validation); Windows installers share the same Sectigo EV subject (`北京月之暗面科技有限公司`) with RFC3161 timestamp, Authenticode PE digest **not** recomputed, and no Sectigo root/timestamp trust validation.

---

## Earlier Analyzed Desktop Release: 3.2.25 (2026-11-05, macOS)

See [kimi/2026-11-05_3.2.25.md](kimi/2026-11-05_3.2.25.md) for full details.

### Overview

Kimi Desktop `3.2.25` unifies five subsystems inside a single Electron `43.7.7` host: (1) an embedded agent kernel (`daimon-bundle` `v1.0.6` wrapping `kimi-code` `v0.5.1` plus standalone Node.js `24.15.0`, CPython `3.12`, and `uv` toolchains), (2) five distinct MCP integration pipelines spanning cloud gateways, local `stdio`/`StreamableHTTP` servers, OAuth PKCE flows, Chromium 150's native `WebMCP` CDP domain, and Computer Use (`kimi-cu`), (3) seven Rust/Swift NAPI `.node` addons for macOS system integration, (4) a 196 MB `gateway.asar` OpenClaw messaging gateway (`kimiim-cli`), and (5) sandboxed WASM engines for LaTeX, genomics, and 3D CAD files.

### Embedded Agent Kernel & Runtime Toolchains

- **`daimon-bundle` (`v1.0.6`) & `kimi-code` (`v0.5.1`)**
  - Ships `resources/daimon-bundle/` (`kernel-bundle.mjs`) alongside an isolated runtime distribution bundling Node.js `24.15.0`, CPython `3.12`, and `uv` so local coding, shell, and Python workflows execute reproducibly without host PATH pollution.
  - Exposes core workspace primitives (`Shell`/`Bash`, file read/write/patch, glob/ripgrep search, todo/task tracking, subagent delegation, and web search/fetch) coordinated over local IPC between the Electron main process and the `daimon` daemon.
- **Bundled Companion Binaries**
  - `kimiim-cli`: CLI bridge managing multi-channel IM bot bindings and gateway lifecycle.
  - `kimi-slides`: Local presentation deck rendering and export helper.
  - `kimi-webbridge` (`~/.kimi-webbridge`): Local browser/workspace bridge daemon.
- **Desktop Claw (`gateway.asar`)**
  - Ships a standalone `196 MB` `gateway.asar` bundle derived from OpenClaw (`Desktop Claw`), routing inbound/outbound IM channel conversations and remote-control commands to local agent workspaces.

### Five-Path MCP Architecture

- **Path 1 — Cloud & Gateway MCP (`agent-gw.kimi.com`)**: Connects to Moonshot-hosted MCP connectors and remote agent tools over authenticated HTTPS/SSE streams via `agent-gw.kimi.com`.
- **Path 2 — Local & Remote User MCP Servers (`stdio` / `SSE` / `StreamableHTTP`)**: Manages user-configured MCP servers in the Electron host using `@modelcontextprotocol/sdk`, supporting JSON-RPC `initialize`, `tools/list`, `tools/call`, `resources/*`, `prompts/*`, and interactive `elicitation/create` user approval dialogs.
- **Path 3 — `MCPOAuthService`**: Implements OAuth 2.1 + PKCE authorization discovery (`.well-known/oauth-authorization-server` / `.well-known/oauth-protected-resource`), loopback/custom-scheme callback capture, secure token persistence, and automatic token refresh for remote MCP connectors.
- **Path 4 — Chromium 150 `WebMCP` CDP Integration**: Attaches to embedded `WebContents` via Chrome DevTools Protocol and enables Chromium 150's `WebMCP` domain, discovering structured tools declared by live web pages and exposing them to the active agent turn.
- **Path 5 — Computer Use MCP (`kimi-cu`)**: Exposes desktop GUI observation and input actions (`screenshot`, `click`, `double_click`, `move`, `drag`, `scroll`, `type`, `key`, `wait`) backed by native macOS screen-capture and input addons.

### Native macOS NAPI Addons & Sandboxed WASM Engines

- **7 Native `.node` Addons (Rust `napi-rs` + Swift/Objective-C Frameworks)**:
  - `kimi-darwin.node`: macOS window management, Accessibility/Screen Recording TCC permission checks, and system appearance/power hooks.
  - `kimi-screen-capture.node`: High-performance ScreenCaptureKit/CGWindowList display and window capture for Computer Use and region snipping.
  - `kimi-ocr.node`: On-device Apple Vision framework (`VNRecognizeTextRequest`) optical character recognition.
  - `kimi-scroll-input.node` & `kimi-global-input.node`: Synthetic CGEvent smooth scrolling, pointer control, keyboard injection, and global hotkey listeners.
  - `kimi-file-manager-selection.node`: Queries active Finder window paths and selected file URLs via ScriptingBridge/Accessibility so prompts can reference current Finder selections.
  - `kimi-keyboard-environment.node`: Inspects IME/input-source layout state to avoid garbled keystroke synthesis during CJK input.
- ** Embedded Domain WASM Modules**:
  - `tectonic.wasm`: Sandboxed client-side TeX/LaTeX typesetting engine compiling `.tex` artifacts directly to PDF.
  - `samtools.wasm`: In-app bioinformatics BAM/SAM/CRAM alignment inspection without external native dependencies.
  - `occt-import-js.wasm`: OpenCASCADE WebAssembly kernel importing STEP/IGES/BREP 3D CAD assemblies for interactive viewport rendering.

---

## Earlier Analyzed Android Release: 3.1.5 (2026-10-23)

See [kimi/2026-10-23_android-3.1.5.md](kimi/2026-10-23_android-3.1.5.md) for full details.

### Overview

Kimi Android `3.1.5` (`versionCode 382`) pairs mobile chat with a structured Remote Control client for desktop Kimi / Kimi Claw hosts, a ConnectRPC authentication gateway matrix (`/apiv2/kimi.gateway.*`), cross-app Kimi Claw OAuth handoff (`AuthActivity3`), and device-shielded token rotation.

### Remote Control Protocol & Media Pipeline

- **Remote Control Action Protocol (`i00.*` Package)**:
  - Implements a typed JSON command/state channel driving remote desktop workspaces across six core operations: `pick` (remote file/target selection), `read` (workspace file/state inspection), `upload` (transferring mobile files/photos into the remote session), `preview` (rendering remote artifacts/images), `release` (detaching/releasing remote control lock), and `status` (heartbeat & host availability tracking).
  - Adds `RcReadOnlyImageActivity` as a dedicated read-only surface for inspecting remote desktop screenshots and visual outputs without accidental edit mutations.
- **Real-Time Voice & Screen Media (`TRTC`)**:
  - Integrates Tencent Real-Time Communication (`TRTC`) native SDK libraries for low-latency audio/video streaming during live voice conversations and remote session supervision.

### Authentication Matrix & Session Security

- **ConnectRPC Gateway Login Matrix (`/apiv2/kimi.gateway.*`)**:
  - Consolidates mobile sign-in methods onto ConnectRPC endpoints under `/apiv2/kimi.gateway.*`, covering SMS OTP login, Chinese carrier one-click number verification SDKs, WeChat OpenSDK OAuth, and email/password or OTP sign-in.
  - Exposes `AuthActivity3` to handle incoming deep-link / intent authorization requests for **Kimi Claw** cross-app and companion gateway binding.
- **`AccountSessionManager`, MMKV Persistence & Shielded Token Refresh**:
  - Persists active credentials and user profile state in encrypted MMKV store `kimi_cache_user_info` managed by `AccountSessionManager`.
  - Executes proactive and 401-triggered token rotation via `POST /api/account.gateway.v1.AuthService/RefreshToken`, attaching device fingerprint and anti-abuse telemetry in the `X-Msh-Shield-Data` header alongside `X-Msh-Device-Id`, `X-Msh-Platform`, and `X-Msh-Version`.
