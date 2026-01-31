---
sidebar_position: 8
title: "Unit 7: Multi-Agent Systems"
description: Orchestration patterns and production architectures
---

# Unit 7: Multi-Agent Systems and Orchestration

## Learning Objectives

By the end of this unit, you will:
- Understand the evolution from single agents to multi-agent systems
- Master key orchestration patterns (sequential, supervisor, adaptive)
- Know the major frameworks (LangGraph, CrewAI, OpenAI Agents SDK)
- Design production-grade multi-agent architectures
- Apply the cognitive control loop pattern

---

## 7.1 Why Multi-Agent Systems?

### The Limitation of Single Agents

A single general-purpose agent struggles with:
- Complex, multi-step reasoning
- Diverse skill requirements
- Long-running workflows
- Verification and quality control

### The Multi-Agent Solution

Instead of one omniscient agent, deploy **specialized agents** that collaborate:

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Planner   │────▶│  Executor   │────▶│  Reviewer   │
│   Agent     │     │   Agent     │     │   Agent     │
└─────────────┘     └─────────────┘     └─────────────┘
```

### Benefits

| Aspect | Single Agent | Multi-Agent |
|--------|--------------|-------------|
| Specialization | Jack of all trades | Expert specialists |
| Verification | Self-checking | Peer review |
| Scalability | Limited | Horizontal |
| Fault tolerance | Single point of failure | Redundancy |
| Modularity | Monolithic | Composable |

---

## 7.2 The Cognitive Control Loop

### Foundation Pattern

Every sophisticated agent implements a **cognitive control loop**:

```
┌─────────────────────────────────────────────────────────────┐
│                  COGNITIVE CONTROL LOOP                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│     ┌────────────────┐                                      │
│     │   PERCEPTION   │ ◀─── Observe environment             │
│     └───────┬────────┘                                      │
│             │                                                │
│             ▼                                                │
│     ┌────────────────┐                                      │
│     │   REASONING    │ ◀─── Analyze, plan, decide           │
│     └───────┬────────┘                                      │
│             │                                                │
│             ▼                                                │
│     ┌────────────────┐                                      │
│     │    ACTION      │ ◀─── Execute tools, make changes     │
│     └───────┬────────┘                                      │
│             │                                                │
│             ▼                                                │
│     ┌────────────────┐                                      │
│     │  OBSERVATION   │ ◀─── Evaluate results                │
│     └───────┬────────┘                                      │
│             │                                                │
│             └──────────────────────────────────────────┐    │
│                                                        │    │
│     ◀───────────────── LOOP ───────────────────────────┘    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Key Insight

Unlike simple RAG pipelines (which are DAGs with clear start/end), agents operate as **state machines** that continuously cycle through this loop until goals are achieved.

---

## 7.3 Orchestration Patterns

### Pattern 1: Sequential (Pipeline)

Agents process in a fixed, linear order:

```
Input ──▶ Agent A ──▶ Agent B ──▶ Agent C ──▶ Output
```

**Use When:**
- Clear, predictable workflow stages
- Each stage has well-defined inputs/outputs
- No need for dynamic routing

**Example:**

```python
# Code Review Pipeline
pipeline = [
    SecurityReviewAgent(),    # Check for vulnerabilities
    StyleReviewAgent(),       # Check code style
    PerformanceReviewAgent(), # Check performance
    SummaryAgent(),           # Compile final review
]

result = input
for agent in pipeline:
    result = agent.process(result)
```

### Pattern 2: Supervisor (Hierarchical)

A central orchestrator coordinates all agents:

```
                ┌───────────────────┐
                │    SUPERVISOR     │
                │    (Orchestrator) │
                └─────────┬─────────┘
                          │
          ┌───────────────┼───────────────┐
          │               │               │
          ▼               ▼               ▼
    ┌───────────┐   ┌───────────┐   ┌───────────┐
    │  Agent A  │   │  Agent B  │   │  Agent C  │
    │(Specialist)│  │(Specialist)│  │(Specialist)│
    └───────────┘   └───────────┘   └───────────┘
```

**Use When:**
- Need centralized control and monitoring
- Complex task decomposition required
- Results need synthesis from multiple agents

**Example:**

```python
class Supervisor:
    def __init__(self):
        self.agents = {
            'research': ResearchAgent(),
            'analysis': AnalysisAgent(),
            'writing': WritingAgent(),
        }

    def handle(self, task):
        # Decompose task
        subtasks = self.decompose(task)

        # Delegate to specialists
        results = {}
        for subtask in subtasks:
            agent = self.agents[subtask.type]
            results[subtask.id] = agent.execute(subtask)

        # Synthesize results
        return self.synthesize(results)
```

### Pattern 3: Adaptive Network (Peer-to-Peer)

Agents collaborate and hand off tasks dynamically:

```
    ┌───────────┐         ┌───────────┐
    │  Agent A  │◀───────▶│  Agent B  │
    └─────┬─────┘         └─────┬─────┘
          │                     │
          │    ┌───────────┐    │
          └───▶│  Agent C  │◀───┘
               └───────────┘
```

