# Plugin System

Clubhouse has a plugin system that powers its built-in features (Hub, Files, Terminal) and supports community and marketplace extensions. The plugin model is central to Clubhouse's design philosophy — see [[Extensibility Principles]] for why opinions belong in plugins, not the core. Plugins can contribute tabs, sidebar items, commands, settings, sound packs, color themes, agent config, global dialogs, and access a rich API for interacting with agents, files, git, and the UI.

## Plugin Manifest

Every plugin is defined by a manifest, either as a `plugin.json` file (community/marketplace) or a TypeScript object (built-in):

```ts
interface PluginManifest {
  id: string;                              // Must match /^[a-z0-9-]+$/
  name: string;
  version: string;
  description?: string;
  author?: string;
  engine: { api: number };                 // Supported: 0.5, 0.6, 0.7, 0.8, 0.9
  scope: 'project' | 'app' | 'dual';
  kind?: PluginKind;                       // 'plugin' (default), 'pack', or 'workspace' (v0.9 preview)
  requiresMcp?: boolean;                   // Hide from canvas/settings when MCP unavailable
  main?: string;                           // Path to main module (default: main.js). Not required for 'pack' kind.
  permissions?: PluginPermission[];
  contributes?: PluginContributes;
  settingsPanel?: 'declarative' | 'custom';
  externalRoots?: PluginExternalRoot[];    // Requires 'files.external' permission
  allowedCommands?: string[];              // Requires 'process' permission
}
```

### Plugin Kind

Plugins have a `kind` field (API v0.7):

- **`plugin`** (default) — Standard plugin with a main JavaScript module, activate/deactivate lifecycle, and UI components.
- **`pack`** — Headless, manifest-only plugin with no JavaScript. Used for plugins that only contribute static assets like color themes. No `main` module, no build step, no tests needed.
- **`workspace`** (API v0.9 preview) — Requires app scope. Scaffolding for companion agent plugins. Not usable in v0.39 (requires `companion` permission from v0.9 which is not yet in supported versions).

### Scope

- **project** — Renders as a tab within each project. Can contribute a `tab` but NOT a `railItem`.
- **app** — Renders as a rail item visible across all projects. Can contribute a `railItem` but NOT a `tab`.
- **dual** — Can render in both contexts. Receives `PluginContextInfo` with `mode: 'project' | 'app'` to distinguish context.

### Contributions

```ts
interface PluginContributes {
  tab?: {
    label: string;
    icon?: string;                              // SVG string
    layout?: 'sidebar-content' | 'full';        // default: 'sidebar-content'
    title?: string;                             // Custom window title (API v0.8)
  };
  railItem?: {
    label: string;
    icon?: string;
    position?: 'top' | 'bottom';
    title?: string;                             // Custom rail button title (API v0.8)
  };
  canvasWidgets?: Array<{                       // API v0.8 — requires 'canvas' permission
    id: string;
    label: string;
    icon?: string;
    defaultSize?: { width: number; height: number };
    metadataKeys?: string[];
  }>;
  commands?: PluginCommandDeclaration[];
  settings?: PluginSettingDeclaration[];
  storage?: { scope: 'project' | 'project-local' | 'global' };
  help?: { topics?: PluginHelpTopic[] };        // Required for API >= 0.5
  sounds?: PluginSoundPackDeclaration;
  themes?: PluginThemeDeclaration[];            // API v0.7 — contribute color themes
  agentConfig?: PluginAgentConfigDeclaration;   // API v0.7 — auto-inject agent config on install
  globalDialog?: PluginGlobalDialogDeclaration; // API v0.7 — register a global dialog action
}
```

**Commands** (API v0.6+):
```ts
interface PluginCommandDeclaration {
  id: string;
  title: string;
  defaultBinding?: string;  // API >= 0.6 only, format "Meta+Shift+K"
  global?: boolean;         // Fires even in text inputs
}
```

