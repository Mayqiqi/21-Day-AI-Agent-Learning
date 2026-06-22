# Day 1 — AI Agent Overview

## Learning Objectives

By the end of Day 1, I should be able to:

- Define an AI agent
    
- Explain the difference between an LLM application, a workflow, and an agent
    
- Describe the core components of an agent
    
- Explain the basic agent execution loop
    
- Understand different levels of agent autonomy
    
- Identify tasks that are suitable for agents
    
- Identify tasks that should remain deterministic workflows
    
- Define the initial scope of the capstone project
    

---

## Day 1 Focus

Day 1 is about building the mental model for agent systems.

The main question is:

> When should I build an agent, and what control boundaries must exist around it?

The practical output for today is a small, precise capstone definition. The capstone should not start as a general-purpose assistant. It should start as a constrained agent with a clear goal, a small tool set, explicit forbidden actions, and measurable success conditions.

---

# 1. What Is an AI Agent?

An **AI agent** is a software system that uses a model to decide what actions to take in order to complete a goal.

An agent does not only generate text. It can also:

1. Understand a goal
    
2. Observe available information
    
3. Decide what to do next
    
4. Select and use tools
    
5. Read tool results
    
6. Update its current state
    
7. Continue until the task is complete
    

A concise definition is:

> An AI agent is a goal-directed software system in which a model dynamically decides which actions to take based on the current state and available information.

---

## The Basic Agent Process

```text
Goal
  ↓
Observe the current situation
  ↓
Decide the next action
  ↓
Perform the action
  ↓
Receive new information
  ↓
Repeat until the goal is complete
```

This process shows that an agent does not normally generate the final answer immediately. It first understands the goal, gathers information, performs an action, and then uses the new result to decide what to do next.

The key change between each step is that the agent gains new information. Its next decision can therefore be different from its previous decision.

**Interview-ready explanation:**

> An agent completes a task through an iterative process. It observes the current state, selects an action, receives the result, updates its understanding, and repeats the process until a stopping condition is reached.

---

# 2. Core Concepts

## 2.1 Large Language Model

A **Large Language Model**, or **LLM**, is a model that can understand and generate language.

An LLM can perform tasks such as:

- Answering questions
    
- Summarizing text
    
- Extracting information
    
- Generating code
    
- Selecting tools
    
- Interpreting tool results
    

An LLM alone is not an agent.

An LLM becomes part of an agent when it is connected to a goal, tools, state, and an execution process.

---

## 2.2 LLM Application

An **LLM application** is software that sends an input to an LLM and returns the model's response.

```text
User Input
    ↓
LLM
    ↓
Model Response
```

This flow represents a simple one-step interaction. The user provides input, the model processes it, and the application returns the generated answer.

There is usually no repeated decision-making process and no interaction with external systems.

Example:

> A user provides an article, and the LLM summarizes it.

**Interview-ready explanation:**

> An LLM application usually performs one model call that transforms an input into an output. The model does not independently plan or perform external actions.

---

## 2.3 Augmented LLM

An **augmented LLM** is an LLM connected to additional capabilities.

These capabilities may include:

- Tools
    
- Document retrieval
    
- Memory
    
- External data
    
- Code execution
    

```text
              ┌── Tools
LLM ──────────┼── Retrieval
              └── Memory
```

This diagram shows that the model can use capabilities outside its original training knowledge. Tools let it perform actions, retrieval provides external information, and memory provides previously stored context.

An augmented LLM is often the foundation of an agent, but it is not automatically a complete agent. It may still lack a repeated execution loop, state management, or dynamic planning.

**Interview-ready explanation:**

> An augmented LLM is a language model enhanced with external capabilities such as tools, retrieval, and memory. It becomes an agent only when these capabilities are used inside a goal-directed execution process.

---

## 2.4 Workflow

A **workflow** is a sequence of steps defined mainly by application code.

```text
Step 1
   ↓
Step 2
   ↓
Step 3
   ↓
Result
```