**Use When:**
- No single point of coordination desired
- Agents can determine handoff based on context
- Dynamic, emergent workflows needed

**Example:**

```python
class AdaptiveAgent:
    def __init__(self, name, skills, peers):
        self.name = name
        self.skills = skills
        self.peers = peers

    def handle(self, task):
        if self.can_handle(task):
            return self.execute(task)
        else:
            # Find appropriate peer
            for peer in self.peers:
                if peer.can_handle(task):
                    return peer.handle(task)
            raise NoCapableAgentError()
```

### Pattern 4: ReAct (Reasoning + Acting)

Separates reasoning from tool invocation:

```
┌─────────────────────────────────────────────────────────────┐
│                        ReAct LOOP                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  User Query: "What's the weather in Tokyo?"                 │
│                                                              │
│  Thought: I need to get weather data for Tokyo.             │
│  Action: call weather_api(location="Tokyo")                 │
│  Observation: Temperature: 22°C, Condition: Sunny           │
│                                                              │
│  Thought: I have the weather data. I can now respond.       │
│  Action: respond("The weather in Tokyo is 22°C and sunny")  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Benefits:**
- Improved tool-use reliability
- Better planning discipline
- Reduced hallucination

---

## 7.4 Major Frameworks (2025-2026)

### Visual/Low-Code

| Framework | Description | Best For |
|-----------|-------------|----------|
| **n8n** | Visual workflow automation | Business teams |
| **Flowise** | Drag-and-drop LLM pipelines | Rapid prototyping |
| **Zapier Agents** | Integration-focused agents | Connecting SaaS |

### Code-First SDKs

| Framework | Organization | Key Features |
|-----------|--------------|--------------|
| **LangGraph** | LangChain | Graph-based workflows, state management |
| **CrewAI** | CrewAI | Role-based agents, collaboration |
| **OpenAI Agents SDK** | OpenAI | Tool use, handoffs, guardrails |
| **Google ADK** | Google | A2A support, Vertex integration |
| **Semantic Kernel** | Microsoft | Enterprise features, Azure integration |

### Enterprise Platforms

| Platform | Provider | Key Features |
|----------|----------|--------------|
| **Amazon Bedrock Agents** | AWS | Managed agents, knowledge bases |
| **Vertex AI Agent Builder** | Google | Multi-agent, evaluation tools |
| **Azure AI Agent Service** | Microsoft | Enterprise security, compliance |

---

## 7.5 LangGraph Deep Dive

### Why LangGraph?

LangGraph treats agent workflows as **traversable graphs** rather than linear chains, enabling:
- Complex branching logic
- State management
- Conditional routing
- Cycles and loops

### Basic Example

```python
from langgraph.graph import StateGraph, END
from typing import TypedDict

class AgentState(TypedDict):
    messages: list
    current_step: str

def research(state: AgentState) -> AgentState:
    # Research logic
    return {"messages": state["messages"] + ["Research complete"]}

def analyze(state: AgentState) -> AgentState:
    # Analysis logic
    return {"messages": state["messages"] + ["Analysis complete"]}

def should_continue(state: AgentState) -> str:
    if "done" in state["messages"][-1].lower():
        return END
    return "analyze"

# Build graph
workflow = StateGraph(AgentState)
workflow.add_node("research", research)
workflow.add_node("analyze", analyze)
workflow.add_edge("research", "analyze")
workflow.add_conditional_edges("analyze", should_continue)
workflow.set_entry_point("research")

app = workflow.compile()
```

### Multi-Agent with LangGraph

```python
from langgraph.graph import StateGraph

# Define specialized agents
researcher = ResearchAgent()
writer = WriterAgent()
reviewer = ReviewerAgent()

# Build multi-agent graph
workflow = StateGraph(AgentState)

workflow.add_node("research", researcher.run)
workflow.add_node("write", writer.run)
workflow.add_node("review", reviewer.run)

workflow.add_edge("research", "write")
workflow.add_edge("write", "review")
workflow.add_conditional_edges(
    "review",
    lambda state: "write" if state["needs_revision"] else END
)

workflow.set_entry_point("research")
```

---

## 7.6 OpenAI Agents SDK

### Overview

Released March 2025 (replacing Swarm), the Agents SDK provides:
- Simple agent primitives
- Tool integration
- Handoffs between agents
- Guardrails for safety

### Basic Example

```python
from openai import Agent, Tool

# Define tools
@Tool
def search_web(query: str) -> str:
    """Search the web for information."""
    return perform_search(query)

# Create agent
agent = Agent(
    name="Research Assistant",
    instructions="You help users find information.",
    tools=[search_web]
)

# Run
response = agent.run("Find the latest news about MCP")
```

### Multi-Agent Handoffs

```python
from openai import Agent, Handoff

researcher = Agent(
    name="Researcher",
    instructions="Research topics thoroughly."
)

writer = Agent(
    name="Writer",
    instructions="Write clear, engaging content."
)

