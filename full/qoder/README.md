# Qoder Changelog History

English | [简体中文](../../zh-CN/full/qoder/README.md) · [Highlight](../../qoder/README.md) | **Full Detail**

Complete multi-platform version history covering all **65** unified releases of Qoder from `1.24.1` (2026-07-16) to `0.6.2` Desktop (2026-12-02) / `2.1.0` Android (2026-12-06) across `mac`, `win`, `ubuntu`, `ios`, and `android` (**33** Desktop/Unified releases + **32** Mobile-only releases; intermediate desktop versions `0.5.14`, `0.5.16`–`0.5.19`, and `0.6.0` [no official changelog entry] as well as intermediate Android `0.11.0` were never cataloged in this repository—Android `2.0.0` covers strictly `0.11.0 → 2.0.0`).

## Five-Platform Coverage Overview

| Platform | Distribution / Package | Tracked Releases | Version Range | Latest Version |
|---|---|---|---|---|
| `mac` | macOS (`Qoder.app` CDN & Homebrew Cask) | 33 | `0.1.0` → `0.6.2` | [0.6.2](2026-12-02_0.6.2.md) |
| `win` | Windows (`Alibaba.Qoder` Setup CDN & Winget) | 31 | `0.1.0` → `0.6.2` | [0.6.2](2026-12-02_0.6.2.md) |
| `ubuntu` | Ubuntu / Linux (`Qoder-linux-amd64.deb` & `.rpm` CDN) | 31 | `0.1.0` → `0.6.2` | [0.6.2](2026-12-02_0.6.2.md) |
| `ios` | iOS App Store (`com.qoder.mobile` & `com.qoder.app.cn`) | 27 | `1.24.1` → `1.46.0` | [1.46.0](2026-11-12_1.46.0.md) |
| `android` | Android (`com.qoder.mobile` Official APK CDN & Play) | 5 | `0.9.0` → `2.1.0` | [2.1.0](2026-12-06_2.1.0.md) |

## Desktop Version Index (`mac` / `win` / `ubuntu`, Newest → Oldest)

