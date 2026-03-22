# Annex Companion

The Annex is a LAN-accessible HTTP+WebSocket server that allows companion devices and remote desktops to monitor and control agents remotely. It enables use cases like approving agent permission requests from your phone, monitoring agent activity from another machine, and full interactive canvas control across the network.

## Overview

- **Server**: Node.js HTTP server + WebSocket server on `0.0.0.0` (random port)
- **Discovery**: Bonjour/mDNS published as `clubhouse-annex` for LAN auto-discovery
- **Authentication**: PIN-based pairing with bearer token
- **Default state**: Disabled (opt-in via Settings → Annex)
- **Capabilities**: Agent monitoring, permission approval, canvas remote control, terminal I/O, file viewing, git operations

## Authentication

1. Server generates a random 6-digit PIN on start
2. Client sends `POST /pair` with `{ "pin": "123456" }`
3. Server returns a bearer token (UUID)
4. All subsequent requests require `Authorization: Bearer <token>` header
5. WebSocket connections require `?token=<token>` query parameter
6. `regeneratePin()` invalidates all tokens and disconnects all WebSocket clients

## Scoped Permissions

Annex permissions are scoped to three areas for tighter security:

- **Terminal** — PTY I/O, shell spawning on satellite
- **Files** — File tree browsing and file reading (read-only for remote)
- **Canvas** — Canvas view mutations, widget rendering

## REST API

All endpoints require authentication. Base path: `http://<host>:<port>`.

### Status

```
GET /api/v1/status
→ { deviceName, agentCount, orchestratorCount }
```

### Projects

```
GET /api/v1/projects
→ [{ id, name, path, color, icon }]
```

### Agents

```
GET /api/v1/projects/:projectId/agents
→ [{ id, name, kind, status, color, detailedStatus, ... }]
```

```
GET /api/v1/agents/:agentId/buffer
→ { buffer: "terminal output text" }
```

### Agent Actions

```
POST /api/v1/projects/:projectId/agents/quick
Body: { mission, model?, orchestrator? }
→ { agentId }
```

```
POST /api/v1/agents/:agentId/agents/quick
Body: { mission, model? }
→ { agentId }
```

```
POST /api/v1/agents/:agentId/wake
Body: { message? }
→ 200
```

### Permission Responses

```
POST /api/v1/agents/:agentId/permission-response
Body: { decision: "allow" | "deny" }
→ 200
```

This resolves a pending permission request. The CLI tool's hook (which is holding its HTTP response open) receives the decision and proceeds.

### Icons

```
GET /api/v1/icons/agent/:agentId   → image/png
GET /api/v1/icons/project/:projectId → image/png
```

## WebSocket Events

Connect to `ws://<host>:<port>/ws?token=<bearerToken>`.

### Initial Snapshot

On connect, the server sends a `snapshot` message containing the full current state:

```json
{
  "type": "snapshot",
  "projects": [...],
  "agents": [...],
  "quickAgents": [...],
  "theme": { "colors": {...}, "terminal": {...} },
  "orchestrators": [...],
  "pendingPermissions": [...],
  "lastSeq": 42
}
```

### Real-time Events

After the snapshot, events are streamed as they occur:

| Event Type | Payload | Trigger |
|---|---|---|
| `pty:data` | `{ agentId, data }` | Terminal output |
| `hook:event` | `{ agentId, event: NormalizedHookEvent }` | Agent tool use, errors, stops |
| `pty:exit` | `{ agentId, exitCode }` | Agent process exited |
| `agent:spawned` | `{ agent }` | New agent created |
| `agent:woken` | `{ agentId }` | Sleeping agent woken |
| `agent:completed` | `{ agent: CompletedQuickAgent }` | Quick agent finished |
| `permission:request` | `{ agentId, toolName, requestId }` | Agent needs permission |
| `permission:response` | `{ agentId, decision }` | Permission resolved |
| `theme:changed` | `{ colors, terminal }` | Theme updated |
| `canvas:mutation` | `{ projectId, mutation }` | Canvas view changed (V2) |

