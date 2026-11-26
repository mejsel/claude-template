# Implementation plans

Step-by-step build plans, written so a **main orchestrator agent** can execute a large body of
work in one session **without its own context window filling up**: it delegates each step to a
fresh **sub-agent** that only ever sees one step at a time.

- What the product is for and how the built system works live in the docs [`CLAUDE.md`](../../CLAUDE.md)
  routes to.
- **A plan is neither.** It is a queue of small, self-contained, verifiable build steps that turn
  those docs into shipped code, structured for machine execution.

## The idea

A plan is written so the orchestrator never has to *read the code* to drive the work. Each step
carries everything a sub-agent needs. The orchestrator's whole job is: pick the next unblocked
step, hand it to a sub-agent, read the one-paragraph report that comes back, tick the box, repeat.
The heavy reading and writing happens in disposable sub-agent contexts; the orchestrator's context
stays a thin ledger of progress. That is what lets one session finish a plan that would otherwise
overflow.

## Files here

| File | What it is |
|------|------------|
| [`_TEMPLATE.md`](_TEMPLATE.md) | Copy this to start a new plan. It documents every field. |
| `NNNN-<slug>.md` | A numbered plan; the number orders the runs (below). |
| [`review.md`](review.md) | The review queue: the blockers that paused a plan, each something only the human can do. |

A retired plan's file is deleted and its durable knowledge folds into `CLAUDE.md` and `docs/`, so this
index holds only the plans still open.

**Open plans:**

| Plan | Outcome |
|------|---------|

A row reads ``| [NNNN — <title>](NNNN-<slug>.md) | <the outcome, in a sentence>. *Needs* <plan numbers, or none>.
*Touches* <tokens, or `none`>. |``.

`/next` runs the lowest-numbered open plan whose *Needs* are all retired, and `/run-plans` runs a queue of them with
no human present, back to back; the next plan is written when its trigger fires (below).

