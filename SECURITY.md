# Security

Local-first guarantees for Clavus beta builds.

## Privacy

- Locking, hook enforcement, integrity checks, and Glass-Vault diagnosis run **on your machine**.
- Clavus does **not** upload your repository source for those features.
- Licence activation contacts the licence portal with your key and machine label — not your project tree.
- Event logs (`.clavus/events.jsonl`) and runtime state stay local; keep them out of Git if you prefer.

## Visual Inspector binding

- The Inspector HTTP server listens on **`127.0.0.1` only** (loopback).
- Surface is **read-only** (GET/HEAD); it does not accept remote write APIs to change locks.
- Do not expose the Inspector port through a public tunnel.

## Control-plane immutability

AI agents are blocked from modifying:

- `.clavus/clenched.json` and related control files
- `.cursor/hooks.json`
- `.claude/settings.json` (and local Claude settings variants)

Only you (Padlock UI or your own terminal) may change those paths.

## Verify downloads (SHA-256)

Every public release should publish `SHA256SUMS.txt` next to the `.vsix`.

```bash
# Windows (PowerShell)
Get-FileHash .\clavus-padlock-0.1.0.vsix -Algorithm SHA256

# macOS / Linux
shasum -a 256 clavus-padlock-0.1.0.vsix
```

Install only if the hash matches the published sum for that filename.

## Vulnerability reporting

Email **[ops@eighthnail.com](mailto:ops@eighthnail.com)** with:

- Clavus / `.vsix` version
- OS and editor/agent
- Clear reproduction steps
- Impact (e.g. agent bypass of a lock, Inspector exposure)

Please allow reasonable time for a fix before public disclosure of bypasses.
