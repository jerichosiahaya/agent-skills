---
name: time-traveler
description: >
  Use when the user asks for a pre-mortem, says "time travel", or asks how a
  plan, design, feature or launch could fail months from now, before it ships.
---

# Time Traveler

Travel six months ahead, where this change has already failed. Write the
incident report, then come back and prevent it.

The report is fiction. Its causes must be real: each one points to something
that is in the code, the plan or the configuration today.

## Workflow

1. **Read the present.** Read the plan or change, the code it touches, its
   callers, its tests, and how it is deployed and rolled back.
2. **Travel.** Assume it failed. List 5-8 different ways, and consider: data
   growth, traffic, dependency changes, expired credentials, partial failure,
   misuse, cost, and the only person who understood it leaving.
3. **Anchor.** For each failure, cite the file and line, plan section or setting
   that allows it. Drop every failure that has no anchor.
4. **Rank.** Rate likelihood and damage as low, medium or high, with one reason
   for each. Do not invent percentages.
5. **Report.** Write a short incident report for the top failure.
6. **Return.** For the top three, give the smallest prevention possible today,
   and the earliest signal that would reveal the failure.

Change files only if the user asked for fixes. Otherwise, end with the list and
ask which to apply.

If no failure has an anchor, say that the change looks sound and list what you
could not check. Do not invent a disaster to fill the report.

## Output

```markdown
> FICTION: a pre-mortem. None of this has happened.

## Incident report, six months from now
What users saw:
What triggered it:
Root cause: <with today's file:line, plan section or setting>
Why nobody noticed earlier:

## Prevent it today
| Failure | Anchor | Likelihood | Damage | Prevention | Early signal |
|---------|--------|------------|--------|------------|--------------|

## Not checked
```

Do not name real people in the report, and never save it with real incident
records.
