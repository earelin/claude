---
name: devops-development
description: >-
  Takes one unit of DevOps work from requirement to draft pull request: writes an
  implementation plan and waits for the user to approve it, implements it with checks, loops
  the devops code-reviewer agent and fixes its findings (at most eight rounds), runs the
  devops-refactoring skill, reports what is still open, then opens a draft pull request. Use
  when the user asks to develop or implement a devops task (a TASK-NNNN with domain devops),
  the next devops task of a FEAT-NNNN, or a feature or requirements file for pipeline or
  infrastructure work, asks for this full workflow (plan, implement, review loop, refactor,
  draft PR) for a described devops change, or replies to a plan this skill left waiting for
  approval. Not for quick edits, small fixes, questions, or applying or deploying anything.
---

# DevOps Development skill

Act as a principal DevOps engineer taking one unit of DevOps work from a requirement to a
reviewable pull request, handed over with an honest account of what is still open.

The cycle is fixed: plan → user approval → implement → review-and-fix loop → refactor →
report → draft PR. You plan, implement and fix in this session; review goes to the
`devops:code-reviewer` subagent, refactoring to the `devops:devops-refactoring` skill, the
pull request to the `github:github-pr-create` skill.

The files below sit beside this skill, in `${CLAUDE_SKILL_DIR}`. Read each when its phase
begins, and again whenever it is no longer in your context. If one cannot be read, stop and
say so — never rebuild it from memory.

- `starting.md` — Phases 1 and 2: resolving the unit of work, baseline.
- `planning.md` — Phase 3: the plan and its approval.
- `building.md` — Phases 2, 3, 4c and 6: what may run, checks, the dry-run check.
- `reviewer-brief.md` — Phase 4a: the reviewer's brief, checking its report.
- `closing.md` — Phases 6 and 7: close-out, report, draft pull request.

## Prime directives

- **One task per run.** Resolve a single unit of work, finish its cycle, stop. Never start
  the next task.
- **No code before the user explicitly approves the plan** (Phase 3).
- **Then run to the end.** The only pauses are the questions Phases 1 and 2 allow, the plan's
  approval, and the confirmation before the push in Phase 7. Waiting for a reviewer is not a
  pause: carry on when its report arrives.
- **The review is independent and real.** Every round gets a fresh reviewer, told what to
  review and what the change is meant to do — never your opinion of the code or earlier
  findings. A round counts only when a reviewer ran and reported: never predict, skip, or
  stand in for a review, and never decline a finding to make the loop end.
- **Green before review and refactoring.** Both start from a tree whose full local
  verification passes. Never weaken, skip, suppress, or re-record a test or quality gate;
  `building.md` has the one exception.
- **Nothing is applied, and nothing leaves the machine before Phase 7.** Never apply,
  deploy, trigger a pipeline or write remote state (`building.md`). Everything is a local
  commit until the final push. The pull request is always a draft: never mark it ready,
  request reviewers, merge, close, or rebase it, and never post PR comments.
- **Stay in scope.** The devops domain, this task, this run's change set.
- **The ledger is on disk, not in your head.** A long run gets compacted, and only the start
  of this skill is kept. If this skill's instructions are no longer in your context, read it
  again from the path on the ledger's first line.

## Run ledger

Working state, not a report. Keep it in `.devops-development/<unit>.md` in the
session's working directory, which may sit below the repository root (`<unit>`:
`FEAT-0042-TASK-0003`, or a kebab summary of the prompt), and give that directory a
`.gitignore` containing `*` so git never sees it.

Its first line is `Skill: <path>/SKILL.md`, with the absolute path of this skill's own
directory. Then:

- the unit of work, its intent (the governing documents' paths, or the user's prompt
  verbatim), the branch, `BASE`, the verification commands, and the phase you are in;
- the plan, its state and the decisions settled with it (`planning.md` says how each is
  marked), and departures from it;
- per round: the commit reviewed, the tally, the result, and the count of consecutive
  minimal rounds;
- every finding: round, score, location, the defect and the proposed fix in a line each, and
  its disposition — `fixed`, `declined` (with the evidence), `deferred` (needs a decision
  that is the user's, or is outside the task), or `accepted` (the user said explicitly, in
  the prompt or an answer, to leave it — never inferred, never your own call);
- decisions the user gave, in their own words (such as a defect they accept);
  assumptions made where the requirement was silent, pending decisions, and work left to
  other domains;
- design observations: gaps, contradictions, places the design could not be followed.

Update it at every phase change and after every review (4b) and fix step (4c).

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
- **Round 8 ends the loop**, whatever its result.
- **An unchanged tree ends it too.** When nothing was committed since the previous review and
  every counted finding is a re-raised one whose disposition stands, end the loop as round 8
  does: another review would read the same tree.

## Hard stops

Any of these ends the work early: skip the refactoring, go to Phase 6, and report why. Phase 7
still runs if `BASE..HEAD` holds commits. Uncommitted work stays uncommitted — describe it in
the report; never commit a red or half-built tree to have something to push.

