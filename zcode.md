# ZCode Desktop Latest Changes

English | [简体中文](zh-CN/zcode.md) · **Highlight** | [Full Detail](full/zcode.md)

> See [zcode/README.md](zcode/README.md) for the complete five-platform index (`mac`, `win`, `ubuntu`, `ios`, `android`) covering all 124 historical releases (`0.1.7` → `4.1.2` across `mac` / `win` / `ubuntu`; intermediate releases between `3.18.2` and `4.1.2`—including the `4.0.0` baseline and unannounced CDN `4.1.0`—are not yet cataloged separately; standalone `ios` / `android` unreleased).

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
