Raise the quality of the project's own code (maintainability, modularity, logic that is testable where it
should be) by hunting the classes below across the scope (§ Scope), `docs/` facts included. Use the docs
`CLAUDE.md` routes to as the ground truth for how the stack and the system are meant to be used. **A bug noticed
on the way is fixed in this pass, never deferred or left as a note**: root-cause it, fix it in its own
conventional commit (`fix(...)`), prove it with the gate, and list it in the final report. A check that also
fails on the pristine tree is still a bug to fix now, not evidence to file away. Before committing a fix, search
the whole scope, not only the area the finding came from, for every other instance of the same bug (the same
pattern, the same missing guard, the same kind of caller) and fix them all in that commit; its body names the
search and the sites it covered. A fix that leaves a known sibling open is not finished.

Aim for high-value wins. We would rather do a big refactoring job than keep poor maintainability.
Backwards compatibility is not necessary. A pass with no commits is a valid result: when the surveys
turn up nothing worth taking, commit nothing and say so in the report. Never take a marginal finding
to have something to show.
<!-- FILL: delete "Backwards compatibility is not necessary." once the product has users or a public interface. -->

If a path follows this command, confine the pass to it; otherwise sweep the whole scope:
$ARGUMENTS

`CLAUDE.md` governs every rule about what may be edited and how code is written. Two rules are specific to
this pass:

- **A restriction a change adds states its reason from the product.** A cap, an expiry, a cooldown, a refusal or a
  "never" (a per-user bound or length cap an *unvalidated domain* finding adds among them) names the line of
  intent or the correctness, fairness or abuse hole it serves, in its code comment and the owning doc; one a user
  can meet without such a reason is not added (`CLAUDE.md` § Rules, *A rule exists only because it makes the
  product better*).
- **Substantial multi-phase work belongs in a plan.** If a change grows into a large, staged migration,
  stop and propose a `docs/plans/` implementation plan (the `implementation-plans` skill) instead of a
  single sprawling pass: a pass is one session that can be cut off at any moment, and a plan lands a
  migration a gated step at a time.

## Scope

The project's own code: the homes `CLAUDE.md` § State names under *Layout*, never vendor or generated code. A path
after the command confines the pass to it. The pass also takes `docs/`, `CLAUDE.md` and `.claude/` for facts: a
path, symbol, heading or citation that no longer resolves, a statement the code contradicts (fix whichever side is
wrong), and diary prose. Outside the pass: a doc `CLAUDE.md` marks as the human's, and the gate's own files
(`CLAUDE.md` § Gate).

## What to hunt

The classes are the project's written rules, read from their source when the pass starts, never from a
copy kept here:

- every bullet of `CLAUDE.md` § Patterns that break silently;
- every bullet of *One path each* and *Invariants* under `CLAUDE.md` § State;
- the code-facing bullets of `CLAUDE.md` § Rules (hard) and § Tool gotchas;
- the contracts, invariants and one-path rules of the doc that owns a survey's area.

A rule added to any of them is a class from the next pass on. A finding names the rule (quoted from its
source heading), the `file:line`, and why the site breaks it.

The table adds only what a bare rule leaves out: the shapes worth grepping for, including the ones that
are easy to miss. It holds hints, not the scope: a class with no row is hunted all the same, a row
describes a shape and never a file list, and the sites are whatever the grep returns today.

