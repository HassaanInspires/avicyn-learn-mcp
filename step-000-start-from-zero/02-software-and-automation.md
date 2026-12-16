# 000.02 — Understanding software, data and automation
Prerequisite: 000.01 (problem, solution, software, evidence). New terms: hardware, data, input, processing, output, storage, instruction, rule, program, automation, request, response. Time: ~35 min. Example IDs: EX-SHOP-01, EX-REST-01.

## Hardware and software
Hardware is the physical equipment of a computing system, such as a phone, keyboard or screen. Software is the set of programs and associated data that enable the equipment to carry out tasks. A calculator app is software; the phone on which it runs is hardware. Step 001 will explain these in detail.

## Start with a familiar shop
A customer buys two cups of tea. Each costs 100 PKR. A person can calculate the total: 2 × 100 = 200 PKR. A calculator can do the same thing. It needs information and an instruction.

| Stage | Example |
|---|---|
| Input | Quantity 2 and price 100 |
| Processing | Multiply quantity by price |
| Output | Total 200 PKR |
| Optional storage | Save the completed sale for later |

**Data** is information represented in a form that can be recorded or processed. A price, an item name and a quantity are examples. **Input** is what we give a system. **Processing** is what it does with that input. **Output** is what it produces. **Storage** keeps information so it can be used later. These are roles, not necessarily separate devices.

A program is a set of instructions expressed in a form a computer can execute. A calculator program can accept numbers and apply a calculation. A larger application contains many such operations, and may include a screen for humans to interact with. The screen is not the whole program. We will examine files, devices and how programs run in Step 001.

## What is a rule?
A rule tells us what to do under certain conditions. A shop might use: if a customer's quantity is zero or negative, do not accept the order. If an item is unavailable, tell the customer rather than claiming the order succeeded.

Walk through three cases:
| Quantity | Available? | Intended outcome |
|---:|---|---|
| 2 | Yes | Accept the fictional order for 200 PKR |
| 0 | Yes | Reject: quantity must be positive |
| 2 | No | Explain that the item is unavailable |

The table is an example of intended behavior, not an actual program. When we later learn programming, we will turn these rules into instructions, test them and observe failures.

**Automation** means arranging for a task or process to be carried out automatically, often according to prearranged rules. A reminder that fires at a chosen time and a calculator that computes a total do not need a language model. Not all automation is AI.

## Request and response
Return to EX-REST-01: a customer asks, "Is tea available?" The person receiving the request checks a menu or record and replies, "Yes, tea is available." The request is the question or desired operation; the response is the reply or result. If a person cannot verify the stock, they can say "I don't know" instead.

Text diagram:
Customer → request → service  
Service → response → customer

This is a simplified human analogy. Later, a computer program can request information from another program. We will learn clients, servers, networking and the exact rules for software communication before using technical request syntax.

## Why does this matter for AI?
An AI application may interpret "I need enough tea for three friends." The ordinary software still needs to calculate quantities and check reliable records. A language model is not required for fixed arithmetic, and its fluent explanation is not proof of availability.

## Predict and transfer
Before looking at a solution, predict what happens when a shop receives 3 units at 100 PKR. Then change the price to 120 PKR and recalculate. What would happen if the quantity is missing? Finally, apply input-processing-output-storage to a library book lookup. What goes in, what must be checked and what comes back?

Remember: storage is optional. A simple calculator can return a result without saving a record. Later, a database will be one way to organize persistent information; do not confuse the information itself with the software that stores it.

## Common misconceptions
"Software is only a website" — no, software can run on a phone, computer or remotely. "Automation is always AI" — no, fixed rules often work better for predictable tasks. "The answer must be correct because a program produced it" — no, wrong instructions or wrong input can produce wrong results.

Next: [Understanding AI](03-understanding-ai.md). Sources: [S5, S6](REFERENCES.md).
