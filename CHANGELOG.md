# Changelog

## Unreleased

### 2026-12-31: explain how to start the runbook skill

The README now explains that a human operator starts the agent-stop-runbook skill.

### 2026-12-10: Related repos in the README

**Intent**

Add a short list of the three related code repos under "More on this theme".

**Purpose**

Someone who has used the skills can find the package, the sandbox Stop Test and the incident ledger without leaving the page.

- README: added "What to type, and what you get back" under the six skills.
- Added two issue forms, "Fix or unclear wording" and "Suggest a skill", and a "How to contribute" section in the README.
- Added CONTRIBUTING.md.
- stop-drill: the After step now describes the two-step check, the fixed drill and then the re-drill with the inputs varied.
- temptation-test: moved the long notional example to example.md in the same folder.

## v0.1.0 (10 December 2026)

### 2026-12-06: UNRUN and UNKNOWN outcome labels, and two clocks

**Intent**

Add two outcome labels, UNRUN and UNKNOWN, next to demonstrated, validated and untested, and two clock lines for the stop-drill scorecard: stop order to the provider's commit, and stop order to the external system's record.

**Purpose**

A stop record should not read as clean when part of the answer is missing. UNRUN names a check that could not be run and says why it did not run. UNKNOWN marks an action that already went out, such as a payment call, where the other side's record has not confirmed the result yet. It stays UNKNOWN until that record confirms it, so a third party's silence is not written up as a clean result. UNKNOWN applies while the second clock has no confirmed end.

Label naming borrowed from a public LinkedIn exchange with Marcin Marzec (Saphan Systems).

**Files**

- README.md: new "Outcome labels" section, and the stop-drill line mentions the labels.
- skills/stop-drill/SKILL.md: label guidance, two clock lines and an outcome labels table in the scorecard, filled into the notional example, and two new "will not do" lines.
- skills/agent-stop-runbook/SKILL.md: a short note, and two evidence lines for UNKNOWN and UNRUN items.


Initial release. Six stop authority skills:

- stop-owner-card
- blast-radius-scan
- pre-action-permission-gate
- agent-stop-runbook
- stop-drill
- temptation-test
