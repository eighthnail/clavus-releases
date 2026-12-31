# Error codes

Every shipped `CLAVUS_*` code, in plain English.

Site: [clavus.dev/docs/errors](https://clavus.dev/docs/errors).

| Code | Meaning | Common cause | Fix |
| :--- | :--- | :--- | :--- |
| **`CLAVUS_LOCKED_SPAN`** | A protected piece is locked; the edit was refused. | Agent or tool tried to change locked code without an unlock. | Ask the human to click **Unlock Piece to Edit**, then retry. After the change, **Re-lock Piece**. |
| **`CLAVUS_PROOF_CHECK_LOCKED`** | A Proof Check file is locked with its protected piece. | Agent tried to edit the coupled test/smoke file while the piece is locked. | Unlock the protected piece first, then edit the check; re-lock when done. |
| **`CLAVUS_CONTROL_PLANE`** | `.clavus/` and editor hook configs cannot be modified by AI agents. | Agent tried to rewrite `clenched.json`, Cursor hooks, or Claude settings. | Use the Clavus sidebar / menus or your own terminal - not the agent. |
| **`CLAVUS_SHELL_MUTATION`** | A terminal command targets a protected file. | Shell redirect, `sed`, or similar would mutate locked paths. | Edit unlocked files normally, or ask the human to unlock the target first. |
| **`CLAVUS_SHELL_BLOCKED`** | A terminal command was refused. | A local script would rewrite protected paths or Clavus control files. | Use the Clavus sidebar or your own terminal - not a scripted dropper. |
| **`CLAVUS_CHECK_FAILED`** | Re-lock was refused because the Proof Check failed. | Assertions failed after an unlock window. | Fix the failing assertion shown in the output, then click **Re-lock** again. |
| **`CLAVUS_TAG_MISSING`** | The weld comment (`// clavus: <id>` or `# clavus: <id>`) is missing. | Comment deleted or lost in a merge on a span lock. | Restore the comment above the function, or **Remove Lock** if you no longer want protection. |
| **`CLAVUS_CODE_DRIFTED`** | Protected code changed outside an unlock. | Manual edit, bad merge, or tool wrote inside a lock without unlocking. | Revert with Git, or **Unlock → Re-lock** to accept the new baseline. |
| **`CLAVUS_FORMATTING_DRIFT`** | Formatting changed inside a lock (for example Prettier or Ruff on save). | Format-on-save rewrote sealed bytes. | Revert the formatting change, **or** Unlock → let the formatter run → Re-lock to accept it. |
| **`CLAVUS_CHECK_DRIFTED`** | The Proof Check file changed outside an unlock. | Test edited or formatted while still coupled to a locked piece. | Revert the test file, or Unlock → Re-lock the protected piece. |
| **`CLAVUS_CIRCUIT_BREAKER`** | Credit-Burn Circuit Breaker paused repeated failing edits on a piece. | Agent kept failing against the same protected target. | Open **Visual Inspector** for Likely Root Cause, fix it (often **Unlock Suspect to Fix**), then **Reset Circuit Breaker**. |
| **`CLAVUS_LICENCE_CAP`** | Hobbyist allows up to 3 protected pieces (existing ones stay active). | Tried to add a 4th lock on Hobbyist. | **Activate Licence** for unlimited pieces, or remove a lock you no longer need. |
| **`CLAVUS_LICENCE_REQUIRED`** | This feature needs a Pro or Pro+ (Swarm) key. | Suggest Priority Locks (or similar) on Hobbyist. | Run `clavus licence activate <key>` or **Activate Licence** in the sidebar. Existing locks stay fully active. |
| **`CLAVUS_CORRUPT_MANIFEST`** | The Clavus lock file exists but could not be read. | Corrupt or invalid `.clavus/clenched.json`. Messages can include `diagnosticReason` (see Manifest diagnostics below). | Restore from Git or rebuild protections with `clavus init` - edits stay blocked until it is fixed. If `diagnosticReason` is `git_merge_conflict`, resolve the Git conflict markers first, then re-seal. |
| **`CLAVUS_MANIFEST_TAMPERED`** | The Clavus lock file signature does not match, or a sealed signature was removed. Messages include `manifestPath`, `keyPath` when a key file is involved, and `diagnosticReason` (plain reason plus the short code). | Someone edited `.clavus/clenched.json` outside Clavus, swapped or removed the project public key, or stripped the seal while the project is marked sealed. | Run `clavus doctor --project <dir>` and `clavus check` to read those fields. Restore `.clavus/clenched.json` from Git, or ask the human who sealed this project to re-lock from a trusted copy. |
| **`CLAVUS_COMMAND_APPROVAL_REQUIRED`** | A Proof Check command is not approved for this project. | The command is in `clenched.json` but missing from the local approved-commands list (for example after a Git pull). | Run `clavus trust-checks` in your own terminal to approve the listed Proof Check commands. |
| **`CLAVUS_UNTRUSTED_WORKSPACE`** | Proof Check commands only run in a Trusted Workspace. | Untrusted folder, `--no-commands`, or `CLAVUS_UNTRUSTED_WORKSPACE=1`. | Trust the folder in your editor, or lock without running the command for now. |
| **`CLAVUS_NODE_MISSING`** | Node.js 22+ is required on `PATH`. | `node` missing, too old, or not visible to the editor. | Install Node.js 22 or newer and ensure `node` is on `PATH`, then reload the window. |
| **`CLAVUS_AGENT_UNLOCK_FORBIDDEN`** | AI agents can add or tighten protections, but cannot unlock, remove locks, weaken Proof Checks, unlink features, or reset the Circuit Breaker. | Agent tried a loosening CLI/MCP action or shell trick. | Present an **Unlock Proposal** to the human so they unlock intentionally. |
| **`CLAVUS_PROOF_QUALITY_FAILED`** | Test + Lock was refused because the Proof Check is too weak for the project rules. | The check has no real assertions, skips tests, always passes, or otherwise fails a blocking quality rule. | Strengthen the Proof Check so it verifies the protected behaviour, then try again. |
| **`CLAVUS_SWARM_LEASE_CONFLICT`** | Another agent already holds an edit lease on this file (or a contract dependency). | Two agents tried to edit the same path or a coupled contract at once. | Wait for the lease to expire, or work on an independent module. The human can release a lease with `clavus swarm release`. |
| **`CLAVUS_SWARM_CONFLICT_PAUSE`** | Swarm Conflict Pause: agents kept colliding on the same contested file. | Two or more agents alternated edits or failures on one path. | Both agents must pause. Ask the human to run `clavus swarm reset` after deciding who should edit next. |
| **`CLAVUS_SWARM_APPROVAL_PENDING`** | Multiple AI agents were detected; edits are paused until Swarm Management is enabled. | Two or more agents are active in the same repo and Swarm is not yet Once/Always On. | In the editor choose Enable Once or Always On, or run `clavus swarm enable` / `clavus swarm respond once|always|snooze` in your own terminal. |

## Manifest diagnostics

When the lock file cannot be trusted, Clavus reports `CLAVUS_CORRUPT_MANIFEST` or `CLAVUS_MANIFEST_TAMPERED` and a short `diagnosticReason`.

| Reason | Meaning | Fix |
| :--- | :--- | :--- |
| **`git_merge_conflict`** | Git merge conflict markers are still in `.clavus/clenched.json`. | Resolve the conflict markers in `.clavus/clenched.json`, then re-seal (for example by locking or re-locking from a trusted copy). Edits stay blocked until the lock file is readable and sealed again. |

Messages always include Maker-plain guidance; the code in brackets is for search and support.
