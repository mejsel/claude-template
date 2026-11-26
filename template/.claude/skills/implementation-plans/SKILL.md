---
name: implementation-plans
description: Use when authoring a new implementation plan, or executing/orchestrating an existing one, for this project. Implementation plans live in docs/plans/ and are written so a main orchestrator agent can drive a large body of work in one session by delegating each step to a fresh sub-agent that sees only one step at a time, keeping the main context small. Triggers on "write/create an implementation plan", "plan out <feature>", "run/execute/orchestrate plan NNNN", "run plans NNNN then MMMM", "let's build <X> as a plan", or picking up a paused plan in docs/plans/.
---

# Implementation plans

This project plans substantial work as **implementation plans** in [`docs/plans/`](../../../docs/plans/):
step queues structured so one session can execute a lot without the main context window filling up.
A **main orchestrator** reads the plan and delegates each step to a fresh **sub-agent** that sees only
that one step (plus a self-contained shared-context block), then reads back a short report and moves
on. The heavy reading/writing happens in disposable sub-agent contexts; the orchestrator stays a thin
ledger of progress.

**Read [`docs/plans/README.md`](../../../docs/plans/README.md): it is the source of truth** for the
orchestrator protocol and the sub-agent contract. This skill just routes you into it.

## Three things this skill covers

### A. Authoring a new plan

1. Read `docs/plans/README.md` (the system) and `docs/plans/_TEMPLATE.md` (the format, with every
   field documented inline).
2. Copy `_TEMPLATE.md` to `docs/plans/NNNN-<slug>.md`: a short kebab-case slug, and the next number after the
   highest any plan has had, retired ones included (`git log --format= --name-only -- 'docs/plans/[0-9]*.md' |
   grep -o '^docs/plans/[0-9]\{4\}' | sort -u | tail -1`; `0001` when that prints nothing), so a number names one
   plan in the history.
3. Fill it in. The non-negotiables that make a plan *work*:
   - **Ground it** in the docs `CLAUDE.md` routes to (link the `§`): the plan is the *work*, not the *why*.
   - Write the **Shared context** delegation preamble so a fresh sub-agent needs zero conversation
     history (the project in a line, the `CLAUDE.md` rules this plan leans on, how a step is proven).
   - Make **every step self-contained**: Context / Files / Task / Definition of done / Report format.
     A sub-agent given one step + the preamble must be able to finish it.
   - Mark each step `sub-agent` or `human`. `human` is only for what `CLAUDE.md` § Hand back to the human
     lists (README protocol step 3); how the product feels in use is never a step.
   - **End with the two mandatory closing steps** (verify the plan was implemented; then fold
     learnings into the permanent docs and delete the plan). The template carries copy-paste stubs.
