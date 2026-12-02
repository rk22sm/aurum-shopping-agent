# Aurum: a shopping agent

Aurum is an AI shopping agent. It is given a shopper's request and an online store it can use only through the store's own tools (search, open a listing, compare, cart, checkout). It finds the items that meet every requirement, asks the shopper about what they left unsaid, and checks out within the budget. When nothing in the store fits, it ends without buying, in the way the request asks.

Each task is all or nothing: the finished cart must hold every requested item, in the right quantity, meeting every requirement, within the budget.

## How it works

1. **Read the request.** A stronger model turns the request into a brief: the items, quantities, required values, budget, the pick rule (for example, the cheapest that fits) and any steps due at checkout. A second reading runs when the first puts the same requirement on two different items.
2. **Ask the shopper.** The Interviewer asks about one item per message, by a plain noun. It names up to three properties, with the likeliest unstated one first. If the shopper refuses a list, it switches to one property per message. Answers become requirements.
3. **Search and read.** A fast model drives the store's tools step by step. Aurum learns each store's search behaviour as it goes: page tokens and offsets, filters, and search modes that ignore their words. It pages on when the answer depends on seeing every row.
4. **Match strictly.** A listing counts only when its own text shows the required value. Neighbouring values are not treated as synonyms, and attributes that describe the same part must agree.
5. **Build and check the cart.** Before checkout, Aurum checks every cart line against the requirements, quantities, budget and pick rule. Where a cheaper fitting listing exists, it swaps it in. Sold-out items are replaced, and missing items are found.
6. **Finish.** Aurum carries out any procedure the request asks for at order time, then checks out. When the store truly has nothing that fits, it ends without buying.

## What makes it efficient

Every tool call is one step, and steps are limited, so Aurum avoids spending them twice.

- **Read ledger:** repeat reads of a listing or search that hasn't changed are answered from the task's own record, without using a step.
- **Compare cap:** side-by-side comparisons start at three listings.
- **Short reads:** a value search that returns three rows or fewer is read whole at once.
- **Decline guard:** the first call to end without buying is held back while steps remain, because ending early is rarely right.
- **Procedure keeper:** a rule-based second reading of the request makes sure that steps and messages stay reserved for order-time procedures.

## Models and limits

- **Light model** (Claude Haiku 5.5): drives the step-by-step tool loop.
- **Heavy model** (Claude Sonnet 5.5): reads the request and runs the independent checks, while the cost allows.
- **Spare model:** a backup for the Interviewer if the other models fail.
- **Spending:** each task has a soft cap of $0.055 and a hard cap of $0.078. Model calls are capped at 60 per task.
- **Outages:** when a provider fails, Aurum waits briefly and retries, then falls back to another model.

## Files

Aurum is a single Python file, `agent.py`.

- **Entry point:** `agent_main(problem_data)`. It takes the task (the request, the store's tools and the step limit) and returns the task's trace, a record of every step and message.
- **Dependencies:** apart from the Python standard library, it needs only the host's model client, `src.agent.proxy_client.ProxyClient`.
