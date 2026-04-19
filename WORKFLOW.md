# Claw Code Workflow

## Overview

Claw Code is a Rust-based CLI agent harness that provides an AI-powered coding assistant. This document explains how the system works from end to end.

## System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         User Interface Layer                         │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────┐               │
│  │ Interactive │  │ One-shot     │  │ JSON Output  │               │
│  │ REPL        │  │ Prompt       │  │ (Automation) │               │
│  │ (rustyline) │  │ (CLI)        │  │              │               │
│  └─────────────┘  └──────────────┘  └──────────────┘               │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         CLI Entry Point                              │
│                    (rusty-claude-cli crate)                          │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │ Argument Parsing & Configuration Loading                      │   │
│  │ - Model selection (--model, aliases)                         │   │
│  │ - Permission modes                                           │   │
│  │ - Session resume                                             │   │
│  │ - Output format                                              │   │
│  └──────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         Runtime Layer                                │
│                       (runtime crate)                                │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │ ConversationRuntime                                           │   │
│  │ - Session management & persistence                           │   │
│  │ - Config file hierarchy resolution                           │   │
│  │ - Permission policy enforcement                              │   │
│  │ - MCP client lifecycle                                       │   │
│  │ - System prompt assembly                                     │   │
│  │ - Usage tracking                                             │   │
│  └──────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
                                │
                ┌───────────────┼───────────────┐
                │               │               │
                ▼               ▼               ▼
┌───────────────────┐ ┌───────────────────┐ ┌───────────────────────┐
│   Provider Layer  │ │    Tools Layer    │ │   Commands Layer      │
│    (api crate)    │ │   (tools crate)   │ │  (commands crate)     │
│                   │ │                   │ │                       │
│ ┌───────────────┐ │ │ ┌───────────────┐ │ │ ┌─────────────────┐   │
│ │Anthropic API  │ │ │ │ Bash          │ │ │ │ Slash commands  │   │
│ │(sk-ant-* key) │ │ │ │ ReadFile      │ │ │ │ Help rendering  │   │
│ └───────────────┘ │ │ │ WriteFile     │ │ │ └─────────────────┘   │
│ ┌───────────────┐ │ │ │ EditFile      │ │ │                       │
│ │xAI API        │ │ │ │ GlobSearch    │ │ │                       │
│ │(grok models)  │ │ │ │ GrepSearch    │ │ │                       │
│ └───────────────┘ │ │ │ WebSearch     │ │ │                       │
│ ┌───────────────┐ │ │ │ WebFetch      │ │ │                       │
│ │OpenAI-compat  │ │ │ │ Agent/Subagent│ │ │                       │
│ │(GPT, Ollama,  │ │ │ │ TodoWrite     │ │ │                       │
│ │ OpenRouter)   │ │ │ │ NotebookEdit  │ │ │                       │
│ └───────────────┘ │ │ │ Skill tools   │ │ │                       │
│ ┌───────────────┐ │ │ │ ToolSearch    │ │ │                       │
│ │DashScope      │ │ │ │ Plugin tools  │ │ │                       │
│ │(Qwen models)  │ │ │ └───────────────┘ │ │                       │
│ └───────────────┘ │ └───────────────────┘ │                       │
│ ┌───────────────┐ │                       │                       │
│ │Mock Service   │ │                       │                       │
│ │(for testing)  │ │                       │                       │
│ └───────────────┘ │                       │                       │
└───────────────────┘ └───────────────────┘ └───────────────────────┘
```

## Request Flow

### 1. Initialization Phase

```
User starts claw
    │
    ▼
Load configuration (in order):
    1. ~/.claw.json
    2. ~/.config/claw/settings.json
    3. <repo>/.claw.json
    4. <repo>/.claw/settings.json
    5. <repo>/.claw/settings.local.json
    │
    ▼
Resolve credentials:
    ├── ANTHROPIC_API_KEY (sk-ant-*) → Anthropic direct
    ├── ANTHROPIC_AUTH_TOKEN (Bearer) → Anthropic OAuth/proxy
    ├── OPENAI_API_KEY + OPENAI_BASE_URL → OpenAI-compatible
    ├── XAI_API_KEY + XAI_BASE_URL → xAI (Grok)
    └── DASHSCOPE_API_KEY → DashScope (Qwen)
    │
    ▼
Select provider based on:
    1. Model name prefix (claude→, grok→, openai/, qwen/)
    2. Available credentials
    3. Default to Anthropic
    │
    ▼
Initialize HTTP client with proxy support:
    - HTTPS_PROXY / HTTP_PROXY
    - NO_PROXY
    - Or proxy_url config field
```

### 2. Session Bootstrap

```
Create/load session
    │
    ├── New session: Generate session ID
    └── Resume: Load from .claw/sessions/<id>.jsonl
    │
    ▼
