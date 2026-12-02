# ZCode Desktop Latest Changes

English | [简体中文](../zh-CN/full/zcode.md) · [Highlight](../zcode.md) | **Full Detail**

> See [zcode/README.md](zcode/README.md) for the complete five-platform index (`mac`, `win`, `ubuntu`, `ios`, `android`) covering all 124 historical releases (`0.1.7` → `4.1.2` across `mac` / `win` / `ubuntu`; intermediate releases between `3.18.2` and `4.1.2`—including baseline `4.0.0` and unannounced CDN `4.1.0`—are not yet cataloged separately; standalone `ios` / `android` unreleased).

## 4.1.2 (2026-12-01)

Official public release (`Released Dec 1, 2026`; static diff strictly compares **`4.0.0 → 4.1.2`** across Windows `x64` `.exe`, macOS `arm64` `.dmg`/`.zip`, and Linux `x64` `.AppImage`/`.deb`; build `4.0.0.10870 → 4.1.2.11125`, upstream commit `3bc8a247 → 1452eca4`, Electron `44.7.0` / Chromium `152.0.7977.130` unchanged; update channels `1`/`2`/`3` all serve `4.1.2` while GitHub Releases remained at `v4.0.0`). See [zcode/2026-12-01_4.1.2.md](zcode/2026-12-01_4.1.2.md) for full details.

- **Identical Cross-Platform App Delta & 5 New UI Locales (`app.asar` `+3.62` MB, `zcode.cjs` `+64,461` B)**
  - `app.asar` JS/asset deltas match identically across Windows/macOS/Linux (`real_add=2,279 / real_rem=2,280 / JS modified=26`), with `+3,421,646` B in `IntlProvider` from adding `es-ES`, `pt-BR`, `id-ID`, `hi-IN`, and `tr-TR` (`5 → 10` locales); `zcode.cjs` is byte-identical across all three platforms and across `.deb`/`.AppImage` and `.zip`/`.dmg` containers.
- **Bundled MV3 Chrome/Edge Extension Bridge & Strict Default Browser**
  - Adds `resources/chrome-extension/` (14 files, v0.1.3, pinned ID `ofnaepbiekfnncjlhlplgnoiogkcjhpg`, local WebSocket `127.0.0.1:47821–47824` `/zcode-browser-bridge/v1` relaying CDP 1.3), main-process `ChromeExtensionBridgeServer` + 4 preload IPCs, and `browser-use-plugin` `0.5.2 → 0.5.3` throwing strict `backend_unavailable` when `browserUseDefaultBrowser` (`chrome`/`edge`) is disconnected.
- **Remote Worktrees, `GLM-5.4` + `GLM-5.3-Flash` Pairing & Agent Runtime**
  - Removes `worktree.local-only` gates, adds `createManagedWorktreeRouter` / `managedWorktreeInventoryService`, `unborn-head` empty initial commit (`ZCode <zcode@users.invalid>`), `diagnoseExecFailure` Windows remote detection, and Settings → Worktrees (`+50` keys); `zcode-builtin.json` (rev `44 → 47`) adds `GLM-5.4` (`1M` context, image/video/PDF); `resolveSubagentDefaultFlashSelection` pairs `GLM-5.3-Flash` for both `GLM-5.4` and `GLM-5.3` on 4 Coding Plans; adds `parked` sub-agent state machine, `>10`-page PDF paginated references, `WorkspaceFileChangeSummary` latest-turn review, `toWellFormedModelRequest` lone-surrogate sanitization, and `node-repl-host` `0.7.2` bare-handle reminders.
- **Security Hardening & Unannounced In-Package Findings**
  - Adds Windows-exclusive DigiCert EV-signed `resources/windows-update-signature/zcode-update-signature.exe` (`WINTRUST`/`CRYPT32`/`KERNEL32` only) replacing the legacy PowerShell path, `remote-no-longer-offers-pending-update`, `shouldDisableGitFilters` / `parseSnapshotGitFilterDrivers` read-only Git filter neutralization, `zcode-html://` HMAC-SHA256 local preview & `BrowserPreviewSourceUrl` write-back ownership checks, plus unannounced `uniqCommandIsDangerous`, SQLite `0027_session_owner_project_path` + `verifyDeletionOwner`, `chokidar` `2026-11-23` close-race hotfix, and `v4/telemetry/turn-failure` with token-count redaction allowlist.

