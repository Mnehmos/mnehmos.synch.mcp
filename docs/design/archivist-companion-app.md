# The Archivist: Companion App Design Document

**Status**: Validated & Approved  
**Version**: 1.0.0  
**Date**: 2025-12-31  
**Author**: Architect Mode  

## Executive Summary

The Archivist is a local companion webapp and background service for `mnehmos.synch.mcp`. Its purpose is to offload the cognitive load of manually filing context to stateful storage by monitoring, sorting, and analyzing LLM traffic in the background—ensuring Agent Synch is always populated with relevant content.

---

## Design Validation

### ✅ Validated Aspects

| Aspect | Validation |
|--------|------------|
| Core Tool Usage | Correctly targets `file_to_cabinet`, `set_active_context`, `log_bug` |
| Background Agent Pattern | Sound approach using local LLM (Ollama/vLLM) |
| MCP Host Requirement | Correct—webapp must be MCP client |
| File-based Event Trigger | Appropriate for cross-process communication |
| Folder Organization | UUID + plain language naming is practical |

### ⚠️ Required Corrections

| Issue | Original Design | Correction |
|-------|-----------------|------------|
| Storage Path | `~/.mnehmos/logs/` | Use `~/.agent-synch/logs/` to align with existing ecosystem |
| Missing Tool | Only uses `set_active_context` | Must also use `emit_context_event` for traceability |
| Lock Management | Not mentioned | Must use `acquire_lock`/`release_lock` to prevent race conditions |
| Query Interface | Write-only | Webapp must expose `search_memory`, `get_from_cabinet`, `get_context_events` |
| Project ID Source | Unspecified | Must derive from session metadata or configurable mapping |

### 🔧 Enhancements Added

1. **Event Emission**: Archivist emits checkpoint events for audit trail
2. **Queue Persistence**: Todo queue persisted to SQLite (survives restarts)
3. **Rate Limiting**: LLM calls throttled to prevent resource exhaustion
4. **Health Monitoring**: Webapp shows Archivist health status

---

## Architecture

### System Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           USER ENVIRONMENT                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────────────────┐ │
│  │   VSCode +   │────▶│   Traffic    │────▶│  ~/.agent-synch/logs/    │ │
│  │  Agent (LLM) │     │   Logger     │     │  ├── inbox/              │ │
│  └──────────────┘     │  (Sidedrain) │     │  └── {project_id}/       │ │
│                       └──────────────┘     │      └── {date}/         │ │
│                                            │          └── {session}/  │ │
│                                            └──────────────────────────┘ │
│                                                         │               │
│                                                         │ FS Event      │
│                                                         ▼               │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                    ARCHIVIST (Background Service)                 │  │
│  ├──────────────────────────────────────────────────────────────────┤  │
│  │  ┌────────────┐   ┌────────────┐   ┌────────────┐                │  │
│  │  │   Event    │──▶│  Content   │──▶│    Tool    │                │  │
│  │  │  Watcher   │   │  Extractor │   │   Caller   │                │  │
│  │  │            │   │ (Local LLM)│   │ (MCP Client)│                │  │
│  │  └────────────┘   └────────────┘   └────────────┘                │  │
│  │       │                                   │                       │  │
│  │       │                                   ▼                       │  │
│  │       │           ┌──────────────────────────────────────────┐   │  │
│  │       │           │           mnehmos.synch.mcp              │   │  │
│  │       │           │  • file_to_cabinet                       │   │  │
│  │       │           │  • set_active_context                    │   │  │
│  │       │           │  • emit_context_event                    │   │  │
│  │       │           │  • log_bug                               │   │  │
│  │       │           │  • acquire_lock / release_lock           │   │  │
│  │       │           └──────────────────────────────────────────┘   │  │
│  │       │                                                          │  │
│  │       └────────────────┐                                         │  │
│  │                        ▼                                         │  │
│  │  ┌─────────────────────────────────────────────────────────┐    │  │
│  │  │              Queue Manager (SQLite)                      │    │  │
│  │  │  • Pending items                                         │    │  │
│  │  │  • Processing status                                     │    │  │
│  │  │  • Retry logic                                           │    │  │
│  │  └─────────────────────────────────────────────────────────┘    │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                    ▲                                    │
│                                    │ HTTP/WebSocket                     │
│                                    ▼                                    │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                    LOCAL WEBAPP (The Interface)                   │  │
│  ├──────────────────────────────────────────────────────────────────┤  │
│  │  • Event Log Viewer (raw + processed)                            │  │
│  │  • Memory Bank Browser (search_memory, get_from_cabinet)         │  │
│  │  • Manual Override Chat (MCP-enabled)                            │  │
│  │  • Health Dashboard (queue status, LLM status)                   │  │
│  │  • Project Configuration                                         │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Component Breakdown

