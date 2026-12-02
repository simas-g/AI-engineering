# AI Engineering Skills

A collection of slash commands for coding agents such as Claude Code and Cursor: debugging, TDD, planning, issue triage and more.

**Credit:** based on [mattpocock/skills](https://github.com/mattpocock/skills) by Matt Pocock (MIT, see [LICENSE](./LICENSE)). I reorganised and adapted them as single-file commands for my own setup.

## Install

### Claude Code

Copy the skills to your global commands folder:

```bash
cp commands/*.md ~/.claude/commands/
```

Or symlink for automatic sync when you pull updates:

```bash
ln -s $(pwd)/commands ~/.claude/commands
```

Skills become slash commands: `/grill-me`, `/implement`, `/tdd`, etc.

### Cursor

Copy the skills to your project's commands folder:

```bash
cp commands/*.md .cursor/commands/
```

Or symlink for automatic sync:

```bash
ln -s $(pwd)/commands .cursor/commands
```

Skills become slash commands in Cursor chat: `/grill-me`, `/implement`, `/tdd`, etc.

## Skills

- **[/diagnose](./commands/diagnose.md)** — Disciplined diagnosis loop for hard bugs and performance regressions: reproduce → hypothesise → instrument → fix → regression-test.
- **[/grill-me](./commands/grill-me.md)** — Interview the user relentlessly about a plan or design until reaching shared understanding, resolving each branch of the decision tree.
- **[/grill-with-docs](./commands/grill-with-docs.md)** — Grilling session that challenges your plan against the existing domain model and updates `CONTEXT.md` and ADRs inline as decisions crystallise.
- **[/implement](./commands/implement.md)** — Implement a GitHub issue end-to-end with minimal back-and-forth. One confirmation checkpoint, then autonomous implementation and tests.
- **[/improve-codebase-architecture](./commands/improve-codebase-architecture.md)** — Find deepening opportunities in a codebase, informed by the domain language in `CONTEXT.md` and the decisions in `docs/adr/`.
- **[/setup-matt-pocock-skills](./commands/setup-matt-pocock-skills.md)** — Per-repo setup: configure the issue tracker, triage label vocabulary, and domain doc layout for the other skills.
- **[/tdd](./commands/tdd.md)** — Test-driven development with a red-green-refactor loop. Builds features or fixes bugs one vertical slice at a time.
- **[/to-issues](./commands/to-issues.md)** — Break any plan, spec, or PRD into independently-grabbable issues using tracer-bullet vertical slices.
- **[/to-prd](./commands/to-prd.md)** — Turn the current conversation context into a PRD and publish it to the project issue tracker.
- **[/triage](./commands/triage.md)** — Triage issues through a state machine of triage roles (needs-triage → ready-for-agent etc.).
