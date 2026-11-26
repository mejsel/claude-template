Hunt and fix bugs throughout the project's own code with one bias above all others: **the classes of bug
that do the most damage in this product's domain**, the ones the catalogue below names.
<!-- FILL: one sentence naming those classes for this domain (what a user loses or an attacker gains). -->
Ordinary correctness bugs (a wrong formula, a missed error path, a stale read) are in scope too, but a defect that
loses, leaks or forges what users trust the product with beats a cosmetic bug every time. Use the docs
`CLAUDE.md` routes to as the ground truth for how the system is meant to work.

Aim for real defects, not hypotheticals. A finding is a concrete entry point, input and sequence that
produces a wrong outcome ("call `X` twice with `Y` and the balance is credited twice"), never "this
could be risky". For a read-side class (a leak, a predictable value) the reproduction is the read, the field it
returns, and the advantage it gives. If a finding cannot be stated as a reproduction, it is not a finding. A pass
with no commits is a valid result: when nothing survives that bar, fix nothing and say so in the report. Never
promote a hypothetical to have something to show. Prefer a fix
that closes the whole class (route through the seam, add the guard in the shared helper) over a patch
on one call site.

If a path or subsystem name follows this command, confine the pass to it; otherwise sweep the whole
scope:
$ARGUMENTS

The scope is the project's own code: the homes `CLAUDE.md` § State names under *Layout*, never vendor or generated
code, and never the gate's own files (`CLAUDE.md` § Gate). `CLAUDE.md` governs every rule about what may be edited
and how code is written. Three rules are specific to this pass:

- **Every fix ships with a regression test that fails before and passes after**, in the gate row that can
  reach the flaw (the cheapest one that reproduces it). This is the one
  place where a test always earns its keep: it is the proof the hole is closed and stays closed.
- **A restriction a fix adds states its reason from the product.** A cap, an expiry, a cooldown, a refusal or a
  "never" names the hole it closes, in its code comment and the owning doc; one a user can meet that closes no
  hole, only making the change feel safer, is not added (`CLAUDE.md` § Rules, *A rule exists only because it
  makes the product better*). Closing a hole by withholding from the user is the last shape tried, after the guard
  that refuses only the misuse.
- **Substantial multi-phase work belongs in a plan.** If closing a hole needs a staged migration
  (a schema change across several subsystems), stop and propose a `docs/plans/`
  implementation plan (the `implementation-plans` skill) instead of a sprawling pass: a pass is one
  session that can be cut off at any moment, and a plan lands a migration a gated step at a time.

## What to hunt — the catalogue

Each row is a class of bug that has done real damage in a product of this kind.

The project's own written invariants are classes too, read from their source when the pass starts: every
bullet of *Invariants* under `CLAUDE.md` § State, and every bullet of `CLAUDE.md` § Patterns that break silently.
A break of one is a defect by definition, and an invariant added there is hunted from the next pass on with no
edit here.

A row's last column describes a **shape**, and applies to every site in the tree with that shape, a
subsystem added after this table was written included. A file or symbol named in it is an example of
the shape or the seam the fix routes through, never the list of places to look.