#### 1. Traffic Logger ("Sidedrain")

**Purpose**: Intercepts LLM traffic and persists to filesystem.

**Implementation Options**:
- **Option A**: Proxy server (localhost:8080) between client and LLM API
- **Option B**: VSCode extension that hooks into Cline/Continue traffic
- **Option C**: Custom MCP transport wrapper that logs all traffic

**Recommended**: Option A (Proxy) for broadest compatibility.

**Output Format**:
```
~/.agent-synch/logs/
├── inbox/                           # Unsorted new logs
│   └── {uuid}.jsonl                 # Raw traffic
└── {project_id}/                    # Sorted by project
    └── {YYYY-MM-DD}/                # Sorted by date
        └── {session_uuid}/          # Sorted by session
            ├── traffic.jsonl        # Prompts + responses
            └── metadata.json        # Session metadata
```

**Traffic JSONL Schema**:
```typescript
interface TrafficEntry {
  id: string;                      // UUID v7
  timestamp: string;               // ISO 8601
  direction: 'request' | 'response';
  model: string;                   // e.g., "claude-3-sonnet"
  tokens: {
    prompt?: number;
    completion?: number;
  };
  content: {
    role: 'user' | 'assistant' | 'system';
    text: string;
    tool_calls?: ToolCall[];       // If assistant called tools
    tool_results?: ToolResult[];   // If tool returned results
  };
  metadata: {
    project_id?: string;           // Derived from workspace
    file_context?: string[];       // Files mentioned
    mode?: string;                 // Agent mode (architect, code, etc.)
  };
}
```

#### 2. Event Trigger System

**Mechanism**: File system watcher using `chokidar` (Node.js) or `watchdog` (Python).

**Events**:
| Event | Trigger | Action |
|-------|---------|--------|
| `inbox:new` | New file in inbox/ | Add to queue, attempt sort |
| `session:complete` | Session idle > 5min | Notify Archivist to process |
| `manual:trigger` | User clicks "Process Now" | Force immediate processing |

**Queue Schema** (SQLite):
```sql
CREATE TABLE processing_queue (
  id TEXT PRIMARY KEY,          -- UUID
  file_path TEXT NOT NULL,      -- Path to traffic file
  project_id TEXT,              -- Target project
  status TEXT DEFAULT 'pending', -- pending|processing|completed|failed
  priority INTEGER DEFAULT 0,   -- Higher = more urgent
  attempts INTEGER DEFAULT 0,   -- Retry count
  created_at TEXT NOT NULL,     -- ISO timestamp
  updated_at TEXT NOT NULL,     -- Last status change
  error_message TEXT,           -- If failed
  result_summary TEXT           -- What was extracted
);
```

#### 3. Background Agent ("The Archivist")

**Tech Stack**: Python 3.11+
- **Reasoning**: Strong ML/NLP ecosystem, good MCP client libraries, familiar to most

**Model Options** (in order of preference):
1. **Llama 3 70B** via Ollama - Best balance of capability/speed
2. **Llama 3 8B** via Ollama - Faster, lower resource usage
3. **Mixtral 8x7B** via Ollama - Good alternative
4. **OpenAI GPT-4o-mini** - Fallback if local resources limited