| Version | Platforms | Release Date | Key Changes |
|---|---|---|---|
| [0.6.2](2026-12-02_0.6.2.md) | `mac`, `win`, `ubuntu` | 2026-12-02 | Official `0.6.1 → 0.6.2` static diff (Electron `43.8.4`, commit `8f86161f553848381244565b31db4ea6983fa8ca`, *"Everyday Polish"*): `app.asar` `+46,966`/`+47,066`/`+46,969` B (`electronMain.js` `+18,154` B), zero SQLite (`163`)/IPC (`207`)/preload-API (`8`)/extension (`13`)/`qoder-text` (`842` keys, rev `7 → 8`) changes; `qoder-forge-team-plugin 0.2.6` swapped across all 3 platforms (`−748` B, 4 role SOPs rewritten + `AskUserQuestion`), `qoder-office-xlsx` macOS/Windows only; macOS `Resources/dock/cursor.node` `+54,336` B (`DockThemeFamily`/`themeFamily`/`orbTint`/`viewDidMoveToWindow`) + `externalDock.html` `data-surface="external-dock"`; Remote SSH password cache (`onPasswordCacheEvent`/`passwordAttemptId`/`unverified-*`) & restricted SSH bootstrap (`SSH_BOOTSTRAP_PROTOCOL_INVALID`/`QODER_INPUT_<id>`/`exec sh -s`); unannounced `billing.open_url` passthrough (`[REDACTED]` URL telemetry), HTTPS-only Remote Runtime (`RUNTIME_MANIFEST_INVALID`, exit `38 → 45`), Agent SDK `1.0.62-alpha.14 → alpha.19` (`dist/` literals only) & `qodercli` `1.1.96-hotfix.11` (`−16,233` B from `_$d1 → _$d` + key `8ZQMflORp0so`, `13,966 === 13,966` decoded strings); remaining fixes/QBot welcome statically unconfirmed |
| [0.6.1](2026-12-01_0.6.1.md) | `mac`, `win`, `ubuntu` | 2026-12-01 | Official `0.5.21 → 0.6.1` static diff (Electron `43.8.4`, commit `dcbbc677cd532225beb7e21b7a678692a9632b8f`, skipping unannounced CDN `0.6.0`): `app.asar` `+18.03`/`+19.42`/`+23.84` MB (renderer assets `+16.28` MB + Rust `@napi-rs/keyring` in `out/main/chunks/`, Linux bundling `gnu`+`musl` `+6.34` MB), `+38/−1` preload IPC, `+11` SQLite migrations (`152 → 163`), QBot (`/api/v1/qbot`, `50+` `QBOT_*` codes, 10 WebP sets), Forge (`qoder-forge-team-plugin` `0.2.6`, `35+` codes), Unified workspace & macOS `Resources/dock/cursor.node` + `secure_input.node`, Cursor migration (`ItemTable`), Response style, Settings `+68/−36` & 3-state Git visibility, `qoder-memory-plugin` `0.1.4` (`/api/v1/memories/delete`), unannounced `Step-5` (`jmodel`), `ApplicationSdk`, `collaboration-cli` `0.1.17-beta.4`, `qoder.sites` `sites-management`, background ANR, Agent SDK `1.0.62-alpha.14`, `qodercli` `1.1.96-hotfix.10` (`+1/−1` Skill prompt-injection hardening); 3 official fixes statically unconfirmed |
| [0.5.21](2026-11-27_0.5.21.md) | `mac`, `win`, `ubuntu` | 2026-11-27 | Official `0.5.20 → 0.5.21` static diff (Electron `43.8.4`, commit `eb36b7b303185facdb2ef70f0eaf9f8199b2c413`): renderer `appHubError`/`loadingSyncSources`/`streamable_http`, main `cloud-configuration:{list-apphub-items,sync-apphub-vault}` + 2 `SDK JobToken` telemetry strings, Agent SDK `1.0.62-alpha.9 → alpha.10`, `qoderCliVersion` `1.1.96-hotfix.8 → hotfix.9`, identical `13,966`-entry worker string table (`+0 / −0`); static report notes `app.asar` `+13,300` B (`electronMain.js` `+9,814` B) & `context-plugin`/`office-xlsx` swaps; proxy diagnostic prompt and 4 official fixes statically unverifiable |
| [0.5.20](2026-11-25_0.5.20.md) | `mac`, `win`, `ubuntu` | 2026-11-25 | Official `0.5.18 → 0.5.20` static diff (Electron `43.8.4`; skipping unanalyzed `0.5.19`; intermediate `0.5.14`/`0.5.16`–`0.5.18` not yet cataloged): `14` `cloud-session:*` IPC channels + expanded `automations.*` IPC & `+6` `AUTOMATION_TASK_*` codes (`2 → 8`), `19` `automationPeer.*` keys + `automations.read.v1`/`manage.v1` + `file-transfer.cjs`, `chat-session-recovery:*` + `20261119-00-chat-session-restart-resumption.sql`, `auth.deviceAccountBlocked.*` + `"Enterprise VPC sign-in"`, archive group UI & `fontSizeExtraLarge`/`uiScaleExtraLarge`, `20261121-00`/`01` automation migrations & `20261123-01-async-question-order-clock`, `qodercli` `1.1.86-hotfix.19 → 1.1.96-hotfix.8` (`−826,457` B), Agent SDK `1.0.62-alpha.2 → alpha.9`, `qoder.knowledge.center` → `wiki`+`qmind` split, `@ali/qoder-text-sdk` `0.5.2`, `@qoder-space/in-app-browser`, and unannounced Qwen/`statusline`/icon changes |
| [0.5.13](2026-11-16_0.5.13.md) | `mac` | 2026-11-16 | Official macOS `arm64` static diff (`0.5.12 → 0.5.13`, Electron `43.8.4`): `ApplicationTransport.subscribe` (`Dta6yTTQ.js` → `BHeyMntc.js`) awaits `releaseRequested` releases at the unchanged `64`-subscription cap with 30s `"Application subscription limit reached"` diagnostics, worker strings `14,169 → 14,175` (`+6` Bash risk / Auto gate / blacklist / policy-version prompt & telemetry strings), Agent SDK `1.0.60-alpha.50 → 1.0.60-alpha.62`, `qodercli` `1.1.86-hotfix.5 → 1.1.86-hotfix.5.2`, `qoder-office-xlsx` `xlsx-sidecar` rebuild, and tiered stratification for 5 remaining official fix notes |
| [0.5.12](2026-11-14_0.5.12.md) | `mac` | 2026-11-14 | Official macOS `arm64` static diff (`0.5.11 → 0.5.12`, Electron `43.8.4`): Agent SDK `1.0.60-alpha.36 → 1.0.60-alpha.50`, `qodercli` `1.1.86-hotfix.4 → 1.1.86-hotfix.5`, 4 new `transcript.resume.*` decoded worker strings, `qoder-office-xlsx` `xlsx-sidecar` rebuild, byte-identical renderer, and separated comparison for 4 official changelog items |
| [0.5.7](2026-11-09_0.5.7.md) | `mac`, `win`, `ubuntu` | 2026-11-09 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.5.6](2026-11-06_0.5.6.md) | `mac`, `win`, `ubuntu` | 2026-11-06 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.5.5](2026-11-05_0.5.5.md) | `mac`, `win`, `ubuntu` | 2026-11-05 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.5.3](2026-11-02_0.5.3.md) | `mac`, `win`, `ubuntu` | 2026-11-02 | `Qoder.app` `0.5.3` (`@qoder-ai/qoder-agent-sdk@1.0.59-alpha.9` / `qodercli` `1.1.79-hotfix.11`, wire `1.5.0`, MCP SDK `2.0.0`+`1.30.0`): 35+ core tools + 4 MCP channels (`qoder-context` `mtree`+`rg`, `repowiki` 14 + `qoder-qmind` 15, `qoder.phone-use` 50 `ios_*`/`android_*`/`mobile_*` tools, `qoder_sites` 33 tools, `event-stream` CUA bridge) |
| [0.5.2](2026-11-02_0.5.2.md) | `mac`, `win`, `ubuntu` | 2026-11-02 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.5.1](2026-10-30_0.5.1.md) | `mac`, `win`, `ubuntu` | 2026-10-30 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.4.11](2026-10-23_0.4.11.md) | `mac`, `win`, `ubuntu` | 2026-10-23 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.4.9](2026-10-22_0.4.9.md) | `mac`, `win`, `ubuntu` | 2026-10-22 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.4.8](2026-10-14_0.4.8.md) | `mac`, `win`, `ubuntu` | 2026-10-14 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.4.7](2026-10-14_0.4.7.md) | `mac`, `win`, `ubuntu` | 2026-10-14 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.4.4](2026-10-10_0.4.4.md) | `mac`, `win`, `ubuntu` | 2026-10-10 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.4.3](2026-09-24_0.4.3.md) | `mac`, `win`, `ubuntu` | 2026-09-24 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.4.2](2026-09-24_0.4.2.md) | `mac`, `win`, `ubuntu` | 2026-09-24 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.4.1](2026-09-23_0.4.1.md) | `mac`, `win`, `ubuntu` | 2026-09-23 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.3.4](2026-09-18_0.3.4.md) | `mac`, `win`, `ubuntu` | 2026-09-18 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.3.3](2026-09-18_0.3.3.md) | `mac`, `win`, `ubuntu` | 2026-09-18 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.2.5](2026-09-12_0.2.5.md) | `mac`, `win`, `ubuntu` | 2026-09-12 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.2.3](2026-09-10_0.2.3.md) | `mac`, `win`, `ubuntu` | 2026-09-10 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.2.2](2026-09-09_0.2.2.md) | `mac`, `win`, `ubuntu` | 2026-09-09 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.2.1](2026-09-08_0.2.1.md) | `mac`, `win`, `ubuntu` | 2026-09-08 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.1.8](2026-09-05_0.1.8.md) | `mac`, `win`, `ubuntu` | 2026-09-05 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.1.6](2026-09-03_0.1.6.md) | `mac`, `win`, `ubuntu` | 2026-09-03 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.1.4](2026-09-01_0.1.4.md) | `mac`, `win`, `ubuntu` | 2026-09-01 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.1.3](2026-08-31_0.1.3.md) | `mac`, `win`, `ubuntu` | 2026-08-31 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.1.2](2026-08-28_0.1.2.md) | `mac`, `win`, `ubuntu` | 2026-08-28 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.1.1](2026-08-27_0.1.1.md) | `mac`, `win`, `ubuntu` | 2026-08-27 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |
| [0.1.0](2026-08-27_0.1.0.md) | `mac`, `win`, `ubuntu` | 2026-08-27 | `TODO` (`mac`, `win`, `ubuntu`) — _detailed diff pending_ |

