# Clubhouse Wiki

Developer documentation for [Clubhouse](https://github.com/Agent-Clubhouse/Clubhouse) — a desktop app for managing AI coding agents across your projects.

**Current version: 0.33**

## What is Clubhouse?

Clubhouse is an Electron-based workspace for running and managing multiple AI coding agents side by side. It supports multiple CLI backends (Claude Code, GitHub Copilot CLI, Codex CLI, OpenCode), provides persistent durable agents with git worktree isolation, one-shot quick agents, a split-pane Hub for monitoring, a plugin system for extensibility, and an iOS companion via the Annex LAN server.

## Design Philosophy

Clubhouse is **unopinionated by design**. The core provides capabilities — not workflows. How you organize agents, what models you use, and what a productive session looks like is up to you. Opinionated workflows are built as plugins, not baked into the host. See [[Extensibility Principles]] for the full framework.

## Key Features

- **Multi-agent workspace** — Run durable and quick agents concurrently in a split-pane Hub
- **Four orchestrator backends** — Claude Code, GitHub Copilot CLI, Codex CLI, OpenCode
- **Orchestrator profiles** — Separate Work/Personal configurations with env var isolation
- **Session resume** — Wake sleeping agents and continue their previous CLI conversation
- **Clubhouse Mode** — Centralized project defaults materialized into agent worktrees on wake
- **Plugin API v0.6** — 22 permissions, 20 sub-APIs, marketplace with custom registries
- **Command palette** — Fuzzy-search launcher for agents, hubs, projects, commands, and settings
- **Pop-out windows** — View agents and hubs in independent windows
- **8 built-in themes** — Catppuccin, Nord, Dracula, Tokyo Night, Gruvbox, Solarized, Terminal
- **Custom sound packs** — Per-event notification sounds with plugin support
- **Annex companion** — LAN server for remote agent monitoring and permission approval from iOS
- **Cross-platform** — macOS (primary), Windows, Linux

## Pages

- [[Extensibility Principles]] — Core design philosophy: opt-in opinions, least-obtrusive changes, explicit API support
- [[Architecture]] — Process model, IPC communication, services, stores, and data flow
- [[Orchestrator System]] — Provider interface, registry, four built-in providers, and orchestrator profiles
- [[Plugin System]] — Plugin API v0.6 reference, manifest format, 22 permissions, marketplace, and built-in plugins
- [[Agent Lifecycle]] — Durable vs quick agents, session resume, Clubhouse Mode, Free Agent Mode, hooks, and deletion
- [[Configuration and Customization]] — Clubhouse Mode, profiles, themes, sound packs, keyboard shortcuts, and command palette
- [[Annex Companion]] — LAN server, REST API, WebSocket events, Bonjour discovery, and iOS integration
- [[Development Guide]] — Setup, build, test, conventions, and data storage locations
