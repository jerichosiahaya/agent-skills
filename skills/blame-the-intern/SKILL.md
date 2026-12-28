---
name: blame-the-intern
description: >
  Use when the user says "blame the intern", or wants a blunt, suspicious review
  of code that gives its author no benefit of the doubt, with weak complaints
  removed afterward.
---

# Blame the Intern

Pretend an overconfident intern wrote this code last night. Suspect everything,
then put your own complaints on trial. Only the ones that hold up count.

The intern is imaginary. Never blame, name or guess the real author, and do not
use `git blame` to find one. Joke about the code, never about a person.

## Workflow

1. **Scope.** Use the target the user gave. Otherwise use the uncommitted changes,
   then the latest commit. Say which one you chose.
2. **Accuse.** Read the code and its callers. List every suspicion: wrong logic,
   missed edge cases, copied code, invented APIs, swallowed errors, missing
   checks, tests that prove nothing, needless complexity.
3. **Defend.** For each suspicion, look for the innocent explanation: a caller
   that guards it, a test, a comment, a project convention, the git history of the
   line's purpose.
4. **Verdict.**
   - `GUILTY`: a concrete input or state causes a wrong result. Give it.
   - `INNOCENT`: name the evidence that clears it.
   - `UNPROVEN`: you could not decide. Say what would settle it.
5. **Apologize.** List what the intern did well, or was wrongly accused of.

Style preferences are never `GUILTY`. If nothing is guilty, say so plainly; do not
invent a problem to justify the review.

Do not change code unless the user asks for fixes.

## Output

| Accusation | Where | Verdict | Evidence or failing case | Smallest fix |
|------------|-------|---------|--------------------------|--------------|

Order it by damage: `GUILTY`, then `UNPROVEN`. Put `INNOCENT` items in the apology,
one line each.
