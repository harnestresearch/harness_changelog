# Harness Changelog (Full Technical Detail)

English | [简体中文](../zh-CN/full/README.md) · [Highlight](../README.md) | **Full Detail**

In-depth technical diff changelogs across major AI agent harnesses (`mac`, `win`, `ubuntu`, `ios`, `android`), covering main/renderer bundle diffs, embedded CLI & engine updates, IPC/RPC/MCP protocol surfaces, runtime flags, and dependency changes.

> Looking for concise user-facing release notes? Switch to the default **[Highlight](../README.md)** edition.

## Latest Technical Changelogs

| Harness | Latest Version | Release Date | Latest Technical Summary | Full Technical Index | Highlight Edition |
|---|---|---|---|---|---|
| **Antigravity** | `2.38.0` (Hub) / `2.10.0` (IDE) | 2026-12-03 / 2026-12-04 | [antigravity.md](antigravity.md) | [antigravity/](antigravity/README.md) (13 releases) | [../antigravity/](../antigravity/README.md) |
| **Claude** | `18.35363.2` (`mac`, `win`) / `5.11492.5` (`ubuntu`) / `1.261205.13` (`android`) / `1.261109.19` (`ios`) | 2026-12-06 | [claude.md](claude.md) | [claude/](claude/README.md) (547 releases) | [../claude/](../claude/README.md) |
| **ChatGPT / Codex** | `26.1201.5006.0` (`win`) / `26.1201.41126` (`mac`, `ubuntu`) / `1.2026.328` (`android`) / `1.2026.307` (`ios`) | 2026-12-05 | [codex.md](codex.md) | [codex/](codex/README.md) (426 unified releases) | [../codex/](../codex/README.md) |
| **Cursor** | `3.33.23` / `1.17.0` (`ios`) | 2026-12-04 | [cursor.md](cursor.md) | [cursor/](cursor/README.md) (450 releases) | [../cursor/](../cursor/README.md) |
| **DSH (DeepSeek Harness)** | `0.2.3-alpha.4` (prerelease) | 2026-12-05 | [dsh.md](dsh.md) | [dsh/](dsh/README.md) (7 releases) | [../dsh/](../dsh/README.md) |
| **Grok Bot** | `1.7.0` / `1.29.0` (`android`) / `1.25.0` (`ios`) | 2026-12-03 | [grok-bot.md](grok-bot.md) | [grok-bot/](grok-bot/README.md) (118 releases) | [../grok-bot/](../grok-bot/README.md) |
| **Kimi** | `3.2.31` (`mac`, `win`) / `3.2.1` (`android`) / `3.1.8` (`ios`) | 2026-12-04 | [kimi.md](kimi.md) | [kimi/](kimi/README.md) (189 releases) | [../kimi/](../kimi/README.md) |
| **Qoder** | `0.6.2` (`mac`, `win`, `ubuntu`) / `1.46.0` (`ios`) / `2.1.0` (`android`) | 2026-12-06 | [qoder.md](qoder.md) | [qoder/](qoder/README.md) (65 releases) | [../qoder/](../qoder/README.md) |
| **WorkBuddy** | `5.9.4` (`5.11.0` CN) / `2.9.1` | 2026-11-13 | [workbuddy.md](workbuddy.md) | [workbuddy/](workbuddy/README.md) (133 releases) | [../workbuddy/](../workbuddy/README.md) |
| **ZCode** | `4.1.2` | 2026-12-01 | [zcode.md](zcode.md) | [zcode/](zcode/README.md) (124 releases) | [../zcode/](../zcode/README.md) |

## Structure of `full/`

- `full/<harness>.md`: Technical deep-dive summary of the latest analyzed release(s) for each harness.
- `full/<harness>/README.md`: Complete reverse-chronological technical release index.
- `full/<harness>/YYYY-MM-DD_<version>.md`: Per-version technical diff changelog (architecture, main/renderer bundles, RPC/MCP protocol changes, runtime flags, dependencies, and binary/archive diff details).

## License

This repository is licensed under **[CC BY-NC 4.0](../LICENSE)** (Creative Commons Attribution-NonCommercial 4.0 International — Non-Commercial use only).
