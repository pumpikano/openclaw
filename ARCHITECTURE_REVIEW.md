# OpenClaw Codebase Architecture Review

## Executive Summary

OpenClaw is a production-grade, multi-channel personal AI assistant framework written in TypeScript (~500k+ LOC across 1000+ files). It acts as a **gateway** that bridges multiple messaging platforms (Telegram, Discord, Slack, WhatsApp, Signal, iMessage, Teams, Matrix, and more) to multiple AI model providers (Anthropic Claude, OpenAI, Google Gemini, Ollama, Bedrock, and others). The system features a sophisticated plugin architecture, agent orchestration with sub-agent spawning, MCP protocol integration, sandboxed code execution, and a comprehensive configuration system validated by Zod schemas.

---

## 1. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Clients / Channels                      │
│  Telegram │ Discord │ Slack │ WhatsApp │ Signal │ iMessage   │
│  Teams │ Matrix │ Google Chat │ Zalo │ IRC │ Browser CLI     │
└──────────────────────────┬──────────────────────────────────┘
                           │ WebSocket / HTTP / Webhooks
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    Gateway Server (WS)                        │
│  ┌─────────┐ ┌──────────┐ ┌────────┐ ┌──────────────────┐  │
│  │ Protocol│ │ Sessions │ │ Mesh   │ │ Server Methods   │  │
│  │ Frames  │ │ Manager  │ │Network │ │ (45+ handlers)   │  │
│  └─────────┘ └──────────┘ └────────┘ └──────────────────┘  │
└──────────────────────────┬──────────────────────────────────┘
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────────┐
│ Agent Runtime│ │ Plugin System│ │ Hook / Event Sys  │
│ (tools, sub- │ │ (registry,   │ │ (internal hooks,  │
│  agents,     │ │  manifests,  │ │  gmail watcher,   │
│  sandbox)    │ │  SDK, loader)│ │  session-memory)  │
└──────┬───────┘ └──────────────┘ └──────────────────┘
       │
       ▼
┌─────────────────────────────────────────────────────────────┐
│                    Model Providers                            │
│  Anthropic │ OpenAI │ Google │ Ollama │ Bedrock │ Together   │
│  Huggingface │ Venice │ Qianfan │ Minimax │ ZAI │ Copilot   │
└─────────────────────────────────────────────────────────────┘
```

### Core Layers

| Layer | Location | Purpose |
|-------|----------|---------|
| **Gateway** | `src/gateway/` (52k LOC, 45+ files) | WebSocket server, protocol framing, session lifecycle, mesh networking |
| **Agent Runtime** | `src/agents/` (~200k LOC, 350+ files) | Model interaction, tool execution, sub-agent orchestration, sandboxing |
| **Channels** | `src/channels/` + `extensions/` (~150k LOC) | 15+ messaging platform adapters with auth, threading, formatting |
| **Config** | `src/config/` (~25k LOC, 95+ files) | Zod-validated configuration with env-var interpolation and layered overrides |
| **Plugins** | `src/plugins/` + `src/plugin-sdk/` (~50k LOC) | Manifest-based plugin discovery, loading, runtime, and public SDK |
| **Hooks** | `src/hooks/` | Event system (boot, command, session, compaction, message lifecycle) |
| **Infrastructure** | `src/infra/`, `src/security/`, `src/logging/` | Provider usage tracking, security policies, structured logging |

---

## 2. Gateway & Server Architecture

### Entry Point

The gateway starts via `src/gateway/server-startup.ts` → `startGatewaySidecars()`, which orchestrates:

1. **Session lock cleanup** — Removes stale lock files older than 30 minutes
2. **Browser control server** — Optional Playwright-based browser automation
3. **Gmail watcher** — Email monitoring hook (configurable)
4. **Internal hooks** — Loads bundled hooks (session-memory, command-logger, boot-md)
5. **Plugin services** — Starts plugin lifecycle services
6. **Channel startup** — Initializes all configured messaging channels
7. **Memory backend** — Starts embedding/memory services if enabled
8. **Model catalog** — Loads available models from all providers

### Protocol & Communication

- **WebSocket-based** gateway protocol with JSON schema event frames
- **Client/server capability negotiation** on connection
- **Event broadcasting** to subscribed clients
- **Reconnection with state recovery**
- **Mesh networking** support for distributed gateway instances

### Server Methods (45+ handlers)

Key method groups in `src/gateway/server-methods/`:

| File | Responsibility |
|------|---------------|
| `agent.ts` | Agent lifecycle, tool execution |
| `chat.ts` | Message routing and handling |
| `sessions.ts` | Session CRUD operations |
| `usage.ts` | Usage tracking and billing |
| `config.ts` | Runtime configuration management |
| `channels.ts` | Channel registration and status |
| `mesh.ts` | Gateway mesh networking |
| `skills.ts` | Skill management and execution |

---

## 3. Agent Runtime

### Tool System

Tools are assembled in `src/agents/pi-tools.ts`, which composes:

- **Coding tools** (from `@mariozechner/pi-coding-agent`): Read, Write, Edit
- **Sandboxed variants**: `createSandboxedReadTool`, `createSandboxedEditTool`, `createSandboxedWriteTool`
- **Bash execution**: `createExecTool` and `createProcessTool` with PTY support
- **OpenClaw-specific tools**: `createOpenClawTools` (session management, channel interaction)
- **Channel agent tools**: Per-channel custom tools
- **Apply-patch tool**: For model-specific patch operations (with model allowlist gating)

**Tool Policy Pipeline** (`src/agents/tool-policy-pipeline.ts`):
```
Tool Registration → Policy Resolution → Owner-Only Filter →
  Explicit Allowlist → Group Policy → Subagent Policy →
    Workspace Root Guard → Param Normalization → Abort Signal Wrapping
