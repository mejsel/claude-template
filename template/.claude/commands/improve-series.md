Run several `/improve` passes back to back, each in its own sub-agent, one after another, in the checkout this
session started in.

The number of passes follows this command; with no number, run 3:
$ARGUMENTS

## Each pass

1. Check `git status --porcelain`. If the tree is not clean, stop and report what is uncommitted:
   a pass never starts on someone else's changes.
2. Launch one `general-purpose` agent with this brief, filling in the pass number:

   > You are running pass *K* of *N* of the project's `/improve` command in this repository. Read
   > `.claude/commands/improve.md` in full and execute it exactly as written, with `$ARGUMENTS` empty,
   > following `CLAUDE.md`. Commit on the checked-out branch; never create or switch branches, and
   > leave pushing to the series. If you cannot launch sub-agents, do the survey and apply work yourself.
   > Finish with everything committed, no temporary worktrees you or your agents made, and none of the
   > sub-agents you launched still running. `ListAgents` lists your own task as `running` too: never
   > `TaskStop` your own id, only ids you launched; stopping yourself ends the pass with its work
   > uncommitted. Reply with each commit (short hash, subject, one line on what it does), each bug fixed,
   > each change the gate's commands do not reach and how it was proven, the final gate results, and
   > whether the working tree is clean.

   Each pass starts fresh: the brief carries nothing from earlier passes, since a surveyor handed earlier
   findings tends to look where they were.
3. Wait for the agent to finish. Only one pass runs at a time: passes share the checkout, its branch and
   whatever the gate runs on.
4. Check `git status -sb` and `git log --oneline` since the pass began. Stop the series
   if the tree is dirty or the agent reports a red gate. Otherwise push the checked-out branch and start
   the next pass. The push is never to `main`, which only the human merges into (`CLAUDE.md` § Branches), and
   never forced; a rejected push is `git pull --rebase`, the gate again, and push again. A series `/run-plans`
   runs between plans never pushes: that run merges and pushes its branch.

   An agent that ends with no report (the tool result reads `[Request interrupted by user …]`) was not
   necessarily stopped by the user: read the tail of its transcript (the task's output file). If its
   last call is a `TaskStop` on its own id, it stopped itself; finish the pass in its place: review
   the uncommitted diff, run the gate for it, commit, and continue the series.
   Otherwise treat it as a real interrupt and stop.

## Report

After the last pass (or the pass that stopped the series): the commits each pass landed, every bug
fixed, each change the gate's commands do not reach and its proof, each pass's final gate, whether the tree is
clean, and what was pushed.