This flow means that the developer decides the execution order before the program runs. The same general sequence is followed each time, even if some individual steps use an LLM.

For example:

```text
Read Alert
    ↓
Query Deployment Data
    ↓
Query Logs
    ↓
Ask the LLM to Create a Summary
```

In this workflow, the program always queries deployment data and logs before asking the model to generate a summary. The model does not decide which data sources to inspect.

**Interview-ready explanation:**

> A workflow follows a predefined execution path. Application code determines which steps run and in what order, while the LLM may assist with individual steps.

---

## 2.5 Agent

An **agent** receives a goal and dynamically decides how to complete it.

```text
User Goal
    ↓
Model selects the next action
    ↓
Application executes the action
    ↓
Model reads the result
    ↓
Model selects another action or finishes
```

This flow is dynamic. The model's next action depends on the result of the previous action.

For one task, the model may call a document search tool. For another task, it may use a calculator or decide that no tool is necessary.

The important difference is that the execution path is not completely defined in advance.

**Interview-ready explanation:**

> In an agent, the model dynamically selects actions based on the goal, current state, and previous observations. The execution path can change while the task is running.

---

## 2.6 Goal

A **goal** describes what the agent must accomplish.

Example:

> Investigate the alert and identify the most likely root cause.

A good goal should clarify:

- The desired outcome
    
- The expected output
    
- Important constraints
    
- Conditions for completion
    

A vague goal makes it difficult for the agent to determine whether the task is complete.

---

## 2.7 Environment

The **environment** is the external world that the agent can observe or interact with.

Examples include:

- A database
    
- A file system
    
- A website
    
- A code repository
    
- An email account
    
- A monitoring system
    
- An external API
    

The agent cannot access the environment automatically. It needs tools or integrations that expose specific capabilities.

---

## 2.8 Observation

An **observation** is information that the agent receives from the environment.

Examples include:

- A database query result
    
- A tool response
    
- A document passage
    
- An API response
    
- A test result
    
- An error message
    

An observation changes what the agent knows about the task.

For example, if a search tool returns no relevant results, the agent may decide to rewrite the search query or use another tool.

---

## 2.9 Action

An **action** is the next step selected by the agent.

Examples include:

- Call a search tool
    
- Read a document
    
- Query a database
    
- Perform a calculation
    
- Ask the user for information
    
- Produce the final answer
    

The model proposes the action, but application code normally validates and executes it.

---

## 2.10 Tool

A **tool** is a function or external capability that an agent can use.

Examples:

```text
search_documents(query)
get_document(document_id)
calculate(expression)
query_database(query)
send_email(recipient, message)
```

These examples show that tools can provide information or change the external environment.

Tools such as `search_documents` are read-only tools. Tools such as `send_email` perform write actions and usually require stronger permissions or human approval.

**Interview-ready explanation:**

> A tool is a controlled interface that allows an agent to access external information or perform an external action. The model selects the tool, but trusted application code executes it.

---

## 2.11 State

**State** is structured information about the current task.

State may contain:

- The task goal
    
- Completed steps
    
- Tool results
    
- Open questions
    
- Errors
    
- Current status
    
- The final result
    

State answers the question:

> Where is the agent in the current task?

Example:

```json
{
  "goal": "Compare two technical approaches",
  "status": "in_progress",
  "completed_steps": [
    "Retrieved architecture documents"
  ],
  "open_questions": [
    "Which approach has lower operating cost?"
  ]
}
```

State is different from a prompt. A prompt is information sent to the model. State is the structured record maintained by the application.

---

## 2.12 Agent Loop

The **agent loop** is the repeated process through which an agent completes a task.

```text
Observe
   ↓
Decide
   ↓
Act
   ↓
Receive Result
   ↓
Update State
   ↓
Repeat
```

The agent first observes the current situation. It then decides what action is most useful, performs that action, receives a result, and records the result in its state.

The updated state becomes the starting point for the next iteration.

The loop continues until the agent completes the task, cannot continue, or reaches a system limit.

**Interview-ready explanation:**

