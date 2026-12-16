# Step 05 — Understanding software connections and MCP

**Before you begin:** Steps 00–04.  
**Goal:** explain why software needs an agreed way to communicate and describe MCP's role without writing code.

## Why not just ask an AI?

We already know an AI application can use a tool to look up the tea-stall record. But someone must define how that tool can be accessed: what question it accepts, what information it returns and what it is allowed to do.

Now imagine two different AI applications both want to use the menu lookup. Creating completely different ways to connect each application to each service can create unnecessary work. A common set of communication rules can help.

## Interface, API and protocol

When you use a calculator, its buttons provide a way to interact with it. An **interface** is a boundary or agreed way of interacting with a component. A **user interface** is designed for people.

Software can also interact with other software. An **API (Application Programming Interface)** defines how software can use functionality provided by another component. For example, a menu API might accept an item name and return its listed price and stock.

An API is not a programming language, and it is not necessarily a web connection. We will learn the exact request formats, HTTP methods and data formats only after their prerequisites.

A **protocol** is a set of agreed rules and message conventions for communication. A protocol tells participating systems how to communicate; it does not supply the shop's record or permission to access it. An **integration** connects separate software components so they can exchange information or use capabilities.

## What is MCP?

**Model Context Protocol (MCP)** is an open protocol for connecting AI applications to supported external information and capabilities. Context here means information relevant to the task being performed.

Think of our menu lookup. A compatible AI application can discover a tool exposed by an MCP server, ask to use it and receive the result. A separate application could use the same server if its features and permissions are compatible.

MCP is not a model, database, programming language or hosting provider. It does not replace every existing API.

## Meet the host, client and server

- **Host:** the application the person uses and which manages MCP connections.
- **MCP client:** the part of the host that communicates with an MCP server.
- **MCP server:** software that makes supported capabilities available to the client.
- **Tool:** an operation the server offers, such as looking up a menu item.
- **Connector:** a name some AI products use for a configured integration.

![A person communicates with an AI host containing an MCP client. The client communicates with the MCP server, which reads a menu record and returns the result through the same path.](../assets/mcp-connection.svg)

Read the arrows slowly:

1. A customer asks the AI host for tea's price.
2. The host can use its model to decide what information is needed.
3. The MCP client sends a tool request to the MCP server.
4. The server checks the permitted menu record.
5. The result returns through the client to the host.
6. The host presents the answer to the customer.

This diagram shows roles and information flow, not exact protocol messages. The model is not directly connected to the database by default. The server may use an existing API, a file, a database or other permitted code.

## Is MCP always needed?

No. A calculator does not need MCP to multiply numbers. A website may display its menu using an ordinary API. If a custom application only needs one connection, a direct integration may be simpler. MCP is useful when compatible AI applications need a standardized way to discover and use external capabilities.

MCP does not guarantee that data is current, answers are true, applications support the same features, or that access is authorized. These are separate engineering responsibilities.

## Try explaining it

Use the same pattern with a library. A person asks an AI application whether a book is listed. The client contacts an MCP server, which checks a permitted catalog and returns the result. Draw the arrows. If no matching record exists, the assistant should report that, rather than inventing a title or availability.

Open section 2 of the [tea-stall lab](../assets/tea-stall-demo.html) to revisit the sequence. It is a simulation of tool flow, not a live MCP connection.

## Key takeaway

The AI application interprets the need; MCP standardizes communication with external capabilities; the server performs the permitted operation. The underlying information and its correctness still matter.

Next: [Step 06 — Development tools and technology stack](../step-06-technology-stack/README.md). [Official technical references](../learning-support/REFERENCES.md).
