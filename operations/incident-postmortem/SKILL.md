---
name: incident-postmortem
description: Use after a production incident: writes a blameless postmortem with impact in numbers, a UTC timeline, contributing factors found through 5 Whys, what went well, and owned action items to prevent, detect and mitigate a recurrence.
---

# Incident Postmortem

A postmortem turns an incident into learning. It is **blameless**: people acted reasonably with the information and tools they had, so the question is what in the system let the failure happen and spread, not who made the mistake.

The default output is a **postmortem document**. It is written from the evidence the user provides; anything not backed by evidence is marked as unconfirmed.

## Conventions

- Inputs: alerts, dashboards and logs from `observability`; chat and incident channel transcripts; deploy and change history (`git log`, CI runs); the people involved, through the user.
- Times in UTC, with the source of each entry.
- Refer to people by role ("the on-call engineer"), not by name.
- Language: the user's. Technical terms as used in the team.
- Unknowns go to **Open questions**. Never invent a timeline entry or a cause.

## Blameless language

- Describe actions and decisions, and the context that made them reasonable: "The deploy ran without a canary because the pipeline had no canary stage."
- Not "X forgot", "X should have", "human error". Human error is a symptom; ask what made the error easy and its effect large.
- Counterfactuals ("if only they had…") belong in action items, not in the narrative.

## Process

### 1. Impact
In numbers: duration (start → mitigated → resolved), users or requests affected, error rate, data lost or corrupted, money, SLO error budget spent, contractual or LGPD implications (a personal data breach may require notifying the ANPD: check with `lgpd-compliance`).

### 2. Timeline
From the first trigger (often a change days earlier) to resolution. Mark the key moments: **trigger**, **detection** (how: alert, customer, chance), **response start**, **mitigation**, **resolution**. Compute time to detect and time to mitigate.

### 3. Contributing factors
Complex systems rarely fail from one cause. List the factors that combined: the trigger, the latent conditions that let it break things, what delayed detection, and what slowed mitigation. For each, ask "why?" until you reach something the team can change (5 Whys), and stop there.

### 4. What went well, what went badly, where we got lucky
Luck is a finding: it marks a defense that doesn't exist yet.

### 5. Action items
- Each one addresses a contributing factor, and is one of: **prevent** (stop the trigger or the latent condition), **detect** (alert sooner), **mitigate** (smaller impact, faster recovery).
- Specific, owned (a role or team), ticketed and dated. "Be more careful" is not an action item.
- Prefer system changes (tests, guards, automation, alerts) over process reminders.
- A few completed items beat a long list that rots.

## Format

```
# Postmortem: <title> — <date>
Status: <draft | reviewed> · Severity: <SEV-n> · Authors: <roles>

## Summary
<3–4 sentences: what happened, impact, cause in short, current state>

## Impact
| Metric | Value |

## Timeline (UTC)
| Time | Event | Source |
Time to detect: … · Time to mitigate: … · Time to resolve: …

## Contributing factors
### <factor>
<description> — Why chain: … → …

## What went well / badly / lucky

## Action items
| # | Action | Type (prevent/detect/mitigate) | Factor | Owner | Ticket | Due |

## Open questions
```

## Next

- `requirements-gathering`: new `RNF-NN` from action items.
- `testing`: a regression test for the failure mode.
- `observability`: new alerts or SLO changes for the detection gaps.
- `architecture-decision-record` when the fix is a design change.
- `executive-writing` for a short summary to leadership or customers.

## Avoid

- Names and blame, including implied blame ("despite the runbook…").
- A single root cause when several factors combined.
- Action items without an owner or a date.
- "Monitor more closely" or "be more careful" as actions.
- Timelines rebuilt from memory without sources.
- Publishing before the people involved reviewed it.
