# Development Guide

## Prerequisites

- **Node.js 22+** (required)
- **npm**
- **macOS** (primary target), **Windows**, or **Linux**

**Platform-specific prerequisites**:
- **Windows**: Windows build tools (`npm install --global windows-build-tools` or Visual Studio Build Tools)
- **Linux**: xvfb (for headless E2E testing)

## Getting Started

```bash
git clone https://github.com/Agent-Clubhouse/Clubhouse.git
cd Clubhouse
npm install
npm start
```

`npm start` launches Electron Forge's dev server with webpack hot reload on port 3456.

## Scripts

| Command | Purpose |
|---------|---------|
| `npm start` | Development mode with hot reload |
| `npm test` | Run all Vitest tests |
| `npm run test:unit` | Unit tests (main + shared projects) |
| `npm run test:components` | React component tests (renderer project, jsdom) |
| `npm run test:e2e` | Playwright end-to-end tests |
| `npm run test:watch` | Vitest in watch mode |
| `npm run typecheck` | TypeScript type checking (`tsc --noEmit`) |
| `npm run lint` | ESLint |
| `npm run package` | Package as .app (no installer) |
| `npm run make` | Build distributable installer |
| `npm run validate` | Full CI gate: typecheck → test → make → e2e |

## Project Structure

```
src/
├── main/                    # Electron main process (Node.js)
│   ├── index.ts             # App entry, window creation, menu
│   ├── ipc/                 # 14 IPC handler modules
│   │   ├── agent-handlers.ts
│   │   ├── agent-settings-handlers.ts
│   │   ├── annex-handlers.ts
│   │   ├── app-handlers.ts
│   │   ├── file-handlers.ts
│   │   ├── git-handlers.ts
│   │   ├── marketplace-handlers.ts
│   │   ├── plugin-handlers.ts
│   │   ├── process-handlers.ts
│   │   ├── profile-handlers.ts
│   │   ├── project-handlers.ts
│   │   ├── pty-handlers.ts
│   │   ├── window-handlers.ts
│   │   └── index.ts
│   ├── services/            # Core business logic (~25 service modules)
│   │   ├── agent-system.ts
│   │   ├── agent-config.ts
│   │   ├── pty-manager.ts
│   │   ├── headless-manager.ts
│   │   ├── hook-server.ts
│   │   ├── config-pipeline.ts
│   │   ├── materialization-service.ts
│   │   ├── config-diff-service.ts
│   │   ├── annex-server.ts
│   │   ├── annex-permission-queue.ts
│   │   ├── marketplace-service.ts
│   │   ├── custom-marketplace-service.ts
│   │   ├── plugin-update-service.ts
│   │   ├── plugin-discovery.ts
│   │   ├── profile-settings.ts
│   │   ├── clubhouse-mode-settings.ts
│   │   ├── sound-service.ts
│   │   ├── notification-service.ts
│   │   ├── git-service.ts
│   │   ├── file-service.ts
│   │   ├── log-service.ts
│   │   └── ...
│   ├── orchestrators/       # Provider implementations
│   │   ├── types.ts
│   │   ├── registry.ts
│   │   ├── shared.ts
│   │   ├── claude-code-provider.ts
│   │   ├── copilot-cli-provider.ts
│   │   ├── codex-cli-provider.ts
│   │   └── opencode-provider.ts
│   └── util/
│
├── renderer/                # React 19 UI (browser process)
│   ├── index.tsx
│   ├── App.tsx
│   ├── features/            # Feature modules
│   │   ├── agents/
│   │   ├── assistant/       # Clubhouse Assistant (chat UI, agent backend, MCP tools)
│   │   ├── settings/
│   │   ├── projects/
│   │   ├── terminal/
│   │   ├── plugins/
│   │   ├── command-palette/
│   │   ├── popout/
│   │   ├── onboarding/
│   │   └── help/
│   ├── stores/              # 22 Zustand stores
│   │   ├── agentStore.ts
│   │   ├── projectStore.ts
│   │   ├── orchestratorStore.ts
│   │   ├── profileStore.ts
│   │   ├── clubhouseModeStore.ts
│   │   ├── commandPaletteStore.ts
│   │   ├── keyboardShortcutsStore.ts
│   │   ├── soundStore.ts
│   │   ├── themeStore.ts
│   │   ├── notificationStore.ts
│   │   ├── annexStore.ts
│   │   ├── pluginUpdateStore.ts
│   │   ├── updateStore.ts
│   │   └── ...
│   ├── panels/              # Layout components
│   │   ├── ProjectRail.tsx
│   │   ├── ExplorerRail.tsx
│   │   ├── AccessoryPanel.tsx
│   │   └── MainContentView.tsx
│   ├── plugins/             # Plugin system
│   │   ├── plugin-api-factory.ts
│   │   ├── plugin-loader.ts
│   │   ├── plugin-store.ts
│   │   ├── manifest-validator.ts
│   │   ├── plugin-hotkeys.ts
│   │   └── builtin/
│   │       ├── hub/
│   │       ├── terminal/
│   │       └── files/
│   ├── hooks/
│   └── themes/              # 9 theme definitions
│
├── preload/
│   └── index.ts             # IPC bridge (window.clubhouse) — 15 namespaces
│
└── shared/                  # Cross-process types and utilities
    ├── types.ts
    ├── ipc-channels.ts      # ~145 channel constants
    ├── plugin-types.ts      # 30 permissions, 20+ sub-APIs
    ├── marketplace-types.ts
    ├── name-generator.ts
    └── template-engine.ts
```

