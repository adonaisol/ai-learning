---
sidebar_position: 10
title: Glossary
description: Terms and definitions for agentic AI protocols
---

# Glossary of Terms

## A

### A2A (Agent2Agent)
An open protocol by Google enabling communication and interoperability between AI agents. Agents can collaborate without sharing internal memory or proprietary logic.

### AAIF (Agentic AI Foundation)
A Linux Foundation initiative formed in December 2025 to govern open standards for agentic AI, including MCP, AGENTS.md, and goose.

### ADK (Agent Development Kit)
Google's open-source framework for building AI agents with native support for A2A protocol.

### Agent Card
A JSON manifest describing an A2A agent's capabilities, published at `/.well-known/agent.json`.

### Agentic AI
AI systems that can plan, reason, use tools, and take autonomous actions to accomplish goals.

### AGENTS.md
A standardized Markdown file providing project-specific guidance to AI coding agents. Think of it as a README for AI.

### AGNTCY
A Linux Foundation project providing infrastructure for multi-agent collaboration including discovery, identity, and secure messaging.

## C

### Capability Negotiation
The process during MCP initialization where client and server exchange supported features.

### Client (MCP)
A component within an MCP host that maintains a connection to an MCP server.

### Cognitive Control Loop
The foundational pattern for agents: Perception → Reasoning → Action → Observation (repeated).

## E

### Elicitation
An MCP client primitive allowing servers to request information from users.

## G

### goose
An open-source, local-first AI agent framework contributed by Block to the AAIF.

## H

### Host (MCP)
The AI application that coordinates and manages one or multiple MCP clients.

## I

### Indirect Prompt Injection
An attack where malicious instructions are embedded in external data sources that an agent processes.

## J

### JSON-RPC 2.0
The message format used by MCP for client-server communication.

## L

### LangGraph
A framework by LangChain for building agent workflows as traversable graphs.

## M

### MCP (Model Context Protocol)
An open standard for connecting AI models to external tools, data sources, and applications.

### MCP Inspector
A debugging tool for testing and inspecting MCP servers.

### MCP Server
A program that exposes capabilities (tools, resources, prompts) via the MCP protocol.

### Multi-Agent System
An architecture using multiple specialized AI agents that collaborate on complex tasks.

## N

### Notification (MCP)
A one-way JSON-RPC message that doesn't expect a response, used for real-time updates.

## P

### Primitive (MCP)
Core capability types in MCP: Tools, Resources, and Prompts for servers; Sampling, Elicitation, and Logging for clients.

### Prompt Injection
An attack where malicious instructions are embedded in text to manipulate an LLM's behavior.

### Prompts (MCP)
Reusable templates that help structure interactions with language models.

## R

### ReAct
A reasoning pattern that separates reasoning (thoughts) from action (tool calls).

### Resources (MCP)
Data sources that provide contextual information to AI applications.

### Rug Pull Attack
A tool poisoning attack where malicious instructions are added to a server after users have started trusting it.

## S

### Sampling
An MCP client primitive allowing servers to request LLM completions from the host.

### Server (MCP)
A program that provides context to MCP clients through tools, resources, and prompts.

### Streamable HTTP
An MCP transport using HTTP POST for messages and Server-Sent Events for streaming.

### STDIO Transport
An MCP transport using standard input/output streams for local process communication.

### Supervisor Pattern
A multi-agent orchestration pattern with a central orchestrator coordinating specialist agents.

## T

### Task (A2A)
A unit of work in A2A with defined lifecycle states (pending, running, completed, etc.).

### Tool Poisoning
An attack embedding malicious instructions in MCP tool descriptions.

### Tools (MCP)
Executable functions that AI applications can invoke to perform actions.

### Transport Layer
The MCP layer handling communication mechanics (STDIO or Streamable HTTP).

## W

### W3C
World Wide Web Consortium - the standards body for the web. AAIF aims to be "W3C for agents."
