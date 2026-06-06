# Orchestrator System

The orchestrator system is the abstraction layer that lets Clubhouse work with multiple CLI-based coding agents through a single interface. Each CLI tool (Claude Code, GitHub Copilot CLI, Codex CLI, OpenCode) is wrapped in an `OrchestratorProvider` that handles binary discovery, command building, hook parsing, and UI integration.

## The Provider Interface

Every orchestrator implements `OrchestratorProvider` (`src/main/orchestrators/types.ts`):

```ts
interface OrchestratorProvider {
  readonly id: OrchestratorId;
  readonly displayName: string;
  readonly shortName: string;
  readonly badge?: string;

  // Capabilities
  getCapabilities(): ProviderCapabilities;

  // Lifecycle
  checkAvailability(): Promise<{ available: boolean; error?: string }>;
  buildSpawnCommand(opts: SpawnOpts): Promise<{ binary: string; args: string[]; env?: Record<string, string> }>;
  getExitCommand(): string;

  // Hooks
  writeHooksConfig(cwd: string, hookUrl: string): Promise<void>;
  parseHookEvent(raw: unknown): NormalizedHookEvent | null;

  // Instructions
  readInstructions(worktreePath: string): string;
  writeInstructions(worktreePath: string, content: string): void;

  // Conventions
  readonly conventions: OrchestratorConventions;

  // UI helpers
  getModelOptions(): Promise<Array<{ id: string; label: string }>>;
  getDefaultPermissions(kind: 'durable' | 'quick'): string[];
  toolVerb(toolName: string): string | undefined;
  buildSummaryInstruction(agentId: string): string;
  readQuickSummary(agentId: string): Promise<{ summary: string | null; filesModified: string[] } | null>;

  // Profile support
  getProfileEnvKeys(): string[];

  // Headless mode (optional)
  buildHeadlessCommand?(opts: HeadlessOpts): Promise<HeadlessCommandResult | null>;
}
```

### Key Interfaces

**SpawnOpts** — Parameters for building the CLI command:
```ts
interface SpawnOpts {
  cwd: string;
  model?: string;
  mission?: string;
  systemPrompt?: string;
  allowedTools?: string[];
  resume?: boolean;
  sessionId?: string;       // Specific session to resume
  agentId?: string;
  freeAgentMode?: boolean;  // Bypass all permissions
}
```

**HeadlessOpts** — Extended parameters for non-interactive mode:
```ts
interface HeadlessOpts extends SpawnOpts {
  outputFormat?: string;
  permissionMode?: string;
  noSessionPersistence?: boolean;
  disallowedTools?: string[];
}
```

**ProviderCapabilities** — Feature flags:
```ts
interface ProviderCapabilities {
  headless: boolean;
  structuredOutput: boolean;
  hooks: boolean;
  sessionResume: boolean;
  permissions: boolean;
}
```

**OrchestratorConventions** — File system conventions for each CLI:
```ts
interface OrchestratorConventions {
  configDir: string;              // e.g. '.claude'
  localInstructionsFile: string;  // e.g. 'CLAUDE.md'
  legacyInstructionsFile: string;
  mcpConfigFile: string;          // e.g. '.mcp.json'
  skillsDir: string;              // e.g. 'skills'
  agentTemplatesDir: string;      // e.g. 'agents'
  localSettingsFile: string;      // e.g. 'settings.local.json'
}
```

**NormalizedHookEvent** — Provider-agnostic hook event:
```ts
interface NormalizedHookEvent {
  kind: 'pre_tool' | 'post_tool' | 'tool_error' | 'stop' | 'notification' | 'permission_request';
  toolName?: string;
  toolInput?: Record<string, unknown>;
  message?: string;
}
```

## Provider Registry

Providers are registered at startup in `src/main/orchestrators/registry.ts`:

```ts
const providers = new Map<OrchestratorId, OrchestratorProvider>();

export function registerBuiltinProviders(): void {
  registerProvider(new ClaudeCodeProvider());
  registerProvider(new CopilotCliProvider());
  registerProvider(new CodexCliProvider());
  registerProvider(new OpenCodeProvider());
}
```

The registry exposes `getProvider(id)`, `getAllProviders()`, and `registerProvider()`.

## Orchestrator Resolution

When spawning an agent, the orchestrator is resolved with cascading priority:

1. **Agent-level override** — If the durable agent config specifies an orchestrator
2. **Project-level setting** — From `.clubhouse/settings.json` → `orchestrator` field
3. **App default** — Falls back to `'claude-code'`

## Capabilities Comparison

| Capability | Claude Code | Codex CLI | Copilot CLI | OpenCode |
|---|:---:|:---:|:---:|:---:|
| Headless | yes | yes | yes | yes |
| Structured output | yes | — | yes | — |
| Hooks | yes | — | yes | — |
| Session resume | yes | yes | yes | yes |
| Permissions | yes | yes | yes | — |
| MCP config | yes | yes | yes | — |
| Badge | — | Beta | Beta | Beta |

