# ZCode Desktop Latest Changes

English | [简体中文](zh-CN/zcode.md) · **Highlight** | [Full Detail](full/zcode.md)

> See [zcode/README.md](zcode/README.md) for the complete five-platform index (`mac`, `win`, `ubuntu`, `ios`, `android`) covering all 126 historical releases (`0.1.7` → `4.2.1` across `mac` / `win` / `ubuntu`; intermediate releases between `3.18.2` and `4.1.2`—including the `4.0.0` baseline and unannounced CDN `4.1.0`—are not yet cataloged separately; standalone `ios` / `android` unreleased).

## 4.2.1 (2026-12-15)

Official public release (`Released Dec 15, 2026`; static diff strictly compares **`4.2.0 → 4.2.1`** across Windows `x64`, macOS `arm64`, and Linux `x64`, promoted across update channels `1`/`2`/`3` while GitHub Releases remained at `v4.0.0`). See [zcode/2026-12-15_4.2.1.md](zcode/2026-12-15_4.2.1.md) for highlights, or [full/zcode/2026-12-15_4.2.1.md](full/zcode/2026-12-15_4.2.1.md) for full technical details.

- **Conversation Action Undo/Redo & Workflow Quota Pause Controls**: Adds one-click undo/redo for local session `pin`/`unpin`/`archive` actions backed by SQLite optimistic revisions, displays a workflow quota-pause reminder card with countdowns and model-change notes, persists per-workflow Auto-Continue toggles across restarts, and hides the quota banner purchase CTA when a resource pack is already owned (`canPurchase`).
- **Windows File Associations Fixed (Non-Hijacking)**: Switches Windows NSIS file-association registration to namespaced `dev.zcode.app.*` ProgIds under `OpenWithProgids` so ZCode no longer overrides default apps, adds backup/restoration of prior default associations on cleanup, and calls `SHChangeNotify` to refresh Explorer immediately.
- **Computer Use (CUA) & Model Diagnostics Fixes**: Stops re-dispatching accessibility writes as synthetic keystrokes (fixing duplicate inputs/observations), switches broker response decoding to incremental UTF-8 (`StringDecoder`) to fix garbled Chinese text, enforces a key-name allowlist, adds `unverified` commit receipts for web form fills, surfaces classified model-unavailable errors before sending a message, and strips custom server URLs from connection-test telemetry (`base_url_host` categories).
- **Bash Parser Rewrite, Git Repo Guard, Agent Safety & Unannounced Changes**: Rewrites the Bash parser with nesting-depth bounds to prevent quote-pattern hangs, restricts `git -C` / compound directory changes to the current repository (`dev:ino` root matching), aborts in-flight requests immediately on repetition-loop interception, binds team plan seat keys to normalized `customerNumber` IDs, removes `ARGV0` from Linux AppImage child environments, and adds unannounced `Bash` `MEMORY.md` redirection blocking (`memory.index.generated`), task-sync offline write draining, `cli_deleted` SQLite trigger integration, and expanded ASR error mapping (Electron `44.7.0` and `zcode-builtin.json` unchanged).

---

## 4.2.0 (2026-12-08)

Official public release (`Released Dec 8, 2026`; static diff strictly compares **`4.1.2 → 4.2.0`** across Windows `x64`, macOS `arm64`, and Linux `x64`, promoted across update channels `1`/`2`/`3` while GitHub Releases remained at `v4.0.0`). See [zcode/2026-12-08_4.2.0.md](zcode/2026-12-08_4.2.0.md) for highlights, or [full/zcode/2026-12-08_4.2.0.md](full/zcode/2026-12-08_4.2.0.md) for full technical details.

- **Official Google API, Gemini 4, MiniMax M4 & Expanded TokenHub**: Adds official Google dual-protocol support (`google-interactions` with stateless `store: false` and `google-generative-ai`) plus 4 Gemini 4 models (`1M` context, full multimodal), prepends `MiniMax-M4` across built-in providers, and expands Tencent TokenHub to **15 (China)** / **14 (International)** aggregated models.
- **Booster Packs, Open With ZCode & Attachment/Sub-Agent Upgrades**: Ships end-to-end Booster Pack quota & embedded purchase flows (gated per region by remote rollout flags), attaches files opened with ZCode across 29 extensions with local image preview (registered in macOS `Info.plist` & Windows NSIS; Linux `.desktop` lacks document MIME types), raises session attachment limits `8 → 10`, and adds inline sub-agent name & case-insensitive reserved-name validation.
- **Agent Repetition Guards, Memory Confirmation & Workflow/Auth Hardening**: Adds streaming output/thinking compression-ratio & duplicate tool-call loop detection (auto-resending up to 2 times) plus repeated tool-result reminders, restores default-mode confirmation before editing memory files, enforces workflow `world.run` declared-command allowlists, persists Z.AI business tokens immediately on login with 401 re-login prompts, and truncates oversized skill descriptions (`> 1,024` chars) with warnings.
- **Transactional Data Migration, Verified Windows Uninstall, Fail-Closed Logs & Unannounced Changes**: Adds receipt-verified data-directory migration (`PRAGMA integrity_check`, `REINDEX`, symlink & Windows install-dir blocking) and fixes project memory lookup after relocating data, adds strict UTF-8 & reparse-point `.zcode-install-manifest` checks in the Windows NSIS uninstaller, unifies fail-closed `[REDACTED]` feedback log sanitization (removing CLI model I/O payloads), fixes Git branch diffs/conflicts/multi-file expand, SFTP disconnect hangs, Linux stationary rounded-corner clipping, and Windows 125% DPI key input underlines; unannounced changes include Bot storage corruption backup/recovery and lowering `GLM-5.3`/`GLM-5.4` context windows `1M → 500K` (and removing `GLM-5.4` from Offpeak Idle Plans).