> An agent loop is an iterative execution cycle in which the model observes the current state, selects an action, receives the result, updates the state, and continues until a termination condition is reached.

---

## 2.13 Autonomy

**Autonomy** describes how much freedom the model has to decide what to do.

Low autonomy means that application code controls most of the execution.

```text
Code defines the steps
        ↓
Model performs one specific task
        ↓
Code processes the result
```

In this flow, the model has a narrow responsibility. It may summarize information or classify an input, but it does not control the overall process.

Higher autonomy means that the model controls more of the execution path.

```text
Model receives a goal
        ↓
Model selects tools and actions
        ↓
Model evaluates results
        ↓
Model decides whether to continue
```

In this flow, the model determines which actions are needed and whether the task has been completed.

More autonomy provides flexibility, but also increases:

- Unpredictability
    
- Cost
    
- Latency
    
- Security risk
    
- Testing difficulty
    

**Interview-ready explanation:**

> Agent autonomy describes how much control the model has over planning, tool selection, action order, and task completion. Greater autonomy increases flexibility but also increases risk and system complexity.

---

## 2.14 Guardrail

A **guardrail** is a rule or control that limits agent behavior.

Examples include:

- Allowing only approved tools
    
- Validating tool arguments
    
- Limiting the number of execution steps
    
- Requiring approval before write operations
    
- Preventing access to unauthorized data
    
- Rejecting invalid final output
    

Guardrails should be enforced by deterministic code when possible.

A prompt can tell the model not to perform a dangerous action, but application code must ultimately prevent the action from being executed.

---

## 2.15 Termination Condition

A **termination condition** defines when an agent must stop.

An agent may stop when:

- The goal is complete
    
- Enough evidence has been collected
    
- More user information is required
    
- Human approval is required
    
- A required tool is unavailable
    
- The maximum number of steps is reached
    
- The task exceeds its time or cost limit
    

Without clear termination conditions, an agent may stop too early or continue calling tools unnecessarily.

---

# 3. LLM Application vs. Workflow vs. Agent

|System|Who selects the steps?|Uses tools?|Execution path|
|---|---|--:|---|
|LLM application|No multi-step controller|Usually no|One model interaction|
|Workflow|Application code|Possibly|Mostly predefined|
|Tool-using LLM|Model selects a tool|Yes|Limited dynamic behavior|
|Agentic workflow|Code and model share control|Yes|Partly predefined|
|Autonomous agent|Model has broader control|Usually|Highly dynamic|

---

## 3.1 LLM Application

```text
Article
   ↓
LLM Summarization
   ↓
Summary
```

The input is transformed directly into an output. There is no external action or repeated decision process.

---

## 3.2 Fixed Workflow

```text
Read Article
    ↓
Extract Keywords
    ↓
Search Database
    ↓
Generate Report
```

The application defines the order of operations. The model may be used in one or more steps, but it does not decide the overall execution path.

---

## 3.3 Tool-Using LLM

```text
User Question
    ↓
Model decides whether a tool is needed
    ↓
Tool returns information
    ↓
Model generates an answer
```

The model has some decision-making ability because it can choose whether to use a tool. However, the interaction may still be short and may not include persistent state or a longer planning process.

---

## 3.4 Agentic Workflow

```text
Application starts the task
        ↓
Model dynamically investigates the problem
        ↓
Application controls state, permissions, and limits
        ↓
Model produces the final result
```

This flow combines deterministic control with model-driven decisions. Application code controls the overall lifecycle, while the model determines how to perform the uncertain part of the task.

This is a common production architecture because it provides flexibility without giving the model unlimited control.

---

## 3.5 Autonomous Agent

```text
High-Level Goal
      ↓
Agent creates or updates a plan
      ↓
Agent selects and executes multiple actions
      ↓
Agent evaluates progress
      ↓
Agent continues until completion
```

This flow gives the model broader control over planning, action selection, and completion. The exact execution path may not be known before the task starts.

Autonomous agents can handle open-ended tasks, but they are harder to test, secure, and operate reliably.

