# mnehmos.synch.mcp - Knowledge Base Document

## Quick Reference

| Property | Value |
|----------|-------|
| **Repository** | https://github.com/Mnehmos/mnehmos.synch.mcp |
| **NPM Package** | [mnehmos-synch-mcp](https://www.npmjs.com/package/mnehmos-synch-mcp) |
| **Primary Language** | TypeScript |
| **Project Type** | MCP Server |
| **Version** | 1.0.0 |
| **Status** | Active (Published to NPM) |
| **Last Updated** | 2025-01-10 |

## Overview

mnehmos.synch.mcp is a Model Context Protocol (MCP) server that provides a global memory bank for AI agents, enabling persistent context synchronization across sessions and projects. It allows agents to store and retrieve active context, index files for fast lookup, navigate folder structures as spatial maps, track bugs, manage concurrent resource access through locks, and coordinate agent-to-agent handoffs through an event system.

## Architecture

### System Design

This is an MCP server built using the @modelcontextprotocol/sdk that exposes 21 tools for agent memory management. The server uses a dual-storage architecture: SQLite for structured data with fast queries, and Markdown files for human-readable fallback and agent handoff documentation. The server communicates via stdio transport and supports concurrent agent access through a file-based lock manager with queuing.

### Key Components

| Component | Purpose | Location |
|-----------|---------|----------|
| MCP Server | Main entry point, tool definitions, and request handlers | `src/index.ts` |
| AgentSynchStorage | SQLite storage engine with MD dual-write for context, files, bugs, and events | `src/storage.ts` |
| LockManager | Concurrent resource access coordination with file-based persistence | `src/lock-manager.ts` |
| Utilities | Shared functions (sanitizeId, generateId) used across modules | `src/utils.ts` |
| Package Config | Dependencies and build scripts | `package.json` |
| TypeScript Config | Compiler settings (ES2022, ESNext modules, strict mode) | `tsconfig.json` |
| Storage Tests | Unit tests for storage operations (13 tests) | `src/storage.test.ts` |
| Lock Manager Tests | Unit tests for lock acquisition and queueing (9 tests) | `src/lock-manager.test.ts` |
| Utility Tests | Unit tests for shared utility functions (10 tests) | `src/utils.test.ts` |

### Data Flow

```
User/Agent → MCP Client → stdio → MCP Server → Tool Handler → Storage/LockManager → SQLite DB + MD Files → Response → Agent
```

For context events:
```
Agent → emit_context_event → Storage → SQLite events table + MD file → Active Context Update → Next Agent reads via get_active_context
```

For concurrent access:
```
Agent A → acquire_lock → LockManager → Lock granted → Resource operations → release_lock → Queue processed → Agent B gets lock
```

## API Surface

### Public Interfaces

#### Tool: `get_active_context`
- **Purpose**: Retrieve the current working state (summary, focus, task graph) for a project
- **Parameters**:
  - `project_id` (string): Project identifier (use "global" for cross-project context)
- **Returns**: ActiveContext object with summary, lastUpdated, focus, and taskGraph, or null if no context exists

#### Tool: `set_active_context`
- **Purpose**: Persist the current working state for a project so agents can resume later
- **Parameters**:
  - `project_id` (string): Project identifier
  - `summary` (string): Summary of current state
  - `focus` (string, optional): Current focus area (e.g., file path or feature)
- **Returns**: Confirmation message

#### Tool: `file_to_cabinet`
- **Purpose**: Index a file with summary and metadata for fast future retrieval without re-reading
- **Parameters**:
  - `project_id` (string): Project identifier
  - `file_path` (string): Original file path
  - `summary` (string): Brief summary of file purpose
  - `key_exports` (array of strings, optional): Key exports/functions in the file
  - `dependencies` (array of strings, optional): Files this imports from
- **Returns**: Confirmation message

#### Tool: `get_from_cabinet`
- **Purpose**: Retrieve previously indexed file information from the filing cabinet
- **Parameters**:
  - `project_id` (string): Project identifier
  - `file_path` (string): Original file path
- **Returns**: FilingCabinetEntry with summary, keyExports, dependencies, indexedAt

#### Tool: `search_memory`
- **Purpose**: Search across all indexed file summaries and paths in the memory bank
- **Parameters**:
  - `query` (string): Search query (matched against summaries and file paths)
  - `project_id` (string, optional): Project to search in (omit for global search)
- **Returns**: Array of SearchResult objects with path, projectId, summary, matchScore (limit 10)

#### Tool: `list_projects`
- **Purpose**: List all projects that have active contexts in the memory bank
- **Parameters**: None
- **Returns**: Array of project IDs

#### Tool: `get_spatial_map`
- **Purpose**: Get the "PC as Rooms" spatial map showing folder structure and connections
- **Parameters**:
  - `project_id` (string): Project identifier
- **Returns**: SpatialMap object with rooms dictionary

#### Tool: `add_room`
- **Purpose**: Add a folder as a "room" to the spatial map with description and depth
- **Parameters**:
  - `project_id` (string): Project identifier
  - `path` (string): Folder path
  - `description` (string): Description of this folder
  - `depth` (number): Folder depth from project root
  - `key_items` (array of strings, optional): Important files in this folder
- **Returns**: Confirmation message

#### Tool: `link_rooms`
- **Purpose**: Connect two rooms in the spatial map (bidirectional link for navigation)
- **Parameters**:
  - `project_id` (string): Project identifier
  - `room_a` (string): First room path
  - `room_b` (string): Second room path
- **Returns**: Confirmation message

#### Tool: `log_bug`
- **Purpose**: Log a bug for the agent to fix later when errors or unexpected behavior occur
- **Parameters**:
  - `project_id` (string): Project identifier
  - `title` (string): Brief bug title
  - `description` (string): Detailed description of the bug
  - `stack_trace` (string, optional): Stack trace if available
  - `file_path` (string, optional): File where bug occurred
  - `line_number` (number, optional): Line number of error
  - `severity` (string): Bug severity (low, medium, high, critical)
- **Returns**: Bug ID and reminder to fix the bug

#### Tool: `get_bugs`
- **Purpose**: Get all bugs for a project to find bugs that need fixing
- **Parameters**:
  - `project_id` (string): Project identifier
  - `status` (string, optional): Filter by status (open, in_progress, resolved)
- **Returns**: Array of BugEntry objects with id, title, description, severity, status, timestamps

#### Tool: `resolve_bug`
- **Purpose**: Mark a bug as resolved with a resolution description
- **Parameters**:
  - `project_id` (string): Project identifier
  - `bug_id` (string): Bug ID to resolve
  - `resolution` (string): How the bug was fixed
- **Returns**: Confirmation message

#### Tool: `configure_server`
- **Purpose**: FIRST-RUN SETUP: Configure the Agent Synch server location for future agents
- **Parameters**:
  - `server_path` (string): Absolute path to the Agent Synch MCP server
- **Returns**: Confirmation message

#### Tool: `get_server_info`
- **Purpose**: Get the Agent Synch server configuration (path, version, discovery info)
- **Parameters**: None
- **Returns**: ServerConfig object or first-run warning

#### Tool: `acquire_lock`
- **Purpose**: Acquire a lock on a resource for concurrent agent access coordination
- **Parameters**:
  - `resource_id` (string): Resource to lock (e.g., file path or project ID)
  - `agent_id` (string): Your unique agent identifier
  - `operation` (string): Type of operation (read or write)
  - `timeout_ms` (number, optional): Lock timeout in ms (default: 30000)
- **Returns**: Lock acquired confirmation or timeout error

#### Tool: `release_lock`
- **Purpose**: Release a lock on a resource and process the waiting queue
- **Parameters**:
  - `resource_id` (string): Resource to unlock
  - `agent_id` (string): Your unique agent identifier
- **Returns**: Lock released confirmation or error if not held

#### Tool: `get_lock_status`
- **Purpose**: Check lock status and queue length for a resource
- **Parameters**:
  - `resource_id` (string): Resource to check
- **Returns**: Lock info (agent, operation, expiry) and queue length

#### Tool: `emit_context_event`
- **Purpose**: Emit a context event for agent-to-agent handoff, checkpoint, error, or completion
- **Parameters**:
  - `project_id` (string): Project identifier
  - `agent_id` (string): Your unique agent identifier
  - `event_type` (string): Type of event (handoff, checkpoint, error, complete)
  - `summary` (string): Summary for the next agent
  - `focus` (string, optional): Current focus area
  - `metadata` (object, optional): Additional context data
- **Returns**: Event ID and confirmation (handoff events update active context)

#### Tool: `get_context_events`
- **Purpose**: Get recent context events for a project to understand what previous agents did
- **Parameters**:
  - `project_id` (string): Project identifier
  - `limit` (number, optional): Max events to return (default: 10)
- **Returns**: Array of ContextEvent objects ordered by timestamp (newest first)

### Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `HOME` or `USERPROFILE` | string | (system default) | Base directory for storage, defaults to ~/.agent-synch on Unix or %USERPROFILE%\.agent-synch on Windows |

**MCP Configuration Example** (after `npm install -g mnehmos-synch-mcp`):
```json
{
  "mcpServers": {
    "mnehmos-synch-mcp": {
      "command": "npx",
      "args": ["mnehmos-synch-mcp"]
    }
  }
}
```

## Usage Examples

### Basic Usage

```typescript
// Set active context for resuming work
await client.callTool("set_active_context", {
  project_id: "my-app",
  summary: "Working on authentication module",
  focus: "src/auth/login.ts"
});

// Index a file for fast future retrieval
await client.callTool("file_to_cabinet", {
  project_id: "my-app",
  file_path: "src/auth/login.ts",
  summary: "Login handler with JWT validation",
  key_exports: ["login", "validateToken"]
});

// Search memory across indexed files
await client.callTool("search_memory", {
  query: "authentication",
  project_id: "my-app"
});
```

### Advanced Patterns

```typescript
// Agent handoff workflow
// Agent 1: Complete work and emit handoff event
await client.callTool("emit_context_event", {
  project_id: "my-app",
  agent_id: "agent-1",
  event_type: "handoff",
  summary: "Completed auth module, ready for testing",
  focus: "tests/auth.test.ts",
  metadata: { completedFiles: ["login.ts", "register.ts"] }
});

// Agent 2: Get context from previous agent
const events = await client.callTool("get_context_events", {
  project_id: "my-app",
  limit: 5
});
const activeContext = await client.callTool("get_active_context", {
  project_id: "my-app"
});

// Concurrent access with locks
await client.callTool("acquire_lock", {
  resource_id: "config.json",
  agent_id: "agent-2",
  operation: "write",
  timeout_ms: 30000
});
// ... perform operations ...
await client.callTool("release_lock", {
  resource_id: "config.json",
  agent_id: "agent-2"
});
```

## Dependencies

### Runtime Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| @modelcontextprotocol/sdk | ^1.0.0 | MCP protocol implementation for server and transport |
| better-sqlite3 | ^12.5.0 | Fast synchronous SQLite database for structured storage |

### Development Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| @types/better-sqlite3 | ^7.6.13 | TypeScript type definitions for better-sqlite3 |
| @types/node | ^20.0.0 | TypeScript type definitions for Node.js |
| tsx | ^4.0.0 | TypeScript execution and watch mode for development |
| typescript | ^5.0.0 | TypeScript compiler |
| vitest | ^1.0.0 | Unit testing framework |

## Integration Points

### Works With

| Project | Integration Type | Description |
|---------|-----------------|-------------|
| mnehmos.ooda.mcp | Peer | OODA loop agents can use Agent Synch for persistent context across OODA cycles |
| mnehmos.multi-agent.framework | Peer | Multi-agent systems can coordinate through shared memory and locks |
| Any MCP Client | Consumer | Any MCP-compatible client (Claude Desktop, Cline, etc.) can use these tools |

### External Services

No external services required. All data is stored locally in SQLite and Markdown files.

## Development Guide

### Prerequisites

- Node.js 18.0.0 or higher
- npm (comes with Node.js)

### Setup

```bash
# Clone the repository
git clone https://github.com/Mnehmos/mnehmos.synch.mcp
cd mnehmos.synch.mcp

# Install dependencies
npm install

# Build the project
npm run build
```

### Running Locally

```bash
# Development mode with watch
npm run dev

# Production build
npm run build

# Start the server
npm start
```

### Testing

```bash
# Run tests with watch mode
npm test

# Run tests once
npm run test:run
```

### Building

```bash
# Build for production
npm run build

# Output location
# dist/
```

## Maintenance Notes

### Known Issues

No known issues at this time. The server uses SQLite WAL mode for better concurrency, and lock files are recovered on startup to handle crashes gracefully.

### Future Considerations

1. Add vector embeddings for semantic search across indexed files instead of simple LIKE queries
2. Implement multi-project graph queries to find relationships across projects
3. Add support for binary file metadata storage (images, PDFs, etc.)
4. Create a web UI for visualizing spatial maps and context events
5. Add automatic cleanup of expired locks and old events

### Code Quality

| Metric | Status |
|--------|--------|
| Tests | 32 tests across 3 test files (storage, lock-manager, utils) |
| CI/CD | GitHub Actions for testing (Node 18, 20, 22) and NPM publishing |
| Linting | None configured (would benefit from ESLint) |
| Type Safety | TypeScript strict mode enabled |
| Documentation | JSDoc comments in key functions, README, CHANGELOG |

---

## Appendix: File Structure

```
mnehmos.synch.mcp/
├── .github/
│   └── workflows/
│       ├── ci.yml            # CI workflow: tests on Node 18, 20, 22
│       └── publish.yml       # NPM publish on v* tags with OIDC provenance
├── src/
│   ├── index.ts              # MCP server entry point with tool definitions and handlers
│   ├── storage.ts            # SQLite + MD storage engine for all data operations
│   ├── storage.test.ts       # Unit tests for storage operations (13 tests)
│   ├── lock-manager.ts       # Lock manager for concurrent resource access
│   ├── lock-manager.test.ts  # Unit tests for lock manager (9 tests)
│   ├── utils.ts              # Shared utilities (sanitizeId, generateId)
│   └── utils.test.ts         # Unit tests for utilities (10 tests)
├── dist/                     # Compiled JavaScript output (generated)
├── package.json              # Project dependencies and scripts
├── tsconfig.json             # TypeScript compiler configuration
├── vitest.config.ts          # Vitest test runner configuration
├── mcp-config.json           # Example MCP client configuration
├── README.md                 # User-facing documentation
├── CHANGELOG.md              # Version history (Keep a Changelog format)
├── LICENSE                   # MIT License
└── PROJECT_KNOWLEDGE.md      # This document
```

**Data Storage Structure** (created at runtime):
```
~/.agent-synch/ (or %USERPROFILE%\.agent-synch on Windows)
├── agent_synch.db            # SQLite database with all tables
├── agent_synch.db-wal        # SQLite write-ahead log
├── agent_synch.db-shm        # SQLite shared memory
├── .locks/                   # Lock files for crash recovery
│   └── *.lock
├── global/
│   └── filing_cabinet/
└── projects/
    └── {project_id}/
        ├── active_context.md # Human-readable active context
        ├── filing_cabinet/   # (legacy, now in SQLite)
        └── events/
            └── *.md          # Human-readable event logs
```

---

*Last updated: 2025-01-10 | v1.0.0 Release*
*Source: https://github.com/Mnehmos/mnehmos.synch.mcp*
*NPM: https://www.npmjs.com/package/mnehmos-synch-mcp*
