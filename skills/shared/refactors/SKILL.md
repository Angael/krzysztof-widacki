---
name: refactors
description: Use when the user invokes /refactors or asks to hunt for refactor opportunities - implicit state machines, code-sharing opportunities, or unnecessary abstractions - in the current codebase.
---

# Refactors

Read-only refactor discovery. Three analyses, each a proven prompt:

1. **State machines** - Find all of the implicit state machines in my app.
2. **Shared code** - Find five opportunities to share code, then recommend the best three. Start with the past two weeks of commits and PRs. Do not change code.
3. **Abstractions** - Find abstractions, wrappers, and indirection that add complexity without meaningful reuse or encapsulation. Identify what can be safely inlined or removed, without changing behavior.

## Setup

Unless the arguments already answer them, ask in one batch (use the question tool if available):

- **Which**: 1, 2, 3 or all. Default all.
- **Scope**: whole repo (default), a directory, or a feature.
- **Execution**: orchestrated - one worker per analysis in parallel, using whatever delegation the environment's instructions prescribe (default when more than one is chosen) - or inline in this session, one after another.
- **Output**: chat summary (default), a markdown report file (ask where; default a scratch dir), Daily backlog entry, or implement selected items afterwards.

## Running

- Each worker gets its prompt verbatim plus scope, and must not change code.
- Each finding: location (`file:line`), problem, proposed change, risk, rough effort. For state machines also: states, transitions, missing/illegal transitions.
- Verify findings against the code before reporting; drop speculative ones.

## Results

- Merge into one ranked list per analysis, highest value-to-risk first; dedupe overlaps across analyses.
- Deliver to the chosen output. Do not create GitHub issues unless asked.
- If implementing: confirm which items, then one item per branch/PR, behavior unchanged, run the project's checks.
