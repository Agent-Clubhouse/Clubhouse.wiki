# Configuration and Customization

Clubhouse provides extensive customization across themes, keyboard shortcuts, sound packs, notification settings, orchestrator profiles, and centralized agent configuration via Clubhouse Mode.

## Themes

Clubhouse ships with 9 built-in themes, plus 34 additional unique themes via 7 theme pack plugins in the marketplace (43 themes total):

### Built-in Themes

| Theme | Type | Notes |
|---|---|---|
| Catppuccin Mocha | Dark | Default theme. Warm pastels with blue accent. |
| Catppuccin Latte | Light | Light variant of Catppuccin. |
| Nord | Dark | Cool blue-grey Arctic palette. |
| Dracula | Dark | Purple-accented with pink keywords. |
| Tokyo Night | Dark | Inspired by Tokyo's night skyline. |
| Gruvbox Dark | Dark | Warm retro with earthy tones. |
| Solarized Dark | Dark | Precision-engineered classic. |
| Terminal | Dark | Green-on-black hacker aesthetic. Forces monospace fonts. |
| Cyberpunk | Dark | Neon-accented with high-contrast elements. |

### Theme Pack Plugins

Seven theme packs contribute 34 additional unique themes (5 definitions each; the Neon pack's Cyberpunk variant shares the built-in theme's id and is silently skipped at registration). These use the Plugin API v0.7 `pack` kind — manifest-only plugins with no JavaScript:

| Pack | Themes | Highlights |
|---|---|---|
| **Spring Themes** | Cherry Blossoms, Meadows, Wisteria, Daffodils, Moonlit Garden | Soft pastels, serif fonts, gradient backgrounds |
| **Summer Themes** | Sunset Beach, Ocean Breeze, Tropical, Golden Hour, Midnight Swim | Warm corals, cool teals, playful fonts |
| **Fall Themes** | Maple, Harvest, Pumpkin Spice, Amber Forest, Twilight Ember | Rich reds, earthy browns, classic serifs |
| **Winter Themes** | Frost, Evergreen, Northern Lights, Snowfall, Polar Night | Icy blues, deep greens, aurora accents |
| **Ocean Themes** | Coral Reef, Tide Pool, Pacific, Deep Sea, Abyssal | Coastal tones, bioluminescent accents |
| **Neon Themes** | Cyberpunk, Synthwave, Neon Tokyo, Electric, Vaporwave | Hot pinks, electric cyans, monospace fonts |
| **Tech Modern** | Redmond, Mountain View, Cupertino, AI Lab, Seattle | Platform-inspired designs (Windows, Google, Apple) |