---

## Earlier Cataloged Release: 3.18.2 (2026-11-13)

Official public release succeeding [3.17.2](zcode/2026-11-02_3.17.2.md) (`Released Nov 13, 2026`, accumulating preview `3.18.0`/`3.18.1` notes; binary diff baseline `3.18.1`). See [zcode/2026-11-13_3.18.2.md](zcode/2026-11-13_3.18.2.md) for full details.

- **Post-Migration Credential Key Sharing (`credential-key-share` IPC)**
  - `updateDataBaseDir` invokes `shareCredentialKeyWithDataRoot` (`credential-key-share-request` / `credential-key-share-result`) so the main process verifies matching 24-hex OS keyring fingerprints (`enc:v2:os:<24hex>:`) and `credential-source` pin state, writing the `base64url` key to `<newRoot>/.zcode/v2/credentials.json.keyring` without requiring re-login.
- **Linux Secret Service Private-File Key Fallback (`enablePrivateFileKeyFallback`)**
  - Main-process `createSystemCredentialCipher` on Linux registers a fallback hook that atomically publishes an exclusive `0600` 32-byte random `base64url` secret at `.zcode/v2/credential-secret` when OS keyring verification fails (host and CLI copies remain statically unwired in `3.18.2`).
- **Decoupled Start Plan Material & `zai_cn` → `bigmodel` Mapping**
  - Host adds `loadStartPlanMaterial` / `loadStartPlanZcodeJwt` (independent of OAuth `accessToken`), standalone `isStartPlanFamilyCurrent` & `identityOf("start-plan")`, and `resolveStartPlanFamilyFromOAuthProvider` mapping `zai_cn` → `"bigmodel"` so unlinked China accounts can use Start Plan benefits.
- **Windows Updater Fix & Zero-Rebuild Linux Runtime**
  - Fixes Windows update checks failing under system restrictions or special-character paths; Electron `44.7.0` / Chromium `152.0.7977.130` runtime, dependencies, plugins, and `7,847` i18n keys are unchanged from `3.18.1`.

---

## 3.18.1 (2026-11-11)

See [zcode/2026-11-11_3.18.1.md](zcode/2026-11-11_3.18.1.md) for full details.

- **macOS Voice Permission Reset & Font Smoothing**: Added `zcode:reset-microphone-access` (`tccutil reset Microphone <bundleId>`) with a multi-phase composer permission popover across 5 locales, plus a macOS-desktop `settings.fontSmoothing` toggle.
- **Bounded CLI Memory Diagnostics & Bug Fixes**: Added `zcode-cli-memory-v1` 15s V8 heap snapshots bundled into exported logs, widened v4 resource metrics to 8 fields, narrowed minimum session list width to `360px`, and fixed mainland China website login, browser element-picker view jumps, and leftover old processes during updates.

---

## Recent Major Release: 3.18.0 (2026-11-10)

See [zcode/2026-11-10_3.18.0.md](zcode/2026-11-10_3.18.0.md) for the full `3.18.0` feature changelog:

- **Desktop & Developer Workflows**: Composer voice input, managed Git Worktree parallel tasks and message forking, standalone MCP-based Extensions host subsystem, built-in `design` plugin (`v0.7.2`), and built-in browser visual element click-to-edit, device presets, and PNG/PDF export.
- **Agent Runtime & Tool Surface**: Added 12 multi-session control tools (`CreateSession` / `ForkSession` / `SendToSession` / `WaitSessions`, etc.), `SearchPlugins` / `SuggestPluginInstall` marketplace discovery tools, `ReadTopicResource` managed resource download, subagent `budget.webSearch` search caps and partial output recovery on interruption, default `<total_tokens>` budget injection in system prompts, and retirement of legacy `ReadSessionContext`.
- **Accounts, Security & Sites**: Added `zai_cn` OAuth provider and multi-account switching, OS keyring credential migration (`@napi-rs/keyring`), `pkijs` code-signing certificate chain verification for updates, `android-emulator` external binary path hardening, bulk permanent deletion for archived sessions, share expiration & Share Management page, Japanese/Korean/Russian UI locales, and ZCode Sites traffic analytics plus 2× container specs.
