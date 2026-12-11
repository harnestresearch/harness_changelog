# Kimi Changelog History

English | [简体中文](../../zh-CN/full/kimi/README.md) · [Highlight](../../kimi/README.md) | **Full Detail**

Complete multi-platform version history covering all **190** unified releases of Kimi from `1.10.1` (2024-09-01) to `3.2.33` Desktop (2026-12-10) / `android-3.2.1` Android (2026-12-04) across `mac`, `win`, `ubuntu`, `ios`, and `android` (**92** Desktop/Unified releases + **98** Mobile-only releases; intermediate desktop versions between `3.2.25` and `3.2.29`, `3.2.32`, and Android `3.1.9`/`3.2.0` are not yet all cataloged or analyzed—`3.2.28`, `3.2.32`, and Android `3.2.0` have no standalone entries yet, and `3.2.26`/`3.2.27` remain Windows-only `TODO` placeholders).

## Five-Platform Coverage Overview

| Platform | Distribution / Package | Tracked Releases | Version Range | Latest Version |
|---|---|---|---|---|
| `mac` | macOS (`Kimi.app` Moonshot CDN & Homebrew Cask) | 68 | `2.0.4` → `3.2.33` | [3.2.33](2026-12-10_3.2.33.md) |
| `win` | Windows (`MoonshotAI.Kimi` Setup CDN & Winget) | 86 | `2.0.2` → `3.2.33` | [3.2.33](2026-12-10_3.2.33.md) |
| `ubuntu` | Standalone Kimi Linux Client | 0 | _No standalone release yet_ | — |
| `ios` | iOS App Store (`com.moonshot.kimichat`) | 122 | `1.10.1` → `3.1.8` | [3.1.8](2026-08-11_3.1.8.md) |
| `android` | Android (`com.moonshot.kimichat` Moonshot APK CDN & Stores) | 36 | `2.3.1` → `android-3.2.1` | [android-3.2.1](2026-12-04_android-3.2.1.md) |

## Desktop & Unified Version Index (`mac` / `win` / `ubuntu`, Newest → Oldest)

