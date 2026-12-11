# Kimi Latest Changes

English | [简体中文](zh-CN/kimi.md) · **Highlight** | [Full Detail](full/kimi.md)

> See [kimi/README.md](kimi/README.md) for the complete five-platform index (`mac`, `win`, `ubuntu`, `ios`, `android`) covering all 190 releases (up to `3.2.33` Desktop across `mac` and `win`, `3.2.1` on Android, and `3.1.8` on iOS; standalone Linux unreleased; intermediate desktop versions between `3.2.25` and `3.2.29`, `3.2.32`, and Android `3.1.9`/`3.2.0` are not yet all cataloged in this repository—Desktop `3.2.33` folds `3.2.31 → 3.2.33` and Android `3.2.1` compares strictly `3.2.0 → 3.2.1`).

## Latest Analyzed Desktop Release: 3.2.33 (2026-12-10, `mac`, `win`)

See [kimi/2026-12-10_3.2.33.md](kimi/2026-12-10_3.2.33.md) for highlights, or [full/kimi/2026-12-10_3.2.33.md](full/kimi/2026-12-10_3.2.33.md) for full technical details. _(Official release-notes heading date `2026-12-10`; **`3.2.31 → 3.2.33`** static dual-package diff across official macOS `arm64` and Windows `x64` installers, folding intermediate CDN release `3.2.32` [`2026-12-09`, HEAD-probed only]. macOS Intel was not sampled; Linux is officially not provided; iOS/Android out of scope; not executed at runtime.)_

### Highlights

- **Online DOCX Editing, Auto-Save, Revision Handling & Version-History Restore (`3.2.33` — Confirmed Statically)**: Adds `16` new `preview.*` keys covering four save-failure/conflict branches (external change, busy, disk full, read-only), read-only fidelity degradation, per-revision write-back prompts, pending-write guards, and read-only version-history restore (`preview.historyRestoreReadOnly`), retiring `5` legacy whole-document review-view strings and refactoring default-editor probing (`readApplication` `editors` mode) alongside `file-history-client` updates. HTML source-view toggle (`HtmlNode`/`HtmlConfiguration`), long-conversation pagination (`historyLoading`/`historyLoadFailed`, `MessageList`/`SessionsView`), and workbench toolbar UX (`WorkbenchFileSurface`/`WorkbenchPanel` + `24`-category file-type icon family overhaul) are corroborated at the module level; `3.2.32`'s history-session send-failure fix has no static anchor.
- **Unannounced Record-to-Skill (`技能录制`) Subsystem & Enterprise Organization Instructions**: Adds a workflow-recording subsystem (`build-manifest.json` `recordToSkillEntry: true`, `19` `recording.*` keys, `5` IPC channels, code-level macOS 14+ gate `darwin && osMajorVersion >= 14`, `rr-events`/`rr-capability` tool chain, and `18` skill-file security guards) plus enterprise administrator instruction hierarchy (`<organizationInstructions>`), Work-supplied tool attribution, `KimiCU.app → Kimi Computer Use.app` rename with SHA-256/`codesign`/Team ID checks, and unencrypted HTTP link warnings (`externalLinkConfirm.*`).
- **CAD Component-Splitting UI & `appsHome` Trimmed; `daimon` `1.0.22` & `gateway.asar` `+1.8` MB**: Removes all `44` `preview.modelComponents.*` CAD UI keys (keeping `occt` engine intact) and `26` `appsHome.*` WebMCP management keys; increments `daimon` `1.0.19 → 1.0.22` (`+3.8` KB `kernel-bundle.mjs`), expands `gateway.asar` by `+1.8` MB on both platforms, rebuilds `restic` `0.19.1` again, keeps Electron `43.7.7` unchanged, shifts IPC channels `841 → 842` (`+6 / −5`), and updates only `2` dependencies (`@doc-k/embed-sdk` `0.12.0 → 0.13.0`; `@kimi-ascii/runtime` vendored).

---

## Latest Analyzed Android Release: 3.2.1 (2026-12-04, `android`)

