# Cursor Latest Changes

English | [简体中文](zh-CN/cursor.md) · **Highlight** | [Full Detail](full/cursor.md)

> See [cursor/README.md](cursor/README.md) for the complete five-platform index (`mac`, `win`, `ubuntu`, `ios`, `android`) covering all 450 releases (430 Desktop releases up to `3.33.23` + 20 iOS releases up to `ios-1.17.0`; intermediate desktop releases between `3.30.14` and `3.32.10`—including `3.32.4`—are not yet cataloged in this repository; standalone Android unreleased).

## 3.33.23 (2026-12-04)

See [cursor/2026-12-04_3.33.23.md](cursor/2026-12-04_3.33.23.md) for highlights, or [full/cursor/2026-12-04_3.33.23.md](full/cursor/2026-12-04_3.33.23.md) for full technical details. _(Official CDN release times: Windows `x64` User Setup `2026-12-04 15:15:06` UTC+8 / `07:15:06` GMT, Windows `x64` System Setup & macOS `15:15:04` UTC+8 / `07:15:04` GMT, Ubuntu/Linux `15:19:16` UTC+8 / `07:19:16` GMT; no official release notes published for `3.33.23`. Compares **`3.32.25 → 3.33.23`**. Code-level static diff covers Linux `x86_64` AppImage; Windows/macOS verified for package identity and shared build commit only; iOS out of scope.)_

### Highlights

- **Local Daemon Cloud-Session Bridge & Redesigned Sign-In Flow**: Gives `agent-host-daemon` its first cloud-sessions bridge (`launch`/`attach`/`send` for cloud `bc-` sessions with GitHub/Origin repo providers), and overhauls authentication with a pending sign-in link confirmation lifecycle, `switch_proof` multi-account switching, Castle anti-abuse scoring, app-attestation hooks, and active-session metadata (`last_active_at`/`last_ip`/`last_location`/`client_type`).
- **Linux Binary Renamed to `grokbuild`, Auto-Update Recovery & New UI Surfaces**: Renames the Linux Electron executable `cursor → grokbuild` (byte-identical Electron `43.8.9`, desktop entries/`bin`/`AppRun` synced), adds auto-update failure dialogs and Linux AppImage writable-folder guidance, wires gated message emoji reactions + emoji picker dataset, adds conversation content search copy, `cursor-light-warm` theme, `pt-PT`/`sv` locales, gated onboarding surveys/Connect cards, and three-tier VSIX block messages.
- **Enterprise Governance, MCP URL Hardening & Frozen Tools/Remote Control**: Expands admin controls (service-account budgets, xAI Profile/Connected Apps, GrokBot attribute wall & spend/ROI, Tailnet shared devices, mixed-host Bitbucket/Azure DevOps repos), adds MCP resource URL validation, URL elicitation, default-off OAuth CIMD, and structured approval-reason labels (`AgentHostApprovalReasonKind`), and modularizes `molten` (`~700 KB` net shrink, removing `dune-devtools` and `@pierre/highlights`) while keeping built-in agent tools and Remote Control frozen.

---

## Earlier Cataloged Release: 3.32.25 (2026-12-02)

See [cursor/2026-12-02_3.32.25.md](cursor/2026-12-02_3.32.25.md) for highlights, or [full/cursor/2026-12-02_3.32.25.md](full/cursor/2026-12-02_3.32.25.md) for full technical details. _(Official CDN release times: Windows `x64` User Setup `2026-12-02 06:02:08` UTC+8 / `2026-12-01 22:02:08` GMT, Windows `x64` System Setup & macOS `06:02:07` UTC+8 / `22:02:07` GMT, Ubuntu/Linux `06:06:25` UTC+8 / `22:06:25` GMT; no official release notes published for `3.32.25`. Compares **`3.32.24 → 3.32.25`**. Code-level static diff covers Linux `x86_64` AppImage; Windows/macOS verified for package identity and shared build commit only; iOS out of scope.)_

### Highlights

