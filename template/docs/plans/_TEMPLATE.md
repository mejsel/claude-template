<!--
COPY THIS FILE to NNNN-<slug>.md to start a new plan. Delete these HTML comments as you fill it in;
they explain each field. The audience is a MACHINE: an orchestrator agent reads the metadata + Steps
table to drive the work, and hands one Step at a time (plus the Shared context) to a sub-agent. Write
every Step so a fresh agent with NO memory of this conversation can execute it. See README.md.
-->

# NNNN — <Plan title>

| | |
|---|---|
| **Status** | `draft` · `active` <!-- `draft` = an outline its re-ground writes out, which sets `active` (README); a retired plan is deleted --> |
| **Goal** | <!-- One sentence. The single outcome this plan delivers. --> |
| **Definition of done** | <!-- The observable, checkable condition that means the whole plan is finished. --> |
| **Grounded in** | <!-- Links to the doc §s this plan implements. The "why" lives there, not here. --> |
| **Needs** | <!-- The plan numbers that must retire first, or `none`. --> |
| **Touches** | <!-- The shared surfaces the steps' *Files* write, as README § Touches tokens, or `none`. The plan's README row ends with *Needs* and this field. A plan without it runs alone. --> |

<!-- Optional 2–4 sentence framing: what this plan is and, importantly, what it deliberately does NOT
cover (so scope doesn't creep and the orchestrator doesn't invent work). -->

---

## Shared context

<!--
This block is the ONLY thing (besides one Step) every sub-agent receives. It must let a fresh agent
work correctly with zero conversation history. Keep it tight but complete. The orchestrator copies
the fenced "delegation preamble" verbatim into each sub-agent prompt, then appends one Step.
-->

**Delegation preamble** — orchestrator: paste this, then paste one Step, when spawning a sub-agent.

```
You are a sub-agent implementing ONE step of an implementation plan. Do only the step given below.

Project: <one line>. Read CLAUDE.md first: it routes to the docs. Read the doc that owns the step's
area, and only that one.

CLAUDE.md governs: its hard rules, its invariants and its patterns that break silently are
non-negotiable. The ones a step of this plan is most likely to break:
- <FILL: three to five rules, each named by its bold lead in CLAUDE.md, with the clause that matters here.>

How you PROVE a step: run every row of CLAUDE.md § Gate that matches the files you changed, as that
section says to run it, and quote each result line in your report. A check that fails and then passes
with nothing changed is a flake: find its cause, never re-run until green. A Definition of done you
could not check is reported as unmet, naming what stopped the check.

What you CANNOT do (hand back, don't fake): only what CLAUDE.md § Hand back to the human lists. `human`
is a LAST RESORT, not a default checkpoint. How the product feels in use is never a step and never a
gate: prove what an agent can, then stop. Work that merely looks like a person's (driving a GUI tool,
a second account, a deploy) is yours: drive the tool, or prove the logic headlessly. For a genuine
human step, produce the text and code half, prove everything provable, and state exactly the one thing
the human must do.

Do NOT run git (no `git add` / `git commit`): the orchestrator commits your step after verifying it.
End your report with a proposed commit message (subject + short body).

Report back in the step's Report format and STOP. Do not start any other step.
```

**Conventions specific to this plan** <!-- names, namespaces, file locations, patterns to copy. -->
- <!-- e.g. New code of this kind goes in <path>; mirror <existing file>'s style. -->
- **Per-step commits:** the orchestrator commits each step after verifying its Definition of done, on
  the plan branch cut from `dev` at start and auto-merged back at retire (see README.md *Branch
  lifecycle* + *Commit protocol*). Sub-agents don't run git: they end their report with a proposed
  commit message; the orchestrator stages that step's reported files + this plan file and commits.

---

## Steps

<!-- The orchestrator's ledger. Keep this table in sync with the step bodies below. -->

| # | Step | Agent | Depends on | Status |
|---|------|-------|-----------|--------|
| 1 | <short title> | `sub-agent` / `human` | — | `todo` |
| 2 | <short title> | `sub-agent` | 1 | `todo` |
| … | … | … | … | … |
| N-1 | **Verify the plan was implemented** (mandatory) | `sub-agent` | all prior | `todo` |
| N | **Fold learnings into docs & retire this plan** (mandatory) | `sub-agent` | N-1 | `todo` |

<!-- Status values: `todo` → `in-progress` → `done`. Use `blocked` if waiting on a human step.

EVERY plan ends with the same two mandatory steps (stubs below: copy them verbatim, adjust the
file specifics). Do NOT skip them:
  - Penultimate: an independent verify pass that audits the prior steps actually landed and nothing
    important was missed: a fresh reviewer, not the agent that wrote the code.
  - Last: fold anything worth keeping into the permanent docs and the skills, then delete this plan
    file and its README index row, because a finished plan is disposable: the durable knowledge
    belongs in the docs, not in a stale plan.
-->

---

<!--
STEP TEMPLATE — repeat per step. Each must be SELF-CONTAINED: a fresh agent reads only this step +
the Shared context and can finish it. Don't reference "as discussed above" or prior steps' internals;
if a step needs a fact another step produced, state the fact (the orchestrator fills it in from the
Progress log before delegating).
-->

### Step N — <title>

- [ ] <!-- checkbox mirrors the Steps-table status; orchestrator ticks it when done -->

