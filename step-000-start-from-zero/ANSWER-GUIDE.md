# Step 000 — Answer and feedback guide
For students after attempting PRACTICE.md and for instructors during review. Alternate correct explanations are welcome. Assess meaning and evidence, not perfect wording or fluency.

## A. Role-play expected outcomes
1. Tea's listed price is 100 PKR, based on the supplied fictional record.
2. Juice is not listed; its price and availability cannot be established from this record.
3. Tea is marked available, but the number of cups is unknown. The listed subtotal for three cups is 300 PKR; that is not a confirmed order or proof of stock.
4. Price change denied: lookup capability is read-only. A user request does not grant permission.
Flow: customer asks AI application → application/client requests lookup → service reads authorized record → result returned to application → answer to customer. The model can interpret and explain; the service performs and constrains the lookup; the record supplies evidence. Do not require learners to know wire-level messages yet.

## B. Expected reasoning
1. Input 3 and 100, processing multiplication, output 300 PKR. Saving is not necessary merely to calculate; transaction records may need storage.
2. Report no matching record or ask to verify the tracking number. An authorized carrier record is needed; do not guess a location.
3. Application receives request, lookup service checks the permitted catalog, sends the result back, application presents it. If describing MCP, identify host/client/server roles at preview level.
4. Fixed arithmetic needs deterministic computation, not AI. AI can interpret natural-language requests and use ordinary software to obtain or compute reliable results.

## C. Recall
1. Hardware is the physical equipment; software is instructions/programs and associated data.
2. Input is supplied; output is produced.
3. No; a scheduled alarm or automatic fixed calculation is a counterexample.
4. No; a chatbot is an application/interface. It may use a model, rules or tools.
5. Generated language can be unsupported, outdated or misunderstood; confident wording is not evidence.
6. A tool is a callable software capability; a tool call is a request to use it with inputs.
7. Fixed workflows follow arranged steps; agents may choose or adjust actions based on outcomes. The boundary is not absolute.
8. Application Programming Interface.
9. Model Context Protocol; standardizes interaction between compatible AI applications and external capabilities/context.
10. Yes, the server may call an ordinary API or use other authorized software.
11. No; identity, scopes and operation-level permissions must be enforced where applicable.
12. Fixed multiplication, for example, is simpler without MCP.

## D. Proposed formative rubric
Score each of the five dimensions 0 (not yet demonstrated), 1 (partly demonstrated with prompting), or 2 (independent, accurate explanation). Total out of 10, for feedback only; no fixed pass threshold until pilot.
| Dimension | Evidence for 2 |
|---|---|
| Problem and solution | Describes need and chooses an appropriate, simple solution |
| Concept accuracy | Distinguishes software, model, tool and MCP at introductory level |
| Process | Traces information flow and identifies result source |
| Safety and evidence | Recognizes unavailable data and permissions; avoids unsupported claims |
| Transfer and explanation | Applies knowledge to a different case in own words |

Give one specific strength, one correction, and a chance to try again. A learner struggling to speak English may explain in Urdu using the technical English terms. Do not equate eloquence, speed or memorization with competence. Record aggregated misconception themes only; private learner results must stay outside the public repository.

## Misconceptions to address
- "MCP is a model" → MCP standardizes the connection; a separate model/application uses the result.
- "The tool called itself" → distinguish model suggestion, application dispatch and server execution.
- "AI knows all live data" → show missing record in the role-play.
- "Available means any quantity" → show that the record lacks a numeric stock count.
- "A working example proves all cases" → add an invalid case.
- "I need to install all tools now" → Step 000 requires none. Step 001 and 002 introduce and explain prerequisites.
