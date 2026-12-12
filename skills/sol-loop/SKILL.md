---
name: sol-loop
description: Use when the user says "sol loop".
---

# sol-loop

This is a workflow for making your code changes more correct before (or
sometimes after) filing a pull request. tl;dr - use OpenAI's GPT Sol to review
your code in a loop.

Make the most minimal possible changes to appease the Sol reviewers. Be careful
of scope creep and don't be scared to push back.

## Budget

- Default: 3 rounds total. Round 1 is full. Later rounds check only
  changed code and open findings.
- Extend to 5 only for security, permissions, auth, data loss, or
  state/concurrency, while a blocker or should stays open with evidence. Or when
  the user asks.
- Stop early if a round returns only nits. Declined nits, comment/doc/format-only
  fixes, and deleting or trimming low-value tests need no new round.
- One reviewer a round. Round 1 adds one code review: two more Sol
  reviewers, Standards and Spec. Sol must not start subagents or reviewers.
- Keep a ledger: id, severity, outcome, usage if returned. Never guess it.

## 1. Scope

Run `git status --short`. Do not stash, discard, or include unrelated
changes. Limit review to the change paths if they separate cleanly.
Otherwise stop and ask.

Find the base after `git fetch origin`:

- PR: `gh pr view <n> --json baseRefName,headRefOid`. Check out the branch
  only if clean. Confirm `HEAD` is the PR head, or ahead only by this
  change. Base: `git merge-base HEAD origin/<baseRefName>`.
- Local: `git merge-base HEAD origin/<default-branch>`. No remote: a base
  the user names, or `HEAD` for uncommitted changes only.

The change is base to working tree in those paths, with untracked files.
Use one diff command all rounds. State intent and out-of-scope in 1-2
sentences. Run covering checks. Do not send code this change breaks. Note
missing or pre-failing checks in the brief.

## 2. Start Sol

Read `~/.agents/docs/other-models.md` first: it names the provider, model,
effort and command for each model.

If you are an OpenAI model, Sol would review code from its own model family.
Review with the latest Claude Opus at effort `high` instead, by the route that
`other-models.md` gives for Opus. Everywhere this skill says Sol, read Opus.

In T3, call `orchestrator_capabilities`. Pick the latest Sol unless the user
named a version. Do not hardcode an ID. Record provider, model, and effort
only if exposed. Use `delegate_task` every round (`role: "review"`,
`mode: "async"`). Save `taskId`. New `clientRequestId` for each reviewer.
`childThreadId` is storage, not the next target. Do not use
`t3_thread_send`, `create_threads`, or `t3_thread_launch` for review.

If T3 tools are not listed, try one direct capability call. Outside T3, use
a native Sol subagent and keep its ID. In Claude Code, use a custom subagent
only if it is set up to run Sol. If no route runs Sol, report the blocker. Do
not substitute a model.

Do not edit scoped files while review runs. Wait for every notice. Do not
poll or start a reviewer that this skill does not name. Timeout, error, or no reply is not
approval. On failure, cancel, verify stop, restart with the ledger.

Round 1 brief (T3 children get no history):

```
Review only. Do not edit, commit, push, comment on PRs, or start subagents.
Repo: <abs path> Base: <sha> Intent: <intent> Out of scope: <scope> Checks: <results>
See: git diff <base> [-- <paths>]; git status --short (read untracked).
Read surrounding code. Find bugs, broken callers, mismatch with intent.
Skip style unless it hides a bug. Hold to the smallest change. Flag code,
guards, or low-value/redundant tests the intent does not need (name the fix:
delete, trim, or fold). Do not ask for permanent tests on rare cases, UI
polish, or nits; ask for a test only when you name the realistic future
regression and why existing checks miss it. Other paths, rare cases, small
perf, extra compat: nits.
blocker = intended case wrong. should = real bug callers will hit, in intent. nit = rest.
Reply:
VERDICT: APPROVE or CHANGES
S1 [blocker|should|nit] <file>:<line> <claim>. Fix: <suggestion> (stable ids)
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
enforces. Under 400 words.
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
that look done but wrong. Quote the spec line for each. Under 400 words.
blocker = a spec requirement missing or wrong. should = real bug callers will
hit, or behaviour the spec did not ask for. nit = rest.
Reply:
VERDICT: APPROVE or CHANGES
SP1 [blocker|should|nit] <file>:<line> <claim>. Fix: <suggestion> (stable ids)
```

## 3. Answer findings

Check each finding and severity yourself. Another path, rare case, small
cost, or a bare "add a test" ask that does not clear the repo's testing bar
is a nit, whatever label it came with.

- Agree: smallest fix. Prefer delete or narrow over new lock, cache,
  helper, or option. Fix the case that happened and prove the fix (repro,
  throwaway test, or runtime check). Commit a permanent test only if it
  clears the repo's testing bar; delete throwaway repro tests after
  verifying. Never add tests to satisfy a nit or optional suggestion.
- Disagree: say why, with evidence (file:line, test, output).
- Out of scope or nit: decline in one line. List as follow-up.

Update the ledger. Re-run checks and `git diff --shortstat <base>`. If
review grew the diff, cut first. Do not agree just to end the loop.

## 4. Next round

Start one only if budget remains and a blocker or should is open, behavior code
changed, or approval does not cover the current behavior diff. Use a fresh
`delegate_task` in T3, or follow up the saved native ID. Send the round 1 brief,
the ledger (`fixed:` / `disagree:` / `declined:` + evidence), the same base
diff, and the change since last round. Tell Sol: open ids and changed code only.
Mark each old id `resolved` or `still open: <reason>`. The open ids include
the open `ST` and `SP` ids. Standards and Spec do not run again.

## 5. Stop and ship

Agreed: APPROVE on the current behavior diff, no blocker or should open,
no concern of your own. Only the loop reviewer's verdict counts.
"No blocker or should open" counts the `S`, `ST` and `SP` ids. Stuck: an item stays disputed after two replies,
or budget ends. Show both sides in 2-3 lines each. The user decides.
Budget end is not approval.

Do not push during the loop. Push after agreement only if the user asked
to push, ship, or update the PR. If you push to a PR, add above the model
blurb:

`Reviewed with sol-loop: <N> rounds with <model>. Sol verdict: approved`.

Add `on <effort>` only if verified.

Report: rounds, model, what Sol changed, diff size before/after, fixed and
declined findings with reasons, usage if exposed (else say not), pushed or not.