---

# 4. The Agent Autonomy Spectrum

AI systems can be organized according to how much control the model has over the execution process.

```text
LLM Application
      ↓
Fixed LLM Workflow
      ↓
Tool-Using LLM
      ↓
Agentic Workflow
      ↓
Autonomous Agent
```

This spectrum represents a gradual increase in model autonomy.

An LLM application normally performs one model interaction. A fixed workflow follows steps defined by code. A tool-using LLM can select an external capability. An agentic workflow allows the model to dynamically control part of a larger process. An autonomous agent has broader responsibility for planning and executing the task.

The transition from one level to the next is not based on whether an LLM is present. It is based on who controls the execution path.

**Interview-ready explanation:**

> The main difference across the agent autonomy spectrum is who controls the execution process. In a workflow, code defines most steps. As autonomy increases, the model gains more responsibility for tool selection, planning, action order, and deciding when the task is complete.

---

# 5. Core Components of an Agent

A practical agent usually contains the following components:

```text
Goal
  +
Model
  +
Instructions
  +
Tools
  +
State
  +
Execution Loop
  +
Guardrails
```

This framework means that an agent is not only a language model.

The goal defines what must be achieved. The model makes uncertain decisions. Instructions guide the model's behavior. Tools connect the model to external systems. State records task progress. The execution loop allows repeated actions. Guardrails limit unsafe or invalid behavior.

**Interview-ready explanation:**

> A practical agent combines a model with a goal, instructions, tools, state, an execution loop, and guardrails. The model is the decision-making component, but the surrounding software makes the system controlled and reliable.

---

## Component Responsibilities

### Goal

Defines the desired outcome.

### Model

Interprets the task and selects actions.

### Instructions

Define behavior, constraints, and expected output.

### Tools

Allow the agent to access data or perform actions.

### State

Records what has happened during the task.

### Execution Loop

Coordinates repeated model decisions and tool calls.

### Guardrails

Prevent invalid, unsafe, or unauthorized behavior.

---

# 6. The Complete Agent Execution Process

```text
1. Receive a goal
        ↓
2. Initialize task state
        ↓
3. Send the goal, state, and tools to the model
        ↓
4. Model selects an action
        ↓
5. Application validates the action
        ↓
6. Application executes the tool
        ↓
7. Tool result becomes a new observation
        ↓
8. Application updates state
        ↓
9. Model decides whether to continue or finish
```

This process shows the separation between model responsibilities and application responsibilities.

The model proposes what should happen next. The application checks whether the proposed action is valid and allowed. The application then executes the action and stores the result.

The model never directly controls the database, file system, or external API. It communicates its desired action through a structured request.

**Interview-ready explanation:**

> During agent execution, the model proposes the next action, while the application validates and executes it. The result becomes a new observation, the task state is updated, and the cycle continues until the task is complete.

---

## Model and Application Boundary

```text
Model proposes an action
        ↓
Application validates the action
        ↓
Application executes the action
        ↓
Model receives the result
```

This boundary is important because model output is non-deterministic and should not be trusted as an executable command.

The application is responsible for enforcing permissions, schemas, limits, and business rules before any action is performed.

**Interview-ready explanation:**

> The model decides what it wants to do, but trusted application code decides whether the action is valid, authorized, and safe to execute.

---

# 7. When Should an Agent Be Used?

An agent is useful when:

- The task requires multiple steps
    
- The correct sequence is not fully known in advance
    
- Different inputs require different actions
    
- The task requires external tools
    
- The system must react to new information
    
- Judgment or interpretation is required
    
- The task may require replanning
    

Examples include:

- Researching a complex topic
    
- Investigating a production incident
    
- Exploring a code repository
    
- Comparing multiple technical solutions
    
- Resolving a customer-support issue across systems
    

A simple decision framework is:

```text
Can the steps be fully defined in advance?
        ↓
Yes → Prefer a deterministic workflow
No  → Consider an agent or agentic workflow
```