Deferred work is not queued here: the doc that owns its area records it, with the call made and the trigger it
waits on (a measurement, an upstream release, a decision of the human's), rather than a copy here that drifts from
it. A plan is written when its trigger fires.

Number new plans in the order they're written, each past every number a plan has had, so a number names one plan in
the history's `(plan NNNN step M)` subjects. Keep one plan focused on one outcome: it is verified, merged and reverted
as one unit, and its retire step deletes it.

A plan whose steps depend on what an earlier plan will find is written as a **`draft`**: its *Goal*, *Definition
of done*, *Grounded in*, *Needs*, *Touches* and the *Steps* table with a few lines per step body saying what the step
must settle. Its re-ground (Orchestrator protocol step 1) writes it out in full once the plans it *Needs* have retired.

## Touches

A plan's *Touches* names the shared surfaces its steps write: the files a second writer collides on in a way no merge
resolves, because a tool writes them whole, and the files a plan run reads while it runs. Two plans' fields compare
by exact token, so each surface is spelled one way:

| Token | The surface |
|---|---|
| `generated:<generator>` | What one generator or build step writes whole, named by the generator. A plan names every generator of a chain it re-runs. |
| `schema` | The data model and the public interface other code is generated from or migrates against, with what is generated from them. |
| `dependencies` | The dependency manifests, lockfiles and toolchain pins. |
| `protocol` | What a run reads to run plans: this file beyond the plan rows, `_TEMPLATE.md`, `.claude/commands/` and the `implementation-plans` skill. |
<!-- FILL: one row per surface of this project that a tool writes whole (a binary or serialized asset, a snapshot
set, a generated client), each with the exact token to spell it by. Drop a default row the project has no such
surface for. -->

No token names the plan's own file, its README row, the docs and skills its retire folds into, or any other source
file or doc a step edits by hand: a merge resolves those. A plan that writes no shared surface says `none`.

**Two plans may run at the same time, each in a checkout of its own, only when neither *Needs* the other, directly or
through another plan, and their *Touches* share no token. A plan with no *Touches* runs alone**, since what it writes
is unknown. `/run-plans` runs its queue back to back in one checkout, where *Needs* alone orders it.

The field is a header row of the plan, and the end of its README row repeats it after *Needs*, so a run reads it
without opening a plan body.

---

## Orchestrator protocol

**You are the orchestrator when a human asks you to "run plan NNNN" (or you're mid-plan).** Follow
this loop exactly. Do **not** implement steps yourself: your value is staying small.

1. **Read the plan once, and cut the plan branch.** Note the *Goal*, the *Shared context* block, and
   the *Steps* table. You do not need to read the referenced source files; the sub-agents will. Then
   put the run on its own branch off `dev` before the first step commit (see *Branch lifecycle*).
   A resumed plan first merges `dev` into its branch; if it paused on a blocker, it reads the blocker's
   *Unblocks when* in `review.md`, and while that still fails it reports paused again at once.
   **Re-ground it** before its next step when its *Status* is `draft`, or when any branch merged after the plan
   file's last commit (`git log --merges --oneline $(git log -1 --format=%H -- <plan>)..HEAD` is not empty):
   spawn one `general-purpose` agent with the *Re-ground* prompt in the `implementation-plans` skill and commit
   its fix as `docs(plans): re-ground NNNN (plan NNNN step 0)`. A plan whose re-ground verdict is blocked
   pauses (step 3's *blocker*).
2. **Pick the next step** whose `Depends on` are all `done` and whose status is `todo`. If several
   are unblocked and independent, you may launch them in parallel (one sub-agent each).
3. **Check the step's `Agent` field:**
   - `sub-agent` → delegate it (step 4).
   - `human` → a **blocker**: later steps need something only a person can do first. Do not fake it. Every step
     that does not depend on it runs first; then the plan pauses. With a human present, post the step's *Task*
     and *Definition of done* verbatim, say why an agent can't do it, and wait. With none (`/run-plans`), end the
     run on the plan branch with a clean tree and report the blocker; the run queues it in `review.md` on
     `dev`.

     `human` is a **last resort**: the human-only set is the short list in `CLAUDE.md` § Hand back to the human,
     and a judgement no agent can make (how the product feels in use) is never a step: a plan proves what an agent
     can prove and stops there. If a step is `human` only because it *looks* like work a person usually does
     (driving a GUI tool, a second account, a deploy), re-scope it to a `sub-agent` step that drives the tool or
     proves the logic headlessly instead of blocking on a person.
4. **Delegate** by spawning one sub-agent (the `general-purpose` agent type; `Explore`/`Plan` only
   for a locate-only step; the verify step is an audit and takes `general-purpose`) with a prompt
   built from the copy-paste block in the plan's *Shared context* section, followed by the single step's
   full text. Nothing else: the step is self-contained by design. Launch it in the background.
5. **On the sub-agent's report:** it returns a short structured report (format defined per step).
   Verify the *Definition of done* was actually met (the report should quote the passing gate
   output). If met → set the step's status to `done` in the *Steps* table and its checkbox in the
   step body. If not → re-delegate with the gap called out, at most twice, so a step no agent can meet ends rather
   than looping. A step still short after that ends the run
   paused on that gap: the plan stays unmerged on its branch, its report names the gap and its cause, and nothing
   is queued in `review.md` unless clearing it is something only a person can do (step 3's *blocker*); a resumed
   run re-delegates it. A report never hands a call on to the human: the orchestrator settles or drops anything
   that is not a blocker, and the step still completes. An unmet or unverifiable *Definition of done* is a gap,
   never a follow-up.
6. **Commit the step** (see *Commit protocol* below), only after it verified in step 5.
7. **Repeat** until every step is `done` or the plan has paused on a *blocker*.

**Every plan self-terminates with two mandatory steps** (see `_TEMPLATE.md`): a penultimate
**verify** step (a fresh, independent agent audits that the prior steps actually landed and nothing
was missed) and a final **retire** step (fold durable learnings into the permanent docs and the skills, delete the
plan file and its README row, then merge the plan branch back into `dev`; see *Branch
lifecycle*). So a completed plan *removes itself*: the knowledge lives on in `CLAUDE.md` and the docs it routes
to, and this index shrinks back. A plan edits a doc `CLAUDE.md` marks as the human's only where the human asked
for the edit.

## Review queue

[`review.md`](review.md) holds only **blockers**: what a plan cannot go on without and only a person can do
(`CLAUDE.md` § Hand back to the human). Nothing else is queued. A reading of intent, a matter of taste, new
user-facing words, a feel, a code shape: the run makes the call a sensible engineer would make, states it where the
owning doc says what *is*, and goes on. That a person might disagree is no reason to queue it.

The orchestrator writes a blocker in the file's format; it is queued on `dev`, where the human reads it
while its plan branch waits. Once the human has done it, `/next` or `/run-plans` resumes the plan on its branch.
The human deletes an entry once handled; a retire step and a re-ground delete any entry the repository now
answers. A merge keeps both sides' entries (`.gitattributes` gives the file the union driver), so an entry deleted
right beside one a branch added comes back; delete it again.

## Skills learn

A run never files work for later: no backlog, no follow-up plan, no note for a human to triage. What it cannot
finish inside its bounds (a fix that would break another contract, a defect in work the step did not touch) stays
as built. When the cause of a shortfall is a gap in the guidance the agent worked under, the fix
is to that guidance, so the next run gets it right: the skill under `.claude/skills/`, a check it runs, this
protocol or the template, or the rule in the owning doc. The edit is a general rule in the place a future agent
reads before it would make the same mistake, made in place, replacing rather than appending, never a note about one
case or one plan. A cause that was the work, not the guidance, changes nothing. The step's report names each such
edit, and its files are staged with the step. The retire step folds the plan's lessons the same way.

## Branch lifecycle

A plan run happens on its **own branch, cut from `dev` and merged back automatically when the
plan retires**, with no human merge. `dev` is the integration branch; plan branches keep each plan's
work isolated and revertable as a unit until its steps all verify.

- **At plan start** (loop step 1, before the first step commit): put the tree on `dev`, then cut
  the plan branch:
  `git checkout dev && git pull --ff-only 2>/dev/null; git checkout -b plan-NNNN-<slug>`.
  When resuming a paused plan, stay on `plan-NNNN-<slug>`, or check it out if it already exists. Every per-step
  commit lands here.
- **At plan end** (the final retire step, *after* its commit lands on the plan branch): merge back,
  delete the branch, and push `dev` when the repository has a remote:
  `git checkout dev && git merge --no-ff plan-NNNN-<slug> && git branch -d plan-NNNN-<slug> && git push origin dev`.
  The merge and the push are both authorized by the same "run a plan" ask that authorizes the per-step
  commits; no human approval is needed. If the push is rejected (the remote moved), `git pull --rebase origin
  dev`, re-run the gate (`CLAUDE.md` § Gate), and push again; never force-push, which would discard the
  commits another run pushed.
- **Never merge or push a plan that ended paused on a *blocker* or with an open gap step.** Leave the branch
  for a resumed run. Only a clean run (verify step passed, every step `done`) auto-merges and pushes.

## Commit protocol

**Running a plan carries standing authorization to commit each verified step.** That is the human's
explicit ask when they start a plan, so it satisfies `CLAUDE.md`'s "don't commit unless asked" for the
duration of the run. Commit **per step** on the plan branch, so history is a chain of verified
checkpoints (clean to bisect, easy to revert one step).

- **The orchestrator commits, never the sub-agent.** Sub-agents frequently run in parallel on disjoint
  files, and the DoD is verified only *after* a sub-agent returns; a sub-agent committing would race the
  index and could land unverified work. So each sub-agent **proposes a commit message in its report**
  and runs no `git` itself; the orchestrator commits.
- **Commit only after step 5 verified the DoD**, and after ticking the status + checkbox. A failed/gap
  step is re-delegated, not committed.
- **Stage exactly the step's reported files + the plan file** (its status tick + Progress-log line):
  `git add <the paths the report listed> docs/plans/NNNN-*.md` (the paths include any skill or doc the
  step's *Skills learn* edit touched). Do **not** `git add -A`: that would
  sweep in a parallel step's files or unrelated runtime churn.
- **Message:** use the sub-agent's proposed message; end the subject with `(plan NNNN step M)` for
  traceability. Follow `CLAUDE.md` commit conventions.
- **`human` steps**: the human may commit their own changes, or, once they report success, the orchestrator
  commits the resulting tracked changes the same way. Don't commit a blocker's output before the human
  confirms it.
- **The final retire step** commits its own docs edits **and the plan-file deletion** in that step's
  commit (so `docs/plans/NNNN-*.md` is removed by the last commit of the run).

**Keeping context small, the point of all this:**
- Never paste file *contents* into your own context. Sub-agents read files; you read reports.
- Ask sub-agents for **concise** reports: what changed, the proof it works, anything the next step
  needs to know. Not full diffs.
- If a sub-agent needs to hand a fact forward (a new type name, a file path, a decision), it goes
  in its report and you record it in the plan's *Progress log*, so the next sub-agent inherits it
  without you re-explaining.

## Sub-agent contract

A sub-agent is handed **the Shared context block + exactly one step**. It should:
- Treat the step as its whole assignment. Do only that step.
- Obey `CLAUDE.md`: its hard rules, its invariants and its patterns that break silently.
- **Prove it.** Run the gate (`CLAUDE.md` § Gate) for the files it changed and quote the passing result. A
  Definition of done you could not check is reported as unmet, with what stopped the check; it is never passed
  on to a human.
- **Do not run `git commit` (or `git add`).** End the report with a **proposed commit message**
  (subject + brief body); the orchestrator commits the step after verifying it (see *Commit protocol*).
- Make every call yourself, a taste or a reading a person might make differently included, and state it where
  the owning doc says what *is*. Hand nothing on for later. When the step fell short because the guidance you
  worked under has a gap, fix that guidance (*Skills learn*) and name the edit in the report.
- Return the step's *Report format* and stop. Don't wander into the next step.
