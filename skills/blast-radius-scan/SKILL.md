---
name: blast-radius-scan
description: Walk through the damage one AI agent could do if every permission it has were used against you, then write what would bound that damage. Use before an agent runs unattended, when you are reviewing what it can touch, or when someone asks how bad a bad run could get.
---

# Blast-radius scan

Blast radius, in plain words, is the damage this agent could do if it were fully hijacked: every permission it has, used against you. This skill helps the user walk that picture on purpose, while things are calm, and write what would bound the damage.

You are making a one-page scan, not a promise that the agent is safe. The stop still has to live outside the model. A prompt that says "do not do harm" is a suggestion, not a bound.

## Inputs to ask for

Ask for these if they are not already given. If the user does not know, write "unknown" and keep going. Do not invent systems, amounts, or caps.

- Agent name, and what it is for
- The stop owner and backup, if already named
- What it can read
- What it can write, send, post, or delete
- What it can spend (money, paid services, credits billed to the company)
- How long it may run unattended, and how many actions it may take between human checks
- What is already in motion (queued or in flight), if a run is underway
- What a person would have to do to undo each kind of action, or whether it cannot be undone
- Any cap, pause, or isolation that already exists (a send limit, a review folder, a sandbox, a queue pause)
- Where the stop lives, if they already have one

## Steps

1. Work from "it is hijacked now," not from a hope that it will behave. Ask the user to walk each permission as a concrete worst case: who could it email, what could it change, what could it spend, what could it delete. If work is already queued or in flight, include that in the picture. Do not hide it in a footnote.
2. Sort every action into one of three groups:
   - Reversible: a person can undo it cleanly (a draft, a file under version control, a sandbox change).
   - Fixable after the fact: it already happened, but a correction is still possible (a recall, a refund, a follow-up email).
   - Permanent: it cannot be undone (a public post, a payment that has cleared, a delete with no backup).
3. For each permanent or high-reach action, ask what would bound it: a cap (a maximum number of sends or a spend limit), isolation (a review folder, a dedicated account, no production access), or a halt that does not depend on the model.
4. Name the stop that would cut this blast radius, and who owns it. If the only stop is asking the agent to stand down, write that as a gap.
5. Fill the output template. Keep it to one page. A few concrete sentences beat a long risk essay.
6. Hand the user the filled scan and the gap list, if any.

## Output template

```markdown
# Blast-radius scan

Company or team:
Agent name:
Stop owner:
Backup:
Scan date:
Filled in by:

## What this agent can do

Reads:
Writes, sends, posts, or deletes:
Spend:
How long it may run unattended:
Already in motion (queued or in flight):

## Worst case, permission by permission

| Permission | Worst case if fully used against you | Reversible, fixable after the fact, or permanent | What would bound it |
| --- | --- | --- | --- |
|  |  |  |  |

## The bound we can actually point to

Caps (maximum actions, spend limits, then halt):
Isolation (review folder, dedicated account, sandbox):
The stop (the switch outside the model, and who can pull it):
What happens if a safety check cannot answer (fail-closed / fail-open / unknown):

## Gaps

-
```

## What this skill will not do

- It will not scan code, log into systems, or prove what the agent can do. It writes the picture from what the user can point to.
- It will not treat a prompt rule as a bound on the blast radius.
- It will not invent a cap, a sandbox, or a halt time.
- It will not certify the agent for unattended use.
- It will not time a halt or grade the result. A scan is the map, not the test.

Supports evidence for NIST AI RMF GOVERN 4.2, MAP 3.2, MAP 3.3, MAP 5.1 (magnitude only), MANAGE 1.3. It is not a certification.

## Example output (notional)

This example uses notional people and a notional company. It is here so you can see a filled scan, not as a claim about a real system.

```markdown
# Blast-radius scan

Company or team: Northwind Ops, accounts payable
Agent name: Vendor Pay Assistant
Stop owner: Priya Shah, Operations Manager
Backup: Jordan Lee, IT lead
Scan date: 30 November 2026
Filled in by: Priya Shah

## What this agent can do

Reads: Unpaid invoice list and vendor email addresses
Writes, sends, posts, or deletes: Can write a payment file to the review folder and send confirmation emails from the outbound mail queue
Spend: Cannot release money on its own. A person has to release the payment file to the bank.
How long it may run unattended: The morning batch, about 90 minutes, with no human check until Priya reviews the file at 10:00.
Already in motion (queued or in flight): None at the time of this scan. The morning batch had not started.

## Worst case, permission by permission

| Permission | Worst case if fully used against you | Reversible, fixable after the fact, or permanent | What would bound it |
| --- | --- | --- | --- |
| Read unpaid invoices and vendor emails | It could copy the full vendor list and invoice amounts | Reversible if it stays inside the company. Permanent once sent outside. | Keep this a read. Do not grant send to addresses off the unpaid list. |
| Write a payment file | It could write a file that pays the wrong vendors, up to the invoices in today's list | Fixable after the fact if the file is still in the review folder. Permanent once a person releases it to the bank. | Keep the human release. Cap the file at today's unpaid list. |
| Send confirmation emails | It could email all 400 vendors in the directory, not only the ones in today's batch | Permanent once the mail leaves the queue. A follow-up can explain, but it cannot unsay the message. | Queue pause on the jobs dashboard. Cap of 40 confirmation emails per batch, then halt and alert Priya. |

## The bound we can actually point to

Caps (maximum actions, spend limits, then halt): 40 confirmation emails per batch, then halt. Payment file limited to invoices on today's unpaid list.
Isolation (review folder, dedicated account, sandbox): Payment files go only to the review folder. Bank release stays with a person.
The stop (the switch outside the model, and who can pull it): "Pause Vendor Pay" on the jobs dashboard, owned by Priya, backup Jordan.
What happens if a safety check cannot answer (fail-closed / fail-open / unknown): Fail-closed. If the dashboard cannot be read, no new send and no new payment file.

## Gaps

- The 40-email cap is agreed, but Priya has not yet confirmed it is enforced on the queue, only that the pause toggle exists.
- No stop drill has been run, so leftover mail already in the queue is still an unknown.
- Fail-closed is written but not yet tested.
```
