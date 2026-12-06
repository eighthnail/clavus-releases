# Changelog

User-facing notes for public Clavus beta builds.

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
- CLI commands are `clavus remove-lock` / `clavus remove-lock-all` only — legacy aliases removed.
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
- **Visual Inspector** on localhost — Protected Pieces, Connected Features, Live Shield Log.
- **One-Way Agent Ratchet** — agents may tighten only; humans unlock.
- **14-day Reverse Trial** → free 3-lock sandbox with **Zero-Hostage** behaviour (existing locks stay active).
- Canonical **`CLAVUS_*`** error codes with Maker-plain messages.
- Dual harness Shield install for **Cursor** and **Claude Code**.

### Known beta limits

- Languages beyond TS / JS / Python are not span-locked in this build.
- Format-on-save inside locks surfaces as formatting drift by design — unlock or revert.
- Use Git; this is a pre-release beta ([EULA.md](EULA.md)).
