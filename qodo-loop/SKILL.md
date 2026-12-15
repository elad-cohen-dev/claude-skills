---
name: qodo-loop
description: Take a pull request to zero open Qodo findings in a loop — wait for Qodo's review of the head commit, then close every open finding by fixing it in code (commit, push, wait for the re-review) or by deferring it in Qodo with a reason, until the head's review is clean. TRIGGER on "/qodo-loop <pr>", "qodo loop", "close the qodo findings", "get qodo clean on this PR", "resolve qodo's review in a loop". Accepts a PR URL, a PR number (current repo), or nothing (the current branch's PR).
---

# qodo-loop

Take one pull request to a Qodo review of its head commit with **no open finding**. Every finding ends one of two
ways: **fixed in code** (Qodo's re-review of the new head closes it) or **deferred** in Qodo with a reason, which
strikes its PR comment through and shows the reason in Qodo's summary on GitHub.

## 0. The PR

The argument is a PR URL, a PR number in the current repository, or nothing (the PR of the current branch):

```bash
gh pr view <arg> --json url,number,headRefName,headRefOid,baseRefName,state,isDraft
```

Stop if it is not `OPEN`. A draft is not reviewed by Qodo: say so and stop, unless the user wants it marked ready. Work
in a checkout of `headRefName`, synced with origin (`git fetch origin && git status`); with uncommitted changes, stop
and ask. Read the repo's `CLAUDE.md` / `AGENTS.md` for its test and commit rules; commits follow the
`pr-commit-template` skill (`fix: [IVX-<n>] Qodo: <what>`).

## 1. The Qodo commands

Command names differ between Qodo CLI versions, so look them up instead of guessing:

```bash
qodo tools --refresh --json
```

From its `tools` list take the `command` of the tool whose `name` is `get-pr-review-findings` (FINDINGS) and of
`pr-review-dismiss` (DISMISS); each tool's `parameters` give its flags (snake_case → `--kebab-case`; a boolean is a
bare flag, an array is comma-separated; `<command> --help` shows them). For example
`qodo pr-review-session get-pr-review-findings --pr-url <url> --json` on a 0.1 CLI, `qodo pr-review-session findings`
on 1.0. No CLI, no login, or no such tool: say so and stop.

## 2. Wait for the head's review

Poll FINDINGS (`--pr-url <url> --json`) until `review_session.commit_sha` is the PR's current `headRefOid` and
`review_session.status` is `completed`: every 60 s, at most 15 minutes. Run the poll as one background Bash loop that
exits when the review is there (never a foreground `sleep`), and wait for its notification. Re-read `headRefOid` with
`gh pr view` first: a push changes it.

No review of the head after 15 minutes: tell the user and ask whether to request one (a PR comment `/agentic_review`
is posted only on their yes) or stop.

## 3. Sort the findings

A finding is **open** when its `attribution_status` is `pending`, `partial_implementation`, `not_implemented` or
`focus_areas_edited`. Every other status (`full_implementation`, `implemented`, `dismissed`, `outdated`,
`detected_after_merge`, …) is closed. No open finding: go to 6.

For the open ones, read the details: FINDINGS with `--extended` (a bare flag) gives each finding's location, code, evidence and
description. Decide each one:

- **Fix** — the default. The finding is real and within the PR's scope.
- **Defer** — real, but outside this PR's agreed scope (it belongs in another ticket), or wrong (`false_positive`, with
  the evidence). An `action_required` finding is never deferred without the user saying so.

Never `rejected` or `intentional` as a quiet way out, and never `mark-implemented`: only Qodo's re-review says a fix
holds.

## 4. Fix

Make the change the finding asks for, the smallest that answers it, in the repo's conventions. Run the tests and checks
that cover the files you touched (the repo's `AGENTS.md` says how); a failure is fixed before committing. One commit
for the round's fixes (`fix: [IVX-<n>] Qodo: <what>`), then `git push` (never force). Fixes and deferrals of one
round go together: do 5 before pushing if there are deferrals.

## 5. Defer

Deferring is written on the PR for everyone to see, so show the user the list first — each finding's title, `deferred`
or `false_positive`, and the explanation (for `deferred`, where it belongs: a ticket key when there is one) — and
dismiss only what they approve. Then one call for the whole round:

```bash
<DISMISS> --finding-ids <id>,<id>,… --reason deferred|false_positive --explanation "<why>" --json
```

The answer gives each id's outcome; one that is not closed goes back to 3.

## 6. Loop and finish

After a push, go back to 2 (the new head needs its own review; a fix can raise a new finding). Without a push (only
deferrals), re-read FINDINGS once and go back to 3. At most 5 rounds; past that, stop and report what is still open.

Done when the head's review is `completed` with no open finding. Report: the PR URL, the head commit, the rounds, each
finding with how it ended (fixed in `<sha>`, deferred: `<reason>`, false positive: `<reason>`), and anything still
open with why.
