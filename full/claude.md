# Claude Latest Changes

English | [简体中文](../zh-CN/full/claude.md) · [Highlight](../claude.md) | **Full Detail**

> See [claude/README.md](claude/README.md) for the complete five-platform index (`mac`, `win`, `ubuntu`, `ios`, `android`) covering all 537 historical releases (245 Desktop + 292 Mobile).

## Latest Android Release: 1.261127.19 (Android, 2026-11-28 Play / 2026-11-29 Uptodown)

See [claude/2026-11-28_1.261127.19.md](claude/2026-11-28_1.261127.19.md) for full details. Read-only static diff of archived **Uptodown third-party mirror** Android 12L Play-split XAPKs (`1.261126.19` [`versionCode` `26112619`] → `1.261127.19` [`versionCode` `26112719`]; Google Play US refreshed `"Updated on"` to `"Nov 27, 2026"` with embedded unix `1795841543` [`2026-11-27 20:52:23` PST / `2026-11-28 04:52:23` UTC / `2026-11-28 12:52:23` UTC+8]; Uptodown `"Nov 29, 2026"` + `"Matches the published version"`; analyzed sample SHA-256 `89059ea1…87ab2b` matches Android 12L variant page `/android/download/1245523370-x` byte-for-byte, whereas main `/android/download` lists a separate non-12L variant; 10th archived Play-split release with signer `305a1e8a…818b64a0`; no full `apksigner` verify, iOS uncovered, APKs not executed):

- **Packaging & Manifest**: XAPK members `31 → 29` (`config.x86_64.apk` absent for a 2nd consecutive release, language splits `22 → 20`: `+fi`, `+nb`, `+sw`; `−da`, `−fil`, `−ml`, `−mr`, `−tl`); all `20` `arm64-v8a` / `armeabi-v7a` `.so` libs remain byte-identical across 5 consecutive releases (`1.261123.19`–`1.261127.19`, while outer ABI split container hashes differ); base APK `1,241` entries (`+0 / −0`; all `6` `META-INF/services/` files and `res/raw/aboutlibraries.json` [`336,980` B] byte-identical), `resources.arsc` `758,868 → 759,044` B (`+176` B), `baseline.prof{,m}` `+486/+68` B; all `6` DEX files recompiled for net `+120,224` B (`61,377,160 → 61,497,384` B, led by `classes6.dex` `+143,088` B); `minSdk`/`targetSdk` `32`/`37`, `66` `<uses-permission>` entries, and `83` declared `<application>` component names unchanged (manifest diff limited to version fields and `2` widget label resource IDs).
- **Spreadsheet Drafts, Telemetry, Flags & WebView Diff (Unique DEX Pool `171,058 → 171,233`, `+1,482 / −1,307`, Net `+175`)**: Extends `anthropic.bard.api.v1alpha.BlockDraft` to mutually exclusive `doc` | `sheet` with `SheetDraft`, `SheetDraftWrite`, `SheetDraftRow`, `SheetDraftCell` (`text` | `number` | `formula`), `ClientCapabilities.draws_sheet_draft=`, and `PublishedPageBadge` (`BETA`, `STAFF_ONLY`); adds `claudeai.code.diff.local_changes_fallback.tapped`, `hosted_page.renderer_gone` (`is_foreground`, `did_crash`), `chat.thinking_save`, stop failure codes (`nothing_stopped`, `stop_failed_reply_ended`, `status_still_working`, `left_still_connecting`, `ended_as_stopped`), flags `android_code_newest_turns_first` (with `ReadConversationRequest.newest_messages_only=` / `ReadConversationResponse.older_messages_left_out=`) and `claudeai_artifact_new_card_draws_early`, and Markdown BiDi/RTL CSS + `prefers-reduced-motion` / `input[type=range]` WebView helpers.
- **`*.claude.com` Allowlist Path, `strings.xml` & Removals**: Adds `https://[a-z0-9.-]+\.claude\.com(/.*)?` paired with fixed SHA-256 digest checks (purpose statically unconfirmed); adds `3` duplicate-value `strings.xml` entries (`8,448 → 8,451`; unique values `6,777 → 6,777`: `"Message"`, `"Pause"`, `"Resume"`); retires `android_read_left_out_code_ahead` baseline-profile pre-read code and retains all `1.261126.19` features.

---