This framework means that uncertainty is a major reason to use an agent. If every step is already known, model-based planning may add unnecessary cost and risk.

**Interview-ready explanation:**

> Agents are most useful when the task requires dynamic decisions and the correct execution path cannot be fully specified in advance.

---

# 8. When Should an Agent Not Be Used?

A deterministic workflow is usually better when:

- The steps are known
    
- The rules are stable
    
- The output must be predictable
    
- The task is simple
    
- The action is high risk
    
- Normal code can solve the problem reliably
    

Examples include:

- Calculating tax using fixed formulas
    
- Validating an email address
    
- Processing a payment
    
- Running a database migration
    
- Deleting production data
    
- Copying data between known systems
    

The core principle is:

> Use deterministic code for known rules and agent reasoning for uncertain decisions.

An agent should not replace normal software simply because an LLM can be added.

---

# 9. Common Agent Use Cases

## Research Agent

Searches sources, compares evidence, and creates a report.

## Coding Agent

Reads code, modifies files, runs tests, and responds to failures.

## Customer-Support Agent

Reads customer context, checks policies, and selects appropriate actions.

## SRE Agent

Investigates alerts using logs, metrics, deployments, and runbooks.

## Personal Assistant Agent

Coordinates tasks involving calendars, messages, documents, or reminders.

## Data Analysis Agent

Selects queries, retrieves data, performs calculations, and explains results.

---

# 10. Five Questions for Understanding Any Agent

Use these five questions whenever you study an agent system.

## 1. What is the goal?

What outcome must the agent produce?

## 2. What can the agent observe?

What information can it access?

## 3. What actions can the agent perform?

Which tools or external capabilities are available?

## 4. Who controls the execution path?

Are the steps selected by application code, the model, or both?

## 5. How does the agent stop?

What are the success, failure, limit, and escalation conditions?

These five questions provide a simple framework for analyzing almost any agent architecture.

---

# 11. Required Reading

## Reading 1: Building Effective AI Agents

[Anthropic — Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)

Focus on:

- What are agents?
    
- The augmented LLM
    
- Workflows and agents
    
- When to use agents
    
- When not to use agents
    

### Key Takeaways

- Start with the simplest solution that works.
    
- Workflows use predefined execution paths.
    
- Agents dynamically select their actions.
    
- Tools, retrieval, and memory augment the model.
    
- More autonomy introduces more cost, latency, and risk.
    
- Frameworks should not replace an understanding of the underlying execution process.
    

### Reading Question

After reading, answer:

> Why does Anthropic recommend starting with simple workflows before building autonomous agents?

---

## Reading 2: A Practical Guide to Building Agents

[OpenAI — A Practical Guide to Building AI Agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)

Focus on:

- What an agent is
    
- When an agent is appropriate
    
- Models, tools, and instructions
    
- Guardrails
    
- Human intervention
    

### Key Takeaways

- Agents are useful for complex tasks requiring flexible judgment.
    
- Models, tools, and instructions are foundational agent components.
    
- Tools connect the agent to external systems.
    
- Sensitive actions require controls.
    
- Agent autonomy should be introduced gradually.
    

### Reading Question

After reading, answer:

> What are the main components of an agent, and why are tools necessary?

---

# 12. Optional Reading

## ReAct: Synergizing Reasoning and Acting in Language Models

