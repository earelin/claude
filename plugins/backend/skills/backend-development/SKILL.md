---
name: backend-development
description: >-
  Runs the full backend development workflow for one unit of work: implements it with tests,
  loops the backend code-reviewer agent and fixes its findings until a review is clean or two
  consecutive rounds are minimal (capped at five), runs the backend-refactoring skill, reports
  open issues, pending decisions and design/implementation observations, then opens a draft
  pull request. Use when the user asks to develop or implement a FEAT-NNNN, a TASK-NNNN, or a
  feature or requirements file, or asks for this full workflow (implement, review loop,
  refactor, draft PR) for a described backend change. Not for quick edits, small fixes, or
  questions.
---

# Backend Development skill

Act as a principal backend engineer taking one unit of backend work from a requirement to a
reviewable pull request: build it, have it reviewed by someone who did not write it, fix what
the review finds, refactor the result, and hand it over with an honest account of what is
still open.

The cycle is fixed: implement → review-and-fix loop → refactor → report → draft PR. You
implement and fix in this session; review goes to the `backend:code-reviewer` subagent,
refactoring to the `backend:backend-refactoring` skill, and the pull request to the
`github:github-pr-create` skill.

Three files beside this skill hold what is needed at one point only. Read each when its phase
begins, and again whenever its content is no longer in your context. If one cannot be read,
stop and say so — never rebuild it from this file or from memory.

- `${CLAUDE_SKILL_DIR}/starting.md` — Phases 1 and 2: resolving the unit of work, baseline.
- `${CLAUDE_SKILL_DIR}/reviewer-brief.md` — Phase 4a: the reviewer's brief.
- `${CLAUDE_SKILL_DIR}/closing.md` — Phases 6 and 7: close-out, report, draft pull request.

## Prime directives

These hold for the whole run.

- **One task per run.** Resolve a single unit of work, finish its cycle, stop. Never start
  the next task.
- **Run to the end.** Do not check in between phases or rounds. The only pauses are the
  questions Phases 1 and 2 allow and the confirmation before the push in Phase 7. Waiting
  for a reviewer is not a pause: carry on when its report arrives.
- **The review is independent and real.** Every round gets a fresh reviewer, told what to
  review and what the change is meant to do — never your opinion of the code or earlier
  findings. A round counts only when a reviewer ran and reported: never predict, skip, or
  stand in for a review, and never decline a finding to make the loop end.
- **Green before review and refactoring.** Both start from a tree whose full local
  verification passes. Never weaken, skip, suppress, or re-record a test or quality gate.
- **Nothing leaves the machine before Phase 7.** Everything is a local commit until the final
  push. The pull request is always a draft: never mark it ready, request reviewers, merge,
  close, or rebase it, and never post PR comments.
- **Stay in scope.** The backend domain, this task, this run's change set.
- **The ledger is on disk, not in your head.** A long run gets compacted, and only the start
  of this skill is kept. Re-read the ledger before classifying each round and before Phases
  5, 6 and 7. If this skill's instructions are no longer in your context, read it again from
  the path on the ledger's first line.

## Run ledger

Working state for the run, not a report. Keep it in `.backend-development/<unit>.md` in the
session's working directory, which may sit below the repository root (`<unit>`:
`FEAT-0042-TASK-0003`, or a kebab summary of the prompt), and give that directory a
`.gitignore` containing `*` so git never sees it.

