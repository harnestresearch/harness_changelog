# Harness Changelog (Full Technical Detail)

English | [简体中文](../zh-CN/full/README.md) · [Highlight](../README.md) | **Full Detail**

In-depth technical diff changelogs across major AI agent harnesses (`mac`, `win`, `ubuntu`, `ios`, `android`), covering main/renderer bundle diffs, embedded CLI & engine updates, IPC/RPC/MCP protocol surfaces, runtime flags, and dependency changes.

> Looking for concise user-facing release notes? Switch to the default **[Highlight](../README.md)** edition.

## Latest Technical Changelogs

| Harness | Latest Version | Release Date | Latest Technical Summary | Full Technical Index | Highlight Edition |
|---|---|---|---|---|---|
| **Antigravity** | `2.37.0` (Hub) / `2.9.0` (IDE) | 2026-11-30 / 2026-11-25 | [antigravity.md](antigravity.md) | [antigravity/](antigravity/README.md) (11 releases) | [../antigravity/](../antigravity/README.md) |
| **Claude** | `18.19841.1` (`mac`, `win`) / `5.11492.5` (`ubuntu`) / `1.261201.19` (`android`, diff pending) / `1.261109.19` (`ios`) | 2026-12-02 | [claude.md](claude.md) | [claude/](claude/README.md) (541 releases) | [../claude/](../claude/README.md) |
| **ChatGPT / Codex** | `26.1123.101703` (`mac`, `ubuntu`) / `26.1123.13983.0` (`win`) / `1.2026.328` (`android`) / `1.2026.307` (`ios`) | 2026-12-03 | [codex.md](codex.md) | [codex/](codex/README.md) (424 unified releases) | [../codex/](../codex/README.md) |
| **Cursor** | `3.32.25` / `1.17.0` (`ios`) | 2026-12-02 | [cursor.md](cursor.md) | [cursor/](cursor/README.md) (449 releases) | [../cursor/](../cursor/README.md) |
| **DSH (DeepSeek Harness)** | `0.2.3-alpha.3` (prerelease) | 2026-11-28 | [dsh.md](dsh.md) | [dsh/](dsh/README.md) (6 releases) | [../dsh/](../dsh/README.md) |
| **Grok Bot** | `1.2.0` / `1.28.0` (`android`) / `1.25.0` (`ios`) | 2026-12-01 (Play) | [grok-bot.md](grok-bot.md) | [grok-bot/](grok-bot/README.md) (116 releases) | [../grok-bot/](../grok-bot/README.md) |
| **Kimi** | `3.2.30` (`mac`, `win`) / `3.1.8` (`ios`) | 2026-11-30 | [kimi.md](kimi.md) | [kimi/](kimi/README.md) (187 releases) | [../kimi/](../kimi/README.md) |
| **Qoder** | `0.6.2` (`mac`, `win`, `ubuntu`) / `1.46.0` (`ios`) / `2.0.1` (`android`) | 2026-12-02 | [qoder.md](qoder.md) | [qoder/](qoder/README.md) (64 releases) | [../qoder/](../qoder/README.md) |
| **WorkBuddy** | `5.9.4` (`5.11.0` CN) / `2.9.1` | 2026-11-13 | [workbuddy.md](workbuddy.md) | [workbuddy/](workbuddy/README.md) (133 releases) | [../workbuddy/](../workbuddy/README.md) |
| **ZCode** | `4.1.2` | 2026-12-01 | [zcode.md](zcode.md) | [zcode/](zcode/README.md) (124 releases) | [../zcode/](../zcode/README.md) |

## Structure of `full/`

- `full/<harness>.md`: Technical deep-dive summary of the latest analyzed release(s) for each harness.
- `full/<harness>/README.md`: Complete reverse-chronological technical release index.
- `full/<harness>/YYYY-MM-DD_<version>.md`: Per-version technical diff changelog (architecture, main/renderer bundles, RPC/MCP protocol changes, runtime flags, dependencies, and binary/archive diff details).

## License

This repository is licensed under **[CC BY-NC 4.0](../LICENSE)** (Creative Commons Attribution-NonCommercial 4.0 International — Non-Commercial use only).
