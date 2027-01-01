# How-to guides

Practical recipes for everyday Clavus use.

Site: [clavus.dev/docs/guides](https://clavus.dev/docs/guides).

---

## Guide 1: The Startup Sprint Ratchet

**Goal:** Ship fast without letting the agent rewrite the 10-20% that already works.

1. Turn on the Shield ([QUICKSTART.md](QUICKSTART.md)).
2. Run **Suggest Priority Locks** and lock only critical bedrock (auth, money paths, parsers, core domain).
3. Prefer **Lock Piece** for speed; add **Proof Checks** on the pieces that must never regress.
4. Leave the rest of the tree unlocked. Vibe freely there.
5. When you need a cross-cutting change that touches locked files:
   - **Unlock File / Folder…** for that area (or unlock specific pieces),
   - edit / let the agent edit,
   - **Re-lock All Unlocked Pieces** (or re-lock piece by piece).

**Auto-Save Before Sealing (v0.1.7+):** Running **Re-lock Piece**, **Re-lock All**, **Lock**, or **Seal @clavus tag** automatically saves matching dirty editor documents (including coupled test files) via VS Code's native save before hashing and sealing. Editor undo history is preserved, sealing aborts cleanly if a save fails (never sealing stale disk bytes), and the gutter cache flushes immediately so rails turn solid green with zero false red drift flash.

You stay in control of the ratchet line. Agents cannot open it for you.

---

## Guide 2: Pairing code with Proof Checks (and Auto-Check)

**Attach an existing test**

1. Lock or select a Lock (code-only) piece.
2. **Test + Lock Piece…** (or **Add Proof Check (Auto-Check)** / **Edit Proof Check**).
3. Choose the existing test file (and optional command).
4. Clavus stores the check path with the lock. While locked, agents cannot edit that check file to cheat.

**Share one test across a folder**

1. Right-click the folder → **Clavus ▸ Lock ▸ Test + Lock Folder…**.
2. Pick one smoke test that covers the folder's contract.
3. Eligible files lock as whole-file locks sharing that check metadata.

**Generate a smoke check with Auto-Check**

1. Lock a piece that still has no check.
2. **Proof Checks ▸ Add Proof Check (Auto-Check)**.
3. Clavus generates or wires a minimal smoke check and upgrades the lock.
4. Keep the generated assertion honest. Auto-Check is a starter, not a full suite.

---

## Guide 3: Glass-Vault debugging

**What happens when a locked function really has a bug**

1. Agents still have **full read access** and can run tests.
2. They must **not** paper over the bug in callers.
3. They should stop and give you an **Unlock Proposal**: failing evidence, the minimal change, and how they will verify after unlock.

**Reading an Unlock Proposal**

- Location of the locked piece
- Recorded "why" (if you wrote one)
- Attached Proof Check path
- The three proposal parts above

**Your next clicks**

1. **Shield & Connections ▸ Inspect Alerts** (or click the red status / `!` badge).
2. Review the Likely Root Cause in the Visual Inspector if the Credit-Burn breaker fired.
3. **Unlock Suspect to Fix** (Command Hub / alerts), or unlock the piece yourself.
4. Let the agent (or you) apply the minimal fix → **Re-lock** → confirm the Proof Check passes.
5. If the breaker was latched, **Reset Circuit Breaker** only after the cause is fixed.

---

## Guide 4: Working with formatters on save (Prettier, ESLint `--fix`, Ruff, Black)

**Why `CLAVUS_FORMATTING_DRIFT` fires**

Clavus seals the exact bytes of a locked piece. Format-on-save that rewrites spacing, quotes, or imports inside a lock looks like an unauthorised edit. Clavus fails closed.

**Two clean fixes (2 clicks)**

1. **Revert** the formatter's change with Git (or Undo), leave the lock intact.  
2. Or **Unlock Piece to Edit** → let the formatter run → **Re-lock Piece** to accept the new formatting as the sealed baseline.

Avoid "disable Clavus" as the fix. Prefer unlock → format → re-lock for intentional style changes on protected code.

---

## Guide 5: Using Clavus with Cursor vs Claude Code CLI

**Hook wiring**

- **Turn On / Repair Clavus Shield** installs both harnesses when available (`init --all`).
- Cursor: `.cursor/hooks.json` (fail-closed JSON decisions).
- Claude Code: `.claude/settings.json` (PreToolUse reject → exit code 2).

**What you see when blocked**

| Harness | Typical signal |
| :--- | :--- |
| **Cursor** | Agent message / tool denial with a `CLAVUS_*` code and Unlock Proposal text for locked pieces |
| **Claude Code** | Hook stderr / blocked tool with the same Maker-plain codes |

**Verify setup**

1. Lock a tiny function.
2. Ask the agent to edit it **without** unlocking. It should be blocked (`CLAVUS_LOCKED_SPAN`).
3. Unlock → ask again → edit should proceed → Re-lock.
4. Open **Visual Inspector** and confirm the piece appears under Protected Pieces.

Requires **Node.js 22+** on `PATH` for both harnesses.

---

## Guide 6: Connecting features & reading the Visual Inspector

**Auto-Link detected import connections**

1. Protect related pieces.
2. **Shield & Connections ▸ Link Connected Pieces**.
3. When Clavus detects import connections, confirm **Auto-Link Connections**.
4. Bindings appear in `clenched.json` and in the Inspector map.

**Reading the Inspector**

| Panel | Use it for |
| :--- | :--- |
| **Protected Pieces** | Search/filter Protected / Unlocked / Alert; jump to a piece |
| **Connected Features** | See what sits above the ratchet line (unlocked edits) vs below (protected) |
| **Credit-Burn Gauge** | How close repeated failures are to pausing the agent |
| **Live Shield Log** | Recent allow/block events; **Likely Root Cause** when diagnosis has a top suspect |

Licence / Live pills in the header show Hobbyist, Pro, or Pro+ status. Live telemetry is gated to Pro/Pro+; **existing locks always remain visible and enforceable**.
