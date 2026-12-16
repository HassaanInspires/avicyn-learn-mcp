# Proposed dependency roadmap — not approved
Draft 0.1 | 2026-12-16

## Current opening path (revision 0.3)

See [Start Here](../start-here/README.md) for the current Steps 00–06. Step 00 is welcome; 01 computers/software; 02 data/automation; 03 AI; 04 agents/workers; 05 software connections/MCP; 06 technology-stack preview. Detailed digital/web literacy, actual tool setup and programming follow. The numbering after Step 06 remains open. The table below preserves the earlier dependency proposal; its numbers are historical, not current student step numbers.

## Earlier foundation dependency proposal
| Step (proposed) | Learning cluster | Evidence of readiness |
|---|---|---|
| 000 | Welcome, AI field, opportunities, limitations, learning method, terminology | Explain a real need and distinguish chatbot, agent, API and MCP at a high level |
| 001 | Software, web, files, systems, infrastructure and data | Draw client/server request and response; distinguish local, remote, hosting and deployment |
| 002 | Technology stack overview and environment setup; Git/GitHub, terminal, editor, runtime and packages | Explain tools, run a safe command, make and review a tiny commit |
| 003 | Programming basics with JavaScript; logic, functions, objects, arrays, errors | Predict, run, modify a small program and explain its output |
| 004 | HTTP, JSON and APIs; local service and requests | Read a request/response, test valid and invalid inputs |
| 005 | Data modeling, files, databases, SQL and persistence | Query synthetic records and explain storage choices |
| 006 | TypeScript, schema validation, testing, configuration and secrets | Identify type vs runtime errors; validate an input; test and protect secrets |
| 007 | MCP architecture, tools/resources/prompts, host/client/server and transport | Trace a tool invocation and decide whether MCP is needed |
| 008 | First small MCP demonstration, inspector, local/remote behavior | Run and test an independently understandable server |
| 009 | Deploy and connect to eligible AI clients; diagnose failures | Show actual tested endpoint and client compatibility evidence |
| 010 | Better tool design, errors, output, persistent state | Demonstrate tool selection, validation and safe fictional state |

Steps 000–002 are priority for planning. The rest may be split or renumbered as we discover dependencies. Security basics appear from the first setup, not delayed until a dedicated security course. Each cluster may contain several lessons/classes.

## Later clusters (no numbering or project decisions yet)
Authentication and OAuth; authorization, relational databases, SQL transactions, tenant separation and row-level security; semantic search and source-grounded retrieval; interactive MCP Apps; optional protocol extensions and fallbacks; background jobs, queues and workflows; threat modeling, tests, observability, deployment/maintenance and product delivery. Add only where a need justifies the complexity. Reuse upstream principles; teach standard terminology and independent alternatives.

## Proposed stack roles (not final, verify at build time)
Git/GitHub for version control and remote hosting of source; local editor/terminal or supported browser environment; JavaScript then TypeScript, Node.js and npm for foundations, schema validation library when needed; Cloudflare Workers for a remote MCP runtime with current cf CLI for new projects, alternatives including local stdio and hosted Node runtimes; official compatible MCP SDK and Inspector; JSON fixtures before storage, KV for suitable key-value demos, PostgreSQL (Neon or Supabase) or D1 where relational queries are needed. Existing AVICYN platform data remains separate. Claude/ChatGPT or other clients only as available, no paid subscription prerequisite for foundation. Confirm client protocol and extensions, quotas, SDK versions, OS compatibility before writing executable labs.

## Scope and next milestone
No final capstones, schedule, certification mapping or production implementation now. Deliver next: detailed Step 000 lesson plan with vocabulary prerequisites and a recurring example pilot, followed by review. Then Step 001, setup and onward. Keep project ideas in a future backlog, not a foundation requirement.
