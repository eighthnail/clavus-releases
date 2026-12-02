# Features & Commands

What every Clavus function does, when to use it, and what changes on disk.

Site: [clavus.dev/docs/features](https://clavus.dev/docs/features).

---

## Which lock should I use?

| | **Quick Freeze Piece** | **Lock Piece with Proof Check** | **Quick Freeze File / Folder / Project** | **Lock File / Folder with Proof Check** |
| :--- | :--- | :--- | :--- | :--- |
| **What it protects** | One function or class (AST span) under the cursor | Same span, plus a coupled smoke/test file | Whole file, every eligible file in a folder, or the whole project | Same whole-file scope, plus one shared Proof Check |
| **Inline `// clavus:` / `# clavus:` comment** | Yes — added above the piece | Yes — same weld comment | **No** — whole-file hash only | **No** — whole-file hash only |
| **Writes `.clavus/clenched.json`** | Yes (`quick_freeze`, span) | Yes (`verified`, span + Proof Check path) | Yes (`quick_freeze`, `scope: file`) | Yes (`verified`, `scope: file` + Proof Check) |
| **Agent cannot edit the piece** | Yes | Yes | Yes | Yes |
| **Agent cannot edit / skip the check** | N/A (no check yet) | Yes — check is frozen with the piece | N/A until you add a check | Yes |
| **Pick when** | Bedrock works; you want speed | Bedrock must keep passing a real assertion | Broad freeze without touching every function | Folder/file must stay green under one shared test |

**Rule of thumb:** protect the 10–20% that must not regress with **Proof Checks**; use **Quick Freeze** for everything else that already works; use **file/folder** locks when span-by-span would be busywork.

---

## Complete `Clavus ▸` menu reference

Right-click in the editor or Explorer → **Clavus**. Five submenus:

### Freeze & Lock

| Command | What it does | When to use it | What changes on disk |
| :--- | :--- | :--- | :--- |
| **Suggest Priority Locks** | Ranks pieces worth protecting next (local import fan-in, high-impact domains, missing links) | After Shield is on; when you are unsure what to lock first | Read-only until you accept a suggestion; accepting then writes locks / links as chosen |
| **Quick Freeze Piece** | Freezes the function/class under the cursor | Bedrock works; no test attached yet | Weld comment + `clenched.json` span (`quick_freeze`) |
| **Lock Piece with Proof Check** | Freezes the span and attaches a Proof Check | You have (or will pick) a test that must keep passing | Weld + `clenched.json` verified lock + Proof Check metadata |
| **Quick Freeze File** | Freezes the whole file by content hash | File is a unit of bedrock | `clenched.json` file-scope lock; **no** weld comment |
| **Lock File with Proof Check…** | Whole-file freeze + Proof Check prompt | File must stay green under a named check | File-scope verified lock + Proof Check path |
| **Quick Freeze Folder…** | Freezes eligible source files under a folder | Module / package boundary | One file-scope lock per eligible file |
| **Lock Folder with Proof Check…** | Folder freeze with one shared Proof Check | Shared smoke test covers the folder | File-scope verified locks + shared check metadata |
| **Freeze Entire Project** | Quick-freezes eligible files under the project root | Rare; broad emergency freeze | Many file-scope `quick_freeze` locks |

### Unlock & Re-lock

| Command | What it does | When to use it | What changes on disk |
| :--- | :--- | :--- | :--- |
| **Unlock Piece to Edit** | Opens one protected piece for intentional edits | You (or the agent, after your unlock) need to change that piece | `clenched.json` marks the piece unlocked; weld stays |
| **Re-lock Piece** | Closes the unlock window; runs Proof Check if present | Edits are done and checks pass | Lock restored; hashes refreshed |
| **Unlock File / Folder…** | Unlocks every protected piece under a path | Cross-cutting refactor in one area | Multiple unlock cards under that path |
| **Unlock All Protected Pieces** | Unlocks every piece in the project | Rare full-project intentional edit | All active unlocks recorded |
| **Re-lock All Unlocked Pieces** | Re-locks every open unlock | After a bulk refactor | All unlocks closed (Proof Checks must pass where attached) |

### Proof Checks

| Command | What it does | When to use it | What changes on disk |
| :--- | :--- | :--- | :--- |
| **Add Proof Check (Auto-Check)** | Upgrades a Quick Freeze: generates or attaches a smoke check | Piece is frozen but has no assertion yet | Lock becomes verified; check file may be created; metadata in `clenched.json` |
| **Edit Proof Check** | Points an existing verified lock at a different check / command | Test moved or command changed | Updates Proof Check path/command on the lock |
| **Remove Proof Check** | Downgrades verified → Quick Freeze | You want freeze without a coupled test | Clears Proof Check fields; weld / freeze remain |
| **Check All Protections** | Audits every lock for drift, missing files, or broken checks | After merges, formatter runs, or before a release | Read-only audit; may surface alerts (no lock removal) |

### Remove Protection

| Command | What it does | When to use it | What changes on disk |
| :--- | :--- | :--- | :--- |
| **Unfreeze Piece** | Removes protection for one piece | Piece should no longer be locked | Removes lock entry; weld comment should be cleaned up if present |
| **Unfreeze File / Folder…** | Removes locks under a path | Retiring a module’s protections | Deletes matching lock entries |
| **Unfreeze All…** | Removes every lock in the project | Clean uninstall of protections (with confirmation) | Clears lock map entries |

### Shield & Connections

| Command | What it does | When to use it | What changes on disk |
| :--- | :--- | :--- | :--- |
| **Turn On / Repair Clavus Shield** | Creates `.clavus/` if needed; installs / repairs Cursor + Claude hooks | First setup; after hook files were deleted or broken | `.clavus/clenched.json`; `.cursor/hooks.json` and/or `.claude/settings.json` |
| **Open Visual Inspector** | Opens the local read-only Inspector | Diagnosis, connections, Credit-Burn view | Starts local HTTP on `127.0.0.1` (no cloud) |
| **Link Connected Pieces** | Records that protected piece A depends on B (multi-select; can Auto-Link imports) | Features must move together above/below the ratchet | Bindings in `clenched.json` |
| **Unlink Connected Pieces** | Removes a recorded connection | Connection was wrong or obsolete | Removes binding |
| **Inspect Alerts** | Lists protection alerts / circuit-breaker hits | Red badges, drift, or breaker paused edits | Read-only; may offer **Unlock Suspect to Fix** |
| **Reset Circuit Breaker** | Clears the Credit-Burn pause | After you fixed the Likely Root Cause | Clears local breaker latch (`runtime_state`) |
| **Manage Licence & Trial** | Shows trial / sandbox / Maker licence status; activate when ready | Trial ending; need more than 3 locks | Updates `~/.clavus/licence.json` (not project Git) |

### Status Bar Command Hub

Click the Clavus status bar item (`Clavus`, `N protected`, alert, or Circuit Breaker) to open the **Command Hub** — a short picker for the same actions (including **Unlock Suspect to Fix** when the breaker is active).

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

### What AI agents **can** do

| Capability | Examples |
| :--- | :--- |
| **Tighten protections** | Add span / file / folder locks; upgrade a Quick Freeze with a Proof Check; re-lock after **you** unlocked |
| **Link features** | Record connections between protected pieces |
| **Read-only diagnosis** | Integrity check; Glass-Vault failure diagnosis; priority-lock suggestions; advisory edit check |
| **Read locked code** | Inspect, search, and run tests — agents are not blind to locked pieces |

### What AI agents are **hard-blocked** from doing

| Blocked action | Why |
| :--- | :--- |
| Unlock or unfreeze any piece | Only the human opens the ratchet |
| Edit / remove / weaken Proof Checks | Checks stay coupled to the lock |
| Unlink connected features | Loosening connections is human-only |
| Reset the Credit-Burn Circuit Breaker | You clear it after fixing the cause |
| Edit `.clavus/` or editor hook configs | Control plane is immutable for agents |
| Disable Clavus by rewriting hooks from the agent | Fail-closed shell + control-plane guards |

If an agent believes a locked piece is the bug, it must stop editing and give you an **Unlock Proposal** (evidence, minimal change, how it will verify). You decide whether to unlock.

Related: [HOW_TO_GUIDES.md](HOW_TO_GUIDES.md) · [ERROR_CODES.md](ERROR_CODES.md)
