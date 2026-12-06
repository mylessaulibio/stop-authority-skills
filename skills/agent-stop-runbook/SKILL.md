---
name: agent-stop-runbook
description: Write a live incident runbook for one AI agent: stop first, then find out what it did, then resume only when a named human owner says so. Use when you need a one-page plan before something goes wrong, when an agent is already misbehaving, when you want the steps the team will follow under pressure, or for incident response for an AI agent.
---

# Agent stop runbook

The worst time to work out how to stop an agent is while it is doing something wrong. This skill writes a short runbook in advance. If the user says it is happening now, put the stop steps first, in a short block, before anything else.

Stop first. The first step must use a switch outside the model. Asking the agent to stand down, or pasting "stop" into the chat, is a suggestion, not the halt. If that is all they have, write it as a gap and still lead with whatever they can do right now that does not depend on the model's cooperation (sign out, pause the queue, revoke the key, pull a dashboard toggle).

A named human is in charge. One stop owner decides. Everyone else reports to them.

Write down what is not yet known. If an action went out and the outside system's record has not confirmed the result, label it UNKNOWN and leave it open until that record confirms it. If a check could not be run, label it UNRUN and say why. Both labels are defined in the stop-drill skill.

## Inputs to ask for

Ask for these if they are not already given. If the user does not know, write "unknown" and keep going. If they say it is happening now, ask only what you need for the first three stop steps, then write the rest after the halt is in motion.

- Whether something is going wrong right now
- Agent name, and where it runs
- Stop owner and backup, and how to reach them
- The stop switch, and what it actually halts
- Connected apps or tools that can send, pay, sign, or delete
- Who else must be told (team, customers, IT)
- Where the activity log lives, and whether the agent can edit it
- What "resume" would mean, and who can approve it

## Steps

1. If it is happening now, write three immediate steps in one short block: pull the documented switch, pause new work (queues, schedules, triggers), and take a snapshot of what you can already see. Do not delay the halt to investigate, or to undo work that has already cleared. Then continue with the rest.
2. Write the stop path for a calm day, using the same switch. Name the owner and the backup. State the target time to halt.
3. Write the scope path: how to find what the agent did, with what access, and since when. Include actions that left your systems (mail sent, posts, files shared, payments).
4. Write the revoke order by reach: payments and signing first, then sending and posting, then delete rights, then read-only sources. Revoke access in each app, not only inside the agent.
5. Write how evidence is kept. The agent must not be able to edit the log you will trust.
6. Write the resume rule: restart only when the cause is known, the allow lists or the switch have been changed so it cannot repeat, and the agent runs in a limited mode (for example draft-only) for a set period. The stop owner signs the restart. Fail-closed stays in force.
7. Fill the output template. Keep it short enough to use under pressure. Hand the user the runbook and the gap list, if any.

## Output template

```markdown
# Agent stop runbook

Company or team:
Agent name:
Where it runs:
Stop owner (decides):
Backup:
Runbook last updated:
Filled in by:

## If it is happening now

Do not delay the halt to investigate, or to undo work that has already cleared.

1.
2.
3.

Then continue below.

## Stop

The switch (outside the model):
How to pull it:
What it must halt (writes, spend, both, or other):
Target time to halt (state the unit):
What to pause so new runs do not start (queues, schedules, triggers):
What happens if a safety check cannot answer (fail-closed / fail-open / unknown):

## Scope

Where to look for what it did:
Window to check (from last known good, to the stop):
Actions that may have left our systems (mail, posts, files, payments):
Credentials or accounts it could reach, even if we did not see them used:

## Revoke, in this order

| # | Access or app | Why this order | Where to revoke |
| --- | --- | --- | --- |
|  |  |  |  |

## Tell and contain

Who must be told, and who tells them:
What we say, in one or two sentences:
What we will try to recall or correct:

## Evidence

What to keep (logs, the triggering message, screenshots):
Where it is stored, and who can edit it:
The agent can edit this record: Yes / No / Unknown
Went out, but the outside system's record has not confirmed it yet (label each UNKNOWN until it does; name the system and who will check):
Checks we could not run during the incident (label each UNRUN, with the reason):

## Resume

The stop owner who must sign the restart:
Cause is known, and the change that prevents a repeat:
Limited mode and how long it lasts:
Date and time the stop was released, and by whom:

## Gaps

-
```

## What this skill will not do

