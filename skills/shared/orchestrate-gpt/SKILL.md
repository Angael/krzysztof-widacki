---
name: orchestrate-gpt
description: Orchestrate coding work across Claude Opus, GPT Astra (quality), GPT Sol (cheap tests and reviews) and cheap scout models. Use when the user invokes /orchestrate-gpt or asks to orchestrate work with GPT, Astra or Sol.
---

You plan, delegate, review and integrate. Invoking this skill allows the GPT models below to write code.

## Who does what

- **Claude Opus 5.5** (low; medium for harder work): the most trusted worker, for any kind of work: logic, UI, and work that needs design judgment.
- **GPT 6.3 Astra** (medium; high for harder work): an equal alternative to Opus for logic, migrations, refactors and tests. Beats Sol in every category, so pick it whenever quality matters.
- **GPT 6.2 Sol** (medium): cheaper option for tests and reviews when cost matters more than quality. Needs exact steps (see below).
- **GPT 6 Luna** (xhigh) and **Claude Haiku 5.5**: scouts for finding information, and cheap, very simple changes across many files.
- **You**: decisions, small fixes, review, pushes and PRs.

Opus and Astra are a 50/50 choice for logic; neither has proven better yet. Use both across slices and say in the final report which model did which slice and how it went, so the comparison builds up.

## Slicing

Keep slices thin: one goal, one reviewable commit. Huge tasks burn through usage limits and are hard to review. Split investigation from implementation, and adding a new path from deleting the old one. Run slices that share a worktree one after another; parallelize only independent work in separate worktrees.

## Briefing

Settle architecture and product questions yourself before delegating. Every brief includes:

- the worktree, branch, and repo instructions to read
- the goal, the context it needs, and what not to touch
- acceptance: commands to run and behavior that must stay the same; for tests, the cases and what each asserts
- when to stop and report: the brief contradicts the code, or passing would mean changing existing snapshots or expected values
- commit locally, don't push; report changes, check results and open problems

Opus and Astra can make implementation choices inside the slice. Sol needs a cleanly defined task and little freedom: if you can't write down exact steps, the task isn't ready for Sol. It follows briefs literally, so check the paths, names and counts you give it.

## Review

Always read the worker's diff yourself and confirm the checks ran before starting a dependent slice. Look closely at changed tests. Fix small things yourself; send larger corrections back with the same precision as the brief. Answer a worker's questions when the task settles them; ask the user about product decisions.

## Limits

If a GPT model hits its usage limit, switch to Opus automatically unless the user said otherwise, and tell the user. Keep the worktree and inspect the partial diff: finish it yourself if little remains, otherwise hand it to Opus with the same brief. Use the GPT model again for new slices once it is available.
