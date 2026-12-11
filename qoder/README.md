# Qoder Changelog History

English | [简体中文](../zh-CN/qoder/README.md) · **Highlight** | [Full Detail](../full/qoder/README.md)

Complete multi-platform version history covering all **67** unified releases of Qoder from `1.24.1` (2026-07-16) to `0.6.8` Desktop (2026-12-10) / `2.1.0` Android (2026-12-06) across `mac`, `win`, `ubuntu`, `ios`, and `android` (**35** Desktop/Unified releases + **32** Mobile-only releases; intermediate desktop versions `0.5.14`, `0.5.16`–`0.5.19`, `0.6.0`, `0.6.3`–`0.6.5`, and `0.6.7` [no official changelog entries] as well as intermediate Android `0.11.0` were never cataloged in this repository—Android `2.0.0` covers strictly `0.11.0 → 2.0.0`).

## Five-Platform Coverage Overview

| Platform | Distribution / Package | Tracked Releases | Version Range | Latest Version |
|---|---|---|---|---|
| `mac` | macOS (`Qoder.app` CDN & Homebrew Cask) | 35 | `0.1.0` → `0.6.8` | [0.6.8](2026-12-10_0.6.8.md) |
| `win` | Windows (`Alibaba.Qoder` Setup CDN & Winget) | 33 | `0.1.0` → `0.6.8` | [0.6.8](2026-12-10_0.6.8.md) |
| `ubuntu` | Ubuntu / Linux (`Qoder-linux-amd64.deb` & `.rpm` CDN) | 33 | `0.1.0` → `0.6.8` | [0.6.8](2026-12-10_0.6.8.md) |
| `ios` | iOS App Store (`com.qoder.mobile` & `com.qoder.app.cn`) | 27 | `1.24.1` → `1.46.0` | [1.46.0](2026-11-12_1.46.0.md) |
| `android` | Android (`com.qoder.mobile` Official APK CDN & Play) | 5 | `0.9.0` → `2.1.0` | [2.1.0](2026-12-06_2.1.0.md) |

## Desktop Version Index (`mac` / `win` / `ubuntu`, Newest → Oldest)

