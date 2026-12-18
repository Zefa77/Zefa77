# Gretzky

Building local-first developer tools, terminal UIs, and privacy software in **TypeScript** and **Node.js**. Everything runs locally—no cloud dependencies, no telemetry, $0 to run.

---

## Selected Work

### [Foxback](https://github.com/Zefa77/foxback) — Terminal smoke detector for AI coding agents
[Live Site](https://zefa77.github.io/foxback/) · [Quickstart](https://zefa77.github.io/foxback/quickstart.html) · [Source](https://github.com/Zefa77/foxback) · `TypeScript` `Node.js` `TUI` `56 tests`

<p align="center">
  <a href="https://zefa77.github.io/foxback/">
    <img src="https://raw.githubusercontent.com/Zefa77/foxback/main/assets/preview-terminal.svg" alt="Foxback Terminal Telemetry Cockpit" width="100%" />
  </a>
</p>

Watches local session logs from Claude Code, Codex CLI, Cursor, Gemini CLI, and Antigravity in real time—read-only, zero hooks, zero config.

- Detects retry loops, reasoning spirals, context thrash, token spikes, and mass file deletions before an agent burns your session.
- Includes a live terminal cockpit, step-by-step trace inspector, one-key rescue/handoff prompts, and automatic secret scrubbing.

---

### [Lynxpace](https://github.com/Zefa77/lynxpace) — Local neural flight tracker & ETA speedometer for AI coding agents
[Live Site](https://zefa77.github.io/lynxpace/) · [Quickstart](https://zefa77.github.io/lynxpace/quickstart.html) · [Source](https://github.com/Zefa77/lynxpace) · `TypeScript` `Node.js` `RWKV-7` `TUI`

<p align="center">
  <a href="https://zefa77.github.io/lynxpace/">
    <img src="https://raw.githubusercontent.com/Zefa77/lynxpace/main/assets/preview-terminal.svg" alt="Lynxpace Snow Country Terminal HUD powered by LinkHorizon-1" width="100%" />
  </a>
</p>

Pairs read-only local agent log watchers with **LinkHorizon-1**, a custom local RWKV-7 neural horizon engine—giving you live ETAs, `[low, high]` ranges, remaining tokens/steps, cost estimates, and scope-spike alerts.

- Predicts remaining work decoupled from API latency swings using `O(1)` recurrent state prefix caching—zero cloud API keys.
- Ships with a Snow Country terminal HUD, an Arctic Ice web dashboard, pause-aware phase breakdowns, and local `node:sqlite` history.

---

### [Ghostcheck](https://github.com/Zefa77/ghostcheck) — Local-first OSINT & digital footprint auditor
[Live Preview](https://zefa77.github.io/ghostcheck/) · [Source](https://github.com/Zefa77/ghostcheck) · `Node.js` `TypeScript` `Three.js` `31 tests`

<p align="center">
  <a href="https://zefa77.github.io/ghostcheck/">
    <img src="https://raw.githubusercontent.com/Zefa77/ghostcheck/main/assets/ghostcheck-demo.webp" alt="Ghostcheck orbital landing UI" width="49%" />
  </a>
  <a href="https://zefa77.github.io/ghostcheck/">
    <img src="https://raw.githubusercontent.com/Zefa77/ghostcheck/main/assets/ghostcheck-scan-v2.png" alt="Ghostcheck live streaming username scan and confirmed profile cards" width="49%" />
  </a>
</p>

Audits your public digital footprint across 550+ sites from `127.0.0.1` with no database, no search history, and no third-party tracking.

- Streams live checks across usernames, emails, GitHub, Gravatar, OpenPGP, local `.mbox` archives, and breach catalogs into a Three.js orbital UI.
- Built around direct source links, an offline sample mode, and clean JSON/PDF exports.

---

## Stack

`TypeScript` · `Node.js` · `RWKV-7` · `Three.js` · `Vitest` · `CLI / TUI` · `AI Agent Tooling` · `Privacy & OSINT`