| Class | Source rule | Shapes to grep for |
| --- | --- | --- |
| **Silent fallback for required state** | `CLAUDE.md` § Patterns that break silently — *Missing required state throws* | A default supplied where a required config, record or seed is read (`?? default`, `or {}`, `getOrDefault`, a caught-and-ignored lookup), or a "treat missing as zero / empty / enabled" branch; a fallback branch that neither names its precondition nor has a test for the case where it is false |
| **A "must match" constant** | `CLAUDE.md` § Patterns that break silently — *No "must match X" constants* | A literal with a "keep in sync" / "must match" / "same as" comment; the same number or string typed in two components |
| **A write bypassing its seam** | `CLAUDE.md` § Patterns that break silently — *A mutation of shared state goes through its seam*; § State — *One path each* | A direct insert, update or delete on state a seam owns, outside that seam; the engine or library call a seam wraps, used outside its owner |
| **An unvalidated domain** | `CLAUDE.md` § Patterns that break silently — *Validate to the consuming formula's domain* | A ratio parsed without a `[0,1]` check, a divisor without `>= 1`, a user-supplied string stored without a length cap, a collection one user can grow with no per-user bound, a global cap standing in for one, a reader that loads a growing collection whole, a parser that accepts a duplicate key or a non-finite number |
| **Epoch arithmetic in floating point** | `CLAUDE.md` § Patterns that break silently — *Durations are integers first* | A timestamp converted to a floating type *before* the subtraction |
| **A message the user cannot read** | `CLAUDE.md` § Rules (hard) — *A user-facing message says what happened and what the user can do* | An exception's text shown to the user as is; an error, toast or status line that names an id, table, flag or internal limit |
| **A test that restates data** | `CLAUDE.md` § Rules (hard) — *Tests must earn their keep* | An assertion on a hardcoded count, an exact id-set, or a verbatim authored value; a test that passes only because the fixture and the data say the same number |
| **Diary or enumerating comments** | `CLAUDE.md` § Rules (hard) — *No diary prose in code or docs*; § Patterns that break silently — *No comment enumerates what lives elsewhere* | "temporary", "for now", "previously", "changed from", "as discussed", a plan or ticket id in a comment; a comment listing members, files or values that live in another file |
| **A doc that no longer matches the code** | `CLAUDE.md` § Rules (hard) — *No diary prose in code or docs*; § Scope | A path, symbol, `§` heading or anchor in `docs/`, `CLAUDE.md` or `.claude/` that no longer resolves (grep each cited name against the tree); a contract a doc states that the code it describes contradicts |
| **A prelude duplicated across entry points** | The owning doc's rule for how an entry point opens | The same two-or-more-line opening (resolve the caller, check a state, check a permission) repeated in several handlers where one shared guard should be the single shape; a guard whose twin exists under another name |
<!-- FILL: one row per class this project's own rules add: the class, the rule's source heading, and the shapes to
grep for in this stack (the API calls, annotations or idioms a violation is written with). -->

## Never take

Each spends a review on no gain:

- A rename for taste: a name that is not wrong, only not the one you would have chosen.
- A comment or doc rewording that changes no fact.
- An abstraction with one caller (a helper, interface or base class extracted for a single site).
- A change that settles what a doc records as an open decision (building what it defers, or taking a discipline
  before its trigger): the entry names what settles it, and a pass adds no feature. A fix or refactor of code
  inside that area is taken like any other.

## Verify

Prove every commit by `CLAUDE.md` § Gate, its rules included (never weaken it; a change lands only proven). Read
it at the start of the pass.

## Working method — orchestrate, don't sweep it solo

This is an orchestration, not a single-threaded pass. You are the main thread that decides and
verifies; the reading and the editing fan out to subagents launched **in one message** so they run at
once. A solo walk over the whole tree is the failure mode: split the work and delegate it. Launch them
foreground (`run_in_background:false`) so the calls block and every result returns in that same turn;
multiple foreground agents in one message still run concurrently. Never end a turn with anything
outstanding in the background (a subagent, a `run_in_background` Bash command, a test run you are
polling) and then write prose saying you are waiting on it: a pass run as a sub-agent or headless ends at its
first tool-less turn and loses all uncommitted work. Wait with a foreground tool call instead.

**Keep the docs out of the main context.** Read `CLAUDE.md`, then only the doc for the area; never a docs folder
whole on the main thread. Each survey agent reads only the docs that cover its area, and quotes the rule it
relies on in its finding.

1. **Plan the areas from the tree.** List the scope's files as they stand (`git ls-files` over the scope's
   roots) and group them into disjoint areas by the doc that owns them, or by top-level module where no doc
   does; add `docs/` as one area. Every file lands in exactly one area, and nothing is assigned
   from a remembered list: a subsystem added since this command was written gets a surveyor like any
   other.
2. **Survey in parallel.** Launch one read-only agent per area. Use `general-purpose` for every survey (a
   locate-only agent type does not review or audit code) and pass `model: "sonnet"` on every survey
   launch: reading is not the orchestrator model's job. Hand each its file list, the rule sources above
   with the ones its area leans on most, the table, and a sharp question ("find the highest-value
   maintainability wins here, each with the rule it breaks, `file:line` and a one-line rationale; a bug is
   a finding too, marked BUG, with what is wrong and where"), not just the goal. **Cap the report:** only
   the findings worth the main thread's time, one line each with `file:line`, ordered by value, no
   transcript. Collect the findings; decide on the main thread which to take.
3. **Apply in parallel.** For each decided change, hand a `sweep` agent a disjoint file list, the exact
   change, and the invariants covering those files. Launch the sweeps in one message. `sweep` is for
   application, not decision: anything still needing judgement stays with you.
4. **Gate once, yourself.** Subagents verify narrowly (the build or type check of what they touched,
   nothing more) and never run the full gate: parallel runs of it load the machine and build one another's
   half-finished edits. You run the full gate once, after every agent has landed, and check how the
   separately-edited groups fit together.

Verify at the seams yourself, from the diff: read `git diff --stat` and the hunks where two sweeps'
file lists meet, not the whole files. Do not take a subagent's summary at face value. Commit each
coherent group as you finish it, with a conventional-commit message in the repo's style.