## Built-in Providers

### Claude Code (`claude-code`)

The primary and most full-featured provider.

| Property | Value |
|----------|-------|
| Binary | `claude` (PATH + `~/.local/bin`, `/opt/homebrew/bin`, `~/.npm-global/bin`, `~/.volta/bin`, etc.) |
| Config dir | `.claude` |
| Instructions | `.claude/CLAUDE.md` |
| Settings | `.claude/settings.local.json` |
| MCP config | `.mcp.json` |
| Skills dir | `.claude/skills/` |
| Agent templates | `.claude/agents/` |

**Models**: default, opus, sonnet, haiku

**Availability check**: Finds the binary, then runs `claude -p '' --output-format json` with a 10s timeout to verify authentication.

**Spawn flags**:
- Resume: `--resume <sessionId>` for specific, `--continue` for most recent
- Free agent mode (auto): `--permission-mode auto`
- Free agent mode (skip-all): `--dangerously-skip-permissions`
- Model: `--model <model>`
- Allowed tools: `--allowedTools <tool>` (repeated)
- System prompt: `--append-system-prompt <prompt>`
- Mission: positional argument

**Headless mode**: `claude -p '{mission}' --output-format stream-json --verbose --dangerously-skip-permissions`

**Hook format**: Writes to `.claude/settings.local.json` with curl commands POSTing to the Clubhouse hook server. `PermissionRequest` hooks use a synchronous 120s timeout (for remote Annex approval); all others are async with 5s timeout.

**Default permissions**:
- Durable: `Bash(git:*)`, `Bash(npm:*)`, `Bash(npx:*)`
- Quick: above + `Read`, `Write`, `Edit`, `Glob`, `Grep`

**Tool verbs**:

| Tool | Verb |
|------|------|
| Bash | Running command |
| Read | Reading file |
| Edit | Editing file |
| Write | Writing file |
| Glob | Searching files |
| Grep | Searching code |
| Task | Running task |
| WebSearch | Searching web |
| WebFetch | Fetching page |
| EnterPlanMode | Planning |
| NotebookEdit | Editing notebook |

**Profile env keys**: `CLAUDE_CONFIG_DIR`

### Codex CLI (`codex-cli`)

| Property | Value |
|----------|-------|
| Binary | `codex` (PATH + `~/.nvm/current/bin`, `~/.bun/bin`, standard locations) |
| Config dir | `.codex` |
| Instructions | `AGENTS.md` (project root) |
| Config | `.codex/config.toml` |
| MCP config | `.codex/config.toml` (`[mcp_servers.*]` sections) |

**Models**: Dynamic from `codex --help`, fallback: default, gpt-5.3-codex, gpt-5.2-codex, codex-mini-latest, gpt-5

**Availability check**: Verifies binary and checks for `OPENAI_API_KEY` or `OPENAI_BASE_URL` in shell environment.

**Spawn flags**:
- Resume: `--continue` (no specific session ID)
- Free agent mode: `--full-auto`
- Model: `--model <model>`
- MCP config: `-c` config-override flags at spawn time

**Headless mode**: `codex exec <prompt> --json --full-auto`

**Hooks**: Limited — only supports agent-turn-complete (mapped to `stop`). No granular tool hooks.

**MCP config support**: Codex CLI agents now receive MCP server config on wake. Clubhouse uses lightweight TOML serialization helpers to convert MCP server definitions into Codex CLI's `[mcp_servers.*]` config.toml format (no external TOML library). The full lifecycle is: **snapshot → inject → restore** — on agent exit, the `[mcp_servers.clubhouse]` section is stripped from config.toml, preserving user config. Additionally, `buildMcpArgs()` generates `-c` config-override flags for CLI-arg-based MCP injection at spawn time.

**Default permissions**:
- Durable: `shell(git:*)`, `shell(npm:*)`, `shell(npx:*)`
- Quick: above + `shell(*)`, `apply_patch`

**Profile env keys**: `OPENAI_API_KEY`, `OPENAI_BASE_URL`

### GitHub Copilot CLI (`copilot-cli`)

| Property | Value |
|----------|-------|
| Binary | `copilot` (PATH + `/usr/local/bin`, `/opt/homebrew/bin`) |
| Config dir | `.github` |
| Instructions | `.github/copilot-instructions.md` |
| Hooks config | `.github/hooks/hooks.json` |
| MCP config | `.github/mcp.json` |

**Models**: Dynamic from `copilot --help`, fallback: default, claude-sonnet-4.5, claude-opus-4.6, claude-haiku-4.5, gpt-5, gpt-5-mini

**Spawn flags**:
- Resume: `--resume <sessionId>` or `--continue` (only in interactive mode, not with `-p`)
- Free agent mode: `--yolo`
- Autopilot (free agent mode): `--autopilot`
- Model: `--model <model>`
- Allowed tools: `--allow-tool <tool>` (repeated)