**Processing Pipeline**:

```python
async def process_session(session_path: str, project_id: str):
    """
    Main processing loop for a session's traffic.
    """
    # 1. Acquire lock to prevent race conditions
    await mcp_client.call_tool("acquire_lock", {
        "resource_id": f"project:{project_id}",
        "agent_id": "archivist",
        "operation": "write",
        "timeout_ms": 60000
    })
    
    try:
        # 2. Read and parse traffic
        traffic = read_traffic_file(session_path)
        
        # 3. Extract key information using local LLM
        extraction = await extract_with_llm(traffic)
        
        # 4. Sync to mnehmos.synch.mcp
        for decision in extraction.decisions:
            await mcp_client.call_tool("file_to_cabinet", {
                "project_id": project_id,
                "file_path": decision.file_path,
                "summary": decision.summary,
                "key_exports": decision.exports
            })
        
        if extraction.context_update:
            await mcp_client.call_tool("set_active_context", {
                "project_id": project_id,
                "summary": extraction.context_update.summary,
                "focus": extraction.context_update.focus
            })
        
        for bug in extraction.bugs:
            await mcp_client.call_tool("log_bug", {
                "project_id": project_id,
                "title": bug.title,
                "description": bug.description,
                "severity": bug.severity
            })
        
        # 5. Emit checkpoint event for traceability
        await mcp_client.call_tool("emit_context_event", {
            "project_id": project_id,
            "agent_id": "archivist",
            "event_type": "checkpoint",
            "summary": f"Processed session {session_path}: {len(extraction.decisions)} decisions, {len(extraction.bugs)} bugs",
            "metadata": {
                "session_path": session_path,
                "decisions_count": len(extraction.decisions),
                "bugs_count": len(extraction.bugs)
            }
        })
        
    finally:
        # 6. Always release lock
        await mcp_client.call_tool("release_lock", {
            "resource_id": f"project:{project_id}",
            "agent_id": "archivist"
        })
```

**LLM Extraction Prompt**:
```
You are The Archivist, analyzing LLM conversation traffic to extract persistent context.

Given the following conversation between a user and an AI agent, extract:

1. **Decisions Made** - Any architectural, design, or implementation decisions
   - What file/component does it affect?
   - What was decided?
   - Why? (if stated)

2. **Schema Changes** ("The Law") - Any data model, API, or contract changes
   - What changed?
   - Old vs new (if applicable)

3. **Context Updates** - Current working state to remember
   - What is the agent currently working on?
   - What is the current focus file/area?

4. **Bugs/Issues Found** - Any errors or problems encountered
   - What went wrong?
   - Severity (low/medium/high/critical)

5. **Key Files Modified** - Files that were changed and should be indexed
   - File path
   - Brief summary of purpose
   - Key exports/functions

Output as JSON matching this schema:
{
  "decisions": [{ "file_path": string, "summary": string, "exports": string[] }],
  "schema_changes": [{ "entity": string, "change_type": string, "description": string }],
  "context_update": { "summary": string, "focus": string } | null,
  "bugs": [{ "title": string, "description": string, "severity": string }],
  "files_to_index": [{ "file_path": string, "summary": string, "key_exports": string[] }]
}

CONVERSATION:
{traffic_content}
```

#### 4. Local Webapp ("The Interface")

**Tech Stack**: 
- **Frontend**: React 18 + Vite + TailwindCSS
- **Backend**: FastAPI (Python) - shares runtime with Archivist
- **Alternative**: Tauri (if desktop app preferred)

**Pages/Views**:

| View | Purpose | MCP Tools Used |
|------|---------|----------------|
| Dashboard | Health status, queue metrics | None (local state) |
| Event Log | View raw + processed traffic | `get_context_events` |
| Memory Browser | Search and browse indexed content | `search_memory`, `get_from_cabinet`, `list_projects` |
| Chat Interface | Manual override/refinement | All tools (MCP Host) |
| Settings | Configure projects, models, paths | `configure_server`, `get_server_info` |

