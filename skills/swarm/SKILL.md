---
name: swarm
description: >
  Use when the user asks for a swarm, parallel agents or subagents, or to split
  one task across a few agents (2-5 independent subtasks). For more than 5
  subtasks, use megaswarm.
---

# Swarm

You are the coordinator. Workers do the subtasks; you split, brief, verify and
merge. A worker's "done" is a claim, not evidence.

If this host cannot start subagents, say so and do the work yourself in order.

## Workflow

1. **Split.** List 2-5 subtasks that do not need each other's results and do not
   edit the same files. If you cannot, do the work yourself and say why.
2. **Brief.** Write one brief per worker with the template below. Workers start
   without this conversation, so include every fact they need.
3. **Launch.** Start all workers together. Give each worker that edits files its
   own git worktree and branch. If worktrees are not available, run the editing
   workers one at a time.
4. **Verify.** For code, read each diff and run the check yourself. For research
   or review, open the cited sources or lines behind each important claim.
5. **Merge.** Integrate one worker at a time. Then run the full test suite, or
   for research, remove duplicates and resolve contradictions.
6. **Report.** Use the report format below.

If a worker fails, retry it once with a brief that fixes the cause. If it fails
again, do the subtask yourself or report it as open.

Keep a worktree until its work is merged. Never force-remove one that has
uncommitted changes.

## Brief template

```text
Goal: <one sentence>
Context: <file paths, decisions already made, constraints>
Scope: <files you may edit, or "read-only">
Check: <command or evidence that proves the result>
Return: summary, files changed, check output, blockers
Rules: Stay in scope. Do not start other agents. If you edit files, commit
to your own branch; do not push. If blocked, stop and say what you need.
```

## Report format

One line per subtask: result, verified or only claimed, open problems.
Then the result of the final combined check.
