# Step 03 — Understanding artificial intelligence

**Before you begin:** Steps 00–02.  
**Goal:** explain what AI can help with, distinguish an AI model from the app that uses it, and check an AI answer against information you trust.

## Why do we need AI?

Imagine two customers asking our tea stall the same thing:

- "What does a cup of tea cost?"
- "How much money do I need for one chai?"

A program that only recognizes one exact sentence may miss the second question. A system that can recognize patterns in language can help us understand that both customers are asking for the price. But understanding the question is different from knowing the correct price.

**Artificial intelligence (AI)** is a broad field of computing concerned with systems that perform tasks such as recognizing patterns, making predictions, recommending options or generating content. AI is not one particular app, and not all software uses AI.

## How does an AI model learn?

Think of showing a learner many examples of customer questions and telling them which questions are about prices and which are about availability. Over time the learner may recognize a new question. A machine learning system also learns patterns from examples, but it does so mathematically, not in the same way a person learns.

**Machine learning** is a family of methods in which computers learn patterns from data or experience. A **model** is a mathematical representation that can produce predictions or other results. **Training** means adjusting a learned model using data and a learning objective. Using an already trained model is not the same as training one.

We will use existing models in this course. We will not train our own large language model.

## Generative AI, prompts and chatbots

**Generative AI** produces content, such as text, images or code. A **large language model (LLM)** is an AI model that processes and generates sequences of language, including text and code. Many such models generate text by predicting likely continuations using the information they receive.

A **prompt** is the question, instruction or other input we give an AI system. A **chatbot** is an application through which a person exchanges messages with a computer system. Some chatbots use ordinary rules; others use AI models and tools.

![A person sends a message to a chat application, the application uses a model, and the application presents the result.](../assets/ai-chat-flow.svg)

The application is what you interact with. The model is one part of the application. Different applications may use the same model, and an application may use several models.

## Can an AI know today's tea price?

Suppose we ask an AI application: "What is the tea price at our fictional stall?"

If it has not received the stall's record and cannot look it up, it has no reliable basis for the current answer. It may ask for information, say that it does not know or produce an unsupported answer.

Now give it our record: tea 100 PKR, five cups recorded; coffee 150 PKR, zero cups recorded. It can answer questions about the information supplied. However, even if a record says five cups, the real stock may have changed.

A **hallucination** is a common term for fabricated or unsupported AI output presented as fact. Fluent writing is not proof that information is correct.

## Try it: find the unsupported answer

The record contains tea and coffee. Which answer is supported?

| Question | Answer A | Answer B |
|---|---|---|
| What is tea's listed price? | 100 PKR | 120 PKR |
| Is coffee in stock according to the record? | No | Yes |
| What is the price of juice? | 180 PKR | The record does not say |

Check the record before choosing. Answers: A, A, B.

If you have access to an approved AI app, try this optional prompt:

> Use only this fictional menu: tea costs 100 PKR, five cups recorded; coffee costs 150 PKR, zero cups recorded. Answer my questions about this record. Say when the record does not contain an answer.

Ask the three questions above. Compare the actual responses with the source. No AI account is required: a partner can play the assistant. A prompt cannot guarantee correct behavior.

## Check your understanding

Explain why an AI can understand a question without knowing the correct answer. What is the difference between a chatbot and the model it uses? When would an ordinary calculator be a better choice?

Next: [Step 04 — Assistants, agents and AI workers](../step-04-agents-and-workers/README.md). [Sources](../learning-support/REFERENCES.md).
