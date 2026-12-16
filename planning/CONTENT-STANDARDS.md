# Content standards and lesson acceptance checklist
Draft 0.1 — 2026-12-16.

## Language and structure
Write original, accessible English for a learner with no technical vocabulary. Introduce a word with a simple explanation, then a precise definition anchored to a primary source. Example: "A server is a program or system that provides a service to a client; the term can also refer to the machine running that program." Explain different senses when relevant. A short Urdu instructor cue may help, but do not invent transliterations or replace standard English terms. Keep paragraphs short, use descriptive headings, define acronyms at first use, and avoid unnecessary marketing words. Depth is achieved through layers, not a wall of jargon. Separate must-know material from optional deep dives.

## Lesson template (use relevant sections only)
- Metadata: stable lesson ID, status, revision date, estimated time, prerequisites, measurable learning outcomes, glossary IDs and example IDs.
- Hook: an everyday question; what problem this concept solves and why it exists.
- Plain-language explanation and formal definition (source link, version/date where applicable).
- Mechanism: components, inputs, steps, outputs; labeled diagram and accessible text equivalent. Explicitly distinguish simplified example from actual implementation.
- Worked example: first fully guided, then a partial exercise, then a new-context transfer question. Reuse earlier examples intentionally.
- Alternatives: compare comparable options on purpose, cost, complexity, reliability, portability, security and prerequisites. State when not to use it. Do not label one method universally good or bad.
- Demonstration: setup, exact environment, numbered commands/actions, why each matters, expected output, verification, cleanup and troubleshooting. Mark simulated results clearly.
- Optional AI assistance: explain prompt intent, assumptions, scope, approval gates and how to verify. No dependence on paid tools for foundational outcomes.
- Practice: retrieval questions, predict/run/investigate/modify/make tasks, independent explanation, answer key separated from questions, feedback and revision.
- Summary: recap, glossary, earlier/later references, official sources and further reading.

## AI prompt pattern
For an initial planning prompt: "I am learning [concept]. Explain the input, output and dependencies using the example [ID]. Check the official documentation for the installed versions. Show a minimal plan and explain why each step is necessary. Do not edit files yet."
For implementation: "Implement only the approved example in a dedicated learning folder. Explain each file and command, use fictional data, and add tests for success and invalid input. Do not commit, push, deploy, create paid resources, or read unrelated files without permission."
For verification: "Show the actual test commands and outputs, identify what was not tested, and give me a small modification I can do myself. Explain how to diagnose failure without relying on your answer."
Require the learner to read the diff, run or inspect evidence, explain behavior, and choose what to commit. Never ask AI to hide uncertainty or bypass approvals.

## Technical verification
Use official specs and docs first, then reputable independent educational sources. Record checked date, SDK/protocol versions, OS, package-manager version, exact dependencies and lockfile, client features and account limitations. Distinguish stable, preview, deprecated and unverified behavior. Avoid mixing old/new CLI configuration or incompatible MCP SDK generations. Verify pricing and account restrictions close to the lesson date; no guaranteed free usage. Test a clean setup and expected failures, including invalid input, missing config, unreachable endpoint and denied access as applicable. Use synthetic data and environment secrets, not real credentials; never expose private data in a public endpoint. For write actions require explicit authorization and human confirmation as appropriate. Use official APIs and obey terms, rate limits, and content rights.

## Review gate
A lesson is DRAFT until all applicable checks pass: concepts correct; no undefined prerequisites; terminology sourced; analogy mapping and limitations clear; cross-links consistent; examples and expected output reproducible; commands current; errors covered; security and costs explicit; assessment checks understanding not copying; novice feedback recorded or marked pending. Status stages: draft → technical review → teaching review → pilot → approved → released. Track reviewer/date and actual evidence, not just checkbox claims. For non-code lessons review source accuracy and teachability instead of pretending tests ran.

## Prerequisite-first teaching (revision 0.2)
The founder reports an informal survey indicating approximately 95–98% of prospective learners have non-technical backgrounds. Exact counts and survey questions are not recorded. Design for zero assumed knowledge, not a developer audience with simpler wording.

Before writing a lesson, list each new term, symbol, command, file extension, account, interface and dependency required to understand or perform it. Classify each as already taught (link the lesson), introduced now (teach before use), or preview only (label clearly, no independent execution or comprehension expected). Do not let prerequisites become circular: explain a plain-language concept before defining related jargon, and teach the exact syntax only once its building blocks are understood. A preview of a later concept may motivate learners but cannot be required for assessment. Keep the previous analogy, spaced practice, PRIMM, technical verification, security and review standards.

For each new term teach: familiar problem; simple meaning; standard English name and expansion if an acronym; precise sourced definition; role in the system; actual working example; what it is not; common misconceptions; learner explanation. Introduce symbols individually, including punctuation and casing when they affect meaning. Explain commands, arguments, paths, options and output before requiring learners to execute them. For code, read and trace first, then modify and create. Never present illustrative output as observed test evidence.

For a technical demonstration, trace the entire relevant chain (user action → request → network/interface → processing → optional storage → response → presentation). Make explicit which components are present and which are not. Teach HTTP and JSON independently before a lab that assumes both; distinguish API from HTTP, GET from a database SELECT, JSON from a database, and status codes from application data. For read/write examples teach authorization and safe synthetic data; no public unauthenticated write tools against sensitive data.

Use teach-back: explain in one's own words, draw or trace the mechanism, predict output, modify an example, diagnose a deliberately simple error and apply it to an unfamiliar domain. Require evidence proportionate to the lesson, not mastery of every advanced detail on first exposure. Track misconceptions and adapt the pace. Peer teaching is a learning exercise, not certification as an instructor.

See [foundation dependency map](FOUNDATION-DEPENDENCIES.md) for an illustrative sequence. Add a dependency review to every lesson acceptance gate.


## Revision 0.3: readability and purposeful visuals
Use an unnumbered Start Here, then two-digit student-facing steps. Introduce an everyday question before formal vocabulary. Maintain one canonical anchor scenario across related steps; use other examples for transfer only when they add value. For visual assets, state the learning question, label arrows and components, supply a text equivalent, and avoid decorative diagrams. Interactive assets must have a paper alternative, clear instructions, keyboard-accessible controls, predictable reset, safe fictional inputs, and an explicit simulation label where appropriate. Test actual browser behavior, normal and invalid inputs, and mobile layout before claiming success. Do not claim GitHub renders executable HTML in Markdown. See [revision 0.3](REVISION-0.3.md).
