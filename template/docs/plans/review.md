# Review queue

The blockers that paused a plan, each something only the human can do (`CLAUDE.md` § Hand back to the human).
Nothing else is queued here ([README § Review queue](README.md#review-queue)): a run makes every other call itself.
A blocker holds its plan, and every plan that *Needs* it, until the human does what it names; `/next` or
`/run-plans` then resumes the plan on its branch. Delete an entry once it is handled.

Entry format (newest last):

```
### NNNN step M — <what>
- **Do:** what only the human can do, exactly.
- **Why:** why no agent can, in a sentence.
- **Unblocks when:** the observable condition a resumed run checks.
```

## Open