## Technology Stack

| Layer | Technology | Version |
|---|---|---|
| Desktop framework | Electron | 40 |
| UI framework | React | 19 |
| State management | Zustand | 5 |
| Styling | Tailwind CSS | 4 |
| Code editor | Monaco Editor | 0.55 |
| Terminal emulation | xterm.js | 6 + node-pty 1.1 |
| Build system | Electron Forge | 7.11 + Webpack 5 |
| Language | TypeScript | 5.9 |
| Unit testing | Vitest | 4 |
| E2E testing | Playwright | 1.58 |
| Component testing | Testing Library | (React + user-event + jest-dom) |
| Markdown | marked | 17 + highlight.js 11 |
| WebSocket | ws | 8 |
| LAN discovery | bonjour-service | 1.3 |
| ZIP handling | adm-zip | 0.5 |

## Testing

### Test Framework

The project uses **Vitest** with three test projects configured in `vitest.config.ts`:

| Project | Pattern | Environment | Setup |
|---|---|---|---|
| `main` | `src/main/**/*.test.ts` | node | — |
| `renderer` | `src/renderer/**/*.test.{ts,tsx}` | jsdom | `test/setup-renderer.ts` |
| `shared` | `src/shared/**/*.test.ts` | node | — |

Shared config: `globals: true`, `mockReset: true`, `restoreMocks: true`.

Module aliases for testing without Electron: `electron` → mock, `monaco-editor` → mock, `ws` → mock.

### Test Coverage

- **8,776 tests** across **364 test files**
- **16+ Playwright E2E spec files** in `e2e/` (including Annex dual-instance tests)

### Important: `mockReset: true`

Auto-resets mock implementations between tests. Always set mocks in `beforeEach`:

```ts
// WRONG — will be reset before tests run
vi.mocked(someModule.someFunc).mockReturnValue('value');

// RIGHT
beforeEach(() => {
  vi.mocked(someModule.someFunc).mockReturnValue('value');
});
```

### Writing Tests

Tests live alongside source files with a `.test.ts` suffix:

```
src/main/services/agent-system.ts
src/main/services/agent-system.test.ts
```

### E2E Tests

Playwright config (`playwright.config.ts`): 2-minute timeout, 1 retry, serial execution (required for Electron), traces retained on failure.

Key E2E specs: app launch, onboarding, project switching, agent lifecycle, command palette, plugin system, pop-out windows, terminal, navigation, settings persistence.

## Build System

- **Electron Forge** — Packaging and distribution
- **Webpack** — Bundles main and renderer processes with TypeScript
- **Monaco Editor Webpack Plugin** — Bundles Monaco editor workers
- **node-loader** — Native Node.js modules (node-pty)
- **Tailwind CSS** — PostCSS plugin for utility classes

### Output

- `npm run package` → `out/Clubhouse-darwin-arm64/Clubhouse.app`
- `npm run make` → `out/make/` (ZIP/DMG on macOS, Squirrel on Windows, Deb/RPM on Linux)

### Code Signing

- **macOS**: `APPLE_SIGNING_IDENTITY`, `APPLE_ID`, `APPLE_ID_PASSWORD`, `APPLE_TEAM_ID`
- **Windows**: Azure Trusted Signing
- **App bundle ID**: `com.mason-allen.clubhouse`
- Native module `node-pty` is unpacked from ASAR for compatibility

## Conventions

### IPC

- All channel names are constants in `src/shared/ipc-channels.ts` (12 domains, ~145 channels)
- Handlers organized by domain in `src/main/ipc/` (14 modules)
- Preload bridge exposes them as `window.clubhouse.{namespace}.{method}()`

### State Management

- One Zustand store per domain concern (22 total)
- Select primitive values in components to avoid re-render loops
- Use optimistic updates with error rollback for async actions
- Never call methods returning new arrays/objects inside Zustand selectors

### Orchestrator Providers

- Each provider owns binary discovery, command building, hook parsing, and profile env keys
- Shared utilities in `src/main/orchestrators/shared.ts`
- File conventions declared in the `conventions` property

### Plugins

- Built-in plugins live in `src/renderer/plugins/builtin/` (hub, terminal, files)
- Each plugin has `manifest.ts` and `main.ts` at minimum
- Plugin API version is 0.5, 0.6, 0.7, 0.8, or 0.9 — unsupported versions are rejected. v0.5 and v0.6 are deprecated.
- Plugin hotkeys registered via `plugin-hotkeys.ts` registry

### Naming

- Agent names: `{adjective}-{animal}` for durable, `{adjective}-{noun}` for quick
- Agent colors cycle through 8 options: indigo, emerald, amber, rose, cyan, violet, orange, teal
- File names use kebab-case

## Data Storage

See [[Configuration and Customization#Data Storage Locations]] for the complete reference of all storage locations.