See [kimi/2026-12-04_android-3.2.1.md](kimi/2026-12-04_android-3.2.1.md) for highlights, or [full/kimi/2026-12-04_android-3.2.1.md](full/kimi/2026-12-04_android-3.2.1.md) for full technical details. _(Google Play release timestamp `2026-12-04 15:36:09` UTC+8; US storefront displays `"Updated on: Dec 3, 2026"` with no version number or official release notes; in-APK build `2026-12-04_15:07:23`. Adjacent **`3.2.0` (`versionCode` `390`) → `3.2.1` (`versionCode` `393`)** static diff of archived APKPure Play-split XAPKs with identical v2 Play + v3 Moonshot signing certificates across all 6 splits; full `apksigner`/Play digest checks not performed, `x86_64` absent, Desktop/iOS out of scope, not executed at runtime.)_

### Highlights

- **End-to-End Task Recommendation Loop & Expanded Scheduled Tasks**: Adds three trigger-gateway RPCs (`GetTaskRecommendation`, `ListTaskRecommendations`, `MarkTaskRecommendationsRead`), `12` task recommendation categories, lifecycle/source enums, in-chat `AcceptedRecommendationBlock` / `AutomationExecutionBlock` cards, and `PageRecommendationSettings`; expands scheduled tasks with `EXECUTION_MODE_{STRAIGHT,SUBAGENT}`, `SESSION_MODE_{KEEP_SESSION,NEW_SESSION}`, `notifyOnCompletion`, every-*N*-minutes/hours/three-days frequencies, and `{{plugin:N}}` template regex handling.
- **Widget Upgrade & Minor-Mode Rest Reminder**: Adds the sole new manifest component (`DesktopWidgetEntry` alias, `85 → 86`), connects widgets to `PluginService` templates and `/academy/widget-setup-android?embed=1` with `8` starter suggestion prompts and refreshed icons/previews, and adds minor-mode continuous-usage rest reminders (`youthmode.UsageSnapshot`, `MinorModeUsageInputRecord`, *"Time for a Break"* / *"休息一下吧"*).
- **Office Taskbar Experiment, Project Memory & Zero Native Rebuilds**: Adds an `"Office"` (`办公`) taskbar experiment (`TaskbarEntryOptimizationConfig`, `TASKBAR_TYPE_{OFFICE,RECORDING}`), `FileMemoryService/DeleteMemoryFile`, internal agent staging endpoints (`dm6753`/`dm6066`), `BindThirdAccount`, WeChat login flow, account-migration error codes, `PAYMENT_CHANNEL_ANTOM`, `FolioCommentEvent`, `13` `REASON_FORGE_*` error codes, `PUSH_PROVIDER_MTPUSH`, and Google Play Licensing check strings while removing `VaultService/ResetDreamVault`. Permissions stay at `35`, Compose `.cvr` adds `+20 / −0` keys, `classes4.dex` grows `+477.5` KB, and all `24` `arm64-v8a` `.so` libraries remain byte-identical.

---

## Previous Analyzed Desktop Release: 3.2.31 (2026-12-04, `mac`, `win`)

See [kimi/2026-12-04_3.2.31.md](kimi/2026-12-04_3.2.31.md) for highlights, or [full/kimi/2026-12-04_3.2.31.md](full/kimi/2026-12-04_3.2.31.md) for full technical details. _(Official release-notes heading date `2026-12-04`; adjacent **`3.2.30 → 3.2.31`** static dual-package diff across official macOS `arm64` and Windows `x64` installers. macOS Intel was not sampled; Linux is officially not provided; iOS/Android out of scope; not executed at runtime.)_

### Highlights

- **Plugin Session-Reload Removal & Manual Title Sync (Confirmed Statically)**: Removes legacy full-session reload paths on plugin authorization/resource changes (`kimiPlugin.reloadActiveSessions` `3 → 0`, `session reload …` `4 → 0`, mirrored on macOS and Windows) and adds explicit conversation title broadcast events (`onConversationTitlesChanged` `0 → 5`, `onApprovedConversationTitle` `0 → 3/4`) to sync manual renames across windows.
- **Office Preview Pipeline & OAuth Callback Refactor (Module/String Corroborated)**: Keeps embedded SheetJS `0.20.3` unchanged while updating `preview-admission`, adding macOS default DOCX editor probing (`declaresDocxEditor` `0 → 4`), a `20 MiB` large-file tail preview window (`preview.largeTextTailWindow`), workbench flush/export IPC channels, and `@doc-k/embed-sdk` `0.6.1 → 0.12.0`; refactors OAuth callback delivery and reason-tagged cancellation (`oauth cancel all reason=` `1 → 2`, Marketplace OAuth delivery strings `0 → 4` / `0 → 2`) alongside stricter WebAuthn checks. Exact DOCX/XLSX rendering fix lines and OAuth task-scope behavior remain unlocated under obfuscation.
- **Unannounced `daimon` `1.0.17 → 1.0.19` Upgrade, Quota Booster & `−7.6` MB WASM Deduplication**: Expands `kernel-bundle.mjs` by `+984` KB with rising `sensitive`/`permission mode` counts; adds quota booster (`subscriptionOpenBooster` `0 → 8`, `kimi-agent:enable-booster`), dynamic step limits (`kimi-agent:step-limit-changed`), BYOK disconnect banner, and background-task/Hook-block copy while retiring `TurnUsageCard`; strips a duplicate `7.60` MB `occt-import-js.wasm` copy from `app.asar` (`kimi_3.2.31.dmg` `−2.59` MB) and rebuilds `restic` `0.19.1` on both platforms (IPC `472 → 476`, `+4 / −0`; Electron `43.7.7` unchanged).