---

## 4.1.2 (2026-12-01)

Official public release (`Released Dec 1, 2026`; static diff strictly compares **`4.0.0 → 4.1.2`** across Windows `x64`, macOS `arm64`, and Linux `x64`, promoted across update channels `1`/`2`/`3` while GitHub Releases remained at `v4.0.0`). See [zcode/2026-12-01_4.1.2.md](zcode/2026-12-01_4.1.2.md) for highlights, or [full/zcode/2026-12-01_4.1.2.md](full/zcode/2026-12-01_4.1.2.md) for full technical details.

- **Chrome / Edge MV3 Extension Bridge & Default Browser**: Bundles `ZCode Browser Connector` (v0.1.3) and a local WebSocket/CDP 1.3 bridge so browser tasks can control your Chrome or Edge, with a **Default Browser** setting that fails explicitly (`backend_unavailable`) instead of silently falling back when unconnected.
- **Remote Project Worktrees & Settings → Worktrees Page**: Removes local-only worktree restrictions, supports empty-repository (`unborn-head`) initialization and native Windows remote shell detection, and centralizes management in **Settings → Worktrees**.
- **GLM-5.4, Auto GLM-5.3-Flash Sub-Agent Pairing & Runtime Upgrades**: Adds `GLM-5.4` (`1M` context, image/video/PDF) across built-in presets, pairs default built-in sub-agents with `GLM-5.3-Flash` on Coding Plans (for both `GLM-5.4` and `GLM-5.3`), adds background sub-agent `parked` status, paginated on-demand reading for PDFs over 10 pages, and latest-round file change review.
- **5 New UI Locales, Preview Upgrades & Security Hardening**: Adds `es-ES`/`pt-BR`/`id-ID`/`hi-IN`/`tr-TR` (`5 → 10` languages), searchable right-pane new tabs, Recent page thumbnails, direct text/PDF/video/Office previews (`.ts` fix) and `512 KB` large-text preview, MCP shared project process toggle, file-tree/Changes Git Commit & Push, uncapped annotations, Windows-exclusive native DigiCert EV Authenticode verifier (`zcode-update-signature.exe`), Git `filter.*` hardening, HMAC-validated local HTML preview & write-back checks, UTF-16 lone-surrogate sanitization, plus unannounced `uniq` overwrite guard and archive deletion ownership verification.

---

## Earlier Cataloged Release: 3.18.2 (2026-11-13)

Official public release succeeding [3.17.2](zcode/2026-11-02_3.17.2.md) (`Released Nov 13, 2026`, accumulating preview builds `3.18.0` and `3.18.1` below). See [zcode/2026-11-13_3.18.2.md](zcode/2026-11-13_3.18.2.md) for highlights, or [full/zcode/2026-11-13_3.18.2.md](full/zcode/2026-11-13_3.18.2.md) for full technical details.

- **Seamless Sign-In Preservation After Data Directory Migration**: Automatically shares the OS keyring decryption key with the newly copied credentials folder when switching data storage directories so accounts stay signed in without re-authenticating.
- **Linux Login Fallback Without System Keyring**: Automatically falls back to a permission-hardened (`0600`) local private key file on Linux desktops when no system Secret Service keyring is available.
- **Standalone Start Plan Access for Mainland China (`zai_cn`) Accounts**: Decouples Start Plan session credentials from full OAuth tokens and maps `zai_cn` accounts into the BigModel Start Plan family so China accounts can use Start Plan benefits without linking BigModel first.
- **Windows Update Check Fix**: Fixed checking for updates failing on Windows under system restrictions or when paths contain special characters.

---

## 3.18.1 (2026-11-11)

See [zcode/2026-11-11_3.18.1.md](zcode/2026-11-11_3.18.1.md) for highlights, or [full/zcode/2026-11-11_3.18.1.md](full/zcode/2026-11-11_3.18.1.md) for full technical details.

- **Guided Microphone Permission Reset & macOS Font Smoothing**: Added a multi-step voice permission guide popover supporting one-click macOS microphone permission reset across 5 languages, plus a macOS-exclusive "Font Smoothing" toggle in Settings.
- **Sidebar, Browser Picker & Updater Fixes**: Allowed dragging the chat bar narrower, stopped browser element selection from switching to full view or blocking content, fixed mainland China website login and leftover updater process issues, and included sanitized memory snapshots in exported logs.

---

## Recent Major Release: 3.18.0 (2026-11-10)

See [zcode/2026-11-10_3.18.0.md](zcode/2026-11-10_3.18.0.md) for highlights, or [full/zcode/2026-11-10_3.18.0.md](full/zcode/2026-11-10_3.18.0.md) for full technical details.

- **Voice Input, Parallel Git Worktrees & Extensions**: Added real-time composer voice dictation, isolated Git Worktree parallel tasks & message forking, an Extensions marketplace with tiered session permissions, and a built-in Design system with visual click-to-edit inside the built-in browser.
- **Multi-Session Coordination, Share Management & Global Languages**: Added multi-session orchestration, proactive plugin recommendations, in-place message editing, expiring share links with a Share Management page, bulk permanent archive cleanup, `zai_cn` multi-account switching, OS keyring protection, Japanese/Korean/Russian UI locales, and ZCode Sites traffic analytics.