**API Endpoints** (FastAPI):

```python
# Health & Status
GET  /api/health                    # Archivist health
GET  /api/queue/status              # Queue metrics
GET  /api/queue/items               # Pending items

# Traffic Logs
GET  /api/logs/inbox                # Unsorted logs
GET  /api/logs/{project_id}         # Sorted logs by project
GET  /api/logs/{project_id}/{date}  # Logs by date

# Memory Bank (proxies to MCP)
GET  /api/memory/search?q=...       # search_memory
GET  /api/memory/projects           # list_projects
GET  /api/memory/{project}/context  # get_active_context
GET  /api/memory/{project}/events   # get_context_events
GET  /api/memory/{project}/cabinet/{path}  # get_from_cabinet

# Manual Operations
POST /api/process/trigger           # Force process queue
POST /api/process/session           # Process specific session
POST /api/chat                      # Chat with Archivist (MCP tools available)

# Configuration
GET  /api/config                    # Get current config
PUT  /api/config                    # Update config
```

---

## Data Contracts

### Project ID Resolution

The Archivist must determine `project_id` from traffic. Resolution order:

1. **Explicit in traffic metadata** - If the agent session included project_id
2. **Workspace path mapping** - `~/.agent-synch/config/project-mappings.json`
3. **Directory name derivation** - Extract from workspace root path
4. **User prompt** - Ask user via webapp notification

**Project Mapping Config**:
```json
{
  "mappings": [
    {
      "pattern": "F:\\Github\\mnehmos.*",
      "project_id": "mnehmos-ecosystem"
    },
    {
      "pattern": "/home/user/projects/my-app",
      "project_id": "my-app"
    }
  ],
  "default_project": "global"
}
```

### MCP Client Configuration

The Archivist needs to connect to `mnehmos.synch.mcp`. Configuration:

```json
{
  "mcp_servers": {
    "agent-synch": {
      "command": "node",
      "args": ["F:\\Github\\mnehmos.synch.mcp\\dist\\index.js"],
      "env": {}
    }
  },
  "archivist": {
    "llm": {
      "provider": "ollama",
      "model": "llama3:70b",
      "base_url": "http://localhost:11434"
    },
    "processing": {
      "batch_size": 5,
      "rate_limit_per_minute": 10,
      "retry_max_attempts": 3,
      "retry_delay_ms": 5000
    },
    "storage": {
      "logs_path": "~/.agent-synch/logs",
      "queue_db": "~/.agent-synch/archivist.db"
    }
  }
}
```

---

## Architectural Decisions

### ADR-001: Storage Path Alignment

**Context**: Original design proposed `~/.mnehmos/logs/`.

**Decision**: Use `~/.agent-synch/logs/` to align with existing mnehmos.synch.mcp ecosystem.

**Consequences**: 
- Single source of truth for all agent-synch data
- Easier backup/restore
- Consistent discovery path

### ADR-002: Background Agent Language

**Context**: Need to choose between Python, Node.js, Go, Rust.

**Decision**: Python 3.11+

**Rationale**:
- Rich ML/NLP ecosystem (transformers, langchain, ollama-python)
- FastAPI for webapp backend (share runtime)
- Good MCP client libraries available
- Familiar to most developers

**Consequences**:
- Requires Python runtime installed
- May have higher memory footprint than Go/Rust

### ADR-003: Event-Driven vs Polling

**Context**: How does Archivist know when to process new traffic?

**Decision**: Event-driven (file system watcher) + periodic sweep.

**Rationale**:
- Immediate response to new traffic
- Sweep catches any missed events
- Lower CPU usage than pure polling

**Consequences**:
- Requires cross-platform file watcher (chokidar/watchdog)
- Must handle watcher edge cases (permission errors, network drives)

### ADR-004: Lock Usage for Write Operations

**Context**: Multiple agents could write to same project simultaneously.

