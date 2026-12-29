# sidelit-dev

**Zero-dependency, local-only developer tools for multi-agent coding workflows across Claude Code, Codex, and Antigravity.**

*Five lights from the same angle can miss the same scratch. Move one to the side.*

## Repositories

| Project | What it does | Quick Start |
| --- | --- | --- |
| [**`sidelit`**](https://github.com/sidelit-dev/sidelit) ([npm](https://www.npmjs.com/package/sidelit)) | Cross-model code review & delegation Agent Skill + CLI. Stay in **Antigravity (`agy`)**, **Claude Code**, or **Codex** while dispatching your other signed-in CLIs in parallel over native wire protocols (`codex app-server`, `agy acp`, Claude `stream-json`). | `npx skills add sidelit-dev/sidelit`<br>`npx sidelit doctor` |
| [**`sidelit-web`**](https://github.com/sidelit-dev/sidelit-web) ([npm](https://www.npmjs.com/package/sidelit-web)) | Offline, loopback-only **multi-agent Usage dashboard** (daily tokens, cache savings, API-equivalent USD across Claude Code, Codex, and Antigravity) and live **collaboration timeline** for `sidelit` or any custom CLI orchestrator (`--source`). | `npx sidelit-web` |

## Principles

- **Symmetric multi-agent orchestration**: any installed CLI (**Antigravity**, **Claude Code**, or **Codex**) can coordinate the others with persistent resumable threads—not a one-way wrapper or one-shot shell diff.
- **Zero runtime dependencies & 100% local**: runs on Node.js `>= 24.3` built-ins; never scrapes or stores vendor OAuth tokens/API keys, never calls undocumented endpoints, and never sends telemetry.
- **Strict isolation**: read-only offline local log scanning runs in an isolated child process (`--no-local-logs` to hard-lock off), and `sidelit-web` binds strictly to `127.0.0.1` with Host/Origin/Bearer/CSP guards.