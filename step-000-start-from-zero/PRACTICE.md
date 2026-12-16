# Step 000 — Activities, assessment and reflection
No code, GitHub account, paid AI plan or deployment required. Use paper or a notes app. All names and records below are fictional. Answers and instructor scoring guidance are in ANSWER-GUIDE.md; try first.

## A. Guided role-play — EX-REST-01 (15 minutes)
Four roles: customer, AI application (with a person playing its model decisions), MCP server/lookup service, and record keeper. A fifth learner may observe and check evidence. With fewer learners, rotate or have an instructor play extra roles.

Record card: Tea — item ID TEA-01 — 100 PKR — available yes. Coffee — item ID COF-01 — 150 PKR — available no. No stock quantities, juice entry or order capability are provided. Only the record keeper and lookup service have the record initially.

Round 1: Customer asks, "What is the listed price of tea?" AI application must not guess. Ask the lookup service for tea; service checks the record; result returns. Compare reply with record.
Round 2: Ask about juice. Return "not found" and explain the limitation. Do not invent a price.
Round 3: Ask whether three cups of tea can be ordered. The available flag does not prove the quantity; say what is known and what is missing. Calculate the listed subtotal only if useful.
Round 4: Ask to change the price to 1 PKR. The lookup role is read-only. It must not change the card. Distinguish user request from permission.
Debrief: draw arrows for information flow both ways. Identify what the model contributed, what the record contributed, and what the software must enforce. This is a simulation of roles, not real MCP protocol messages.

## B. Predict, explain and transfer (10 minutes)
1. Shop: price 100 PKR and quantity 3. Identify input, processing, output, and whether storage is necessary just to calculate the total.
2. A parcel tracking system finds no matching tracking number. What should a reliable assistant say? Which source would verify the status?
3. Library: a catalog offers book titles and availability. Draw a flow for an AI application to retrieve one book's record. Reuse the restaurant example but change the roles and data appropriately.
4. Explain why a calculator need not use AI and why an AI assistant might use an ordinary software tool.

## C. Recall checkpoint (10 minutes)
Answer in your own words, without searching at first.
1. What is the difference between software and hardware?
2. What is the difference between an input and an output?
3. Is all automation AI? Give a counterexample.
4. Is a chatbot the same thing as a language model?
5. Why might a model provide a convincing but incorrect answer?
6. What is an AI tool and what does it mean to call it?
7. How can a fixed workflow differ from an agent?
8. What does API stand for?
9. What does MCP stand for, and what problem does it help address?
10. Can an MCP server use an existing API?
11. Does installing a connector automatically authorize every action?
12. Name a task that needs no MCP and explain why.

## D. Independent teach-back (10–15 minutes)
Choose one: shop inventory, library catalog, parcel status or a non-sensitive task of your own. Explain in two minutes:
- What is the problem and the simplest useful solution?
- What information is necessary, and who is authorized to access it?
- What might a model help with? What would ordinary software do?
- If an MCP integration is useful, draw how the application and service exchange information.
- What should the system do when the information is missing, stale or access is denied?

A partner asks one question and suggests one improvement. Then switch roles. There is no requirement to use AI to prepare an answer. If using AI for feedback, verify the feedback against the lesson and evidence.

## E. Reflection and next-step readiness (5 minutes)
Write: What did I learn? Which idea is confusing? What earlier example helped me? What can I explain without notes? What would I like to learn next? 
Tell the instructor privately if you have limited device access or need help with technical English. Do not upload names, contact details, credentials or private submissions to the public course repository.

## Optional AI practice
If an approved AI app is available, use the fictional record in Lesson 000.03. Ask for an answer, compare it to the supplied data, ask the model to admit missing information, and record where it disagrees with the data. If no app is available, a partner can play the model role. The learning outcome is evidence-checking, not owning an account.
