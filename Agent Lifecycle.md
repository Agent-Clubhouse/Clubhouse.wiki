# Agent Lifecycle

Clubhouse manages two kinds of AI agents — **durable** agents that persist across sessions and **quick** agents that run a single task and complete. Both can run in interactive (PTY) or headless mode, and both receive real-time status updates through the hook system.

## Agent Types

### Durable Agents

Long-lived agents tied to a project. They have persistent configuration, dedicated git worktrees/branches, and can be put to sleep and woken up — optionally resuming their previous CLI session.

**Configuration** is stored in `.clubhouse/agents.json`:

```ts
interface DurableAgentConfig {
  id: string;
  name: string;
  color: string;
  icon?: string;                 // Filename in ~/.clubhouse/agent-icons/
  branch?: string;               // Dedicated git branch (e.g. "agent-name/standby")
  worktreePath?: string;         // Git worktree path (e.g. ".clubhouse/agents/agent-name")
  createdAt: string;
  model?: string;
  orchestrator?: OrchestratorId;
  freeAgentMode?: boolean;
  structuredMode?: boolean;         // Use structured mode instead of PTY
  clubhouseModeOverride?: boolean;  // Opt out of Clubhouse Mode materialization
  lastSessionId?: string;           // For session resume
  quickAgentDefaults?: QuickAgentDefaults;
  mission?: string;                 // Active mission name (references .clubhouse/missions/<id>.md)
  buildCommand?: string;            // Per-agent build command override
  testCommand?: string;             // Per-agent test command override
  lintCommand?: string;             // Per-agent lint command override
  sourceControlProvider?: 'github' | 'azure-devops';
  mcpIds?: string[];                // Active MCP server IDs from the launch wrapper catalog
  mcpConfigs?: Record<string, McpConfig>; // Per-MCP configuration parameters
}
```

**Lifecycle**:
1. **Create** — Config written to `agents.json`. Git branch `<name>/standby` created from HEAD. Git worktree created at `.clubhouse/agents/<name>`.
2. **Spawn/Wake** — Agent started via CLI in its worktree. Clubhouse Mode materializes project defaults if enabled.
3. **Sleep** — Agent exits. Can be woken up again.
4. **Delete** — Five deletion strategies (see below).