| Version | Platforms | Release Date | Key Changes |
|---|---|---|---|
| [3.2.33](2026-12-10_3.2.33.md) | `mac`, `win` | 2026-12-10 | `3.2.31 → 3.2.33` macOS `arm64` + Windows `x64` static diff (folding CDN-confirmed `3.2.32`; Sentry `3.2.31+9670f8df8d → 3.2.33+a2e66150e7`; Electron `43.7.7` / Chromium `150.0.7871.250` unchanged; `daimon` `1.0.19 → 1.0.22` [`kernelCommit` `b48cd2aed → ed8d874bb`, `+3.8` KB `kernel-bundle.mjs`, `cpython-3.12.16+20261208`]; IPC `841 → 842` [`+6/−5`]; `2` dep changes `@doc-k/embed-sdk` `0.12.0 → 0.13.0` & vendored `@kimi-ascii/runtime`; `gateway.asar` `+1.8` MB; `app.asar` `−924/+1,070/37`; `zh-CN` `+41/−88/~0`): confirmed DOCX editing/auto-save/revisions/history-restore (`16` `preview.*` keys, `5` review-view keys removed, ObjC `readApplication` `editors` mode), module-level HTML source-view/pagination/workbench toolbar (`150` new file-type SVGs), unlocated `3.2.32` send fix; unannounced Record-to-Skill (`recordToSkillEntry: true`, `19` `recording.*` keys, `5` IPCs, `darwin >= 14` gate, `rr-events`/`rr-capability`, `18` skill-file security guards), `<organizationInstructions>`, `KimiCU.app → Kimi Computer Use.app`, `externalLinkConfirm.*`, `−44` CAD `modelComponents` UI & `−26` `appsHome` keys, and `restic` `0.19.1` same-version rebuild |
| [3.2.31](2026-12-04_3.2.31.md) | `mac`, `win` | 2026-12-04 | Adjacent `3.2.30 → 3.2.31` macOS `arm64` + Windows `x64` static diff (Sentry `3.2.30+d24e90d2ad → 3.2.31+9670f8df8d`; Electron `43.7.7` / Chromium `150.0.7871.250` unchanged; `daimon` `1.0.17 → 1.0.19` [`+984` KB `kernel-bundle.mjs`, `sensitive` `74 → 77`, `permission mode` `15 → 18`]; IPC `472 → 476` [`+4/−0`]; sole dep change `@doc-k/embed-sdk` `0.6.1 → 0.12.0`; `gateway.asar` `+120` KB; `app.asar` `−920/+924/37`): confirmed `kimiPlugin.reloadActiveSessions` `3 → 0` / `session reload` `4 → 0` & `onConversationTitlesChanged` `0 → 5` / `onApprovedConversationTitle` `0 → 3/4`, module/string corroborated Office preview pipeline (`preview-admission`, `declaresDocxEditor`, `20 MiB` tail window, workbench flush/export IPCs; SheetJS `0.20.3` unchanged) & OAuth delivery/cancellation refactor, plus unannounced quota booster (`kimi-agent:enable-booster`), dynamic step limits, BYOK disconnect banner, `−7.6` MB `occt-import-js.wasm` asar deduplication, and `restic` `0.19.1` same-version rebuild |
| [3.2.30](2026-11-30_3.2.30.md) | `mac`, `win` | 2026-11-30 | Adjacent `3.2.29 → 3.2.30` macOS `arm64` + Windows `x64` static diff (Sentry `3.2.29+9f88ce6cda → 3.2.30+d24e90d2ad`; Electron `43.7.7` / Chromium `150.0.7871.250` unchanged; `daimon` `1.0.15 → 1.0.17`; `0` IPC/`package.json` changes; `gateway.asar` `+108,550` B; `app.asar` `−899/+901/37` with `650` normalized modules differing in only `5` CSS hashes): unannounced `121.8` MB `runtime/tool-node/` removal (`dmg` `−38.5` MB) + `runtime/node` `KIMI_DESKTOP_TOOL_NODE_OPTIONS` sanitization, `zh-CN` `+6/−1/~9` keys (`globalSearch.*` history management + `sidebar.collapseAllProjects`/`expandAllProjects` + `3` search SVGs), confirmed `protected_workspace_directory` (`0 → 4`/`0 → 3`), module-level task/PPT/remote-control updates, and unlocated Windows Notepad fix |
| [3.2.29](2026-11-26_3.2.29.md) | `mac`, `win` | 2026-11-26 | `3.2.28 → 3.2.29` macOS `arm64` + Windows `x64` dual-package static diff (Sentry `3.2.28+e69611da7c → 3.2.29+9f88ce6cda`; Electron `43.7.7` / Chromium `150.0.7871.250` unchanged; `daimon` `1.0.14 → 1.0.15`; `app.asar` `+915/−885/44` with identical `44` changed paths; `gateway.asar` `+6.4` MB): unannounced `restic` `0.19.1` local file version history (`0 → 13` `kimi-agent:file-history-*` channels, `18` main-process chunks, `111`/`113` new `zh-CN` keys, `fileHistoryAbEligible`/`isFileHistoryRuntimeEnabled`), confirmed `obsidianToc` & `GlobalSearchModal` (`showMoreMatches`/`searchOlderConversations`), module-level file-tree/permission-flow/dictation/plugin-auth updates, and official-only notes |
| [3.2.27](2026-11-12_3.2.27.md) | `win` | 2026-11-12 | `TODO` (`win`) — _detailed diff pending_ |
| [3.2.26](2026-11-06_3.2.26.md) | `win` | 2026-11-06 | `TODO` (`win`) — _detailed diff pending_ |
| [3.2.25](2026-11-05_3.2.25.md) | `mac`, `win` | 2026-11-05 | Electron 43.7.7 / Chromium 150.0.7871.250; embedded `daimon-bundle` v1.0.6 (`kimi-code` v0.5.1 + Node 24.15.0 + Python 3.12 + `uv`), 5 MCP paths (incl. `WebMCP` CDP & `kimi-cu`), 7 Rust/Swift `.node` addons, `gateway.asar` OpenClaw, and WASM toolchains |
| [3.2.24](2026-11-02_3.2.24.md) | `mac`, `win` | 2026-11-02 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.23](2026-10-30_3.2.23.md) | `mac`, `win` | 2026-10-30 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.22](2026-10-29_3.2.22.md) | `mac`, `win` | 2026-10-29 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.21](2026-10-26_3.2.21.md) | `mac`, `win` | 2026-10-26 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.20](2026-10-23_3.2.20.md) | `mac`, `win` | 2026-10-23 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.19](2026-10-22_3.2.19.md) | `mac`, `win` | 2026-10-22 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.18](2026-10-20_3.2.18.md) | `mac`, `win` | 2026-10-20 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.17](2026-10-15_3.2.17.md) | `mac`, `win` | 2026-10-15 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.16](2026-10-12_3.2.16.md) | `mac`, `win` | 2026-10-12 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.15](2026-09-30_3.2.15.md) | `mac`, `win` | 2026-09-30 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.14](2026-09-24_3.2.14.md) | `mac`, `win` | 2026-09-24 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.12](2026-09-21_3.2.12.md) | `mac`, `win` | 2026-09-21 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.11](2026-09-18_3.2.11.md) | `mac`, `win` | 2026-09-18 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.10](2026-09-16_3.2.10.md) | `mac`, `win` | 2026-09-16 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.9](2026-09-14_3.2.9.md) | `mac`, `win` | 2026-09-14 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.8](2026-09-12_3.2.8.md) | `mac`, `win` | 2026-09-12 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.7](2026-09-10_3.2.7.md) | `mac`, `win` | 2026-09-10 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.6](2026-09-07_3.2.6.md) | `mac`, `win` | 2026-09-07 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.5](2026-09-04_3.2.5.md) | `mac`, `win` | 2026-09-04 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.4](2026-08-31_3.2.4.md) | `mac`, `win` | 2026-08-31 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.3](2026-08-27_3.2.3.md) | `mac`, `win` | 2026-08-27 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.2](2026-08-25_3.2.2.md) | `mac`, `win` | 2026-08-25 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.1](2026-08-20_3.2.1.md) | `mac`, `win` | 2026-08-20 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.2.0](2026-08-19_3.2.0.md) | `mac`, `win` | 2026-08-19 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.1.10](2026-08-15_3.1.10.md) | `win` | 2026-08-15 | `TODO` (`win`) — _detailed diff pending_ |
| [3.1.9](2026-08-15_3.1.9.md) | `mac`, `win` | 2026-08-15 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.1.8](2026-08-11_3.1.8.md) | `mac`, `win`, `ios` | 2026-08-11 | `TODO` (`mac`, `win`, `ios`) — _detailed diff pending_ |
| [3.1.7](2026-08-05_3.1.7.md) | `mac`, `win`, `ios` | 2026-08-05 | `TODO` (`mac`, `win`, `ios`) — _detailed diff pending_ |
| [3.1.6](2026-07-29_3.1.6.md) | `mac`, `win`, `ios` | 2026-07-29 | `TODO` (`mac`, `win`, `ios`) — _detailed diff pending_ |
| [3.1.5](2026-07-24_3.1.5.md) | `mac`, `win`, `ios`, `android` | 2026-07-24 | `TODO` (`mac`, `win`, `ios`, `android`) — _detailed diff pending_ |
| [3.1.4](2026-07-24_3.1.4.md) | `mac`, `win`, `ios` | 2026-07-24 | `TODO` (`mac`, `win`, `ios`) — _detailed diff pending_ |
| [3.1.3](2026-07-21_3.1.3.md) | `mac`, `win`, `ios`, `android` | 2026-07-21 | `TODO` (`mac`, `win`, `ios`, `android`) — _detailed diff pending_ |
| [3.1.2](2026-07-17_3.1.2.md) | `mac`, `win`, `ios` | 2026-07-17 | `TODO` (`mac`, `win`, `ios`) — _detailed diff pending_ |
| [3.1.1](2026-07-16_3.1.1.md) | `mac`, `win`, `ios` | 2026-07-16 | `TODO` (`mac`, `win`, `ios`) — _detailed diff pending_ |
| [3.1.0](2026-07-16_3.1.0.md) | `mac`, `win`, `ios`, `android` | 2026-07-16 | `TODO` (`mac`, `win`, `ios`, `android`) — _detailed diff pending_ |
| [3.0.27](2026-07-07_3.0.27.md) | `mac`, `win` | 2026-07-07 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.0.26](2026-07-01_3.0.26.md) | `mac`, `win` | 2026-07-01 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.0.25](2026-06-30_3.0.25.md) | `mac`, `win` | 2026-06-30 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.0.24](2026-06-26_3.0.24.md) | `mac`, `win` | 2026-06-26 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.0.23](2026-06-23_3.0.23.md) | `mac`, `win` | 2026-06-23 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.0.22](2026-06-18_3.0.22.md) | `mac`, `win` | 2026-06-18 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.0.21](2026-06-17_3.0.21.md) | `mac`, `win` | 2026-06-17 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.0.20](2026-06-16_3.0.20.md) | `mac`, `win` | 2026-06-16 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.0.19](2026-06-15_3.0.19.md) | `mac`, `win` | 2026-06-15 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.0.18](2026-06-11_3.0.18.md) | `mac`, `win` | 2026-06-11 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.0.17](2026-06-09_3.0.17.md) | `mac`, `win` | 2026-06-09 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.0.16](2026-06-08_3.0.16.md) | `mac`, `win` | 2026-06-08 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.0.15](2026-06-05_3.0.15.md) | `mac`, `win` | 2026-06-05 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.0.14](2026-06-04_3.0.14.md) | `mac`, `win` | 2026-06-04 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.0.13](2026-06-03_3.0.13.md) | `mac` | 2026-06-03 | `TODO` (`mac`) — _detailed diff pending_ |
| [3.0.12](2026-05-26_3.0.12.md) | `mac`, `win` | 2026-05-26 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.0.11](2026-05-26_3.0.11.md) | `win` | 2026-05-26 | `TODO` (`win`) — _detailed diff pending_ |
| [3.0.10](2026-05-11_3.0.10.md) | `win` | 2026-05-11 | `TODO` (`win`) — _detailed diff pending_ |
| [3.0.9](2026-05-08_3.0.9.md) | `mac`, `win`, `ios` | 2026-05-08 | `TODO` (`mac`, `win`, `ios`) — _detailed diff pending_ |
| [3.0.8](2026-05-06_3.0.8.md) | `win`, `ios` | 2026-05-06 | `TODO` (`win`, `ios`) — _detailed diff pending_ |
| [3.0.7](2026-04-28_3.0.7.md) | `win`, `ios`, `android` | 2026-04-28 | `TODO` (`win`, `ios`, `android`) — _detailed diff pending_ |
| [3.0.6](2026-04-25_3.0.6.md) | `mac`, `win` | 2026-04-25 | `TODO` (`mac`, `win`) — _detailed diff pending_ |
| [3.0.5](2026-04-24_3.0.5.md) | `mac`, `win`, `ios`, `android` | 2026-04-24 | `TODO` (`mac`, `win`, `ios`, `android`) — _detailed diff pending_ |
| [3.0.4](2026-04-21_3.0.4.md) | `mac` | 2026-04-21 | `TODO` (`mac`) — _detailed diff pending_ |
| [3.0.3](2026-04-20_3.0.3.md) | `mac`, `ios`, `android` | 2026-04-20 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [3.0.2](2026-04-20_3.0.2.md) | `mac`, `ios`, `android` | 2026-04-20 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [3.0.1](2026-04-20_3.0.1.md) | `mac`, `ios`, `android` | 2026-04-20 | `TODO` (`mac`, `ios`, `android`) — _detailed diff pending_ |
| [3.0.0](2026-04-03_3.0.0.md) | `mac`, `ios` | 2026-04-03 | `TODO` (`mac`, `ios`) — _detailed diff pending_ |
| [2.1.3](2025-12-05_2.1.3.md) | `win` | 2025-12-05 | `TODO` (`win`) — _detailed diff pending_ |
| [1.2.0](2025-08-20_1.2.0.md) | `win` | 2025-08-20 | `TODO` (`win`) — _detailed diff pending_ |
| [1.1.9](2025-08-20_1.1.9.md) | `win` | 2025-08-20 | `TODO` (`win`) — _detailed diff pending_ |
| [1.1.8](2025-08-20_1.1.8.md) | `win` | 2025-08-20 | `TODO` (`win`) — _detailed diff pending_ |
| [1.1.7](2025-08-20_1.1.7.md) | `win` | 2025-08-20 | `TODO` (`win`) — _detailed diff pending_ |
| [1.1.4](2025-08-20_1.1.4.md) | `win` | 2025-08-20 | `TODO` (`win`) — _detailed diff pending_ |
| [1.1.3](2025-08-20_1.1.3.md) | `win` | 2025-08-20 | `TODO` (`win`) — _detailed diff pending_ |
| [1.1.2](2025-08-20_1.1.2.md) | `win` | 2025-08-20 | `TODO` (`win`) — _detailed diff pending_ |
| [1.1.1](2025-08-20_1.1.1.md) | `win` | 2025-08-20 | `TODO` (`win`) — _detailed diff pending_ |
| [1.1.0](2025-08-20_1.1.0.md) | `win` | 2025-08-20 | `TODO` (`win`) — _detailed diff pending_ |
| [2.1.7](2025-06-08_2.1.7.md) | `mac`, `win`, `ios` | 2025-06-08 | `TODO` (`mac`, `win`, `ios`) — _detailed diff pending_ |
| [2.1.6](2025-06-07_2.1.6.md) | `mac`, `win`, `ios` | 2025-06-07 | `TODO` (`mac`, `win`, `ios`) — _detailed diff pending_ |
| [2.1.5](2025-05-30_2.1.5.md) | `win`, `ios` | 2025-05-30 | `TODO` (`win`, `ios`) — _detailed diff pending_ |
| [2.1.4](2025-05-26_2.1.4.md) | `win`, `ios` | 2025-05-26 | `TODO` (`win`, `ios`) — _detailed diff pending_ |
| [2.1.2](2025-05-17_2.1.2.md) | `win`, `ios` | 2025-05-17 | `TODO` (`win`, `ios`) — _detailed diff pending_ |
| [2.1.1](2025-05-09_2.1.1.md) | `mac`, `win`, `ios` | 2025-05-09 | `TODO` (`mac`, `win`, `ios`) — _detailed diff pending_ |
| [2.1.0](2025-05-01_2.1.0.md) | `mac`, `win`, `ios` | 2025-05-01 | `TODO` (`mac`, `win`, `ios`) — _detailed diff pending_ |
| [2.0.4](2025-03-26_2.0.4.md) | `mac`, `win`, `ios` | 2025-03-26 | `TODO` (`mac`, `win`, `ios`) — _detailed diff pending_ |
| [2.0.3](2025-03-22_2.0.3.md) | `win`, `ios` | 2025-03-22 | `TODO` (`win`, `ios`) — _detailed diff pending_ |
| [2.0.2](2025-03-20_2.0.2.md) | `win`, `ios` | 2025-03-20 | `TODO` (`win`, `ios`) — _detailed diff pending_ |
| [2.0.1](2025-03-16_2.0.1.md) | `win`, `ios` | 2025-03-16 | `TODO` (`win`, `ios`) — _detailed diff pending_ |
| [2.0.0](2025-03-09_2.0.0.md) | `win`, `ios` | 2025-03-09 | `TODO` (`win`, `ios`) — _detailed diff pending_ |

