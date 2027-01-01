# Features & Commands

What every Clavus function does, when to use it, and what changes on disk.

Site: [clavus.dev/docs/features](https://clavus.dev/docs/features).

---

## Which lock should I use?

| | **Lock Piece** | **Test + Lock Piece…** | **Lock File / Folder / Project** | **Test + Lock File / Folder…** |
| :--- | :--- | :--- | :--- | :--- |
| **What it protects** | One function or class (AST span) under the cursor | Same span, plus a coupled smoke/test file | Whole file, every eligible file in a folder, or the whole project | Same whole-file scope, plus one shared Proof Check |
| **Inline `// clavus:` / `# clavus:` comment** | Yes — added above the piece | Yes — same weld comment | **No** — whole-file hash only | **No** — whole-file hash only |
| **Writes `.clavus/clenched.json`** | Yes (`lock`, span) | Yes (`verified`, span + Proof Check path) | Yes (`lock`, `scope: file`) | Yes (`verified`, `scope: file` + Proof Check) |
| **Agent cannot edit the piece** | Yes | Yes | Yes | Yes |
| **Agent cannot edit / skip the check** | N/A (no check yet) | Yes — check is locked with the piece | N/A until you add a check | Yes |
| **Pick when** | Bedrock works; you want speed | Bedrock must keep passing a real assertion | Broad lock without touching every function | Folder/file must stay green under one shared test |

**Rule of thumb:** protect the 10–20% that must not regress with **Proof Checks**; use **Lock** for everything else that already works; use **file/folder** locks when span-by-span would be busywork.

---

## Complete `Clavus ▸` menu reference

Right-click in the editor or Explorer → **Clavus**. Five submenus:

### Lock

| Command | What it does | When to use it | What changes on disk |
| :--- | :--- | :--- | :--- |
| **Suggest Priority Locks** | Ranks pieces worth protecting next (local import fan-in, high-impact domains, missing links) | After Shield is on; when you are unsure what to lock first | Read-only until you accept a suggestion; accepting then writes locks / links as chosen |
| **Lock Piece** | Locks the function/class under the cursor | Bedrock works; no test attached yet | Weld comment + `clenched.json` span (`lock`) |
| **Test + Lock Piece…** | Locks the span and attaches a Proof Check | You have (or will pick) a test that must keep passing | Weld + `clenched.json` verified lock + Proof Check metadata |
| **Lock File** | Locks the whole file by content hash | File is a unit of bedrock | `clenched.json` file-scope lock; **no** weld comment |
| **Test + Lock File…** | Whole-file lock + Proof Check prompt | File must stay green under a named check | File-scope verified lock + Proof Check path |
| **Lock Folder…** | Locks eligible source files under a folder | Module / package boundary | One file-scope lock per eligible file |
| **Test + Lock Folder…** | Folder lock with one shared Proof Check | Shared smoke test covers the folder | File-scope verified locks + shared check metadata |
| **Lock Entire Project** | Locks eligible files under the project root | Rare; broad emergency lock | Many file-scope `lock` locks |

### Unlock & Re-lock

| Command | What it does | When to use it | What changes on disk |
| :--- | :--- | :--- | :--- |
| **Unlock Piece to Edit** | Opens one protected piece for intentional edits | You (or the agent, after your unlock) need to change that piece | `clenched.json` marks the piece unlocked; weld stays |
| **Re-lock Piece** | Auto-saves matching dirty editor documents (including coupled test files) via native save, runs Proof Check if present, and reseals | Edits are done and checks pass | Lock restored; hashes refreshed; gutter cache flushed immediately (solid green, zero false red drift flash; undo preserved; aborts cleanly on save failure) |
| **Unlock File / Folder…** | Unlocks every protected piece under a path | Cross-cutting refactor in one area | Multiple unlock cards under that path |
| **Unlock All Protected Pieces** | Unlocks every piece in the project | Rare full-project intentional edit | All active unlocks recorded |
| **Re-lock All Unlocked Pieces** | Auto-saves matching dirty documents and re-locks every open unlock | After a bulk refactor | All unlocks closed; gutter rails refreshed immediately (Proof Checks must pass where attached) |
| **Seal @clavus tag** | Auto-saves dirty target document via native save and seals inline `@clavus [group#id]` directive | Sealing an inline directive | Lock ratcheted into `clenched.json`; undo preserved; aborts cleanly if save fails |

### Proof Checks

| Command | What it does | When to use it | What changes on disk |
| :--- | :--- | :--- | :--- |
| **Add Proof Check (Auto-Check)** | Upgrades a Lock: generates or attaches a smoke check | Piece is locked but has no assertion yet | Lock becomes verified; check file may be created; metadata in `clenched.json` |
| **Edit Proof Check** | Points an existing verified lock at a different check / command | Test moved or command changed | Updates Proof Check path/command on the lock |
| **Remove Proof Check** | Downgrades verified → Lock | You want a lock without a coupled test | Clears Proof Check fields; weld / lock remain |
| **Check All Protections** | Audits every lock for drift, missing files, or broken checks | After merges, formatter runs, or before a release | Read-only audit; may surface alerts (no lock removal) |

CLI helpers: `clavus check-proof <file>` prints a plain summary of a Proof Check (names, assertion count, and any weak-check or anti-escape lint notes for `sorry`, `axiom`, `Admitted`, `eslint-disable`, `@ts-ignore`, `# type: ignore`, `# noqa`). `clavus probe-strength <lockId>` is a human-only command that measures whether the Proof Check notices small changes, using an isolated Git copy and leaving your working files untouched.

In your own terminal, `clavus lock <file> --check "<cmd>"` and `clavus lock-file <file> --check "<cmd>"` attach that Proof Check command. `--check` is an alias for `--cmd`. Agents cannot pass `--check` or `--cmd`.

### Standalone CLI & Diagnostics (`v0.1.10+`)

| Command | Access | What it does |
| :--- | :--- | :--- |
| `clavus --version` / `-v` | Read-Only | Prints the installed Clavus version and exits `0`. |
| `clavus doctor` (**Clavus: Run Doctor**) | Agent-Safe | Audits Node 22+, `clavus-hook` launchers, hook configs, lock manifest, Layer-2 OS policy, and the last 5 lines of `.clavus/events.jsonl`. It also runs a `clavus-hook --version` dry-run and fails if the hook binary lags behind the CLI. |
| `clavus doctor --fix` | Human-Only | Repairs hook launchers and runtime files from your own terminal. It repairs stale or same-version drifted `$CLAVUS_HOME/bin/clavus.mjs` binaries and never downgrades a newer runtime. AI agents are blocked from `--fix`. |
| `clavus lock --preset specs [--dry-run]` | Human-Only | Discovers and seals `*.lean`, `*.tla`, `*.dfy`, linter configs, `tsconfig.json`, `pyproject.toml`, and `.github/workflows/*.yml`, honouring tier caps. |
| `clavus dismiss-proposals [--id <id> \| --all]` | Human-Only | Clears one or all stale pending Unlock Proposals from `.clavus/unlock_requests.json` (also available via **Dismiss** / **Dismiss All** in the IDE). |
| `clavus view [--no-open] [--json]` | Human-Only | Starts the loopback `127.0.0.1` Visual Inspector, prints clean localhost + OSC 8 URLs (auto-skips browser over SSH), and exits cleanly on `Ctrl+C`. |
| `clavus lock <file> --check "<cmd>"` / `clavus lock-file <file> --check "<cmd>"` | Human-Only | Attaches a Proof Check command verbatim from the terminal or Makefile. Agents are blocked from `--check`. |
| `clavus guide --agent [--json]` | Read-Only | Prints a compact, read-only operating contract listing allowed vs human-only commands, live lock counts, and the Unlock Proposal schema. MCP resource: `clavus://contract`. |

### Remove Protection

| Command | What it does | When to use it | What changes on disk |
| :--- | :--- | :--- | :--- |
| **Remove Lock** | Removes protection for one piece | Piece should no longer be locked | Removes lock entry; weld comment should be cleaned up if present |
| **Remove Folder Locks…** | Removes locks under a path | Retiring a module’s protections | Deletes matching lock entries |
| **Remove All Locks** | Removes every lock in the project | Clean uninstall of protections (with confirmation) | Clears lock map entries |

### Shield & Connections

| Command | What it does | When to use it | What changes on disk |
| :--- | :--- | :--- | :--- |
| **Turn On / Repair Clavus Shield** | Creates `.clavus/` if needed; installs / repairs Cursor + Claude hooks | First setup; after hook files were deleted or broken | `.clavus/clenched.json`; `.cursor/hooks.json` and/or `.claude/settings.json` |
| **Open Visual Inspector** | Opens the local read-only Inspector | Diagnosis, connections, Credit-Burn view | Starts local HTTP on `127.0.0.1` (no cloud) |
| **Link Connected Pieces** | Records that protected piece A depends on B (multi-select; can Auto-Link imports) | Features must move together above/below the ratchet | Bindings in `clenched.json` |
| **Unlink Connected Pieces** | Removes a recorded connection | Connection was wrong or obsolete | Removes binding |
| **Inspect Alerts** | Lists protection alerts / circuit-breaker hits | Red badges, drift, or breaker paused edits | Read-only; may offer **Unlock Suspect to Fix** |
| **Reset Circuit Breaker** | Clears the Credit-Burn pause | After you fixed the Likely Root Cause | Clears local breaker latch (`runtime_state`) |
| **Manage Licence** | Shows Hobbyist / Pro / Pro+ (`CLV1`) status; activate an offline key when ready | Need more than 3 locks or Pro/Pro+ containment | Updates `~/.clavus/licence.json` (not project Git) |

### Status Bar Command Hub

Click the Clavus status bar item (`Clavus`, `N protected`, alert, or Circuit Breaker) to open the **Command Hub** — a short picker for the same actions (including **Unlock Suspect to Fix** when the breaker is active).

When more than one folder is open (a `.code-workspace`), the status bar shows each folder separately, for example `Clavus: 1 (layer1-lab) | 0 (layer2-lab)`. Open a file to focus Clavus on that folder. **Open Visual Inspector** asks you to choose a folder first, then opens that folder's map.

Also available from the Command Palette: **Clavus: Open Command Hub**, **Focus Protected Features**, **Activate Licence**, **Licence Status**, **Jump to Protected Piece**.

### Explorer badges

| Badge | Meaning |
| :--- | :--- |
| **●** | Whole file protected (or folder fully covered) |
| **◐** | Partial — one or more span locks (or folder partially covered) |
| **○** | One or more pieces unlocked to edit |
| **!** | Protection alert (drift) or circuit breaker on that path |

### Gutter rail colours

| Colour | Meaning |
| :--- | :--- |
| **Green** | Protected and intact |
| **Amber** | Unlocked to edit |
| **Red** | Protection alert (code or Proof Check drifted) |

---

## Agent & terminal reference

AI agents talk to Clavus through **MCP tools** and the editor’s PreToolUse hooks. Humans use the Padlock UI (or their own terminal).

### Multi-root workspaces

Each open folder keeps its own `.clavus/` lock map. File hooks follow the folder that owns the file. MCP tools take an optional `project` path, or infer the owning folder from the file being edited.

The shell guard allows a read-only copy of a locked file into another open folder. It blocks writes into a locked path in another folder, and it blocks local script droppers that would rewrite protected files.

### Agent contract

`clavus guide --agent` prints a short read-only contract: allowed commands, lock counts, and how to send an Unlock Proposal. Add `--json` for a machine-readable copy. MCP exposes the same contract at `clavus://contract`. Agents may run `guide`. They still cannot attach Proof Check commands.

### What AI agents **can** do

| Capability | Examples |
| :--- | :--- |
| **Tighten protections** | Add span / file / folder locks; upgrade a Lock with a Proof Check; re-lock after **you** unlocked |
| **Link features** | Record connections between protected pieces |
| **Read-only diagnosis** | Integrity check; Glass-Vault failure diagnosis; priority-lock suggestions; advisory edit check; `clavus guide --agent` / MCP `clavus://contract` |
| **Read locked code** | Inspect, search, and run tests — agents are not blind to locked pieces |

### What AI agents are **hard-blocked** from doing

| Blocked action | Why |
| :--- | :--- |
| Unlock or remove any lock | Only the human opens the ratchet |
| Edit / remove / weaken Proof Checks | Checks stay coupled to the lock |
| Attach Proof Check commands (`--check` / `--cmd`) | Only the human names the command that must keep passing |
| Unlink connected features | Loosening connections is human-only |
| Reset the Credit-Burn Circuit Breaker | You clear it after fixing the cause |
| Run `clavus doctor --fix` | Repairing hooks and runtime files is human-only |
| Edit `.clavus/` or editor hook configs | Control plane is immutable for agents |
| Disable Clavus by rewriting hooks from the agent | Fail-closed shell + control-plane guards |

If an agent believes a locked piece is the bug, it must stop editing and give you an **Unlock Proposal** (evidence, minimal change, how it will verify). You decide whether to unlock.

Related: [HOW_TO_GUIDES.md](HOW_TO_GUIDES.md) · [ERROR_CODES.md](ERROR_CODES.md)