**Settings**:
```ts
interface PluginSettingDeclaration {
  key: string;
  type: 'boolean' | 'string' | 'number' | 'select' | 'directory';
  label: string;
  description?: string;
  default?: unknown;
  options?: Array<{ label: string; value: string }>;  // For 'select' type
}
```

**Sound packs**:
```ts
interface PluginSoundPackDeclaration {
  name: string;
  sounds: Partial<Record<SoundEvent, string>>;  // Sound event -> file path relative to plugin dir
}
```

Note: In API v0.7, sound pack `sounds` keys must be valid `SoundEvent` values (see [[Configuration and Customization#Sound Events]]). The previous `Record<string, string>` with arbitrary keys is no longer accepted.

**Themes** (API v0.7):
```ts
interface PluginThemeDeclaration {
  id: string;
  name: string;
  type: 'dark' | 'light';
  colors: ThemeColors;       // 17 UI color tokens
  hljs: HljsColors;         // 16 syntax highlighting tokens
  terminal: TerminalColors;  // 22 terminal color tokens
  fonts?: ThemeFonts;        // Optional font family overrides (ui?, mono?)
  gradients?: ThemeGradients; // Optional CSS gradient decorations (background?, surface?, accent?)
}
```

Theme packs are the primary use case for the `pack` plugin kind — see the 7 official theme packs in the marketplace for examples.

**Agent Config** (API v0.7):
```ts
interface PluginAgentConfigDeclaration {
  skills?: Record<string, string>;
  mcpServers?: Record<string, unknown>;
  agentTemplates?: Record<string, string>;
}
```

Declares agent configuration to auto-inject when the plugin is installed.

**Global Dialog** (API v0.7):
```ts
interface PluginGlobalDialogDeclaration {
  label: string;
  icon?: string;
  keybinding?: string;
}
```

Registers a global dialog action. The plugin must export a `DialogPanel` component to render the dialog content.

## Permissions

Plugins must declare which API namespaces they need. The permission system is enforced at invocation time — unauthorized access triggers immediate plugin deactivation and permanent disable.

| Permission | Grants Access To |
|---|---|
| `files` | Read/write files within the project directory |
| `files.external` | Access files outside the project (requires `externalRoots`) |
| `files.watch` | Watch files matching a glob pattern for changes (API v0.7) |
| `git` | Git status, log, branch, diffs |
| `terminal` | Spawn and control PTY sessions |
| `agents` | Spawn, monitor, and manage AI agents |
| `agents.free-agent-mode` | Spawn agents with all permissions bypassed (elevated, dangerous) |
| `notifications` | Display notices, errors, confirmation dialogs |
| `storage` | Persistent key-value storage |
| `navigation` | Focus agents, switch tabs, toggle panels, pop out agents |
| `projects` | List and access other open projects |
| `commands` | Register and execute commands |
| `events` | Subscribe to the event bus |
| `widgets` | Use shared UI components (AgentTerminal, SleepingAgent, AgentAvatar, etc.) |
| `logging` | Write diagnostic lines to the local record (`telemetry-*.jsonl`), under `plugin:<id>` |
| `process` | Execute allowed CLI commands (requires `allowedCommands`) |
| `badges` | Display badge indicators on tabs and rail items |
| `agent-config` | Inject skills, agent templates, and instruction content |
| `agent-config.cross-project` | Inject agent config into other projects (elevated) |
| `agent-config.permissions` | Modify agent permission allow/deny rules (elevated) |
| `agent-config.mcp` | Inject MCP server configurations (elevated) |
| `sounds` | Register and manage custom notification sound packs |
| `theme` | Read current theme and subscribe to theme changes |
| `workspace` | Workspace API access (API v0.8) |
| `workspace.watch` | Watch workspace files (API v0.8) |
| `workspace.cross-plugin` | Cross-plugin workspace access (API v0.8) |
| `workspace.shared` | Shared workspace (API v0.8) |
| `workspace.cross-project` | Cross-project workspace (API v0.8) |
| `canvas` | Canvas widget contribution (API v0.8) |
| `annex` | Annex/remote feature access (API v0.8) |

**Permission hierarchy**: Sub-permissions require their base permission. `agent-config.cross-project`, `agent-config.permissions`, and `agent-config.mcp` all require `agent-config`. `agents.free-agent-mode` requires `agents`. `files.external` requires `externalRoots` entries. `files.watch` requires `files`. `process` requires `allowedCommands` entries (no path separators allowed). `canvas` and `annex` require API >= 0.8. Workspace permissions have a hierarchy similar to agent-config.

## Plugin API

The full `PluginAPI` is passed to the plugin's `activate()` function and component props. It contains 20 sub-APIs plus `context`:

```ts
interface PluginAPI {
  project: ProjectAPI;          // permission: files, scope: project/dual-project
  projects: ProjectsAPI;        // permission: projects, scope: app/dual-app
  git: GitAPI;                  // permission: git, scope: project/dual-project
  files: FilesAPI;              // permission: files, scope: project/dual-project
  storage: StorageAPI;          // permission: storage
  ui: UIAPI;                   // permission: notifications
  commands: CommandsAPI;        // permission: commands
  events: EventsAPI;            // permission: events
  settings: SettingsAPI;        // always available
  agents: AgentsAPI;            // permission: agents
  hub: HubAPI;                  // always available
  navigation: NavigationAPI;    // permission: navigation
  widgets: WidgetsAPI;          // permission: widgets
  terminal: TerminalAPI;        // permission: terminal
  logging: LoggingAPI;          // permission: logging
  process: ProcessAPI;          // permission: process
  badges: BadgesAPI;            // permission: badges
  agentConfig: AgentConfigAPI;  // permission: agent-config
  sounds: SoundsAPI;            // permission: sounds
  theme: ThemeAPI;              // permission: theme
  workspace: WorkspaceAPI;      // permission: workspace (API v0.8)
  canvas: CanvasAPI;            // permission: canvas (API v0.8)
  window: WindowAPI;            // always available (API v0.8)
  context: PluginContextInfo;   // always available
}
```

### Files API

```ts
interface FilesAPI {
  readTree(relativePath?, options?: { includeHidden?: boolean; depth?: number }): Promise<FileNode[]>;
  readFile(relativePath: string): Promise<string>;
  readBinary(relativePath: string): Promise<string>;
  writeFile(relativePath: string, content: string): Promise<void>;
  stat(relativePath: string): Promise<FileStatInfo>;
  rename(oldRelativePath: string, newRelativePath: string): Promise<void>;
  copy(srcRelativePath: string, destRelativePath: string): Promise<void>;
  mkdir(relativePath: string): Promise<void>;
  delete(relativePath: string): Promise<void>;
  showInFolder(relativePath: string): Promise<void>;
  watch(glob: string, callback: (events: FileEvent[]) => void): Disposable;  // API v0.7, requires 'files.watch'
  forRoot(rootName: string): FilesAPI;  // Requires 'files.external'
}
```

Path traversal is blocked — `..` segments and paths outside the project root are rejected.

### Agents API

```ts
interface AgentsAPI {
  list(): AgentInfo[];
  runQuick(mission: string, options?: {
    model?: string;
    systemPrompt?: string;
    projectId?: string;
    orchestrator?: string;
    freeAgentMode?: boolean;  // Requires 'agents.free-agent-mode'
  }): Promise<string>;
  kill(agentId: string): Promise<void>;
  resume(agentId: string, options?: { mission?: string }): Promise<void>;
  listCompleted(projectId?: string): CompletedQuickAgentInfo[];
  dismissCompleted(projectId: string, agentId: string): void;
  getDetailedStatus(agentId: string): PluginAgentDetailedStatus | null;
  getModelOptions(projectId?, orchestrator?): Promise<ModelOption[]>;
  listOrchestrators(): PluginOrchestratorInfo[];
  checkOrchestratorAvailability(id: string): Promise<{ available: boolean; error?: string }>;
  onStatusChange(callback: (agentId, status, prevStatus) => void): Disposable;
  onAnyChange(callback: () => void): Disposable;
}
```

Note: `AgentInfo.status` now includes `'creating'` in addition to `'running'`, `'sleeping'`, `'waking'`, and `'error'`.

### Terminal API

```ts
interface TerminalAPI {
  spawn(sessionId: string, cwd?: string): Promise<void>;
  write(sessionId: string, data: string): void;
  resize(sessionId: string, cols: number, rows: number): void;
  kill(sessionId: string): Promise<void>;
  getBuffer(sessionId: string): Promise<string>;
  onData(sessionId: string, callback: (data: string) => void): Disposable;
  onExit(sessionId: string, callback: (exitCode: number) => void): Disposable;
  ShellTerminal: React.ComponentType<{ sessionId: string; focused?: boolean }>;
}
```

Session IDs are auto-namespaced as `plugin:{pluginId}:{sessionId}` for isolation.

### Storage API

```ts
interface StorageAPI {
  project: ScopedStorage;       // .clubhouse/plugin-data/{pluginId}/ (committed)
  projectLocal: ScopedStorage;  // .clubhouse/plugin-data-local/{pluginId}/ (gitignored)
  global: ScopedStorage;        // ~/.clubhouse/plugin-data/{pluginId}/
}

interface ScopedStorage {
  read(key: string): Promise<unknown>;
  write(key: string, value: unknown): Promise<void>;
  delete(key: string): Promise<void>;
  list(): Promise<string[]>;
}
```

### Commands API

```ts
interface CommandsAPI {
  register(commandId: string, handler: (...args: unknown[]) => void | Promise<void>): Disposable;
  execute(commandId: string, ...args: unknown[]): Promise<void>;
  registerWithHotkey(
    commandId: string,
    title: string,
    handler: (...args: unknown[]) => void | Promise<void>,
    defaultBinding: string,
    options?: { global?: boolean },
  ): Disposable;
  getBinding(commandId: string): string | null;
  clearBinding(commandId: string): void;
}
```

### Agent Config API

```ts
interface AgentConfigAPI {
  // Skills
  injectSkill(name: string, content: string, opts?: AgentConfigTargetOptions): Promise<void>;
  removeSkill(name: string, opts?): Promise<void>;
  listInjectedSkills(opts?): Promise<string[]>;

  // Agent templates
  injectAgentTemplate(name: string, content: string, opts?): Promise<void>;
  removeAgentTemplate(name: string, opts?): Promise<void>;
  listInjectedAgentTemplates(opts?): Promise<string[]>;

  // Instructions
  appendInstructions(content: string, opts?): Promise<void>;
  removeInstructionAppend(opts?): Promise<void>;
  getInstructionAppend(opts?): Promise<string | null>;

  // Permissions (requires 'agent-config.permissions')
  addPermissionAllowRules(rules: string[], opts?): Promise<void>;
  addPermissionDenyRules(rules: string[], opts?): Promise<void>;
  removePermissionRules(opts?): Promise<void>;
  getPermissionRules(opts?): Promise<{ allow: string[]; deny: string[] }>;

  // MCP servers (requires 'agent-config.mcp')
  injectMcpServers(servers: Record<string, unknown>, opts?): Promise<void>;
  removeMcpServers(opts?): Promise<void>;
  getInjectedMcpServers(opts?): Promise<Record<string, unknown>>;
}
```

`AgentConfigTargetOptions` accepts an optional `projectId` — using it requires `agent-config.cross-project`, which also requires the plugin to be enabled in both projects.

### Launch Wrapper — MCP Catalog (agent-config.mcp)

Plugins can contribute entries to the **MCP catalog** — a user-facing list of MCP servers that can be attached to agents. This extends `injectMcpServers()` with per-MCP configurable parameters so users can customize each server without editing raw JSON.

**Catalog entry structure** (declared in `contributes.agentConfig.mcpServers`):

```ts
interface McpCatalogEntry {
  // Standard MCP server definition fields
  command: string;
  args?: string[];
  env?: Record<string, string>;
  // Per-MCP configurable parameters (API v0.8)
  configArgs?: McpCatalogArg[];
}

interface McpCatalogArg {
  key: string;
  type: 'string' | 'boolean';
  label: string;
  description?: string;
  default?: string | boolean;
}
```

**User experience**:
- **Agent Settings**: Each MCP with `configArgs` shows an expandable `McpConfigRow` — text inputs for `string` args, toggle chips for `boolean` args. Per-agent overrides are stored in `DurableAgentConfig.mcpConfigs`.
- **Project Settings**: Default checkboxes for enabling MCP servers project-wide.
- **Catalog diff**: Clubhouse tracks new/changed/removed MCP entries across plugin updates, surfacing a diff badge so users can review changes before applying.
- **Pre-flight validation**: Binary availability on PATH and orchestrator compatibility are checked before agent spawn.

**Plugin deactivation**: Call `removeWrapperPreset()` in `deactivate()` to cleanly remove your catalog entries when the plugin is disabled.

### Theme API

```ts
interface ThemeAPI {
  getCurrent(): ThemeInfo;
  onDidChange(callback: (theme: ThemeInfo) => void): Disposable;
  getColor(token: string): string | null;  // 'hljs.keyword', 'terminal.red', or 'accent'
}

interface ThemeInfo {
  id: string;
  name: string;
  type: 'dark' | 'light';
  colors: Record<string, string>;
  hljs: Record<string, string>;
  terminal: Record<string, string>;
}
```

### Canvas API (v0.8)

```ts
interface CanvasAPI {
  registerWidgetType(descriptor: CanvasWidgetDescriptor): Disposable;
}

interface CanvasWidgetDescriptor {
  id: string;     // Must match manifest canvasWidgets[].id
  component: any; // React component
  label?: string;
  icon?: string;
}
```

Plugins can contribute custom canvas widgets by declaring them in the manifest (`contributes.canvasWidgets`) and registering the component via the Canvas API.

### Window API (v0.8)

```ts
interface WindowAPI {
  setTitle(title: string): void;
  resetTitle(): void;
  getTitle(): string;
}
```

### Hub API

```ts
interface HubAPI {
  // Always available (no permission required)
  // Note: HubAPI.refresh() was removed in API v0.7
}
```

### Other APIs

| API | Key Methods |
|-----|-------------|
| `project` | `readFile`, `writeFile`, `deleteFile`, `fileExists`, `listDirectory`, `projectPath`, `projectId` |
| `projects` | `list()`, `getActive()` |
| `git` | `status()`, `log(limit?)`, `currentBranch()`, `diff(path, staged?)` |
| `ui` | `showNotice()`, `showError()`, `showConfirm()`, `showInput()`, `openExternalUrl()` |
| `events` | `on(event, handler)` → `Disposable` |
| `settings` | `get(key)`, `getAll()`, `set(key, value)`, `onChange(callback)` |
| `navigation` | `focusAgent(id)`, `setExplorerTab(tabId)`, `popOutAgent(id)`, `toggleSidebar()`, `toggleAccessoryPanel()` |
| `widgets` | `AgentTerminal`, `SleepingAgent`, `AgentAvatar`, `QuickAgentGhost` |
| `logging` | `debug()`, `info()`, `warn()`, `error()`, `fatal()` — all accept `(msg, meta?)` |
| `process` | `exec(command, args, options?)` → `{ stdout, stderr, exitCode }` |
| `badges` | `set({ key, type, value?, target })`, `clear(key)`, `clearAll()` |
| `sounds` | `registerPack(name?)`, `unregisterPack()`, `listPacks()` |
| `hub` | Always available (no permission required) |
| `context` | `{ mode: 'project' \| 'app', projectId?, projectPath? }` |

## Plugin Module

A plugin's main module exports an object implementing `PluginModule`:

```ts
interface PluginModule {
  activate?(ctx: PluginContext, api: PluginAPI): void | Promise<void>;
  deactivate?(): void | Promise<void>;
  MainPanel?: React.ComponentType<{ api: PluginAPI }>;
  SidebarPanel?: React.ComponentType<{ api: PluginAPI }>;
  HubPanel?: React.ComponentType<HubPanelProps>;
  SettingsPanel?: React.ComponentType<{ api: PluginAPI }>;
  DialogPanel?: React.ComponentType<{ api: PluginAPI; onClose: () => void }>;  // API v0.7
}
```

- **activate** — Called when the plugin is first loaded. Use for setup, registering commands, initializing state.
- **deactivate** — Called on shutdown. Clean up subscriptions.
- **MainPanel** — The primary content view for the plugin's tab.
- **SidebarPanel** — Optional sidebar shown alongside MainPanel (for `sidebar-content` layout).
- **HubPanel** — Optional panel for rendering inside Hub panes.
- **SettingsPanel** — Custom settings UI (alternative to declarative settings).
- **DialogPanel** — Optional global dialog modal overlay component (API v0.7). Requires a `globalDialog` contribution in the manifest.

## Plugin Lifecycle

1. **Safe mode check** — If the app crashed twice during plugin init, safe mode activates and all plugins are disabled.
2. **Built-in registration** — Built-in plugins (Hub, Terminal, Files) are registered and auto-enabled.
3. **External plugin toggle** — Users can enable/disable community plugin loading globally.
4. **Discovery** — Community plugins discovered by scanning `~/.clubhouse/plugins/` for `manifest.json` files. Marketplace-installed plugins are identified by a `.marketplace` marker file.
5. **Validation** — Manifests validated against `SUPPORTED_API_VERSIONS` (0.5, 0.6, 0.7, 0.8, 0.9). Invalid manifests marked `incompatible`. Note: v0.5 and v0.6 are deprecated and planned for removal in a future release.
6. **Registration** — Valid plugins added to the plugin store with status `registered`.
7. **Enabling** — Users enable plugins via Settings → Plugins.
8. **Activation** — When a plugin's tab or rail item is first rendered, `activate()` is called. For `pack` kind plugins, no activation occurs (manifest-only).
9. **Deactivation** — On app shutdown or plugin disable, `deactivate()` is called and all subscriptions disposed.
10. **Hot-reload** — `hotReloadPlugin()` tears down all contexts, re-reads manifest from disk, and re-activates.

### Plugin Statuses

```
registered → enabled → activated → deactivated
                                 → errored
                     → disabled
           → incompatible
```

## Marketplace

The official marketplace is hosted at `Agent-Clubhouse/Clubhouse-Workshop` on GitHub.

### Registry Format

```ts
interface MarketplacePlugin {
  id: string;
  name: string;
  description: string;
  author: string;
  official: boolean;
  repo: string;
  path: string;
  tags: string[];
  latest: string;
  releases: Record<string, MarketplaceRelease>;
}

interface MarketplaceRelease {
  api: number;        // Required API version
  asset: string;      // Download URL for zip
  sha256: string;     // Integrity check
  permissions: string[];
  size: number;
}
```

### Published Plugins

The official registry contains 15 published plugins — 8 regular plugins and 7 theme packs:

**Regular Plugins:**

| Plugin | Version | Scope | Description |
|--------|---------|-------|-------------|
| **Bug Report** | 1.1.0 | app | File bug reports and feature requests as GitHub issues |
| **Automations** | 2.0.0 | project | Cron-scheduled agent tasks with durable agent mode, upgraded to API v0.8 |
| **GitHub Issue Tracker** | 1.2.0 | project | Full issue management |
| **KanBoss** | 1.2.0 | project | Kanban boards with AI automation, O(1) card label lookup, board config fixes |
| **Azure DevOps Work Items** | 1.2.0 | project | ADO work item management |
| **Wiki** | 1.3.0 | project | Markdown wiki browser/editor |
| **Pomodoro** | 1.2.0 | project | Visual timer with session tracking |
| **Daily Admin** | 0.1.0 | project | Daily administrative task management |

**Featured plugins**: KanBoss, Automations, Bug Report.

**Theme Pack Plugins** (7 packs, 34 unique themes — 5 definitions each; Neon pack's Cyberpunk duplicates the built-in id and is skipped):

| Pack | Themes |
|------|--------|
| **Spring Themes** | Cherry Blossoms, Meadows, Wisteria, Daffodils, Moonlit Garden |
| **Summer Themes** | Sunset Beach, Ocean Breeze, Tropical, Golden Hour, Midnight Swim |
| **Fall Themes** | Maple, Harvest, Pumpkin Spice, Amber Forest, Twilight Ember |
| **Winter Themes** | Frost, Evergreen, Northern Lights, Snowfall, Polar Night |
| **Ocean Themes** | Coral Reef, Tide Pool, Pacific, Deep Sea, Abyssal |
| **Neon Themes** | Cyberpunk, Synthwave, Neon Tokyo, Electric, Vaporwave |
| **Tech Modern** | Redmond, Mountain View, Cupertino, AI Lab, Seattle |

All theme packs target API v0.7 and use the `pack` kind.

### Installation Flow

1. Download zip from the asset URL
2. Verify SHA-256 hash
3. Extract with `adm-zip`
4. Hoist if extracted into a single subdirectory
5. Verify `manifest.json` exists
6. Write `.marketplace` marker file

### Custom Marketplaces

Organizations can host private plugin registries using the same schema:

```ts
interface CustomMarketplace {
  id: string;
  name: string;
  url: string;       // Points to a registry.json
  enabled: boolean;
}
```

Custom marketplaces are managed in Settings → Plugins. Official plugins take precedence over custom marketplace plugins with the same ID. Featured.json is optionally loaded from the same directory as registry.json.

### Plugin Updates

Updates are checked every 4 hours (with 1-minute startup delay) against all registries (official + custom). Updates use the same install flow with SHA-256 verification.

## Built-in Plugins

| Plugin | Scope | Permissions | Description |
|--------|-------|-------------|-------------|
| **Hub** | dual | commands, storage, agents, projects, widgets, navigation, notifications | Split-pane workspace for managing agents. Multi-tab with per-project and cross-project modes. |
| **Terminal** | project | terminal, commands, agents | Interactive shell session per project with xterm.js |
| **Files** | project | files, git, commands, notifications | File tree browser with Monaco editor, markdown preview, and image display |

Default-enabled on fresh install: Hub, Terminal, Files.

Previous built-in plugins (Automations, Issues, Wiki) have been migrated to the marketplace as community plugins.

## Migration: API v0.6 → v0.7

1. **Remove calls to `HubAPI.refresh()`** — This method no longer exists.
2. **Update sound pack `sounds` keys** — Must be valid `SoundEvent` values (`agent-done`, `error`, `permission`, `permission-granted`, `permission-denied`, `agent-wake`, `agent-sleep`, `agent-focus`, `notification`). Arbitrary string keys are no longer accepted.
3. **Handle `'creating'` agent status** — `AgentInfo.status` now includes `'creating'` in addition to existing values.
4. **New opt-in features** — `files.watch`, `contributes.themes`, `contributes.agentConfig`, `contributes.globalDialog`, and `DialogPanel` export are all optional.

## Migration: API v0.7 → v0.8

1. **New permissions** — 7 new permissions (`workspace`, `workspace.watch`, `workspace.cross-plugin`, `workspace.shared`, `workspace.cross-project`, `canvas`, `annex`). Add to your manifest if needed.
2. **Canvas widget contribution** — Plugins can now contribute canvas widgets via `contributes.canvasWidgets` (requires `canvas` permission) and register components via `api.canvas.registerWidgetType()`.
3. **Window API** — `api.window` is always available for setting/getting window title. Use `contributes.tab.title` / `contributes.railItem.title` for declarative window titles.
4. **`requiresMcp` manifest field** — Optional boolean. Plugins declaring `requiresMcp: true` are hidden from canvas context menu and Settings → Plugins when MCP is unavailable.
5. **Workspace API** — `api.workspace` provides workspace file access (requires `workspace` permission).
6. **Session transcripts** — Available for reading agent session data.
7. **Annex permission** — `annex` permission grants access to remote/annex features.

## Security

- **Permission gating** — Every sub-API is wrapped with a `gated()` function. Unauthorized access triggers plugin deactivation.
- **Path traversal protection** — `..` traversal blocked; paths must stay within the project root.
- **External root isolation** — `forRoot()` on a FilesAPI cannot be nested.
- **Process sandboxing** — `exec()` only allows commands in `allowedCommands`; path separators blocked.
- **SHA-256 verification** — All marketplace downloads verified against registry hash.
- **Bilateral consent** — Cross-project agent config requires the plugin enabled in both projects.
- **Safe mode** — Two startup crashes trigger automatic plugin disable.

## Writing a Community Plugin

1. Create a directory in `~/.clubhouse/plugins/{your-plugin-id}/`

2. Add a `plugin.json` manifest:
```json
{
  "id": "my-plugin",
  "name": "My Plugin",
  "version": "1.0.0",
  "description": "Does something cool",
  "engine": { "api": 0.7 },
  "scope": "project",
  "permissions": ["files", "notifications"],
  "main": "main.js",
  "contributes": {
    "tab": { "label": "My Plugin", "layout": "full" },
    "help": { "topics": [{ "title": "My Plugin", "body": "How to use this plugin." }] }
  }
}
```

3. Create `main.js` exporting a `PluginModule`:
```js
exports.activate = (ctx, api) => {
  api.ui.showNotice('My plugin activated!');
};

exports.MainPanel = ({ api }) => {
  return React.createElement('div', null, 'Hello from my plugin');
};
```

4. Enable the plugin in Settings → Plugins.

### Creating a Theme Pack

Theme packs use the `pack` kind — no JavaScript required:

```json
{
  "id": "my-themes",
  "name": "My Theme Pack",
  "version": "1.0.0",
  "kind": "pack",
  "engine": { "api": 0.7 },
  "scope": "app",
  "contributes": {
    "themes": [
      {
        "id": "my-dark-theme",
        "name": "My Dark Theme",
        "type": "dark",
        "colors": { "base": "#1e1e2e", "text": "#cdd6f4", "accent": "#89b4fa", ... },
        "hljs": { "keyword": "#cba6f7", "string": "#a6e3a1", ... },
        "terminal": { "black": "#45475a", "red": "#f38ba8", ... }
      }
    ]
  }
}
```

### Guidelines

- Declare only the permissions you need
- Use `storage.projectLocal` for data that shouldn't be committed to git
- Clean up subscriptions in `deactivate()` or via the `ctx.subscriptions` array
- Use the `widgets` API for consistent agent display rather than building custom views
- `contributes.help` is required for API >= 0.5
- Use `registerWithHotkey()` for keyboard-accessible commands (API >= 0.6)
- Handle errors gracefully — plugin crashes are caught by error boundaries but degrade the experience
