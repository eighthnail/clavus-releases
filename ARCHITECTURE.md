# Architecture (public overview)

How Clavus works, without proprietary internals.

Site: [clavus.dev/architecture](https://clavus.dev/architecture).

---

## Syntax-aware AST anchoring (not line numbers)

Piece locks bind to **syntax units** — functions and classes — via the language grammar (TypeScript / JavaScript / Python). Clavus records a stable id, a content seal, and (for span locks) a short weld comment (`// clavus:` or `# clavus:`) so protection survives ordinary line drift from edits elsewhere in the file.

Whole-file and folder locks seal the **file contents** instead of inserting weld comments. Either way, enforcement is content-aware: edits outside a sealed region are allowed; edits that change sealed bytes without an unlock are blocked.

## Coupled Proof Checks

A Proof Check is a real test or smoke command stored with the lock. While the piece is locked:

- agents cannot silently rewrite the check to make it pass,
- re-lock runs the check and refuses to close the unlock window if it fails.

Lock (code-only) skips the check for speed; you can upgrade later with Auto-Check or by attaching an existing file.

## Native hook enforcement & One-Way Agent Ratchet

Clavus installs native PreToolUse (and related) hooks for **Cursor** and **Claude Code**. Before an agent edit or risky shell mutation lands, the hook asks Clavus whether the change touches sealed code, a locked check, or the control plane.

Agents may **tighten** (add locks, attach checks, link features, re-lock after you unlocked). Agents may **not** unlock, remove locks, weaken checks, unlink, reset the breaker, or edit `.clavus/` / hook configs. That asymmetry is the One-Way Agent Ratchet.

## Glass-Vault diagnosis & deterministic fault localisation

When locked code is involved in a failure, Clavus keeps the vault **readable**. Agents get full read access and a structured **Unlock Proposal** protocol instead of being encouraged to bypass the lock through callers.

Deterministic diagnosis ranks likely root-cause protected pieces from failing checks and recent shield events so you can unlock the smallest correct surface — not guess with more tokens.

## Credit-Burn Circuit Breaker

If an agent repeatedly fails against the same protected target, Clavus latches a **Credit-Burn Circuit Breaker**: further burning edits pause until a human inspects the Likely Root Cause, fixes (often via **Unlock Suspect to Fix**), and resets the breaker. The goal is fewer wasted model calls, not more.

## Offline-first Zero-Hostage ownership

Locks live in your project (`.clavus/clenched.json`). Licence state lives on your machine (`~/.clavus/`). The Visual Inspector binds to **localhost only**. Enforcement does not require a cloud round-trip.

**Zero-Hostage Promise:** Unkeyed installs start in the free **Hobbyist** tier (up to 3 active locks, no account required), and timed offline `CLV1` keys unlock **Pro** or **Pro+ (Swarm)** locally. Existing locks, pre-edit enforcement, integrity checks, unlocking, and removal never break or expire if you stay on Hobbyist or choose not to renew.
