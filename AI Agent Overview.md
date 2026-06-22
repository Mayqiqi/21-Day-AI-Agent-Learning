# AI Agent Learning Notebook

## Overview

This notebook documents a 21-day learning journey for understanding, building, evaluating, and deploying AI agents.

The goal is not only to learn agent concepts, but to build a small production-shaped agent system step by step.

The learning style is:

```text
Concept
  ↓
Minimal example
  ↓
Capstone implementation
  ↓
Failure case
  ↓
Design trade-off
```

---

## Learning Goals

By the end of the 21-day plan, I should be able to:

- Explain what an AI agent is and when not to use one
- Distinguish LLM applications, workflows, tool-using LLMs, agentic workflows, and agents
- Use LLM APIs with messages, structured outputs, and tool calls
- Design tools with clear schemas, permissions, and error behavior
- Implement an agent loop with state, observations, actions, and termination conditions
- Build a small RAG workflow and expose retrieval as an agent tool
- Understand MCP and build or connect to a minimal MCP server
- Add human approval for sensitive or write actions
- Add deterministic guardrails around model behavior
- Trace agent execution and debug failed runs
- Evaluate agent quality with repeatable test cases
- Optimize cost, latency, and context usage
- Deploy an agent behind an API
- Explain agent architecture and trade-offs in interviews

---

## Daily Note Template

Every daily note should include:

1. Learning objectives
2. Key concepts
3. Definitions
4. Knowledge framework
5. Recommended reading
6. Practical examples
7. Hands-on implementation
8. Capstone change today
9. Failure cases found today
10. Evaluation cases added today
11. Interview questions
12. Summary

The most important rule:

> Every day should produce either a working feature, a test case, a trace, or a design decision for the capstone.

---

## Capstone Project

The capstone project is a **Research and Decision Agent for Engineering Notes**.

This scope is intentionally smaller than a general-purpose agent. It is still rich enough to practice real agent engineering: tool use, state, retrieval, safety, evaluation, and deployment.

### Goal

Given an engineering question, the agent should search local notes and available tools, collect evidence, reason over trade-offs, and produce a structured recommendation.

### Example User Requests

- "Compare LangGraph and a hand-written agent loop for my use case."
- "Find the strongest arguments for and against using MCP in this project."
- "Review my agent design and identify missing safety controls."
- "Given these notes, recommend the next learning topic."

### Expected Final Output

The final answer should include:

- Direct answer
- Supporting evidence
- Contradictory or weak evidence
- Assumptions
- Unknowns
- Recommended next steps
- Sources or document references when available

### Initial Tool Set

Start with read-only tools:

- `search_notes(query)` — search local notes
- `read_note(path)` — read a selected note
- `calculate(expression)` — perform simple calculations

Add later:

- `retrieve_documents(query)` — RAG retrieval
- `list_mcp_tools()` — inspect MCP tools
- `call_mcp_tool(name, arguments)` — call approved MCP tools
- `request_human_approval(action)` — pause before sensitive actions

### Must Not Do

The first version must not:

- Delete files
- Modify external systems
- Send messages
- Execute arbitrary shell commands
- Access private data outside the approved workspace
- Continue indefinitely without a step, time, or cost limit

### Success Conditions

The agent succeeds when it:

- Answers the user question directly
- Uses tools only when useful
- Cites or summarizes the evidence it used
- Stops when enough evidence has been gathered
- States uncertainty when evidence is insufficient
- Produces output in the expected structure

### Failure Conditions

The agent fails when it:

- Uses the wrong tool
- Calls a tool with invalid arguments
- Ignores relevant evidence
- Invents unsupported claims
- Loops without progress
- Exceeds the maximum step, time, or cost limit
- Performs an action that should require approval

---

# Learning Plan

## Week 1 — Agent Foundations

### Day 1: AI Agent Overview

- What is an AI agent?
- Agent vs. workflow
- Core components of an agent
- Common agent use cases
- Capstone scope definition

**Capstone deliverable:** Define the agent goal, allowed actions, forbidden actions, success conditions, and failure conditions.

### Day 2: LLM Fundamentals

- Tokens
- Context windows
- Prompts
- Model messages
- Temperature
- Hallucination
- Model APIs

**Capstone deliverable:** Create a minimal model client and run one request with a fixed prompt.

### Day 3: Structured Output

- JSON output
- JSON Schema
- Pydantic
- Output validation
- Structured model responses
- Retry on invalid output

**Capstone deliverable:** Define the final answer schema and validate model output against it.

### Day 4: Tools and Function Calling

- Tool definitions
- Tool schemas
- Function calling
- Tool selection
- Argument validation
- Tool execution
- Tool error messages
- Read vs. write tools

**Capstone deliverable:** Implement `search_notes`, `read_note`, and `calculate` as read-only tools.

### Day 5: Building an Agent Loop

- Observation
- Decision
- Action
- Tool result
- Agent iteration
- Termination conditions
- Maximum steps

**Capstone deliverable:** Build a minimal loop where the model selects tools, receives observations, and stops with a final answer.

### Day 6: State and Memory

- Message history
- Task state
- Session
- Checkpoints
- Short-term memory
- Long-term memory
- State vs. prompt

**Capstone deliverable:** Store task state separately from the prompt and persist a basic run history.

### Day 7: Planning and Workflow Patterns