```

### Sub-Agent System

Located in `src/agents/subagent-*.ts`:

- **Spawning**: `sessions_spawn` tool creates background agent runs
- **Isolation**: Each sub-agent gets its own session key and context
- **Depth limits**: Configurable nesting (session key format encodes depth):
  - Main: `agent:{agentId}:main`
  - Depth 1: `agent:{agentId}:subagent:{uuid}`
  - Depth 2: `agent:{agentId}:subagent:{uuid}:subagent:{uuid}`
- **Concurrency**: Configurable max concurrent sub-agents (default 8)
- **Result announcement**: Sub-agent results are announced back to the requester's chat channel
- **Auto-archive**: Cleanup after configurable timeout (default 60 minutes)

### Context Management

- **Context pruning** (`src/agents/pi-extensions/context-pruning/`): Token-aware context window management with compaction safety guardrails
- **Message streaming**: User/assistant message streaming with tool call interception
- **Thinking blocks**: Support for extended thinking models (reasoning blocks)
- **Attachment pipeline**: Image embedding, audio transcription, media URL resolution

### Model Selection

- **Fallback chains**: Configurable model fallback with provider-specific quirks
- **Per-session overrides**: Models can be overridden at session level
- **Live model discovery**: Dynamic model catalog sync from providers
- **Provider-specific adaptations**: Google turn ordering, OpenAI tool IDs, etc.

---

## 4. Plugin & Extension System

### Plugin Architecture

```
Discovery → Manifest Loading → Validation → Runtime Initialization → Registration
```

**Discovery** (`src/plugins/discovery.ts`):
- Scans `extensions/` directory for `openclaw.plugin.json` manifests
- Supports both built-in and user-installed plugins

**Loader** (`src/plugins/loader.ts`):
- Uses `jiti` for TypeScript plugin loading without compilation
- SDK alias resolution (src vs dist paths based on environment)
- Plugin caching for performance
- Full and validate-only loading modes

**Registry** (`src/plugins/registry.ts`):
- Central registry of loaded plugins with diagnostic tracking
- Plugin enable/disable state management
- Memory slot allocation decisions

### Plugin SDK

Exported via `src/plugin-sdk/` (16 public API modules):

| Export | Purpose |
|--------|---------|
| `ChannelPlugin` | Base type for messaging channel plugins |
| `ChannelAdapter` | Auth, Messaging, Outbound, Threading, Directory, Groups, Security adapters |
| `ChannelAgentTool` / `ChannelAgentToolFactory` | Custom tool registration per channel |
| `OpenClawPluginApi` / `OpenClawPluginService` | Plugin lifecycle API |
| `AnyAgentTool` | Multi-provider tool definitions |
| `ProviderAuthContext` / `ProviderAuthResult` | Authentication plugin types |

### Extension Catalog (40+ plugins)

**Channel Plugins**: Telegram, Discord, Slack, WhatsApp, Signal, iMessage, Google Chat, Teams, Matrix, Zalo, BlueBubbles, IRC

**Auth Plugins**: Minimax portal, Qwen portal, Copilot proxy, OpenAI Codex

**Feature Plugins**: Lobster, LLM task executor, Device pair, Tlon (Urbit)

---

## 5. Skills System

### Architecture

Skills are markdown-defined capabilities loaded from `skills/` directories:

- **Bundled skills** (`skills/`): Ship with OpenClaw (50+)
- **Managed skills**: Downloaded/updated at runtime
- **User skills**: Custom user-defined skills

Each skill has a `SKILL.md` manifest defining:
- Description and trigger conditions
- Required tools and permissions
- Execution instructions (prompt template)

### Key Bundled Skills

| Skill | Purpose |
|-------|---------|
| `mcporter` | MCP server interaction (list, call, auth, generate) |
| `canvas` | A2UI canvas rendering |
| `browser` | Playwright-based web automation |
| `session` | Session management commands |
| `subagents` | Sub-agent lifecycle commands |
| `voice` | Voice interaction and TTS |
| `cron` | Scheduled task management |

### MCporter (MCP Integration)

The `mcporter` skill provides native MCP server integration:

```
mcporter list                              # List servers & schemas
mcporter call linear.list_issues team=ENG  # Call tools
mcporter auth <server> [--reset]           # OAuth management
mcporter generate-cli --server <name>      # CLI codegen
mcporter emit-ts <server>                  # TypeScript type emission
```

---

## 6. Security & Sandboxing

### Sandbox Architecture

Located in `src/agents/sandbox.ts` and `src/security/`:

**Docker/Podman isolation**:
- Configurable container runtime (Docker or Podman)
- Read-only bind mounts for workspace access
- Network isolation options
- Resource limits (CPU, memory)

**File system guards**:
- `wrapToolWorkspaceRootGuard`: Prevents tools from accessing files outside workspace root
- Sandboxed read/write/edit tool variants enforce boundaries
- `.gitignore`-aware file operations

### Permission Model

**Dangerous tool detection** (`src/security/dangerous-tools.ts`):
- Hard-coded allowlist of tools classified as dangerous
- Permission request flow with dialog options: `allow_once`, `allow_always`, `reject_once`, `reject_always`

**ACP Permission System** (`src/acp/client.ts`):
- Automatic tool kind classification: `read`, `search`, `fetch`, `edit`, `delete`, `move`, `execute`
- Safe auto-approval for read/search operations
- Explicit approval required for destructive operations

**Tool Policies** (`src/agents/pi-tools.policy.ts`):
- Allow/deny lists per tool
- Approval gates for sensitive operations
- Owner-only tool restrictions
- Group-specific and subagent-specific policies

### Security Boundaries

```
User Input → Channel Auth → Gateway Auth → Session Auth →
  Tool Policy Check → Sandbox Enforcement → Execution
