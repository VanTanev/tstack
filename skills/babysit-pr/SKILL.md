---
name: babysit-pr
description: Monitor a pull request through review and CI. Use when the user asks to monitor, watch, or babysit a PR.
---

# Babysit PR

## Waiting

Never write your own polling or `sleep` loop. Use one watcher per PR:

- **In T3 Code:** Handle current checks and comments first, then call
  `watch_pull_request` and end your turn. Call `unwatch_pull_request` before
  handing off, blocking, or asking the user a question. Only the thread that
  owns the PR watches it: a delegated child (a reviewer, a Sol round) never
  calls `watch_pull_request`.
  If the PR has no automatic checks or pending bot reviews (for example, a repo
  whose workflows are manual `workflow_dispatch` only), do not dispatch a
  workflow by hand or call `watch_pull_request`; report the PR ready instead.
- **Outside T3 Code:** Run `scripts/pr-wait <pr> [--repo owner/name] [--until ready|reviewed|green|any-change]`
  from this skill's directory (exit 0 = ready/merged, 1 = needs action, 2 = bad
  input). `ready` (default) waits for green required checks, a Greptile or
  Macroscope review of the head, and no unresolved threads; `reviewed` waits
  for every requested bot review (such as Copilot) instead of Greptile or
  Macroscope; `green` waits for required checks only. In Claude Code, run it
  with the Monitor tool (`timeout_ms: 3600000`) so each event line wakes you.
  Start it again after each push, after you handle an exit 1, and after a
  resume. If it says another pid already watches the PR, do not start a second.

If a wake needs no action, end your turn silently (never post "still waiting").
If watching fails on GitHub rate limits, check
`gh api rate_limit --jq .resources.graphql` and use REST endpoints
(`gh api repos/<owner>/<repo>/pulls/<n>` and `.../commits/<sha>/check-runs`)
when GraphQL is low.

## Reviews and CI

- Act only on checks and comments newer than the latest push. Verify every bot
  finding against the code before changing anything, and separate real breaks
  from CI flakes.
- Read `.macroscope/check-run-agents/*.md` if present before replying to
  Macroscope findings.
- CodeRabbit is advisory: fix real bugs it catches, but never wait for it or
  hold a merge on it.
- Dismiss false positives or low-value asks with a written reason and resolve
  the thread (`leaving-pr-comments`).
- Keep the PR small: prove each fix, keep a permanent test only if it clears
  the repo's testing bar, and prefer deleting or narrowing code. If review
  fixes start growing the PR meaningfully, stop immediately and check with the
  user.

## Base branch and merge

- Run `git fetch` and check `main` before calling the PR ready or merging
  (`watch_pull_request` alerts on conflicts, not `BEHIND`). Rebase if `BEHIND`,
  `DIRTY`, or if new base commits touch this PR's files.
- If another PR makes this one obsolete, unwatch, report it, and ask before
  closing unless closure was authorized.
- Merge only if explicitly requested; otherwise unwatch and report that the PR
  is ready.
