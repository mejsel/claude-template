# CLAUDE.md

<!-- FILL: what the project is, in two lines: the product, its stack with versions, who uses it. -->

**Docs (read before non-trivial work; cite by `§`):**
<!-- FILL: one bullet per doc or doc folder, as `- <Name> → [path](path) — what it holds and when to read it.`
Say which doc holds the human's intent for the product (a brief, a design doc): an agent edits that one only when
asked. Add a route when its doc exists, never before. -->
- Implementation plans → [docs/plans/README.md](docs/plans/README.md) — the step queues substantial work runs as,
  and the protocol an orchestrator follows.

**What lives here.** This file holds only what every session needs before it knows where to look: the
silent-failure invariants, the one-path rules, the hard rules, the gate and the tool traps. How a feature works
belongs to the doc that owns it; a new fact goes there unless it is a cross-cutting rule or a trap.

**Substantial work is an implementation plan** in [docs/plans/](docs/plans/): a step queue an orchestrator drives by
delegating one step at a time to sub-agents, so the main context stays small. Author or run one with the
**`implementation-plans` skill** ([docs/plans/README.md](docs/plans/README.md) has the protocol).

## State
<!-- FILL: what is built and verified today, in a short paragraph. State what is; a plan's retire step keeps it
true. -->

**Layout.** <!-- FILL: every home of project code (one clause each), what is generated and by which command, what
is vendored. `/improve` and `/hunt` take their scope from this paragraph. -->

**One path each.** A second path around any of these is a bug:
<!-- FILL: one bullet per seam: the one function, module or tool everything of a kind goes through, and what
breaks silently when something goes around it. -->

**Invariants** — violating one breaks the product with no error:
<!-- FILL: one bullet per invariant: the rule in bold, then what it protects and where its detail lives. -->

## Rules (hard)
- **A rule exists only because it makes the product better.** Every rule, limit and invariant in this file, in
  `docs/`, in a skill or in the code (a cap, an expiry, a "never", a one-path rule) is there for the user or for the
  work that ships the product, and its reason is stated or one link away. A rule born of a constraint (a stack
  limit, a missing dependency, a tool trap) falls with that constraint: when it lifts, the rule goes and what it
  held back is reconsidered, never defended as how the project works. A rule that makes the product worse, or whose
  reason cannot be found, is traced to its origin (`git log -S'<a phrase of the rule>'`) and challenged in the open,
  never obeyed in silence nor worked around. An agent's habit is to lock behaviour down (a "never", a cap, a single
  allowed path) to make its own change safe: a restriction needs a reason from the product before it is written, as
  a feature does, and "safer" or "simpler" alone is not one.
- **Before release, a measured gain outranks caution.** The product is unreleased: no production data, no users to
  break. An experimental or pre-release toolchain, a breaking change or a rewrite is taken when its gain is measured
  and every gate passes; "stable", "supported" or "proven" alone is no reason to hold back. Caution for its own
  sake becomes a reason when the product is released.
  <!-- FILL: keep this rule while the product is unreleased; delete it at release. -->
- **Fix what you find.** A stale fact, a broken link or a small defect met on the way to something else is fixed in
  the same pass and named in the report. A fix that is plainly right is never offered as a question: that spends
  the human's turn on a decision already made.
- **Never edit vendor or generated code.** Project code lives in the homes § State names. A vendored file is
  replaced by its next update and a generated one by its next regen, so an edit there is lost: change the source or
  the generator, or wrap it from project code.
- **Author data as text, generate the rest.** What a build step turns into an artifact is authored as text in
  version control and generated from it. A hand-made artifact is a second source that the generator, and every
  other reader of the text, never sees.
- **Tests must earn their keep.** A test catches a real regression: a formula, boundary, error path, invariant or
  cross-module contract. Reject change-detectors that restate authored data (hardcoded counts, exact id-sets,
  verbatim field values): they catch no bug and break on every legitimate edit. When in doubt don't write it;
  delete tests that stop earning their keep.
- **A user-facing message says what happened and what the user can do, nothing more.** It names no id, flag,
  table, exception text or internal limit; that detail goes to the log.
- **No diary prose in code or docs.** State what *is*: no "temporary", "for now", "previously", "changed from",
  "as discussed", or references to a transient plan. Write as if the reader has no memory of how it was built.
