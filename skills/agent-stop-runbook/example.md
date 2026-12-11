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