4. Add the plan's row to the table in `docs/plans/README.md`, ending with its *Needs* and *Touches*
   ([README § Touches](../../../docs/plans/README.md#touches)).
5. Keep steps grounded: plan the *work*, don't invent what the product is for. That belongs in the doc
   `CLAUDE.md` marks as the human's: a plan step edits it only where the human asked for the edit, and a retire
   step lists for the human anything that changes the product's intent.
6. **Audit the draft with a fresh sub-agent before calling it ready.** A plan is written from memory of
   the code, and a draft's claims drift from it. Spawn one `general-purpose` agent
   (no `model` override, so it inherits yours) with the *Plan audit* prompt below, wait for its report,
   and relay its findings to the human. The audit happens in a disposable context so the author's
   assumptions never grade their own work.

**Plan audit** (paste as the sub-agent's prompt, with the plan path filled in):

```
Audit docs/plans/NNNN-<slug>.md and fix it in place. The plan is a step queue an orchestrator hands to
sub-agents one step at a time (docs/plans/README.md); a wrong claim costs a whole step. Read CLAUDE.md
and the plan, then verify every factual claim against the repository, never from memory:
- Code seams: every type, function, field, file and constant the plan names exists with the contract the
  plan gives it (grep it). Every "X is not wired in" / "Y already does Z" claim is checked against the
  source.
- External facts: every package, API, CLI flag or asset the plan names exists in the version this
  project installs (read the lockfile, the installed source or that version's docs), and anything a
  dependency already ships that the plan plans to build is noted.
- Project state: the manifests, config, ignore rules and folders the plan tells a step to create or
  confirm.
- Dependency graph: a step that changes a shared flow (startup, a base contract, shared fixtures or
  seed data) must not run in parallel with steps whose proofs rely on the old flow; a step's Files
  list names every file its Task touches; parallel steps touch disjoint files.
- Consistency: the Conventions block, each step's Context/Files/Task/Definition of done and the
  plan-wide Definition of done agree with each other (file names, what is deleted, what is generated).
- Touches: the header's *Touches* names the docs/plans/README.md § Touches token of every shared surface
  the steps' *Files* write (and every generator their Tasks re-run), and no other; the plan's README row
  ends with the same field.
- CLAUDE.md rules: no restated counts or "must match" literals (point at the source constant or data
  instead); generated artifacts stay generated; no diary prose; tests earn their keep; human steps only
  for what CLAUDE.md § Hand back to the human lists.
- <FILL: the checks this project's stack needs, one bullet each (a kind of claim plans get wrong here, and
  the file or command that settles it).>
- Simplicity: any step that rebuilds what a dependency or existing code already provides.
- Bounds: a size the user feels (a page, a limit, a quota, a view) is set by the user's comfort; a limit
  the code holds today (a buffer, a constant, a fixed width) is work for a step to lift, never a bound a
  Task, a Conventions line or a handoff passes on as design.
- Restrictions: every cap, expiry, cooldown, refusal or "never" a step adds states its reason from the
  product (a line of the intent doc, or the correctness, fairness or abuse hole it closes) where the step
  writes it; one copied from a reference implementation, or chosen because it is safer or simpler, has
  none. A restriction a user can meet without such a reason is cut from the step (CLAUDE.md § Rules, *A
  rule exists only because it makes the product better*).
Fix every problem directly in the plan file (exact-match edits; keep the template's structure and the
docs' voice; state what is, never what changed). Do not touch code or other docs. Report: a table of
findings (claim → evidence → fix applied), any finding you could not resolve and why, and a one-line
verdict: ready, or what still blocks it.
```

### B. Orchestrating / executing a plan

Follow the **Orchestrator protocol** in `docs/plans/README.md` exactly. In short: read the plan once,
pick the next unblocked `todo` step, and for a `sub-agent` step spawn one agent (`general-purpose`, or
`Explore`/`Plan` for a locate-only step; the verify step reviews, so it is `general-purpose`) with the plan's
delegation preamble + that one step, nothing else. For a `human` step, pause on its blocker (README protocol
step 3). Verify each report's Definition of done, tick the step, record any handoff fact in the Progress log,
repeat; a step still short after two re-delegations pauses the run on that gap (README protocol step 5).
Nothing a run cannot finish is filed for later: a shortfall caused by a gap in the guidance is fixed in that
guidance (README § Skills learn).

**The discipline that keeps context small:** never paste file *contents* into your own context.
Sub-agents read files, you read their short reports. A fact one step produces (a type name, an id, a
schema) travels forward via the report → Progress log, not via your memory.

**Re-ground** (protocol step 1: paste as the sub-agent's prompt, with the plan path filled in):

```
Re-ground docs/plans/NNNN-<slug>.md against the repository as it is now, and fix it in place. Plans merged
since it was written may have built, renamed or moved what it names, settled what it left open, found a trap
it walks into, or done one of its steps. Read CLAUDE.md, docs/plans/README.md and the plan, then:
- Find what moved: `git log --merges --oneline $(git log -1 --format=%H -- <plan path>)..HEAD`. For each
  merge in that range, list what it changed (`git diff --stat <merge>^1 <merge>`) and check every file the
  plan names against it. For a plan's merge (`Merge plan NNNN`), also read its retired file from history:
  `git log --diff-filter=D --name-only --format=%H -1 -- 'docs/plans/<its NNNN>-*.md'` gives the deleting
  commit and the path, and `git show <hash>^:<path>` its last version, with its Progress log and verify
  findings. Read the docs that merge changed, and the blockers for that plan in docs/plans/review.md; delete
  any the repository now answers.
- On a resumed plan, change only the steps not yet `done`.
- Re-derive *Touches* (docs/plans/README.md § Touches) from the steps' *Files* as they now read, in the
  header and at the end of the plan's README row.
- If the plan's Status is `draft`, write it out first: every step body per docs/plans/_TEMPLATE.md from the
  outline's lines, built on what the merged plans shipped, plus the template's Shared context and the two
  closing steps.
- Audit the result with every check in the Plan audit prompt of
  .claude/skills/implementation-plans/SKILL.md, weighting the seams and files the merged plans touched.
- Fix every problem in the plan file only (and its README row's *Touches*): a name, file or contract to
  what shipped; a step a merged plan already did, dropped or merged (renumber, keep the table and the
  bodies in sync); a step a merged plan's finding now requires, added; a fact a merged plan handed on,
  written into the step that needs it. Plan the work; never invent what the product is for. A question of
  intent takes the reading a sensible engineer would make, written into the step it shapes, and is
  reported; a reading that withholds from the user (a cap, a refusal, a surface left shut) needs a reason
  from the product, as any restriction does; only a blocker (docs/plans/README.md § Review queue:
  something only a person can do) blocks.
- Set Status to `active`. State what is, never what changed.
Report: a table of findings (claim → evidence → fix applied); the steps added, dropped or renumbered; each
reading taken on a question of intent; and a one-line verdict: ready, or blocked and by what.
```

### C. Running several plans unattended

`/run-plans NNNN MMMM …` (`.claude/commands/run-plans.md`) runs a queue of plans with no human present, back to
back in one checkout: one plan-orchestrator sub-agent per plan following section B, optional `/improve` passes
after each retired plan, and every call made by the run itself; only a blocker is queued in
[`docs/plans/review.md`](../../../docs/plans/review.md)
([README § Review queue](../../../docs/plans/README.md#review-queue)). Each plan's re-ground adapts it to what
the plans before it built.
