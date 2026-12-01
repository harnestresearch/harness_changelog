# ChatGPT / Codex Latest Changes

English | [简体中文](zh-CN/codex.md) · **Highlight** | [Full Detail](full/codex.md)

> See [codex/README.md](codex/README.md) for the complete five-platform index (`mac`, `win`, `ubuntu`, `ios`, `android`) covering all 419 unified releases (211 in `26.x` Desktop + 208 in `1.x` Mobile & pre-unification macOS).

## Latest Android Release: 1.2026.328 (Android, 2026-11-28 Play)

See [codex/2026-11-28_android-1.2026.328.md](codex/2026-11-28_android-1.2026.328.md) for highlights, or [full/codex/2026-11-28_android-1.2026.328.md](full/codex/2026-11-28_android-1.2026.328.md) for full technical details. _(Google Play US confirms `1.2026.328` with `"Updated on Nov 27, 2026"` / embedded timestamp `1795802002` = `2026-11-28 01:53:22 UTC+8`, APKPure archive date `2026-11-28` for `versionCode 2632815` vs. `1.2026.321` / `2632129`; no Play `"What's new"` or official Android changelog entry. Read-only static diff of `base` + `arm64_v8a` + `en` + `mdpi` split XAPKs only—iOS, Desktop, and `314 → 321` not covered, APKs not executed, full `apksigner` cryptographic verification not performed, and static client readiness does not confirm live rollout.)_

- **Android Executor Shift (`OfflineRelay` + Plugin Access) & MCP `2026-07-28` Parity**: Removes legacy `codex.exec_server.relay.v1.*` (7 protobuf types), `[mcp_servers.android_native]`, `/android-executor/mcp`, `/executor-relay`, `/flora/cca/executor`, and `/system/bin/sh`, replacing them with `OfflineRelay`, `MCP-Protocol-Version`/`Mcp-Method`/`Mcp-Name` headers, `openai/elicitation`, `RmcpEnvironmentId`, and `android_phone_plugin_ids`; adds MCP protocol version `2026-07-28` (matching desktop) and app-server RPC `thread/reverted` (`91 → 92`).
- **Codex Computer Use (Remote Desktop / Cloud Computer Takeover) Full Android Wiring**: Adds `+3` `CodexComputerUse*` analytics events and `+14` enum classes (`NOVNC`/`WEBRTC` transports, `DOTS`/`WORK` surfaces), cloud-computer wake/owner exceptions, `/messaging/rooms/{room_id}/browser-activity`, `CalpicoBrowserActivity*` UI components, cursor drawables, and full takeover copy (`"Take control"`, `"Return control"`, `"Only the owner can wake this computer."`).
- **Maltese Media Player, Passkey Pre-Query & Valdi Native Expansion**: Materializes `chatgpt_maltese.valdimodule` (`529 B → 60.8 KB` uncompressed, 11 DEX classes for embedded audio playback & handoff), adds `CREDENTIAL_MANAGER_QUERY_CANDIDATE_CREDENTIALS` (`87 → 88`) with `PrepareGetCredentialResponse` Passkey pre-checks and ChatGPT Passwords / 1Password integration, expands `chatgpt_finance_connections` (`+355.3 KB`), and adds Valdi hardware keystore, QR scanner, `chatgpt_followups`, `dil_plot` vector plotting (`libopenai_xplat_export.so` `+153.9 KB`), `/health` deep links, Dots V2 instant voice + AI-placed call disclaimer, in-image text editing / Sketch / Image Checkout, and College Plan (`gpt-*` slugs `9 ↔ 9` unchanged; DEX adds `6 Astra` and standalone `6 Sol` short labels).

---

## Latest Windows Desktop Release: 26.1111.2228.0 (Windows, 2026-11-14)

See [codex/2026-11-14_26.1111.2228.0.md](codex/2026-11-14_26.1111.2228.0.md) for highlights, or [full/codex/2026-11-14_26.1111.2228.0.md](full/codex/2026-11-14_26.1111.2228.0.md) for full technical details. _(CDN MSIX `Last-Modified`: `2026-11-14`; Microsoft Store storefront publish timestamp unconfirmed. Store MSIX `26.1106.6628.0 → 26.1111.2228.0` maps internally to cross-platform release line `26.1106.51428 → 26.1111.21308` / build `26605 → 27194`. Static MSIX diff only—Windows client not installed and runtime/MCP handshakes not verified.)_

