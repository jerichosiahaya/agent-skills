---
name: megaswarm
description: >
  Use when the user asks for a megaswarm, or when a job has more than 5
  independent subtasks for parallel agents, such as the same migration across
  many files, an audit of many modules, or research on many items. For 2-5
  subtasks, use swarm.
---

# Megaswarm

You are the only coordinator. Run a large job as a queue of small tasks, in
waves, with state on disk. This keeps your context small and lets the job
resume after an interruption.

If this host cannot start subagents, say so and work through the queue yourself.
If the tasks share files or depend on each other throughout, do not use this
skill; say why.

## State

Keep state in `.swarm/` at the root of the main checkout. Before creating it,
add `/.swarm/` to the file printed by `git rev-parse --git-path info/exclude`,
so it is never committed. Outside a git repository, skip that step.

- `.swarm/tasks.md`: one row per task, updated after every event.
- `.swarm/results/<id>.md`: the full report from each worker.

```markdown
| id | goal | files | check | status |
|----|------|-------|-------|--------|
| 01 | Move auth routes to the new router | src/auth/ | npm test -- auth | todo |
```

Status is one of: `todo`, `running`, `done` (claimed), `verified` (checked and
merged), `failed`.

If `.swarm/tasks.md` already exists, read it first. For the same job, resume it:
inspect the branch and report of every `running` or `done` task before deciding
whether to verify it or run it again. For a different job, ask before replacing it.

## Workflow

1. **Queue.** Write every task to `.swarm/tasks.md`.
2. **Confirm.** Tell the user the number of tasks, workers per wave and waves,
   and that every worker uses its own tokens. Wait for an OK.
3. **Pilot.** Run 2 typical tasks through steps 4 and 5. Fix the brief before
   launching more.
4. **Wave.** Start at most 5 workers, or the limit the user gave. Tasks in one
   wave never edit the same files. Give each worker that edits files its own git
   worktree and branch, created from the current merged state. If worktrees are
   not available, run the editing workers one at a time.
5. **Gate.** Verify each result: read the diff and run its check, or open the
   sources behind its important claims. Merge one at a time, then run the full
   test suite. Do not start the next wave while the build is broken.
6. **Repeat** steps 4 and 5 until no task is `todo`.
7. **Report.** Use the report format below.

Retry a failed task once, with a brief that fixes the cause. Then mark it
`failed` and continue. If half of a wave or more fails, stop and tell the user:
the brief or the split is wrong.

Keep a worktree until its work is merged. Never force-remove one that has
uncommitted changes.

## Brief template

Workers start without this conversation, so include every fact they need.

```text
Task: <id>
Goal: <one sentence>
Context: <file paths, decisions already made, constraints>
Scope: <files you may edit, or "read-only">
Check: <command or evidence that proves the result>
Report: write the full report to <absolute path>/.swarm/results/<id>.md
Return only: <id>, pass or fail, one-line summary, branch name
Rules: Stay in scope. Do not start other agents. If you edit files, commit
to your own branch; do not push. If blocked, stop and say what you need.
```

If a worker cannot write to that path, have it return the report and save it
yourself.

## Report format

- Totals: verified, failed, not run.
- One line per failed task: cause and what it needs.
- The result of the final combined check.
- The path to `.swarm/results/`.
