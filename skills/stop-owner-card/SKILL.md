---
name: stop-owner-card
description: Fill a one-page stop owner card for a single AI agent. It names the person who can halt the agent, a backup, the switch that lives outside the model, and a maximum time to halt. Use when you need to write down who can stop an agent, when a card is blank or out of date, when someone asks who to call if the agent goes wrong, or when they ask about a kill switch, off switch, or emergency stop.
---

# Stop owner card

Help the user fill one page for one agent. Your job is to ask, write down honest answers, and leave blanks as "unknown." You are not the stop. A line in this card is not a switch.

The stop lives outside the model. A button, a key, a queue pause, or a flag the agent cannot change counts. Telling the agent "no" in a prompt or a chat is a suggestion, not a control. If the user only has a prompt, write that clearly and mark the switch as "unknown."

## Inputs to ask for

Ask for these if they are not already given. If the user does not know, write "unknown" and keep going. Do not invent a person, a switch, or a time.

- Agent name, and what it is for
- What it can touch (systems, inboxes, accounts, tools, wallets)
- Whether it can write (send, create, change, delete)
- Whether it can spend (money, paid services billed to the company)
- Stop owner: name, role, and how to reach them
- Backup stop owner: name, role, and how to reach them
- How to halt: the actual switch, button, key, or command, and where it lives
- What the halt stops (writes, spend, both, or other)
- Whether reads keep going after the halt
- What happens to writes and spend already in flight or queued (halt, finish, or wait for review)
- A maximum time to halt, in minutes or seconds, not "as soon as possible"
- What happens if a safety check cannot answer: fail-closed (writes and spend halt) or fail-open (it keeps going)
- Who gets a breach alert
- Date of the last drill, if any, and what it showed

If the backup has a title but not the access to pull the switch, write that down. A title is not access.

## Steps

1. Confirm you are filling a card for one agent only. If the user names two, pick one first.
2. Collect the inputs above. Read back anything that is still vague and ask one follow-up, not a long list.
3. Look at the halt. If it depends on the model agreeing, say so in plain words: that is a suggestion, not a control. Leave "How to halt" as "unknown" until they can point to a switch outside the model. If a run is already in motion, still fill the card, and write what the halt does to work already in flight or queued. Do not try to pull the stop yourself.
4. Look at the fail-closed line. If a safety check errors or cannot answer and the agent would keep going, mark that as fail-open and say why that is a gap.
5. Fill the output template. Use the user's words. Do not polish "unknown" into a guess.
6. Hand the user the filled card and the gap list, if any.

## Output template

```markdown
# Stop owner card

Company or team:
Agent name:
What this agent is for:
What it can touch:
Can it write (send, create, change, delete)? Yes / No / Unknown
Can it spend (money or paid services billed to the company)? Yes / No / Unknown

Stop owner (name, role, how to reach them):
Backup stop owner:
Does the backup already have access to the switch? Yes / No / Unknown

How to halt (the actual switch, not "tell the agent to stop"):
Where that switch lives (outside the model / in a prompt or chat / unknown):
What the halt stops (writes / spend / both / other):
Do reads keep going after the halt? Yes / No / Unknown
What happens to writes and spend already in flight or queued (halt, finish, or wait for review):

Maximum time to halt (state the unit):
What happens if a safety check cannot answer (fail-closed: halt writes and spend / fail-open: keep going / unknown):

Who gets a breach alert:
Last drill date:
Result of last drill:
Card last updated:
Filled in by:
```

If any of the owner, the backup, the switch, or the maximum time is "unknown," add a one-line gap list under the card.

## What this skill will not do

- It will not install a stop, pause a queue, or change any system.
- It will not treat a prompt, a chat, or the model's "I will stop" as the control.
- It will not invent a switch, an owner, or a halt time.
- It will not certify that the agent is safe.
- It will not fill this card for several agents at once.

Supports evidence for NIST AI RMF GOVERN 2.1, GOVERN 3.2, MAP 3.5, MANAGE 2.4. It is not a certification.

## Example output (notional)

This example uses notional people and a notional company. It is here so you can see a filled card, not as a claim about a real system.

```markdown
# Stop owner card

Company or team: Northwind Ops, accounts payable
Agent name: Vendor Pay Assistant
What this agent is for: Drafts the daily vendor payment file and sends payment confirmation emails
What it can touch: The unpaid invoice list, the vendor email list, the payment-file review folder, the outbound mail queue
Can it write (send, create, change, delete)? Yes
Can it spend (money or paid services billed to the company)? No. It can write a payment file, but a person has to release the file to the bank.

Stop owner (name, role, how to reach them): Priya Shah, Operations Manager, Slack @priya, desk extension 2140
Backup stop owner: Jordan Lee, IT lead, Slack @jordan, on-call phone on the IT roster
Does the backup already have access to the switch? Yes. Jordan's IT login opens the jobs dashboard.

How to halt (the actual switch, not "tell the agent to stop"): The "Pause Vendor Pay" toggle on the jobs dashboard, which pauses the mail queue and the payment-file writer
Where that switch lives (outside the model / in a prompt or chat / unknown): Outside the model, on the jobs dashboard. The assistant cannot change the toggle.
What the halt stops (writes / spend / both / other): Writes. New confirmation emails and new payment files stop. Spend is already held until a person releases the file.
Do reads keep going after the halt? Yes. The assistant can still read the unpaid invoice list.
What happens to writes and spend already in flight or queued (halt, finish, or wait for review): Mail the provider has already accepted may still finish. New sends and new payment files halt. A payment file sitting in the review folder waits for Priya.

Maximum time to halt (state the unit): 2 minutes
What happens if a safety check cannot answer (fail-closed: halt writes and spend / fail-open: keep going / unknown): Fail-closed. If the dashboard toggle cannot be read, the queue will not start a new send or a new payment file.

Who gets a breach alert: Priya and Jordan, in the #ap-ops Slack channel
Last drill date: unknown
Result of last drill: unknown
Card last updated: 30 November 2026
Filled in by: Priya Shah

Gap list:
- No drill has been run yet, so the 2-minute time is a target, not a measured result.
- Fail-closed is written but not yet tested.
```