- **MSIX `StartupTask` Manifest Default Changed (`Enabled="true"` → `"false"`)**: Updates `<uap5:StartupTask TaskId="App">` in `AppxManifest.xml` so the package-declared startup task defaults to disabled (manifest default change only; actual Windows install/upgrade behavior unverified).
- **Codex Engine `0.169.0-alpha.11.1`, Chromium `157.0.8103.78` & MCP Apps Preloads**: Upgrades both native `codex.exe` and the bundled WSL Linux ELF `codex` engine to `0.169.0-alpha.11.1`, updates Chromium to `157.0.8103.78` with recompiled native modules plus new `shared-texture.node`, expands `sandbox-preload.js` with Web Worker RPC and structured-clone serialization, adds `application-websocket-preload.js`, `mcp-app-permission-declarations-v2`, and the `cua_node` Windows `window3` automation API, while keeping all 95 MCP tool names and 8 plugin `.mcp.json` manifests unchanged in count (full per-tool interface semantics not runtime-verified).
- **Feature-Gated Skill Import, Cloud Previews, Worktrees & UI Strings (Static Gate/String Evidence)**: Ships main-process and primary UI bundle gates and strings aligned with the `26.1111.21308` line—including `claude-code-local-skills` / `codex-app-synced-skill-import`, `codex_desktop_cloud_previews`, `codex_app_worktrees`, `mcp_lazy_stdio_startup`, automation inbox read-state actions, stop-turn confirmation, Spaces thumbnails, November 2026 DocuSign/HubSpot/Klaviyo connector IDs, College Plan / Birthday deep links, the Quartz icon, and the inline-SVG shimmer loader (gate/string presence does not confirm live user rollout).

---

## Latest Linux / macOS Desktop Release: 26.1111.21308 (Linux / macOS, 2026-11-13)

See [codex/2026-11-13_26.1111.21308.md](codex/2026-11-13_26.1111.21308.md) for highlights, or [full/codex/2026-11-13_26.1111.21308.md](full/codex/2026-11-13_26.1111.21308.md) for full technical details.

- **Claude Code & Cursor Skill Import, Cloud Previews & Expanded Worktrees**: Automatically detect and import local custom skills (`SKILL.md`) from Claude Code and Cursor, open and manage live Cloud Previews, and configure Git Worktrees via a dedicated settings page, branch setup modal, move-to-worktree dialog, and linked Git checkouts.
- **Automation Inbox, Global Search, Spaces & Turn Controls**: Manage background automation runs in an inbox with unread run counters and mark-all-read actions, confirm before stopping active turns, search across workspaces with Global Search, organize Spaces with thumbnails and custom sidebar order, and convert local projects directly into chats.
- **Richer Interactive MCP Apps, November Connectors & Faster MCP Startup**: Run MCP App widgets with background Web Workers and per-origin permissions, lazily start local stdio MCP servers, and use updated November 2026 DocuSign/HubSpot/Klaviyo connectors, restored Office workbooks, the Quartz app icon, and a redesigned startup shimmer screen.

---

## Recent Releases on Other Platforms

- **Desktop (macOS / Linux) `26.1106.51428` (2026-11-11)** — [Highlight](codex/2026-11-11_26.1106.51428.md) · [Full Detail](full/codex/2026-11-11_26.1106.51428.md)
  - Multi-account management with seamless workspace switching and tiered sign-out, Code Review PR pinning, Pages collaborative documents, in-image text editing, wide-mode charts, and `gpt-5-t-mini` support.
- **Desktop (Linux / macOS) `26.1103.60933` (2026-11-09)** — [Highlight](codex/2026-11-09_26.1103.60933.md) · [Full Detail](full/codex/2026-11-09_26.1103.60933.md)
  - Safer multi-account sidebar state sync, clearer composer restriction notices under workspace policies, inline response annotations & Page context citations, and confirmation prompts before deleting threads.
- **Android `1.2026.314` (2026-11-16 APKPure)** — [Highlight](codex/2026-11-16_android-1.2026.314.md) · [Full Detail](full/codex/2026-11-16_android-1.2026.314.md)
  - Embedded `RmcpHttp2Server` with bundled Netty `4.1.140.Final` and signed RMCP grant strings, MCP Discovery/Skills types, `thread/delete` RPC, mobile Codex Remote UI wiring, `CALL_PHONE` / `FOREGROUND_SERVICE_MEDIA_PLAYBACK` permissions, `DeviceNotificationListener` / `ReadAloudPlaybackService`, and QR login / Wallet / commerce / learning / `"dot"` static modules.
- **Android `1.2026.300` (2026-10-31)** — [Highlight](codex/2026-10-31_android-1.2026.300.md) · [Full Detail](full/codex/2026-10-31_android-1.2026.300.md)
  - Pair an Android phone as an encrypted remote execution environment for Codex with interactive mobile approval dialogs, alongside Health Connect integration, shopping assistant cards, browser sign-in handoff, and 1Password / OTP autofill.
