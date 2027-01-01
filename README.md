# Clavus — Public Releases

**Clavus** is a local-first deterministic padlock for AI coding agents — lock working code so agents cannot break it or cheat your checks.

Works today with Cursor, Claude Code, and VS Code · TypeScript, JavaScript, and Python.

This repository is the public beta pack for [clavus.dev](https://clavus.dev): downloadable `.vsix` builds, checksums, and Maker-facing docs. The product runs **entirely on your machine** — your source stays local.

## Beta overview

- **`.vsix` + Shield hooks** (`clavus`) — install in Cursor or VS Code; Shield wires Cursor and Claude Code hooks.
- **AST-aware locks** for TypeScript, JavaScript, and Python — piece, file, folder, or whole project.
- **Coupled Proof Checks** so agents cannot silently skip or rewrite your smoke tests.
- **One-Way Agent Ratchet** — AI can tighten protection; only you unlock or remove it.
- **Hobbyist (free forever)** — 3 protected pieces. Existing protections are never auto-cleared (**Zero-Hostage Promise**). Pro and Pro+ (Swarm) keys unlock unlimited pieces.

## Download & verify

1. Open the **[v0.1.14 release](https://github.com/eighthnail/clavus-releases/releases/tag/v0.1.14)** (or the **Releases** tab on this repository).
2. Download the latest `clavus-*.vsix` for your beta tag.
3. Download `SHA256SUMS.txt` from the same release.
4. Verify the archive before install:

```bash
# Windows (PowerShell)
Get-FileHash .\clavus-0.1.14.vsix -Algorithm SHA256
# Compare the hash to the matching line in SHA256SUMS.txt

# macOS / Linux
shasum -a 256 clavus-0.1.14.vsix
# or: sha256sum clavus-0.1.14.vsix
```

5. In Cursor or VS Code: **Extensions → … → Install from VSIX…** and choose the verified file.

Then follow [QUICKSTART.md](QUICKSTART.md).

## Documentation

| Doc | What it covers |
| :--- | :--- |
| [QUICKSTART.md](QUICKSTART.md) | Prerequisites and first 60 seconds |
| [FEATURES_AND_COMMANDS.md](FEATURES_AND_COMMANDS.md) | Which lock to use, every `Clavus ▸` command, agent limits |
| [HOW_TO_GUIDES.md](HOW_TO_GUIDES.md) | Practical recipes (sprint ratchet, Proof Checks, debugging, formatters, harnesses, Inspector) |
| [FAQ.md](FAQ.md) | Honest answers for makers and hobbyists |
| [ERROR_CODES.md](ERROR_CODES.md) | Every `CLAVUS_*` code with cause and fix |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Public-safe engineering overview |
| [SECURITY.md](SECURITY.md) | Local-first privacy, checksums, vulnerability reports |
| [EULA.md](EULA.md) | Pre-release beta End User Licence Agreement |
| [CHANGELOG.md](CHANGELOG.md) | User-facing release notes |

Site mirrors: [clavus.dev/docs/features](https://clavus.dev/docs/features) · [clavus.dev/docs/guides](https://clavus.dev/docs/guides) · [clavus.dev/faq](https://clavus.dev/faq) · [clavus.dev/docs/errors](https://clavus.dev/docs/errors) · [clavus.dev/architecture](https://clavus.dev/architecture).

## Founding Maker feedback

Send a short write-up of your first hour with Clavus and you may receive a free **Founding Maker** beta key.

- Email: [ops@eighthnail.com](mailto:ops@eighthnail.com)
- Or open a GitHub Issue using the **Beta feedback** template

Please include OS, editor/agent, what worked in the first minute, any formatter false positives, and your honest gut check.

## Licence

Proprietary — All Rights Reserved (EighthNail). Use of the beta is governed by [EULA.md](EULA.md).