Theme packs leverage v0.7 features: `ThemeFonts` for custom font families, `ThemeGradients` for CSS gradient decorations. See [[Plugin System#Creating a Theme Pack]] for how to create your own.

### Theme Structure

Each theme defines three color groups:
- **UI colors** (17 tokens) — base, mantle, crust, text, subtext0, subtext1, surface0, surface1, surface2, accent, accent2, overlay, link, warning, error, info, success
- **Syntax highlighting** (16 tokens) — keyword, string, number, comment, function, type, variable, etc.
- **Terminal colors** (22 tokens) — Full xterm-256 palette (8 standard + 8 bright + background/foreground/cursor/selection/selectionForeground/cursorAccent)

Optional additions (v0.7+):
- **Fonts** — `ui` and `mono` font family overrides
- **Gradients** — `background`, `surface`, and `accent` CSS gradient decorations
- **Shadow variables** (v0.39) — `--shadow-depth`, `--shadow-elevation`, `--grid-dot-color` CSS variables for theme-aware canvas shadows. Dark themes use higher opacity (0.5/0.6); light themes use lower (0.1/0.08).

Note: `accent2` and `overlay` were added in v0.39 to all built-in themes. Plugin theme authors should include these tokens for full compatibility.

Themes are applied as CSS custom properties. All toggles use `rgb(var(--ctp-accent))` to respect the active theme's accent color. On Windows, the native title bar overlay is updated to match. Theme choice is persisted and cached to `localStorage` for flash-free startup.

Plugins can access the current theme and subscribe to changes via the [[Plugin System|Theme API]].

## Command Palette

The command palette (`Cmd+K`) is a fuzzy-search launcher that aggregates:

- **Projects** — Switch between projects (`Cmd+Alt+1` through `Cmd+Alt+9`)
- **Agents** — Focus any agent across all projects (`Cmd+1` through `Cmd+9` for durable agents)
- **Hubs** — Switch to hub tabs (per-project and cross-project)
- **Navigation** — Plugin tabs, core tabs (Agents, Home, Help)
- **Settings pages** — Jump directly to any settings section
- **Actions** — Toggle Settings, Toggle Sidebar, New Quick Agent, Add Project, etc.
- **Plugin commands** — Commands registered by plugins via the Commands API

**Mode prefixes** filter results:
- `>` — Commands only
- `@` — Agents only
- `#` — Hubs only
- `/` — Projects only
- No prefix — Search everything

Recently used commands get a score boost and appear in a "Recently Used" group when no query is active (max 20, persisted to `localStorage`).

## Keyboard Shortcuts

### System Shortcuts (Defaults)

| Category | Action | Binding |
|---|---|---|
| General | Command Palette | `Cmd+K` |
| General | Toggle Settings | `Cmd+,` |
| General | Toggle Help | `Cmd+Shift+/` |
| Navigation | Go to Home | `Cmd+Shift+H` |
| Navigation | Open Assistant | `Cmd+Shift+.` |
| Panels | Toggle Sidebar | `Cmd+B` |
| Panels | Toggle Accessory Panel | `Cmd+Shift+B` |
| Agents | New Quick Agent | `Cmd+Shift+N` |
| Agents | Switch to Agent 1-9 | `Cmd+1` through `Cmd+9` |
| Projects | Add Project | `Cmd+Shift+O` |
| Projects | Switch to Project 1-9 | `Cmd+Alt+1` through `Cmd+Alt+9` |

On non-macOS platforms, `Cmd` maps to `Ctrl`.

### Customizing Shortcuts

All shortcuts can be rebound in Settings → Keyboard Shortcuts via click-to-record. Per-shortcut reset and "Reset All to Defaults" are available.

Plugin shortcuts (registered via `commands.registerWithHotkey()`) can also be rebound. If a plugin's default binding collides with an existing shortcut, it's registered as unbound.

Overrides are persisted to `localStorage`.

## Notifications & Alerts

Notifications and sounds are managed together in Settings → Notifications & Alerts (previously split between "Notifications" and "Sounds" pages):

### Notification Settings

| Setting | Default | Description |
|---|---|---|
| Master toggle | on | Enable/disable all notifications |
| Permission needed | on | Notify when agent needs permission |
| Agent idle | off | Notify when agent goes idle |
| Agent stopped | off | Notify when agent stops |
| Agent error | off | Notify on tool errors |
| Play sound | on | Play sound with notifications |

**Visibility suppression**: Notifications are suppressed if the agent is currently visible — the app has focus AND the agent is selected in the agents panel or visible in a Hub pane.

Clicking a notification brings the app to focus and navigates to the agent.

**App-level settings** show notifications, badges, and sounds. **Project-level settings** show badges and sound overrides.

### Sound Events

Clubhouse supports 9 sound events:

| Event | Trigger |
|---|---|
| `agent-done` | Agent finished |
| `error` | Tool error |
| `permission` | Agent needs permission |
| `permission-granted` | Permission approved |
| `permission-denied` | Permission denied |
| `agent-wake` | Agent woken up |
| `agent-sleep` | Agent went to sleep |
| `agent-focus` | Agent received focus |
| `notification` | General notification |

### Sound Pack Structure

Sound packs are directories in `~/.clubhouse/sounds/<packName>/` containing audio files named after events (e.g., `agent-done.mp3`, `error.wav`, `permission.ogg`). Supported formats: `.mp3`, `.wav`, `.ogg`. An optional `manifest.json` can provide name, description, and author.

### Sound Sources

- **User packs** — Imported from local directories via Settings → Notifications & Alerts
- **Plugin packs** — Registered by plugins via the Sounds API

### Sound Settings

- Per-event enable/disable and volume (0-100, default 80)
- Per-project active pack override
- When a custom pack is active, OS notification sounds are silenced and the custom sound plays instead

## Settings Navigation

The settings UI is organized into the following sections:

**App-level:**
- Display & UI
- Orchestrators & Agents (includes Session Name on Quit, Free Agent Permission Mode)
- Notifications & Alerts (consolidated: notifications + badges + sounds)
- Keyboard Shortcuts
- Annex (stable as of v0.39; includes Annex Control with satellite toggle)
- Plugins
- MCP (stable as of v0.39)
- Experimental

**Project-level:**
- Badges and sound overrides
- Free Agent Permission Mode override (Global Default / Auto / Skip All)

Note: The "Getting Started" page has been replaced by the Clubhouse Assistant (`Cmd+Shift+.`), a built-in interactive help agent with 38 MCP tools and 10 persona templates.

## Orchestrator Profiles

Profiles provide env var isolation for supporting multiple accounts or configurations per orchestrator. See [[Orchestrator System#Orchestrator Profiles]] for full details.

**Quick summary**:
- Create named profiles (e.g., "Work", "Personal") in Settings → Orchestrators
- Each profile maps env vars per orchestrator (e.g., `CLAUDE_CONFIG_DIR` for Claude Code, `OPENAI_API_KEY` for Codex)
- Assign a profile to a project via project settings
- On agent spawn, profile env vars are injected into the process environment

## Clubhouse Mode

Clubhouse Mode centralizes agent configuration at the project level and materializes it into agent worktrees on wake. See [[Agent Lifecycle#Clubhouse Mode]] for full details.

**Quick summary**:
- Toggle globally or per-project in Settings
- Maintains project-level defaults: instructions, permissions, MCP config, skills, agent templates
- On agent wake, defaults are written into the worktree with `{{VAR}}` expansion; `@@Wildcard` substitution then resolves live values (agent name, branch, commands, mission, persona) — see [[Agent Lifecycle#@@Wildcard System]]
- 7 default skills created on first enable: mission, create-pr, go-standby, build, test, lint, validate-changes
- 10 built-in persona templates; project (`{project}/.clubhouse/personas/`) and user-global (`~/.clubhouse/personas/`) personas take precedence over built-ins
- `clubhouse-mode.md` self-edit guide written to `{project}/.clubhouse/clubhouse-mode.md` on first enable and refreshed on every wake/project open — do not edit manually
- Per-agent opt-out via `clubhouseModeOverride`
- Config diff service tracks divergence between agents and project defaults

## Data Storage Locations

### App-Level Settings

| Data | Location |
|---|---|
| Project list | `~/Library/Application Support/Clubhouse/projects.json` |
| Orchestrator settings | `~/Library/Application Support/Clubhouse/orchestrator-settings.json` |
| Orchestrator profiles | `~/Library/Application Support/Clubhouse/profiles.json` |
| Headless settings | `~/Library/Application Support/Clubhouse/headless-settings.json` |
| Clubhouse Mode settings | `~/Library/Application Support/Clubhouse/clubhouse-mode-settings.json` |
| Theme | `~/Library/Application Support/Clubhouse/theme.json` |
| Notification settings | `~/Library/Application Support/Clubhouse/notifications.json` |
| Log settings | `~/Library/Application Support/Clubhouse/logging-settings.json` |
| Annex settings | `~/Library/Application Support/Clubhouse/annex-settings.json` |

### User-Level Data

| Data | Location |
|---|---|
| Community plugins | `~/.clubhouse/plugins/` |
| Plugin data (global) | `~/.clubhouse/plugin-data/{pluginId}/` |
| Agent transcripts | `~/.clubhouse/agent-logs/` |
| Local record (diagnostic lines and telemetry signals) | `~/.clubhouse/logs/telemetry-*.jsonl` (legacy `session-*.jsonl` files are being retired) |
| Source skills | `~/.clubhouse/skills/` |
| Agent templates | `~/.clubhouse/agents/` |
| Project icons | `~/.clubhouse/project-icons/` |
| Agent icons | `~/.clubhouse/agent-icons/` |
| Personas (user-global) | `~/.clubhouse/personas/` |
| Sound packs | `~/.clubhouse/sounds/` |
| Startup marker | `~/.clubhouse/startup-marker.json` |
| Custom marketplaces | `~/.clubhouse/plugin-data/_system/kv/custom-marketplaces.json` |

### Project-Level Data

| Data | Location |
|---|---|
| Durable agent configs | `{project}/.clubhouse/agents.json` |
| Project settings | `{project}/.clubhouse/settings.json` |
| Agent worktrees | `{project}/.clubhouse/agents/{agentName}/` |
| Plugin data (committed) | `{project}/.clubhouse/plugin-data/{pluginId}/` |
| Plugin data (local) | `{project}/.clubhouse/plugin-data-local/{pluginId}/` |
| Personas (project) | `{project}/.clubhouse/personas/` |
| Missions | `{project}/.clubhouse/missions/` |
| Clubhouse Mode guide | `{project}/.clubhouse/clubhouse-mode.md` |
| Local project data | `{project}/.clubhouse/.local/` |

### Renderer-Side Persistence (localStorage)

| Key | Data |
|---|---|
| `clubhouse_keyboard_shortcut_overrides` | Custom keyboard bindings |
| `clubhouse_plugin_shortcut_overrides` | Plugin keyboard bindings |
| `clubhouse_command_palette_recents` | Recently used commands |
| `clubhouse-theme-vars` | Cached theme CSS vars (flash prevention) |