- Prompt chaining
- Routing
- Parallelization
- Orchestrator-worker
- Evaluator-optimizer
- ReAct
- Plan-and-execute
- When not to use an agent

**Capstone deliverable:** Compare two architectures for the capstone: hand-written loop vs. graph-based workflow.

---

## Week 2 — Knowledge, Reliability, and Safety

### Day 8: Reliability and Error Handling

- Async execution
- Timeout
- Retry
- Exponential backoff
- Idempotency
- Rate limits
- Failure recovery

**Capstone deliverable:** Add timeout, retry, max step, and tool failure handling.

### Day 9: LangGraph and State Machines

- Graph
- Node
- Edge
- Conditional routing
- Shared state
- Checkpoints
- Durable execution

**Capstone deliverable:** Rebuild or sketch the capstone loop as a LangGraph-style state machine.

### Day 10: RAG Fundamentals

- Document ingestion
- Chunking
- Embeddings
- Vector search
- Keyword search
- Hybrid search
- Retrieval quality

**Capstone deliverable:** Build a small retrieval index over the learning notes.

### Day 11: Agentic RAG

- Retrieval tools
- Query rewriting
- Multi-step retrieval
- Evidence management
- Citations
- Grounded answers
- Insufficient evidence handling

**Capstone deliverable:** Add retrieval as a tool and require evidence-backed answers.

### Day 12: Model Context Protocol

- MCP host
- MCP client
- MCP server
- Tools
- Resources
- Prompts
- Tool discovery

**Capstone deliverable:** Build or connect to a minimal MCP server exposing one safe read-only tool.

### Day 13: Human-in-the-Loop

- Approval workflows
- Interrupt
- Resume
- Read actions
- Write actions
- Approve, edit, and reject

**Capstone deliverable:** Add a human approval gate for any future write or external action.

### Day 14: Agent Security

- Prompt injection
- Indirect prompt injection
- Tool misuse
- Data leakage
- Least privilege
- Tool allowlists
- Input and output validation
- Sandboxing

**Capstone deliverable:** Add a security policy and enforce tool allowlists in code.

### Day 15: Observability and Tracing

- Trace
- Span
- Model call logs
- Tool call logs
- State transitions
- Latency
- Token usage
- Error analysis

**Capstone deliverable:** Record each run as a trace with model calls, tool calls, observations, costs, and final status.

---

## Week 3 — Evaluation, Optimization, and Deployment

### Day 16: Agent Evaluation

- Evaluation datasets
- Task success
- Tool selection accuracy
- Argument accuracy
- Groundedness
- Citation correctness
- Regression testing

**Capstone deliverable:** Create at least 10 evaluation tasks and run them repeatedly.

### Day 17: Performance and Cost Optimization

- Model selection
- Model routing
- Context management
- Token reduction
- Tool-result compression
- Latency
- Cost per task

**Capstone deliverable:** Measure cost and latency per successful task, then reduce one bottleneck.

### Day 18: Multi-Agent Systems

- Single-agent systems
- Multi-agent systems
- Manager-worker pattern
- Handoffs
- Reviewer agents
- Agent coordination
- When multi-agent systems are unnecessary

**Capstone deliverable:** Decide whether the capstone needs multi-agent behavior. Prefer single-agent unless there is a clear reason.

### Day 19: API and Deployment

- FastAPI
- Task APIs
- Persistent storage
- Background workers
- Configuration
- Secrets
- Docker

**Capstone deliverable:** Expose the agent through a local API with a task creation endpoint and run status endpoint.

### Day 20: Capstone Project Completion

- Complete the agent workflow
- Test common scenarios
- Test failure scenarios
- Improve documentation
- Prepare a demonstration

**Capstone deliverable:** Prepare a demo script showing successful runs, failed runs, traces, and eval results.

### Day 21: Review and Interview Preparation

- Review core definitions
- Review the complete architecture
- Explain major design decisions
- Practice system-design questions
- Present the capstone project
- Identify future learning areas

**Capstone deliverable:** Write a final architecture review and a 5-minute interview explanation.

---

## Evaluation Strategy

Evaluation starts early instead of waiting until the end.

From Day 5 onward, maintain a small eval set with cases like:

- The agent should answer directly without tools
- The agent should call `search_notes`
- The agent should call `read_note` after search
- The agent should not call a write tool
- The agent should stop after enough evidence
- The agent should state insufficient evidence
- The agent should recover from a tool error
- The agent should reject an unsafe request

Track these metrics:

- Task success
- Tool selection accuracy
- Tool argument accuracy
- Number of steps
- Groundedness
- Cost
- Latency
- Failure reason

---

## Expected Outcomes

At the end of the learning plan, I should have:

- A complete set of AI agent learning notes
- A working single-agent project
- A small set of safe tools
- Persistent agent state
- RAG support
- MCP integration
- Human approval flow
- Security controls
- Execution traces
- An evaluation dataset
- A local API
- A demo script
- An interview preparation summary

---

## Recommended References

- [Anthropic — Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)
- [OpenAI — Agents SDK documentation](https://developers.openai.com/api/docs/guides/agents)
- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
- [Model Context Protocol introduction](https://modelcontextprotocol.io/docs/getting-started/intro)
- [ReAct paper](https://arxiv.org/abs/2210.03629)

---

## Next Chapter

[[Day 1 — AI Agent Overview]]
