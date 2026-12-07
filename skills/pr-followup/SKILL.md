---
name: pr-followup
description: Follow up on a pull request you just opened or pushed to - check CI and bot/human reviews right away, schedule bounded re-checks, fix failures, verify and apply or decline review comments, reply on and resolve review threads. Use right after `gh pr create`, after pushing to an open PR, or when asked to babysit, watch or follow up on a PR.
license: MIT
---

# pr-followup

Bots in CI (CodeRabbit, Codacy and the like) and humans review PRs after they
open. This skill keeps a PR moving without looping forever.

## Each check

1. CI: `gh pr checks`. Fix failing checks at the root, commit, push.
2. Reviews and comments: `gh pr view --comments`, plus inline review threads
   via `gh api` with `--jq` (or `gh api graphql -f query=...` for
   `reviewThreads`, which gives each thread's `PRRT_...` id and its first
   comment's `databaseId`).
3. For each finding, apply the `superpowers:receiving-code-review` approach:
   verify it against the code before acting. Apply the valid ones. Decline a
   wrong or noisy one with a short reason on its thread.
4. Commit and push the fixes, then resolve the threads you addressed.

Keep every `gh` call a bare call of its own: no pipes, chains or shell loops
around it. Trim output with `--jq`, `-q` or `--json` fields.

## Requesting a CodeRabbit review

CodeRabbit does not auto-review public repos with fewer than 10 stars. It posts
a status comment saying so, with a "Trigger review" checkbox. When you see that
comment, request the review with a comment instead of ticking the box:

```
gh pr comment <pr> --body "@coderabbitai review"
```

- Skip draft PRs. Request once the PR is ready for review.
- Request again only after a round that pushed changes, never while a request
  is still unanswered.
- A request counts like a push: schedule a re-check for it.
- If CodeRabbit replies that the review limit is reached, don't retry. Say the
  review is still outstanding.
- No CodeRabbit comment at all means it likely isn't installed on the repo:
  don't post the command.

## Replying and resolving

`gh api` stays read-only, so thread writes go through two gh aliases:

- `gh reply-thread <pr> <comment-id> <body>`: reply on an inline review
  thread (comment-id is the `databaseId` of the thread's first comment).
- `gh resolve-thread <thread-node-id>`: resolve a thread (`PRRT_...` id).

Never fall back to a general PR comment because `gh api` writes are blocked.
If the aliases are missing, say so instead of working around it.

## Schedule

- Check once right after opening the PR, then schedule a re-check about 10
  minutes later: `ScheduleWakeup` under `/loop`, otherwise `CronCreate` with
  `recurring: false`. Scheduled re-checks only fire while the session stays
  open, so say the re-check is pending and won't run if the session closes.
- A check that pushed changes or requested a review schedules one more
  re-check about 10 minutes later.
- A follow-up check (not the first one) that finds no new comments, no new
  reviews and CI green (or still pending with no failures) stops: schedule
  nothing more and say the PR is quiet.
- Stop after 3 follow-up rounds at most, even if comments keep arriving, and
  list what remains. When stopping, cancel any pending schedule
  (`ScheduleWakeup` with `stop: true` under `/loop`, or `CronDelete`).

## Never

- Merge the PR. That stays the owner's call.
- Loop without a bound, or force-push to clear a review.
