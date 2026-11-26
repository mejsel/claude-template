# claude-template

A starting set of Claude Code instructions for a new repository: a `CLAUDE.md` skeleton, a plan system that lets
one session drive a large body of work through sub-agents, and two passes that hunt quality problems and bugs.
Nothing in it assumes a stack or a domain. Each place that needs a project's facts is marked `FILL:`.

## Start a new repository

```bash
cp -R template/. <new-repo>/
```

Then, in the new repository, tell Claude: **"Follow SETUP.md."** It reads the repository, asks what it cannot
find out, fills every `FILL:` slot, removes the modules you do not want and deletes `SETUP.md`.

## What is in `template/`

| Path | What it is |
|---|---|
| `CLAUDE.md` | The skeleton every session loads: doc routes, state and layout, one-path rules, invariants, the hard rules, the patterns that break silently, what only a human can do, the gate and the branches. The rules that hold for any project are already written. |
| `SETUP.md` | The instructions Claude follows once to fit the files to the repository. |
| `docs/plans/` | The plan system: the protocol (`README.md`), the plan format (`_TEMPLATE.md`) and the queue of blockers only a person can clear (`review.md`). |
| `.claude/skills/implementation-plans/` | The skill that authors, audits, re-grounds and runs a plan. |
| `.claude/commands/next.md` | `/next`: run the next open plan. |
| `.claude/commands/run-plans.md` | `/run-plans`: run a queue of plans with no human present, back to back. |
| `.claude/commands/improve.md`, `improve-series.md` | `/improve`: a quality pass that hunts breaks of the project's own written rules. The series runs several, each in a fresh sub-agent. |
| `.claude/commands/hunt.md`, `hunt-series.md` | `/hunt`: a bug hunt biased to the classes that do the most damage in the product's domain. Every finding is a reproduction, and every fix closes its whole class and ships a regression test. |
| `.claude/agents/sweep.md` | The agent both passes hand decided, mechanical edits to. |
| `.gitattributes` | Gives the review queue a union merge, so entries from two branches both survive. |

## How the pieces fit

- **`CLAUDE.md` is the one place a fact is stated.** The gate (the commands that prove a change) is defined in
  `CLAUDE.md` § Gate and every plan, pass and agent links to it. The same holds for the code layout, the
  human-only list and the branches.
- **A plan is a step queue.** An orchestrator hands one self-contained step at a time to a fresh sub-agent, reads
  a short report, verifies it against the gate, commits and moves on. Every plan ends by verifying itself, folding
  what it learned into the docs and deleting its own file.
- **The passes read the rules, not a list.** `/improve` and `/hunt` take their classes from `CLAUDE.md` and the
  docs at the start of each pass, so a rule added there is hunted from the next pass on.
- **Nothing is filed for later.** A run makes every call itself; when it falls short because its guidance had a
  gap, it fixes the guidance.

## Best-practice docs for the stack

The template ships no stack knowledge. Add it as the first thing after setup, once the stack is decided:

1. **Decide the stack and pin its versions.** A rule is written against a version, so settle the versions first.
2. **Have Claude write one doc per area from current documentation**, through the Context7 MCP server
   (`resolve-library-id`, then `query-docs` with a focused question), never from model memory. One doc per area a
   pass surveys (the server framework, the client framework, the language, testing), in `docs/best-practices/`,
   with a `README.md` that says which doc covers which area.
3. **Route to them from `CLAUDE.md`** under *Docs*. `/improve` and `/hunt` then hand each survey agent the doc
   for its area and take its rules as classes to hunt.

A prompt that works:

> Our stack is \<framework A x.y\>, \<framework B x.y\>, \<language x.y\>. Using Context7, write
> `docs/best-practices/<area>.md` for each area, plus a `README.md` index. Every rule is the principle, its why in
> one clause, and what a violation looks like as an API shape. Cite the source page for each rule. End each doc
> with a footer naming the Context7 library ID, the version verified against and today's date. Then add the
> routes to `CLAUDE.md`.

What keeps these docs useful:

- **Every sentence holds for any project on that version of the stack.** The test for a sentence is "would this
  still be true in a different product on the same stack?". No file name of ours, no class of ours, no count, no
  description of what our code does today: those go stale at the next refactor, while a stack rule goes stale only
  when the stack changes.
- **A violation is described as a shape an agent can grep for** (a query built by string concatenation, a
  handler that does not check the caller), so a pass can find it.
- **Project rules stay in `CLAUDE.md` and win where they overlap.** A best-practice doc links to a project rule in
  one clause and never restates it.
- **The footer makes a refresh cheap.** When a version moves, read its release notes from the footer's version on,
  re-run the Context7 query with the footer's library ID, correct what changed and restamp the footer. Guidance
  left unread at a version bump drifts behind the installed version with no error.
- **The installed version wins.** Where Context7 and the installed source disagree, the doc follows the installed
  source and says so.
- **A doc with no documentation source** (testing conventions that are the project's own) is verified against the
  pinned tools instead, and says so in its footer.
