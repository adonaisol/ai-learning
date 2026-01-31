---
sidebar_position: 3
title: "Unit 2: Model Context Protocol"
description: Deep dive into MCP architecture and implementation
---

# Unit 2: Model Context Protocol (MCP) Deep Dive

## Learning Objectives

By the end of this unit, you will:
- Understand MCP's architecture and design philosophy
- Know the difference between hosts, clients, and servers
- Master MCP primitives: Tools, Resources, and Prompts
- Understand the JSON-RPC 2.0 message format
- Know how to implement MCP servers and clients

---

## 2.1 What is MCP?

### Definition

The **Model Context Protocol (MCP)** is an open standard for connecting AI models to external tools, data sources, and applications. It provides a universal interface that allows any AI application to interact with any compatible tool or data source.

### The USB Analogy

Think of MCP like USB for AI:
- **Before USB:** Every device needed a proprietary connector
- **After USB:** Any device works with any port
- **Before MCP:** Every AI app needed custom integrations
- **After MCP:** Any AI app works with any MCP server

### History

| Date | Milestone |
|------|-----------|
| Nov 2024 | Anthropic releases MCP |
| Feb 2025 | 1,000+ community MCP servers |
| Mar 2025 | OpenAI adopts MCP |
| Aug 2025 | Microsoft announces Windows integration |
| Dec 2025 | MCP donated to AAIF under Linux Foundation |
| Jan 2026 | 97M+ monthly SDK downloads |

---

## 2.2 Architecture Overview

### The Three Participants

```
┌────────────────────────────────────────────────────────────────┐
│                         MCP HOST                               │
│           (AI Application: Claude, VS Code, etc.)              │
│                                                                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│  │ MCP Client 1│  │ MCP Client 2│  │ MCP Client 3│            │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘            │
└─────────┼────────────────┼────────────────┼────────────────────┘
          │                │                │
          │ 1:1            │ 1:1            │ 1:1
          │                │                │
    ┌─────▼─────┐    ┌─────▼─────┐    ┌─────▼─────┐
    │MCP Server │    │MCP Server │    │MCP Server │
    │(Filesystem)│   │(Database) │    │ (Sentry)  │
    │  LOCAL    │    │  LOCAL    │    │  REMOTE   │
    └───────────┘    └───────────┘    └───────────┘
```

#### MCP Host
The AI-enabled application that needs external context.
- **Examples:** Claude Desktop, VS Code, Cursor, ChatGPT

#### MCP Client
A component within the host that manages connections to servers.
- Each client maintains a **1:1 relationship** with a server
- A host can have multiple clients

#### MCP Server
A program that exposes capabilities (tools, resources, prompts).
- **Local servers:** Run on the same machine (STDIO transport)
- **Remote servers:** Run elsewhere (Streamable HTTP transport)

---

## 2.3 Protocol Layers

MCP consists of two conceptual layers:

### Transport Layer (Outer)

Handles communication mechanics:

| Transport | Use Case | Description |
|-----------|----------|-------------|
| **STDIO** | Local servers | Uses stdin/stdout streams |
| **Streamable HTTP** | Remote servers | Uses HTTP POST + Server-Sent Events |

### Data Layer (Inner)

Handles protocol semantics using **JSON-RPC 2.0**:

- **Lifecycle management:** Connection initialization and termination
- **Primitives:** Tools, Resources, Prompts
- **Notifications:** Real-time updates

---

## 2.4 JSON-RPC 2.0 Message Format

MCP uses JSON-RPC 2.0 for all communication.

### Request Message

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list",
  "params": {}
}
```

### Response Message

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [...]
  }
}
```

### Notification (No Response Expected)

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/tools/list_changed"
}
```

Note: Notifications have no `id` field.

---

## 2.5 Connection Lifecycle

### Initialization Sequence

```
Client                              Server
   │                                   │
   │──── initialize request ──────────▶│
   │     (protocol version,            │
   │      client capabilities)         │
   │                                   │
   │◀─── initialize response ─────────│
   │     (protocol version,            │
   │      server capabilities)         │
   │                                   │
   │──── initialized notification ────▶│
   │                                   │
   │     [Normal message exchange]     │
   │                                   │
```

### Initialization Request

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-06-18",
    "capabilities": {
      "elicitation": {}
    },
    "clientInfo": {
      "name": "example-client",
      "version": "1.0.0"
    }
  }
}
```

### Initialization Response

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2025-06-18",
    "capabilities": {
      "tools": { "listChanged": true },
      "resources": {}
    },
    "serverInfo": {
      "name": "example-server",
      "version": "1.0.0"
    }
  }
}
```

### Capability Negotiation

During initialization, both parties declare what they support:

**Client Capabilities:**
- `elicitation` - Can handle user interaction requests
- `sampling` - Can provide LLM completions to servers

**Server Capabilities:**
- `tools` - Can provide executable functions
- `resources` - Can provide data sources
- `prompts` - Can provide prompt templates
- `listChanged` - Will send notifications on changes

---

## 2.6 MCP Primitives

### Tools

Executable functions that AI applications can invoke.

**Discovery Request:**
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list"
}
```

