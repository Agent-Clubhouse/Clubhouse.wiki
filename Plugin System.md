# Plugin System

Clubhouse has a plugin system that powers its built-in features (Hub, Files, Terminal) and supports community and marketplace extensions. The plugin model is central to Clubhouse's design philosophy — see [[Extensibility Principles]] for why opinions belong in plugins, not the core. Plugins can contribute tabs, sidebar items, commands, settings, sound packs, and access a rich API for interacting with agents, files, git, and the UI.

## Plugin Manifest

Every plugin is defined by a manifest, either as a `plugin.json` file (community/marketplace) or a TypeScript object (built-in):

```ts
interface PluginManifest {
  id: string;                              // Must match /^[a-z0-9-]+$/
  name: string;
  version: string;
  description?: string;
  author?: string;
  engine: { api: number };                 // Supported: 0.5, 0.6
  scope: 'project' | 'app' | 'dual';
  main?: string;                           // Path to main module (default: main.js)
  permissions?: PluginPermission[];
  contributes?: PluginContributes;
  settingsPanel?: 'declarative' | 'custom';
  externalRoots?: PluginExternalRoot[];    // Requires 'files.external' permission
  allowedCommands?: string[];              // Requires 'process' permission
}
```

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
  };
  railItem?: {
    label: string;
    icon?: string;
    position?: 'top' | 'bottom';
  };
  commands?: PluginCommandDeclaration[];
  settings?: PluginSettingDeclaration[];
  storage?: { scope: 'project' | 'project-local' | 'global' };
  help?: { topics?: PluginHelpTopic[] };        // Required for API >= 0.5
  sounds?: PluginSoundPackDeclaration;
}
```

**Commands** (API v0.6):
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
  sounds: Record<string, string>;  // Event name -> file path relative to plugin dir
}
```

## Permissions

Plugins must declare which API namespaces they need. The permission system is enforced at invocation time — unauthorized access triggers immediate plugin deactivation and permanent disable.

| Permission | Grants Access To |
|---|---|
| `files` | Read/write files within the project directory |
| `files.external` | Access files outside the project (requires `externalRoots`) |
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
| `logging` | Write to the application log |
| `process` | Execute allowed CLI commands (requires `allowedCommands`) |
| `badges` | Display badge indicators on tabs and rail items |
| `agent-config` | Inject skills, agent templates, and instruction content |
| `agent-config.cross-project` | Inject agent config into other projects (elevated) |
| `agent-config.permissions` | Modify agent permission allow/deny rules (elevated) |
| `agent-config.mcp` | Inject MCP server configurations (elevated) |
| `sounds` | Register and manage custom notification sound packs |
| `theme` | Read current theme and subscribe to theme changes |

**Permission hierarchy**: Sub-permissions require their base permission. `agent-config.cross-project`, `agent-config.permissions`, and `agent-config.mcp` all require `agent-config`. `agents.free-agent-mode` requires `agents`. `files.external` requires `externalRoots` entries. `process` requires `allowedCommands` entries (no path separators allowed).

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
}
```

- **activate** — Called when the plugin is first loaded. Use for setup, registering commands, initializing state.
- **deactivate** — Called on shutdown. Clean up subscriptions.
- **MainPanel** — The primary content view for the plugin's tab.
- **SidebarPanel** — Optional sidebar shown alongside MainPanel (for `sidebar-content` layout).
- **HubPanel** — Optional panel for rendering inside Hub panes.
- **SettingsPanel** — Custom settings UI (alternative to declarative settings).

## Plugin Lifecycle

1. **Safe mode check** — If the app crashed twice during plugin init, safe mode activates and all plugins are disabled.
2. **Built-in registration** — Built-in plugins (Hub, Terminal, Files) are registered and auto-enabled.
3. **External plugin toggle** — Users can enable/disable community plugin loading globally.
4. **Discovery** — Community plugins discovered by scanning `~/.clubhouse/plugins/` for `manifest.json` files. Marketplace-installed plugins are identified by a `.marketplace` marker file.
5. **Validation** — Manifests validated against `SUPPORTED_API_VERSIONS` (0.5, 0.6). Invalid manifests marked `incompatible`.
6. **Registration** — Valid plugins added to the plugin store with status `registered`.
7. **Enabling** — Users enable plugins via Settings → Plugins.
8. **Activation** — When a plugin's tab or rail item is first rendered, `activate()` is called.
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
  "engine": { "api": 0.6 },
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

### Guidelines

- Declare only the permissions you need
- Use `storage.projectLocal` for data that shouldn't be committed to git
- Clean up subscriptions in `deactivate()` or via the `ctx.subscriptions` array
- Use the `widgets` API for consistent agent display rather than building custom views
- `contributes.help` is required for API >= 0.5
- Use `registerWithHotkey()` for keyboard-accessible commands (API >= 0.6)
- Handle errors gracefully — plugin crashes are caught by error boundaries but degrade the experience
