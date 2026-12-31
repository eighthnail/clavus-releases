# Changelog

User-facing notes for public Clavus beta builds.

## 0.1.14 - 2026-12-31

### Fixed
- **Hook runtime stamp:** Clavus writes `$CLAVUS_HOME/bin/clavus.version.json` only when the cached `clavus.mjs` bytes match the running CLI. If the copy is skipped or blocked, Doctor keeps reporting the mismatch instead of hiding it behind a matching stamp.
- **Doctor hook binary check:** `clavus doctor` fails when the hook launcher `--version` is behind the running CLI, even if the version stamp already matches. Run `clavus doctor --fix` to repair `$CLAVUS_HOME/bin/clavus.mjs`.
- **Same-version runtime repair:** `clavus doctor --fix` replaces a drifted `clavus.mjs` when the stamp already matches this CLI, and still refuses to downgrade a newer cached runtime.

### Added
- **Upgrade check:** `npm run verify:npm` now seeds a stale hook binary under a matching stamp, confirms Doctor fails, then confirms `doctor --fix` restores the current CLI.

## 0.1.13 - 2026-12-31

### Added
- **Safer hook runtime updates:** Clavus upgrades `$CLAVUS_HOME/bin` only when the running CLI or Padlock is newer. An older install cannot silently downgrade a newer cached runtime. After a human mutating command, a newer CLI prints `Synced Clavus hook runtime (<old> -> <new>).`
- **`clavus doctor --fix`:** Humans can repair a stale hook runtime, refresh launchers, and rewrite stale `--project` paths. Agents cannot run `--fix`.
- **Clearer doctor and conflict copy:** Doctor reports version split, stale hook project paths, Windows Git Bash, missing seal or Proof Check trust, and vanished swarm worktrees. Git merge markers in `.clavus/clenched.json` now say to resolve the conflict and re-seal. If the CLI is newer than the cached hook runtime, Doctor also notes that an older IDE extension (`< 0.1.13`) can overwrite `$CLAVUS_HOME/bin/clavus.mjs` on editor reload until the extension is updated to `0.1.13+`.
- **Parent-folder notice:** If you open a parent folder that contains a protected repo one level down, Padlock asks you to open that repo directly.
- **Quieter dual-hook and post-edit checks:** When Cursor and Claude Code hooks are both wired, Cursor no longer repeats the Claude pass. After-edit hooks ignore files outside the repo so editor bookkeeping files stay out of the event log.
- **Stop hooks no longer loop on protected-code drift:** When a turn ends, Clavus records the integrity alert for you and lets the turn finish. The agent is not sent back to restore locked files. Clicking Stop ends the turn immediately. Cursor Stop hooks are capped at one loop. A Credit-Burn pause still blocks further edits until you reset the breaker; Stop does not start another agent turn.

### Changed
- **`clavus check`:** Lock integrity can still pass while a one-line warning notes that the CLI is newer than the cached hook runtime.

### Fixed
- **Hook runtime stamp:** A newer CLI or Padlock still rewrites `$CLAVUS_HOME/bin/clavus.version.json` when the cached `clavus.mjs` bytes already match, so Doctor no longer reports a version split after a same-bytes upgrade.

## 0.1.12 - 2026-12-31

### Added
- **Windows Git line-ending immunity:** Ed25519 keys, lock manifests, and Proof Checks now stay valid when Git rewrites line endings (CRLF), adds a UTF-8 BOM, or changes drive-letter casing. Clavus also writes `.clavus/.gitattributes` so those files stay byte-exact.
- **Clearer tamper diagnostics:** When a lock file signature fails, `CLAVUS_MANIFEST_TAMPERED` now names `manifestPath`, `keyPath`, and a plain reason. The same fields appear in `clavus check`, `clavus doctor`, and hook messages.
- **Multi-Root Workspace isolation:** Opening a `.code-workspace` keeps each folder's locks separate across file hooks, the shell guard, MCP routing, the per-folder status bar, and the Visual Inspector folder switcher. Cross-root read-only copies are allowed. Writes into another folder and local script droppers stay blocked.
- **Human Proof Check alias and agent contract:** Humans can attach a Proof Check with `clavus lock <file> --check "<cmd>"` or `clavus lock-file <file> --check "<cmd>"`. Agents can read `clavus guide --agent [--json]` or MCP `clavus://contract`. `--check` stays human-only.