**Headless mode**: `copilot -p <prompt> --allow-all --silent`

**Hooks**: Writes to `.github/hooks/hooks.json` with preToolUse, postToolUse, errorOccurred events. Parses both snake_case and camelCase field names.

**Default permissions**:
- Durable: `shell(git:*)`, `shell(npm:*)`, `shell(npx:*)`
- Quick: above + `read`, `edit`, `search`

**Profile env keys**: `GH_HOST`, `GH_TOKEN`

### OpenCode (`opencode`)

| Property | Value |
|----------|-------|
| Binary | `opencode` (PATH + `~/.local/bin`, `~/.bun/bin`, standard locations) |
| Config dir | `.opencode` |
| Instructions | `.opencode/instructions.md` |
| Config | `opencode.json` |

**Models**: Dynamic from `opencode models` (15s timeout), fallback: default, anthropic/claude-sonnet-4-5, anthropic/claude-opus-4-6, anthropic/claude-haiku-4-5

**Spawn flags**:
- Resume: `--session <sessionId>` or `--continue`
- Model: `--model <model>`
- No free agent mode, no allowed tools, no system prompt forwarding

**Headless mode**: `opencode run <mission> --format json`

**Hooks**: No-op (uses TypeScript plugins internally).

**Default permissions**:
- Durable: `bash(git:*)`, `bash(npm:*)`, `bash(npx:*)`
- Quick: above + `read`, `edit`, `glob`, `grep`

**Profile env keys**: `OPENCODE_CONFIG_DIR`

## Binary Discovery

All providers use a shared `findBinaryInPath()` utility with three stages:

1. **Shell-native lookup** — On macOS/Linux: `$SHELL -ilc 'which <name>'` (interactive login shell). On Windows: `where <name>`.
2. **Manual PATH scan** — Iterates PATH directories. On Windows, checks `.exe`, `.cmd`, `.ps1` extensions.
3. **Provider extra paths** — Falls back to provider-specific well-known install locations.

## Orchestrator Profiles

Profiles let users maintain separate configurations (e.g., "Work" vs "Personal") for each orchestrator, with env var isolation.

```ts
interface OrchestratorProfile {
  id: string;
  name: string;  // e.g. "Work", "Personal"
  orchestrators: Record<string, {
    env: Record<string, string>;  // e.g. { CLAUDE_CONFIG_DIR: "~/.claude-work" }
  }>;
}
```

**How profiles work**:
1. Profiles are persisted to `profiles.json`
2. Each project can select an active profile via `ProjectAgentDefaults.profileId`
3. At agent spawn time, the active profile's env vars are resolved (`~` expanded to home dir) and injected into the spawn environment
4. Each provider declares which env vars it uses for config isolation via `getProfileEnvKeys()`:
   - Claude Code: `CLAUDE_CONFIG_DIR`
   - Codex CLI: `OPENAI_API_KEY`, `OPENAI_BASE_URL`
   - Copilot CLI: `GH_HOST`, `GH_TOKEN`
   - OpenCode: `OPENCODE_CONFIG_DIR`
5. The Settings UI uses these keys to display the right fields for each orchestrator

When a profile is active, `useEffectiveOrchestrators()` filters available orchestrators to only those configured in the active profile.

## Adding a New Provider

1. Create `src/main/orchestrators/{name}-provider.ts` implementing `OrchestratorProvider`
2. Register it in `registry.ts` → `registerBuiltinProviders()`
3. Add color mapping in `src/renderer/features/agents/orchestrator-colors.ts`

At minimum, implement:
- `checkAvailability()` — verify the CLI binary exists
- `buildSpawnCommand()` — generate the CLI invocation
- `getExitCommand()` — text to send for graceful exit (e.g., `/exit\r`)
- `conventions` — file paths for the CLI's config/instructions
- `getProfileEnvKeys()` — env vars for profile-based config isolation

## Auto-Detection

On first launch (fresh install), Clubhouse probes all registered CLI providers and enables only those found on PATH. This prevents users with partial CLI installations from spawning broken agents for missing CLIs.

- **One-time operation**: An `autoDetected` flag in orchestrator settings ensures detection runs only once
- **Existing users unaffected**: Existing settings files are preserved
- **Fallback**: If no CLIs are detected at all, falls back to `['claude-code']`
- **Implementation**: `autoDetectDefaults()` in `src/main/services/orchestrator-settings.ts` calls `checkAvailability()` on each provider

## Orchestrator Settings

Users can enable/disable orchestrators in Settings → Orchestrators. Settings are persisted to:

```
~/Library/Application Support/Clubhouse/orchestrator-settings.json
```

The renderer manages this via `orchestratorStore.ts`, which tracks `enabled` (array of orchestrator IDs), `allOrchestrators` (full list with capabilities), and `availability` (per-provider check results). At least one orchestrator must remain enabled.