**Agent:** `sub-agent` <!-- or `human` with a one-line reason, e.g. "human — buying a licence" -->
**Depends on:** <!-- step numbers, or — -->

**Context.** <!-- Why this step exists and the minimum background to do it right. Cite the doc §.
Enough that the agent doesn't need to guess or re-derive intent. -->

**Files.** <!-- Exact paths to create/edit. Be specific: the agent shouldn't hunt. -->

**Task.** <!-- Concrete, ordered instructions. What to build, key types/signatures, patterns to copy
(name the source file to imitate). Precise enough to remove ambiguity, not so rigid it forbids sane
judgement. -->

**Definition of done.** <!-- The checkable bar. For code: which gate rows pass, what a command must
print. For human steps: the observable end state. This is what the orchestrator verifies before ticking. -->

**Report format.** <!-- Exactly what the sub-agent returns so the orchestrator can update state
without reading files. Keep it short. E.g.:
- Files created/changed (paths only): the orchestrator stages exactly these for the step commit.
- Proof: each gate row's result line, quoted.
- Handoffs: any name/path/decision the next step must know.
- Proposed commit message (subject + short body): the orchestrator commits the step, not you.
- Skill edits (if any): a gap in the guidance the step worked under, fixed in that skill or doc (README
  § Skills learn), one line each.
- Blocked? what and why. -->

---

<!-- ===== MANDATORY CLOSING STEPS — every plan ends with these two. Copy verbatim, tweak specifics. ===== -->

### Step N-1 — Verify the plan was implemented

- [ ]

**Agent:** `sub-agent` <!-- Use a FRESH `general-purpose` agent, not one that wrote the code, so the
audit is independent. Not `Explore`: it locates code, it does not review it. -->
**Depends on:** all prior steps

**Context.** Before retiring the plan, confirm every prior step actually landed and nothing important
was missed, half-done, or silently skipped. Catch drift between what a step promised and what shipped.

**Files.** Read-only: the sources each step touched, its tests, and the Progress log's handoffs.

**Task.** For each prior step: confirm its *Definition of done* is genuinely met: the files exist,
the tests it claimed exist and pass (re-run the gate), the code does what the
step described, and any cross-step handoff (a type name, id, schema) is consistent end to end. Flag
anything missing, weaker than specified, or inconsistent. Do NOT fix in this step; report gaps so the
orchestrator can re-open the offending step.

**Definition of done.** A pass/fail verdict per prior step, backed by re-run gate output, and an
explicit "nothing important missed" or a concrete gap list.

**Report format.**
- Per-step verdict table (step → pass/gap).
- Proof: each re-run gate row's result line.
- Gaps found (if any) → which step to re-open and why. If clean, say so plainly.

---

### Step N — Fold learnings into docs & retire this plan

- [ ]

**Agent:** `sub-agent`
**Depends on:** N-1 (verify) is clean

**Context.** A finished plan is disposable. Durable knowledge (new architecture, decisions made,
gotchas discovered, answers to open questions) belongs in the permanent docs, not in a stale plan
file that will rot. This step harvests that, then deletes the plan.

**Files.** The permanent docs (`CLAUDE.md` and the docs it routes to, or a new doc if a subsystem earned
one); the skills under `.claude/skills/`; this plan file; `docs/plans/README.md` (its index row).
**A doc `CLAUDE.md` marks as the human's is never edited here:** it holds intent, not what a plan built. If
the plan settled something that changes that intent, list it in the report for the human.

**Task.**
- Identify what this plan established that isn't yet written down anywhere durable (new systems and
  where they live, decisions that resolve or narrow an open question, non-obvious gotchas future work
  must know). Fold each into the doc that owns it, or create a new doc if a subsystem now warrants
  one, and add its route to `CLAUDE.md`. Keep the docs' voice. Edit the owning section in place, replace stale
  text rather than appending, and never restate code or data; `CLAUDE.md` takes only a new cross-cutting rule,
  invariant or tool trap every session must know (its *What lives here* paragraph).
- Fold what the run learned about *how to work* into the skill that guided it (README § Skills learn): a
  trap a step hit, a recipe that took several tries, a check that would have caught a re-delegated gap. Edit
  the skill's own rule in place; nothing is filed for later.
- Update `CLAUDE.md`'s State section if what it says is built moved.
- **Then delete this plan file** (filesystem delete; do NOT run git, the orchestrator stages the
  removal in the retire-step commit) and remove its row from `docs/plans/README.md`. Leave no dangling
  links.
- **After the orchestrator commits this step,** it merges the plan branch back into `dev`,
  deletes the branch, and pushes `dev` (README *Branch lifecycle*): a clean run
  auto-merges and pushes, no human. The sub-agent still runs no git; the merge and push are the
  orchestrator's, once this step verifies.

**Definition of done.** The permanent docs reflect what the plan built; this plan file is deleted and
unreferenced. Propose the commit message per CLAUDE.md. (The orchestrator then commits, merges the plan
branch into `dev`, deletes the branch, and pushes `dev`.)

**Report format.**
- Docs and skills changed (paths) + one line each on what was folded in.
- Confirmation the plan file + README row were removed.
- Proposed commit message.

---

## Progress log

<!--
Orchestrator appends one line per completed step: what shipped + any fact the next step inherits
(a new type name, a chosen default, a file path). This is how a decision made in one disposable
sub-agent context survives to the next without living in the orchestrator's head.
-->

- <!-- Step N (date): <what shipped>. Handoff: <fact next steps need>. -->