---

## Earlier Analyzed Desktop Release: 3.2.30 (2026-11-30, `mac`, `win`)

See [kimi/2026-11-30_3.2.30.md](kimi/2026-11-30_3.2.30.md) for highlights, or [full/kimi/2026-11-30_3.2.30.md](full/kimi/2026-11-30_3.2.30.md) for full technical details. _(Official release-notes heading date `2026-11-30`; adjacent **`3.2.29 → 3.2.30`** static dual-package diff across official macOS `arm64` and Windows `x64` installers. macOS Intel was not sampled; Linux is officially not provided; iOS/Android out of scope; not executed at runtime.)_

### Highlights

- **Sensitive Directory Project Guard (Confirmed Statically)**: Disallows selecting sensitive directories as project folders via newly added `protected_workspace_directory` (`0 → 4` macOS / `0 → 3` Windows, blocking home, system, credential, and app-data folders) alongside `NewProjectDialog` updates, forming a two-tier guard with existing `unsafe_project_directory`.
- **Navigation, PPT & Remote Control Fixes vs. Unlocated Windows Notepad Fix**: Task list/session navigation (`SessionsView`, `TaskCenterPage`, `CanvasTaskSidebar`, etc. + new `sidebar.collapseAllProjects`/`expandAllProjects` keys), PPT delivery/write-back (`pptx-*` modules + new parent-directory workspace-boundary guard string), and remote control permissions (`RemoteControl*`, `ApprovalPrompt`, `permission-flow`) are corroborated at the module/string level only; the Windows installer Notepad fix is not located statically after ruling out byte-identical NSIS payloads, Windows Open-With PowerShell queries, and `UpgradePackageDownloader`.
- **Unannounced `−38.5` MB macOS Package Slimming & Global Search History UI**: Removes macOS `runtime/tool-node/` (`121.8` MB `bin/node` + `LICENSE`) and updates the `runtime/node` shim to sanitize `KIMI_DESKTOP_TOOL_NODE_OPTIONS` / `NODE_OPTIONS` (`kimi_3.2.30.dmg` `−38.5` MB); adds global search history management UI (`globalSearch.*` `+4 / −1 / ~9` keys + `3` new search state SVGs). Zero new IPC channels and zero `package.json` dependency changes; `daimon` updates `1.0.15 → 1.0.17` and `gateway.asar` grows `+108.6` KB on both platforms.

---

## Earlier Analyzed Desktop Release: 3.2.29 (2026-11-26, `mac`, `win`)

See [kimi/2026-11-26_3.2.29.md](kimi/2026-11-26_3.2.29.md) for highlights, or [full/kimi/2026-11-26_3.2.29.md](full/kimi/2026-11-26_3.2.29.md) for full technical details. _(Official release-notes heading date `2026-11-26`; baseline `3.2.28` date `2026-11-18`. Intermediate desktop versions after `3.2.25` are not all cataloged in this repository—`3.2.28` has no entry yet and `3.2.26`/`3.2.27` remain Windows-only `TODO` placeholders—so `3.2.25` is **not** the baseline; this entry covers strictly the **`3.2.28 → 3.2.29`** static dual-package diff across official macOS `arm64` and Windows `x64` installers. macOS Intel was not sampled; Linux is officially not provided; iOS/Android out of scope; not executed at runtime.)_

### Highlights

