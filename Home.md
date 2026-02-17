# Clubhouse Wiki

Developer documentation for [Clubhouse](https://github.com/masra91/Clubhouse) — a desktop app for managing AI coding agents across your projects.

## Design Philosophy

Clubhouse is **unopinionated by design**. The core provides capabilities — not workflows. How you organize agents, what models you use, and what a productive session looks like is up to you. Opinionated workflows are built as plugins, not baked into the host. See [[Extensibility Principles]] for the full framework.

## Pages

- [[Extensibility Principles]] — Core design philosophy: opt-in opinions, least-obtrusive changes, explicit API support
- [[Architecture]] — Process model, IPC communication, services, stores, and data flow
- [[Orchestrator System]] — Provider interface, registry, resolution, and built-in providers
- [[Plugin System]] — API reference, manifest format, permissions, and built-in plugins
- [[Agent Lifecycle]] — Durable vs quick agents, spawn modes, hooks, and deletion
- [[Development Guide]] — Setup, build, test, conventions, and data storage locations
