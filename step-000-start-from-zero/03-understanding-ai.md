# 000.03 — AI, models, chatbots and trustworthy answers
Prerequisites: 000.01–02 (software, data, input/output, rules, evidence). New terms: artificial intelligence, model, machine learning, training, generative AI, LLM, prompt, chatbot, hallucination. Time: ~40 min. Examples: EX-SHOP-01, EX-LIB-01, EX-DOC-01.

## What is artificial intelligence (AI)?
Imagine asking a person to sort messages into "questions" and "complaints." We might write exact rules, but people's wording varies. A system designed to recognize patterns or generate useful predictions and responses can help with such tasks.

Artificial intelligence is a broad field concerned with systems that perform tasks such as prediction, recommendation, language understanding, generation or decision support. There are different formal definitions; for this lesson we emphasize observable capabilities, not consciousness or human-like feelings. AI is not a single app.

**Machine learning** is a family of approaches where a system learns patterns from examples or other experience, instead of a programmer specifying every behavior by hand. A **model** is a learned or otherwise designed representation used to produce predictions or outputs. **Training** is the process of adjusting a learned model using data and an objective. Using an already trained model is different from training it yourself.

Imagine showing many examples of messages to a learning system. It may learn patterns associated with complaints. That is an analogy: modern models are mathematical systems and do not learn exactly like humans. Their training can be expensive; using them may also cost money. We do not train a model in this course.

## Generative AI and language models
Generative AI produces content such as text, images or code. A large language model (LLM) is a model designed to process and generate language-like sequences, including text and code. Many LLMs generate text by estimating likely continuations in context. This process can produce useful explanations, but plausible wording is not proof of factual correctness.

A **prompt** is the input or instruction supplied to an AI system. A prompt can include a question, background or requested format. The model returns a generated output. A **chatbot** is a conversational application that receives messages and replies. Some chatbots use fixed rules; others use AI models or additional tools. The chatbot interface, the model behind it, and the data it can access are different parts of a system.

Text diagram:
Person → message → AI application → model → generated output → AI application → person
This is a simplified model-only flow. Real applications can also search or use tools. We will add those pieces in the next lesson.

## Example: the unknown shop record
Question: "Is tea available at our fictional restaurant right now?"
Suppose a model has not been given the current menu or stock record, and no external connection is available. It cannot reliably establish today's availability from that information alone. It might ask for the record, explain the uncertainty or invent a plausible answer.

An invented or unsupported output that is presented as fact is often called a **hallucination**. The word is used broadly and does not mean the machine is having a human experience. AI can also misunderstand a request, make arithmetic errors, omit context or use outdated information. Not every answer is wrong, and not every mistake is called a hallucination.

Now give it this fictional evidence: "Menu record: Tea, 100 PKR, available yes. Record updated at 10:00." It can answer based on that supplied record, but we still need to distinguish what the record says from the physical stock at the current moment.

## An optional AI conversation exercise
You can do this with an instructor demonstration or simply read the prompt and discuss it. No paid account required.

Prompt: "Use only this fictional record: Tea — 100 PKR — available yes. Coffee — 150 PKR — available no. Which drink is available, and what is its listed price? If I ask about something not in the record, say that the record does not provide it."

Then ask: "What is the price of juice?" A suitable answer should acknowledge that juice is not in the record. The prompt reduces ambiguity but cannot guarantee obedience or correctness. Verify actual output against the record. Never enter personal credentials or confidential information. If using a real app, outputs may differ; this lesson does not claim to have executed a live AI test.

## When to use which approach
- Fixed known calculation: use a calculator or program.
- Summarizing a provided non-sensitive document: AI may help, with review.
- Verifying today's stock: consult an authorized current record; AI may present it if connected.
- High-stakes decisions: use appropriate expert judgment, evidence and safeguards, not a chatbot alone.

## Check your understanding
Explain the difference between an AI application and its model. Why can a chatbot give an answer that sounds right but is unsupported? What can you check independently? Transfer: a library assistant is asked about a book that is not in the supplied catalog. What should it say?

Next: [Agents and tools](04-agents-and-tools.md). References: [S7–S9](REFERENCES.md).