## 0.1.11 - 2026-12-20

### Changed
- **Community links:** Marketplace Q&A and the standalone `@eighthnail/clavus` npm CLI README now link to the permanent `https://clavus.dev/discord` redirect.

## 0.1.10 - 2026-12-20

### Added
- **Standalone npm CLI (`@eighthnail/clavus`):** Shipped a zero-dependency standalone npm package with `clavus --version`, clean localhost and OSC 8 Visual Inspector URLs for remote terminals (Ghostty, Rex, tmux, SSH), and clean `SIGINT` shutdown.
- **Cross-platform hook launchers & Doctor:** Added `clavus-hook` and `clavus-hook.cmd` launchers with automatic Node.js 22+ detection (`nvm`, `fnm`, `volta`, `mise`, and Homebrew fallback) and clear `[CLAVUS_NODE_MISSING]` diagnostics, plus `clavus doctor` (`Clavus: Run Doctor` in the editor) and a Node 22+ preflight in **Turn On / Repair Clavus Shield**.
- **GitHub Copilot `PreToolUse` compatibility:** Added tool-name and camelCase payload support for GitHub Copilot `PreToolUse` hooks.
- **Terminal multiplexer guard, Spec Preset & Proof Linter:** Added a terminal multiplexer escape guard (`tmux`, `rex`, `screen`), a one-click Spec & Guardrail Lock Preset (`clavus lock --preset specs`), and anti-escape Proof Linter checks (`sorry`, `axiom`, `Admitted`, `eslint-disable`, `@ts-ignore`, `# type: ignore`, `# noqa`).

### Changed & Fixed
- **Shell-guard & editor polish:** Fixed benign `2>&1` shell-guard handling, added **Dismiss** and **Dismiss All** for pending Unlock Proposals, switched Visual Inspector edges to calm static styling with single-click node lineage isolation, debounced the upgrade Reload Window prompt, added a gentle 10-20% Bedrock nudge on large untested folder locks, and added native Marketplace Sponsor (Ko-fi) and Q&A (Discord) links.

## v0.1.9 (Preview)

### Changed
- **Standard Preview release channel:** Packaged without `--pre-release` so Marketplace users get a one-click **Install** button while the **Preview** badge remains visible.
- **Plain-hyphen display title:** Updated the Marketplace display name to **Clavus - Deterministic AI Guardrails** with refreshed categories and discovery keywords.
- **Refreshed Marketplace README:** Updated setup copy for one-click Marketplace install, added OS-kernel protection (Pro) and Multi-agent Swarm leases & Auto-Detect Swarm (Pro+) feature notes, and added a Tiers & Privacy summary.

### Added
- **Bundled Marketplace Changelog tab:** Shipped `CHANGELOG.md` inside the extension package so release notes render natively on the Marketplace Changelog tab.

## v0.1.8 (Preview)

### Fixed
- **Display title encoding:** Corrected UTF-8 dash rendering in the extension display name and Marketplace README heading.

## v0.1.7 (Beta 7 · Pre-Release)

### Added
- **Hobbyist default:** Unkeyed installs start on Hobbyist (free forever) with up to 3 protected pieces. Existing locks stay fully active.
- **Timed CLV1 keys:** Activate a Pro, Pro+ (Swarm), or Teams key offline with `clavus licence activate <key>`. Expired or invalid keys return to Hobbyist without clearing locks.
- **Marketplace listing:** Clearer plan copy for Hobbyist, Pro, Pro+ (Swarm), Teams, and Enterprise. Pricing coming soon via clavus.dev, Discord, or Ko-fi.