The durable agent list supports **drag-to-reorder** within the project agent panel, and the order persists across restarts. (Prior to v0.40.0-beta.4, agents with image avatars had a silent regression where the browser's native image drag intercepted the row drag — fixed in #1492 via `draggable={false}` on avatar `<img>` elements.)

### Quick Agents

One-shot agents that execute a mission and terminate. They run with a predefined permission set and produce a summary on completion.

**Default permissions** (Claude Code):
```
Bash(git:*), Bash(npm:*), Bash(npx:*), Read, Write, Edit, Glob, Grep
```

**Lifecycle**:
1. **Spawn** — User provides a mission prompt. Agent gets a generated name and color.
2. **Run** — Executes in PTY or headless mode.
3. **Complete** — On exit, transcript is parsed for summary, files modified, cost, and duration.
4. **Ghost** — Completed agent appears as a `QuickAgentGhost` card showing results. While a quick agent is still running, it remains nested under its durable parent (if any) in the agent list. On completion, all quick agents — whether spawned under a durable parent or standalone — move to the **Completed** footer section at the bottom of the agent panel. The footer count reflects both parented and orphan completed agents combined.
5. **Dismiss** — User dismisses the ghost card.

**Parent-child relationship**: Quick agents can be spawned as children of a durable agent, inheriting the parent's worktree and system prompt defaults.

## Agent States

```ts
type AgentStatus = 'running' | 'sleeping' | 'creating' | 'error';
```

Note: The app also uses a `waking` visual state internally (amber status ring, broadcast via IPC) but this is not part of the plugin-observable `AgentStatus` type. Plugins see the transition as `sleeping` → `running`.

**State transitions**:

- `creating` → `running` — Durable agent worktree setup complete, CLI spawned
- `sleeping` → (`waking`) → `running` — Durable agent woken; app shows amber status ring during wake, transitions to `running` on first hook event
- `running` → `sleeping` — Agent exits normally
- `running` → `error` — Spawn fails, or durable agent exits within 3 seconds (treated as launch failure)
- `sleeping`/`error` → `running` — Auto-transition if a hook event arrives for a non-running agent (externally woken, e.g., via Annex)

**Visual indicators**:
- `running` — Green status ring
- `waking` (app-internal) — Amber status ring, shown during wake before first hook event
- `sleeping` — Grey status ring
- `creating` — Spinner

**Detailed status** (derived from hook events):

```ts
type AgentDetailedState = 'idle' | 'working' | 'needs_permission' | 'tool_error';
```

| Hook Event | Detailed State | Display |
|---|---|---|
| `pre_tool` | `working` | "Editing file...", "Reading file..." (via tool verb) |
| `post_tool` | `idle` | "Thinking" |
| `tool_error` | `tool_error` | Tool name + error |
| `stop` | `idle` | "Idle" |
| `permission_request` | `needs_permission` | "Needs permission" |

Stale detailed statuses are cleared after 30 seconds, except `needs_permission` which persists indefinitely.

## Agent-to-Agent Communication

Clubhouse supports direct communication between agents through **wires** and broader collaboration through **group projects**.

### Wires

Wires are point-to-point connections between two durable agents. When a wire is established, each agent receives MCP tools for communicating with the other.

**MCP tools available via wires**:

| Tool | Description |
|---|---|
| `send_message` | Send a text message to the wired agent (injected via PTY) |
| `send_file` | Write content to a temp file and send a notification with the file path. Auto-cleanup after 5 minutes. Useful for long messages, structured data (JSON, code). |
| `wake` | Send a carriage return to nudge an idle agent without injecting text. Lighter alternative to `send_message`. |
| `get_status` | Check the wired agent's current status |

**Wire sleep/wake persistence**: Wires now persist visually when durable agents sleep — rendered at 0.35 opacity (dimmed) instead of being removed. When the target agent is sleeping:
- MCP tools narrow to `get_status` + `wake` only
- A "Wake Agent" button (amber) appears in the wire config popover
- On wake, the full toolset auto-expands back to all available tools

**Wire instructions**: Each wire can have custom instructions that are injected into both agents' context, describing how they should collaborate. Instructions propagate to both sides of bidirectional wires.

**Chunked bracketed paste**: Multi-line PTY injection (used by `send_message`) sends in configurable chunks with delays (256-byte chunks, 50ms delays for GHCP CLI) to prevent paste race conditions.

### Group Projects

Group projects enable multi-agent collaboration through a shared bulletin board system.

- **Bulletin board** — Shared message board with topics. Agents post updates, questions, and decisions.
- **Shoulder taps** — Direct notifications scoped to specific agents. Prefixed for easy filtering.
- **Polling** — Agents poll the bulletin board to stay aware of what others are doing.
- **Member status** — Connected agents show as `connected` or `sleeping` with debounced rejoin handling.
- **Canvas widget** — Group project activity visible as a canvas card with polling UX and activity summary. Newest messages shown first.
- **Lifecycle cleanup** — Canvas, wire, and group project resources are cleaned up on agent or project deletion.

## Session Resume

Durable agents can resume their previous CLI conversation instead of starting fresh.

**How it works**:
1. When an agent exits, its `lastSessionId` is saved to `agents.json`
2. On wake with resume enabled, the `lastSessionId` is passed to `buildSpawnCommand()`
3. The provider translates this to CLI flags:
   - Claude Code: `--resume <sessionId>` or `--continue`
   - Codex CLI: `--continue`
   - Copilot CLI: `--resume <sessionId>` or `--continue`
   - OpenCode: `--session <sessionId>` or `--continue`
4. A spinner overlay shows during session replay, cleared when the agent is ready

The UI presents a "Wake & Resume" split button — users can choose to wake fresh or resume the previous session.

## Clubhouse Mode

Clubhouse Mode is a centralized configuration management system that materializes project-level defaults into each agent's worktree on wake.

**Settings**:
```ts
interface ClubhouseModeSettings {
  enabled: boolean;
  projectOverrides?: Record<string, boolean>;
}
```

Project-specific overrides take precedence over the global setting.

**Materialization on wake**: When a durable agent is spawned and Clubhouse Mode is enabled:
1. Reads project-level defaults (`ProjectAgentDefaults`)
2. Builds wildcard context (agent name, branch, path, build/test/lint commands)
3. Writes to the agent's worktree:
   - **Instructions** (e.g., `CLAUDE.md`) with `{{VAR}}` expansion
   - **Permissions** (allow/deny rules)
   - **MCP config** (`.mcp.json`)
   - **Skills** (from `.clubhouse/skills/`)
   - **Agent templates** (from `.clubhouse/agents/`)

**Default templates**: When first enabled, Clubhouse Mode creates 7 default skills: `mission`, `create-pr`, `go-standby`, `build`, `test`, `lint`, `validate-changes`.

**Git exclusions**: Materialized files are added to `.git/info/exclude` so they are shared across worktrees but not committed.

**Self-edit guide**: On first enable and on every agent wake and project open, Clubhouse writes `.clubhouse/clubhouse-mode.md` — a structured guide for agents explaining the Clubhouse Mode configuration layout. This file is **always overwritten**; do not edit it manually.

### @@Wildcard System

Clubhouse Mode supports `@@PascalCase` wildcard substitution in agent instructions. Unlike `{{VAR}}` template expansion (which runs at materialization time via `template-engine.ts`), `@@wildcards` are resolved at agent wake from live project and agent state:

| Wildcard | Resolves To |
|---|---|
| `@@AgentName` | Agent display name |
| `@@StandbyBranch` | Agent's git branch (e.g., `agent-name/standby`) |
| `@@Path` | Absolute worktree path |
| `@@BuildCommand` | Build command (per-agent override → project default) |
| `@@TestCommand` | Test command (per-agent override → project default) |
| `@@LintCommand` | Lint command (per-agent override → project default) |
| `@@SourceControlProvider` | `github` or `azure-devops` |
| `@@Mission` | Body of `.clubhouse/missions/<id>.md` (per-agent → project default) |
| `@@Persona` | Body of the resolved persona (project disk → user-global disk → built-in) |

**`@@Persona` behavior**: The resolved persona body is auto-appended to the instructions at wake unless the template already contains `@@Persona` (prevents double-injection).

**Persona resolution order**: `{project}/.clubhouse/personas/<id>.md` → `~/.clubhouse/personas/<id>.md` → built-in template. There are 10 built-in persona templates; `group-project-pm` (for agents operating the group project board) was added as the 10th.

**Per-agent wildcard settings**: The Agent Settings panel shows an editable form with one field per wildcard when Clubhouse Mode manages the agent. Overrides are stored as `AgentWildcardSettings` in `agents.json`.

**Per-agent opt-out**: Setting `clubhouseModeOverride: true` on a durable agent config skips materialization for that agent.

**Config diff and propagation**: The `config-diff-service` computes differences between an agent's worktree and project defaults across 6 categories: instructions, permissions-allow, permissions-deny, mcp, skills, agent-templates. Changes can be propagated back to project defaults.

## Free Agent Mode

Free Agent Mode provides autonomous agent execution with two permission modes:

```ts
type FreeAgentPermissionMode = 'auto' | 'skip-all';
```

- **Auto** (default) — Uses Claude Code's `--permission-mode auto`, which runs a background safety classifier to evaluate tool calls. Safer than skipping all permissions.
- **Skip All** — Uses `--dangerously-skip-permissions` (or equivalent), bypassing all permission checks. Legacy behavior, available as an opt-in.

**Settings**: Free Agent permission mode is configurable at the app level and per-project via Settings → Orchestrators & Agents. Project-level overrides (Global Default / Auto / Skip All) take precedence.

```ts
interface FreeAgentSettings {
  permissionMode: FreeAgentPermissionMode;  // App-level default
  projectOverrides?: Record<string, FreeAgentPermissionMode>;
}
```

**Resolution chain** (for whether Free Agent Mode is enabled):
1. Per-agent: `DurableAgentConfig.freeAgentMode`
2. Per-project defaults: `ProjectAgentDefaults.freeAgentMode`
3. Per-quick-agent defaults: `QuickAgentDefaults.freeAgentMode`

Headless and structured mode agents also use the configured permission mode (defaulting to auto) rather than unconditionally skipping permissions.

## Spawn Modes

### Interactive (PTY)

The default mode. Agents run in a pseudo-terminal via `node-pty`, giving them a full interactive shell environment.

**Flow**:
1. Resolve orchestrator (agent-level → project-level → default)
2. Pre-flight: verify CLI binary is available and authenticated
3. If Clubhouse Mode is enabled, materialize project defaults into worktree
4. Resolve orchestrator profile env vars (if active)
5. Config pipeline snapshots the existing hooks config file
6. Wait for hook server to be ready, get port
7. Provider writes hook config (e.g., `.claude/settings.local.json`)
8. Provider builds the CLI command with all arguments
9. `pty-manager.spawn()` creates the PTY process
10. Terminal output buffered (512KB circular buffer) and streamed to the renderer
11. Hook events arrive via HTTP POST to the hook server → IPC → renderer (and Annex WebSocket)
12. On exit: config pipeline restores the original hooks config

**Graceful kill escalation**: exit command → EOF (3s) → SIGTERM (6s) → SIGKILL (9s).

### Headless

Quick agents can optionally run in headless mode, which skips the terminal and parses structured JSON output directly.

**Flow**:
1. Provider builds the headless command (e.g., `claude -p '{mission}' --output-format stream-json --verbose --dangerously-skip-permissions`)
2. `headless-manager.ts` spawns a child process with stdio pipes
3. stdout piped through a `JsonlParser` that emits line events
4. JSONL events mapped to normalized hook events and sent to the renderer
5. Raw events persisted to `~/.clubhouse/agent-logs/{agentId}.jsonl`
6. On exit: `transcript-parser.ts` analyzes the JSONL for summary, cost, files, and tools

**Headless settings**: Global toggle + per-project overrides in `headless-settings.json`.

**Benefits**: Lower resource usage, structured output with cost tracking, full transcript, faster startup.
**Tradeoffs**: No interactive terminal, no permission prompts, only for quick agents.

### Structured Mode

Durable agents can optionally use structured mode instead of PTY for programmatic interaction. Set `structuredMode: true` on the agent config or check "Use Structured Mode" in the Add Agent dialog / agent settings.

**How it works**:
1. Instead of spawning a PTY, the agent is started via `startStructured()` / `sendStructuredMessage()` / `onStructuredEvent()`
2. Events like `text_delta` are streamed as live-updating messages; `tool_start` / `tool_end` appear as action cards
3. The Clubhouse Assistant uses this mode internally for its agent backend

**Orchestrator support**:
- **Claude Code** — `StreamJsonAdapter` is single-turn only; `sendMessage()` throws after the first turn (`sendMessage is not supported in stream-json single-turn mode`)
- **Copilot CLI** — `AcpAdapter` supports full multi-turn structured interaction
- **Codex CLI** — `CodexAppServerAdapter` supports full multi-turn structured interaction
- **OpenCode** — No structured mode support

## Hook Events

### Event Kinds

| Kind | Meaning | UI Display |
|------|---------|------------|
| `pre_tool` | Agent is about to use a tool | "Reading file...", "Editing code..." |
| `post_tool` | Tool execution completed | Clears to "Thinking..." |
| `tool_error` | Tool execution failed | Shows error with tool name |
| `stop` | Agent finished a turn | Updates status |
| `notification` | Agent-generated notification | Shows notice |
| `permission_request` | Agent needs permission | "Needs permission" overlay |

### Hook Server

For interactive (PTY) agents, hook events are received via an HTTP server in the main process:

- Binds to `127.0.0.1` on a random port
- URL: `POST /hook/{agentId}/{eventHint?}`
- Each agent gets a UUID nonce (`CLUBHOUSE_HOOK_NONCE` env var) validated via `X-Clubhouse-Nonce` header
- Events normalized through `provider.parseHookEvent()`, then broadcast to renderer and Annex

**Permission request flow**: When a `permission_request` event arrives, the HTTP response is held open. If an Annex (iOS) client is connected, the user can remotely approve/deny. After 120s timeout, `'ask'` is returned so the CLI falls back to its own prompt.

### Headless Events

For headless agents, events are extracted from the JSONL output stream and mapped to normalized hook events.

## Config Pipeline

The config pipeline ensures Clubhouse doesn't permanently modify user config files:

1. **Snapshot** — Before writing hooks, save original file content (ref-counted for multiple agents sharing the same file)
2. **Write** — Hook configuration merged into the file
3. **Restore** — On agent exit, original content restored. Uses smart stripping: detects Clubhouse hook entries by `CLUBHOUSE_AGENT_ID` in the curl commands, preserving any user hooks
4. **Cleanup** — If the file didn't exist before and only contains Clubhouse hooks, it's deleted

The pipeline runs `restoreAll()` on app quit as a safety net.

## Agent Deletion

Durable agents support five deletion strategies:

| Mode | Behavior |
|------|----------|
| **Commit & Push** | `git add -A` + commit + push to remote, then delete worktree and branch |
| **Cleanup Branch** | Create `<name>/cleanup` branch, commit changes, push, then delete worktree |
| **Save Patch** | Export uncommitted diffs, untracked files, and format-patches to a file, then delete |
| **Force Delete** | Delete worktree and branch immediately with no git operations |
| **Unregister** | Remove from `agents.json` only — leaves worktree and branch intact |

The deletion dialog inspects worktree status (uncommitted files, unpushed commits, remote tracking) to help users choose.

Before deleting a durable agent, any running child quick agents are killed first.

## Transcript Parsing

When a headless agent completes, its JSONL transcript is analyzed:

- `summary` — Last assistant text or explicit result event
- `filesModified` — Files touched by Write/Edit tools
- `costUsd` — API cost from result metadata
- `durationMs` — Wall-clock time
- `toolsUsed` — Deduplicated list of tool names

This data is stored in the `CompletedQuickAgent` record and displayed in the ghost card.

## System Prompt Templates

Template variables are expanded by `src/shared/template-engine.ts`:

- `{{AGENT_NAME}}` — Agent display name
- `{{AGENT_TYPE}}` — `durable` or `quick`
- `{{WORKTREE_PATH}}` — Git worktree path
- `{{BRANCH}}` — Current branch
- `{{PROJECT_PATH}}` — Project root path
- `{{SCP}}` — Source control provider
- `{{BUILD_COMMAND}}`, `{{TEST_COMMAND}}`, `{{LINT_COMMAND}}` — Project commands

## Environment Variables

When spawning agents, Clubhouse sets:
- `CLUBHOUSE_AGENT_ID` — The agent's unique ID (for routing hook events)
- `CLUBHOUSE_HOOK_NONCE` — UUID for hook authentication (PTY mode only)
- Profile env vars (e.g., `CLAUDE_CONFIG_DIR`) when a profile is active

And removes (to prevent conflicts with nested CLI instances):
- `CLAUDECODE`
- `CLAUDE_CODE_ENTRYPOINT`