### Event Replay

If a client disconnects and reconnects, it can catch up on missed events:

```json
{ "type": "replay", "since": 42 }
```

The server replays all events with sequence numbers after `since`. The replay buffer holds up to 10,000 events or 1 hour of history. If the client's sequence is too old, a `replay:gap` message is sent instead.

## Canvas Remote Control (V2)

The Annex V2 protocol enables full interactive canvas control from a controller to a satellite Clubhouse instance.

### How It Works

Canvas mutations flow from the controller to the satellite via the `canvas:mutation` WebSocket message type. The controller can add, remove, move, and resize views, manage tabs, and render widgets on the satellite's canvas.

### Widget Support Matrix

All canvas widgets have been updated for remote context. Some work natively over Annex; others show placeholder UIs:

| Widget | Remote Support | Notes |
|---|---|---|
| **Terminal** | Full | Routes PTY I/O through annex; spawns shells on satellite |
| **File Viewer** | Read-only | Uses annex file tree/read proxy; read-only for remote files |
| **Git** | Full | Works natively via existing `remote-git.ts` |
| **Browser** | Unavailable | Shows "unavailable over Annex" placeholder (webviews can't be streamed) |
| **Group Project** | Unavailable | Shows "unavailable over Annex" placeholder (bulletin board not yet proxied) |

### Remote Context Detection

Widgets use the `useRemoteProject` hook to detect when they are running in a remote (Annex) context and adapt their behavior accordingly. The `AnnexUnsupportedPlaceholder` component provides a consistent "unavailable over Annex" UI for unsupported widgets.

### Disconnected Overlay

Remote projects display a disconnected overlay when the satellite goes offline, giving clear visual feedback that the connection has been lost.

### Other V2 Improvements

- **Image paste** — Reliable image paste over annex connections, with a remote drop banner
- **Canvas sync** — `projectId` passed through canvas mutations for remote sync
- **Reorder sync** — Annex reorder operations sync correctly with wake handler hardening

## Permission Approval Flow

One of the Annex's key features is remote permission approval:

1. Agent CLI requests permission to use a tool (e.g., `Bash(rm -rf)`)
2. Claude Code's hook fires a synchronous HTTP POST to Clubhouse's hook server
3. Hook server creates a permission entry via `annex-permission-queue`
4. **The HTTP response is held open** (the hook script blocks the CLI)
5. Permission request broadcast to all connected Annex WebSocket clients
6. iOS user taps Allow or Deny
7. `POST /api/v1/agents/:id/permission-response` resolves the pending promise
8. Hook server returns `{ hookSpecificOutput: { permissionDecision: 'allow' | 'deny' } }` to the CLI
9. CLI proceeds or aborts based on the decision

**Timeout**: If no response within 120 seconds, `'ask'` is returned so the CLI falls back to its own interactive prompt.

## Settings

Annex settings are managed in Settings → Annex (previously "Annex Server"):

```ts
interface AnnexSettings {
  enabled: boolean;      // Default: false
  deviceName: string;    // Default: "Clubhouse on <hostname>"
}
```

The Settings UI shows:
- Enable/disable toggle
- Device name
- Current PIN (with regenerate button)
- Connection status and connected client count
- Local IP address and port
- Connect to satellites toggle (relocated from Annex Server to Annex Control)

## Detailed Status Cache

The Annex maintains an in-memory cache of agent detailed statuses:

| State | Meaning | Staleness |
|---|---|---|
| `working` | Agent is executing a tool | Cleared after 30s |
| `idle` | Agent is thinking or done | Cleared after 30s |
| `tool_error` | Tool execution failed | Cleared after 30s |
| `needs_permission` | Waiting for permission approval | Never auto-cleared |

This cache is included in the initial WebSocket snapshot and in agent list REST responses, giving companion clients an immediate view of what each agent is doing.

## Open Issues

- #936: PTY write size — silent drop bug
- #937: PTY flow control / backpressure
- #938: TLS validation model overhaul
- #939: Plugin version negotiation enforcement
