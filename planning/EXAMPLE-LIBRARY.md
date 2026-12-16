# Recurring examples and vocabulary register
Draft 0.1 — 2026-12-16. Examples are fictional and illustrative, not production project commitments.

## Canonical opening example — revision 0.3
EX-REST-01 / EX-SHOP-01 use one shared fictional tea stall throughout Steps 00–06. Tea (TEA-01) costs 100 PKR and has five cups recorded; coffee (COF-01) costs 150 PKR and has zero cups recorded; juice is absent. The record is not proof of current physical stock. A calculated subtotal does not check availability, reserve stock or place an order. A read-only lookup cannot change prices. Reuse these values consistently in examples, assessments and future code unless a clearly labeled exercise changes a local copy. [Opening learning path](../start-here/README.md).

## Anchor examples
| ID | Setting | First use | Later use |
|---|---|---|---|
| EX-REST-01 | Restaurant customer, waiter, kitchen | Service and communication | API contract, request/response, validation, permissions, errors, MCP tools |
| EX-LIB-01 | Library catalog and borrowing | Data, records, search | JSON, SQL, identifiers, relationships, retrieval and access control |
| EX-SHOP-01 | Small shop and stock ledger | Software, inputs/outputs | Functions, API, database, inventory accuracy, transactions, auth, tool testing |
| EX-COURIER-01 | Parcel delivery and tracking | Addresses and routing | DNS limits, IDs, status, queues, retries, idempotency |
| EX-DOC-01 | Class notes and revision history | Files and edits | Git snapshots, branches, merging, conflicts, collaboration |

These scenarios should evolve across lessons without contradicting earlier facts. Use consistent synthetic names, IDs and data; preserve assumptions. Do not claim a fictional record is real. Each lesson references example ID and earlier lesson ID; later links may be marked planned until published.

## Worked teaching thread: EX-REST-01
1. A customer asks for a menu item. A service receives the request, checks whether it can fulfill it and responds. Map only the request-response pattern.
2. A software client sends a structured request to a server. An API is the agreed interface, not a human messenger. A waiter illustrates the communication boundary, but an API does not think or take initiative.
3. The server checks item ID and quantity. If quantity is invalid, return a useful error. The menu is reference data; the stock ledger is stored state. A menu is not equivalent to a database, and a real database is managed by software.
4. In a later lab, define fictional JSON: {"itemId":"TEA-01","quantity":2}. The student predicts a valid result and invalid result for quantity 0. This is an illustrative data object, not an actual HTTP or MCP message.
5. When teaching identity and authorization, distinguish identifying a staff member from deciding whether that member can change prices. Show why logging in does not grant every permission.
6. When teaching MCP, map AI host/client/server and tools using a read-only menu search tool. Explain that MCP standardizes interaction; the model chooses tool calls and the server enforces permissions. MCP is not a waiter, model or database, and does not automatically make a tool safe.
7. Transfer: repeat the same request/response exercise for a library book lookup. Ask the student to identify which parts are equivalent and which differ. Then ask them to invent their own example.

## Vocabulary policy
A glossary entry has ID, standard term, precise definition, easy English explanation, one example, one non-example or boundary, source and first-use lesson. Starter distinctions:
- Git vs GitHub: version-control software vs a service for hosting and collaborating on Git repositories.
- URL vs domain: a URL identifies a resource/location using a scheme and other components; a domain name is only one possible part of a URL.
- Client vs server: requesting role vs providing role, not necessarily different physical computers.
- API vs MCP: an API is a software interface; MCP is a particular open protocol for AI application integrations. They can coexist; an MCP server can call an API.
- Authentication vs authorization: verifying identity vs deciding permitted operations.
- Runtime vs language: an execution environment vs the language used to describe instructions.
- Hosting vs deployment: providing the running infrastructure vs publishing a version to an environment.

Definitions must be reviewed against primary docs in the actual lesson. Analogy limits and non-examples are mandatory when they prevent misconceptions. Revisit concepts at increasing intervals with one recall question and at least one unfamiliar-context exercise. Keep examples short enough not to distract from the concept.