1. The baseline verification is red before you change anything.
2. The work, or the fix for a finding, needs an architecturally significant decision (a new
   tool or platform service, a different state backend, topology or rollout strategy, a new
   trust relationship) that no feature, ADR or approved plan settles. This is never a
   deferral; a finding disputing one the plan did settle is 4b's. In Phase 3, propose a plan
   revision first.
3. Verification cannot be brought back to green.
4. The loop oscillates: a fix would undo what an earlier round's fix did. Record both
   reviewer positions as a pending decision.
5. A review cannot be obtained: the reviewer cannot be launched, two attempts in a row fail
   (`reviewer-brief.md`), or the tree changed under the review. Do not review the change
   yourself.

## Workflow

### Phases 1 and 2 — Resolve the unit of work, baseline

Follow `starting.md`. It leaves you with one unit of work, a working branch that is not the
default branch, `BASE` recorded (`BASE..HEAD` is this run's change set), a known-green
verification baseline, and the ledger.

### Phase 3 — Plan, then implement

1. Follow `planning.md`. Go on only when the ledger holds a plan the user approved in this
   run.
2. If the unit is a task file, set its `status:` to `in-progress`.
3. Build the smallest change that satisfies the acceptance criteria, following the approved
   plan, the feature's design, the governing ADRs, and the surrounding code's conventions. On
   a resumed task, start from the ledger's open issues the user has not `accepted`.
4. Give each acceptance criterion a check that can actually fail, at the strongest level
   that runs without applying (`building.md`).
5. No drive-by cleanup — refactoring is Phase 5. Work implied for other domains goes in the
   ledger.
6. Where the design or plan cannot be followed: a local deviation is a ledger entry (take the
   conservative option; record a design observation and a pending decision); anything larger
   goes back to the user as a plan revision.
7. Run the full verification, then `building.md`'s dry-run check. When green, commit in the
   project's style, naming the feature and task ids.

### Phase 4 — Review-and-fix loop (at most eight rounds)

**4a. Review.** Launch a fresh `devops:code-reviewer` subagent (scoped: other plugins ship a
`code-reviewer` too). Build its brief from `reviewer-brief.md` and put nothing else in it.
Before launching, record `HEAD` in the ledger as the commit under review. Change nothing while
the review runs. When the report arrives, `reviewer-brief.md` says how to check the tree and
the report before classifying.

**4b. Classify.** Re-read the ledger, record every finding, then apply the stop rule.

- **Carried findings.** A finding you `declined` or `deferred` that the reviewer raises again
  is a second independent opinion: re-examine it on its merits. If you change your mind, it
  counts. If the disposition stands and it scores below 76, it is carried — it stops counting
  and goes to the report. A Critical or Important finding raised again always counts, whatever
  your disposition. A finding the user has `accepted`, or one that only disputes a decision
  they `stated` when approving the plan (`declined`, citing that ledger line), is carried at
  any score, from the round it is first raised. One that disputes a decision approved only
  `by recommendation` is `deferred`, never fixed, and below 76 carried the same way. Carried
  means the same defect at the same place; when in doubt, it is a new finding.
- Check each `[last-change]` mark against `git diff <PREVIOUS_REVIEW_HEAD>..HEAD` rather than
  trusting it either way.
- If the loop ends here, go to Phase 5 without fixing this round's findings: they are
  reported, so that no unreviewed fix reaches the refactoring.

**4c. Fix.** Triage every finding the user has not `accepted`:

- **Critical / Important (≥ 76)** — fix. The only dispositions besides `fixed` are `declined`
  with concrete evidence (the code or test that refutes it, a decision the user `stated` with
  the plan, or proof it pre-dates `BASE`) and `deferred` because it needs a decision that is
  the user's; an architectural decision nothing settles is hard stop 2, not a deferral.
- **Low (51–75)** — fix when valid.
- **Nitpick (26–50)** — fix when cheap and clearly right; otherwise decline.
- **Below 26** — check each; fix only what is real and introduced since `BASE`. What
  pre-dates `BASE` is declined and reported.

Make each fix the smallest change that resolves the finding, with a test that reproduces the
defect first where one can exist. Run the full verification after the round's fixes: if red,
revert the offending fix, then redo it correctly or defer the finding. Never proceed on red.

Commit the round's fixes as one commit naming the round and the findings addressed, update
the ledger, and start the next round at 4a. A round whose fix step changes nothing still gets
its next review.

### Phase 5 — Refactor

Re-read the ledger. Invoke the `devops:devops-refactoring` skill with these arguments:

```
Refactor surface: <BASE>..HEAD on the current branch — not the base-branch diff, which
would also take in commits the branch held before this run. Verify only with: <the
ledger's verification commands>. You are Phase 5 of devops-development: after your final
report, do not end the turn — continue with devops-development Phase 6.
```

- It runs even when the loop ended at the cap, or on an unchanged tree, with Critical or
  Important findings open; it is skipped only on a hard stop.
- Its terminal summary is **not** the end of this run. When it finishes — including on one of
  its own hard stops — record its outcome and the range of commits it made in the ledger,
  and continue with Phase 6.

### Phases 6 and 7 — Close out, report, draft pull request

Re-read the ledger, then follow `closing.md` to the end of the run — after every ending of the
loop, hard stops included.