- **SSH Askpass Security Overhaul & Daemon Exit Log Redaction**: Replaces plaintext env-var SSH askpass secret passing with symlink-safe secret files, per-request nonce + HMAC-SHA256 authentication (`timingSafeEqual`), strict single-principal Windows directory/named-pipe ACLs (blocking reparse points), and automatic secret/PII redaction (`<|SECRET_TEXT_OMITTED|>`) on daemon crash-exit logs.
- **Enterprise Root CA / Proxy Support & Chat Importer Reliability**: Loads OS system root certificates asynchronously in `agent-host-daemon` (5 s worker-thread timeout + safe fallback) with `HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY` routing, migration spool limits, and shell backpressure controls; adds V8-heap-scaled checkpoint read budgets, disk-full detection (`ENOSPC`/SQLite full), crash recovery, and repeated-crash session set-aside in the chat importer.
- **Remote Extension Host Circuit Breaker, REST MCP Auth & Frozen Baseline**: Stops remote extension host reconnect loops after 3 drops in 5 minutes (sole new NLS prompt + fast Agent Host bridge fail), unifies extension install-block diagnostics across shared/CLI processes, injects Cursor Bearer tokens for Cursor-hosted REST MCP servers, and keeps Electron `43.8.9`, RPCs (`2,951`), gates (`1,126`), dynamic configs (`298`), tools (`74`), and branding unchanged (sole proto addition: `BackgroundComposer.windows_workspace_root_path`).

---

## Earlier Cataloged Release: 3.32.24 (2026-12-01)

See [cursor/2026-12-01_3.32.24.md](cursor/2026-12-01_3.32.24.md) for highlights, or [full/cursor/2026-12-01_3.32.24.md](full/cursor/2026-12-01_3.32.24.md) for full technical details. _(Official CDN release times: Windows `x64` User Setup `2026-12-01 03:48:13` UTC+8 / `2026-11-30 19:48:13` GMT, Windows `x64` System Setup & macOS `03:48:12` UTC+8 / `19:48:12` GMT, Ubuntu/Linux `03:52:10` UTC+8 / `19:52:10` GMT; no official release notes published for `3.32.24`. Compares **`3.32.10 → 3.32.24`**. Code-level static diff covers Linux `x86_64` AppImage; Windows/macOS verified for package identity and shared build commit only; iOS out of scope.)_

### Highlights

- **Grok Build Brand Transition & Dual-Track CLI**: Switches visible branding to **`Grok Build`** (`Name=Grok Build` desktop entry, `displayBrand`/`cliCommandName` → `grok-build` in `product.json`) while keeping runtime identity (`applicationName`, executable, icon, WMClass, data dir, URL handler) on `cursor`; ships a parallel `grok-build` CLI + bash/zsh completions, dangling shell-symlink Repair prompts, and renames the macOS CDN download to `GrokBuild-darwin-universal.dmg`.
- **Gated Unboxing Modal Refresh & Granular Extension-Signature Copy**: Updates the default-off Grok Build unboxing modal (*"Cursor is the app's old name"*, four cards noting *"OpenAI models are back alongside Grok, Claude, and more"*, sidebar replay entry, and an optional in-app ads delivery path behind default-`false` gates), and adds `+30` extension-signature-block localized messages (clock skew, corrupt download, custom/org gallery, offline, HTTP 407 proxy auth, TLS, permissions/antivirus lock, scanner errors, Remote variants, and quick-action buttons).
- **Backward-Compatible Agent Host Field Extensions & Frozen Baseline**: Adds 6 optional proto fields (zero new RPCs/services/enums)—host-fired turn hooks, incremental history turn counts, migration turn-yielding / missing-blob signals, and per-account ad read tracking—plus `+4` default-`false` gates (zero flips) and new daemon storage/event modules, while Electron `43.8.9`, agent tools, `cursor-mcp`, Remote Control, mobile contracts, and security remain unchanged.

---

## Earlier Cataloged Release: 3.32.10 (2026-11-26)