## Latest Desktop Release: 5.11492.5 (2026-11-14)

See [claude/2026-11-14_5.11492.5.md](claude/2026-11-14_5.11492.5.md) for full details. Cross-platform (`mac`, `win`, `ubuntu`) embedded Claude Code engine minor update, Office skill validator hardening, and sandbox/native rotation with zero desktop UI changes over `5.11492.2`:

- **Engine Session Storage Key Schema & Managed File-Read Setting**
  - Expanded `index.chunk-BDY2-Sqh.js` (`739 B` → `21 KB`) into a unified local storage key validation layer covering `transcript`, `sessionJournal`, `agentMemory`, `tasks`, `drafts`, new `jobs-root`, recovery copies, `pluginRegistry`/`pluginAssetCache`, and three-tier `settings` (`user`/`project`/`local`) plus `setSessionArchived`; added managed setting `blockFileToolReadsOutsideWorkingDirectories` alongside `blockWritesOutsideWorkingDirectories`, and updated `ion-dist` `c6f6cf4c2` (`454 KB`) with machine-wide `env.CLAUDE_CODE_AUTO_MODE_MODEL` documentation.
- **Bundled Office Skills (`docx`/`pptx`/`xlsx`) Security Hardening (`agentSkillsRef` `1794527255 → 1794592614`)**
  - Added `names_another_root()` (`PureWindowsPath` drive/root traversal rejection), enforced `os.path.normpath` + `is_relative_to(unpacked_dir)` containment on OOXML relationship targets (`broken_refs`), and replaced `subprocess` `git diff` in `redlining.py` with a work-bounded `SequenceMatcher` (`_WorkSpent`) alongside minor `xlsx` `recalc.py` updates.