### Changed
- **Extension identity:** Marketplace package is `clavus` (`eighthnail.clavus`), display name **Clavus - AI Code Guard**. Download `clavus-*.vsix` for this and later builds.

## v0.1.6 (Beta 6 · Pre-Release)

### Added
- **Inline `@clavus` directives:** ESLint-style `// @clavus [group#id]: path -- description` tags with IDE autocomplete and cursor-jump insertion so you can wire protections without leaving the editor.
- **Wired Red / Green Test + Lock:** Keep the code locked and the test path wired while you fix a failing Proof Check, then re-verify to seal when green.
- **Inspector group filters:** Chainable group and tag chips with Highlight / Isolate so you can focus one feature lane on the Visual Inspector map.
- **Auto-detected multi-agent pause:** When more than one AI agent is editing the same repo, Clavus pauses conflicting edits and offers Enable Once, Always On, or Not Now for Swarm Management.
- **Hardening polish:** Local script-dropper shell guard, no-open-project Padlock guard, self-healing CLI / hook upgrades, and a macOS symlink CLI fix so Shield keeps running after upgrades.

## v0.1.5 (Beta 5 · Pre-Release)

### Added
- **Harder Shield:** Fail-closed hooks, atomic lock writes, safer path checks, trusted Proof Check gates, and tighter supply-chain / `.vsix` hygiene for upgrades.
- **Smarter Proof Checks:** Advisory weak-check lint, Contract Card (`clavus check-proof`), optional project test policy, and a human-only strength probe in an isolated Git worktree.
- **Agent Protocol on Shield init:** Turn On / Repair Clavus Shield writes Cursor and Claude Code rules that steer agents to propose unlocks instead of thrashing locked code.
- **Project map & context:** Human-only `clavus index` / `clavus search`, clearer Suggest Priority Locks, and locked-piece context assembly for agents (`clavus context`).
- **Optional OS write protection:** Project OS policy can seal locked files on Windows and merge Claude deny-write rules, with honest Code Sealed / Shell-Kernel Enforced posture.
- **Multi-agent coordination:** File leases across worktrees, conflict pause when agents collide, unified unlock inbox, and human `clavus swarm` controls.
- **Visual Inspector upgrade:** Shared graph UI in the IDE webview and read-only localhost browser - shield tiers, swarm traffic view, unlock blast preview, and confirm-before-mutate actions.

## v0.1.4 (Beta 4 · Pre-Release)
### Added
- **2-Click Batch Unlock Proposals:** Agents can queue exact affected locks via `propose_unlock_batch` / `propose-unlock` (and blocked edits auto-capture into the queue) so you can review and selectively unlock only what's needed in one checklist instead of unlocking everything.
Turn On / Repair Clavus Shield now auto-wires .cursor/mcp.json (clavus mcp) so propose_unlock_batch works natively out of the box (and .cursor/mcp.json is control-plane protected).
- **Visual Inspector Overhaul:** Native secure IDE Webview tab (`Clavus: Open Visual Inspector`) plus read-only browser mode (`127.0.0.1`), multi-field instant search with subgraph isolation, interactive SVG blast-radius map, forensic Detail Drawer, and top Posture & Shield Saves strip. Clicks explore freely inside the Inspector and only jump to code when you click **Open in Editor**.
- **Cursor `beforeMCPExecution` Hook:** Blocks third-party MCP tools from mutating locked spans, Proof Checks, or control-plane files.

