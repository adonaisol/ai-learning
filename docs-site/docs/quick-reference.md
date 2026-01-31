---
sidebar_position: 11
title: Quick Reference
description: Quick reference card for agentic AI protocols
---

# Quick Reference Card

## Protocol Comparison

| Protocol | Purpose | Creator | Governance |
|----------|---------|---------|------------|
| **MCP** | Agent ↔ Tools/Data | Anthropic | AAIF |
| **A2A** | Agent ↔ Agent | Google | Linux Foundation |
| **AGENTS.md** | Agent ↔ Codebase | OpenAI | AAIF |

---

## MCP Cheat Sheet

### Message Types

```json
// Request (expects response)
{"jsonrpc": "2.0", "id": 1, "method": "tools/list", "params": {}}

// Response
{"jsonrpc": "2.0", "id": 1, "result": {...}}

// Notification (no response)
{"jsonrpc": "2.0", "method": "notifications/tools/list_changed"}
```

### Core Methods

| Method | Description |
|--------|-------------|
| `initialize` | Start connection, negotiate capabilities |
| `tools/list` | List available tools |
| `tools/call` | Execute a tool |
| `resources/list` | List available resources |
| `resources/read` | Read a resource |
| `prompts/list` | List available prompts |
| `prompts/get` | Get a prompt template |

### Quick Server Setup

**TypeScript:**
```bash
npm install @modelcontextprotocol/sdk zod
```

**Python:**
```bash
pip install mcp
```

### Test Your Server
```bash
npx @modelcontextprotocol/inspector your-server
```

---

## A2A Cheat Sheet

### Agent Card Location
```
https://{host}/.well-known/agent.json
```

### Task States
```
pending → running → completed
                 ↘ failed
                 ↘ waiting_for_input → running
                 ↘ cancelled
```

### Communication Patterns
1. **Sync** - Request/Response
2. **Streaming** - Server-Sent Events
3. **Async** - Webhooks for long-running tasks

---

## AGENTS.md Cheat Sheet

### Template
```markdown
# AGENTS.md

## Development Environment
[tools, setup commands]

## Build & Run
[npm/pip commands]

## Testing
[framework, conventions, coverage]

## Code Style
[formatting, naming, patterns]

## PR Guidelines
[commit format, requirements]
```

### Discovery Order
1. `~/.codex/AGENTS.override.md` (highest)
2. `./AGENTS.md` (project)
3. `~/.codex/AGENTS.md` (fallback)

---

## Security Quick Checklist

- [ ] Sandbox MCP servers (containers, seccomp)
- [ ] Implement least privilege permissions
- [ ] Validate all inputs
- [ ] Sanitize for prompt injection patterns
- [ ] Treat MCP servers as untrusted code
- [ ] Log all tool executions
- [ ] Require user confirmation for sensitive ops
- [ ] Scan dependencies for vulnerabilities

---

## Multi-Agent Patterns

### Sequential (Pipeline)
```
A → B → C → Output
```

### Supervisor (Hierarchical)
```
     Supervisor
    /    |    \
   A     B     C
```

### Adaptive (P2P)
```
A ↔ B ↔ C
```

### ReAct Loop
```
Thought → Action → Observation → Thought...
```

---

## Key Resources

| Resource | URL |
|----------|-----|
| MCP Spec | modelcontextprotocol.io/specification |
| MCP GitHub | github.com/modelcontextprotocol |
| A2A GitHub | github.com/a2aproject/A2A |
| AGENTS.md | agents.md |
| AAIF | aaif.io |
| HF MCP Course | huggingface.co/learn/mcp-course |

---

## Key Dates

| Date | Event |
|------|-------|
| Nov 2024 | MCP released |
| Apr 2025 | A2A announced |
| Aug 2025 | AGENTS.md released |
| Dec 2025 | AAIF formed |
| Apr 2026 | MCP Dev Summit NYC |
