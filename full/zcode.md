# ZCode Desktop Latest Changes

English | [简体中文](../zh-CN/full/zcode.md) · [Highlight](../zcode.md) | **Full Detail**

> See [zcode/README.md](zcode/README.md) for the complete five-platform index (`mac`, `win`, `ubuntu`, `ios`, `android`) covering all 126 historical releases (`0.1.7` → `4.2.1` across `mac` / `win` / `ubuntu`; intermediate releases between `3.18.2` and `4.1.2`—including baseline `4.0.0` and unannounced CDN `4.1.0`—are not yet cataloged separately; standalone `ios` / `android` unreleased).

## 4.2.1 (2026-12-15)

Official public release (`Released Dec 15, 2026`; static diff strictly compares **`4.2.0 → 4.2.1`** across Windows `x64` `.exe` [incl. main NSIS installer header], macOS `arm64` `.dmg`/`.zip`, and Linux `x64` `.AppImage`/`.deb`; build `4.2.0.11320 → 4.2.1.11467`, upstream commit `f472766a → 87f28184`, Electron `44.7.0` and `zcode-builtin.json` unchanged; update channels `1`/`2`/`3` all serve `4.2.1` while GitHub Releases remained at `v4.0.0`). See [zcode/2026-12-15_4.2.1.md](zcode/2026-12-15_4.2.1.md) for full details.

- **Identical Cross-Platform App Delta (`app.asar` `+129.0` KB, `zcode.cjs` `+91,310` B)**
  - `app.asar` JS/asset deltas match across Windows/macOS/Linux (`real_add=550 / real_rem=549 / pure_rename=2,107 / JS modified=25`), `zcode.cjs` (`+91,310` B) is byte-identical across all three platforms and containers, install trees record `added=0 / removed=0` with 8 shared changed payloads (incl. CUA client/server/docs and rebuilt `sshcrypto.node`), and `zcode-builtin.json` / Electron runtime are unchanged.
- **Session Action Undo/Redo & Workflow Quota Pause Pipeline**
  - Adds `applyLocalSessionAction` (`pin`/`unpin`/`archive` for local sessions), `beforeRevision`/`afterRevision` optimistic concurrency (`host/chunk-V5Y4MGRO`), and SQLite `tasks` columns `pinned_revision`/`archived_revision` + triggers (`scheduler/index.js`, also incorporating `cli_deleted`); wires 36 `chat.workflow.quota.*` keys + persisted `quotaResume` (`reduceRunStarted`), `setWorkflowRunAutoResume` (`extension-host/index.js`), and `canPurchase` quota-banner purchase gating (`styles-*.js`).
- **Windows NSIS File-Association Rewrite & Computer Use (CUA) Fixes**
  - Main NSIS header (`+9,837` B string table, `+91/-65` strings) migrates 29 extensions from direct `Software\Classes\.<ext>` overrides to namespaced `dev.zcode.app.*` ProgIds + `OpenWithProgids`, backup/restore (`file-association-default-restored`), and `SHChangeNotify(0x08000000)`. CUA (`computer-use-client.mjs` `+6,354` B, `mcp/server.js` `+5,721` B, `windows-helper.js` `+1,320` B) stops synthetic key fallback after a11y writes, adds `value_commit` (`unverified`) web form receipts, switches broker responses to incremental `StringDecoder("utf8")`, and enforces an explicit key allowlist.
- **Bash Parser Rewrite, Git Repo Guard, Diagnostics, Seat Keys & Unannounced Findings**
  - Rewrites Bash parsing into an offset scanner with `syntaxDepth` bounds (`findClosingShellDelimiter`), adds `w5o` compound-command directory tracking and `git -C` `sameAsCurrentRepository` (`dev:ino` check), wires `onDetected → abort` for immediate repetition-loop cancellation, adds `classifyModelConnectivityFailure` (+18 `zcode.error.modelFailure.*` keys), scrubs custom `baseUrl` telemetry via `classifyIpv4/classifyIpv6 → base_url_host`, binds team seat keys via `customerNumber`/`normalizeSeatId`/`useApiKeyUserId`, strips `ARGV0` on Linux AppImage (`buildDesktopChildBaseEnv`), and adds unannounced `Bash` `MEMORY.md` redirection blocking (`memory.index.generated`), `pendingLastOnlineWrites`, `mapAsrErrorCode`, and `quota_alert_expose`.

