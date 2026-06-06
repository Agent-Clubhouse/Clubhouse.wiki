# Architecture

Clubhouse is an Electron 40 application built with React 19, TypeScript 5.9, and Zustand 5. It follows Electron's multi-process model with a clean separation between the main process (Node.js), the renderer process (browser/React), and a preload bridge that safely exposes IPC methods.

## Process Model

```
┌─────────────────────────────────────────────────────┐
│                   Main Process                       │
│                                                     │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────┐  │
│  │ Orchestrator │  │   Services   │  │    IPC     │  │
│  │  Providers   │  │  (PTY, Git,  │  │  Handlers  │  │
│  │  (4 built-in)│  │  Files, etc) │  │ (14 modules│  │
│  └─────────────┘  └──────────────┘  └───────────┘  │
│         │                │                │         │
│  ┌──────┴────────────────┴────────────────┘         │
│  │   Hook Server (HTTP) + Annex Server (HTTP/WS)    │
│  └──────────────────────────────────────────────────│
└─────────────────┬───────────────────────────────────┘
                  │ IPC (contextBridge)
┌─────────────────┴───────────────────────────────────┐
│              Preload (window.clubhouse)               │
│         15 namespaces, ~145 IPC channels              │
└─────────────────┬───────────────────────────────────┘
                  │
┌─────────────────┴───────────────────────────────────┐
│                 Renderer Process                     │
│                                                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────┐  │
│  │  React   │  │  Zustand  │  │     Plugin       │  │
│  │   UI     │  │  Stores   │  │     System       │  │
│  │          │  │  (22)     │  │    (API v0.8)    │  │
│  └──────────┘  └──────────┘  └──────────────────┘  │
│                                                     │
│  ┌──────────────────────────────────────────────┐   │
│  │         Pop-out Windows (BrowserWindow)        │   │
│  │   Agent views + Hub views in separate windows  │   │
│  └──────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

### Main Process (`src/main/`)

The main process runs in Node.js and handles all system-level operations:

- **Orchestrator providers** — Abstractions over CLI tools (Claude Code, Copilot CLI, Codex CLI, OpenCode)
- **Services** — PTY management, git operations, file I/O, logging, plugin storage, Annex server, materialization
- **IPC handlers** — 14 handler modules responding to renderer requests via typed channels
- **Hook server** — HTTP server receiving real-time events from running agents
- **Annex server** — LAN HTTP+WebSocket server for remote monitoring and canvas control

Key directories:
- `index.ts` — App entry point, window creation, menu setup
- `ipc/` — 14 handler modules organized by domain (agent, file, git, plugin, marketplace, profile, annex, window, etc.)
- `services/` — Business logic decoupled from IPC
- `orchestrators/` — Provider implementations and registry

### Renderer Process (`src/renderer/`)

The renderer is a React 19 application with Zustand 5 for state management:

- **Features** — UI feature modules (agents, settings, terminal, projects, plugins, help, command-palette, popout, onboarding, assistant)
- **Stores** — 36 Zustand stores for agents, projects, orchestrators, UI state, themes, profiles, sounds, assistant, canvas, etc.
- **Panels** — Layout components (ExplorerRail, ProjectRail, AccessoryPanel, MainContentView)
- **Plugins** — Plugin loader, API factory, event bus, hotkey registry, and 3 built-in plugins (Hub, Terminal, Files)
- **Pop-out windows** — Independent BrowserWindow instances for agent and hub views

Key directories:
- `index.tsx` — React root
- `App.tsx` — Top-level component wiring IPC listeners and global state
- `panels/` — Layout shell
- `features/` — Domain-specific UI (agents, settings, command-palette, popout, assistant, etc.)
- `stores/` — 22 state containers
- `plugins/` — Plugin system (loader, API factory, validator, hotkey registry, builtin/)
- `themes/` — 9 built-in theme definitions (35 additional via 7 theme pack plugins)

### Preload Bridge (`src/preload/`)

The preload script uses Electron's `contextBridge` to expose a safe `window.clubhouse` API to the renderer. This is the only interface between the renderer and main process. The API has grown to include assistant, canvas, MCP binding, and group project namespaces.

```ts
window.clubhouse = {
  platform,                // 'darwin' | 'win32' | 'linux'
  pty:          { spawnShell, write, resize, kill, getBuffer, onData, onExit },
  project:      { list, add, remove, pickDirectory, update, pickImage, resetProject, ... },
  agent:        { createDurable, spawnAgent, killAgent, getModelOptions, onHookEvent, ... },
  agentSettings:{ readInstructions, saveInstructions, readMcpConfig, listSkills, ... },
  git:          { info, checkout, stage, unstage, commit, push, pull, diff, branch, stash, ... },
  file:         { readTree, read, readBinary, write, delete, rename, copy, stat, ... },
  plugin:       { discoverCommunity, storageRead, storageWrite, uninstall, ... },
  marketplace:  { fetchRegistry, installPlugin, checkUpdates, updatePlugin, ... },
  app:          { getTheme, saveTheme, getVersion, notifications, badges, updates, sounds, ... },
  log:          { write, getSettings, saveSettings, getNamespaces, getPath },
  process:      { exec },
  profile:      { getSettings, saveProfile, deleteProfile, getProfileEnvKeys },
  annex:        { getSettings, saveSettings, getStatus, regeneratePin, onStatusChanged, ... },
  window:       { createPopout, closePopout, focusMain, hubState, agentState, ... },
}
```

### Shared (`src/shared/`)

Types, constants, and utilities used by both processes:

- `types.ts` — Core data types (Agent, Project, CompletedQuickAgent, OrchestratorProfile, etc.)
- `ipc-channels.ts` — All ~145 IPC channel name constants across 12 domains
- `plugin-types.ts` — Plugin manifest and API type definitions (30 permissions, 20+ sub-APIs)
- `marketplace-types.ts` — Marketplace registry and release types
- `name-generator.ts` — Agent name and color generation
- `template-engine.ts` — `{{VAR}}` expansion for system prompts

## IPC Communication

All IPC channels are defined as constants in `src/shared/ipc-channels.ts` and organized into 21 domains with 382 individual channels:

| Domain | Channels | Purpose |
|--------|:--------:|---------|
| `PTY` | 7 | Terminal management — spawn, write, resize, kill, buffer, data/exit events |
| `PROJECT` | 12 | Project CRUD — list, add, remove, pick-dir, check-git, icons, reset |
| `AGENT` | ~63 | Agent lifecycle — create, spawn, kill, delete, skills, templates, MCP, permissions, materialization, config diff |
| `FILE` | 10 | File system — read-tree, read, write, delete, rename, copy, stat, show-in-folder |
| `GIT` | 15 | Git operations — info, checkout, stage, unstage, commit, push, pull, diff, branch, stash |
| `APP` | ~38 | App settings — theme, notifications, orchestrators, badges, updates, headless, clipboard, Clubhouse Mode, sound packs |
| `PLUGIN` | 17 | Plugin storage/files, community discovery, gitignore, startup markers, uninstall |
| `LOG` | 5 | Logging — write, settings, namespaces, path |
| `PROCESS` | 1 | Sandboxed CLI execution for plugins |
| `WINDOW` | 13 | Pop-out windows — create, close, list, focus, agent/hub state sync |
| `MARKETPLACE` | 7 | Plugin marketplace — fetch registry, install, updates, custom marketplaces |
| `PROFILE` | 4 | Orchestrator profiles — settings, save, delete, env keys |
| `ANNEX` | 5 | Annex companion — settings, status, pin regeneration, events |
| `ANNEX_CLIENT` | — | Annex satellite client management |
| `GROUP_PROJECT` | — | Group project operations and bulletin board |
| `MCP_BINDING` | — | MCP binding/wiring between agents |
| `ASSISTANT` | — | Clubhouse Assistant lifecycle and tools |
| `CANVAS_CMD` | — | Canvas command request/response bridge |
| `CMD_PALETTE` | — | Command palette operations |
| `PLUGIN_MCP` | — | Plugin MCP tool contribution |
| `AGENT_QUEUE` | — | Agent queue management |

Channels ending in events (like `pty:data`, `pty:exit`, `agent:hook-event`) use `webContents.send` for push-based communication from main to renderer. All other channels use `ipcRenderer.invoke()` for request/response.

## Main Process Services

The `src/main/services/` directory contains the core business logic:

| Service | Purpose |
|---------|---------|
| `agent-system.ts` | Central orchestration — resolves provider, spawns agents (PTY or headless), applies profiles |
| `agent-config.ts` | Durable agent persistence (`.clubhouse/agents.json`), worktree creation, 6 deletion modes |
| `pty-manager.ts` | node-pty lifecycle, 512KB circular buffer, graceful kill escalation |
| `headless-manager.ts` | Headless agent spawning with JSONL output parsing |
| `hook-server.ts` | HTTP server for agent hook events (nonce-authenticated, permission queue) |
| `config-pipeline.ts` | Snapshot/restore of config files before/after agent runs (ref-counted) |
| `materialization-service.ts` | Clubhouse Mode — materializes project defaults into agent worktrees |
| `config-diff-service.ts` | Computes and propagates config differences between agents and project defaults |
| `annex-server.ts` | LAN HTTP+WebSocket server with Bonjour discovery for iOS companion |
| `annex-permission-queue.ts` | Remote permission approval queue (120s timeout, Annex integration) |
| `annex-event-replay.ts` | Event replay buffer (10K events / 1 hour) for reconnecting clients |
| `marketplace-service.ts` | Official marketplace — download, SHA-256 verify, extract, install plugins |
| `custom-marketplace-service.ts` | Custom/private marketplace registry management |
| `plugin-update-service.ts` | 4-hour update check cycle for marketplace plugins |
| `plugin-discovery.ts` | Community plugin scanning (`~/.clubhouse/plugins/`) |
| `plugin-storage.ts` | Scoped key-value storage for plugins |
| `profile-settings.ts` | Orchestrator profile persistence and env var resolution |
| `clubhouse-mode-settings.ts` | Clubhouse Mode toggle (global + per-project overrides) |
| `sound-service.ts` | Sound pack management (user-imported + plugin-contributed) |
| `notification-service.ts` | Desktop notification dispatch with sound pack integration |
| `git-service.ts` | Git operations (status, log, diff, branch, stash, worktree) |
| `file-service.ts` | File system operations (read, write, tree, stat) |
| `project-store.ts` | Project list persistence |
| `log-service.ts` | Structured logging with namespace filtering and retention |
| `theme-service.ts` | Theme persistence |
| `transcript-parser.ts` | Extract summary/cost/tools from headless JSONL transcripts |
| `free-agent-settings.ts` | Free Agent permission mode (auto/skip-all) with per-project overrides |
| `clubhouse-mcp/` | Clubhouse MCP tools — assistant tools, canvas commands, layout engine |

## Renderer Stores

State management uses Zustand 5 with 22 separate stores:

| Store | Key State |
|-------|-----------|
| `agentStore` | Running agents, active agent, detailed status, spawn/kill/delete |
| `projectStore` | Project list, active project, git status, project icons |
| `orchestratorStore` | Enabled orchestrators, availability, capabilities |
| `profileStore` | Orchestrator profiles with env var isolation (Work/Personal) |
| `headlessStore` | Global headless toggle + per-project overrides |
| `quickAgentStore` | Completed quick agent records with summaries |
| `clubhouseModeStore` | Clubhouse Mode toggle (global + per-project) |
| `uiStore` | Active tab, settings page, navigation state |
| `panelStore` | Panel layout state (accessory panel, explorer rail visibility) |
| `themeStore` | Current theme ID and applied theme definition |
| `notificationStore` | Notification settings, visibility-aware dispatch |
| `soundStore` | Sound pack settings, per-event volumes, project overrides |
| `keyboardShortcutsStore` | System keyboard shortcut bindings and overrides |
| `commandPaletteStore` | Command palette open/close, query, mode, selection, recents |
| `badgeStore` | Badge count state for tabs and rail items |
| `badgeSettingsStore` | Badge notification preferences |
| `clipboardSettingsStore` | Clipboard compatibility settings |
| `annexStore` | Annex LAN companion device state |
| `loggingStore` | Log settings, namespace filters |
| `onboardingStore` | Onboarding flow state |
| `pluginUpdateStore` | Plugin update availability tracking |
| `updateStore` | App update state (check, download, apply) |

### Zustand Patterns

**Selectors** — Always select primitive values or stable references. Never call methods that return new arrays/objects inside a selector:

```ts
// WRONG — creates new array every render
const agents = useAgentStore(s => s.getAgentList());

