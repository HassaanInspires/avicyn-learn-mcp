# Step 04 — AI assistants, agents and AI workers

**Before you begin:** Steps 00–03.  
**Goal:** understand how AI can use software tools, distinguish arranged workflows from more flexible agents, and identify the limits of permission.

## What if the AI could ask the stall itself?

Instead of repeatedly typing the tea-stall record into a chat, imagine that the AI application can ask a small program to look up a price. The program receives the item name, checks the record and returns the result.

A **tool** is a software capability that an AI application can request to use. For example, a menu lookup tool finds an item in a record. A **tool call** is a request to run that capability with particular information. The model can suggest which tool to use, but software must execute the request and enforce the rules.

Follow the fictional example:

1. You ask: "What is the price of tea?"
2. The AI application recognizes that it needs the record.
3. It requests the menu lookup for tea.
4. The lookup finds tea at 100 PKR.
5. The application presents the result to you.

This is a simulation. We have not connected a real model or stall.

An **AI assistant** is an application intended to help someone with tasks using AI. It may answer questions, use tools or help prepare content. The words assistant and chatbot can overlap.

## What is a workflow?

A **workflow** is a series of tasks arranged to achieve a goal.

For example, a parcel tracking application can follow a prepared sequence: receive a tracking number, check the record, display the status. A tea-stall application could follow a similarly prepared sequence: identify the drink, look it up, show the result.

Some workflows use AI at one or more stages. The steps can still be arranged by the developer in advance.

## What is an agent?

Suppose you ask: "Find a drink I can buy for under 120 PKR." Instead of being told exactly which item to look up, a system might choose to check the menu, compare prices and stock, then decide which result answers your question.

An **AI agent** is an AI-enabled system that can select actions and adapt its approach toward a goal within a defined scope. The distinction from an assistant or workflow is not always sharp. The useful question is: how much of the next action is chosen by the system, and how much is already fixed?

| Approach | What it does in the example |
|---|---|
| Ordinary program | Calculates a subtotal |
| Model-only assistant | Explains the supplied record |
| AI-enabled workflow | Follows arranged steps to look up an item |
| Agent | May choose which permitted lookups to make and when to stop |

More flexibility can help with varied tasks, but it can also increase errors, time and cost. Start with the simplest approach that works.

## Agentic AI, coding agents and AI workers

**Agentic AI** is a broad term for AI systems that can make task-related choices or take actions toward a goal. It is not a single formal standard.

A **coding agent** helps work on software. It may read files, explain or edit code and run commands when permitted. Codex and Claude Code are examples of this type of tool. We will learn how to use development tools safely later; no subscription is needed today.

An **AI worker** is an industry label for a system configured to perform a type of work. For example, an inventory-reporting system could gather records, prepare a summary and ask a person to review it. It may combine models, tools and workflows. It is not automatically reliable or completely autonomous.

## Being allowed to read is not being allowed to change

A **permission** defines what an operation is allowed to do. Our fictional lookup can read the record but cannot change prices or place orders. If you ask it to change tea's price to 1 PKR, the change must be refused. A model's suggestion is not permission.

Open the [tea-stall lab](../assets/tea-stall-demo.html) in a browser after downloading it. Use section 2 to try tea, coffee, juice, seven cups of tea and a price change. Press Next step to see the information flow. The page is a fixed simulation, not an actual AI system.

## Check your understanding

Explain why seven cups cannot be confirmed when five are recorded. What should happen when a record is missing? Give an example of a task for which a fixed workflow is sufficient, and explain when flexibility might be useful.

Next: [Step 05 — Software connections and MCP](../step-05-software-connections-and-mcp/README.md). [Sources](../learning-support/REFERENCES.md).
