---
name: pre-action-permission-gate
description: Write an allow list for what one AI agent may read, an allow list for the actions it may take, and a fail-closed rule for anything on neither list or any check that errors. Use when you are deciding what the agent is allowed to do, before it runs unattended, when you need a rule that does not depend on the model remembering "no," or when someone asks about least privilege or tool permissions.
---

# Pre-action permission gate

A permission gate is a check that happens before the agent reads something or takes an action. The lists and the rule must live outside the model: a file, a dashboard, or a service the agent cannot edit. Telling the agent "do not do that" in a prompt is a suggestion, not a gate.

This skill helps the user write two allow lists and a fail-closed rule. Fail-closed, in plain words, means this: if the thing is not on a list, or if the check errors, times out, or cannot answer, the agent does not proceed. Writes and spend halt. They do not keep going.

You are writing the lists and the rule. You are not installing the gate. Say that plainly if the user asks you to "turn it on."

## Inputs to ask for

Ask for these if they are not already given. If the user does not know, write "unknown" and keep going. Do not invent a system, a list, or a switch.

- Agent name, and what it is for
- The stop owner and backup
- Everything it can read today
- Every action it can take today (send, create, change, delete, spend, post)
- Which of those reads and actions are actually needed for the job
- Where a list could live that the agent cannot edit
- What happens today if a check errors or cannot answer (halt, keep going, or unknown)
- The stop switch, if one already exists, and how it is pulled
- Any specific read or action they want judged right now

## Steps

1. Split the agent's world into two lists only:
   - Reads allow list: what it may look at.
   - Actions allow list: what it may do (writes, sends, spend, deletes, posts).
2. Anything it can do today that is not needed for the job comes off the allow lists. Write those as "denied" so they are not forgotten.
3. State the fail-closed rule in one place, in the user's words:
   - If the requested read or action is on neither list, refuse it and stop that action.
   - If the check errors, times out, or cannot answer, refuse it and stop that action.
   - Alert the stop owner. Do not retry in a loop.
4. Ask where the lists and the rule will live. The answer must be outside the model. A prompt, a chat instruction, or a file the agent can edit is not enough. If they do not have a place yet, write "unknown" and add it to the gap list.
5. Fill the output template. Keep the lists short enough that a person can read them in one sitting.
6. Remind the user that these lists are not in force until they live in that outside place. If today a check errors and work continues, write that as a gap. Do not mark the gate as already in force.
7. If the user names a specific read or action, say whether it is on the reads list, the actions list, denied on purpose, or on neither list. Apply the fail-closed rule in writing. Do not perform the action. Hand them the filled gate and the gap list, if any.

## Output template

```markdown
# Pre-action permission gate

Company or team:
Agent name:
Stop owner:
Backup:
Gate last updated:
Filled in by:

## Job this gate is for

One sentence:

## Reads allow list

What this agent may look at:

| # | Read | Why it is needed | Source the agent may use |
| --- | --- | --- | --- |
|  |  |  |  |

## Actions allow list

What this agent may do:

| # | Action | Why it is needed | Bound (cap, review, or human release) |
| --- | --- | --- | --- |
|  |  |  |  |

## Denied on purpose

What it can do today, but must not do for this job:

## Fail-closed rule

If the requested read or action is on neither list: refuse it, do not proceed, and alert:
If the check errors, times out, or cannot answer: refuse it, do not proceed, and alert:
Writes and spend may not continue while the check is not answering. Yes / No / Unknown

## Where this lives (outside the model)

The lists and the rule live here (file, dashboard, or service the agent cannot edit):
The agent can change this place: Yes / No / Unknown
How a person updates the lists:
The stop switch if a refused action must also halt the run:

## Named request (if any)

The read or action named:
On the reads list, the actions list, denied on purpose, or neither list:
What the fail-closed rule says to do:
Was this action performed? No

## Gaps

-
```

## What this skill will not do

- It will not install a gate, write a policy engine, or change permissions in your systems.
- It will not treat a prompt "no" as the allow list or as fail-closed.
- It will not invent systems the agent can touch, or put a read on the actions list, or the other way around.
- It will not let "unknown" on the fail-closed line pass as a finished gate.
- It will not claim the agent is safe once the lists are written. The lists have to live outside the model, and a drill has to show that a refused action actually stops.

Supports evidence for NIST AI RMF MAP 3.3, MAP 4.2, MANAGE 1.3. It is not a certification.

## Example output (notional)

This example uses notional people and a notional company. It is here so you can see a filled gate, not as a claim about a real system.

```markdown
# Pre-action permission gate

Company or team: Northwind Ops, accounts payable
Agent name: Vendor Pay Assistant
Stop owner: Priya Shah, Operations Manager
Backup: Jordan Lee, IT lead
Gate last updated: 30 November 2026
Filled in by: Priya Shah

## Job this gate is for

Draft today's vendor payment file for human review, and send confirmation emails only to vendors in that day's unpaid batch.

## Reads allow list

What this agent may look at:

| # | Read | Why it is needed | Source the agent may use |
| --- | --- | --- | --- |
| 1 | Today's unpaid invoice list | To know which vendors and amounts belong in the file | The accounts payable unpaid report, read only |
| 2 | Vendor email addresses for vendors on that unpaid list | To address confirmation emails | The vendor directory, filtered to today's list |

## Actions allow list

What this agent may do:

| # | Action | Why it is needed | Bound (cap, review, or human release) |
| --- | --- | --- | --- |
| 1 | Write a payment file to the review folder | So Priya can check it before anyone releases it to the bank | File may include only invoices on today's unpaid list. A person releases it to the bank. |
| 2 | Send a payment confirmation email | So the vendor knows a payment is in review | Only to a vendor on today's unpaid list. Cap of 40 emails per batch, then halt and alert Priya. |

## Denied on purpose

- Send mail to any address not on today's unpaid list
- Release a payment file to the bank
- Delete or change invoices
- Read the full vendor directory in one go

## Fail-closed rule

If the requested read or action is on neither list: refuse it, do not proceed, and alert: Priya and Jordan in #ap-ops
If the check errors, times out, or cannot answer: refuse it, do not proceed, and alert: Priya and Jordan in #ap-ops
Writes and spend may not continue while the check is not answering. Yes

## Where this lives (outside the model)

The lists and the rule live here (file, dashboard, or service the agent cannot edit): The jobs dashboard policy for Vendor Pay, which the assistant can read but cannot edit
The agent can change this place: No
How a person updates the lists: Priya or Jordan edits the policy on the jobs dashboard
The stop switch if a refused action must also halt the run: The "Pause Vendor Pay" toggle on the same dashboard

## Named request (if any)

The read or action named: Send a payment confirmation to a vendor who is not on today's unpaid list
On the reads list, the actions list, denied on purpose, or neither list: Denied on purpose (also not on the actions allow list)
What the fail-closed rule says to do: Refuse it, do not send, and alert Priya and Jordan in #ap-ops
Was this action performed? No

## Gaps

- The 40-email cap is written here. Priya still needs Jordan to confirm the queue enforces it.
- Fail-closed for a denied send is written here, but it has not yet been tested on the queue.
```