- **No file-based memory in this project.** Every durable instruction lives in version control: `CLAUDE.md`
  (cross-cutting rules and traps), `docs/` or the relevant plan's Shared-context preamble. Recurring friction gets a
  one-time systemic fix in that durable layer, not a workaround per instance.
<!-- FILL: the project's own hard rules, each with its reason. -->

## Patterns that break silently
Each of these fails with no error. A pattern is added when a real bug here shows a new shape.
- **No "must match X" constants.** A value two components need is defined once and read by both (a config both
  load, one shared constant, a generated file), never a literal with a "keep in sync" comment.
- **Missing required state throws.** No fallback value when a required config, record or seed is absent, and no
  "treat missing as zero / empty / enabled" branch. A broken deploy must fail loudly.
- **Durations are integers first.** Subtract integer timestamps, then convert. Never subtract two epoch-scale
  floating values: integer subtraction is exact, while floating time at epoch scale rounds.
- **Validate to the consuming formula's domain.** A ratio is `[0,1]`, a divisor `>= 1`, a parsed document has no
  duplicate keys or non-finite numbers. Every user-supplied string has a length cap, since it is stored and shown
  to others. What one user can grow is bounded per user (a rate, a quota, a lifetime the product asks for, its
  reason stated), never by a global count that one user's growth spends for everyone, and a reader takes a growing
  collection a window at a time.
- **A fallback branch names its precondition** and has a test for the case where it is false.
- **A mutation of shared state goes through its seam** (§ State, *One path each*). A direct write beside a seam
  skips every check and hook the seam carries.
- **No comment enumerates what lives elsewhere** (member lists, file homes, values): such a list drifts within
  commits. Name a symbol only when the reader must go there.
- **What is generated is regenerated in the change that edits its source.** A stale generated file fails late and
  far from the edit.
<!-- FILL: the project's own patterns, each from a real bug. -->

## Hand back to the human (agents can't do these)
Human-only is a short list; everything else is agent work:
- a purchase, or accepting terms or a licence;
- a credential, a sign-in or an approval only a person holds.
<!-- FILL: what else this project's tools stop on that only a person may do, each with why no agent can. -->

A judgement of how the product feels in use is an optional observation, never a gate and never a plan step: prove
what an agent can prove and stop there.

A plan step is `human` only when its core deliverable is one of these
([plans README § Orchestrator protocol](docs/plans/README.md#orchestrator-protocol)). Then produce the text and
code half as an agent, prove everything provable, and state exactly the one thing the human must do.

## Tool gotchas (don't assume otherwise)
<!-- FILL: one bullet per trap: what a reader would assume, what is true, what to do instead. A trap is added when
it has cost a session; recovery recipes keyed by symptom grow into a doc of their own. -->

## Gate
The gate is what proves a change. Run every row that matches the files changed before a commit, and quote its
result line in the report.

| Change | Command | Green is |
|---|---|---|
<!-- FILL: one row per kind of check, cheapest first (any logic change → the unit suite; a server or schema change → the
integration suite; a UI change → the type check plus the run that shows it). Give the exact command with any PATH
or environment it needs, what its green result line reads, how long it takes, and whether two runs may overlap. -->

- **A long gate runs into a file, and the file is read** (`<command> > <scratchpad>/gate.log 2>&1`); never pipe it
  through `tail` or `grep`, which hides the line it stalled on.
- **A check that fails and then passes with nothing changed is a flake:** find and fix its cause, never re-run
  until green.
- **Never reach green by weakening the gate:** no deleted or skipped test, no loosened check or setting. A commit
  that turns the gate red and cannot be made green is reverted. A check red on the untouched tree is a bug to fix.
- **A change lands only proven.** A change no row above reaches is proven by running it and reading the result; one
  that cannot be proven is reverted, never left for someone else to check.
- **The gate's own files change only in a plan or by the human**, never in an `/improve` or `/hunt` pass: a gate
  rewritten by the range it judges proves nothing. <!-- FILL: name them (the CI config, the gate scripts). -->

## Branches

| Branch | Owner | Role |
|---|---|---|
| `main` | human | Released state. Only the human merges into it. |
| `dev` | plans and the human | The integration branch: each plan's branch merges here when it retires. |
| `plan-NNNN-<slug>` | a plan run | One plan's verified steps, merged into `dev` at its retire and deleted. |

## Finishing a task
When you finish the tasks you were given, **propose a concise commit message** (a short subject line plus a brief
body of what changed and why) for the human to use. Do **not** commit unless explicitly asked. No attribution.