```

---

## 7. Configuration System

### Architecture

Zod-based schema validation across 95+ files in `src/config/`:

**Layering** (lowest to highest priority):
1. Defaults (`defaults.ts`)
2. Environment variables (with `${VAR}` substitution)
3. Config file (YAML/JSON)
4. Runtime overrides
5. Session-specific overrides

### Key Configuration Sections

| Section | File | Coverage |
|---------|------|----------|
| **Agent Defaults** | `types.agent-defaults.ts` | Model selection, thinking levels, tool policies, CLI backends |
| **Channels** | `types.channels.ts` | Per-channel auth, routing, group policies, DM policies |
| **Hooks** | `types.hooks.ts` | Internal/external hook config, event triggers |
| **Models** | `types.models.ts` | Model aliases, per-model auth, fallback chains |
| **Tools** | `types.tools.ts` | Tool policies, approval gates, sandbox config |
| **Gateway** | `types.gateway.ts` | Server binding, caching, CORS, webhook config |
| **Sessions** | `sessions.ts` | Session persistence, model overrides, display names |

### Session Management

Sessions are persisted as JSON with file locking and transaction safety:

```typescript
interface Session {
  sessionId: string;
  sessionKey: string;    // e.g., "agent:main:main"
  cwd?: string;
  modelOverride?: string;
  displayName?: string;
  updatedAt?: number;
}
```

---

## 8. ACP (Agent Client Protocol) Integration

Located in `src/acp/` (1,714 LOC, 8 files):

| File | Purpose |
|------|---------|
| `client.ts` | ACP client with stdio-based communication |
| `translator.ts` | Maps gateway events to ACP protocol messages |
| `session.ts` | ACP session creation and loading |
| `commands.ts` | ACP command availability tracking |

**Protocol**: Uses `@agentclientprotocol/sdk` v0.14.1

**Capabilities declared**: Image prompts, embedded context, MCP HTTP/SSE support

---

## 9. Multi-Provider Model Support

### Provider Architecture

Located in `src/providers/` (9+ auth providers) and `src/agents/models-config.providers.ts`:

| Provider | Auth Method |
|----------|-------------|
| Anthropic | API key, OAuth, Claude.ai web session |
| OpenAI | API key, Copilot token exchange |
| Google Gemini | API key |
| Ollama | Local (no auth) |
| AWS Bedrock | AWS credentials |
| Huggingface | API token |
| Together | API key |
| Venice | API key |
| Qianfan | API key |
| Minimax | Portal auth plugin |

### Usage Tracking

- **Claude-specific** (`src/infra/provider-usage.fetch.claude.ts`):
  - OAuth usage endpoint integration
  - Web session fallback for Claude.ai
  - 5-hour and 7-day rolling window tracking
  - Model-specific usage (Sonnet, Opus)

- **Anthropic payload logging** (`src/agents/anthropic-payload-log.ts`):
  - Request/usage structured logging
  - SHA256 payload digest for deduplication
  - Streaming interception

---

## 10. Hook & Event System

### Architecture

Hooks provide event-driven extensibility at multiple lifecycle points:

**Bundled Hooks**:

| Hook | Event | Purpose |
|------|-------|---------|
| `session-memory` | `command:new` | Auto-saves session context with LLM-generated slugs |
| `command-logger` | `command:*` | Command execution logging |
| `boot-md` | `boot` | Bootstrap markdown processing |
| `bootstrap-extra-files` | `boot` | Extra file injection on startup |

**Integration Points**:
- `hooks.before-agent-start` / `hooks.after-agent-finish`
- `hooks.message` (inbound/outbound)
- `hooks.session` (lifecycle)
- `hooks.compaction` (context pruning)
- `hooks.gateway` (server events)
- `hooks.model-override`

**Gmail Watcher** (`src/hooks/gmail-watcher.ts`): Email monitoring with configurable account binding.

---

## 11. Media & Browser Pipeline

### Media Processing

- Image embedding with OCR
- Audio transcription (Edge TTS)
- Video processing
- Media size capping and temp file lifecycle management
- Attachment type detection and encoding

### Browser Automation

- **Playwright-based** sandbox with Docker/Podman isolation
- Screenshot capture with visual understanding
- Session persistence across interactions
- Controlled via `browser` skill or direct tool invocation

### Voice & Audio

- Voice wake detection (always-on mode)
- Speech synthesis (ElevenLabs integration)
- Audio transcription hooks
- Talk mode for continuous voice interaction

---

## 12. Cron & Automation

- Scheduled tasks using `croner` library
- Gateway-based scheduling with webhook delivery triggers
- Multi-timezone support
- Persistent across gateway restarts

---

## 13. Session Transcripts & Memory

### Transcript Storage

- **Format**: JSONL (one event per line)
- **Auto-repair**: Handles corruption gracefully
- **Compaction**: Filters tool results to reduce size
- **Archive management**: Configurable retention

### Memory System

Located in `src/memory/`:
- Session memory with embedding-based retrieval
- Workspace-scoped memory storage
- LLM-generated descriptive slugs for memory entries

---

## 14. Build & Development

### Toolchain

| Tool | Purpose |
|------|---------|
| **pnpm** | Package management (workspaces) |
| **tsup** | TypeScript bundling |
| **Vitest** | Testing framework |
| **Oxc** | Linting and formatting |
| **TypeScript** | Type checking (strict mode) |

### Project Structure

```
openclaw/
├── src/                    # Core source code
│   ├── gateway/            # WebSocket server & protocol (52k LOC)
│   ├── agents/             # Agent runtime & tools (~200k LOC)
│   ├── config/             # Configuration system (~25k LOC)
│   ├── acp/                # Agent Client Protocol (1.7k LOC)
│   ├── providers/          # Auth providers
│   ├── plugin-sdk/         # Public plugin SDK
│   ├── plugins/            # Plugin runtime & loading
│   ├── channels/           # Messaging platform adapters
│   ├── hooks/              # Event system
│   ├── memory/             # Embedding & memory
│   ├── commands/           # CLI commands
│   ├── security/           # Security policies
│   ├── browser/            # Browser automation
│   ├── canvas-host/        # A2UI rendering
│   ├── cli/                # CLI entry points
│   ├── wizard/             # Onboarding flow
│   ├── infra/              # Infrastructure utilities
│   ├── logging/            # Structured logging
│   └── routing/            # Message routing
├── extensions/             # 40+ channel/feature plugins
├── skills/                 # 50+ bundled skills
├── docs/                   # Mintlify documentation
├── apps/                   # Companion apps (macOS/iOS/Android)
├── patches/                # Dependency patches
└── package.json
```

---

## 15. Key Architectural Patterns

### 1. Gateway as Control Plane

All channels, agents, and clients communicate through the central gateway server. This provides a single point of coordination for session management, event broadcasting, and protocol versioning. The gateway supports mesh networking for horizontal scaling.

### 2. Provider-Agnostic Model Interface

The agent runtime abstracts away provider differences behind a unified model interface. Provider-specific quirks (Google turn ordering, OpenAI tool ID requirements) are handled in adapter layers, allowing the same agent logic to work across 12+ providers.

### 3. Manifest-Driven Plugin System

Plugins are discovered via `openclaw.plugin.json` manifests, loaded via `jiti` (zero-compilation TypeScript), validated against Zod schemas, and registered in a central registry. This allows hot-loading of channel integrations without modifying core code.

### 4. Policy Pipeline for Tool Access

Tool access is governed by a composable pipeline of policy checks (owner-only → explicit allowlist → group policy → subagent policy → workspace guard), providing defense-in-depth for tool execution.

### 5. Session Key Hierarchy

Session keys encode agent identity and nesting depth, enabling the system to track and enforce depth limits, apply per-depth policies, and manage sub-agent lifecycles without additional metadata stores.

### 6. Zod-Validated Configuration

Every configuration section is validated by Zod schemas at load time, with structured error reporting. Environment variable interpolation (`${VAR}`) is resolved before validation, and layered overrides (defaults → env → file → runtime → session) provide flexible configuration management.

### 7. Event-Driven Hook System

The hook system provides before/after interception points at agent, message, session, compaction, and gateway levels. Hooks can be internal (bundled) or external (plugin-provided), enabling deep customization without modifying core code.

---

## 16. Complexity & Scale Assessment

### Strengths

- **Comprehensive multi-channel support**: 15+ messaging platforms with per-channel adapters handling auth, threading, formatting, and group policies
- **Robust plugin architecture**: Clean SDK separation, manifest-based discovery, and runtime isolation
- **Deep configurability**: Zod-validated config with 95+ schema files covering every system aspect
- **Security-conscious design**: Layered permission model, sandbox enforcement, tool policy pipeline
- **Provider flexibility**: Works with 12+ AI model providers with graceful fallback chains
- **Sub-agent orchestration**: Configurable depth, concurrency, and lifecycle management

### Areas of Complexity

- **Configuration surface area**: 95+ config type files create a steep learning curve
- **Gateway monolith**: 52k LOC in server methods could benefit from further modularization
- **Agent runtime size**: ~200k LOC in `src/agents/` encompasses tools, models, sandboxing, and orchestration in a single directory
- **Deep dependency chains**: Plugin loading involves discovery → manifest → validation → jiti compilation → runtime → registration, making debugging challenging

### Scale Metrics

| Metric | Value |
|--------|-------|
| Total LOC | ~500k+ TypeScript |
| Source files | 1000+ |
| Gateway handlers | 45+ |
| Channel integrations | 15+ |
| Model providers | 12+ |
| Bundled skills | 50+ |
| Plugin extensions | 40+ |
| Config schema files | 95+ |
| Agent tools | 54+ core |

---

## 17. Recommendations

1. **Modularize the agent runtime**: The `src/agents/` directory at ~200k LOC would benefit from being split into sub-packages (tools, orchestration, models, sandbox) with clear interfaces between them.

2. **Gateway method decomposition**: The 45+ server method files could be organized into domain-specific modules (agent-ops, session-ops, channel-ops) to reduce cognitive load.

3. **Configuration documentation generator**: Given the 95+ schema files, an automated documentation generator from the Zod schemas would significantly improve developer experience.

4. **Plugin testing framework**: A standardized test harness for plugin development would lower the barrier to third-party plugin creation.

5. **Dependency audit**: The patches directory suggests upstream dependency issues that could be resolved through contribution or migration to maintained alternatives.

---

*Report generated: 2026-02-17*
*Repository: openclaw (pumpikano/openclaw)*
