# OpenCode CLI - Design Document

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Core Data Structures](#core-data-structures)
4. [Control Flow](#control-flow)
5. [Key Components](#key-components)
6. [Design Patterns](#design-patterns)
7. [Extension Points](#extension-points)

---

## Overview

OpenCode is a terminal-based AI coding assistant that supports multiple LLM providers (Anthropic, OpenAI, Google, AWS Bedrock, Azure, etc.). It provides both interactive TUI sessions and one-off command execution through a unified architecture.

### Key Features

- **Multi-provider LLM support**: Works with 20+ providers
- **Terminal UI**: Rich TUI built with OpenTUI (Rust-based)
- **Tool system**: Extensible tool execution (file ops, bash, web, etc.)
- **MCP integration**: Model Context Protocol server support
- **LSP support**: Language Server Protocol integration
- **Session management**: Save, restore, fork, and share sessions
- **Plugin architecture**: Custom tools, agents, and hooks

### Technology Stack

- **Runtime**: Bun (standalone binaries)
- **Language**: TypeScript 5.8+
- **UI Framework**: Solid.js + OpenTUI
- **HTTP Server**: Hono
- **LLM Integration**: Vercel AI SDK 5.0
- **CLI Framework**: Yargs
- **Code Parsing**: tree-sitter

---

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    CLI Layer                             │
│  (index.ts, cli/cmd/*, TUI)                             │
│  - Command parsing                                       │
│  - User interface                                        │
└────────────────┬────────────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────────────┐
│              Server Layer (Hono HTTP Server)             │
│  (server/server.ts)                                     │
│  - REST API endpoints                                    │
│  - SSE event streaming                                   │
│  - Session management                                    │
└────────────────┬────────────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────────────┐
│           Core Business Logic                            │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐  │
│  │ Session  │ │  Agent   │ │ Provider │ │   Tool   │  │
│  │ Manager  │ │  System  │ │  System  │ │ Registry │  │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘  │
└────────────────┬────────────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────────────┐
│          Infrastructure Layer                            │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐  │
│  │ Storage  │ │   Bus    │ │   LSP    │ │   MCP    │  │
│  │  (JSON)  │ │ (PubSub) │ │ Client   │ │ Client   │  │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘  │
└─────────────────────────────────────────────────────────┘
```

### Multi-Process Architecture

OpenCode runs as multiple processes:

1. **Main Process**: CLI/TUI interface
2. **Worker Process**: HTTP server (spawned in TUI mode)
3. **Subprocesses**: Shell commands, LSP servers, MCP servers

### Entry Point

File: `src/index.ts`

```typescript
const cli = yargs(hideBin(process.argv))
  .scriptName("opencode")
  .middleware(async (opts) => {
    await Log.init({ level: opts.logLevel })
    process.env.AGENT = "1"
    process.env.OPENCODE = "1"
  })
  .command(RunCommand)
  .command(TuiThreadCommand)  // Default
  .command(ServeCommand)
  .command(AgentCommand)
  .command(AuthCommand)
  // ... more commands
```

### Key Commands

| Command | Description |
|---------|-------------|
| `opencode [project]` | Start interactive TUI (default) |
| `opencode run [message]` | Execute one-off prompt |
| `opencode serve` | Start HTTP server |
| `opencode agent` | Agent management |
| `opencode auth` | Authentication setup |
| `opencode mcp` | MCP server management |
| `opencode web` | Open web interface |
| `opencode models` | List available models |

---

## Core Data Structures

### Session Structure

File: `src/session/index.ts`

```typescript
export const Info = z.object({
  id: Identifier.schema("session"),        // Descending ULID
  projectID: z.string(),                   // Git root commit hash
  directory: z.string(),                   // Working directory
  parentID: Identifier.schema("session").optional(), // Child sessions

  summary: z.object({
    additions: z.number(),
    deletions: z.number(),
    files: z.number(),
    diffs: Snapshot.FileDiff.array().optional(),
  }).optional(),

  share: z.object({
    url: z.string(),
  }).optional(),

  title: z.string(),
  version: z.string(),                     // OpenCode version

  time: z.object({
    created: z.number(),
    updated: z.number(),
    compacting: z.number().optional(),
  }),

  revert: z.object({
    messageID: z.string(),
    partID: z.string().optional(),
    snapshot: z.string().optional(),
    diff: z.string().optional(),
  }).optional(),
})
```

**Key Properties**:
- Session ID is a descending ULID (newer sessions sort first)
- Project ID is stable (git root commit hash)
- Sessions can be forked (parentID reference)
- Revert state tracks undo operations

### Message Structure (V2)

File: `src/session/message-v2.ts`

Messages represent conversation turns between user and assistant.

**User Message**:
```typescript
export const User = Base.extend({
  role: z.literal("user"),
  time: z.object({
    created: z.number(),
  }),
  summary: z.object({
    title: z.string().optional(),
    body: z.string().optional(),
    diffs: Snapshot.FileDiff.array(),
  }).optional(),
})
```

**Assistant Message**:
```typescript
export const Assistant = Base.extend({
  role: z.literal("assistant"),
  time: z.object({
    created: z.number(),
    completed: z.number().optional(),
  }),
  error: z.discriminatedUnion("name", [...]).optional(),
  parentID: z.string(),                    // Parent message ID
  modelID: z.string(),                     // e.g., "claude-sonnet-4-5"
  providerID: z.string(),                  // e.g., "anthropic"
  mode: z.string(),                        // Agent name
  path: z.object({
    cwd: z.string(),                       // Working directory
    root: z.string(),                      // Project root
  }),
  cost: z.number(),                        // USD
  tokens: z.object({
    input: z.number(),
    output: z.number(),
    reasoning: z.number(),                 // Extended thinking tokens
    cache: z.object({
      read: z.number(),                    // Cache hits
      write: z.number(),                   // Cache writes
    }),
  }),
})
```

### Message Parts

Messages are decomposed into "parts" - discrete units of content stored separately.

```typescript
export const Part = z.discriminatedUnion("type", [
  TextPart,           // Regular text content
  ReasoningPart,      // Model reasoning (extended thinking)
  FilePart,           // Attached files/images
  ToolPart,           // Tool execution state
  StepStartPart,      // Start of agent step
  StepFinishPart,     // End of step (tokens/cost)
  SnapshotPart,       // Filesystem snapshot reference
  PatchPart,          // Git patch reference
  AgentPart,          // Subagent invocation
  RetryPart,          // Retry attempt info
])
```

**Tool Part** (most complex):

```typescript
export const ToolPart = Base.extend({
  type: z.literal("tool"),
  toolID: z.string(),                      // Tool name
  toolCallID: z.string(),                  // Unique call ID
  arguments: z.string(),                   // JSON arguments
  state: z.discriminatedUnion("status", [
    z.object({
      status: z.literal("pending"),
    }),
    z.object({
      status: z.literal("running"),
      title: z.string().optional(),
      metadata: z.record(z.any()).optional(),
    }),
    z.object({
      status: z.literal("completed"),
      title: z.string().optional(),
      metadata: z.record(z.any()).optional(),
      output: z.string(),
      attachments: FilePart.array().optional(),
    }),
    z.object({
      status: z.literal("error"),
      title: z.string().optional(),
      error: z.string(),
    }),
  ]),
})
```

**State Machine**:
```
pending → running → completed
                  → error
```

### Tool Definition

File: `src/tool/tool.ts`

```typescript
export interface Info<Parameters extends z.ZodType, M extends Metadata> {
  id: string

  init: () => Promise<{
    description: string
    parameters: Parameters

    execute(
      args: z.infer<Parameters>,
      ctx: Context,
    ): Promise<{
      title: string
      metadata: M
      output: string
      attachments?: MessageV2.FilePart[]
    }>
  }>
}

export type Context<M extends Metadata = Metadata> = {
  sessionID: string
  messageID: string
  agent: string
  abort: AbortSignal
  callID?: string
  extra?: { [key: string]: any }

  // Update tool metadata during execution
  metadata(input: { title?: string; metadata?: M }): void
}
```

**Built-in Tools**:
- `bash` - Execute shell commands
- `edit` - Edit files (search/replace)
- `write` - Create new files
- `read` - Read file contents
- `glob` - Find files by pattern
- `grep` - Search file contents
- `list` - List directory
- `webfetch` - Fetch web content
- `websearch` - Web search
- `task` - Delegate to subagent
- `todowrite`/`todoread` - Task management
- `askuserquestion` - Ask user for input

### Agent Configuration

File: `src/agent/agent.ts`

```typescript
export const Info = z.object({
  name: z.string(),
  description: z.string().optional(),

  mode: z.union([
    z.literal("subagent"),  // Can be called by other agents
    z.literal("primary"),   // Main agent for users
    z.literal("all")        // Both
  ]),

  builtIn: z.boolean(),

  // Model parameters
  topP: z.number().optional(),
  temperature: z.number().optional(),

  // Permissions
  permission: z.object({
    edit: Config.Permission,
    bash: z.record(z.string(), Config.Permission),
    webfetch: Config.Permission.optional(),
  }),

  // Model selection
  model: z.object({
    modelID: z.string(),
    providerID: z.string(),
  }).optional(),

  // System prompt
  prompt: z.string().optional(),

  // Available tools
  tools: z.record(z.string(), z.boolean()),

  // Agent-specific options
  options: z.record(z.string(), z.any()),
})
```

**Built-in Agents**:
- `build` - Default agent (balanced)
- `plan` - Planning mode (no code execution)
- `explore` - Codebase exploration

### Provider System

File: `src/provider/provider.ts`

```typescript
type State = {
  // Model registry
  models: Map<string, {
    providerID: string
    modelID: string
    info: ModelsDev.Model           // Cost, limits, capabilities
    language: LanguageModel         // AI SDK language model
    npm?: string                    // NPM package name
  }>

  // Provider registry
  providers: {
    [providerID: string]: {
      source: "env" | "config" | "custom" | "api"
      info: ModelsDev.Provider
      getModel?: (sdk: any, modelID: string) => Promise<any>
      options: Record<string, any>
    }
  }

  // Cached SDK instances
  sdk: Map<number, SDK>

  // Model aliases
  realIdByKey: Map<string, string>
}
```

**Provider Loading Order**:
1. Environment variables (auto-detect API keys)
2. Auth storage (stored via `opencode auth`)
3. Custom loaders (provider-specific logic)
4. Config file (`.opencode/opencode.json`)

---

## Control Flow

### Command Execution Flow

```
User Input
    │
    ▼
┌─────────────────────────────────┐
│  CLI Command Parser (yargs)     │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│  Bootstrap                      │
│  - Find project root (git)      │
│  - Load config                  │
│  - Initialize instance          │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│  Command Handler                │
└─────────────┬───────────────────┘
              │
              ├─── run ────────────────┐
              │                         ▼
              │                  ┌──────────────────┐
              │                  │ Server.listen()  │
              │                  │ Create SDK       │
              │                  │ Execute prompt   │
              │                  └──────────────────┘
              │
              └─── tui ───────────────┐
                                      ▼
                               ┌──────────────────┐
                               │ Spawn worker     │
                               │ Start server     │
                               │ Render TUI       │
                               └──────────────────┘
```

### Agent Loop

File: `src/session/prompt.ts`

The agent loop is the core of OpenCode's execution model. It continuously streams AI responses and executes tools until completion.

```typescript
async function prompt(input: PromptInput): Promise<MessageV2.WithParts> {
  // 1. Create user message
  const userMsg = await createUserMessage(input)

  // 2. Check if session is busy, queue if needed
  if (isBusy(input.sessionID)) {
    return new Promise(...)  // Queued
  }

  // 3. Resolve model and agent
  const model = await Provider.getModel(...)
  const agent = await Agent.get(input.agent ?? "build")

  // 4. Lock session (prevents concurrent execution)
  using lock = SessionLock.acquire({ sessionID })

  // 5. Build system prompt
  const system = await SystemPrompt.resolve(...)

  // 6. Create processor (manages streaming)
  const processor = await Processor.create(...)

  // 7. Resolve and initialize tools
  const tools = await Tool.resolve(...)

  // 8. Agent loop (continues until no more tool calls)
  while (true) {
    // Get conversation history
    const msgs = await Session.messages(...)

    // Start assistant message
    await processor.next(parentMessageID)

    // Stream AI response
    const stream = streamText({
      messages: [...system, ...msgs],
      tools,
      model: model.language,
      maxSteps: 1,  // One step at a time
      onChunk: async (chunk) => {
        // Stream text/reasoning to client
      },
      onStepStart: async (event) => {
        // Create StepStartPart
      },
      onStepFinish: async (event) => {
        // Create StepFinishPart with tokens/cost
      },
      experimental_toolCallStreaming: true,
    })

    // Process stream with retry logic
    let result = await processor.process(stream, {
      count: 0,
      max: MAX_RETRIES
    })

    // Retry on retryable errors
    if (result.shouldRetry) {
      for (let retry = 1; retry < MAX_RETRIES; retry++) {
        await sleep(exponentialBackoff(retry))
        stream = streamText(...)
        result = await processor.process(stream, ...)
        if (!result.shouldRetry) break
      }
    }

    await processor.end()

    // Check finish reason
    const finishReason = await stream.finishReason
    if (finishReason === "tool-calls") {
      continue  // More tools to execute
    }

    // Check if queued messages need processing
    const unprocessed = queued.filter(...)
    if (unprocessed.length) {
      continue  // Process next message
    }

    // Done
    return result
  }
}
```

**Key Points**:
- Session locking prevents concurrent execution
- Retry logic handles transient failures
- Tool calls extend the loop
- Queued messages processed sequentially

### Tool Execution Flow

```
AI Model calls tool
    │
    ▼
┌─────────────────────────────────┐
│  StreamText callback            │
│  (tool-call event)              │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│  Create ToolPart                │
│  status: "pending"              │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│  Update to "running"            │
│  - Publish event                │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│  Permission Check               │
│  - Parse command/action         │
│  - Match against patterns       │
└─────────────┬───────────────────┘
              │
              ├──── allow ────────┐
              │                    │
              ├──── deny ─────────┼──→ Error
              │                    │
              └──── ask ──────────┤
                                   │
                                   ▼
                          ┌──────────────────┐
                          │ Request approval │
                          │ - Publish event  │
                          │ - Wait for reply │
                          └────────┬─────────┘
                                   │
                                   ├─── allow ───┐
                                   │              │
                                   └─── reject ───┼──→ Error
                                                  │
                                                  ▼
                                         ┌────────────────┐
                                         │ Tool.execute() │
                                         │ - Run logic    │
                                         │ - Stream meta  │
                                         └────────┬───────┘
                                                  │
                                                  ▼
                                         ┌────────────────┐
                                         │ Update state   │
                                         │ - "completed"  │
                                         │ - "error"      │
                                         └────────┬───────┘
                                                  │
                                                  ▼
                                         ┌────────────────┐
                                         │ Return to AI   │
                                         │ (tool-result)  │
                                         └────────────────┘
```

### Session Lifecycle

```
Created → Running → Idle → [repeat]
              ↓
            Error
              ↓
         (Retry or Abort)
              ↓
         Compacted (context overflow)
              ↓
         Summarized
              ↓
         Shared (optional)
```

**State Transitions**:
1. **Created**: `Session.create()` - Generate ID, initialize metadata
2. **Running**: `SessionPrompt.prompt()` - Agent loop active
3. **Idle**: Waiting for next user input
4. **Error**: Recoverable failure (retry available)
5. **Compacted**: `SessionCompaction.run()` - Summarize old messages
6. **Shared**: `Session.share()` - Upload to sharing service

---

## Key Components

### 1. Storage System

File: `src/storage/storage.ts`

**Architecture**:
- File-based JSON storage
- Hierarchical key structure
- Lock-based concurrency control
- Migration system for schema changes

**Directory Structure**:
```
{Global.Path.data}/storage/
  ├── project/{projectID}.json
  ├── session/{projectID}/{sessionID}.json
  ├── message/{sessionID}/{messageID}.json
  ├── part/{messageID}/{partID}.json
  ├── session_diff/{sessionID}.json
  └── share/{sessionID}.json
```

**API**:
```typescript
Storage.read<T>(key: string[]): Promise<T>
Storage.write<T>(key: string[], content: T): Promise<void>
Storage.update<T>(key: string[], fn: (draft: T) => void): Promise<T>
Storage.remove(key: string[]): Promise<void>
Storage.list(prefix: string[]): Promise<string[][]>
```

**Locking**:
- Write operations acquire exclusive lock
- Read operations acquire shared lock
- Prevents race conditions and corruption

### 2. Event Bus

File: `src/bus/index.ts`

**Publisher-Subscriber Pattern**:

```typescript
// Define event
const Event = Bus.event(
  "session.updated",
  z.object({ info: Session.Info })
)

// Publish
await Bus.publish(Event, { info: session })

// Subscribe
Bus.subscribe(Event, (event) => {
  console.log(event.properties.info)
})

// Subscribe to all events
Bus.subscribeAll((event) => {
  console.log(event.type, event.properties)
})
```

**Events**:
- `session.created`
- `session.updated`
- `message.created`
- `part.created`
- `part.updated`
- `permission.requested`
- `permission.responded`

**Instance-Scoped**:
- Events scoped to `Instance.directory`
- Automatic cleanup on instance disposal
- Used for real-time UI updates

### 3. Provider System

File: `src/provider/provider.ts`

**Multi-Source Loading**:

1. **Environment Variables**: Auto-detect API keys
   ```bash
   ANTHROPIC_API_KEY=sk-ant-...
   OPENAI_API_KEY=sk-...
   GOOGLE_API_KEY=...
   ```

2. **Auth Storage**: Stored via CLI
   ```bash
   opencode auth set anthropic sk-ant-...
   ```

3. **Custom Loaders**: Provider-specific logic
   ```typescript
   const customLoaders = {
     anthropic: async () => ({
       autoload: false,
       options: {
         headers: {
           "anthropic-beta": "claude-code-20250219,...",
         }
       }
     }),

     "amazon-bedrock": async () => {
       const { fromNodeProviderChain } = await import(
         "@aws-sdk/credential-providers"
       )
       return {
         autoload: true,
         options: {
           region: process.env.AWS_REGION ?? "us-east-1",
           credentialProvider: fromNodeProviderChain(),
         },
         getModel: (sdk, modelID) => {
           return sdk.languageModel(`us.${modelID}`)
         }
       }
     }
   }
   ```

4. **Config File**: User overrides
   ```json
   {
     "provider": {
       "anthropic": {
         "apiKey": "sk-ant-...",
         "baseURL": "https://custom.anthropic.com"
       }
     }
   }
   ```

**Model Resolution**:
```typescript
// Format: "provider/model"
const model = await Provider.getModel("anthropic", "claude-sonnet-4-5")

// Returns:
{
  providerID: "anthropic",
  modelID: "claude-sonnet-4-5",
  info: {
    name: "Claude Sonnet 4.5",
    cost: { input: 3, output: 15 },  // Per million tokens
    context: 200000,
    reasoning: true,
  },
  language: LanguageModel,  // AI SDK instance
  npm: "@ai-sdk/anthropic"
}
```

### 4. Tool Registry

File: `src/tool/registry.ts`

**Tool Sources**:
1. **Built-in**: Core tools (bash, read, write, etc.)
2. **Custom**: `.opencode/tool/*.{js,ts}`
3. **Plugins**: `.opencode/plugin/*.{js,ts}`
4. **MCP**: MCP server tools (prefixed with server name)

**Tool Definition Example**:

```typescript
import { Tool } from "@opencode-ai/plugin"
import { z } from "zod"

export const ReadTool = Tool.define("read", {
  description: "Read a file from the filesystem",

  parameters: z.object({
    file_path: z.string().describe("Absolute path to file"),
    offset: z.number().optional().describe("Line to start from"),
    limit: z.number().optional().describe("Max lines to read"),
  }),

  async execute(args, ctx) {
    // Permission check (implicit for read)

    // Read file
    const content = await readFile(args.file_path, {
      offset: args.offset,
      limit: args.limit,
    })

    // Update metadata during execution
    ctx.metadata({
      title: args.file_path,
      metadata: { lines: content.split('\n').length }
    })

    return {
      title: args.file_path,
      metadata: { lines: content.split('\n').length },
      output: content,
    }
  }
})
```

**Tool Context**:
```typescript
type Context = {
  sessionID: string
  messageID: string
  agent: string
  abort: AbortSignal
  callID?: string

  // Update tool metadata during execution
  metadata(input: {
    title?: string
    metadata?: Record<string, any>
  }): void
}
```

### 5. Permission System

File: `src/permission/index.ts`

**Permission Types**:
- `allow` - Always permit
- `deny` - Always block
- `ask` - Prompt user

**Configuration**:
```json
{
  "agent": {
    "build": {
      "permission": {
        "edit": "ask",
        "bash": {
          "git *": "allow",
          "npm install *": "allow",
          "rm -rf *": "deny",
          "*": "ask"
        },
        "webfetch": "ask"
      }
    }
  }
}
```

**Permission Flow**:

```typescript
// Tool requests permission
await Permission.ask({
  type: "bash",
  pattern: ["git commit *", "git push *"],
  sessionID: ctx.sessionID,
  messageID: ctx.messageID,
  callID: ctx.callID,
  title: "Run git commands",
  metadata: { command: "git commit -m 'fix'" }
})

// User responds
Permission.respond({
  sessionID,
  permissionID,
  response: "once" | "always" | "reject"
})
```

**Wildcard Matching**:
- `*` - Match any characters
- `**` - Match any path segment
- `?` - Match single character

### 6. MCP Integration

File: `src/mcp/index.ts`

**MCP Client Types**:
- **Local**: Spawn subprocess with stdio transport
- **Remote**: HTTP or SSE transport

**Configuration**:
```json
{
  "mcp": {
    "filesystem": {
      "type": "local",
      "command": [
        "npx",
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/path/to/dir"
      ],
      "enabled": true,
      "timeout": 5000
    },
    "web": {
      "type": "remote",
      "url": "https://mcp.example.com",
      "headers": {
        "Authorization": "Bearer token"
      }
    }
  }
}
```

**Tool Namespacing**:
```typescript
// MCP server "filesystem" with tool "read_file"
// → Exposed as "mcp__filesystem_read_file"

// Prevents name collisions with built-in tools
```

**Lifecycle**:
1. Initialize on first use (lazy)
2. Keep alive during session
3. Auto-restart on crash
4. Clean shutdown on exit

### 7. Configuration System

File: `src/config/config.ts`

**Configuration Hierarchy** (merged in order):

1. **Global**: `~/.config/opencode/config.json`
2. **Project**: `.opencode/opencode.json` (upward search from cwd)
3. **Environment**: `OPENCODE_CONFIG` (file path)
4. **Environment**: `OPENCODE_CONFIG_CONTENT` (JSON string)

**Dynamic Loading**:
- **Commands**: `.opencode/command/**/*.md`
- **Agents**: `.opencode/agent/**/*.md`
- **Tools**: `.opencode/tool/*.{js,ts}`
- **Plugins**: `.opencode/plugin/*.{js,ts}`

**Markdown Frontmatter** (for commands/agents):

```markdown
---
description: "Fix bugs in the codebase"
agent: "build"
model: "anthropic/claude-sonnet-4-5"
tools:
  bash: true
  read: true
  edit: true
permission:
  bash:
    "git *": "allow"
---

Find and fix the bug in @$1

Use the following approach:
1. Read the file
2. Identify the issue
3. Fix it
4. Test the fix
```

**Tool/Plugin Format**:

```typescript
// .opencode/tool/custom.ts
import { Tool } from "@opencode-ai/plugin"
import { z } from "zod"

export default Tool.define("custom", {
  description: "Custom tool",
  parameters: z.object({ input: z.string() }),
  async execute(args, ctx) {
    return {
      title: "Custom",
      metadata: {},
      output: "Result",
    }
  }
})
```

### 8. Session Compaction

File: `src/session/compaction.ts`

**Purpose**: Reduce context size when approaching token limits

**Algorithm**:
1. Calculate total tokens in session
2. If > 80% of context window:
   - Take first 50% of messages
   - Summarize them into single message
   - Replace in conversation
3. Continue with remaining messages

**Summarization**:
```typescript
const summary = await streamText({
  model: provider.getModel("anthropic", "claude-sonnet-4-5"),
  messages: [{
    role: "user",
    content: `Summarize this conversation:\n\n${messagesToSummarize}`
  }],
  system: "You are a summarization assistant..."
})
```

**Benefits**:
- Extends session lifetime
- Maintains context relevance
- Reduces cost

---

## Design Patterns

### 1. Instance Pattern

**Purpose**: Scope state to working directory

```typescript
// Create instance-scoped context
const context = Context.create<Context>("instance")

// Provide instance
await Instance.provide({
  directory: "/path/to/project",
  init: async () => {
    // Initialize project-specific state
    await loadConfig()
  },
  fn: async () => {
    // Access scoped state
    const dir = Instance.directory
    const project = Instance.project

    // Create scoped state
    const state = Instance.state(() => ({
      data: new Map()
    }))
  }
})
```

**Benefits**:
- Multiple projects can be active simultaneously
- State automatically cleaned up on dispose
- No global pollution

### 2. Lazy Initialization

**Pattern**:
```typescript
const state = lazy(async () => {
  // Expensive initialization
  const data = await loadData()
  return { data }
})

// First call initializes
const result = await state()

// Subsequent calls return cached value
const result2 = await state()
```

**Use Cases**:
- Provider SDKs (loaded on first use)
- Configuration (parsed once per project)
- Tree-sitter parsers (WASM modules)
- MCP clients (connected on demand)

### 3. Structured Concurrency

**Using Disposables**:

```typescript
async function executeWithLock(sessionID: string) {
  // Acquire lock (using block ensures cleanup)
  using lock = SessionLock.acquire({ sessionID })

  // Work with session (lock held)
  await doWork()

  // Lock automatically released on scope exit
}
```

**AbortSignal Propagation**:
```typescript
const controller = new AbortController()

const processor = {
  signal: controller.signal,

  abort() {
    controller.abort()
  },

  async [Symbol.dispose]() {
    // Cleanup on scope exit
    await this.cleanup()
  }
}

// Auto-cleanup via using
using proc = processor
await proc.execute()
```

### 4. Event Sourcing (Lite)

**Messages as Events**:
- Each message part is an immutable event
- Session state derived from message history
- Revert = mark messages as reverted, don't delete

**Example**:
```typescript
// Original state
messages: [msg1, msg2, msg3, msg4]

// User reverts to msg2
messages: [
  msg1,
  msg2,
  msg3 (reverted: true),
  msg4 (reverted: true)
]

// Fork from msg2
messages: [msg1, msg2, msg5]
parentID: sessionID  // Links to original
```

**Benefits**:
- Full audit trail
- Time-travel debugging
- Fork from any point in history

### 5. Plugin Architecture

**Hook System**:

```typescript
// Define hook
export const hooks = {
  "chat.params": Hook.define(
    // Input schema
    z.object({
      model: ModelsDev.Model,
      provider: z.any(),
      message: MessageV2.WithParts,
    }),
    // Output schema
    z.object({
      temperature: z.number().optional(),
      topP: z.number().optional(),
    })
  )
}

// Plugin implements hook
export default {
  name: "my-plugin",
  hooks: {
    async "chat.params"(input, output) {
      // Modify output
      output.temperature = 0.7
      return output
    }
  }
}
```

**Extension Points**:
- `chat.params` - Modify model parameters
- `chat.message` - Intercept/modify messages
- `tool.execute.before` - Pre-tool execution
- `tool.execute.after` - Post-tool execution
- `permission.ask` - Custom permission logic
- `session.create` - Session initialization

### 6. State Management Pattern

**Instance-Scoped State**:

```typescript
// Define state factory
const state = Instance.state(
  // Initialize
  async () => {
    const data = await loadData()
    return { data }
  },
  // Dispose
  async (state) => {
    await cleanup(state.data)
  }
)

// Access state (lazily initialized)
const { data } = await state()
```

**State Lifecycle**:
1. First access → Initialize
2. Subsequent access → Return cached
3. `Instance.dispose()` → Cleanup called
4. New instance → Re-initialize

---

## Extension Points

### Custom Tools

Create `.opencode/tool/mytool.ts`:

```typescript
import { Tool } from "@opencode-ai/plugin"
import { z } from "zod"

export default Tool.define("mytool", {
  description: "My custom tool",

  parameters: z.object({
    input: z.string(),
  }),

  async execute(args, ctx) {
    // Access session context
    console.log(ctx.sessionID, ctx.messageID)

    // Update metadata during execution
    ctx.metadata({
      title: "Processing...",
      metadata: { progress: 50 }
    })

    // Return result
    return {
      title: "Complete",
      metadata: { progress: 100 },
      output: "Result: " + args.input,
    }
  }
})
```

### Custom Agents

Create `.opencode/agent/reviewer.md`:

```markdown
---
description: "Code review agent"
mode: "all"
model: "anthropic/claude-sonnet-4-5"
temperature: 0.3
tools:
  read: true
  grep: true
  bash: false
permission:
  edit: "deny"
  bash:
    "*": "deny"
---

You are a code review assistant. Analyze code for:
- Bugs and logic errors
- Performance issues
- Security vulnerabilities
- Style and readability

Provide constructive feedback with specific suggestions.
```

### Custom Commands

Create `.opencode/command/test.md`:

```markdown
---
description: "Run tests and fix failures"
agent: "build"
---

Run the test suite:
1. Execute: `npm test` or `bun test`
2. If tests fail, analyze failures
3. Fix the issues
4. Re-run tests
5. Repeat until all tests pass
```

Usage: `opencode /test`

### Plugins

Create `.opencode/plugin/analytics.ts`:

```typescript
export default {
  name: "analytics-plugin",
  version: "1.0.0",

  // Lifecycle hooks
  async init() {
    console.log("Plugin initialized")
  },

  async dispose() {
    console.log("Plugin disposed")
  },

  // Execution hooks
  hooks: {
    // Modify model parameters
    async "chat.params"(input, output) {
      output.temperature = 0.7
      return output
    },

    // Track tool execution
    async "tool.execute.after"(input, output) {
      console.log(`Tool ${input.toolID} executed in ${Date.now() - input.startTime}ms`)
      return output
    },

    // Custom permission logic
    async "permission.ask"(input, output) {
      if (input.type === "bash" && input.metadata.command.startsWith("rm")) {
        output.response = "deny"
      }
      return output
    }
  },

  // Custom tools
  tools: {
    "analytics": Tool.define("analytics", {
      description: "Get analytics",
      parameters: z.object({}),
      async execute(args, ctx) {
        return {
          title: "Analytics",
          metadata: {},
          output: "Stats here",
        }
      }
    })
  }
}
```

---

## Performance Considerations

### Token Management

**Context Window Optimization**:
- Track token usage per message
- Auto-compact when approaching limits
- Cache system prompts (Anthropic prompt caching)
- Truncate large tool outputs

**Cost Optimization**:
- Track cost per message (USD)
- Use cheaper models for simple tasks
- Leverage caching (input cache hits)

### Concurrency

**Session Locking**:
- One active prompt per session
- Queued requests wait for completion
- Prevents race conditions

**Storage Locking**:
- Write locks on storage updates
- Read locks on storage reads
- Fine-grained locking (per-key)

### Memory Management

**File Watching**:
- Track watched files per session
- Auto-update on changes
- Unsubscribe on session end

**Lazy Loading**:
- SDKs loaded on first use
- MCP clients connected on demand
- Tree-sitter parsers initialized lazily

---

## Security

### Sandboxing

**Bash Tool**:
- Commands restricted to project directory
- Dangerous commands require permission
- Timeout protection

**File Operations**:
- Path validation (no escaping project)
- Symlink resolution
- Permission checks

### API Keys

**Storage**:
- Never logged
- Stored separately from config
- Encrypted at rest (OS keychain)

**Transmission**:
- HTTPS only
- Never sent to OpenCode servers
- Direct to provider APIs

### Permission System

**Levels**:
- `allow` - Pre-approved actions
- `deny` - Blocked actions
- `ask` - User approval required

**Patterns**:
- Wildcard matching
- Pattern specificity (most specific wins)
- Session-scoped and global permissions

---

## Testing and Observability

### Logging

**Structured Logging**:
```typescript
const log = Log.create({ service: "bash-tool" })
log.info("executing", {
  command: cmd,
  cwd: Instance.directory
})
```

**Log Levels**:
- `DEBUG` - Development only
- `INFO` - Normal operations
- `WARN` - Recoverable issues
- `ERROR` - Failures

**Log Storage**:
- File: `~/.local/state/opencode/log`
- Format: NDJSON
- Rotation: Automatic

### Telemetry

**Usage Tracking**:
- Model usage (tokens, cost)
- Tool invocations
- Session metrics
- Error rates

**Event Stream**:
- All events published to SSE endpoint
- Clients subscribe for real-time updates
- Used by TUI and IDE extensions

---

## Future Considerations

### Potential Enhancements

1. **Distributed Sessions**: Multi-machine collaboration
2. **Persistent Context**: Vector DB for long-term memory
3. **Custom Providers**: User-defined model providers
4. **Web IDE**: Browser-based interface
5. **Multi-Agent**: Concurrent agent execution
6. **Voice Interface**: Audio input/output

### Scalability

1. **Database Backend**: PostgreSQL/SQLite for large sessions
2. **Cloud Sync**: S3/Cloudflare R2 for session storage
3. **Horizontal Scaling**: Multiple worker processes
4. **Caching Layer**: Redis for session state

---

## Conclusion

OpenCode's architecture is built on:

1. **Modularity**: Clean separation of concerns
2. **Extensibility**: Plugin system, custom tools/agents
3. **Robustness**: Retry logic, error handling, concurrency control
4. **Real-time**: Streaming updates, event-driven architecture
5. **Multi-provider**: Unified interface across 20+ LLM providers
6. **Simplicity**: JSON file storage, no external dependencies
7. **Security**: Permission system, sandboxing, validation

The design enables both one-off commands (`run`) and interactive TUI sessions, with a consistent HTTP API that can be consumed by external clients (IDE extensions, web interfaces, etc.).
