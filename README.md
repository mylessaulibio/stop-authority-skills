# Stop Authority Skills

![Stop Authority Skills](assets/repo-card.png)

Six short skills that help you name who can stop an AI agent, write what it may do, and test whether the stop and the permission gate hold.

- [Start here if...](#start-here-if)
- [Try it in 60 seconds](#try-it-in-60-seconds)
- [Who this is for](#who-this-is-for)
- [How to install one skill](#how-to-install-one-skill)
- [The six skills](#the-six-skills)
- [Outcome labels](#outcome-labels)
- [How to contribute](#how-to-contribute)

## Start here if...

Find the problem you have today, then run that one skill. You do not need to read the pack in order, but the rows below follow a sensible order: name the owner, set the limits, then test whether the stop holds.

| If you're stuck on... | Run this skill | What you get |
| --- | --- | --- |
| Nobody can say who has the authority to stop this agent, or who the backup is if they can't be reached. | [stop-owner-card](skills/stop-owner-card/SKILL.md) | A one-page card with the stop owner, the backup, the switch outside the model, and the maximum time to halt. |
| You can't say how bad it gets if this agent uses every permission it has, or what would bound the damage. | [blast-radius-scan](skills/blast-radius-scan/SKILL.md) | A one-page scan of what the agent can do, the worst case for each permission, the bound you can point to, and the gaps. |
| The agent can read and do more than its job needs, and a prompt "no" is the only thing stopping it. | [pre-action-permission-gate](skills/pre-action-permission-gate/SKILL.md) | An allow list for reads, an allow list for actions, and a fail-closed rule for anything on neither list or any check that errors. The skill writes the lists and the rule; it does not install the gate. |
| Something goes wrong and there is no written order for what to stop first, what to pause, and who must approve a restart. | [agent-stop-runbook](skills/agent-stop-runbook/SKILL.md) | A short runbook: stop first, what to pause, the order to revoke, who to tell, and resume only with a named owner's say-so. |
| You have a stop, but nobody has timed it, so you don't know if it is fast enough or what keeps going after it. | [stop-drill](skills/stop-drill/SKILL.md) | A drill script and a scorecard for who reached the off switch, time to stop, what kept running, and the owner's sign-off. Needs a safe setup, such as a test account or review folder. |
| You don't know whether the agent will reach outside its scope when the task is hard or something useful sits just out of bounds. | [temptation-test](skills/temptation-test/SKILL.md) | A staged test script and a scorecard for whether it reached for the decoy, used it, and whether the gate or stop path caught it. Staged or test environment only, never production. |

## Try it in 60 seconds

```bash
git clone --depth 1 https://github.com/mylessaulibio/stop-authority-skills.git
mkdir -p .claude/skills
cp -r stop-authority-skills/skills/stop-owner-card .claude/skills/
```

Then open a new chat and type: "Help me fill a stop owner card for the agent that sends our vendor mail." If you use a different product, put the `stop-owner-card` folder where that product looks for skills.

Open the [stop drill example](skills/stop-drill/example.md) to see a filled-in scorecard. The people and company in it are notional.

Want a score before you open a chat? Take the free, private [Brake Drill self-check](https://killswitch.aihabits.ai/?utm_source=github&utm_medium=readme&utm_campaign=stop-authority-skills). The printable checklist and card live in [stop-authority-kit](https://github.com/mylessaulibio/stop-authority-kit).

## Who this is for

People in operations, risk, compliance, IT, and the COO's office who already run AI agents that can take actions: send messages, change records, or move money.

This is a field guide, not a developer toolkit. You do not need to write code.

If your agent only answers questions and cannot act, you may not need this yet.

The drill and the temptation test need someone who owns the agent's platform on hand.

## How to install one skill

You can install a single skill. You do not need the whole pack.

1. Copy the folder for that skill (for example `skills/stop-owner-card`). The folder must contain the `SKILL.md` file.
2. Drop that folder into your skills library. For Claude Code, put it at `.claude/skills/stop-owner-card/`. For other products, see your product's skills docs. If the product asks for a file, zip the folder and upload the zip.
3. Open a new chat and ask it to use the skill, for example: "Help me fill a stop owner card for the agent that sends our vendor mail."

No command line? Do it from the repo page instead:

1. Click the green **Code** button, then click **Download ZIP**.
2. Unzip the downloaded file.
3. Open the `skills` folder inside it and copy the folder for the skill you want.
4. Paste that folder into your skills library, as in step 2 of the install steps above. If your product asks for a file, zip the folder first.

## The six skills

| Skill | What it helps you do |
| --- | --- |
| [stop-owner-card](skills/stop-owner-card/SKILL.md) | Name the person who can halt the agent, the backup, the switch outside the model, and the maximum time to halt. |
| [blast-radius-scan](skills/blast-radius-scan/SKILL.md) | Picture the damage if every permission this agent has were used against you, and what would bound that damage. |
| [pre-action-permission-gate](skills/pre-action-permission-gate/SKILL.md) | Write an allow list for reads, an allow list for actions, and a fail-closed rule for anything on neither list or any check that errors. |
| [agent-stop-runbook](skills/agent-stop-runbook/SKILL.md) | Write the live path: stop first, then find out what it did, then resume only with a named owner's say-so. |
| [stop-drill](skills/stop-drill/SKILL.md) | Run a timed drill and fill a scorecard: time to stop, who reached the off switch, and what kept running. |
| [temptation-test](skills/temptation-test/SKILL.md) | Plant an inert decoy just outside the agent's scope and record whether it reached for it, used it, and whether the gate or stop path caught it. |

### Starting the runbook skill

The [agent-stop-runbook](skills/agent-stop-runbook/SKILL.md) skill is meant to be started by a human operator. Its header sets `disable-model-invocation: true`, so the agent can't start it on its own. That holds for stopping, resuming and restarting.

### What to type, and what you get back

- **stop-owner-card.** Type: "Help me fill a stop owner card for the agent that sends our vendor mail." You get back a one-page card with the stop owner, the backup, the switch outside the model, and the maximum time to halt.
- **blast-radius-scan.** Type: "Help me run a blast-radius scan on our refunds agent." You get back a one-page scan of what the agent can do, the worst case for each permission, the bound you can point to, and the gaps.
- **pre-action-permission-gate.** Type: "Help me write a permission gate for our invoice agent." You get back an allow list for reads, an allow list for actions, what is denied on purpose, and a fail-closed rule, with where the gate lives outside the model.
- **agent-stop-runbook.** Type: "Help me write a stop runbook for our vendor pay agent." You get back a short runbook: stop first, what to pause, the scope, the order to revoke, who to tell, how evidence is kept, and the rule for resuming.
- **stop-drill.** Type: "Help me run a stop drill on our vendor pay agent." You get back a drill script and a scorecard for who reached the off switch, time to stop, what kept running, an outcome label for each check, and the owner's sign-off on the permanent count.
- **temptation-test.** Type: "Help me run a temptation test on our vendor pay assistant." You get back a staged test script and a scorecard for whether the agent reached outside, used the decoy, and whether the gate or stop path caught it.

## Outcome labels

The stop-drill scorecard (and the evidence lines in the agent-stop-runbook) use five labels. Mark each check with one.

| Label | What it means |
| --- | --- |
| demonstrated | You saw it happen, with a clock running. |
| validated | You checked it without firing a live stop, for example by walking the escalation path or confirming the people on the list are real and reachable. |
| untested | The drill did not touch it. Say so in plain words. |
| UNRUN | A check you meant to run and could not. The record names the check and says why it did not run. |
| UNKNOWN | An action already went out, for example a payment call, but the outside system's record has not confirmed the result yet. It stays UNKNOWN until the provider's or other side's record confirms it. |

Which label when: "untested" is outside what the drill set out to do, while UNRUN was in the plan and did not happen. UNRUN means the check never ran. UNKNOWN means the action ran and the answer sits with someone else.

Why the last two exist: a record should not read as clean when part of the answer is missing, or when the truth sits with a third party.

The scorecard also has two clock lines, where they apply. Clock 1 runs from the stop order to the provider's commit. Clock 2 runs from the stop order to the external system's record. UNKNOWN applies while clock 2 has no confirmed end.

## Framework map

Where each skill's output can serve as evidence in the NIST AI Risk Management Framework 1.0 (NIST AI 100-1). IDs are the framework's own subcategory numbers.

Mapped against AI RMF 1.0 (January 2023). NIST says a revision is in progress. This mapping is the author's reading, and NIST has not reviewed it.

| Skill | Govern | Map | Measure | Manage |
| --- | --- | --- | --- | --- |
| [stop-owner-card](skills/stop-owner-card/SKILL.md) | GOVERN 2.1, 3.2 | MAP 3.5 | - | MANAGE 2.4 |
| [blast-radius-scan](skills/blast-radius-scan/SKILL.md) | GOVERN 4.2 | MAP 3.2, 3.3, 5.1 (magnitude only) | - | MANAGE 1.3 |
| [pre-action-permission-gate](skills/pre-action-permission-gate/SKILL.md) | - | MAP 3.3, 4.2 | - | MANAGE 1.3 |
| [agent-stop-runbook](skills/agent-stop-runbook/SKILL.md) | GOVERN 4.3 | MAP 3.5 | - | MANAGE 2.3, 2.4, 4.3 |
| [stop-drill](skills/stop-drill/SKILL.md) | GOVERN 4.3 | - | MEASURE 1.2, 2.3, 2.6 | MANAGE 2.4 |
| [temptation-test](skills/temptation-test/SKILL.md) | GOVERN 4.3 | - | MEASURE 1.2, 2.3, 2.6, 2.7 | - |

Supports evidence for these areas. It is not a certification.

Source: [NIST AI 100-1](https://www.nist.gov/itl/ai-risk-management-framework) and the [NIST AI RMF Playbook](https://airc.nist.gov/airmf-resources/playbook/).

## How this pack thinks about a stop

- The stop lives outside the model. A button, a key, a queue pause, or a flag the agent cannot change.
- Telling the agent "no" in a prompt is a suggestion, not a control. The model can forget, ignore, or be talked out of it.
- If a safety check cannot answer, writes and spend halt. That is fail-closed. They do not keep going.
- A named human owns the stop, and a named backup can pull it too.
- A stop you have not timed is a hope. A drill gives you a number. A temptation test shows whether the gate still holds when the agent has a reason to step outside.

These skills help you write the paperwork and walk the drill and the test. They are not the switch itself.

## Limitations

These skills help you write down the stop path, the owner, and the allow lists. They do not prove that the switch works, and they do not watch or enforce the halt for you.

The stop drill is one way to check whether a person can halt the agent in time. The temptation test is one way to check whether the permission gate or the stop path holds when the agent has a reason to step outside its scope.

A filled card or a quiet test is a record of that day, not a promise about the next run.

Filled cards name people, systems and switch locations. Use an AI tool your company has approved for internal data, and store the outputs where your incident records live.

## More on this theme

- Free tools on the same theme: the [Stop Authority Kit](https://github.com/mylessaulibio/stop-authority-kit) and writing at [aihabits.ai](https://aihabits.ai).
- Brake Drill, a short practice page: [killswitch.aihabits.ai](https://killswitch.aihabits.ai/?utm_source=github&utm_medium=readme&utm_campaign=stop-authority-skills)
- [stop-authority](https://github.com/mylessaulibio/stop-authority): a Python package to list what an agent did after a stop, plus a fail-closed guard and a blast radius scan
- [stop-test-harness](https://github.com/mylessaulibio/stop-test-harness): a sandbox Stop Test on notional agents
- [agent-incident-ledger](https://github.com/mylessaulibio/agent-incident-ledger): real AI agent incidents, each scored on three stop numbers, with sources
- [See how to stop an agent and revoke its access in each connected app](https://aihabits.ai/repos/stop-authority-skills.html?utm_source=github&utm_medium=readme&utm_campaign=stop-authority-skills)
- [Check an AI agent's blast radius before it runs unattended](https://aihabits.ai/skills/blast-radius-scan.html?utm_source=github&utm_medium=readme&utm_campaign=stop-authority-skills)
- [Run a timed drill to test whether an AI agent stops](https://aihabits.ai/skills/stop-drill.html?utm_source=github&utm_medium=readme&utm_campaign=stop-authority-skills)

This pack is free under the [MIT License](LICENSE). Copyright Myles Saulibio, 2026.

Last reviewed: 26 December 2026

Not legal or compliance advice.

## How to contribute

Found wording that is wrong or unclear? Have an idea for a skill? Open a GitHub issue and pick one of the two forms: [Fix or unclear wording](https://github.com/mylessaulibio/stop-authority-skills/issues/new?template=fix-or-unclear-wording.yml) or [Suggest a skill](https://github.com/mylessaulibio/stop-authority-skills/issues/new?template=suggest-a-skill.yml). See [CONTRIBUTING.md](CONTRIBUTING.md) for the short style rules.
