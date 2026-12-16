# Step 02 — Data, instructions and automation
**Before you begin:** Steps 00–01; understand a program, app and file.  
**Goal:** trace input, processing, output and optional storage; predict a simple rule and recognize automation.

## A small calculation
At our fictional tea stall, a customer asks for two cups of tea. Each cup costs 100 PKR. The subtotal is 200 PKR. You already understand the calculation. Now let us see how software would handle it.

**Data** is information represented in a form that can be recorded or processed. Here, the item name, quantity and price are data.

| Word | Meaning in this example |
|---|---|
| Input | Information given to the program: 2 cups, 100 PKR each |
| Processing | Work done on that information: multiply 2 by 100 |
| Output | Result produced: 200 PKR |
| Storage | Keeping a record so it can be used again later |

![Input: two cups and price 100. Processing: multiplication. Output: 200 PKR. Storage is optional.](../assets/input-processing-output.svg)

A calculator does not need to save the answer in a file to display it. A sales system may need to save a completed order. We will learn databases later, after understanding the information that they hold.

## How does a program know what to do?
An instruction tells the computer what operation to perform. A **rule** describes what should happen under a condition. For example, we could design a calculation program with the rule: only accept positive whole numbers for the quantity.

Try these cases with a price of 100 PKR:
| Quantity | Expected result |
|---:|---|
| 3 | 300 PKR subtotal |
| 0 | Stop and explain that a positive quantity is needed |
| Missing | Ask for the quantity |

The program can calculate a subtotal without knowing whether the stall has enough tea. Checking stock is a different operation. Our record contains five cups of tea, so an order for seven cannot be confirmed from that record. Even a valid subtotal does not mean an order has been placed.

## Try the interactive experiment
Open [the tea-stall lab](../assets/tea-stall-demo.html) by downloading the HTML file from GitHub and opening it in a browser, or use a local copy supplied by the instructor. GitHub displays HTML source rather than executing it inside a README. If a device cannot open local HTML, use the table above or a calculator.

In section 1, predict 3 × 120 before changing the values. Press Calculate. Compare the output with your prediction. Enter zero and observe how the program responds. Press Reset. Discuss why the program refuses invalid values rather than silently calculating.

The lab runs in your browser. It uses no actual AI model, server or payment system. The source code is for later study; you do not need to read it today.

## Request and response
A customer asks, "Is tea available?" That question is a **request**. The stall worker checks the written record and replies, "Five cups are recorded." That reply is a **response**.

```text
Customer ── question (request) ──> Stall worker
Customer <── answer (response) ─── Stall worker
```

We will use the same pattern when two pieces of software communicate. For now, the worker is a human analogy, not a computer server.

## What is automation?
**Automation** means setting up a task or process to happen automatically. A scheduled reminder can ring at 8 a.m. without a person starting it every day. A sales application can automatically calculate a subtotal when a quantity is entered. Those examples do not need AI.

## Check your understanding
Explain why a calculator is not necessarily an AI system. Predict the subtotal for four cups at 100 PKR, then explain why the subtotal does not prove the stock is available. Transfer input, processing and output to checking whether a library book is listed.

Next: [Step 03 — Understanding AI](../step-03-understanding-ai/README.md).
