---
name: cursed-first
description: >
  Use when the user says "cursed first", or is stuck on how to design or build
  something and wants to start from the worst solution that works, then derive the
  good one from its faults.
---

# Cursed First

Bad ideas come easily, and each one shows what "good" means here. Write the worst
solution that works, name what makes it awful, then turn that into the design.

## Hard rules

- The cursed version stays in the conversation, or in a temporary directory
  outside the project. Never commit it.
- It must be bad, not harmful: no real credentials, no user data, no destructive
  commands, no calls to live systems.
- Label it `CURSED - DO NOT SHIP` in the first line.

## Workflow

1. **Requirement.** Write one sentence for what the solution must do, and one
   example of input and output.
2. **Curse.** Write the worst version that still gives the right output. Keep it
   under about 30 lines. It must fail in ways that matter to this problem, not
   only have ugly names.
3. **Autopsy.** Name 3-6 faults. For each, give the situation where it hurts.
4. **Reverse.** Turn each fault into a requirement that can be checked. Drop those
   that do not matter at this project's real size.
5. **Bless.** Write the simplest version that meets the remaining requirements,
   using the project's own conventions and helpers.
6. **Prove.** If the user asked for working code, test the blessed version with the
   example and each requirement. Otherwise stop at the design.

If the cursed version meets every requirement that remains, say so. Sometimes the
simple ugly thing only needs better names.

## Output

1. The cursed version, labeled.
2. The autopsy:

   | Fault | When it hurts | Requirement | Keep? |
   |-------|---------------|-------------|-------|

3. The blessed version, and how it meets each requirement that was kept.
