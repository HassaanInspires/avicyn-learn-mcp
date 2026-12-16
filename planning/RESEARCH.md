# Research notes and source map
Checked 2026-12-16. Desk research, not an independent course trial or live technical verification. All links should be rechecked before lesson release. Original summaries below; no third-party lesson text copied.

## Teaching evidence
- [Teaching the science of learning (Weinstein et al., 2018)](https://doi.org/10.1186/s41235-017-0087-y): supports spacing, recall, elaboration, concrete examples and verbal/visual explanations. Apply as short recurring questions, not mechanical memorization.
- [Ten quick tips for creating an effective lesson](https://pmc.ncbi.nlm.nih.gov/articles/PMC6459472/): use worked demonstrations and progressively less guidance. Apply to beginner labs and independent transfer; not proof that any specific AVICYN lesson will work.
- [Cognitive Architecture and Instructional Design: 20 Years Later](https://link.springer.com/article/10.1007/s10648-019-09465-5): segment complexity and reduce instructional support as expertise grows.
- [PRIMM research project](https://computingeducationresearch.org/projects/primm/) and [2019 study](https://doi.org/10.1080/08993408.2019.1608781): predict, run, investigate, modify, make. Evidence is largely in programming education including school contexts; adapt and evaluate for our adult/mixed cohort.
- [CS Unplugged principles](https://www.csunplugged.org/en/principles/): non-computer activities useful for early explanations and learners without a laptop; they do not replace practical coding.
- [The Carpentries workshops](https://carpentries.org/learn/): participatory live coding and novice-oriented teaching. Use code-alongs, peer feedback and short checks.
- [MDN beginner modules](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started): benchmark for sequencing environment and web concepts; adapt scope to integrations, not a full web-development course.

## Primary technical references by topic
- Web: [MDN web mechanics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Web_mechanics), [how the web works](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works).
- Git: [Pro Git](https://git-scm.com/book/en/v2), [GitHub Hello World](https://docs.github.com/en/get-started/using-github/hello-world). Teach Git vs GitHub separately.
- Programming: [MDN JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript), [Node.js Learn](https://nodejs.org/learn), [TypeScript handbook](https://www.typescriptlang.org/docs/handbook/intro). JavaScript behavior before type features.
- Data: [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html). Choose version-matched documentation.
- MCP: [specification](https://modelcontextprotocol.io/specification/2026-07-28), [extensions client matrix](https://modelcontextprotocol.io/extensions/client-matrix), [MCP Apps announcement](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/). Spec and supported client features are different questions; test both. The first two links are upstream reference links requiring individual release-time verification.
- Cloudflare: [first Worker](https://developers.cloudflare.com/cf/get-started/first-worker/), [cf 1.0 announcement, 8 Dec 2026](https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/). New projects should evaluate cf, older Wrangler projects retain their compatible setup; don't silently mix workflows.
- Client setup and eligibility: [OpenAI custom MCP docs](https://developers.openai.com/api/docs/guides/custom-mcp-server), [Anthropic remote connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp). Recheck near lesson delivery; do not require paid access for conceptual foundations.

## Panaversity upstream mapping
[learn-mcp](https://github.com/panaversity/learn-mcp): reviewed published README roadmap covering steps 00–24 and selected individual step documents in prior planning. This is roadmap coverage, not an exhaustive file-by-file audit. MIT license verified previously; preserve notice for substantial reused material, link separately to external book and documentation whose rights may differ. Upstream also explicitly distinguishes completed instructions from independently tested implementations. Our material must do the same.

| Upstream steps | Value for our course | Treatment |
|---|---|---|
| 00 | Git, terminal, TS, HTTP/JSON, SQL, secrets, AI workflow readiness | Teach missing knowledge before readiness checks |
| 01 | Remote server and end-to-end tests | First small lab after foundations |
| 02 | Tool descriptions, schemas, structured responses, persistence | Adopt engineering principles after basic tools |
| 03 | Resources and prompts | Explain all primitives, verify client behavior |
| 04 | OAuth, roles, tenant identity | Later secure integration |
| 05–07 | Relational schema, production data, multi-tenancy | After SQL and access control |
| 08 | Semantic retrieval, citations and evaluations | After data and search concepts |
| 09–10 | MCP Apps and skills | Optional later capabilities with fallbacks |
| 11–15 | Stateful coordination, queues, workflows, tasks, events | Advanced; only when the problem needs them |
| 16–18 | Security hardening, testing, observability and release | Integrate foundations early, deepen later |
| 19–21 | Interactive dashboards, billing, distribution and capstone | Future application phase, no early commitment |
| 22–24 | Exam readiness and independent fault drills | Adapt debugging and assessment; external exam prep separate |

## Outstanding research
Before drafting each cluster: confirm standard definitions, selected lesson references and current tooling; review the relevant upstream folder in full; investigate client restrictions and free routes; verify license before copying; run demos on clean environments; collect learner feedback. Research new tools only when they solve a real need. Do not claim complete coverage of all upstream files, deployment success, or guaranteed learning outcomes. No project implementations or new deployments authorized by this planning phase.
