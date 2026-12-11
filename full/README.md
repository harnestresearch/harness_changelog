# Harness Changelog (Full Technical Detail)

English | [简体中文](../zh-CN/full/README.md) · [Highlight](../README.md) | **Full Detail**

In-depth technical diff changelogs across major AI agent harnesses (`mac`, `win`, `ubuntu`, `ios`, `android`), covering main/renderer bundle diffs, embedded CLI & engine updates, IPC/RPC/MCP protocol surfaces, runtime flags, and dependency changes.

> Looking for concise user-facing release notes? Switch to the default **[Highlight](../README.md)** edition.

## Latest Technical Changelogs

| Harness | Latest Version | Release Date | Latest Technical Summary | Full Technical Index | Highlight Edition |
|---|---|---|---|---|---|
| **Antigravity** | `2.39.0` (Hub) / `2.10.0` (IDE) | 2026-12-08 / 2026-12-04 | [antigravity.md](antigravity.md) | [antigravity/](antigravity/README.md) (14 releases) | [../antigravity/](../antigravity/README.md) |
| **Claude** | `18.57950.2` (`mac`, `win`) / `5.11492.5` (`ubuntu`) / `1.261207.19` (`android`) / `1.261109.19` (`ios`) | 2026-12-10 | [claude.md](claude.md) | [claude/](claude/README.md) (551 releases) | [../claude/](../claude/README.md) |
| **ChatGPT / Codex** | `26.1204.51411` (`mac`, `ubuntu`) / `26.1201.5006.0` (`win`) / `1.2026.335` (`android`) / `1.2026.307` (`ios`) | 2026-12-09 | [codex.md](codex.md) | [codex/](codex/README.md) (428 unified releases) | [../codex/](../codex/README.md) |
| **Cursor** | `3.33.38` / `1.17.0` (`ios`) | 2026-12-09 | [cursor.md](cursor.md) | [cursor/](cursor/README.md) (452 releases) | [../cursor/](../cursor/README.md) |
| **DSH (DeepSeek Harness)** | `0.2.3-alpha.4` (prerelease) | 2026-12-05 | [dsh.md](dsh.md) | [dsh/](dsh/README.md) (7 releases) | [../dsh/](../dsh/README.md) |
| **Grok Bot** | `1.10.1` / `1.30.0` (`android`) / `1.25.0` (`ios`) | 2026-12-10 | [grok-bot.md](grok-bot.md) | [grok-bot/](grok-bot/README.md) (122 releases) | [../grok-bot/](../grok-bot/README.md) |
| **Kimi** | `3.2.33` (`mac`, `win`) / `3.2.1` (`android`) / `3.1.8` (`ios`) | 2026-12-10 | [kimi.md](kimi.md) | [kimi/](kimi/README.md) (190 releases) | [../kimi/](../kimi/README.md) |
| **Qoder** | `0.6.8` (`mac`, `win`, `ubuntu`) / `1.46.0` (`ios`) / `2.1.0` (`android`) | 2026-12-10 | [qoder.md](qoder.md) | [qoder/](qoder/README.md) (67 releases) | [../qoder/](../qoder/README.md) |
| **WorkBuddy** | `5.9.4` (`5.11.0` CN) / `2.9.1` | 2026-11-13 | [workbuddy.md](workbuddy.md) | [workbuddy/](workbuddy/README.md) (133 releases) | [../workbuddy/](../workbuddy/README.md) |
| **ZCode** | `4.2.0` | 2026-12-08 | [zcode.md](zcode.md) | [zcode/](zcode/README.md) (125 releases) | [../zcode/](../zcode/README.md) |

## Structure of `full/`

- `full/<harness>.md`: Technical deep-dive summary of the latest analyzed release(s) for each harness.
- `full/<harness>/README.md`: Complete reverse-chronological technical release index.
- `full/<harness>/YYYY-MM-DD_<version>.md`: Per-version technical diff changelog (architecture, main/renderer bundles, RPC/MCP protocol changes, runtime flags, dependencies, and binary/archive diff details).

## License

This repository is licensed under **[CC BY-NC 4.0](../LICENSE)** (Creative Commons Attribution-NonCommercial 4.0 International — Non-Commercial use only).