- **10-Locale `ion-dist` Catch-Up, `smol-bin` Rotation & Minimal Linux Delta**
  - Added `~48` keys across `10` non-English `ion-dist` locales (browser extension CRX/permission prompts and billing/credit expiration copy) and rotated `smol-bin` VM images across platforms; on Linux `.deb` (`99` members), only `app.asar`, `ion-dist.asar`, and `smol-bin.x64.img` changed while `claude-desktop` and all native modules remained SHA-256 identical (confirming `darwin`'s `26` rebuilt binaries are a re-signing rotation with unchanged Electron `45.2.1`, `eipc` methods, API hosts, and tool rules).

---

## Previous Android Release: 1.261126.19 (Android, 2026-11-28 Uptodown Window)

See [claude/2026-11-28_1.261126.19.md](claude/2026-11-28_1.261126.19.md) for full details. Read-only static diff of archived **Uptodown third-party mirror** Play-split XAPKs (`1.261125.19` [`versionCode` `26112519`] → `1.261126.19` [`versionCode` `26112619`], imprecise `2026-11-26/28` window, exact release timestamp unconfirmed: Uptodown `"Nov 28, 2026"`, Google Play US still `"Updated on Nov 26, 2026"` with the same unrefreshed unix `1795755160` entry from `1.261125.19`; archived sample XAPK SHA-256 `c0c4f79e…` does **not** match current live Uptodown `40.5 MB` / `c35bc1af…` rotated container; 9th archived Play-split release with signer `305a1e8a…818b64a0`; no full `apksigner` verify, iOS uncovered, APKs not executed):

- **Packaging & Manifest**: XAPK members `30 → 31` as `config.x86_64.apk` is dropped again after its one-version return in `1.261125.19` and language splits shift `20 → 22` (`+da`, `+fil`, `+ml`, `+mr`, `+tl`; `−bn`, `−fi`, `−gu`); all `20` `arm64-v8a` / `armeabi-v7a` `.so` libs remain byte-identical across 4 consecutive releases (`1.261123.19`–`1.261126.19`, while enclosing ABI split APK container hashes differ); base APK `1,241` entries (`META-INF/services/` `2` rotated: `p23.b3,p24.b → p24.b3,p25.b`, `4` unchanged), `resources.arsc` `758,616 → 758,868` B (`+252` B), `aboutlibraries.json` `336,112 → 336,980` B (`+868` B, adding `androidx.compose:android-changed-classes`); all `6` DEX files change size for net `+92,660` B (`61,284,500 → 61,377,160` B); `minSdk`/`targetSdk` `32`/`37`, `66` `<uses-permission>` entries, and `83` declared `<application>` component names stay set-identical (`MessageSseService` moved position and `2` widget receiver label resource IDs rotated, so manifest XML is not byte-identical).
- **Quiet Hotfix Code, Resource & Telemetry Diff (Unique DEX Pool `170,870 → 171,041`, `+39,035 / −38,864`, Net `+171`)**: Adds `claudeai.code.plan.opened` telemetry, two exception classes (`com.anthropic.claude.api.result.ChangeDroppedAtSignInException`, `com.anthropic.claude.bardhub.HubSendDeadlineException`), and `strings.xml` `+3 / −0` (`"To keep your words, don’t type, send, or leave this chat."`, `"You’re signed in, but your change wasn’t saved. Try it again."`, `"Couldn’t change mode in “^1”"`), while clearing test fixture URLs (`github.com/anthropics/mobile-apps`, `docs.google.com/document/d/example/edit`, example artifact UUID) and retaining all `1.261125.19` features unchanged.
- **Qualified Initial-Analysis Claims**: Initial static analysis also reported zero API endpoint changes, 12 same-size layout/xml rotations, and unchanged entitlements; those broader corpus claims were not exhaustively re-verified item-by-item.

---

## Previous Desktop Release: 5.11492.2 (2026-11-13)

See [claude/2026-11-13_5.11492.2.md](claude/2026-11-13_5.11492.2.md) for full details. Cross-platform (`mac`, `win`, `ubuntu`) feature, enterprise-governance, and security hardening update incorporating `5.11492.0`:

- **Enterprise Config Template Export & `SandboxNetworkAccess` Rule**
  - Added `.vite/build/configTemplateWindow.js` + `.vite/renderer/config_template_window/` (~20 files) and eipc `ConfigTemplateExport_$_exportTemplates(selection)` for managed deployment template export; added `SandboxNetworkAccess` to the core tool-permission schema allowlist alongside `WebFetch`.
- **SSH Host Settings, Chunked File Reads & `ion-dist` Surfaces**
  - Added `ssh_host_settings` and SSH host-key verification tri-state diagnostics (`posture`/`redial`/`redial_unverified`), `LocalAgentModeSessions.readOpenedFileChunk(readId)`, `ComputerUseTcc.openMicrophoneSettings`, action-level Claude for Chrome prompts, four MCP connector OAuth credential modes, 12h metered-connection update deferral, credit purchase step-up flows, and Loom/Vimeo/YouTube/Google Drive preview providers.
- **Cross-Platform Security Hardening & Sandbox Rebuilds**
  - Hardened Windows `claude://` launch arguments (`Parameters='-- "%1"'`), tightened Linux `/usr/lib/claude-desktop/claude-desktop` permissions (`04755 → 0755`), aligned Linux Artifact CDN allowlists (`esm.sh`, `cdn.jsdelivr.net`, `cdnjs.cloudflare.com`, `unpkg.com`, `fonts.googleapis.com/gstatic`) with macOS, and rebuilt native MCP binaries and Cowork `smol-bin` VM images across all platforms.

---

## Recent Major Baseline: 5.1231.0 (2026-11-10, `4.x → 5.x`)

See [claude/2026-11-10_5.1231.0.md](claude/2026-11-10_5.1231.0.md) for full details.

- **Built-in Browser Chrome Extension Ecosystem**
  - Added three core main-process bundles (`extensionWindow.js`, `extensionWorker.js`, `webStorePage.js`) integrating `https://chromewebstore.google.com` and Google's CRX distribution/update pipeline to browse, verify, and install Chrome extensions directly inside the built-in browser.
- **Extension Agentic Bridge & 1Password Autofill**
  - Added the `extension-host:agentic-call` bridge protocol (`agenticMode.enable/disable`, `agenticAutofill.fillCredential`), natively supporting Claude for Chrome extension coordination and **1Password Agentic Autofill** login credential authorization.
- **Cowork Plugin Directories & Three.js 3D Artifact Rendering**
  - Added plugin directory controls including `CLAUDE_CODE_USE_COWORK_PLUGINS` and `CLAUDE_CODE_PLUGIN_CACHE_DIR`; introduced a full Three.js WebGL rendering pipeline in the Web UI (`ion-dist.asar`) for 3D Artifacts.
- **Runtime Upgrade**
  - **Upgraded Electron to `45.2.1`** (from `44.9.3`).
