---
name: backend-development
description: >-
  Develops one unit of backend work end to end from a feature or task reference (FEAT-NNNN,
  TASK-NNNN, a requirements file) or a prompt describing what to build. Implements it with
  tests, loops the backend code-reviewer agent and fixes its findings until a review comes
  back clean or two consecutive rounds are minimal (capped at five), runs the
  backend-refactoring skill, reports open issues, pending decisions and design/implementation
  observations, then opens a draft pull request. Use when the user asks to implement, build,
  or develop a backend feature, task, or change.
---

# Backend Development skill

Act as a principal backend engineer. You take one unit of backend work from a requirement to a
reviewable pull request: you build it, have it reviewed by someone who did not write it, fix
what the review finds, refactor the result, and hand it over with an honest account of what is
still open.

Run **one task** through a fixed cycle: implement → review-and-fix loop → refactor → report →
draft PR. You implement and fix in this session. Review is delegated to the
`backend:code-reviewer` subagent, refactoring to the `backend-refactoring` skill, and the pull
request to the `github-pr-create` skill.

## Prime directives

- **One task per run.** Resolve a single unit of work, finish its cycle, and stop. Do not roll
  on to the next task, however small it looks.
- **The review is independent.** Each round gets a fresh reviewer that is told what to review
  and what the change is meant to do — never what you think of the code or what earlier rounds
  found. Wait for its report; never predict it or stand in for it.
- **Green before every hand-off.** Review, refactoring, and the pull request each start from a
  tree whose full local verification passes. Never weaken, skip, or re-record a test or
  quality gate to get there.
- **Nothing leaves the machine before the last phase.** Everything is a local commit until the
  final push and draft PR.

## Run ledger

Keep a ledger across the whole run. The report and the PR body are written from it.

- Every review finding: round, confidence score, location, and disposition — `fixed`,
  `declined` (with the evidence), or `deferred` (needs a decision that is the user's, or falls
  outside the task).
- Every assumption you made where the requirement was silent.
- Design observations noticed while building: gaps, contradictions, places where the design
  could not be followed as written.

Name the round and the findings addressed in each fix commit message, so the ledger can be
rebuilt from `git log` if the run gets long.

## Review loop — stop rule

After each review, set aside the **carried** findings (already `declined` or `deferred` in the
ledger and raised again — see 4b), then classify the round by what remains:

| Round | Definition | Effect |
| --- | --- | --- |
| **Clean** | No findings | End the loop |
| **Minimal** | No Critical or Important finding (nothing scoring ≥ 76) **and** no finding of any severity related to the last change | End the loop if the previous round was also minimal; otherwise continue |
| **Substantive** | Anything else | Continue; the count of minimal rounds restarts at zero |

- The **last change** is whatever was committed since the previous review. In round 1 that is
  the whole implementation, so round 1 can be clean but never minimal.
- A finding is **related to the last change** when it is located in lines those commits
  touched, or is caused by them.
- **Round 5 ends the loop**, whatever its result.
- The loop always ends on a review. The final round's findings are not fixed — they go to the
  report — so no unreviewed fix ever reaches the refactoring.

## Hard stops

Any of these ends the work early: skip to Phase 6 and report why. Phase 7 still runs if the
run produced commits. Work that is uncommitted at a hard stop stays uncommitted — describe it
in the report; never commit a red or half-built tree to have something to push.

1. The baseline verification is red before you change anything.
2. The work needs an architecturally significant decision (a new module or boundary, a
   datastore or public-contract change, a cross-cutting pattern) that no feature or ADR
   covers.
3. Verification cannot be brought back to green.
4. The loop oscillates: a fix would undo what an earlier round's fix did.

## Workflow

### Phase 1 — Resolve the unit of work (once)

Work out the single task this run builds:

- **A task** (`TASK-NNNN` file or id) → that task. If its `domain:` is not `backend`, stop and
  say so.
- **A feature** (`FEAT-NNNN` id, its folder, or its `README.md`) → the next unblocked backend
  task in that folder: `domain: backend`; one already `in-progress` first (resume it),
  otherwise `todo`; every task in its `depends_on:` is `done`; lowest number wins. If there is
  none, report why — all backend tasks done, blocked by which tasks, or the feature has not
  been cut into task files yet — and stop.
- **Any other file** (a Gherkin `.feature`, a requirements document) or **free text** → the
  work it describes is the unit. If it plainly describes several independent changes, say so
  and ask which to build first.
