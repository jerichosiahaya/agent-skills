<div align="center">

<img src="assets/banner.svg" alt="Agent Skills: silly names, serious work. Six skills: vibetrap, swarm, megaswarm, hallucinate-it, time-traveler and delete-it." width="100%">

# Agent Skills

![Skills: 6](https://img.shields.io/badge/skills-6-d2a8ff?style=flat-square)
![Dependencies: none](https://img.shields.io/badge/dependencies-none-7ee787?style=flat-square)
![Format: SKILL.md](https://img.shields.io/badge/format-SKILL.md-79c0ff?style=flat-square)

**[Skills](#skills-at-a-glance) · [Quick start](#quick-start) · [How it works](#how-skills-work) · [Install prompt](#let-your-agent-install-a-skill) · [Add a skill](#adding-a-skill)**

</div>

A public collection of reusable [Agent Skills](https://agentskills.io/) for coding agents.

Some have silly names. All of them do real work: they favor clear instructions, evidence over confidence, and asking before anything destructive.

## Skills at a glance

| | Skill | What it does | Use it when | Changes files? |
|:-:|-------|--------------|-------------|----------------|
| 🪤 | [`vibetrap`](#vibetrap) | Slow, conservative code review | You must decide if a change is safe to approve | Only if you ask for fixes afterward |
| 🐝 | [`swarm`](#swarm) | Splits one task across 2-5 agents | A task has a few independent parts | If the task does |
| 🌪️ | [`megaswarm`](#megaswarm) | Runs a large queue of tasks in waves | You have more than 5 independent tasks | If the tasks do, plus state in `.swarm/` |
| 🍄 | [`hallucinate-it`](#hallucinate-it) | Invents the ideal solution, then fact-checks it | You want bold ideas that survive reality | Only if you ask for working code |
| ⏳ | [`time-traveler`](#time-traveler) | Writes the incident report before the incident | You are about to ship a plan, design or feature | Only if you ask for fixes |
| 🪓 | [`delete-it`](#delete-it) | Puts code on trial and removes what has no defense | A codebase has grown too large | Only what you approve |

## Quick start

Clone the repository:

```bash
git clone https://github.com/jerichosiahaya/agent-skills.git
cd agent-skills
```

Copy a skill to the directory that your agent reads:

| Agent | For all projects | For one project |
|-------|------------------|-----------------|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Pi, Codex | `~/.agents/skills/` | `.agents/skills/` |

For example, to install `delete-it` for Claude Code:

```bash
mkdir -p ~/.claude/skills
cp -R skills/delete-it ~/.claude/skills/
```

For other agents, check their documentation for the skills directory. Each skill is self-contained, so install only the ones you want. To update one, pull this repository and copy it again.

Then start a new session and call the skill:

| Agent | Command |
|-------|---------|
| Claude Code | `/delete-it src/legacy` |
| Pi | `/skill:delete-it src/legacy` |
| Any agent | "Use the delete-it skill on src/legacy" |

## How skills work

A skill is a folder with a `SKILL.md` file: a short header, then instructions in Markdown.

```mermaid
flowchart LR
    A["Session starts"] --> B["Agent sees names<br/>and descriptions"]
    B --> C{"Request matches,<br/>or you call it?"}
    C -- Yes --> D["Agent reads<br/>SKILL.md"]
    D --> E["Agent follows it<br/>with its own tools"]
    C -- No --> F["Skill stays<br/>unloaded"]
```

1. At the start of a session, the agent sees only the `name` and `description` of each skill.
2. When your request matches a description, or you call the skill by name, the agent reads the full `SKILL.md`.
3. The agent follows those instructions with the tools it already has.

The skills here contain instructions only: no scripts, no dependencies and no background process.

> [!IMPORTANT]
> Skills guide an agent, but they do not enforce anything. Keep your normal permissions and review.

## The skills

### vibetrap

> 🪤 **A review that refuses to rubber-stamp.** The agent must understand the change before it judges it.

- **Use it for:** pull requests, AI-assisted changes, and risky code you have to approve.
- **How it works:** it studies the stack, rebuilds the architecture and business logic, reads the change with its callers, runs the relevant checks, then looks for concrete ways it can fail.
- **You get:** a report with findings, unknowns and one verdict. `CANNOT APPROVE — INSUFFICIENT CONTEXT` is a valid answer.
- **Try:** `/vibetrap review the current branch against master`

[Read the skill →](skills/vibetrap/SKILL.md) · [Back to top ↑](#agent-skills)

---

### swarm

> 🐝 **One coordinator, a few workers.**

- **Use it for:** 2-5 subtasks that do not depend on each other or edit the same files.
- **How it works:** the main agent splits the task, writes a full brief for each worker, starts them together, checks each result itself, then merges one at a time.
- **You get:** the combined result, and one line per subtask that says if it was verified or only claimed.
- **Needs:** an agent that can start subagents. Without them, it does the subtasks in order.
- **Try:** `/swarm review auth, billing and search for bugs`

[Read the skill →](skills/swarm/SKILL.md) · [Back to top ↑](#agent-skills)

---

### megaswarm

> 🌪️ **A swarm with a queue, for jobs too large to launch at once.**

- **Use it for:** the same migration across many files, an audit of many modules, or research on many items.
- **How it works:** it writes every task to `.swarm/tasks.md`, asks for your OK, tries 2 tasks first, then runs waves of at most 5 workers. Each wave must pass its checks before the next one starts.
- **You get:** totals, failures with their causes, and a full report per task in `.swarm/results/`. An interrupted job can resume.
- **Try:** `/megaswarm migrate every file in src/routes to the new router`

> [!WARNING]
> Watch the cost. Every worker uses its own tokens.

[Read the skill →](skills/megaswarm/SKILL.md) · [Back to top ↑](#agent-skills)

---

### hallucinate-it

> 🍄 **Hallucination on purpose, followed by a fact-check.**

- **Use it for:** API design, feature ideas, and problems where "what exists" limits your thinking too early.
- **How it works:** the agent writes the perfect solution with functions and libraries that may not exist, labels each one `[IMAGINED]`, then looks each one up and marks it `REAL`, `CLOSE`, `FAKE` or `UNKNOWN`.
- **You get:** the dream, a table of what is true with evidence, and a version that uses only real parts. Nothing imagined goes into your project files.
- **Try:** `/hallucinate-it the perfect API for undoing a bad deploy`

[Read the skill →](skills/hallucinate-it/SKILL.md) · [Back to top ↑](#agent-skills)

---

### time-traveler

> ⏳ **A pre-mortem: the change has already failed, six months from now. Why?**

- **Use it for:** launches, migrations, designs and plans that are expensive to undo.
- **How it works:** the agent lists ways the change could fail, drops each one it cannot tie to something in today's code or plan, ranks the rest, then writes the incident report for the worst one.
- **You get:** the report, marked as fiction, plus a small prevention and an early warning signal for the top three failures.
- **Try:** `/time-traveler our plan to move sessions to Redis`

[Read the skill →](skills/time-traveler/SKILL.md) · [Back to top ↑](#agent-skills)

---

### delete-it

> 🪓 **Every candidate is guilty until the evidence saves it.**

- **Use it for:** dead code, unused dependencies, old flags, and features nobody remembers.
- **How it works:** the agent accuses each candidate, then searches for a defense: references, dynamic use, outside use and git history.
- **You get:** a verdict for each one: `DELETE`, `KEEP` or `ASK`. It removes only what you approve, one item at a time, with tests after each.
- **Never touches:** databases, stored data, cloud resources, applied migrations or untracked files.
- **Try:** `/delete-it src/legacy`

[Read the skill →](skills/delete-it/SKILL.md) · [Back to top ↑](#agent-skills)

## Let your agent install a skill

Replace `<skill-name>`, then paste this prompt into your coding agent:

```text
Install the `<skill-name>` Agent Skill from https://github.com/jerichosiahaya/agent-skills.

1. Find out which skills directory your runtime uses. Use the project-level directory if I want the skill for this repository only; otherwise use the user-level one.
2. Read `skills/<skill-name>/SKILL.md` completely before installing it, and tell me what it does.
3. Copy only `skills/<skill-name>/` to `<skills-directory>/<skill-name>/`. If it is already installed, show me the difference and ask before overwriting it.
4. Do not change application source code, project configuration or unrelated files.
5. Tell me the installed path, the commit you used, and how to call the skill.

If this runtime does not support Agent Skills, say so and give me the manual steps instead.
```

## Repository layout

```text
agent-skills/
├── README.md
├── assets/               # README images
└── skills/
    └── <skill-name>/
        ├── SKILL.md      # required
        ├── references/   # optional
        ├── scripts/      # optional
        └── assets/       # optional
```

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md`. Use lowercase letters, digits and hyphens for the name.
2. Add a `name` that matches the directory, and a `description` that says when to use the skill.
3. Write the steps, the hard limits and the expected output.
4. Try the same task with and without the skill, and fix what goes wrong.
5. Add it to the table and the list above.

## Status

> [!NOTE]
> This repository is being built incrementally, and the skills will change as they are used on real work. `swarm`, `megaswarm`, `hallucinate-it`, `time-traveler` and `delete-it` are new and have not been tested on real projects yet.

## License

No license has been selected yet.