### Security & Reliability
fail-closed per-lock manifest validation (CLAVUS_CORRUPT_MANIFEST on any invalid entry in locks[], zero silent lock drops).
- **Upgrade-Safe Hook Path:** Syncs the bundled CLI runtime to `~/.clavus/bin/clavus.mjs` and automatically repairs stale versioned extension paths on startup so upgrades never lock you out.
- **Fail-Closed Hardening:** Strips UTF-8 BOM on manifest reads, fails closed (`exit 2`) on corrupt lockfiles or malformed hook payloads, canonicalises symlinks on path checks, protects `~/.clavus/` and user-global harness configs, gates Proof Check commands in untrusted workspaces, and scrubs secrets with 2,000-line rotation in `.clavus/events.jsonl`.
- **Leaner Hardened Bundle:** Full minification with zero shipped source maps (`~408 KB` `.vsix`).
- **Unified 3-Lock Free Sandbox:** TypeScript, JavaScript, and Python all remain available in the 3-lock Free Sandbox (Zero-Hostage intact); unlimited locks, `Suggest Priority Locks`, the Credit-Burn Circuit Breaker, and live Inspector telemetry require an active trial or Maker licence.

## v0.1.3 (Beta 3 · Pre-Release)
### Changed & Improved
- Unified terminology across the extension, CLI, Visual Inspector, and docs (`Lock`, `Test + Lock`, `Unlock to Edit`, `Remove Lock`).
- Narrowed keystroke refresh to the active editor with per-refresh read caching for smoother typing on large repositories.
- Reduced `.vsix` bundle footprint (`405 KB`) via safe minification while preserving readable stack traces.
- Packaged with the official VS Code `--pre-release` badge (`clavus-padlock-0.1.3.vsix`).

## v0.1.0-beta.2

### Changed

- Unified Maker naming across Padlock, Visual Inspector, CLI, and public docs: **Lock** (code-only), **Test + Lock** (code + Proof Check), and **Remove Lock**.
- On-disk lock modes are now `'lock' | 'verified'` (replacing the former code-only mode name).
- CLI commands are `clavus remove-lock` / `clavus remove-lock-all` only - legacy aliases removed.
- Padlock command IDs renamed to `clavus.lockPiece`, `clavus.testAndLockPiece`, `clavus.removeLock`, `clavus.removeFileLocks`, `clavus.removeFolderLocks`, `clavus.removeAllLocks`, and matching Test + Lock file/folder ids.
- Error code **`CLAVUS_PROOF_CHECK_LOCKED`** replaces the former Proof Check lock code.
- Submenu **Clavus ▸ Lock** / **Remove Locks**; CodeLens / badges / confirmations match the same vocabulary.

### Fixed

- Visual Inspector Maker Reset / Credit-Burn gauge behaviour after Soft-Launch dogfood (`reset-breaker` full wipe).

## v0.1.0-beta.1

First Soft-Launch Padlock beta for Cursor and VS Code.

### Added

- **Clavus Padlock** extension with nested menus: Lock, Unlock & Re-lock, Proof Checks, Remove Locks, Shield & Connections.
- **AST-span locks** for TypeScript, JavaScript, and Python, plus **whole-file / folder / project** locks.
- **Coupled Proof Checks** and **Auto-Check** upgrade from Lock to Test + Lock.
- **Suggest Priority Locks** to rank what to protect next.
- **Quiet Explorer badges** (`●` / `◐` / `○` / `!`) and **gutter rails** (green / amber / red).
- **Glass-Vault diagnosis**, Unlock Proposals, **Inspect Alerts**, and **Unlock Suspect to Fix**.
- **Credit-Burn Circuit Breaker** with Visual Inspector Likely Root Cause.
- **Link / Unlink Connected Pieces** with Auto-Link for detected import connections.
- **Visual Inspector** on localhost - Protected Pieces, Connected Features, Live Shield Log.
- **One-Way Agent Ratchet** - agents may tighten only; humans unlock.
- **14-day Reverse Trial** → free 3-lock sandbox with **Zero-Hostage** behaviour (existing locks stay active).
- Canonical **`CLAVUS_*`** error codes with Maker-plain messages.
- Dual harness Shield install for **Cursor** and **Claude Code**.

### Known beta limits

- Languages beyond TS / JS / Python are not span-locked in this build.
- Format-on-save inside locks surfaces as formatting drift by design - unlock or revert.
- Use Git; this is a pre-release beta ([EULA.md](EULA.md)).