See [cursor/2026-11-26_3.32.10.md](cursor/2026-11-26_3.32.10.md) for highlights, or [full/cursor/2026-11-26_3.32.10.md](full/cursor/2026-11-26_3.32.10.md) for full technical details. _(Official CDN release times: Windows & macOS `2026-11-26 14:23:54` UTC+8 / `06:23:54` GMT, Ubuntu/Linux `2026-11-26 14:28:03` UTC+8 / `06:28:03` GMT; no official release notes published for `3.32.10`. Strictly compares **`3.32.4 → 3.32.10`**; `3.30.14` is **not** the baseline. Code-level static diff covers Linux `x86_64` AppImage; Windows/macOS verified for package identity and shared build commit only.)_

### Highlights

- **Agents Window Switcher Copy (Beta vs. Built-in)**: Adds 10 localized strings (`Restart to Switch to Beta Agents Window`, `Restart to Switch to Built-in Agents Window`, and `Restarting` progress variants) for switching between the beta (`molten`) and built-in Agents Window—the sole user-visible localized copy change in this patch.
- **Backward-Compatible Cloud Voice-Call Protocol Extensions**: Extends three existing voice-call messages (zero new RPCs): cloud voice tool execution adds steering preference (`prefer_steer`), deduplication (`idempotency_key`), message tracking (`message_id`), and `handover`/`parked` handoff states, while real-time voice session plans gain context fields (`situation_brief`, `situation_open_ask`, `recent_conversation`, `keyterms`).
- **Three Dormant Default-Off Gates & Frozen Baseline**: Adds `composer_stored_chat_guard` (stored-chat conflict / daemon-lag guard), `cursor_vscode_db_import` (VS Code DB state import gate paired with daemon import-lineage & post-import checkpoint modules), and `desktop_windows_unattended_update` (Windows unattended update switch), all default `false` with zero default flips—while Electron `43.8.9`, agent tools, MCP, Remote Control, mobile contracts, and security remain unchanged.

---

## Earlier Cataloged Release: 3.30.14 (2026-11-14)

See [cursor/2026-11-14_3.30.14.md](cursor/2026-11-14_3.30.14.md) for highlights, or [full/cursor/2026-11-14_3.30.14.md](full/cursor/2026-11-14_3.30.14.md) for full technical details. _(CDN release time: `2026-11-14 04:27` UTC+8 / `2026-11-13 20:27:26` GMT; not yet listed on the official Cursor changelog.)_

### Highlights

