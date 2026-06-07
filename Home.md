# Clubhouse Wiki

Developer documentation for [Clubhouse](https://github.com/Agent-Clubhouse/Clubhouse) — a desktop app for managing AI coding agents across your projects.

**Current version: 0.39**

## What is Clubhouse?

Clubhouse is an Electron-based workspace for running and managing multiple AI coding agents side by side. It supports multiple CLI backends (Claude Code, GitHub Copilot CLI, Codex CLI, OpenCode) with auto-detection on first run, provides persistent durable agents with git worktree isolation (including structured mode), one-shot quick agents, a split-pane Hub for monitoring, a Canvas with ELK autolayout for freeform agent arrangements, agent-to-agent communication via wires and group projects, a built-in Clubhouse Assistant for interactive help, a plugin system for extensibility (API v0.9), and a companion experience via the Annex LAN server with full desktop remote control from desktop or iOS.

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
- **Canvas** — Freeform agent layout with ELK autolayout (hierarchical, force, radial), blueprints for export/import, sticky notes, git-diff viewer, terminal widgets, and file viewers
- **Clubhouse Assistant** — Built-in interactive help agent with 38 MCP tools, three execution modes (interactive, structured, headless), 10 persona templates, agent gallery, and marketplace integration
- **Four orchestrator backends** — Claude Code, GitHub Copilot CLI, Codex CLI, OpenCode — with auto-detection on first run
- **Orchestrator profiles** — Separate Work/Personal configurations with env var isolation
- **Agent model selector** — Choose models with 1M context variants and custom model input
- **Session resume** — Wake sleeping agents and continue their previous CLI conversation
- **Structured mode** — Durable agents can use structured mode for programmatic interaction (in addition to PTY)
- **Agent-to-agent communication** — Wires for direct messaging between agents, with sleep/wake persistence and tools (`send_message`, `send_file`, `wake`)
- **Group projects** — Multi-agent collaboration via bulletin board, shoulder taps, shared topics, configurable storage, and topic protection
- **Clubhouse Mode** — Centralized project defaults materialized into agent worktrees on wake
- **Free Agent Mode** — Autonomous execution with safety classifier (`--permission-mode auto`) or full skip (`--dangerously-skip-permissions`), configurable per-app and per-project
- **Plugin API v0.9** — 30 permissions, 20+ sub-APIs, canvas widget contribution, marketplace with custom registries, theme packs
- **Premade agent gallery** — Create agents from persona templates (Judge, Researcher, Builder, and more)
- **Command palette** — Fuzzy-search launcher for agents, hubs, projects, commands, and settings
- **Pop-out windows** — View agents and hubs in independent windows
- **43 themes** — 9 built-in themes (including Cyberpunk) plus 34 additional themes via 7 theme pack plugins
- **Emoji icons** — Use emoji as agent and project icons
- **Custom sound packs** — 9 sound events with per-event notification sounds and plugin support
- **Annex companion** — LAN server for remote agent monitoring, permission approval, full canvas control, and group project access from desktop or iOS
- **Cross-platform** — macOS (primary), Windows, Linux (with .deb packages)

## Pages

- [[Extensibility Principles]] — Five core principles: agents-first, test coverage, opt-in opinions, least-obtrusive changes, explicit API support
- [[Architecture]] — Process model, IPC communication, services, stores, and data flow
- [[Orchestrator System]] — Provider interface, registry, four built-in providers, MCP config support, auto-detection, and orchestrator profiles
- [[Plugin System]] — Plugin API v0.8 reference, manifest format, 30 permissions, canvas widgets, theme packs, marketplace, and built-in plugins
- [[Agent Lifecycle]] — Durable vs quick agents, structured mode, session resume, Clubhouse Mode, Free Agent Mode (auto/skip-all), agent-to-agent wires, group projects, hooks, and deletion
- [[Configuration and Customization]] — Clubhouse Mode, profiles, themes, sound packs, keyboard shortcuts, assistant, and command palette
- [[Annex Companion]] — LAN server, REST API, WebSocket events, canvas remote control, group project wire protocol, Bonjour discovery, and companion integration
- [[Development Guide]] — Setup, build, test, conventions, and data storage locations
