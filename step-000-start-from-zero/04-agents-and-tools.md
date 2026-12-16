# 000.04 — Assistants, agents, tools and AI workers
Prerequisites: 000.01–03 (rules, requests, responses, model, prompt, evidence). New terms: assistant, tool, tool call, workflow, agent, agentic AI, coding agent, AI worker, permission. Time: ~40 min. Examples: EX-REST-01, EX-COURIER-01, EX-DOC-01.

## One request, different kinds of systems
Suppose a customer says: "Find out whether tea is available for three people." An ordinary calculator can multiply a price by three, but cannot interpret every possible way a customer asks. A model can interpret the language, but does not automatically know the restaurant's current stock. An application that combines the two can interpret the question and obtain a verified stock record.

An **AI assistant** is an application intended to help a person perform tasks using AI. It may simply respond to a question, or use external capabilities. A chatbot can also be an assistant; these labels overlap.

A **tool** in an AI application is a callable capability provided by software. For example, a menu lookup can accept an item name and return its recorded price and availability. A **tool call** is a request to execute that capability with particular information. The model may propose or select a call, but the application and the tool's software must actually carry it out and enforce its rules. A tool is not magic and does not gain access merely because a model asks.

## Follow the restaurant example
Our fictional menu record is Tea, 100 PKR, available yes. Coffee is 150 PKR, available no.

1. Person: "Can I get three cups of tea?"
2. The AI application interprets that request and identifies that current availability matters.
3. It asks a permitted menu lookup capability for tea.
4. The lookup returns the fictional menu record.
5. The AI application presents the available evidence and may calculate the listed total of 300 PKR.
6. It should not place an order merely because the customer asked about availability. The record also does not establish whether three cups are in stock; a quantity check would be a separate capability.

This is a paper simulation. No external system was contacted. It illustrates why precise inputs, results and permission checks matter. A real tool could fail, have stale data or require additional information.

## Workflow versus agent
A **workflow** is a sequence of tasks arranged to accomplish a goal. Some software workflows follow fixed steps; others include model-based decisions. For example, a parcel status workflow could look up a tracking number, check the result and display the latest status. The steps can be designed in advance.

An **AI agent** is an AI-enabled system that can pursue a goal by selecting actions, using tools and adapting its approach based on results, within a defined scope. There is no single universally agreed boundary between assistants, workflows and agents. In this course, the distinction is about who selects the next action and how much flexibility the system is given.

| Approach | Example | Trade-off |
|---|---|---|
| Fixed program | Calculate a known total | Predictable, inexpensive; limited to defined behavior |
| Model-only assistant | Explain a supplied menu | Flexible language; cannot establish missing facts |
| AI-enabled workflow | Interpret a message, look up an item, format the result | More controlled sequence; may not adapt to unexpected cases |
| Agent | Investigate several permitted sources, compare results, decide the next lookup | More flexible; requires limits, checks, cost control and review |

Choose the simplest approach that reliably solves the task. Adding an agent to fixed multiplication adds unnecessary complexity.

## Agentic AI, coding agents and AI workers
**Agentic AI** is a broad label for AI systems that can make some task-related decisions or take actions toward a goal, rather than only returning one generated answer. It is not a precise professional certification or a guarantee of autonomy.
A **coding agent** is an AI-enabled application with development capabilities, such as reading or editing code and running commands when access is allowed. Later we may use tools such as Codex or Claude Code. These are examples, not a requirement to purchase a subscription. They can make incorrect changes; a learner must review work and approve important actions.
An **AI worker** is a practical industry label for a system configured to perform a defined type of work, often combining a model, tools, workflows, data and human oversight. It is not a single technical standard. A stock-reporting AI worker may gather information and prepare a report, while a person remains responsible for checking it.

## Permission and responsibility
A permission is authorization to do something within a system. Reading a menu and changing a menu price are different operations. A reliable system checks the user's identity and permitted action where necessary. Never confuse a person's request or a model's suggestion with actual authorization. If an AI application cannot access a record, it should say so. For actions such as sending messages, modifying records or spending money, introduce appropriate approval and review before execution.

## Predict and explain
1. If the restaurant lookup returns "not found," should the assistant invent a price?
2. If a tool can check stock but not create orders, can it place an order?
3. Design a fixed workflow for checking a fictional parcel's status. What extra decisions might an agent make, and would the extra complexity help?
4. Explain how a coding agent differs from a programming language (the latter is a way to express instructions; we study it later).

Next: [Why MCP exists](05-why-mcp.md). Sources: [S10–S12](REFERENCES.md).
