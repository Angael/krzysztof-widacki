---
name: my-review
description: Review a GitHub pull request with an independent Codex pass, or apply the same review criteria as a worker.
---

When invoked directly, resolve the PR, its description, actual base, current head, and diff. Use the PR's own base in a stack. Start a read-only `sol` worker as described in the `opencode` skill. Review that snapshot yourself independently while the worker runs. Skip built-in review commands and review plugins.

When a caller such as `review-parallel` assigns you a worker pass, apply the lenses below independently to its supplied snapshot and output format. Continue directly to the review without spawning workers.

Use these lenses when relevant:

- Real behavior: follow the changed path with an actual input or user action. Check nulls, repeated values, empty/error paths, and state changes that could silently give a wrong result.
- Contracts and reuse: trace assumptions into callers and producers, including relevant backend branches via `gp-repositories`. Look for existing helpers, stable IDs, or simpler patterns before suggesting new logic.
- Tests and mocks: check whether they exercise the changed behavior, assert the right thing, or conceal a regression. Check flags and accessibility when they affect the change.
- Follow-up reviews: inspect changes since the previous review and verify which earlier comments still apply. Reuse existing threads as context and avoid duplicate findings.

## Existing threads

On direct invocation, fetch existing feedback before reviewing: all `reviewThreads` via paginated GraphQL (`id`, `isResolved`, `isOutdated`, `path`, `line`, `originalLine`, comments with `author.login`, `body`, `createdAt`, `commit.oid`), PR conversation comments, and the user's reviews (`pulls/$NUMBER/reviews`, latest `commit_id`). Get the user's login with `gh api user`. A caller passes this data in its run directory; a worker reads it from there.

Classify each unresolved thread started by the user:

- `fixed`: the current head addresses the point. Check the source, not just `isOutdated`.
- `conceded`: the user's latest comment in the thread drops the point or accepts the author's answer.
- `pushback`: the author disagreed or explained, and the user has not replied. Judge whether the explanation holds, but leave the decision to the user.
- `still_applies`: none of the above.

Do not repeat a finding already raised in an open thread. Mention threads by other reviewers only when they affect the verdict; never resolve them.

On direct invocation, resolve the user's `fixed` and `conceded` threads without asking (the user authorized this). Recheck that the head still matches the reviewed snapshot first, then call `resolveReviewThread` for each one. Do not reply in the thread. Report resolved threads (path:line and a few words each), plus `pushback` and `still_applies` threads, in the final answer. Worker passes only classify; they never resolve. Resolve only when both passes agree on `fixed` or `conceded`. On disagreement, keep the thread open and list it with each pass's reason.

Questions to the author are a last resort. Before asking, answer it yourself as far as possible: read the other side of the boundary (backend, consumers, config, shared contracts, other branches or PRs) and state what you found. Turn the answer into a finding or drop it. Ask only what code cannot tell (intent, product decisions, unmerged work), and say what you already checked.

Verify each finding against the code. Keep reachable, material issues introduced or exposed by the change. Deduplicate and mention disagreements that affect the verdict.

For direct invocation, reply briefly in Polish with what changed, where the two passes agree or differ, and a practical verdict. Include only important findings with a file, line, concrete scenario, and impact. If the worker fails, say consensus is unavailable. Apart from resolving threads as described above, publish only on a separate request, using `write-pr`.