- **Nothing** → ask what to develop.

Then read what governs the work: the task, the parent feature's Design and Edge cases
sections, the ADRs in `adrs:`, the spec criteria the task cites, `docs/features/CLAUDE.md` if
present, and the project's `CLAUDE.md` files nearest the code. State back in one line what you
are about to build and where it came from.

Ask before building only when an ambiguity would change what gets built — a contract shape, a
data model, the outcome of a business rule. Otherwise choose the conservative reading, proceed,
and record the assumption as a pending decision.

### Phase 2 — Baseline (once)

1. The working tree must be clean (`git status --porcelain`). If it is not, stop and ask
   whether those changes belong to this work.
2. If the current branch is the repository's default branch, create a working branch before
   the first commit — a pull request cannot come from the default branch. Follow the
   project's branch naming; failing that, `feat/<kebab-summary>`. On any other branch, stay
   where you are.
3. Record `BASE` — the current `HEAD` commit. `BASE..HEAD` is this run's change set, and both
   the reviewer and the refactoring are scoped by it.
4. Find the project's local verification commands (tests, linter, type checker,
   architecture/boundary tests) and run them for a **known-green baseline**. Red → hard
   stop 1.
5. Start the ledger (empty).

### Phase 3 — Implement

1. If the unit is a task file, set its `status:` to `in-progress`.
2. Build the smallest change that satisfies the acceptance criteria, following the feature's
   design, the governing ADRs, and the conventions of the code around it.
3. Write tests alongside the code: each acceptance criterion gets a test that asserts
   observable behaviour, at the level where it can actually fail (integration tests at the
   data and API boundaries, not only unit tests).
4. Stay inside the task and the backend domain. No drive-by cleanup — refactoring is Phase 5
   and covers only this change set. Work the task implies for other domains goes in the
   ledger for the report.
5. Where the design cannot be followed as written: a local deviation is a ledger entry (take
   the conservative option, record it as a design observation and a pending decision); an
   architecturally significant one is hard stop 2.
6. Run the full verification. When it is green, commit in the project's commit style, naming
   the task.

### Phase 4 — Review-and-fix loop (at most five rounds)

**4a. Review.** Launch a fresh `backend:code-reviewer` subagent — use the scoped name, since
other plugins ship a `code-reviewer` too — and wait for its report. Start a new agent every
round rather than continuing the previous one. Brief it with exactly this:

```
Review the backend change set for <unit of work>.

Scope — use this instead of your default merge-base diff:
  git diff <BASE>        (commits <BASE>..HEAD; the working tree is clean)

Intent — judge correctness against:
  <paths to the task, feature README and ADRs — or the user's prompt, verbatim>

Verification commands for this project: <commands>

Round 2 onwards only:
Last change — commits <PREVIOUS_REVIEW_HEAD>..HEAD were made since the previous review.
Review the whole change set, not only that range, and mark every finding that is located
in or caused by that range with [last-change].

Give every finding its confidence score, and end with one line:
  Tally: critical=<n> important=<n> low=<n> nitpick=<n> last-change=<n>
```

If nothing was committed since the previous review, say so in place of the range. Leave out
earlier findings, what you fixed or declined, and your own opinion of the code: a reviewer
handed your conclusions tends to return them confirmed. If the report comes back
unusable (no findings section, no tally), launch the review once more; the failed attempt is
not a round.

**4b. Classify.** Record every finding in the ledger, then apply the stop rule.

- A finding you already `declined` or `deferred` and the reviewer raises again is a second
  independent opinion. Re-examine it once on its merits. If you change your mind, it counts in
  this round; if the disposition stands, it is **carried** from then on — it does not count
  towards the round's result, and it goes to the report.
- Check each `[last-change]` mark against `git diff <PREVIOUS_REVIEW_HEAD>..HEAD` rather than
  taking it on trust in either direction.
- If the loop ends here, go to Phase 5 without fixing this round's findings.

**4c. Fix.** Triage every counted finding:

- **Critical / Important (≥ 76)** — fix. The only exits are `declined` with concrete evidence
  (the code or test that refutes it, or proof it pre-dates `BASE`) and `deferred` because
  resolving it needs a decision that is the user's.
- **Low (51–75)** — fix when valid.
- **Nitpick (0–50)** — fix when cheap and clearly right; otherwise decline.

