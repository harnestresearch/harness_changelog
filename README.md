# Harness Changelog

English | [简体中文](zh-CN/README.md) · **Highlight** | [Full Detail](full/README.md)

Curated multi-platform (`mac`, `win`, `ubuntu`, `ios`, `android`) version changelogs across major AI agent harnesses and desktop/mobile clients.

> **Two Reading Modes**:
> - **Highlight (Default — `/` & `zh-CN/`)**: Concise, user-perceivable release highlights focusing on product features, UI/UX improvements, integrations, and fixes.
> - **[Full Detail](full/README.md) (`full/` & `zh-CN/full/`)**: Deep technical changelogs covering runtime/engine upgrades, IPC/RPC & MCP protocol diffs, named bundle changes, environment flags, and dependency diffs.

## Latest Releases Overview

| Harness | Latest Version | Release Date | Latest Highlights | Full Version History (Highlight) | Full Technical Detail |
|---|---|---|---|---|---|
| **Antigravity** | `2.38.0` (Hub) / `2.10.0` (IDE) | 2026-12-03 / 2026-12-04 | [antigravity.md](antigravity.md) | [antigravity/](antigravity/README.md) (13 releases) | [full/antigravity/](full/antigravity/README.md) |
| **Claude** | `18.35363.2` (`mac`, `win`) / `5.11492.5` (`ubuntu`) / `1.261205.13` (`android`) / `1.261109.19` (`ios`) | 2026-12-06 | [claude.md](claude.md) | [claude/](claude/README.md) (547 releases) | [full/claude/](full/claude/README.md) |
| **ChatGPT / Codex** | `26.1201.5006.0` (`win`) / `26.1201.41126` (`mac`, `ubuntu`) / `1.2026.328` (`android`) / `1.2026.307` (`ios`) | 2026-12-05 | [codex.md](codex.md) | [codex/](codex/README.md) (426 unified releases) | [full/codex/](full/codex/README.md) |
| **Cursor** | `3.33.23` / `1.17.0` (`ios`) | 2026-12-04 | [cursor.md](cursor.md) | [cursor/](cursor/README.md) (450 releases) | [full/cursor/](full/cursor/README.md) |
| **DSH (DeepSeek Harness)** | `0.2.3-alpha.4` (prerelease) | 2026-12-05 | [dsh.md](dsh.md) | [dsh/](dsh/README.md) (7 releases) | [full/dsh/](full/dsh/README.md) |
| **Grok Bot** | `1.7.0` / `1.29.0` (`android`) / `1.25.0` (`ios`) | 2026-12-03 | [grok-bot.md](grok-bot.md) | [grok-bot/](grok-bot/README.md) (118 releases) | [full/grok-bot/](full/grok-bot/README.md) |
| **Kimi** | `3.2.31` (`mac`, `win`) / `3.2.1` (`android`) / `3.1.8` (`ios`) | 2026-12-04 | [kimi.md](kimi.md) | [kimi/](kimi/README.md) (189 releases) | [full/kimi/](full/kimi/README.md) |
| **Qoder** | `0.6.2` (`mac`, `win`, `ubuntu`) / `1.46.0` (`ios`) / `2.1.0` (`android`) | 2026-12-06 | [qoder.md](qoder.md) | [qoder/](qoder/README.md) (65 releases) | [full/qoder/](full/qoder/README.md) |
| **WorkBuddy** | `5.9.4` (`5.11.0` CN) / `2.9.1` | 2026-11-13 | [workbuddy.md](workbuddy.md) | [workbuddy/](workbuddy/README.md) (133 releases) | [full/workbuddy/](full/workbuddy/README.md) |
| **ZCode** | `4.1.2` | 2026-12-01 | [zcode.md](zcode.md) | [zcode/](zcode/README.md) (124 releases) | [full/zcode/](full/zcode/README.md) |

## Directory Structure

- **Edition Layout**:
  - Root (`/`) and [`zh-CN/`](zh-CN/README.md) serve the **Highlight** edition by default (purely user-perceivable changes).
  - [`full/`](full/README.md) and [`zh-CN/full/`](zh-CN/full/README.md) serve the **Full Detail** edition (rich technical & binary/protocol diff details).
  - Every page includes a top bar to switch seamlessly between `English | 简体中文` and `Highlight | Full Detail`.
- **Overview Files (`<harness>.md`)**: Summarize the latest analyzed release (and adjacent baseline) for each client.
- **Client Directories (`<harness>/`)**:
  - `<harness>/README.md`: Reverse-chronological (`Newest → Oldest`) release index across all 5 platforms.
  - `<harness>/YYYY-MM-DD_<version>.md`: Individual release changelog prefixed with its release date so folders sort chronologically.

## License

This repository is licensed under **[CC BY-NC 4.0](LICENSE)** (Creative Commons Attribution-NonCommercial 4.0 International). Commercial use is strictly prohibited without prior written permission.