| Class | Known incident | Root cause | Shape to look for |
| --- | --- | --- | --- |
<!-- FILL: the catalogue for this product's domain, ten to twenty-five rows. Write it from the domain's real
failures (postmortems, CVEs, incident write-ups of comparable products), not from a general checklist: each row
names a class, one real incident of it, the root cause in a clause, and the shape to look for as a question an
agent can answer by reading an entry point ("every withdrawal: does the check read the same record it
decrements, inside one transaction?"). Open the section with a sentence saying which classes the architecture
rules out by construction, and why every other row is still a logic bug it can contain. Cover the write side
(who may act, on what, how often, in what order, with what numbers) and the read side (what a reader receives
that the interface never shows). -->

**Out of reach by construction — do not report these.**
<!-- FILL: what the platform or the architecture makes impossible or leaves to hosting and operations, and any
design the human has rejected as a fix, each with its reason, so a pass does not report or propose it. -->

## Close the class, not the call site

A flaw at one call site is a flaw in a class: every entry point that performs the same verb, every record
with the same shape, every reader of the same field. Before a fix is committed, the
class is listed, siblings named, not assumed, and all of it is closed:

- **Every finding carries its sibling list.** Each sibling site of the flaw, checked and marked open
  or already guarded. A finding without the list is not confirmed, and a fix that closes only the
  reported site while a listed sibling stays open is not finished.
- **The main thread searches for siblings across the whole scope.** A hunter's list covers only its
  own area, so before a fix is committed, search every path this command covers, not only the area
  the finding came from, for every other instance of the bug (the same verb, the same missing
  guard, the same record shape or exposed field), and fix them all in the same commit. The commit
  body names the search and the sites it covered.
- **The fix lands at the shared seam** (the guard helper, the one writer, the one projection),
  so the siblings cannot diverge again. Where no seam exists, the commit adds an exhaustiveness test
  that enumerates the class from the schema or the source and fails when a new member is missed.
- **A copied guard is not a fix.** A commit whose guard is pasted into a second file, or whose comment
  says it "mirrors" another site, is not finished: extract the seam and route every site through it.
- **One finding per commit**, so a revert is one class.

## Verify

Prove every commit by `CLAUDE.md` § Gate, its rules included (never weaken it; a change lands only proven). Read
it at the start of the pass.

## Working method — orchestrate, don't sweep it solo

This is an orchestration, not a single-threaded pass. You are the main thread that decides and
verifies; the reading and the editing fan out to subagents launched **in one message** so they run at
once. Launch them foreground (`run_in_background:false`) so every result returns in that same turn.
Never end a turn with anything outstanding in the background (a subagent, a `run_in_background`
Bash command, a test run you are polling) and then write prose saying you are waiting on it:
a pass run as a sub-agent or headless ends at its first tool-less turn and loses all uncommitted work.
Wait with a foreground tool call instead.

**Keep the docs out of the main context.** Read `CLAUDE.md`, then only the doc for the
area; never several docs on the main thread. Each hunter reads only the doc that covers its area and
quotes the contract it relies on in its finding.

1. **Plan the hunt from the tree.** List every entry point in scope as the code stands
   (<!-- FILL: the command that lists them: a grep for the handler, route or command registration -->, grouped
   by file) and split the files into disjoint hunter areas by the doc that owns them, or by top-level module
   where no doc does. The shared logic the entry points lean on is an area of its own.
   <!-- FILL: any area that is always its own hunter here (what an unprivileged reader can see; where
   randomness or secrets are made), each with what it covers. -->
   Every entry-point file lands in exactly one area,
   and nothing is assigned from a remembered list: a subsystem added since this command was written
   gets a hunter like any other. The final report names which area covered each file.
2. **Hunt in parallel, one hunter per area.** Hand each hunter its file list, the catalogue (every row
   applies to any entry point that moves what the catalogue protects; mark the rows its area leans on), the
   invariant sources above, the seam files its area writes through, and the demand: **every finding is a
   reproduction**: entry point, caller state, exact call sequence, wrong outcome, `file:line` of the flaw,
   one-line fix, and the sibling list (§ Close the class, not the call site): every other site with the same
   verb, record shape or exposed field, each marked open or already guarded.
   Use `general-purpose` with `model: "sonnet"` on every launch (the main thread re-reads every flawed
   hunk before deciding, so a hunter's reading need not be the orchestrator model's); a hunter may run the
   narrowest test that *confirms* a suspected hole, but never the full gate: parallel runs of it load the
   machine until timing-sensitive checks fail. **Cap the report:** only the findings worth the main thread's
   time, ordered by damage done, no transcript. Collect the findings; on the main thread, read the flawed
   hunk yourself and decide.
3. **Fix in parallel.** For each confirmed finding, hand a `sweep` agent a disjoint file list, the exact
   fix, the regression test to add, and the invariants covering those files. Launch the sweeps in one
   message. Anything still needing judgement stays with you.
4. **Gate once, yourself.** Subagents verify narrowly (the build or type check of what they touched, at most
   the one test they changed). You run the full gate once, after every agent has landed, and
   check how the separately-edited groups fit together.

Verify at the seams yourself, from the diff: read `git diff --stat` and the hunks where two sweeps'
file lists meet. Do not take a subagent's summary at face value: for a fix, read the guard
and the test with your own eyes. Commit each coherent group as you finish it, with a
conventional-commit message in the repo's style (`fix(<area>): …`), the body naming the class
closed.
