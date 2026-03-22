# Clubhouse Wiki

Developer documentation for [Clubhouse](https://github.com/Agent-Clubhouse/Clubhouse) — a desktop app for managing AI coding agents across your projects.

**Current version: 0.38**

## What is Clubhouse?

Clubhouse is an Electron-based workspace for running and managing multiple AI coding agents side by side. It supports multiple CLI backends (Claude Code, GitHub Copilot CLI, Codex CLI, OpenCode), provides persistent durable agents with git worktree isolation, one-shot quick agents, a split-pane Hub for monitoring, an experimental Canvas for freeform agent layouts, agent-to-agent communication via wires and group projects, a plugin system for extensibility, and an iOS companion via the Annex LAN server with full desktop remote control.

## Design Philosophy

Clubhouse is built on five core principles. The first two guide how the team builds Clubhouse itself; the last three guide how the platform extends:

1. **Agents Are First-Class Contributors** — Worktree isolation, equal validation bar, docs-for-everyone, automation-by-default
2. **Extreme Bias for Test Coverage** — Every PR must include tests; failing test = release blocker; API version contract tests
3. **Opinions Are Opt-In** — The core provides capabilities, not workflows; opinionated features belong in plugins
4. **Change at the Least Obtrusive Layer** — Default to the outermost layer that can support a change
5. **Explicit Support, No Silent Regression** — Declare supported API versions explicitly; never quietly break them

See [[Extensibility Principles]] for the full framework.

## Key Features

- **Multi-agent workspace** — Run durable and quick agents concurrently in a split-pane Hub
- **Canvas** (experimental) — Freeform agent layout with git-diff cards, terminal widgets, and file viewers; hub-to-canvas conversion
- **Four orchestrator backends** — Claude Code, GitHub Copilot CLI, Codex CLI, OpenCode
- **Orchestrator profiles** — Separate Work/Personal configurations with env var isolation
- **Session resume** — Wake sleeping agents and continue their previous CLI conversation
- **Agent-to-agent communication** — Wires for direct messaging between agents, with sleep/wake persistence and tools (`send_message`, `send_file`, `wake`)
- **Group projects** — Multi-agent collaboration via bulletin board, shoulder taps, and shared topics
- **Clubhouse Mode** — Centralized project defaults materialized into agent worktrees on wake
- **Plugin API v0.7** — 23 permissions, 20 sub-APIs, marketplace with custom registries, theme packs
- **Command palette** — Fuzzy-search launcher for agents, hubs, projects, commands, and settings
- **Pop-out windows** — View agents and hubs in independent windows
- **30+ themes** — 8 built-in themes plus 30 community themes via 6 theme pack plugins
- **Custom sound packs** — 9 sound events with per-event notification sounds and plugin support
- **Annex companion** — LAN server for remote agent monitoring, permission approval, and full canvas control from desktop or iOS
- **Cross-platform** — macOS (primary), Windows, Linux

## Pages

- [[Extensibility Principles]] — Five core principles: agents-first, test coverage, opt-in opinions, least-obtrusive changes, explicit API support
- [[Architecture]] — Process model, IPC communication, services, stores, and data flow
- [[Orchestrator System]] — Provider interface, registry, four built-in providers, MCP config support, and orchestrator profiles
- [[Plugin System]] — Plugin API v0.7 reference, manifest format, 23 permissions, theme packs, marketplace, and built-in plugins
- [[Agent Lifecycle]] — Durable vs quick agents, session resume, Clubhouse Mode, Free Agent Mode, agent-to-agent wires, group projects, hooks, and deletion
- [[Configuration and Customization]] — Clubhouse Mode, profiles, themes, sound packs, keyboard shortcuts, and command palette
- [[Annex Companion]] — LAN server, REST API, WebSocket events, canvas remote control, Bonjour discovery, and iOS integration
- [[Development Guide]] — Setup, build, test, conventions, and data storage locations