- **Markdown Preview Outline Navigation & Global Search UI (Confirmed Statically)**: Official notes introduce outline navigation in Markdown preview (`obsidianToc` `0` in `3.2.28` → present in `3.2.29` `WorkbenchPanel` and `en-US`/`zh-CN` locales across macOS and Windows) and global search UI/interaction improvements (`showMoreMatches` and `searchOlderConversations` added alongside updated `GlobalSearchModal` JS + newly added CSS).
- **Module-Level Corroborated & Official-Only Fixes**: Workbench file tree expand/collapse (`WorkbenchFileSurface` added), remote-control permission-mode sync & full-auto spurious approval (`permission-flow`, `RemoteControl*`, `ApprovalPrompt` updated), dictation post-send refill (`MessageList`, `ConversationView` updated), and marketplace plugin authorization expiry (`use-plugin-install-flow` added + plugin pages updated) are corroborated at the module level only (not line-by-line verified). Mobile keyboard obscuring the plugin/skill list, sidebar order jumping on profile refresh, and image preview zooming the wrong target come from the official `3.2.29` notes without independently located in-package targets (`pinch-zoom` preload removal is not cited as line-level zoom-fix evidence).
- **Unannounced `restic`-Backed Local File Version History & Runtime Updates**: Not mentioned in the official changelog, `3.2.29` adds a local file version history subsystem on both macOS and Windows (`restic` `0.19.1` binaries, `0 → 13` `kimi-agent:file-history-*` IPC channels, `18` new main-process chunk stems, `restic-bsd-2-clause.txt`, and `111` of `113` new `zh-CN` keys alongside the `2` global search keys), with `fileHistoryAbEligible` / `isFileHistoryRuntimeEnabled` indicating likely A/B gating. Electron/Chromium remain `43.7.7` / `150.0.7871.250`, `daimon` updates `1.0.14 → 1.0.15`, and `gateway.asar` grows `~6.4` MB on both platforms.

---

## Earlier Analyzed Desktop Release: 3.2.25 (2026-11-05, macOS)

See [kimi/2026-11-05_3.2.25.md](kimi/2026-11-05_3.2.25.md) for highlights, or [full/kimi/2026-11-05_3.2.25.md](full/kimi/2026-11-05_3.2.25.md) for full technical details.

### Highlights

- **Embedded Kimi Code Workspace & Local Toolchains**: Ships a self-contained coding and data-analysis workspace out of the box—run terminal commands, Python scripts, file edits, and structured tasks without manually installing external language runtimes.
- **Desktop Computer Use & Screen Understanding (macOS)**: Enables authorized desktop GUI automation with live screen capture, on-device optical character recognition (OCR), smooth scroll/pointer/keyboard actions, Finder selection awareness, and global quick-input shortcuts.
- **MCP Connectors, One-Click OAuth & Web Tool Discovery**: Connect local and remote external tools with built-in OAuth sign-in, interactive tool-call confirmations, and automatic discovery of structured actions exposed by web pages inside the built-in browser.
- **Kimi Slides, Scientific Previewers & 3D CAD Inspection**: Generate and preview presentation decks locally alongside built-in LaTeX document typesetting, genomics data inspection, and 3D CAD model importing.
- **Desktop Claw Multi-Channel IM Gateway**: Bridges your desktop Kimi workspace with external messaging channels and companion mobile remote-control sessions so tasks can be triggered and steered away from your desk.

---

## Earlier Analyzed Android Release: 3.1.5 (2026-10-23)

See [kimi/2026-10-23_android-3.1.5.md](kimi/2026-10-23_android-3.1.5.md) for highlights, or [full/kimi/2026-10-23_android-3.1.5.md](full/kimi/2026-10-23_android-3.1.5.md) for full technical details.

### Highlights

- **Remote Control for Desktop Workspaces**: Monitor and steer tasks running on your desktop Kimi workspace directly from your Android phone, including browsing and picking files, uploading mobile attachments to the desktop session, releasing active sessions, and viewing connection status in real time.
- **Read-Only Remote Image Preview & Live Media Streaming**: Added a dedicated read-only image viewer for inspecting screenshots and visual outputs produced on the remote computer, paired with low-latency real-time audio/video streaming.
- **Kimi Claw Cross-App Authorization**: Added native app-to-app authorization screens so companion Kimi Claw tools and integrations can request account permission with one tap.
- **Multi-Channel Sign-In & Seamless Session Continuity**: Supports SMS verification codes, Chinese carrier one-tap mobile number sign-in, WeChat login, and email login, with automatic background session renewal and device-security protection so long-running tasks stay connected.
