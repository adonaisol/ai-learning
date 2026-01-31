---
sidebar_position: 4
title: "Unit 3: Agent2Agent Protocol"
description: Understanding A2A for agent-to-agent communication
---

# Unit 3: Agent2Agent (A2A) Protocol

## Learning Objectives

By the end of this unit, you will:
- Understand A2A's purpose and how it differs from MCP
- Know the core concepts: Agent Cards, Tasks, and Messages
- Understand the communication patterns (sync, streaming, async)
- Learn how to implement A2A agents
- Recognize use cases for agent-to-agent communication

---

## 3.1 What is A2A?

### Definition

**Agent2Agent (A2A)** is an open protocol enabling communication and interoperability between AI agents. While MCP connects agents to tools, A2A connects agents to each other.

### The Key Difference

| Protocol | Connection | Primary Use |
|----------|------------|-------------|
| **MCP** | Agent ↔ Tools/Data | Tool invocation, data access |
| **A2A** | Agent ↔ Agent | Multi-agent collaboration |

### History

| Date | Milestone |
|------|-----------|
| Apr 2025 | Google announces A2A at Cloud Next |
| May 2025 | Version 0.2: Stateless interactions, auth schemas |
| Jul 2025 | Version 0.3: gRPC support, 150+ organizations |
| 2025 | Open-sourced under Apache 2.0, Linux Foundation |

---

## 3.2 Why Agent-to-Agent Communication?

### The Multi-Agent Future

Modern AI systems increasingly involve multiple specialized agents:

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Planning  │────▶│  Execution  │────▶│  Review     │
│   Agent     │     │   Agent     │     │   Agent     │
└─────────────┘     └─────────────┘     └─────────────┘
```

### Use Cases

1. **Enterprise Workflows**
   - Sales agent hands off to legal agent for contracts
   - HR agent collaborates with payroll agent

2. **Research Collaboration**
   - Data analysis agent works with visualization agent
   - Multiple research agents synthesize findings

3. **Customer Service**
   - Triage agent routes to specialist agents
   - Escalation from bot to human-assisted agent

4. **Supply Chain**
   - Inventory agent coordinates with procurement agent
   - Logistics agent communicates with delivery agents

### The Challenge A2A Solves

Agents are often:
- Built on different frameworks (LangChain, CrewAI, custom)
- Using different LLMs (GPT, Claude, Gemini, Llama)
- Operating in different organizations
- Keeping internal logic proprietary

A2A enables collaboration **without exposing internal implementation**.

---

## 3.3 Core Concepts

### Agent Cards

Every A2A agent publishes a **JSON manifest** describing its capabilities:

**Location:** `/.well-known/agent.json`

```json
{
  "name": "Purchasing Agent",
  "description": "Handles procurement requests and vendor negotiations",
  "url": "https://api.company.com/agents/purchasing",
  "version": "1.0.0",
  "capabilities": {
    "streaming": true,
    "pushNotifications": true,
    "stateManagement": true
  },
  "skills": [
    {
      "name": "request_quote",
      "description": "Request quotes from approved vendors"
    },
    {
      "name": "approve_purchase",
      "description": "Approve purchases under $10,000"
    }
  ],
  "authentication": {
    "type": "oauth2",
    "flows": {
      "clientCredentials": {
        "tokenUrl": "https://auth.company.com/token"
      }
    }
  }
}
```

### Tasks

A2A organizes work into **Tasks** with defined lifecycle states:

```
       ┌──────────┐
       │ Pending  │
       └────┬─────┘
            │
       ┌────▼─────┐
       │ Running  │◀───────────┐
       └────┬─────┘            │
            │                  │
    ┌───────┼───────┐          │
    │       │       │          │
┌───▼───┐ ┌─▼───┐ ┌─▼──────┐   │
│Success│ │Error│ │Waiting │───┘
└───────┘ └─────┘ │for Input│
                  └─────────┘
```

**Task States:**
- `pending` - Task created but not started
- `running` - Task is being processed
- `waiting_for_input` - Awaiting user/agent input
- `completed` - Task finished successfully
- `failed` - Task encountered an error
- `cancelled` - Task was cancelled

### Messages

Agents exchange **Messages** within tasks:

```json
{
  "role": "user",
  "parts": [
    {
      "type": "text",
      "text": "Please order 50 units of SKU-12345"
    }
  ]
}
```

Message parts can be:
- `text` - Plain text content
- `file` - File attachments
- `data` - Structured data (JSON)

---

## 3.4 Communication Patterns

### Pattern 1: Synchronous Request/Response

Simple, blocking communication for quick tasks:

```
Client Agent                    Remote Agent
     │                               │
     │──── POST /tasks ─────────────▶│
     │     {task definition}         │
     │                               │
     │◀─── 200 OK ───────────────────│
     │     {task result}             │
     │                               │
```

### Pattern 2: Server-Sent Events (Streaming)

For tasks requiring real-time updates:

```
Client Agent                    Remote Agent
     │                               │
     │──── POST /tasks ─────────────▶│
     │     Accept: text/event-stream │
     │                               │
     │◀─── SSE: status update ───────│
     │◀─── SSE: partial result ──────│
     │◀─── SSE: partial result ──────│
     │◀─── SSE: final result ────────│
     │                               │
```

### Pattern 3: Asynchronous with Webhooks

For long-running tasks (hours or days):

```
Client Agent                    Remote Agent
     │                               │
     │──── POST /tasks ─────────────▶│
     │     {callback_url: ...}       │
     │                               │
     │◀─── 202 Accepted ─────────────│
     │     {task_id: "abc123"}       │
     │                               │
     │         ... time passes ...   │
     │                               │
     │◀─── POST callback_url ────────│
     │     {task result}             │
     │                               │