# Enable handoff
researcher.handoffs = [
    Handoff(
        target=writer,
        when="When research is complete and writing is needed"
    )
]
```

---

## 7.7 Production Architecture

### Reference Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    PRODUCTION MULTI-AGENT                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                   API GATEWAY                        │    │
│  │  (Authentication, Rate Limiting, Load Balancing)    │    │
│  └─────────────────────────┬───────────────────────────┘    │
│                            │                                 │
│  ┌─────────────────────────▼───────────────────────────┐    │
│  │                  ORCHESTRATOR                        │    │
│  │  (Task decomposition, agent selection, synthesis)   │    │
│  └──────────┬──────────────┬──────────────┬───────────┘    │
│             │              │              │                  │
│  ┌──────────▼────┐ ┌───────▼──────┐ ┌────▼─────────┐       │
│  │  Agent Pool A │ │ Agent Pool B │ │ Agent Pool C │       │
│  │  (Researchers)│ │ (Analyzers)  │ │ (Writers)    │       │
│  └──────────┬────┘ └───────┬──────┘ └────┬─────────┘       │
│             │              │              │                  │
│  ┌──────────▼──────────────▼──────────────▼────────────┐   │
│  │                     MCP LAYER                        │   │
│  │  (Tools, Resources, External Integrations)          │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  OBSERVABILITY                       │   │
│  │  (Logging, Tracing, Metrics, Alerting)              │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Key Components

1. **API Gateway**
   - Authentication/authorization
   - Rate limiting
   - Request routing

2. **Orchestrator**
   - Task decomposition
   - Agent selection
   - Result synthesis

3. **Agent Pools**
   - Horizontally scalable
   - Specialized by function
   - Health-checked

4. **MCP Layer**
   - Tool integrations
   - Data access
   - External services

5. **Observability**
   - Distributed tracing
   - Metrics collection
   - Error tracking

---

## 7.8 Best Practices

### 1. Clear Agent Responsibilities

```python
# Good: Clear, focused responsibility
class SecurityReviewAgent:
    """Reviews code for security vulnerabilities."""

# Bad: Unclear, overlapping
class CodeAgent:
    """Does stuff with code."""
```

### 2. Explicit Communication Contracts

```python
class TaskMessage(BaseModel):
    task_id: str
    task_type: str
    content: str
    metadata: dict

class ResultMessage(BaseModel):
    task_id: str
    status: Literal["success", "failure"]
    result: Any
    error: Optional[str]
```

### 3. Graceful Failure Handling

```python
async def execute_with_fallback(task, primary_agent, fallback_agent):
    try:
        return await primary_agent.execute(task)
    except AgentError as e:
        logger.warning(f"Primary agent failed: {e}")
        return await fallback_agent.execute(task)
```

### 4. Observability First

```python
from opentelemetry import trace

tracer = trace.get_tracer(__name__)

async def agent_execute(self, task):
    with tracer.start_as_current_span(f"agent.{self.name}.execute") as span:
        span.set_attribute("task_id", task.id)
        span.set_attribute("task_type", task.type)

        result = await self._execute(task)

        span.set_attribute("result_status", result.status)
        return result
```

### 5. Human-in-the-Loop

```python
class ApprovalGate:
    async def check(self, action: Action) -> bool:
        if action.risk_level > THRESHOLD:
            approval = await self.request_human_approval(action)
            return approval.approved
        return True
```

---

## 7.9 Key Takeaways

1. **Multi-agent systems** overcome single-agent limitations through specialization
2. **Cognitive control loop** (Perception → Reasoning → Action → Observation) is foundational
3. **Four main patterns:** Sequential, Supervisor, Adaptive, ReAct
4. **Framework landscape:** Visual (n8n), Code-first (LangGraph, CrewAI), Enterprise (Bedrock, Vertex)
5. **LangGraph** enables graph-based workflows with state management
6. **Production requires:** API gateway, orchestrator, agent pools, MCP layer, observability
7. **Best practices:** Clear responsibilities, explicit contracts, graceful failures, observability

---

## Next Steps

Proceed to [Unit 8: Hands-On Labs](./hands-on-labs) for practical exercises.

---

## References

- [Microsoft: AI Agent Design Patterns](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns)
- [Kore.ai: Orchestration Patterns](https://www.kore.ai/blog/choosing-the-right-orchestration-pattern-for-multi-agent-systems)
- [AWS: Multi-Agent Orchestration](https://aws.amazon.com/blogs/machine-learning/design-multi-agent-orchestration-with-reasoning-using-amazon-bedrock-and-open-source-frameworks/)
- [Microsoft Agent Framework](https://azure.microsoft.com/en-us/blog/introducing-microsoft-agent-framework/)
- [AppsTek: Agentic AI Design Patterns](https://appstekcorp.com/blog/design-patterns-for-agentic-ai-and-multi-agent-systems/)
- [n8n: AI Agent Orchestration](https://blog.n8n.io/ai-agent-orchestration-frameworks/)