**Discovery Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "name": "weather_current",
        "title": "Weather Information",
        "description": "Get current weather for any location",
        "inputSchema": {
          "type": "object",
          "properties": {
            "location": {
              "type": "string",
              "description": "City name or coordinates"
            },
            "units": {
              "type": "string",
              "enum": ["metric", "imperial"],
              "default": "metric"
            }
          },
          "required": ["location"]
        }
      }
    ]
  }
}
```

**Tool Execution:**
```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "weather_current",
    "arguments": {
      "location": "San Francisco",
      "units": "imperial"
    }
  }
}
```

**Tool Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Current weather in San Francisco: 68°F, partly cloudy"
      }
    ]
  }
}
```

### Resources

Data sources that provide contextual information.

**Examples:**
- File contents
- Database records
- API responses
- Documentation

**Discovery:**
```json
{
  "method": "resources/list"
}
```

**Retrieval:**
```json
{
  "method": "resources/read",
  "params": {
    "uri": "file:///path/to/document.md"
  }
}
```

### Prompts

Reusable templates for LLM interactions.

**Examples:**
- System prompts
- Few-shot examples
- Task-specific instructions

**Discovery:**
```json
{
  "method": "prompts/list"
}
```

**Retrieval:**
```json
{
  "method": "prompts/get",
  "params": {
    "name": "code_review"
  }
}
```

---

## 2.7 Client Primitives

Servers can also request capabilities from clients:

### Sampling

Request LLM completions from the client's AI application:

```json
{
  "method": "sampling/createMessage",
  "params": {
    "messages": [...],
    "maxTokens": 1000
  }
}
```

**Use case:** Server authors who want model access without bundling an LLM SDK.

### Elicitation

Request information from users:

```json
{
  "method": "elicitation/create",
  "params": {
    "message": "Please confirm you want to delete this file",
    "requestedSchema": {
      "type": "object",
      "properties": {
        "confirm": { "type": "boolean" }
      }
    }
  }
}
```

### Logging

Send log messages to clients:

```json
{
  "method": "notifications/message",
  "params": {
    "level": "info",
    "data": "Processing complete"
  }
}
```

---

## 2.8 Notifications

MCP supports real-time notifications for dynamic updates:

### Tool List Changed

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/tools/list_changed"
}
```

When received, clients should refresh their tool list.

### Progress Updates

For long-running operations:

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/progress",
  "params": {
    "progressToken": "abc123",
    "progress": 50,
    "total": 100
  }
}
```

---

## 2.9 Building MCP Servers

### Official SDKs

| Language | Package | Repository |
|----------|---------|------------|
| TypeScript | `@modelcontextprotocol/sdk` | [typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk) |
| Python | `mcp` | [python-sdk](https://github.com/modelcontextprotocol/python-sdk) |

### TypeScript Example

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

// Create server
const server = new McpServer({
  name: "weather-server",
  version: "1.0.0"
});

// Define tool
server.tool(
  "get_weather",
  "Get current weather for a location",
  {
    location: z.string().describe("City name"),
    units: z.enum(["metric", "imperial"]).default("metric")
  },
  async ({ location, units }) => {
    // Fetch weather data...
    return {
      content: [{
        type: "text",
        text: `Weather in ${location}: 72°F, sunny`
      }]
    };
  }
);

// Start server
const transport = new StdioServerTransport();
await server.connect(transport);
```

### Python Example (FastMCP)

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("weather-server")

@mcp.tool()
def get_weather(location: str, units: str = "metric") -> str:
    """Get current weather for a location.

    Args:
        location: City name
        units: Temperature units (metric or imperial)
    """
    # Fetch weather data...
    return f"Weather in {location}: 72°F, sunny"

if __name__ == "__main__":
    mcp.run()
```

### Testing Your Server

Use the **MCP Inspector**:

```bash
npx @modelcontextprotocol/inspector your-server
```

Or configure it in Claude Desktop's `claude_desktop_config.json`.

---

## 2.10 Protocol Versions

MCP uses date-based versioning:

| Version | Date | Key Changes |
|---------|------|-------------|
| 2024-11-05 | Nov 2024 | Initial release |
| 2025-03-26 | Mar 2025 | SSE transport replaced with Streamable HTTP |
| 2025-06-18 | Jun 2025 | Authorization rework |
| 2025-11-25 | Nov 2025 | First anniversary release |

Current specification: [2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25)

---

## 2.11 Key Takeaways

1. MCP uses a **client-server architecture** with JSON-RPC 2.0
2. **Hosts** manage multiple **clients**, each connected to one **server**
3. Three core server primitives: **Tools**, **Resources**, **Prompts**
4. Two transport options: **STDIO** (local) and **Streamable HTTP** (remote)
5. **Capability negotiation** happens during initialization
6. **Notifications** enable real-time updates
7. Official SDKs available for **TypeScript** and **Python**

---

## Next Steps

Proceed to [Unit 3: Agent2Agent Protocol](./agent2agent-protocol) to learn how agents communicate with each other.

---

## References

- [MCP Architecture Overview](https://modelcontextprotocol.io/docs/learn/architecture)
- [MCP Specification](https://modelcontextprotocol.io/specification/2025-11-25)
- [Build an MCP Server](https://modelcontextprotocol.io/docs/develop/build-server)
- [TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)
- [Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [Hugging Face MCP Course](https://huggingface.co/learn/mcp-course)