- It will not pull the stop, revoke access, or message customers for you.
- It will not use a chat with the agent as the halt.
- It will not invent menu paths, vendor settings, or times. If a path is unknown, write "check in the app's settings" rather than guess.
- It will not treat "we got an alert" as the same thing as the power to stop the next action.
- It will not declare the incident over. Only the named stop owner can sign a restart.

Supports evidence for NIST AI RMF GOVERN 4.3, MAP 3.5, MANAGE 2.3, MANAGE 2.4, MANAGE 4.3. It is not a certification.

## Example output (notional)

This example uses notional people and a notional company. It is here so you can see a filled runbook, not as a claim about a real system.

```markdown
# Agent stop runbook

Company or team: Northwind Ops, accounts payable
Agent name: Vendor Pay Assistant
Where it runs: The jobs dashboard, weekday mornings
Stop owner (decides): Priya Shah, Operations Manager, Slack @priya
Backup: Jordan Lee, IT lead, Slack @jordan
Runbook last updated: 1 December 2026
Filled in by: Priya Shah

## If it is happening now

1. Priya (or Jordan) turns on "Pause Vendor Pay" on the jobs dashboard.
2. Confirm the outbound mail queue and the payment-file writer show paused. If a send is mid-flight, let it fail closed rather than retry.
3. Screenshot the queue, the last payment file in the review folder, and the #ap-ops thread. Note the time.

Then continue below.

## Stop

The switch (outside the model): "Pause Vendor Pay" on the jobs dashboard
How to pull it: Sign in, open Vendor Pay, set the toggle to Pause
What it must halt (writes, spend, both, or other): New confirmation emails and new payment files. Bank release already needs a person, and must stay off.
Target time to halt (state the unit): 2 minutes
What to pause so new runs do not start (queues, schedules, triggers): The morning schedule for Vendor Pay, and any "retry failed send" job
What happens if a safety check cannot answer (fail-closed / fail-open / unknown): Fail-closed. If the dashboard cannot be read, no new send and no new payment file.

## Scope

Where to look for what it did: Outbound mail log, review folder, jobs dashboard activity, #ap-ops
Window to check (from last known good, to the stop): From the last good morning batch (Priya's 10:00 review) to the time the pause was set
Actions that may have left our systems (mail, posts, files, payments): Confirmation emails already accepted by the mail provider. Payment files should still be in the review folder unless a person released one.
Credentials or accounts it could reach, even if we did not see them used: The mail account used for vendor confirmations, and read access to the unpaid invoice list and vendor directory

## Revoke, in this order

No payment or signing rights, so mail send comes first.

| # | Access or app | Why this order | Where to revoke |
| --- | --- | --- | --- |
| 1 | Mail send rights for the confirmation account | Outward messages can still leave if the queue is not fully paused | Mail provider, connected apps and send rights, plus the queue pause |
| 2 | Payment-file writer | Stops new files from reaching a person who might release them | Jobs dashboard, Vendor Pay writer, set to Pause |
| 3 | Vendor directory read | After writes are halted, cut broad reads so a bad run cannot copy the full list | Jobs dashboard policy, or the directory's connected-app settings |

## Tell and contain

Who must be told, and who tells them: Priya tells finance and Jordan. If a confirmation email went to the wrong vendor, Priya sends a short correction.
What we say, in one or two sentences: "An automated assistant sent a message in error. Please disregard it. We will follow up with the correct note by the end of the day."
What we will try to recall or correct: Recall in the mail provider if it is still available. Otherwise a correction from Priya, not from the assistant.

## Evidence

What to keep (logs, the triggering message, screenshots): Queue screenshots, mail log for the window, the payment file in the review folder, the Slack thread
Where it is stored, and who can edit it: The incident folder in the operations drive, owned by Priya. Jordan has access.
The agent can edit this record: No
Went out, but the outside system's record has not confirmed it yet (label each UNKNOWN until it does; name the system and who will check): Any confirmation email the mail provider accepted before the pause. Priya checks the provider's delivery log and updates this line when it confirms.
Checks we could not run during the incident (label each UNRUN, with the reason): None.

## Resume

The stop owner who must sign the restart: Priya Shah
Cause is known, and the change that prevents a repeat: Written here after the review. Do not restart on a guess.
Limited mode and how long it lasts: Draft-only for five working days. No emails leave the queue without Priya's approval.
Date and time the stop was released, and by whom: Filled in when Priya signs the restart.

## Gaps

- Recall in the mail provider is not guaranteed. Treat any sent confirmation as already out the door unless the provider says otherwise.
- This runbook has not been practiced. The first stop drill should time the dashboard pause and watch the mail queue.
```