## Mobile Version Index (`ios` / `android`, Newest → Oldest)

| Version | Platforms | Release Date | Key Changes |
|---|---|---|---|
| [2.1.0](2026-12-06_2.1.0.md) | `android` | 2026-12-06 | Official rolling-CDN adjacent static diff (`2.0.1` (`versionCode` `76`) → `2.1.0` (`versionCode` `78`, `+13,673` B, skips `77`, `gitCommit=cb91eb22f3bde5ffe8f7be512b9358def496273e`, R8 `pg-map-id` `63cf389 → 567e00c`); mobile changelog stops at `0.11.0`, Play shows `"Updated on Dec 5, 2026"` with no version string): archive `1,255 → 1,255` (`11` modified, zero dynamic-content/`resources.arsc` copy changes, `/api/` `104 === 104`, `features/qbot` `134 === 134`), sole manifest addition `com.google.android.gms.permission.AD_ID` (`<uses-permission>` `27 → 28`), DEX union `19,320 → 19,342` classes / `+234 / −158` strings (zero regressions): `workspace_binding` (`LO0/` `108 → 109`), `sseConnectionSweepGate`/`sse_connection_sweep`/`cloud_pull`/`session_snapshot`, `cloud_environment_catalog`/`remote_device_directory_reused`/`CreditCampaign list_{coalesced,reused}`/`CloudCreditsSubmitTracker`, `BindLatch`, voice & Home UI telemetry, `followup_skipped reason=covered_by_foreground`, `audit_org_source`/`userinfo_fallback`, `DateTaskListPinnedState(automation=)`, `qoder_icon_font.ttf` `+2` glyphs (`hand2` `U+E69B`, `shield-alert-line` `U+E699`), and `gloaming*` theme tokens |
| [2.0.1](2026-12-01_2.0.1.md) | `android` | 2026-12-01 | Official rolling-CDN adjacent static diff (`2.0.0` (`versionCode` `75`) → `2.0.1` (`versionCode` `76`, `+40,209` B, `gitCommit=3e721b3fda3ca6b03361de59efead6df3c61089c`, R8 `pg-map-id` `fd07aaa → 63cf389`); mobile changelog and Play remain at `0.11.0`): `/api/v1/qbot/paid-confirmation` (`31 → 32`), +4 `features/qbot` DTO/adapter classes (`130 → 134`), initialization billing gate + `qbot_billing_battery.svg`, `QbotBotCount` (`max_bots`/`bot_limit`), `qbot_notification_hint` + `messageI18n`/`lastMessagePreviewI18n`, rewritten `qbot.settings_delete_message` (+ `settings_delete_last_bot_message` / `Delete anyway`) & `qbot.settings_allowed` (`default cloud environment`), `ic_qbot_activity_loading.xml`, `allowCloudArtifactExemption`, `<command-name>` regex, and `LOCALE_CHANGED` (2-byte manifest diff, DEX union `+358 / −186`, zero regressions) |
| [2.0.0](2026-11-27_2.0.0.md) | `android` | 2026-11-27 | Official rolling-CDN static diff (`0.11.0` (`versionCode` `73`) → `2.0.0` (`versionCode` `75`, `+11,590,803` B, `gitCommit=f42c8de801f896f74d4ba3db746ce59427f70bdb`); intermediate `0.11.0` never cataloged; mobile changelog stops at `0.11.0` and Play still serves `0.11.0`): `31` `/api/v1/qbot*` DEX paths (`0 → 31`), `335` `qbot.*` keys (`2,220 → 2,572`), `features/qbot` + `QBOT_*` event codes, `/signed-artifact-download`, `android.permission.USE_BIOMETRIC` + `device_management.remote_control.*`, Figma connector SVGs, `artifact_file_icons.ttf`, dual-mode drawer & `qbot_*` assets (`streamable_http` absent in `2.0.0` DEX) |
| [0.10.0](2026-11-15_0.10.0.md) | `android` | 2026-11-15 | Cross-channel static diff (`0.9.0` (`versionCode` `67` APKPure Play XAPK) → `0.10.0` (`versionCode` `70` official universal APK)): +11 `features/credits` campaign/reward models & `assets/qoder_web_fetch.js`, `ModelManagementValue` + 23 `composer.model_management.*` keys (including preview/simulate strings), homepage/drawer/Remote Control copy (`+79 / -3` keys), and `OtlpTelemetryClient.exportTechnicalBatch` / `TechnicalSnapshot` / `recordScrollWindow` |
| [1.46.0](2026-11-12_1.46.0.md) | `ios` | 2026-11-12 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.45.1](2026-11-11_1.45.1.md) | `ios` | 2026-11-11 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.45.0](2026-11-09_1.45.0.md) | `ios` | 2026-11-09 | `TODO` (`ios`) — _detailed diff pending_ |
| [0.9.0](2026-11-08_0.9.0.md) | `android` | 2026-11-08 | `TODO` (`android`) — _detailed diff pending_ |
| [1.44.0](2026-11-03_1.44.0.md) | `ios` | 2026-11-03 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.43.1](2026-10-31_1.43.1.md) | `ios` | 2026-10-31 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.43.0](2026-10-29_1.43.0.md) | `ios` | 2026-10-29 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.42.1](2026-10-24_1.42.1.md) | `ios` | 2026-10-24 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.42.0](2026-10-21_1.42.0.md) | `ios` | 2026-10-21 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.41.0](2026-10-15_1.41.0.md) | `ios` | 2026-10-15 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.40.0](2026-09-30_1.40.0.md) | `ios` | 2026-09-30 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.39.0](2026-09-27_1.39.0.md) | `ios` | 2026-09-27 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.38.0](2026-09-20_1.38.0.md) | `ios` | 2026-09-20 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.37.0](2026-09-18_1.37.0.md) | `ios` | 2026-09-18 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.36.0](2026-09-10_1.36.0.md) | `ios` | 2026-09-10 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.35.0](2026-09-08_1.35.0.md) | `ios` | 2026-09-08 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.34.0](2026-09-05_1.34.0.md) | `ios` | 2026-09-05 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.33.0](2026-08-29_1.33.0.md) | `ios` | 2026-08-29 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.32.0](2026-08-25_1.32.0.md) | `ios` | 2026-08-25 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.31.0](2026-08-22_1.31.0.md) | `ios` | 2026-08-22 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.30.0](2026-08-17_1.30.0.md) | `ios` | 2026-08-17 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.29.0](2026-08-09_1.29.0.md) | `ios` | 2026-08-09 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.28.0](2026-08-05_1.28.0.md) | `ios` | 2026-08-05 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.27.0](2026-08-03_1.27.0.md) | `ios` | 2026-08-03 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.26.0](2026-07-31_1.26.0.md) | `ios` | 2026-07-31 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.25.2](2026-07-25_1.25.2.md) | `ios` | 2026-07-25 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.25.1](2026-07-24_1.25.1.md) | `ios` | 2026-07-24 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.24.1](2026-07-16_1.24.1.md) | `ios` | 2026-07-16 | `TODO` (`ios`) — _detailed diff pending_ |
