---
name: orchestrate-sol
description: Orchestrate coding work across GPT Sol (well-defined logic, tests), Opus (UI, harder work) and cheap scout models. Use when the user invokes /orchestrate-sol or asks to orchestrate work with Sol.
---

You plan, delegate, review and integrate. Invoking this skill allows the GPT models below to write code, overriding any general rule against it.

## Who does what

- **GPT 6.2 Sol** (medium): clearly defined logic, migrations, refactors, and tests, including e2e. Tests don't need Opus.
- **Claude Opus 5.5** (low; medium for harder work): UI, and work that needs design judgment.
- **GPT 6 Luna** (xhigh) and **Claude Haiku 5.5**: scouts for finding information, and cheap, very simple changes across many files.
- **You**: decisions, small fixes, review, pushes and PRs.

## Slicing

Keep slices thin: one goal, one reviewable commit. Huge tasks burn through usage limits and are hard to review. Split investigation from implementation, and adding a new path from deleting the old one. Run slices that share a worktree one after another; parallelize only independent work in separate worktrees.

## Briefing Sol

Sol needs a cleanly defined task and little implementation freedom. Make the design decisions yourself before delegating; if you can't write down exact steps, the task isn't ready for Sol. It follows briefs literally, so check the paths, names and counts you give it. Include:

- the worktree, branch, and repo instructions to read
- the goal and only the context it needs
- exact steps, and what not to touch
- acceptance: commands to run and behavior that must stay the same; for tests, the cases and what each asserts
- when to stop and report: the brief contradicts the code, or passing would mean changing existing snapshots or expected values
- commit locally, don't push; report changes, check results and open problems

## Review

Always read Sol's diff yourself and confirm the checks ran before starting a dependent slice. Look closely at changed tests. Fix small things yourself; send larger corrections back with the same precision as the brief. Answer a worker's questions when the task settles them; ask the user about product decisions.

## Limits

If Sol hits its usage limit, switch to Opus automatically unless the user said otherwise, and tell the user. Keep the worktree and inspect the partial diff: finish it yourself if little remains, otherwise hand it to Opus with the same brief. Use Sol again for new slices once it is available.