- **Live Web App Publishing ("Deploy App", Feature-Gated)**: Ships default-off client support for turning prototypes built in chat into live, shareable web apps (*"Build Live, Shareable Apps with Cursor"* / *"Deploy Folder"*), including deploy-intent suggestions in chat, cloud project migration (excluding dependencies, build output, and `.env` files), publish proposal confirmation, app update/redeploy/unpublish controls, and local dev-server preview cards.
- **Granular Team Repository & Path Glob Governance**: Expands enterprise team repository allowlists and blocklists from whole-repository URL matching to wildcard repositories (`*`), organization URL globs (`org-*`), and in-repository file path glob rules—defaulting to blocking unapproved paths when a team allowlist is active (while exempting Cursor's own data directory).
- **Zen Mode Option, Grok Config Support & Electron `43.8.9` Update**: Adds *"Hide Tab Bar in Zen Mode"* copy in the Agents surface, records subagent types on side chats, distinguishes calling window layouts in the local agent daemon, adds desktop support for reading `~/.grok` configs and submitting Grok feedback, and upgrades Electron `43.8.4` → `43.8.9` across macOS, Windows, and Linux.

---

## Earlier Cataloged Release: 3.30.8 (2026-11-12)

See [cursor/2026-11-12_3.30.8.md](cursor/2026-11-12_3.30.8.md) for highlights, or [full/cursor/2026-11-12_3.30.8.md](full/cursor/2026-11-12_3.30.8.md) for full technical details. _(Package release times: Win/macOS `2026-11-12 06:23` UTC+8, Linux `2026-11-12 10:26` UTC+8; not yet listed on the official Cursor changelog.)_

### Highlights

- **Enterprise MCP Policies, Step-Up Auth & Session Governance**: Enforces team MCP server allowlists, denylists, Cloud Agent allowlists, and per-tool/read-only access policies in the desktop client with clear block explanations, alongside Step-Up secondary authentication, third-party OAuth app controls, API key inventory, and member session revocation.
- **Expanded Remote Control Actions & Cryptographic Pairing Proof**: Remote controllers (including Cursor iOS) can now archive, pin, or mark sessions unread, restore local file checkpoints, manage local MCP servers, and monitor daemon reports—backed by a new cryptographic `pairing_proof` pairing step.
- **MCP Event-Triggered Automations, Team Access Tool & Airlock Controls**: Trigger background automations from MCP server events, return interactive MCP app documents, connect to Kalshi, share MCP state across Git worktrees, manage collaborator access (`manage_access`), gate local turns with Orbit Airlock (Docker/Podman), and relaunch updates while idle—plus default-off *"Cursor is now Grok Build"* and `molten` Agents Window rollouts.

---

## Recent Architectural Baseline: 3.28.7 (2026-11-03)

See [cursor/2026-11-03_3.28.7.md](cursor/2026-11-03_3.28.7.md) for highlights, or [full/cursor/2026-11-03_3.28.7.md](full/cursor/2026-11-03_3.28.7.md) for full technical details.

### Highlights

- **Dedicated Agents Window Alongside Classic IDE**: Work in either the full code editor or the streamlined Agents Window optimized for managing parallel local and cloud agent conversations, reviewing diffs, and configuring remote access.
- **Steer Local Agents from Your Phone (Remote Control)**: Pair your computer with the Cursor iOS app using a verified 6-character display code so you can direct local tasks remotely while file edits, searches, and terminal commands continue executing on your own machine—complete with an optional "Keep this computer awake" toggle and one-tap handoff to move local sessions to the cloud.
- **Multi-Agent Swarms, Tracked Tasks, Canvas & PR Code Tours**: Orchestrate parallel subagents and background tasks, collaborate on visual Canvas artifacts, generate interactive Pull Request Code Tours, inspect context token usage breakdowns, and search semantically across repositories.
- **Built-in Browser Automation & Desktop Computer Use**: Inspect, navigate, click, type, and debug live web apps through the built-in IDE browser (including console/network logs and screenshots) and automate authorized desktop GUI workflows on macOS and Windows.
- **Mobile Live Activity Sync & Enterprise Governance**: Supports lock-screen Live Activity progress updates for up to 8 concurrent agents on iOS, granular tool/connector allowlists, and organization-level self-hosted/remote-control administrative policies.

---

## Recent Architectural Baseline: 3.24.12 (2026-10-09)

See [cursor/2026-10-09_3.24.12.md](cursor/2026-10-09_3.24.12.md) for highlights, or [full/cursor/2026-10-09_3.24.12.md](full/cursor/2026-10-09_3.24.12.md) for full technical details.

### Highlights

- **Isolated & Sandboxed MCP Host Process**: Runs external MCP tool servers inside a dedicated background process with OS-level filesystem and network sandboxing so slow or misbehaving integrations never freeze the editor.
- **Built-in IDE Browser & Desktop Computer Use**: Ships two zero-setup built-in automation providers—a 16-tool IDE Browser controller (navigation, accessibility snapshots, clicking, typing, tab management, console messages, and network request inspection) and a 17-tool Desktop Computer Use controller on macOS and Windows.
- **Remote Connectors with OAuth, Placement Control & Interactive UI**: Supports remote HTTP/SSE connectors with automatic OAuth sign-in, server-vs-client execution placement options, per-server tool filtering, `.env` variable loading, and rich interactive HTML app views inside chat.
- **Project Server Security Approvals & Cross-App Discovery**: Automatically requires user re-approval whenever a project's shared MCP configuration changes, supports wildcard allowlists and enterprise admin policies, and optionally discovers existing MCP configs from Claude Desktop, Windsurf, and VS Code workspaces.
