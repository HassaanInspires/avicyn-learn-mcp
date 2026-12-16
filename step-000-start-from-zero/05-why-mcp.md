# 000.05 — Why MCP exists: connecting AI with useful capabilities
Prerequisites: 000.01–04 (requests/responses, model, assistant, tools, permissions). New terms: interface, API, integration, protocol, host, client, server, MCP, connector. Time: ~35 min. Example IDs: EX-REST-01, EX-LIB-01.

## The problem before the acronym
An AI application can explain a restaurant menu if we paste the menu into its conversation. But if the restaurant changes its stock every hour, manually pasting the menu is inconvenient and may be outdated. We want a permitted way for the application to retrieve the current recorded information.

Suppose the same AI application also needs to search a library catalog or check a parcel's status. Each external system may offer a different way to request information. Building separate connection logic for every combination of application and service can become repetitive.

An **interface** is a boundary or agreed way to interact with something. A user interface is what a person interacts with, such as buttons. An **Application Programming Interface (API)** defines how software can interact with capabilities offered by other software. For now, think of a menu lookup offered to another program: what information it accepts, and what result it returns. We will study real API syntax after learning programming, HTTP and JSON. Those latter terms are previews only.

An **integration** connects software components so they can exchange information or use capabilities. A **protocol** is an agreed set of rules and message conventions for communication. Different systems that follow compatible rules can communicate without each inventing its own arrangement. A protocol does not itself supply the data, program or permission.

## Introducing Model Context Protocol (MCP)
MCP is an open protocol for connecting AI applications to external capabilities and context. Here, **context** means information supplied to the AI application that helps it understand or complete a task. MCP defines common ways to discover and use supported capabilities. It is not an AI model, an internet service, a programming language or a database. It does not replace all APIs; an MCP server may use an existing API to perform an operation.

A beginner preview of the architecture:
- **Host**: the application the person uses, such as a compatible AI chat or coding application.
- **Client**: the part of the host that communicates using MCP with a server.
- **Server**: the software that exposes supported capabilities, such as a menu search. It may run on the same computer or another system.
- **Tool**: an operation the server makes available, for example, lookup of an item.
- **Connector**: a user-facing term that some applications use for an integration; terminology and supported features differ between products.

Illustrative flow (not an actual protocol transcript):
```text
Person
  | asks for tea availability
  v
AI application (host)
  | its MCP client requests a permitted capability
  v
MCP server
  | uses existing menu software or authorized data
  v
Menu record
  | result returns through server and client
  v
AI application presents the answer to the person
```

The server exposes the capability and executes its implementation; the AI host can use the returned result to generate a reply. The model does not automatically get access to every capability. Compatibility, authentication (checking identity), permissions, network access and actual implementation matter. We teach their mechanisms later.

## How is this different from an API?
An API can be used directly by ordinary software. MCP offers a particular standardized interface for AI applications to discover and interact with exposed capabilities. An MCP server can wrap an existing API, use a file or database, or perform a local calculation. A library may not need MCP at all to display its catalog on a website; MCP becomes relevant when a compatible AI application needs to access that capability in a standardized way.

| Scenario | Is MCP necessary? |
|---|---|
| Calculate 3 × 100 | No; use a simple calculation |
| A website displays its own menu | Not necessarily; ordinary software and APIs may be sufficient |
| One custom AI application uses one service | Direct integration may be simpler |
| Several compatible AI applications need to discover and use a shared service | MCP may reduce duplicated integration work |

## Limits and safe use
MCP does not guarantee correctness, compatibility across all applications, up-to-date information, privacy, safety or unlimited free usage. It does not authorize access to somebody else's account. A read-only capability should not change records. A capability that changes records needs appropriate authorization and safeguards. Later we will study standardized tools, resources and prompts, plus how client support and optional features differ. You do not need to memorize those today.

## Paper demonstration: switch domains
Use the same flow with EX-LIB-01: a student asks if a fictional book is available. The host receives the question; its client contacts the server; the server checks an authorized library record; the result returns. If no record exists, report the missing information rather than guessing. No deployment, account or live connector is needed.

## Explain it to a friend
In two or three sentences, explain why a model alone cannot verify a current record, how a permitted software capability helps, and what MCP standardizes. Draw the flow from person to application, client, server and record, then back. No syntax required.

Next: [Opportunities and learning roadmap](06-opportunities-and-roadmap.md). Sources: [S13–S15](REFERENCES.md).