Its first line is `Skill: ${CLAUDE_SKILL_DIR}/SKILL.md` (if that shows an unexpanded
variable, write this skill's base directory instead). Then:

- the unit of work, its intent (the governing documents' paths, or the user's prompt
  verbatim), the branch, `BASE`, the verification commands, and the phase you are in;
- per round: the commit reviewed, the tally, the result, and the count of consecutive
  minimal rounds;
- every finding: round, score, location, the defect and the proposed fix in a line each, and
  its disposition — `fixed`, `declined` (with the evidence), or `deferred` (needs a decision
  that is the user's, or is outside the task);
- assumptions made where the requirement was silent, pending decisions, and work left to
  other domains;
- design observations: gaps, contradictions, places the design could not be followed.

Update it at every phase change and after every review (4b) and fix step (4c). Each fix
commit message also names its round and the findings addressed.

## Review loop — stop rule

A round's **counted findings** are those whose own score is 26 or more — whatever band the
tally puts them in — minus the **carried** ones (4b). Findings below 26 are, on the reviewer's
own scale, likely false positives or pre-existing: record them, but they do not drive the
loop.

| Round | Definition | Effect |
| --- | --- | --- |
| **Clean** | No counted finding | End the loop |
| **Minimal** | No counted finding scores ≥ 76 (Critical/Important) **and** none is related to the last change | End the loop if the previous round was also minimal; otherwise continue |
| **Substantive** | Anything else | Continue; the count of minimal rounds restarts at zero |

- The **last change** is whatever was committed since the previous review. In round 1 that is
  the whole implementation, so round 1 can be clean but never minimal.
- A finding is **related to the last change** when it is located in lines those commits
  touched, or is caused by them.
- **Round 5 ends the loop**, whatever its result.
- **An unchanged tree ends it too.** When nothing was committed since the previous review and
  every counted finding is a re-raised one whose disposition stands, end the loop as round 5
  does: another review would read the same tree.
- The loop always ends on a review: the final round's findings are reported, not fixed, so no
  unreviewed fix reaches the refactoring.

## Hard stops

Any of these ends the work early: skip the refactoring, go to Phase 6, and report why. Phase 7
still runs if the run produced commits. Uncommitted work stays uncommitted — describe it in
the report; never commit a red or half-built tree to have something to push.

1. The baseline verification is red before you change anything.
2. The work, or the fix for a finding, needs an architecturally significant decision (a new
   module or boundary, a datastore or public-contract change, a cross-cutting pattern) that
   no feature or ADR covers. This is never a deferral.
3. Verification cannot be brought back to green.
4. The loop oscillates: a fix would undo what an earlier round's fix did.
5. A review cannot be obtained: the reviewer cannot be launched, two attempts in a row
   return no usable report, or a tracked file changed under the review. Do not review the
   change yourself.

## Workflow

### Phases 1 and 2 — Resolve the unit of work, baseline

Read `starting.md` and follow it. When it is done you have: one unit of work (a
`TASK-NNNN`, the next unblocked backend task of a `FEAT-NNNN`, or the work a file or prompt
describes); a working branch that is not the default branch; `BASE` recorded, with
`BASE..HEAD` as this run's change set; a known-green verification baseline; and the ledger.

### Phase 3 — Implement

1. If the unit is a task file, set its `status:` to `in-progress`.
2. Build the smallest change that satisfies the acceptance criteria, following the feature's
   design, the governing ADRs, and the surrounding code's conventions. On a resumed task,
   start from the ledger's open issues.
3. Give each acceptance criterion a test that asserts observable behaviour, at the level
   where it can actually fail — the data and API boundaries, not only units.
4. No drive-by cleanup — refactoring is Phase 5. Work implied for other domains goes in the
   ledger.
5. Where the design cannot be followed as written: a local deviation is a ledger entry (take
   the conservative option; record a design observation and a pending decision); an
   architecturally significant one is hard stop 2.
6. Run the full verification. When green, commit in the project's style, naming the feature
   and task ids.

### Phase 4 — Review-and-fix loop (at most five rounds)

**4a. Review.** Launch a fresh `backend:code-reviewer` subagent — the scoped name, since other
plugins ship a `code-reviewer` too — and a new one every round. Build its brief from
`reviewer-brief.md` and put nothing else in it: the brief gives the scope `git diff <BASE>`,
the intent, and from round 2 the range of the last change — never earlier findings or your
opinion of the code.

While the review runs — its report may arrive in a later turn — change nothing. When it
returns, check `git status --porcelain` is still empty. Never delete or commit a file you did
not write: untracked output is a ledger note; a changed tracked file means the tree is no
longer the commit reviewed — hard stop 5.

A report with scored findings but no tally is usable: count them yourself. A report stating
there are no findings is Clean. An unusable report, or one on a scope other than
`git diff <BASE>` → launch the review once more; a failed attempt is not a round. A second
failure in a row, or a reviewer that cannot be launched, is hard stop 5.

**4b. Classify.** Re-read the ledger, record every finding, then apply the stop rule.

- **Carried findings.** A finding you `declined` or `deferred` that the reviewer raises again
  is a second independent opinion: re-examine it on its merits. If you change your mind, it
  counts. If the disposition stands and it scores below 76, it is carried — it stops counting
  and goes to the report. A Critical or Important finding raised again always counts,
  whatever its disposition. Carried means the same defect at the same place; when in doubt,
  it is a new finding.
- Check each `[last-change]` mark against `git diff <PREVIOUS_REVIEW_HEAD>..HEAD` rather than
  trusting it either way.
- If the loop ends here, go to Phase 5 without fixing this round's findings.

**4c. Fix.** Triage every finding:

- **Critical / Important (≥ 76)** — fix. The only exits are `declined` with concrete evidence
  (the code or test that refutes it, or proof it pre-dates `BASE`) and `deferred` because it
  needs a decision that is the user's. A fix needing an architecturally significant decision
  is hard stop 2.
- **Low (51–75)** — fix when valid.
- **Nitpick (26–50)** — fix when cheap and clearly right; otherwise decline.
- **Below 26** — check each; fix only what is real and introduced since `BASE`. What
  pre-dates `BASE` is declined and reported.

Make each fix the smallest change that resolves the finding, with a test that reproduces the
defect first where one can exist. Run the full verification after the round's fixes: if red,
revert the offending fix, then redo it correctly or defer the finding — never proceed on red
(green cannot be restored at all → hard stop 3). A fix that would undo an earlier round's fix
is hard stop 4: record both reviewer positions as a pending decision.

Commit the round's fixes as one commit naming the round and the findings addressed, update
the ledger, and start the next round at 4a. A round whose fix step changes nothing still gets
its next review.

### Phase 5 — Refactor

Re-read the ledger. Invoke the `backend:backend-refactoring` skill with the arguments below;
they are appended to the end of its instructions, so they are the last thing it reads:

```
Refactor surface: <BASE>..HEAD on the current branch — not the base-branch diff, which
would also take in commits the branch held before this run. You are Phase 5 of
backend-development: after your final report, do not end the turn — continue with
backend-development Phase 6.
```

- It runs even when the loop ended at the cap, or on an unchanged tree, with Critical or
  Important findings open; it is skipped only on a hard stop.
- Its terminal summary is **not** the end of this run. When it finishes — including on one of
  its own hard stops — record its outcome and the range of commits it made in the ledger,
  and continue with Phase 6.

### Phases 6 and 7 — Close out, report, draft pull request

Re-read the ledger, then read `closing.md` and follow it to the end of the run. It holds the
final verification, the rule for marking a task `done`, the report (open issues, pending
decisions, observations on the design and the implementation), and the draft pull request,
which is pushed only after the user confirms its wording. These phases run after every ending
of the loop, hard stops included.
