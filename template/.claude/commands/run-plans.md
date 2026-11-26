Run a queue of implementation plans with no human present. Each plan is driven by its own plan-orchestrator
sub-agent under the `implementation-plans` protocol, `/improve` passes run after plans retire, and the run makes
every call itself: only a blocker (something only a person can do) is queued in `docs/plans/review.md`, and nothing
else is filed for later.

The queue follows this command: plan numbers in run order, then optionally `improve=N`, the `/improve` passes
after each retired plan (default 1; `improve=0` runs none):
$ARGUMENTS

With no plan numbers, the queue is every open plan in `docs/plans/README.md`, in the order `/next` picks them.

You are the campaign orchestrator. You never run a plan step, read a plan body or read code. Plan orchestrators
do that and you read their reports, so your context holds one short report per plan. One thing runs at a time:
plans and passes share the checkout, its branch and whatever the gate runs on. Launch each agent in the background
and wait for its notification; never poll it.

## Before the first plan

1. `git status --porcelain` is empty, and the branch is `dev` or the `plan-NNNN-*` branch of a queued
   plan. Otherwise stop and report what is there.
2. Drop each queued plan whose file is gone (it retired: this is a resumed run). Every plan a remaining plan's
   *Needs* names must be retired or earlier in the queue. If not, stop and say which.
3. Every tool `CLAUDE.md` § Gate runs answers (each one's cheapest call: a version, a status). Start what an
   agent can start. Stop when one cannot be made ready: a run without its gate lands work nothing proved.

## Each plan

1. Launch one `general-purpose` agent (no `model` override) with the *Plan brief* below, the plan number filled in.
2. On its report:
   - **retired**: the plan merged into `dev` and was pushed. Go to *Between plans*.
   - **paused**: it stopped on a blocker, or on a step still short after two re-delegations (README protocol step
     5). Check out `dev`; for a blocker, queue it in `review.md` from the report, naming the plan branch
     that waits on it, and commit it (`docs(plans): queue the NNNN blocker`); a gap is not queued, since its branch
     waits for a resumed run. Remove from the queue every plan that *Needs* the paused one, directly or through
     another plan, and go on with the next.
   - **no sub-agents**: it could not launch agents and changed nothing. Run that plan yourself under the
     `implementation-plans` skill, section B, with the brief's unattended rules, then continue as above.
   - **No report**, or a reply that is not the brief's: read the tail of its output file. A result reading
     `[Request interrupted by user …]` whose last call is not a `TaskStop` on its own id is a real interrupt: stop
     the run. Otherwise, with a clean tree, launch one fresh plan orchestrator on the same plan; it resumes from
     the committed Steps table. A second failure drops that plan, and every plan that *Needs* it, from the queue,
     its branch kept for a resumed run, and the report names the agent's output file; a dirty tree stops the run.
3. Stop the run when the tree is dirty after a report, or a gate tool cannot be made ready (*Before the first
   plan* step 3).

## Between plans

After a plan retires, with `improve=N` above 0:
1. `git checkout -b improve-after-NNNN dev`.
2. Run N passes exactly as `.claude/commands/improve-series.md` § *Each pass* says, one at a time, without its
   push.
3. If the tree is clean and every pass reported a green gate and a proof for each change the gate's commands do
   not reach, merge the branch into `dev`:
   `git checkout dev && git merge --no-ff improve-after-NNNN && git branch -d improve-after-NNNN`.
   The merge is pushed with `dev` at the next plan's retire or at the end of the run. Otherwise finish
   the branch before going on: launch one `general-purpose` agent to make each red gate green or revert the
   commit that turned it red, and to prove each unproven change or revert it; then merge as above. When the
   shortfall came from a gap in `.claude/commands/improve.md`, that agent fixes the guidance too
   (`docs/plans/README.md` § Skills learn). An improve pass never pauses a plan. A dirty tree stops the run.

## Plan brief

> You are the orchestrator of plan NNNN (`docs/plans/NNNN-*.md`), one plan in a queue that runs with no human
> present. Read `.claude/skills/implementation-plans/SKILL.md` and `docs/plans/README.md`, then run the plan
> exactly as the README's Orchestrator protocol, Review queue, Branch lifecycle and Commit protocol say:
> the re-ground in protocol step 1, per-step commits, and the merge into `dev` and push on a clean
> retire. The run is unattended, so: never wait for a reply; a `human` step and a step still short after two
> re-delegations pause the run the way the protocol gives; nothing but a blocker is queued, and a shortfall
> caused by a gap in the guidance ends with that guidance fixed (README § Skills learn), never filed. Make
> every call a sensible engineer would make and record it in the owning doc; that a person might disagree is no
> reason to queue it. Queue a blocker only when no later step can go on without one. A tool that stops answering
> is restarted, never waited on; only what `CLAUDE.md` § Hand back to the human lists is a blocker.
> If you cannot launch sub-agents, reply `no sub-agents` as your first line and change nothing.
> Finish with the tree clean, no temporary worktrees you or your agents made, and none of the agents you
> launched still running.
> `ListAgents` lists your own task as `running` too: never `TaskStop` your own id, only ids you launched.
> Reply with only: the outcome (`retired`, `paused` or `no sub-agents`); the merge commit and whether the push
> landed; the steps done out of the total, and whether the re-ground ran and what it changed; each skill or
> guidance edit the run made (one line each); and, if paused, the blocker and what unblocks it, or the step
> still short and its cause.

## Report

Once the queue is done or the run stops: each plan's outcome and merge commit; each improve branch and
whether it merged; the blockers the run queued in `docs/plans/review.md`; the skill and guidance edits the plans
made (one line each); and what stopped the run, if anything. Before reporting, push `dev` if it holds
commits `origin` lacks, so the queue and the merges are readable from anywhere; on a rejected push,
`git pull --rebase origin dev`, re-run the gate (`CLAUDE.md` § Gate) and push again. Never force-push: it
would discard what another run pushed. If the `PushNotification` tool is available (load it with `ToolSearch`),
send a one-line notification of how the run ended.
