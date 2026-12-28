---
name: delete-it
description: >
  Use when the user says "delete it", or asks what code, files, dependencies,
  flags or features can be removed, or wants dead or unused code found in a
  repository.
---

# Delete It

Put the code on trial. Argue for deleting each candidate, then look hard for the
evidence that saves it. What has no defense goes on the removal list.

The trial is read-only. Delete only what the user approves after seeing the
verdicts.

## Workflow

1. **Scope.** Use the path or feature the user gave. For a whole repository,
   start with the 10 strongest candidates.
2. **Accuse.** Find candidates: unreferenced files and exports, unused
   dependencies, flags that never change, duplicate helpers, wrappers with one
   caller, commented-out code.
3. **Defend.** For each candidate, search for:
   - static references, including tests, scripts, CI and configuration;
   - dynamic use: names built from strings, reflection, dependency injection,
     file-based routing, plugin loading;
   - outside use: public API, published package exports, scheduled jobs,
     webhooks, other repositories;
   - the reason it exists: `git log --follow` and `git blame`;
   - rare but vital use: recovery, rollback, migration, legal or audit needs.
4. **Verdict.**
   - `DELETE`: every search came back empty. List the searches.
   - `KEEP`: name the evidence that saved it.
   - `ASK`: use outside this repository is possible and you cannot check it.
5. **Ask.** Show the verdicts and wait for the user to choose.
6. **Remove.** Run the tests first, so existing failures are known. Work on a
   branch. Remove one approved item at a time with its tests, imports, docs and
   configuration, and run the build and tests after each. Undo any removal that
   breaks something, and change its verdict to `KEEP`.

No references found is not proof of no use. If outside use is possible, the
verdict is `ASK`, never `DELETE`.

This skill removes tracked code only. Never delete databases, stored data, cloud
resources, applied migrations, or files that git does not track.

## Output

| Candidate | Verdict | Evidence | Lines saved |
|-----------|---------|----------|-------------|

After removal: what was deleted, the test result, and how to restore it.
