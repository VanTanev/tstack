---
name: sol-loop
description: Use when the user says "sol loop".
---

# sol-loop

Have a second model review your code in a loop before (or after) opening a PR.

Make the smallest possible changes to satisfy the reviewer. Push back on scope
creep. If the PR size starts to grow meaningfully from review changes, stop
immediately.

## Reviewer

Read `~/.agents/docs/other-models.md` first: it names the provider, model,
effort and command for each model.

Use OpenAI's latest GPT Sol model unless the user names another model. If you
are an OpenAI model, Sol would review code from its own model family: review
with the latest Claude Opus at effort `high` instead, by the route that
`other-models.md` gives for Opus. Everywhere this skill says Sol, read Opus.

- **In T3 Code:** call `orchestrator_capabilities` and pick the latest Sol;
  never hardcode a model ID. Start every reviewer with `delegate_task`
  (`role: "review"`, `mode: "async"`), with a new `clientRequestId` for each
  reviewer, and save its `taskId`. Never review through `t3_thread_send`,
  `create_threads`, or `t3_thread_launch`.
- **Outside T3 Code:** use a native Sol subagent and keep its ID.
- If no route runs Sol, report the blocker. Never substitute another model.

Reviewers never start subagents. While a review runs, leave the scoped files
alone and wait for every notice; never poll. A timeout, error, or missing reply
is not approval: cancel the reviewer, confirm it stopped, and restart it with
the ledger.

## Budget

- Up to 3 rounds (up to 5 for security, auth, permissions, data loss, or
  concurrency, or if the user asks).
- Stop early if a round only has nits, or if your edits are only docs,
  comments, formatting, or deleting redundant tests.
- One loop reviewer a round. Round 1 also runs one code review: two more Sol
  reviewers, Standards and Spec (see "Round 1 code review").
- Keep a ledger of every finding: id, severity, and outcome.

## 1. Scope

Check `git status --short` and keep unrelated changes out of scope (stop and
ask if they overlap). Find the base commit (`git merge-base HEAD
origin/<base-branch>` after `git fetch origin`, or `HEAD` for uncommitted work
only). Run the relevant checks before sending for review.

## 2. Review brief

Send this brief in round 1 (T3 children get no history):

```
Review only. Do not edit, commit, push, comment on PRs, or start subagents.
Repo: <abs path>
Base: <sha> (diff with `git diff <base> [-- <paths>]`, plus untracked files in `git status --short`)
Intent: <1-2 sentences>
Out of scope: <scope>
Checks: <results; note missing or pre-failing>

Read surrounding code. Find real bugs, broken callers, or mismatches with intent.
Skip style unless it hides a bug. Favor the smallest change.
Flag unneeded code, guards, or low-value tests (say whether to delete, trim, or fold).
Do not ask for tests on rare edge cases, UI polish, or nits. Only ask for a test if you name the realistic regression and why existing checks miss it.

Severity: blocker (intent is broken), should (real bug callers will hit), nit (everything else).
Reply format:
VERDICT: APPROVE or CHANGES
S1 [blocker|should|nit] <file>:<line> <issue>. Fix: <suggestion>
```

### Round 1 code review

Round 1 also starts two Sol reviewers by the route above, at the same time as
the round 1 reviewer: Standards checks the diff against the repo's documented
standards, and Spec checks it against the issue or spec. They run one time.
Later rounds check their fixes with the open ids.

The code review never asks the user. Before you start it, find:

- Spec: issue refs in `git log <base>..HEAD` or the PR body, a path the user
  named, or a spec file under `docs/`, `specs/` or `.scratch/` that matches the
  branch or the feature. Fetch the issue text. With no issue tracker, go on
  without one. With no spec, start Standards only.
- Standards: every file in the repo that says how to write code.
  `CODING_STANDARDS.md` and `CONTRIBUTING.md` are always on the list when
  they exist.

Code-review briefs, one for each axis (T3 children get no history). Both
start with:

```
Review only. Do not edit, commit, push, comment on PRs, or start subagents.
Repo: <abs path> Base: <sha> Intent: <intent> Out of scope: <scope> Checks: <results>
See: git diff <base> [-- <paths>]; git status --short (read untracked).
Commits: <git log <base>..HEAD --oneline>
```

Standards continues:

```
Standards files: <paths>
Report, per file or hunk, (a) each place the diff breaks a documented
standard: cite the file and the rule; (b) each baseline smell you see: name
it and quote the hunk. A documented standard overrides the baseline. Each
smell is a judgement call ("possible Feature Envy"). Skip what tooling
enforces.
Baseline (Fowler, Refactoring ch. 3), smell -> fix:
- Mysterious Name: a name that does not say what it does or holds -> rename it.
- Duplicated Code: the same logic in more than one hunk or file -> extract it.
- Feature Envy: a method that uses another object's data more than its own
  -> move it to that data.
- Data Clumps: the same fields or params travel together -> one type.
- Primitive Obsession: a primitive or string stands for a domain concept
  -> a small type for it.
- Repeated Switches: the same switch or if-cascade on one type in several
  places -> polymorphism, or one shared map.
- Shotgun Surgery: one change edits many files -> gather what changes
  together into one module.
- Divergent Change: one module edited for unrelated reasons -> split it.
- Speculative Generality: hooks, params or abstraction the intent does not
  need -> delete or inline it.
- Message Chains: long a.b().c().d() walks -> one method on the first object.
- Middle Man: a class or function that only delegates -> call the target.
- Refused Bequest: a subclass that ignores most of what it inherits
  -> composition.
should = real bug callers will hit, or a breach of a documented standard.
nit = rest, and each baseline smell.
Reply:
VERDICT: APPROVE or CHANGES
ST1 [should|nit] <file>:<line> <claim>. Fix: <suggestion> (stable ids)
```

Spec continues:

```
Spec: <the spec text, or its path>
Report (a) requirements the spec asks for that are missing or partial;
(b) behaviour in the diff that the spec did not ask for; (c) requirements
that look done but wrong. Quote the spec line for each.
blocker = a spec requirement missing or wrong. should = real bug callers will
hit, or behaviour the spec did not ask for. nit = rest.
Reply:
VERDICT: APPROVE or CHANGES
SP1 [blocker|should|nit] <file>:<line> <claim>. Fix: <suggestion> (stable ids)
```

## 3. Handle findings

Verify each finding and its severity yourself. Rare edge cases, other paths,
or bare "add a test" asks are nits no matter how they are labeled.

- **Agree:** Make the smallest fix (prefer deleting or narrowing code over
  adding helpers, caches, or options) and prove it works. Keep a permanent test
  only if it clears the repo's testing bar.
- **Disagree:** Reply with concrete evidence (`file:line`, test, or output).
- **Nit or out of scope:** Decline in one line and note it as a follow-up.

Update the ledger. Re-run checks and `git diff --shortstat <base>`. If the PR
grew meaningfully from review changes, stop immediately and check with the
user before doing more.

## 4. Follow-up rounds

Run another round only if a blocker or `should` is still open, or if behavior
code changed after the last review.

Send a fresh review task (or follow up the saved subagent) with the original
brief, the ledger (`fixed:` / `disagree:` / `declined:` with evidence), and the
diff since the last round. Ask the reviewer to check only open findings and
changed code, and mark each old ID as `resolved` or `still open: <reason>`.
The open IDs include the open `ST` and `SP` IDs; Standards and Spec do not run
again.

## 5. Finish

- **Approved:** The loop reviewer approves the current diff, and no blocker or
  `should` is open among the `S`, `ST`, and `SP` IDs.
- **Stuck or out of rounds:** An item stays disputed after two replies, or the
  rounds run out. Summarize both sides in 2-3 lines each and let the user
  decide. Hitting the round limit is not approval.

Do not push during the loop. Push after approval only if asked. When pushing to
a PR, add above the model blurb:

`Reviewed with sol-loop: <N> rounds with <model display name>. Verdict: approved.`

Summarize: rounds, model used, diff size before/after, what changed, declined
findings, and whether you pushed.
