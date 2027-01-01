# FAQ

Plain answers for makers and hobbyists.

Site: [clavus.dev/faq](https://clavus.dev/faq).

---

### 1. What if a locked function actually *is* the bug — is my AI blind to it?

No. Agents can still **read** the locked code, search it, and run tests. They must not invent caller workarounds. They should send you an **Unlock Proposal**; you unlock intentionally, they fix, then you re-lock. See [Guide 3](HOW_TO_GUIDES.md#guide-3-glass-vault-debugging).

### 2. Can Cursor or Claude Code disable Clavus, unlock code, or weaken tests behind my back?

No. Agents are on a **one-way ratchet**: they may add or tighten locks, not unlock, remove locks, edit Proof Checks, unlink features, reset the Circuit Breaker, or rewrite `.clavus/` / hook configs. Those actions stay human-only.

### 3. Won't this slow down fast startup sprints or vibe-coding?

Only if you lock everything. Lock the **10–20% bedrock**; leave the rest free. Use **Unlock File / Folder** + **Re-lock All** for intentional refactors. See [Guide 1](HOW_TO_GUIDES.md#guide-1-the-startup-sprint-ratchet).

### 4. Does Clavus send my code to the cloud or burn extra agent tokens?

Clavus enforcement and the Visual Inspector are **local-first**. Your project source is not uploaded by Clavus for locking or diagnosis. Licence activation talks to the licence portal with a key — not your repository. Clavus does not run its own coding agent; the Credit-Burn breaker exists to **stop** agents burning tokens on stuck loops.

### 5. Why does Clavus require Node.js 22+?

Hooks and the bundled CLI run as Node processes. Node 22+ is the supported runtime on your `PATH` (`CLAVUS_NODE_MISSING` if it is absent).

### 6. Which languages are supported?

**TypeScript**, **JavaScript**, and **Python** (AST-aware piece locks). Other file types are not span-locked in this beta; prefer whole-file locks only where the product allows, or wait for later language packs.

### 7. Why did Prettier / Ruff trigger a red alert?

Format-on-save rewrote sealed bytes inside a lock → **`CLAVUS_FORMATTING_DRIFT`**. Revert, or Unlock → format → Re-lock. See [Guide 4](HOW_TO_GUIDES.md#guide-4-working-with-formatters-on-save-prettier-eslint---fix-ruff-black).

### 8. What happens if I click away or cancel mid-prompt?

Multi-step Padlock prompts are **safe-cancel**: cancelling aborts the incomplete action. You will not get a half-applied “verified” lock from a cancelled Proof Check picker. Re-run the command if you still want the change.

### 9. Should I commit `.clavus/clenched.json` to Git?

**Yes.** That file is the shared lock map. Ignore volatile files like `.clavus/events.jsonl` and `.clavus/runtime_state.json`. See the snippet in [QUICKSTART.md](QUICKSTART.md).

### 10. How do tiers and offline licensing work? (Zero-Hostage Promise)

Unkeyed installs start in the free **Hobbyist** tier (up to **3** active locks, no account or credit card required). Timed offline Ed25519 `CLV1` keys unlock **Pro** or **Pro+ (Swarm)** locally with perpetual fallback. Existing locks, pre-edit enforcement, integrity checks, unlocking, and removal **never break or expire** if you do not renew. Nothing is wiped, disabled, or held hostage.

### 11. How do I cleanly uninstall Clavus or remove all locks?

1. **Remove All Locks** (or remove locks by path) to clear protections.  
2. Optionally delete `.clavus/` after removing locks if you no longer need the project state.  
3. Remove or repair hook entries if you installed Shield (or re-run init elsewhere).  
4. Uninstall the extension from Cursor / VS Code.  
Licence files under `~/.clavus/` are separate — deactivate or delete only if you intend to.

### 12. How do I report a bug or claim a Founding Maker beta key?

Email [ops@eighthnail.com](mailto:ops@eighthnail.com) or open a GitHub Issue with the beta feedback template. Include OS, editor/agent, first-minute experience, formatter false positives, and an honest gut check — that is enough to request a Founding Maker key.