**Decision**: Archivist MUST acquire lock before any write operation.

**Rationale**:
- Prevents race conditions with user agents
- Uses existing mnehmos.synch.mcp lock infrastructure
- 60-second timeout prevents deadlocks

**Consequences**:
- Slightly slower processing (lock overhead)
- Must handle lock timeout gracefully

### ADR-005: Queue Persistence

**Context**: What happens if Archivist crashes mid-processing?

**Decision**: SQLite-backed persistent queue with status tracking.

**Rationale**:
- Survives crashes and restarts
- Enables retry logic
- Provides audit trail

**Consequences**:
- Additional SQLite database to manage
- Must handle database corruption edge cases

---

## Deployment

### Local Development

```bash
# Clone and setup
git clone https://github.com/Mnehmos/archivist-companion.git
cd archivist-companion

# Backend (Python)
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt
python -m archivist.main

# Frontend (React)
cd webapp
npm install
npm run dev
```

### Production (Local Machine)

```bash
# Install as system service (systemd on Linux)
sudo cp archivist.service /etc/systemd/system/
sudo systemctl enable archivist
sudo systemctl start archivist

# Or use PM2 (cross-platform)
pm2 start ecosystem.config.js
pm2 save
pm2 startup
```

### Docker (Optional)

```dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8765

CMD ["python", "-m", "archivist.main"]
```

---

## Security Considerations

1. **Local Only**: Webapp binds to `127.0.0.1` only (no external access)
2. **No Secrets in Logs**: Traffic logger must sanitize API keys, passwords
3. **File Permissions**: Logs directory should be user-readable only (chmod 700)
4. **LLM Privacy**: All processing happens locally (no cloud LLM calls by default)

---

## Milestones

### Phase 1: Core Infrastructure (MVP)
- [ ] Traffic Logger (proxy mode)
- [ ] File system watcher
- [ ] SQLite queue manager
- [ ] Basic Archivist (single file processing)
- [ ] MCP client integration

### Phase 2: Full Processing Pipeline
- [ ] LLM extraction (Ollama integration)
- [ ] All mnehmos.synch.mcp tool calls
- [ ] Lock management
- [ ] Retry logic

### Phase 3: Webapp
- [ ] FastAPI backend
- [ ] React frontend
- [ ] Dashboard view
- [ ] Event log viewer
- [ ] Memory browser

### Phase 4: Polish & Extensions
- [ ] Chat interface (MCP Host)
- [ ] Project configuration UI
- [ ] Health monitoring
- [ ] VSCode extension integration

---

## Appendix: File Structure

```
archivist-companion/
├── README.md
├── requirements.txt
├── setup.py
├── ecosystem.config.js          # PM2 config
├── Dockerfile
├── archivist/
│   ├── __init__.py
│   ├── main.py                  # Entry point
│   ├── config.py                # Configuration management
│   ├── watcher.py               # File system watcher
│   ├── queue.py                 # SQLite queue manager
│   ├── processor.py             # Main processing loop
│   ├── extractor.py             # LLM extraction logic
│   ├── mcp_client.py            # MCP client wrapper
│   └── api/
│       ├── __init__.py
│       ├── routes.py            # FastAPI routes
│       └── schemas.py           # Pydantic models
├── webapp/
│   ├── package.json
│   ├── vite.config.ts
│   ├── src/
│   │   ├── App.tsx
│   │   ├── pages/
│   │   │   ├── Dashboard.tsx
│   │   │   ├── EventLog.tsx
│   │   │   ├── MemoryBrowser.tsx
│   │   │   ├── Chat.tsx
│   │   │   └── Settings.tsx
│   │   └── components/
│   │       ├── QueueStatus.tsx
│   │       ├── TrafficViewer.tsx
│   │       └── SearchResults.tsx
│   └── public/
└── tests/
    ├── test_watcher.py
    ├── test_queue.py
    ├── test_processor.py
    └── test_extractor.py
```

---

*Document generated by Architect Mode | 2025-12-31*
