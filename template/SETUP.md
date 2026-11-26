# Setup

Instructions for the agent that fits these files to the repository they were copied into. Follow them once, then
delete this file.

Every place that needs this project's facts is marked `FILL:` and says what it wants. The work is done when
`grep -rn 'FILL:' CLAUDE.md docs/plans .claude` prints nothing and this file is gone.

## 1. Learn the project

Read what the repository already holds (its README, manifests, lockfiles, CI config, source roots) and take every
fact you can from it. Ask the human only for what the repository cannot answer, in one round of questions:

- the product in two lines, and the stack with its versions, when no manifest states them;
- which doc, if any, holds their intent for the product, and so is theirs to edit;
- whether the product is released (the *Before release* rule in `CLAUDE.md` and the backwards-compatibility line
  in `improve.md` stay only while it is not);
- what, beyond the defaults, only a person can do with this project's tools;
- the product's domain, for the `/hunt` catalogue;
- which modules they want (§ 4).

## 2. Fill the slots, in this order

Later files link to earlier ones, so a fact is written once.

1. **`CLAUDE.md`.** The opening lines and doc routes, then *State* (with *Layout*: every later scope is read from
   it), *Gate* (the exact commands: every plan, pass and agent proves its work by this table), *Hand back to the
   human*, *Tool gotchas*. Run each gate command once before writing it down, and write the result line it
   really prints.
2. **`docs/plans/README.md`.** The *Touches* rows: the surfaces a tool writes whole in this project.
3. **`docs/plans/_TEMPLATE.md`.** The rules in the delegation preamble.
4. **`.claude/skills/implementation-plans/SKILL.md`.** The stack's checks in the Plan audit prompt.
5. **`.claude/commands/improve.md`.** The project rows of the hint table.
6. **`.claude/commands/hunt.md`.** The catalogue, its *Out of reach* list and the entry-point listing. This is
   research, not a form: read real incidents in the product's domain and write each row from one.
7. **`.claude/agents/sweep.md`.** The stack's lines, the narrow build and what never to run.

Rules for a slot:

- **Replace the whole comment** with the content, in the voice of the text around it. State what is.
- **Never guess.** A command is written down after it ran; a path after it was listed; a rule with its reason.
- **A list the project has nothing for yet** keeps its lead sentence and reads `- None yet.`; it fills when the
  project earns its first entry. A table slot with nothing yet keeps its header row.
- **A gate that does not exist yet** is said so in the *Gate* table (`| any | none yet | — |`), and the first plan
  written for the project builds one as its first step: nothing a plan or pass lands is proven without it.
- **Drop a default that does not fit** (a *Touches* row, a hint row, a pattern) rather than bending it.

## 3. Branches

The files name the integration branch `dev` and the released branch `main` (`CLAUDE.md` § Branches). If
this repository uses other names, replace them in every file here, then check each `git` command that carries one.
Create the integration branch if it does not exist.

## 4. Modules

Remove what the human does not want, with every sentence that links to it:

| Module | Files | Depends on |
|---|---|---|
| Plans (the core) | `docs/plans/`, the `implementation-plans` skill, `/next`, `.gitattributes` | `CLAUDE.md` |
| Passes | `/improve`, `/improve-series`, `/hunt`, `/hunt-series`, the `sweep` agent | `CLAUDE.md` |
| Unattended queue | `/run-plans` | Plans; its `improve=N` option needs Passes |

## 5. Finish

1. `grep -rn 'FILL:' CLAUDE.md docs/plans .claude` prints nothing.
2. Every relative link in the files resolves, and every `§` names a heading that exists.
3. Delete this file.
4. Report what was filled, what reads `None yet`, and each default dropped, then propose a commit message.