Build system prompt:
    ├── CLAUDE.md (project memory)
    ├── Repository context
    ├── Git state
    ├── Available tools
    └── Permission constraints
    │
    ▼
Initialize tool pool:
    ├── Built-in tools (bash, read, write, etc.)
    ├── MCP servers
    ├── Plugin tools
    └── Skills (.claw/skills/ or .codex/skills/)
    │
    ▼
Ready for user input
```

### 3. Turn Execution Loop

```
┌─────────────────────────────────────────────────────────────┐
│                    Turn Loop                                 │
└─────────────────────────────────────────────────────────────┘
         │
         ▼
User submits prompt (REPL or CLI argument)
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│ Step 1: Send to Provider                                    │
│ - Assemble request with:                                   │
│   * System prompt                                          │
│   * Conversation history                                   │
│   * User message                                           │
│   * Tool definitions                                       │
│ - Apply model-specific parameters                          │
│   (temperature, max_tokens, context window)                │
│ - Strip unsupported params for reasoning models            │
└─────────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│ Step 2: Stream Response                                      │
│ - Receive SSE stream from provider                         │
│ - Parse chunks:                                            │
│   * Content blocks (text, tool_use)                        │
│   * Usage statistics                                       │
│   * Stop reasons                                           │
│ - Render to terminal in real-time                          │
│ - Accumulate response for history                          │
└─────────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│ Step 3: Handle Tool Calls                                   │
│ If response contains tool_use:                             │
│                                                            │
│   For each tool call:                                      │
│   ├── Check permissions                                    │
│   │   ├── read-only: allow read operations                │
│   │   ├── workspace-write: allow writes in repo           │
│   │   └── danger-full-access: no restrictions             │
│   │                                                        │
│   ├── Execute tool                                         │
│   │   ├── Bash: Run shell command                         │
│   │   ├── ReadFile: Load file content                     │
│   │   ├── WriteFile: Create/update file                   │
│   │   ├── EditFile: Apply diff/patch                      │
│   │   ├── GlobSearch: Find files by pattern               │
│   │   ├── GrepSearch: Search file contents                │
│   │   ├── WebSearch: Query web                            │
│   │   ├── WebFetch: Fetch URL content                     │
│   │   ├── Agent: Spawn sub-agent                          │
│   │   └── ... (other tools)                               │
│   │                                                        │
│   └── Capture result                                       │
│       ├── Success: output/content                         │
│       └── Error: error message                            │
│                                                            │
│   Append tool result to conversation                       │
└─────────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│ Step 4: Continue or Complete                                │
│ If more tool calls needed:                                 │
│   └── Return to Step 1 (multi-turn loop)                  │
│                                                            │
│ If complete:                                               │
│   ├── Persist session to disk                             │
│   ├── Update usage statistics                             │
│   └── Return to user                                      │
└─────────────────────────────────────────────────────────────┘
```

### 4. Tool Execution Details

```
Tool Call Received
    │
    ▼
Permission Check
    │
    ├── Allowed? ──No──► Return permission denied error
    │
    Yes
    │
    ▼
Execute Tool Implementation
    │
    ├── Bash Tool:
    │   └── Spawn subprocess → Capture stdout/stderr → Return
    │
    ├── ReadFile Tool:
    │   └── Open file → Read content → Return
    │
    ├── WriteFile Tool:
    │   └── Validate path → Write content → Confirm
    │
    ├── EditFile Tool:
    │   └── Read → Apply patch/diff → Validate → Write
    │
    ├── GlobSearch Tool:
    │   └── Pattern match filesystem → Return file list
    │
    ├── GrepSearch Tool:
    │   └── Search content → Chunk results → Return matches
    │
    ├── WebSearch/WebFetch:
    │   └── HTTP request → Parse response → Return content
    │
    ├── Agent/Subagent Tool:
    │   └── Spawn child runtime → Delegate task → Collect result
    │
    └── Plugin/Skill Tools:
        └── Load plugin definition → Execute → Return
    │
    ▼
Format Result
    │
    ▼
Append to Conversation History
```

## Component Interactions

### Crate Dependency Graph

```
rusty-claude-cli (main binary)
    │
    ├── runtime
    │   ├── api
    │   ├── tools
    │   ├── commands
    │   └── plugins
    │
    ├── api (provider clients)
    │   └── reqwest (HTTP client)
    │
    ├── tools (tool implementations)
    │   ├── runtime (for permission checks)
    │   └── plugins (for plugin tools)
    │
    ├── commands (slash commands)
    │   └── runtime (for context)
    │
    ├── plugins (plugin management)
    │   └── runtime (for integration)
    │
    └── telemetry (optional tracing)