```

---

## 3.5 Protocol Details

### Base URL and Discovery

Agents discover each other through Agent Cards at:
```
https://{agent-host}/.well-known/agent.json
```

### Wire Format

A2A uses **JSON-RPC 2.0 over HTTP(S)**, similar to MCP:

```json
{
  "jsonrpc": "2.0",
  "id": "req-001",
  "method": "tasks/create",
  "params": {
    "skill": "request_quote",
    "message": {
      "role": "user",
      "parts": [{"type": "text", "text": "Get quote for 100 laptops"}]
    }
  }
}
```

### Authentication

A2A supports OpenAPI-compatible authentication:

- **API Keys**
- **OAuth 2.0** (Client Credentials, Authorization Code)
- **Bearer Tokens**
- **Signed Security Cards** (v0.3+)

---

## 3.6 A2A vs MCP: When to Use Each

### Use MCP When:

- Connecting AI to **tools** (APIs, databases, file systems)
- Providing **context/data** to an AI model
- Building **server-side integrations** for a single agent
- The external system is a **passive service**

### Use A2A When:

- Multiple **autonomous agents** need to collaborate
- Agents operate in **different organizations**
- Internal agent logic must remain **opaque**
- Tasks require **negotiation** between agents
- Long-running **workflows** span multiple agents

### Complementary, Not Competing

```
┌─────────────────────────────────────────────────────────────┐
│                      Agent A                                 │
│  ┌─────────────┐                    ┌─────────────┐         │
│  │ MCP Client  │                    │ A2A Client  │         │
│  └──────┬──────┘                    └──────┬──────┘         │
└─────────┼──────────────────────────────────┼─────────────────┘
          │                                  │
          ▼                                  ▼
    ┌───────────┐                      ┌───────────┐
    │MCP Server │                      │  Agent B  │
    │(Database) │                      │  (A2A)    │
    └───────────┘                      └───────────┘
```

An agent can use **both protocols simultaneously**:
- MCP to access its tools and data
- A2A to collaborate with other agents

---

## 3.7 Implementing A2A

### Google Agent Development Kit (ADK)

Google provides native A2A support in ADK:

```python
from google.adk import Agent, A2AServer

# Define your agent
class PurchasingAgent(Agent):
    name = "purchasing-agent"
    description = "Handles procurement"

    async def request_quote(self, items: list[str]) -> dict:
        # Implementation...
        return {"quote_id": "Q123", "total": 5000}

# Serve via A2A
agent = PurchasingAgent()
server = A2AServer(agent)
server.run(host="0.0.0.0", port=8080)
```

### Agent Card Generation

```python
# Agent card is auto-generated at:
# https://your-host:8080/.well-known/agent.json
```

### Calling Another Agent

```python
from google.adk import A2AClient

# Discover remote agent
client = A2AClient("https://vendor-api.com")
agent_card = await client.discover()

# Create task
task = await client.create_task(
    skill="get_pricing",
    message="What's your price for 100 laptops?"
)

# Get result (with streaming)
async for update in client.stream_task(task.id):
    print(f"Status: {update.status}")
    if update.result:
        print(f"Result: {update.result}")
```

---

## 3.8 Real-World Example: Multi-Vendor Procurement

```
┌─────────────────┐
│  Buyer Agent    │
│  (Your Org)     │
└────────┬────────┘
         │ A2A
         ▼
┌────────────────────────────────────────┐
│            Orchestrator Agent          │
└──┬─────────────┬─────────────┬────────┘
   │ A2A         │ A2A         │ A2A
   ▼             ▼             ▼
┌──────┐    ┌──────┐    ┌──────┐
│Vendor│    │Vendor│    │Vendor│
│  A   │    │  B   │    │  C   │
└──────┘    └──────┘    └──────┘
```

**Workflow:**
1. Buyer agent sends procurement request to orchestrator
2. Orchestrator discovers vendor agents via Agent Cards
3. Orchestrator creates tasks on each vendor agent
4. Vendor agents respond with quotes (may take hours)
5. Orchestrator compares and recommends best option
6. Buyer agent approves, orchestrator finalizes order

---

## 3.9 A2UI: Agent-to-User Interface

Google has also introduced **A2UI** for agent-driven interfaces:

> "Agents from Google are talking to agents from Cisco, IBM, SAP, and Salesforce to solve complex tasks."

A2UI extends A2A to handle:
- Dynamic UI generation
- User input collection
- Multi-modal responses

---

## 3.10 Key Takeaways

1. **A2A** enables agent-to-agent communication
2. **Agent Cards** describe capabilities at `/.well-known/agent.json`
3. **Tasks** have defined lifecycle states
4. Three communication patterns: **sync**, **streaming**, **async**
5. A2A preserves agent **opacity** - no shared memory or internals
6. **Complementary to MCP**: agents use MCP for tools, A2A for collaboration
7. **Google ADK** provides native A2A support

---

## Next Steps

Proceed to [Unit 4: AGENTS.md](./agents-md) to learn how to guide AI coding agents with standardized instructions.

---

## References

- [Google A2A Announcement](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/)
- [A2A GitHub Repository](https://github.com/a2aproject/A2A)
- [A2A Protocol Updates](https://cloud.google.com/blog/products/ai-machine-learning/agent2agent-protocol-is-getting-an-upgrade)
- [A2A Codelab](https://codelabs.developers.google.com/intro-a2a-purchasing-concierge)
- [IBM: What is A2A?](https://www.ibm.com/think/topics/agent2agent-protocol)
- [Google: What's New with Agents](https://developers.googleblog.com/agents-adk-agent-engine-a2a-enhancements-google-io/)
