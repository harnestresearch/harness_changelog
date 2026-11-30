# Claude Latest Changes

English | [简体中文](zh-CN/claude.md) · **Highlight** | [Full Detail](full/claude.md)

> See [claude/README.md](claude/README.md) for the complete five-platform index (`mac`, `win`, `ubuntu`, `ios`, `android`) covering all 537 historical releases (245 Desktop + 292 Mobile).

## Latest Android Release: 1.261127.19 (Android, 2026-11-28 Play / 2026-11-29 Uptodown)

See [claude/2026-11-28_1.261127.19.md](claude/2026-11-28_1.261127.19.md) for highlights, or [full/claude/2026-11-28_1.261127.19.md](full/claude/2026-11-28_1.261127.19.md) for full technical details. _(Google Play US refreshed `"Updated on"` to `"Nov 27, 2026"` with embedded unix `1795841543` [`2026-11-27 20:52:23` PST / `2026-11-28 04:52:23` UTC / `2026-11-28 12:52:23` UTC+8]; Uptodown lists `"Nov 29, 2026"` + `"Matches the published version"`. Static diff of archived **Uptodown third-party mirror** Android 12L Play-split XAPKs `1.261126.19 → 1.261127.19` [`89059ea1…`, matching variant page `/android/download/1245523370-x` byte-for-byte]; Uptodown's main `/android/download` page serves a separate non-12L variant container not analyzed here. Full `apksigner` verify not performed, iOS not covered, APKs not executed, and static presence does not confirm live rollout.)_

- **Spreadsheet Draft / Artifact Schema (`BlockDraft.sheet` & `SheetDraft*`)**: Extends `BlockDraft` from `doc` to a mutually exclusive `doc` | `sheet` union and adds four `anthropic.bard.api.v1alpha` spreadsheet protobuf models (`SheetDraft`, `SheetDraftWrite`, `SheetDraftRow`, `SheetDraftCell` with mutually exclusive `text` | `number` | `formula` values), `draws_sheet_draft=` capability signaling, and `PublishedPageBadge` (`BETA`, `STAFF_ONLY`; static presence only).
- **Artifact Rendering Polish, Newest-Turns-First Loading, Stop Failure Taxonomy & Telemetry**: Updates Markdown artifact CSS for BiDi/RTL (`unicode-bidi: plaintext`, logical start-edge padding/borders), adds `prefers-reduced-motion` and `input[type=range]` WebView helpers, introduces `android_code_newest_turns_first` (with `newest_messages_only=` / `older_messages_left_out=`) and `claudeai_artifact_new_card_draws_early`, refines stop-request error subcodes (`nothing_stopped`, `stop_failed_reply_ended`, `status_still_working`, `left_still_connecting`, `ended_as_stopped`), and adds `claudeai.code.diff.local_changes_fallback.tapped`, `hosted_page.renderer_gone`, and `chat.thinking_save`.
- **New `*.claude.com` Allowlist Path, Resource Entries & Packaging Stability**: Adds a `https://[a-z0-9.-]+\.claude\.com(/.*)?` regex with fixed SHA-256 digest checks (purpose statically unconfirmed) and three duplicate-value `strings.xml` entries (`"Message"`, `"Pause"`, `"Resume"`; `0` new unique values), removes `android_read_left_out_code_ahead`, and retains all `1.261126.19` features. XAPK members shift `31 → 29` (language splits `22 → 20`: `+fi`, `+nb`, `+sw`; `−da`, `−fil`, `−ml`, `−mr`, `−tl`; `config.x86_64.apk` absent for a second consecutive release), all `20` `arm64-v8a` / `armeabi-v7a` `.so` libraries stay byte-identical for a fifth consecutive release (`1.261123.19`–`1.261127.19`), total DEX grows `+120,224` B (~`+0.12` MB), `aboutlibraries.json` is byte-identical, and `minSdk`/`targetSdk` `32`/`37`, `66` `<uses-permission>` entries, and `83` declared component names stay unchanged.

---

## Latest Desktop Release: 5.11492.5 (2026-11-14)

See [claude/2026-11-14_5.11492.5.md](claude/2026-11-14_5.11492.5.md) for highlights, or [full/claude/2026-11-14_5.11492.5.md](full/claude/2026-11-14_5.11492.5.md) for full technical details.

- **Enterprise Managed File-Read Policy & Auto-Mode Guidance**: Added the `blockFileToolReadsOutsideWorkingDirectories` managed setting governing one-time file-read prompts in auto-mode, and clarified machine-wide `env.CLAUDE_CODE_AUTO_MODE_MODEL` override guidance in managed settings documentation.
- **Office Document Skill Security & Diff Hardening**: Hardened the bundled `docx`, `pptx`, and `xlsx` validators against Windows-style drive/root path traversal and out-of-bounds OOXML relationship targets, and replaced external `git diff` subprocesses during document redlining with a work-bounded diff algorithm.
- **Engine Session Storage Validation & 10-Locale Catch-Up**: Added a unified local session storage key validation schema (including `jobs-root` and `setSessionArchived`) in the embedded Claude Code engine, refreshed Cowork sandbox images, and added ~48 translated browser-extension and billing strings across 10 non-English locales (with no new English desktop UI changes over `5.11492.2`).

---

## Previous Android Release: 1.261126.19 (Android, 2026-11-28 Uptodown Window)

See [claude/2026-11-28_1.261126.19.md](claude/2026-11-28_1.261126.19.md) for highlights, or [full/claude/2026-11-28_1.261126.19.md](full/claude/2026-11-28_1.261126.19.md) for full technical details. _(Imprecise `2026-11-26/28` window, exact release timestamp unconfirmed: Uptodown lists `"Nov 28, 2026"`, while Google Play US still displays `"Updated on Nov 26, 2026"` with the same unrefreshed unix `1795755160` entry from `1.261125.19`. Static diff of archived **Uptodown third-party mirror** Play-split XAPKs `1.261125.19 → 1.261126.19` [`c0c4f79e…`]; live Uptodown pages have since rotated to a different `40.5 MB` / `c35bc1af…` container not analyzed here. Full `apksigner` verify not performed, iOS not covered, APKs not executed, and static presence does not confirm live rollout.)_

- **Quiet Minor Hotfix (Three New UI Strings)**: Adds only three `strings.xml` values (`+3 / −0`, verbatim package punctuation): `"To keep your words, don’t type, send, or leave this chat."`, `"You’re signed in, but your change wasn’t saved. Try it again."`, and `"Couldn’t change mode in “^1”"` (interpreted in initial static analysis as dictation preservation, post-sign-in retry, and mode-switch failure prompts; static presence only).
- **Plan-Panel Telemetry, Exception Classes & Fixture Cleanup**: Adds `claudeai.code.plan.opened` telemetry and two exception classes (`com.anthropic.claude.api.result.ChangeDroppedAtSignInException`, `com.anthropic.claude.bardhub.HubSendDeadlineException`), clears leftover test/demo fixture URLs (`github.com/anthropics/mobile-apps`, `docs.google.com/document/d/example/edit`, example artifact UUID) from the DEX pool, and retains all `1.261125.19` features unchanged.
- **Packaging Shifts & Native Stability**: XAPK members shift `30 → 31` as `config.x86_64.apk` is dropped again after returning in `1.261125.19` and language splits expand `20 → 22` (`+da`, `+fil`, `+ml`, `+mr`, `+tl`; `−bn`, `−fi`, `−gu`); all `20` `arm64-v8a` / `armeabi-v7a` `.so` libraries remain byte-identical for a fourth consecutive release (`1.261123.19`–`1.261126.19`, though ABI split APK container hashes differ), total DEX grows `+92,660` B (~`+0.09` MB), and `minSdk`/`targetSdk` `32`/`37`, `66` `<uses-permission>` entries, and `83` declared component names stay unchanged.

---

## Previous Desktop Release: 5.11492.2 (2026-11-13)

See [claude/2026-11-13_5.11492.2.md](claude/2026-11-13_5.11492.2.md) for highlights, or [full/claude/2026-11-13_5.11492.2.md](full/claude/2026-11-13_5.11492.2.md) for full technical details.

- **Enterprise Configuration Templates & Metered Update Deferral**: Export managed configuration templates directly from Claude Desktop for macOS/Windows IT rollouts, enforce update restart windows with clearer admin guidance, and pause update downloads for up to 12 hours on metered networks.
- **Standalone Sandbox Network Access & Action-Level Chrome Prompts**: Govern sandbox network traffic independently from web-fetching tool permissions, and review per-action prompts in Claude for Chrome before clicks, typing, scrolling, screenshots, or page network inspection.
- **SSH Host Settings, Large-File Reads & Connector OAuth Modes**: Configure per-host SSH settings and inspect host-key diagnostics, read large open files in chunks during local agent sessions, choose among four OAuth credential modes for MCP connectors, preview Loom/Vimeo/YouTube/Drive media, and benefit from Windows `claude://` argument-injection hardening and Linux CDN allowlist parity.

---

## Recent Major Baseline: 5.1231.0 (2026-11-10, `4.x → 5.x`)

See [claude/2026-11-10_5.1231.0.md](claude/2026-11-10_5.1231.0.md) for highlights, or [full/claude/2026-11-10_5.1231.0.md](full/claude/2026-11-10_5.1231.0.md) for full technical details.

- **Chrome Extensions in the Built-in Browser**: Browse, install, toggle, and remove extensions from the Chrome Web Store directly inside Claude's built-in browser.
- **1Password Login Autofill**: Authorize Claude to fill login credentials via 1Password during browser workflows.
- **Interactive 3D Artifacts & Cowork Plugins**: Added 3D scene/model rendering inside Artifacts, support for Cowork plugin directories, and a major desktop runtime upgrade for smoother performance.