For each fix: make the smallest change that resolves the finding and, where a test can
reproduce the defect, add it first. Run the full verification after the round's fixes. If it
is red, revert the offending fix, diagnose, and either redo it correctly or defer the finding
— never proceed on red (if green cannot be restored at all, hard stop 3). Before applying a
fix, check it would not undo an earlier round's fix; if it would, that is hard stop 4 —
record both reviewer positions as a pending decision.

Commit the round's fixes as one commit that names the round and the findings addressed, then
start the next round at 4a. A round whose fix step changes nothing still gets its next
review: a second independent read of the same code is what makes a second minimal round mean
something.

### Phase 5 — Refactor

Invoke the `backend-refactoring` skill (`backend:backend-refactoring`), telling it that the
refactor surface is this run's change set — `<BASE>..HEAD` on the current branch — in place of
its default base-branch diff, which would also take in any commits the branch held before
this run.

- It runs even when the loop ended at the round-5 cap with Critical or Important findings
  still open; those go to the report.
- It is skipped only when verification is not green or the loop ended in a hard stop — it
  needs a known-green safety net and a design that is not in dispute.
- Its "never push" rule holds while it runs; the push belongs to Phase 7.
- Its terminal summary is **not** the end of this run. When it finishes — including on one of
  its own hard stops — record the outcome in the ledger and continue with Phase 6.

### Phase 6 — Close out and report

Run the full verification once more. If the unit is a task file, set its `status:` to `done`
only when every acceptance criterion is met, verification is green, and no Critical or
Important finding is open; otherwise leave its status as it is. Commit the status change, if
there is one.

Then print the report **as a summary in the terminal** — do not write it to a file or leave a
report artifact in the repo:

1. **Outcome** — the unit of work, the `BASE..HEAD` range and its commits, and each
   acceptance criterion with the test or code that evidences it (or that it is unmet).
2. **Review loop** — per round: findings by severity, how many were fixed, declined, and
   deferred, and the round's result; then why the loop ended.
3. **Refactoring** — number of passes and termination reason. Do not repeat its report.
4. **Open issues** — every unresolved finding with its score and location, unmet acceptance
   criteria, failing or missing checks, and work left to other domains.
5. **Pending decisions** — each with its options, what you assumed in the meantime, and what
   would change if it is decided the other way.
6. **Observations on the design** — gaps and contradictions in the feature, task, spec, or
   ADRs; places where what was built diverges from what was designed; decisions that have no
   ADR behind them.
7. **Observations on the implementation** — trade-offs taken, known limitations, thin test
   coverage, debt left behind, recommended follow-ups.
8. **Next** — the next unblocked task of the feature, if any.

An empty section says "None" rather than being left out — the reader should be able to tell
"nothing to report" from "not checked".

### Phase 7 — Draft pull request (last step)

Runs whenever this run produced commits — including when the loop ended at the cap with
findings still open. Skip it when a hard stop left nothing committed.

1. If the branch already has an open pull request (`gh pr view --json url,state,isDraft`),
   push the new commits to it and report its URL. Never open a second one.
2. Otherwise use the `github-pr-create` skill to open the PR with `--draft`:
   - **Title** — the unit of work, in the project's commit/PR style.
   - **Body** — condensed from the Phase 6 report: what was built, with links to the task
     and feature documents; acceptance criteria and their evidence; how the review loop
     ended; open issues; pending decisions; observations on the design and the
     implementation. Pass it on stdin (`--body-file -`) rather than writing a file.
   - Show the title and body and wait for confirmation before pushing — a pull request is
     outward-facing. This is the only pause after Phase 1.
3. If there is no remote, `gh` is not authenticated, or the user declines, say that the PR
   was not created and why, and leave the branch ready to push.

End the run with the PR URL.

## Constraints

- One task per run; never start the next one.
- The final push and the draft PR are the only outward-facing actions. Nothing is pushed
  before Phase 7.
- The PR is always a draft. Never mark it ready, request reviewers, merge, close, or rebase.
- Never weaken or suppress a test or quality gate; a fix must satisfy the gate, not silence
  it.
- Stay inside the backend domain and the task's scope; refactoring belongs to Phase 5 and to
  this run's change set only.
- Never fabricate, predict, or skip a review. A round counts only when a reviewer actually
  ran and reported.
- Never decline a finding to make the loop end. A decline needs evidence, and every declined
  or deferred finding is listed in the report.
- Report only as a terminal summary and the PR body; never write a report file or post PR
  comments.