```

### Configuration Resolution

```
┌─────────────────────────────────────────────────────────────┐
│              Configuration Merge Order                       │
│                                                              │
│  Base: ~/.claw.json                                         │
│   ↓ (override)                                               │
│  User: ~/.config/claw/settings.json                         │
│   ↓ (override)                                               │
│  Repo: <repo>/.claw.json                                    │
│   ↓ (override)                                               │
│  Repo: <repo>/.claw/settings.json                           │
│   ↓ (override)                                               │
│  Local: <repo>/.claw/settings.local.json (gitignored)       │
│                                                              │
│  Final merged config used at runtime                        │
└─────────────────────────────────────────────────────────────┘
```

### Session Persistence

```
Session Lifecycle:
    │
    ├── Start: Create session ID (timestamp + random)
    │
    ├── During turn:
    │   └── Append messages to in-memory buffer
    │
    ├── After each turn:
    │   └── Persist to .claw/sessions/<id>.jsonl
    │       Format: JSON Lines (one message per line)
    │
    ├── Resume (--resume flag):
    │   └── Load JSONL → Reconstruct conversation state
    │
    └── Export (/export command):
        └── Convert to Markdown or other formats
```

## Key Workflows

### Workflow 1: First-Time Setup

```
1. Clone repository
   git clone https://github.com/ultraworkers/claw-code
   cd claw-code/rust

2. Build workspace
   cargo build --workspace

3. Set API key
   export ANTHROPIC_API_KEY="sk-ant-..."

4. Run health check
   ./target/debug/claw
   /doctor

5. Start using
   ./target/debug/claw prompt "explain this codebase"
```

### Workflow 2: Interactive Development Session

```
1. Start REPL
   ./target/debug/claw --model sonnet

2. Ask question
   > "What does the runtime crate do?"

3. Review tool calls
   [claw reads files, searches code]

4. Provide follow-up
   > "Now show me how to add a new tool"

5. Continue conversation
   > "Create a skeleton implementation"

6. Review changes
   /diff

7. Commit if satisfied
   /commit "Add new tool skeleton"

8. Session auto-saved to .claw/sessions/
```

### Workflow 3: Automated Scripting

```
1. Use JSON output mode
   ./target/debug/claw \
     --output-format json \
     prompt "list all Rust files"

2. Parse JSON output in script
   jq '.tool_calls[] | select(.name == "GlobSearch")'

3. Chain commands
   ./target/debug/claw \
     --resume latest \
     /status /cost /usage
```

### Workflow 4: Mock Testing

```
1. Start mock service
   cargo run -p mock-anthropic-service -- --bind 127.0.0.1:0

2. Run parity harness
   ./scripts/run_mock_parity_harness.sh

3. Tests verify:
   - Streaming text
   - File read/write roundtrips
   - Grep chunk assembly
   - Permission prompts
   - Multi-tool turns
   - Plugin tool execution
```

## Permission System

```
Permission Modes:
    │
    ├── read-only
    │   └── Allow: ReadFile, GlobSearch, GrepSearch
    │       Deny: WriteFile, EditFile, Bash (write ops)
    │
    ├── workspace-write
    │   └── Allow: All file ops within repo
    │       Deny: System-level bash, outside writes
    │
    └── danger-full-access
        └── Allow: All operations (use with caution)

Permission Flow:
    Tool Call → Check Mode → Allow/Deny → Execute or Error
```

## Error Handling

```
Error Types:
    │
    ├── Authentication Errors (401)
    │   ├── Missing credentials → Prompt user
    │   ├── Invalid API key → Show setup instructions
    │   └── Wrong credential type → Suggest env var swap
    │
    ├── Rate Limit Errors (429)
    │   └── Backoff and retry or inform user
    │
    ├── Context Window Exceeded
    │   └── Suggest /compact or new session
    │
    ├── Tool Execution Errors
    │   ├── Permission denied → Explain restriction
    │   ├── File not found → Suggest alternatives
    │   └── Command failed → Show stderr
    │
    └── Network Errors
        ├── Proxy misconfiguration → Check env vars
        └── Connection timeout → Retry or fail gracefully
```

## Summary

Claw Code operates as a multi-layered system:

1. **CLI Layer**: User interaction via REPL or one-shot commands
2. **Runtime Layer**: Session management, config, permissions
3. **Provider Layer**: LLM API communication (Anthropic, xAI, OpenAI-compatible)
4. **Tools Layer**: Execution of file ops, shell commands, web access
5. **Commands Layer**: Slash commands for meta-operations

The system follows a request-response loop where user prompts are sent to an LLM, which may request tool executions, whose results are fed back until a final response is produced. All interactions are persisted for session continuity.
