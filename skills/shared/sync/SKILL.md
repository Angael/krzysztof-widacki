---
name: sync
description: Sync a GitHub PR or PR stack with its base, push, and fix CI ("sync down"), then optionally squash-merge it ("sync up"). Use when the user says "sync down" or "sync up", optionally with a PR link or number.
argument-hint: "down|up [<PR link or number>] [whole stack]"
---

Argument: `down` or `up`, optionally a PR link or number. Without one, use the PR of the current branch. Include the stack when requested. Typing "sync up" is the user's approval for the merge.

## Sync down

1. Work in the checkout or worktree the harness gives you. Refuse to run on the default branch. Commit all local changes that belong to the PR's work; if a change looks unrelated, stop and ask.
2. Read each PR's actual base and branch on GitHub. Sync from parent to child. Fetch and merge the base into the branch; keep existing bases, draft state, and published history. Resolve trivial conflicts yourself; for anything nontrivial, stop and ask.
3. Do the steps the repo requires before push, run the repo's checks, fix failures, and commit the fixes. Push (set upstream if needed). If a parent needs a later fix, carry it down to affected children and verify them again.
4. Watch all checks for the current pushed revision of every affected PR (`gh pr checks`, plus `gh pr view --json statusCheckRollup` for external statuses). Before pushing, note which checks the previous head reported: that is the expected set. External analyzers can register minutes after a push, so "no checks reported" or "passing" with an expected check still missing is not done; wait until each expected check has a result for the current head. Skip checks that never finish by design (for example `WIP` on drafts); do not wait on them. On failure, read the logs; when they only link elsewhere (a dashboard of an external analyzer), follow the check's details URL and use the skill or tool that covers that service. Fix the cause in the right PR, push, and watch again. Retry transient failures. Stop after 3 failed fix attempts for the same check, or when a fix needs an external change or permission. A missing, cancelled, or outdated result does not prove CI passed.

## Sync up

5. Run all of sync down. Stop if checks did not pass.
6. Do the steps the repo requires before merge. If one fails, stop and do not merge.
7. `gh pr merge --squash --delete-branch`, without AI attribution. If GitHub refuses (missing approval, required checks, conflicts), stop and report. Do not wait.

## Report

Keep it short, for example "Synced and pushed. CI passed." or "Merged: <URL>". If blocked, name the step or check and what needs to happen.