// RIGHT — select raw state, compute in component
const agents = useAgentStore(s => s.agents);
const agentList = useMemo(() => Object.values(agents), [agents]);
```

**Optimistic updates** — Async actions update local state immediately, then revert on error:

```ts
setEnabled: async (enabled) => {
  const prev = get().enabled;
  set({ enabled });            // optimistic
  try {
    await window.clubhouse.app.saveSettings({ enabled });
  } catch {
    set({ enabled: prev });    // revert
  }
}
```

## Layout Structure

The renderer UI is organized into a panel-based layout:

```
┌──────────┬─────────────┬──────────────────────────┐
│ Project  │  Explorer   │                          │
│  Rail    │   Rail      │     Main Content View    │
│          │             │                          │
│ (icons)  │  Agents     │   Agent terminal, or     │
│ (app     │  Settings   │   Hub (split-pane), or   │
│  plugins)│  Help       │   Settings page, or      │
│          │  Plugins    │   Plugin content          │
│          │             │                          │
│          ├─────────────┤                          │
│          │  Accessory  │                          │
│          │   Panel     │                          │
│          │  (list/nav) │                          │
└──────────┴─────────────┴──────────────────────────┘
```

- **ProjectRail** — Left-most rail with project icons and app-level plugin entries (e.g., cross-project Hub)
- **ExplorerRail** — Tab navigation (Agents, Hub, Terminal, Files, Settings, Help, plugin tabs)
- **AccessoryPanel** — Contextual sidebar (agent list, settings nav, plugin sidebar)
- **MainContentView** — Primary content area (agent view, Hub panes, settings form, plugin main panel)

### Pop-out Windows

Agents and hubs can be viewed in separate `BrowserWindow` instances. Pop-out windows are "followers" — the main window's Zustand stores remain the single source of truth, with state synced via IPC. All mutations from pop-outs are forwarded to the main renderer for application, then broadcast back. A periodic 5-second reconciliation catches any missed events.

## Data Flow Example: Spawning a Quick Agent

1. User clicks "Add Agent" in the AccessoryPanel or presses `Cmd+Shift+N`
2. User enters mission, selects model/orchestrator, clicks "Run"
3. `agentStore.spawnQuickAgent()` generates ID, name, color
4. IPC call: `window.clubhouse.agent.spawnAgent({ agentId, mission, kind: 'quick', ... })`
5. Main process: `agent-system.spawnAgent()` resolves orchestrator provider
6. If orchestrator profile is active, profile env vars are resolved and injected
7. Provider decides PTY vs headless based on `headless-settings`
8. **PTY path**: snapshots config → writes hooks → spawns node-pty with CLI binary and args
9. **Headless path**: spawns child process with stdio pipes, parses JSONL stream
10. Hook events flow back via HTTP POST → `hook-server` → IPC → renderer (and Annex WebSocket)
11. `agentStore.handleHookEvent()` updates detailed status ("Reading file...", "Editing code...")
12. On exit: config pipeline restores original config; transcript parsed for summary, cost, files modified → `quickAgentStore.addCompleted()`