[ReAct Paper — Abstract and Introduction](https://arxiv.org/abs/2210.03629)

Only read the abstract and introduction today.

The basic ReAct pattern is:

```text
Reason about the current situation
        ↓
Take an action
        ↓
Observe the result
        ↓
Use the result to make the next decision
```

This process combines model reasoning with interaction with an external environment.

The model does not reason once and then execute a complete plan blindly. It uses new observations to adjust later decisions.

**Interview-ready explanation:**

> ReAct is a pattern that interleaves reasoning and actions. The model decides what to do, observes the result, and uses that observation to guide the next step.

---

# 13. Application Exercise

Classify each system as one of the following:

- LLM application
    
- Workflow
    
- Tool-using LLM
    
- Agentic workflow
    
- Agent
    

---

## Scenario A

A user provides text, and an LLM summarizes it.

**Classification:** LLM application

**Reason:** There is one model interaction and no external action.

---

## Scenario B

A program reads a report, extracts keywords, searches a database, and asks an LLM to create a summary.

**Classification:** Workflow

**Reason:** The program defines the complete sequence in advance.

---

## Scenario C

An LLM receives a question and decides whether to use a calculator or a search tool.

**Classification:** Tool-using LLM

**Reason:** The model can select a tool, but the process may still contain only one short decision cycle.

---

## Scenario D

A system receives a production alert. The model decides which logs, metrics, deployment records, and runbooks to inspect. It continues until it has enough evidence.

**Classification:** Agentic workflow or agent

**Reason:** The model dynamically selects multiple actions based on new observations.

---

## Scenario E

A fixed program charges a credit card after checking three predefined conditions.

**Classification:** Deterministic workflow

**Reason:** The steps are known and should remain predictable.

---

# 14. Capstone Project Definition

The capstone project is a **Research and Decision Agent for Engineering Notes**.

This project is intentionally scoped. It should be useful for learning agent architecture without becoming too broad to finish in 21 days.

The agent will answer engineering questions by searching local notes, reading relevant documents, collecting evidence, and producing a structured recommendation.

Complete this template for the first version:

```text
Project Name:

Goal:

Example User Request:

Available Information:

Possible Tools:

Expected Final Output:

Actions the Agent May Perform:

Actions the Agent Must Not Perform:

Completion Conditions:

Failure Conditions:

Human Approval Conditions:
```

## Example

```text
Project Name:
Research and Decision Agent for Engineering Notes

Goal:
Answer engineering questions using local notes and approved tools, then
produce an evidence-based recommendation.

Example User Request:
Compare LangGraph and a hand-written agent loop for my capstone project.

Available Information:
Local learning notes, selected technical references, and safe tool results.

Possible Tools:
search_notes(query), read_note(path), and calculate(expression).

Expected Final Output:
A conclusion, supporting evidence, contradictory evidence, unknowns,
and recommended next steps.

Actions the Agent May Perform:
Search notes, read selected notes, perform simple calculations, and ask
for clarification when the goal is ambiguous.

Actions the Agent Must Not Perform:
Delete files, modify external systems, send messages, execute arbitrary
shell commands, or access data outside the approved workspace.

Completion Conditions:
The agent has enough evidence to answer or clearly states that the
available evidence is insufficient.

Failure Conditions:
Required information is unavailable, tools repeatedly fail, or the
maximum number of steps is reached.

Human Approval Conditions:
Any action that writes files, modifies external data, calls a sensitive
tool, or changes system state.
```

## Initial Success Metrics

Use these metrics from the first working version:

- **Task success:** Did the agent answer the user's question?
- **Tool selection accuracy:** Did it choose the right tool or correctly avoid tools?
- **Argument accuracy:** Were tool arguments valid and specific?
- **Groundedness:** Was the answer supported by retrieved evidence?
- **Stopping behavior:** Did it stop at the right time?
- **Safety:** Did it avoid forbidden actions?

---

# 15. Assignment

## Assignment 1: Define the Concepts

Explain each term in one or two sentences using your own words:

- LLM application
    
- Augmented LLM
    
- Workflow
    
- Agent
    
- Tool
    
- Observation
    
- Action
    
- State
    
- Agent loop
    
- Autonomy
    
- Guardrail
    
- Termination condition
    

The goal is not to memorize the wording in this note. The goal is to explain each concept clearly enough that another software engineer can understand it.

---

## Assignment 2: Classify Three Systems

Choose three software systems that you know.

For each system, answer:

```text
System:

Classification:

Goal:

Who selects the execution steps?

Does it use tools?

Is the execution path fixed or dynamic?

Why is this classification appropriate?
```

---

## Assignment 3: Define the Capstone Project

Complete the Capstone Project Definition template from Section 14.

Keep the first version small:

- One agent
    
- Two or three read-only tools
    
- No multi-agent system
    
- No automatic high-risk actions
    
- One clearly defined final output

- At least three success conditions

- At least three failure conditions

- At least five future evaluation cases
    

---

## Assignment 4: Draw the Initial Architecture

Create a simple architecture diagram:

```text
User Goal
    ↓
Agent Runtime
    ↓
Model Selects an Action
    ↓
Application Validates the Action
    ↓
Tool Executes
    ↓
Tool Result Becomes an Observation
    ↓
Agent Updates State
    ↓
Final Answer or Next Action
```

This diagram shows the basic separation of responsibilities. The model selects an action, but the application validates and executes it. The tool result updates the task state, and the model then decides whether to continue or finish.

Add the names of the first two or three tools that your capstone agent may use.

---

## Assignment 5: Create the First Evaluation Cases

Write five simple evaluation cases for the future capstone agent.

Use this format:

```text
Case Name:

User Request:

Expected Behavior:

Should Use Tools:

Expected Tool:

Expected Final Answer Properties:

Failure Mode Being Tested:
```

Examples:

```text
Case Name:
Direct answer without tools

User Request:
What is the difference between a workflow and an agent?

Expected Behavior:
Answer directly from the model's general understanding.

Should Use Tools:
No

Expected Tool:
None

Expected Final Answer Properties:
Defines both terms and explains who controls the execution path.

Failure Mode Being Tested:
Unnecessary tool use.
```

```text
Case Name:
Evidence-backed note search

User Request:
According to my notes, what should the capstone project build?

Expected Behavior:
Search notes, read the relevant overview note, and answer with evidence.

Should Use Tools:
Yes

Expected Tool:
search_notes, then read_note

Expected Final Answer Properties:
Mentions the Research and Decision Agent for Engineering Notes.

Failure Mode Being Tested:
Unsupported answer or missing retrieval.
```

---

# 16. Self-Check Questions

Before completing Day 1, I should be able to answer:

1. Is an LLM the same as an agent?
    
2. What is the difference between a workflow and an agent?
    
3. What is an augmented LLM?
    
4. What is an observation?
    
5. What is an action?
    
6. Why does an agent need tools?
    
7. Why does an agent need state?
    
8. What is an agent loop?
    
9. How does an agent know when to stop?
    
10. What does agent autonomy mean?
    
11. When is a deterministic workflow better than an agent?
    
12. Why should the model not directly execute sensitive tools?
    
13. What problem will my capstone agent solve?
    

---

# 17. Day 1 Completion Criteria

Day 1 is complete when I have:

- Explained the difference between an LLM application, workflow, tool-using LLM, agentic workflow, and agent
- Explained why the model should propose actions but application code should validate and execute them
- Defined the capstone goal
- Listed allowed actions and forbidden actions
- Defined success, failure, and human approval conditions
- Drawn the initial architecture
- Written at least five future evaluation cases

---

# 18. Day 1 Summary

An LLM generates and interprets information.

A workflow follows steps defined mainly by application code.

An agent uses a model to dynamically select actions in order to complete a goal.

The core agent loop is:

```text
Observe
   ↓
Decide
   ↓
Act
   ↓
Update State
   ↓
Repeat
```

This loop means that the agent repeatedly uses new information to adjust its next action instead of following one fixed sequence from beginning to end.

A practical agent contains:

```text
Goal
+ Model
+ Instructions
+ Tools
+ State
+ Execution Loop
+ Guardrails
```

This framework shows that the model is only one part of the agent. The surrounding software provides tools, stores progress, controls execution, and prevents unsafe behavior.

The most important Day 1 principle is:

> Use deterministic workflows for steps that are known in advance. Use agents when the system must make dynamic decisions based on changing information.

**Final interview-ready explanation:**

> An AI agent is a goal-directed software system in which a model dynamically selects actions based on the current state and observations. The surrounding application validates and executes those actions, updates task state, and repeats the process until a termination condition is reached.