## Mobile Version Index (`ios` / `android`, Newest → Oldest)

| Version | Platforms | Release Date | Key Changes |
|---|---|---|---|
| [android-3.2.1](2026-12-04_android-3.2.1.md) | `android` | 2026-12-04 | Adjacent `3.2.0` (`390`) → `3.2.1` (`393`) APKPure Play-split XAPK static diff (XAPK `82,009,530` B, base `+804,318` B, `classes4.dex` `+477,528` B, DEX unique strings `118,407 → 119,134`, Compose `.cvr` `+20/−0`, `35` perms unchanged, `85 → 86` components [`+DesktopWidgetEntry`], `24/24` `arm64-v8a` `.so` byte-identical, identical v2 Play + v3 Moonshot certs across 6 splits): `3` `TriggerService` recommendation RPCs + `12` types + `AcceptedRecommendationBlock`/`AutomationExecutionBlock` + `PageRecommendationSettings`, `EXECUTION_MODE_{STRAIGHT,SUBAGENT}` + `SESSION_MODE_*` + `{{plugin:([0-9]+)}}` regex fix, `PluginService` widget templates + `8` starter prompts, `youthmode.UsageSnapshot`/`MinorModeUsageInputRecord` rest reminders, `TaskbarEntryOptimizationConfig`/`TASKBAR_TYPE_{OFFICE,RECORDING}`, `FileMemoryService/DeleteMemoryFile` + `dm6753`/`dm6066` staging endpoints, `BindThirdAccount`/WeChat/migration/`PAYMENT_CHANNEL_ANTOM`/Play Licensing/`FolioCommentEvent`/`13` `REASON_FORGE_*`/`PUSH_PROVIDER_MTPUSH`, and `ResetDreamVault` removal |
| [android-3.1.5](2026-10-23_android-3.1.5.md) | `android` | 2026-10-23 | Android `3.1.5` (`versionCode 382`): `i00.*` Remote Control JSON protocol (`pick/read/upload/preview/release/status`) + `RcReadOnlyImageActivity` + TRTC media, ConnectRPC `/apiv2/kimi.gateway.*` auth matrix + `AuthActivity3` Kimi Claw handoff, and MMKV + `X-Msh-Shield-Data` token refresh |
| [2.7.7](2026-06-28_2.7.7.md) | `ios` | 2026-06-28 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.7.6](2026-06-24_2.7.6.md) | `ios` | 2026-06-24 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.7.5](2026-06-13_2.7.5.md) | `ios` | 2026-06-13 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.7.4](2026-06-06_2.7.4.md) | `ios`, `android` | 2026-06-06 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.7.3](2026-05-30_2.7.3.md) | `ios`, `android` | 2026-05-30 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.7.2](2026-05-24_2.7.2.md) | `ios` | 2026-05-24 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.7.1](2026-05-18_2.7.1.md) | `android` | 2026-05-18 | `TODO` (`android`) — _detailed diff pending_ |
| [2.7.0](2026-04-28_2.7.0.md) | `ios`, `android` | 2026-04-28 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.6.9](2026-04-26_2.6.9.md) | `ios` | 2026-04-26 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.6.8](2026-04-17_2.6.8.md) | `ios`, `android` | 2026-04-17 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.6.7](2026-04-11_2.6.7.md) | `ios` | 2026-04-11 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.6.6](2026-04-05_2.6.6.md) | `ios` | 2026-04-05 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.6.5](2026-03-28_2.6.5.md) | `ios`, `android` | 2026-03-28 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.6.4](2026-03-21_2.6.4.md) | `ios` | 2026-03-21 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.6.3](2026-03-14_2.6.3.md) | `ios` | 2026-03-14 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.6.2](2026-03-06_2.6.2.md) | `ios` | 2026-03-06 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.0.7](2026-03-02_1.0.7.md) | `android` | 2026-03-02 | `TODO` (`android`) — _detailed diff pending_ |
| [2.6.1](2026-02-27_2.6.1.md) | `ios`, `android` | 2026-02-27 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.6.0](2026-02-19_2.6.0.md) | `ios` | 2026-02-19 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.5.9](2026-02-10_2.5.9.md) | `ios`, `android` | 2026-02-10 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.5.8](2026-02-03_2.5.8.md) | `ios`, `android` | 2026-02-03 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.5.7](2026-01-30_2.5.7.md) | `ios` | 2026-01-30 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.5.6](2026-01-25_2.5.6.md) | `ios`, `android` | 2026-01-25 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.5.5](2026-01-19_2.5.5.md) | `ios`, `android` | 2026-01-19 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.5.4](2026-01-10_2.5.4.md) | `ios`, `android` | 2026-01-10 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.5.3](2025-12-30_2.5.3.md) | `ios`, `android` | 2025-12-30 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.5.2](2025-12-25_2.5.2.md) | `ios` | 2025-12-25 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.5.1](2025-12-13_2.5.1.md) | `ios`, `android` | 2025-12-13 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.5.0](2025-12-06_2.5.0.md) | `ios`, `android` | 2025-12-06 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.4.9](2025-11-30_2.4.9.md) | `ios`, `android` | 2025-11-30 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.4.7](2025-11-25_2.4.7.md) | `ios`, `android` | 2025-11-25 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.4.5](2025-11-17_2.4.5.md) | `ios`, `android` | 2025-11-17 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.4.4](2025-11-13_2.4.4.md) | `ios` | 2025-11-13 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.4.3](2025-11-08_2.4.3.md) | `ios`, `android` | 2025-11-08 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.4.1](2025-11-01_2.4.1.md) | `ios` | 2025-11-01 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.4.0](2025-10-28_2.4.0.md) | `ios` | 2025-10-28 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.3.9](2025-10-24_2.3.9.md) | `ios` | 2025-10-24 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.3.8](2025-10-14_2.3.8.md) | `ios` | 2025-10-14 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.3.7](2025-09-26_2.3.7.md) | `ios`, `android` | 2025-09-26 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [1.0.6](2025-09-22_1.0.6.md) | `android` | 2025-09-22 | `TODO` (`android`) — _detailed diff pending_ |
| [2.3.6](2025-09-18_2.3.6.md) | `ios`, `android` | 2025-09-18 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.3.5](2025-09-16_2.3.5.md) | `ios`, `android` | 2025-09-16 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.3.4](2025-09-09_2.3.4.md) | `ios`, `android` | 2025-09-09 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.3.3](2025-09-05_2.3.3.md) | `ios` | 2025-09-05 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.3.2](2025-09-02_2.3.2.md) | `ios` | 2025-09-02 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.3.1](2025-08-26_2.3.1.md) | `ios`, `android` | 2025-08-26 | `TODO` (`ios`, `android`) — _detailed diff pending_ |
| [2.3.0](2025-08-17_2.3.0.md) | `ios` | 2025-08-17 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.2.9](2025-08-09_2.2.9.md) | `ios` | 2025-08-09 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.2.8](2025-08-02_2.2.8.md) | `ios` | 2025-08-02 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.2.7](2025-07-30_2.2.7.md) | `ios` | 2025-07-30 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.2.6](2025-07-21_2.2.6.md) | `ios` | 2025-07-21 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.2.5](2025-07-16_2.2.5.md) | `ios` | 2025-07-16 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.2.4](2025-07-14_2.2.4.md) | `ios` | 2025-07-14 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.2.3](2025-07-13_2.2.3.md) | `ios` | 2025-07-13 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.2.2](2025-07-09_2.2.2.md) | `ios` | 2025-07-09 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.2.0](2025-07-01_2.2.0.md) | `ios` | 2025-07-01 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.1.9](2025-06-21_2.1.9.md) | `ios` | 2025-06-21 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.1.8](2025-06-17_2.1.8.md) | `ios` | 2025-06-17 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.0.8](2025-04-22_2.0.8.md) | `ios` | 2025-04-22 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.0.7](2025-04-13_2.0.7.md) | `ios` | 2025-04-13 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.0.6](2025-04-05_2.0.6.md) | `ios` | 2025-04-05 | `TODO` (`ios`) — _detailed diff pending_ |
| [2.0.5](2025-03-30_2.0.5.md) | `ios` | 2025-03-30 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.19.3](2025-03-01_1.19.3.md) | `ios` | 2025-03-01 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.19.2](2025-02-23_1.19.2.md) | `ios` | 2025-02-23 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.19.1](2025-02-19_1.19.1.md) | `ios` | 2025-02-19 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.19.0](2025-02-16_1.19.0.md) | `ios` | 2025-02-16 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.18.1](2025-01-28_1.18.1.md) | `ios` | 2025-01-28 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.18.0](2025-01-27_1.18.0.md) | `ios` | 2025-01-27 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.17.3](2025-01-19_1.17.3.md) | `ios` | 2025-01-19 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.17.2](2025-01-17_1.17.2.md) | `ios` | 2025-01-17 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.17.1](2025-01-14_1.17.1.md) | `ios` | 2025-01-14 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.17.0](2025-01-09_1.17.0.md) | `ios` | 2025-01-09 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.16.9](2025-01-01_1.16.9.md) | `ios` | 2025-01-01 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.16.8](2024-12-25_1.16.8.md) | `ios` | 2024-12-25 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.16.7](2024-12-16_1.16.7.md) | `ios` | 2024-12-16 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.16.5](2024-12-15_1.16.5.md) | `ios` | 2024-12-15 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.16.4](2024-12-12_1.16.4.md) | `ios` | 2024-12-12 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.16.2](2024-12-03_1.16.2.md) | `ios` | 2024-12-03 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.16.1](2024-11-26_1.16.1.md) | `ios` | 2024-11-26 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.16.0](2024-11-23_1.16.0.md) | `ios` | 2024-11-23 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.15.3](2024-11-20_1.15.3.md) | `ios` | 2024-11-20 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.15.2](2024-11-10_1.15.2.md) | `ios` | 2024-11-10 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.15.1](2024-11-06_1.15.1.md) | `ios` | 2024-11-06 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.15.0](2024-11-03_1.15.0.md) | `ios` | 2024-11-03 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.14.0](2024-10-25_1.14.0.md) | `ios` | 2024-10-25 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.13.2](2024-10-19_1.13.2.md) | `ios` | 2024-10-19 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.13.1](2024-10-14_1.13.1.md) | `ios` | 2024-10-14 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.13.0](2024-10-13_1.13.0.md) | `ios` | 2024-10-13 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.12.4](2024-10-12_1.12.4.md) | `ios` | 2024-10-12 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.12.3](2024-10-11_1.12.3.md) | `ios` | 2024-10-11 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.12.2](2024-10-04_1.12.2.md) | `ios` | 2024-10-04 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.12.1](2024-10-01_1.12.1.md) | `ios` | 2024-10-01 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.12.0](2024-09-30_1.12.0.md) | `ios` | 2024-09-30 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.11.1](2024-09-16_1.11.1.md) | `ios` | 2024-09-16 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.11.0](2024-09-14_1.11.0.md) | `ios` | 2024-09-14 | `TODO` (`ios`) — _detailed diff pending_ |
| [1.10.1](2024-09-01_1.10.1.md) | `ios` | 2024-09-01 | `TODO` (`ios`) — _detailed diff pending_ |
