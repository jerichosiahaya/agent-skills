---
name: hallucinate-it
description: >
  Use when the user says "hallucinate it", asks to dream up the ideal API,
  library or design before checking what exists, or wants bold ideas that are
  then tested against reality.
---

# Hallucinate It

Invent freely, then make every invention face the evidence. The dream shows
what the user really wants; the reality check shows how to get it.

## Hard rules

- Everything invented carries the label `[IMAGINED]` until it is checked.
- Nothing `[IMAGINED]` or `FAKE` goes into project files, commits, or commands
  that you run.
- Your memory is not evidence. Evidence is source code, installed package
  contents, official documentation, or the output of a command.

## Workflow

1. **Dream.** In the conversation, write the shortest, clearest solution you can
   imagine. Use perfect functions, flags and libraries, real or not. Label each
   one you have not checked `[IMAGINED]`.
2. **List.** Extract every labeled item: packages, functions, options, endpoints,
   behaviors.
3. **Check.** Look up each item and give it one verdict:
   - `REAL`: exists and does this. Cite the evidence.
   - `CLOSE`: something similar exists. Name it and the difference.
   - `FAKE`: you looked in the right place and it is not there. Say where.
   - `UNKNOWN`: you could not check it. Treat it as `FAKE` when you build.
4. **Land.** Rewrite the solution with `REAL` and `CLOSE` items only. For each
   `FAKE` item, choose one: drop it, or build it if it is small and the solution
   is clearly better with it.
5. **Prove.** If the user asked for working code, write the landed version and
   run it or its tests. Otherwise stop at the landed design.

Never install a package only because its imagined name exists in a registry.
Check that it is the project you mean: its source, maintainers and purpose.

## Output

1. The dream, with labels.
2. The reality table:

   | Imagined | Verdict | Evidence | Landed as |
   |----------|---------|----------|-----------|
   | `[IMAGINED]` `db.undoLastDeploy()` | CLOSE | `migrate --help` lists `down` | `migrate down 1` |

3. The landed solution, and what was lost from the dream.