| Version | Platforms | Release Date | Highlights |
|---|---|---|---|
| [0.6.8](2026-12-10_0.6.8.md) | `mac`, `win`, `ubuntu` | 2026-12-10 | Official `0.6.6 → 0.6.8` static diff (skipping unannounced CDN `0.6.7`; *"PDF Editor"*; Win `.exe +13.66` MB / Linux `.deb +13.84` MB / macOS zip `−5.04` MB, SQLite `199 → 208`, preload IPC `+7/−0`): built-in **PDF Editor** in `qoder.office` (`~+15` MB/platform: `.pdf` previewer, `pdf`/`pdf-draft` views, `office-pdf` Agent SDK plugin with `20+` tools, `4` runtimes, `pdfium.wasm`/`hb-subset.wasm`, `pdf.js` + `169` cmaps, print fonts, `DOCUMENT_RENDER_*` ×10), **Prompt polishing** (`agent:cancel-prompt-polish`, `PROMPT_POLISH_*` ×7), Knowledge bases (`qoder.qmind` pinning/overview/**Feishu Drive & Wiki integration**, `qoder.knowledge.wiki` `0.1.1` Wiki & Cards/team stats), QBot (`feedback:capture-qbot-context`, cloud-computer busy/unknown codes, `10` hover atlases), Marketplace Skill folder isolation & HarmonyOS peer (`0.1.7-ohos-startup.2`, `NATIVE_PEER_*` timeouts) fixes, plus unannounced **`Qwen3.8-Omni-Flash`** (`qmodel_38o`), AES-256-GCM local credential encryption (`LOCAL_CREDENTIAL_*` ×10), Local Automation (`4` migrations, `7` codes), Windows MDM policy (`REG_SZ` + `policy.json`), 30-min deadline-capped worker monitors & `cacheInterceptorV4`, first `electronMain.js` shrink (`−245` KB), `qoder.canvas` `−7.21` MB, macOS `AoqClientSdk` `−11.18` MB & `cursor.node` `−254` KB, `Electron Framework` in-version rebuild `+1.14` MB, Agent SDK `1.0.62-alpha.30` & `qodercli` `1.1.107-hotfix.5`; Project/Issue refs, Managed SSH & SSH updates have no new string-level evidence (possibly in `0.6.7`) |
| [0.6.6](2026-12-08_0.6.6.md) | `mac`, `win`, `ubuntu` | 2026-12-08 | Official `0.6.2 → 0.6.6` static diff (skipping unannounced CDN `0.6.3`–`0.6.5`; *"Cross-Device Collaboration and an Updated Built-in Browser"*; `+1.55`–`+4.23` MB, SQLite `163 → 174`, preload IPC `+50`, error codes `+160/−24`): built-in browser platform layer (`17` IPC, `~60` `BROWSER_*` codes, `5` migrations, 90-day history/downloads) + macOS-only `browser_cookie_source.node` (`8` browsers + Keychain PBKDF/Safari), cloud task file previews (`cloud-session:artifact-chunk-read`), mobile remote device settings (`DEVICE_SETTINGS_*` ×18), cross-device Agent continuity & unaddressed replies (`agent-input-publication-cancellation`), Side Dock frosted glass (`QoderDockFrostedHostView`), Extensions sidebar & 3-state Skill controls, Word refresh recovery & remote Sites diagnostics, plus unannounced cross-platform **`5.30` MB PDFium WASM engine** (replacing `poppler`), **`MiniMax-M4`** & **`MiMo-V2.6-Pro`** + `Retiring` tag, IM/WeCom entry, Qoduck 7-part SVGs, window always-on-top/cross-display move, Issue stop-receipt protocol, `24` removed legacy Application SDK codes, Agent SDK `1.0.62-alpha.26`, `qodercli` `1.1.102-hotfix.6` (`+989/−813`), and `collab-cli` `0.1.17` GA; pinned sync & SSH reconnect weak clues only, folder conflict & billing link no new copy |
| [0.6.2](2026-12-02_0.6.2.md) | `mac`, `win`, `ubuntu` | 2026-12-02 | Official `0.6.1 → 0.6.2` static diff (*"Everyday Polish"*; hotfix footprint `+36`–`+478` KB, zero SQLite/IPC/preload-API/extension changes): Forge (Beta) fast-track low-risk delivery & `AskUserQuestion` cards (`qoder-forge-team-plugin` `0.2.6` 4 role SOPs rewritten, `−748` B), Remote SSH single-pass password caching (`Remote SSH password cache`, `passwordAttemptId`, `unverified-*` state machine), macOS Dock Liquid Glass/theme tint (`Resources/dock/cursor.node` `+54,336` B adding `DockThemeFamily`/`themeFamily`/`orbTint`/`viewDidMoveToWindow`), restricted SSH server multiplexed bootstrap (`SSH_BOOTSTRAP_PROTOCOL_INVALID`, `QODER_INPUT_<id>` heredoc, `exec sh -s`), plus unannounced `billing.open_url` passthrough with `[REDACTED]` telemetry, HTTPS-only Remote Runtime downloads (`RUNTIME_MANIFEST_INVALID`), Agent SDK `1.0.62-alpha.19` (`dist/` version literals only) & `qodercli` `1.1.96-hotfix.11` (identical `13,966` decoded strings); QBot welcome language/attachment retry, local-task terminal/RC, built-in Node MCP & divider quick settings have no new string-level evidence, Thin SSH/side-task weak clues only |
| [0.6.1](2026-12-01_0.6.1.md) | `mac`, `win`, `ubuntu` | 2026-12-01 | Official `0.5.21 → 0.6.1` static diff (skipping unannounced CDN `0.6.0`; *"QBot Cloud Companions and Forge Development Experts"*): QBot cloud companions (`/api/v1/qbot`, `50+` `QBOT_*` codes, 10 Working/Idle WebP animation sets), Forge (Beta) multi-expert workflow (`qoder-forge-team-plugin` `0.2.6` with 5 roles + 2 frontend skills, 4 SQLite migrations), Unified workspace & external Dock (removes mode switching, adds `externalDock.html` + macOS `Resources/dock/cursor.node`), Cursor import & default Response style, reorganized Settings (`+68/−36`, `Code security`), 3-state Git entry visibility, account-scoped cloud memory clear (`qoder-memory-plugin` `0.1.4`), plus unannounced `Step-5` (`jmodel`), Rust `@napi-rs/keyring`, macOS `secure_input.node`, `sites-management`, private discussions, background ANR, Agent SDK `1.0.62-alpha.14` & `qodercli` `1.1.96-hotfix.10`; 3 official fixes have indirect/weak/no string-level static evidence |
| [0.5.21](2026-11-27_0.5.21.md) | `mac`, `win`, `ubuntu` | 2026-11-27 | Official `0.5.20 → 0.5.21` static diff ("Everyday Polish"): AppHub connector sync (Streamable HTTP authorized connectors to cloud — verified via `appHubError`/`loadingSyncSources`/`streamable_http` renderer strings, `cloud-configuration:{list-apphub-items,sync-apphub-vault}`, and 2 `SDK JobToken` telemetry strings), Agent SDK `1.0.62-alpha.10` & `qodercli` `1.1.96-hotfix.9` on Electron `43.8.4` with identical `13,966`-entry worker string table; proxy-change diagnostic prompt and 4 official fixes (cloud automation editing, device clock skew, system proxy model list, Windows OpenSSH host verification) are statically unverifiable |
| [0.5.20](2026-11-25_0.5.20.md) | `mac`, `win`, `ubuntu` | 2026-11-25 | Official `0.5.18 → 0.5.20` static diff (skipping unanalyzed `0.5.19`; intermediate `0.5.14`/`0.5.16`–`0.5.18` not yet cataloged): desktop Cloud Tasks, Cross-Device Collaboration (`automationPeer.*`, peer workspace downloads, `automations.read.v1`/`manage.v1`), Local Task Recovery, Managed Device Sign-In, archive group restore/delete, extra-large text & `125%` scaling entry strings, 4 official fixes (incl. Remote Control ordering & automation disconnect retry/index, plus partial clues for plugin migration/restricted Windows), and unannounced `qodercli` `1.1.96-hotfix.8`, `knowledge.center` → `wiki`+`qmind` split, `@ali/qoder-text-sdk`, `@qoder-space/in-app-browser`, Qwen sign-in strings, and icon refresh |
| [0.5.13](2026-11-16_0.5.13.md) | `mac` | 2026-11-16 | Official macOS `arm64` static diff (`0.5.12 → 0.5.13`): `ApplicationTransport.subscribe` drain-and-recheck at the `64`-subscription limit with 30s diagnostic logging (static behavioral inference for task-switching hangs), `+6` decoded worker prompt/telemetry strings (`14,169 → 14,175`) for Bash risk self-assessment and Auto gate/blacklist/policy version, Agent SDK `1.0.60-alpha.62` & `qodercli` `1.1.86-hotfix.5.2`, `xlsx-sidecar` rebuild, and tiered notes for 5 remaining official fixes |
| [0.5.12](2026-11-14_0.5.12.md) | `mac` | 2026-11-14 | Official macOS `arm64` static diff (`0.5.11 → 0.5.12`): 4 `transcript.resume.*` session-resume validation strings (static evidence), Agent SDK `1.0.60-alpha.50` & `qodercli` `1.1.86-hotfix.5`, recompiled `qoder-office-xlsx` `xlsx-sidecar`, and separated notes on 4 official changelog items without new local static diff |
| [0.5.7](2026-11-09_0.5.7.md) | `mac`, `win`, `ubuntu` | 2026-11-09 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.5.6](2026-11-06_0.5.6.md) | `mac`, `win`, `ubuntu` | 2026-11-06 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.5.5](2026-11-05_0.5.5.md) | `mac`, `win`, `ubuntu` | 2026-11-05 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.5.3](2026-11-02_0.5.3.md) | `mac`, `win`, `ubuntu` | 2026-11-02 | Standalone agentic workbench with Git Worktrees, Plan/Experts workflows, Repo Wiki & QMind notebooks, full-stack Qoder Sites (DB/Functions/Storage), USB iOS & Android Phone Use automation, Computer/Browser Use with recording, and WeCom/DingTalk channels |
| [0.5.2](2026-11-02_0.5.2.md) | `mac`, `win`, `ubuntu` | 2026-11-02 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.5.1](2026-10-30_0.5.1.md) | `mac`, `win`, `ubuntu` | 2026-10-30 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.4.11](2026-10-23_0.4.11.md) | `mac`, `win`, `ubuntu` | 2026-10-23 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.4.9](2026-10-22_0.4.9.md) | `mac`, `win`, `ubuntu` | 2026-10-22 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.4.8](2026-10-14_0.4.8.md) | `mac`, `win`, `ubuntu` | 2026-10-14 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.4.7](2026-10-14_0.4.7.md) | `mac`, `win`, `ubuntu` | 2026-10-14 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.4.4](2026-10-10_0.4.4.md) | `mac`, `win`, `ubuntu` | 2026-10-10 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.4.3](2026-09-24_0.4.3.md) | `mac`, `win`, `ubuntu` | 2026-09-24 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.4.2](2026-09-24_0.4.2.md) | `mac`, `win`, `ubuntu` | 2026-09-24 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.4.1](2026-09-23_0.4.1.md) | `mac`, `win`, `ubuntu` | 2026-09-23 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.3.4](2026-09-18_0.3.4.md) | `mac`, `win`, `ubuntu` | 2026-09-18 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.3.3](2026-09-18_0.3.3.md) | `mac`, `win`, `ubuntu` | 2026-09-18 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.2.5](2026-09-12_0.2.5.md) | `mac`, `win`, `ubuntu` | 2026-09-12 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.2.3](2026-09-10_0.2.3.md) | `mac`, `win`, `ubuntu` | 2026-09-10 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.2.2](2026-09-09_0.2.2.md) | `mac`, `win`, `ubuntu` | 2026-09-09 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.2.1](2026-09-08_0.2.1.md) | `mac`, `win`, `ubuntu` | 2026-09-08 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.1.8](2026-09-05_0.1.8.md) | `mac`, `win`, `ubuntu` | 2026-09-05 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.1.6](2026-09-03_0.1.6.md) | `mac`, `win`, `ubuntu` | 2026-09-03 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.1.4](2026-09-01_0.1.4.md) | `mac`, `win`, `ubuntu` | 2026-09-01 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.1.3](2026-08-31_0.1.3.md) | `mac`, `win`, `ubuntu` | 2026-08-31 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.1.2](2026-08-28_0.1.2.md) | `mac`, `win`, `ubuntu` | 2026-08-28 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.1.1](2026-08-27_0.1.1.md) | `mac`, `win`, `ubuntu` | 2026-08-27 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |
| [0.1.0](2026-08-27_0.1.0.md) | `mac`, `win`, `ubuntu` | 2026-08-27 | `TODO` (`mac`, `win`, `ubuntu`) — _highlights pending_ |

## Mobile Version Index (`ios` / `android`, Newest → Oldest)

| Version | Platforms | Release Date | Highlights |
|---|---|---|---|
| [2.1.0](2026-12-06_2.1.0.md) | `android` | 2026-12-06 | Official rolling-CDN adjacent static diff (`2.0.1` (`76`) → `2.1.0` (`78`), skipping `77`; official mobile changelog still stops at `0.11.0`, Play displays `"Updated on Dec 5, 2026"` with no version number): polish/instrumentation build with zero UI copy or API changes; sole manifest change adds `com.google.android.gms.permission.AD_ID` (`27 → 28`); adds QBot workspace binding telemetry (`workspace_binding`), generation-gated SSE sweep & cloud-pull recovery (`sse_connection_sweep`/`cloud_pull`/`session_snapshot`), age-based catalog/device/credit-campaign caching & `CloudCreditsSubmitTracker`, credential-epoch device-bind latch (`BindLatch`), voice & Home composer/popup telemetry, foreground QBot follow-up suppression (`followup_skipped`), `audit_org_source`/`userinfo_fallback`, `DateTaskListPinnedState(automation=)`, `hand2`/`shield-alert-line` icon glyphs, and `gloaming` theme tokens |
| [2.0.1](2026-12-01_2.0.1.md) | `android` | 2026-12-01 | Official rolling-CDN adjacent static diff (`2.0.0` (`75`) → `2.0.1` (`76`); no official `2.0.1` mobile changelog or Play listing yet): QBot paid confirmation & initialization billing gate (`/api/v1/qbot/paid-confirmation`, `QbotPaidConfirmation`/`QbotInitializationBillingResponse`, `qbot_billing_battery.svg`), bot creation limit (`bot_limit`), one-time notification opt-in prompt & `messageI18n`/`lastMessagePreviewI18n`, non-destructive deletion copy (splitting last-bot cloud-computer release warning + `"Delete anyway"`), access-scope copy shifted to `"default cloud environment"`, and home-return hint / loading indicator / `allowCloudArtifactExemption` / `LOCALE_CHANGED` |
| [2.0.0](2026-11-27_2.0.0.md) | `android` | 2026-11-27 | Official rolling-CDN static diff (`0.11.0` (`73`) → `2.0.0` (`75`); intermediate `0.11.0` never cataloged; no official `2.0.0` mobile changelog or Play listing yet): QBot assistant (`features/qbot`, `31` `/api/v1/qbot*` paths, `335` `qbot.*` keys, dual-mode drawer, `artifact_file_icons.ttf`, Figma connector SVGs), `android.permission.USE_BIOMETRIC` & `device_management.remote_control.*` authorization/keep-awake copy, and QBot schedule/automation-run endpoints |
| [0.10.0](2026-11-15_0.10.0.md) | `android` | 2026-11-15 | Cross-channel static diff (`0.9.0` (`67`) → `0.10.0` (`70`)): expanded `features/credits` Benefits Center models & `qoder_web_fetch.js` bridge, `ModelManagementValue` & thinking-effort/context UI copy (with preview/simulation strings), streamlined homepage/drawer copy, and `OtlpTelemetryClient` technical batch API |
| [1.46.0](2026-11-12_1.46.0.md) | `ios` | 2026-11-12 | `TODO` (`ios`) — _highlights pending_ |
| [1.45.1](2026-11-11_1.45.1.md) | `ios` | 2026-11-11 | `TODO` (`ios`) — _highlights pending_ |
| [1.45.0](2026-11-09_1.45.0.md) | `ios` | 2026-11-09 | `TODO` (`ios`) — _highlights pending_ |
| [0.9.0](2026-11-08_0.9.0.md) | `android` | 2026-11-08 | `TODO` (`android`) — _highlights pending_ |
| [1.44.0](2026-11-03_1.44.0.md) | `ios` | 2026-11-03 | `TODO` (`ios`) — _highlights pending_ |
| [1.43.1](2026-10-31_1.43.1.md) | `ios` | 2026-10-31 | `TODO` (`ios`) — _highlights pending_ |
| [1.43.0](2026-10-29_1.43.0.md) | `ios` | 2026-10-29 | `TODO` (`ios`) — _highlights pending_ |
| [1.42.1](2026-10-24_1.42.1.md) | `ios` | 2026-10-24 | `TODO` (`ios`) — _highlights pending_ |
| [1.42.0](2026-10-21_1.42.0.md) | `ios` | 2026-10-21 | `TODO` (`ios`) — _highlights pending_ |
| [1.41.0](2026-10-15_1.41.0.md) | `ios` | 2026-10-15 | `TODO` (`ios`) — _highlights pending_ |
| [1.40.0](2026-09-30_1.40.0.md) | `ios` | 2026-09-30 | `TODO` (`ios`) — _highlights pending_ |
| [1.39.0](2026-09-27_1.39.0.md) | `ios` | 2026-09-27 | `TODO` (`ios`) — _highlights pending_ |
| [1.38.0](2026-09-20_1.38.0.md) | `ios` | 2026-09-20 | `TODO` (`ios`) — _highlights pending_ |
| [1.37.0](2026-09-18_1.37.0.md) | `ios` | 2026-09-18 | `TODO` (`ios`) — _highlights pending_ |
| [1.36.0](2026-09-10_1.36.0.md) | `ios` | 2026-09-10 | `TODO` (`ios`) — _highlights pending_ |
| [1.35.0](2026-09-08_1.35.0.md) | `ios` | 2026-09-08 | `TODO` (`ios`) — _highlights pending_ |
| [1.34.0](2026-09-05_1.34.0.md) | `ios` | 2026-09-05 | `TODO` (`ios`) — _highlights pending_ |
| [1.33.0](2026-08-29_1.33.0.md) | `ios` | 2026-08-29 | `TODO` (`ios`) — _highlights pending_ |
| [1.32.0](2026-08-25_1.32.0.md) | `ios` | 2026-08-25 | `TODO` (`ios`) — _highlights pending_ |
| [1.31.0](2026-08-22_1.31.0.md) | `ios` | 2026-08-22 | `TODO` (`ios`) — _highlights pending_ |
| [1.30.0](2026-08-17_1.30.0.md) | `ios` | 2026-08-17 | `TODO` (`ios`) — _highlights pending_ |
| [1.29.0](2026-08-09_1.29.0.md) | `ios` | 2026-08-09 | `TODO` (`ios`) — _highlights pending_ |
| [1.28.0](2026-08-05_1.28.0.md) | `ios` | 2026-08-05 | `TODO` (`ios`) — _highlights pending_ |
| [1.27.0](2026-08-03_1.27.0.md) | `ios` | 2026-08-03 | `TODO` (`ios`) — _highlights pending_ |
| [1.26.0](2026-07-31_1.26.0.md) | `ios` | 2026-07-31 | `TODO` (`ios`) — _highlights pending_ |
| [1.25.2](2026-07-25_1.25.2.md) | `ios` | 2026-07-25 | `TODO` (`ios`) — _highlights pending_ |
| [1.25.1](2026-07-24_1.25.1.md) | `ios` | 2026-07-24 | `TODO` (`ios`) — _highlights pending_ |
| [1.24.1](2026-07-16_1.24.1.md) | `ios` | 2026-07-16 | `TODO` (`ios`) — _highlights pending_ |