---

## 4.2.0 (2026-12-08)

Official public release (`Released Dec 8, 2026`; static diff strictly compares **`4.1.2 → 4.2.0`** across Windows `x64` `.exe` [incl. installer/uninstaller NSIS headers], macOS `arm64` `.dmg`/`.zip`, and Linux `x64` `.AppImage`/`.deb`; build `4.1.2.11125 → 4.2.0.11320`, upstream commit `1452eca4 → f472766a`, Electron `44.7.0` / Chromium `152.0.7977.130` unchanged; update channels `1`/`2`/`3` all serve `4.2.0` while GitHub Releases remained at `v4.0.0`). See [zcode/2026-12-08_4.2.0.md](zcode/2026-12-08_4.2.0.md) for full details.

- **Identical Cross-Platform App Delta (`app.asar` `+152.0` KB, `zcode.cjs` `+193,797` B)**
  - `app.asar` JS/asset deltas match identically across Windows/macOS/Linux (`real_add=39 / real_rem=39 / pure_rename=1 / JS modified=24`), with byte-identical `zcode.cjs` across all three platforms and across `.deb`/`.AppImage` and `.zip`/`.dmg` containers (`added=0 / removed=0` across all install trees).
- **Google Dual-Protocol SDK, Gemini 4, MiniMax M4 & TokenHub (`zcode-builtin.json` rev `47 → 53`, `+37,688` B)**
  - Adds `google` (`google-interactions` with stateless `withGoogleInteractionsStatelessOptions` `store: false`), `opencode-{go,zen}-google` (`google-generative-ai`), four `gemini-4-{carbon,neon,hydrogen,argon}` models (`1M` context, full multimodal), `withProtocolReplayOptions` / `normalizeGoogleReplayHistory`, `MiniMax-M4`, and Tencent TokenHub expansion (`15` CN / `14` Intl); unannounced catalog tightening cuts `GLM-5.3`/`GLM-5.4` context `1M → 500K`, removes `GLM-5.4` from Offpeak Idle Plans, and disables `MiniMax-M3` / removes `hy4-preview`.
- **Agent Loop Guards, Memory Confirmation, Workflow Allowlist & Auth (`zcode.cjs`)**
  - Adds `createRepetitionLoopDetector` (`zlib.deflateSync` 4,000-char tail `< 0.08` + `>= 5` duplicate tool calls, max 2 auto-resends), `detectRepeatedToolResultWarnings`, `x-zcode-anomaly-guard` header, removal of `applyMemoryFilePermission` / `memory.file.markdown`, `UndeclaredWorldRun` + `malformedChildMessage`, eager `exchangeZaiBusinessToken` + `project_token_http_401`, and `truncateDescription` (`> 1,024` chars) warning load.
- **Transactional Migration, Windows NSIS Manifest Guard, Fail-Closed Redaction & Native Parity**
  - Adds `migrateDesktopDataBaseDir` (`host/chunk-CT5CTCKE` `+23.1` KB, `main/chunk-DAQLLLC5` `+17.6` KB, `tasksStorageWorker.js` `+456` B with receipt verification, `PRAGMA integrity_check` / `REINDEX`, symlink & Windows install-dir blocking) and fixes `getProjectMemoriesRoot` to `~/.zcode/cli/memories/projects`; expands embedded Windows `Uninstall ZCode.exe` NSIS header `+16,592` B with strict UTF-8 (`65001/8`) and reparse-point (`0x400`) `.zcode-install-manifest` validation; unifies fail-closed `[REDACTED]` feedback sanitization (`contentPolicy: "model-io"`); wires remote-gated `codingPlanBoosterPack.*` (`getCodingPlanCredits`); registers 29 open-with extensions in macOS `Info.plist` (`+3,285` B) & Windows NSIS (Linux `zcode.desktop` omits document MIME types); adds Linux `attachLinuxWindowTransformState`, Windows `min-h-9` key input, Git branch/conflict/multi-expand fixes, SFTP `sftp-channel-closed`, plus unannounced `BotStorageCorruptionError` recovery, `canonicalizeCuaHelperArch`, and `interrupt_source`/`app_login_result` telemetry.

---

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
