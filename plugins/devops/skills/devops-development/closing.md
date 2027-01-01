# DevOps Development — closing phases

The `devops-development` skill reads this file at the start of Phase 6. Its prime
directives, ledger, stop rule and hard stops still apply here.

## Phase 6 — Close out and report

Re-read the ledger. Run the full verification once more, then the dry-run check as
`building.md` describes for this phase. Re-locate every finding that is not `fixed` against
`HEAD` — the refactoring may have moved the code.

A finding is **unresolved** when it was raised in the final round (those are never fixed) or
is `deferred` — unless the user has `accepted` it, which only they can do (the skill's Run
ledger says what counts), or it only disputes a decision they `stated` when approving this
run's plan (4b). If the unit is a task file, set its `status:` to `done` only when all five
hold: the loop ended on a review, not on a hard stop; every acceptance criterion is met;
verification is green; no unresolved finding scores ≥ 76; and the dry-run check left open no
defect this change caused, unless the user has `accepted` it. A criterion the user dropped for
good, in a `stated` line of this run's plan, is not counted; one they postponed is unmet. A
criterion the dry-run check shows broken is not met, whatever the checks say, and accepting
the defect does not change that. One that can only be confirmed after applying is met on the
checks `building.md` gives it. A dry-run check that could not be made does not count against
the task. Otherwise leave the status alone — a change nobody reviewed is never `done`. Commit
the status change, if any.

Then print the report **as a summary in the terminal**, not to a file. A section with nothing
in it says "None", so the reader can tell "nothing to report" from "not checked".

1. **Outcome** — the unit of work, the `BASE..HEAD` range and its commits, and each acceptance
   criterion with the test or code that evidences it (or that it is unmet, or that the user
   dropped it, or postponed it and until what). Then the decisions the plan's approval
   settled, each marked `stated` or `by recommendation`, and every departure from the approved
   plan, with the reason; and the dry-run check — what was produced and against what, and
   what it shows created, changed, replaced and destroyed, or "no dry run" and why.
2. **Review loop** — per round: findings by severity; how many fixed, declined, deferred; the
   result. Then why the loop ended, and for each review attempt that failed, what stopped it:
   where that was the wait cap, name `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` as the setting to
   raise.
3. **Refactoring** — passes, termination reason, and the range of commits it made, stated as
   not reviewed. Do not repeat its report.
4. **Open issues** — a red verification first, if any; every dry-run defect still open, from
   any of the checks; every finding not `fixed`, with score and location (the final round's,
   the deferred, the declined with their evidence, and any the user accepted, marked so);
   unmet acceptance criteria; criteria to confirm after applying, each with the check to
   make; checks that could not run here, and live reads the user did not allow; work left to
   other domains.
5. **Pending decisions** — each with its options, what you assumed meanwhile, and what
   changes if it is decided the other way.
6. **Observations on the design** — gaps and contradictions in the feature, task, spec, or
   ADRs; where what was built diverges from what was designed; decisions with no ADR.
7. **Observations on the implementation** — trade-offs taken, known limitations, thin test
   coverage, lock and golden files updated and why, debt left behind, recommended follow-ups.
8. **Rollout** — what merging sets off: which pipelines run, what they apply and where; the
   operator steps, each with when it must happen; what to confirm once it is applied; and the
   way back.
9. **Next** — the next unblocked task of the feature, and where the next run must start: on
   this branch (it stacks on this pull request) or from the default branch once this one has
   merged. If the task stays `in-progress`, say what would close it — a fix, a decision, what
   a postponed criterion waits for, or the user accepting a finding or a dry-run defect (one
   that breaks a criterion needs the fix) — and that the next run of this feature resumes
   this task before any other.

## Phase 7 — Draft pull request

Runs whenever `BASE..HEAD` holds commits — after the cap, after a hard stop, and when
verification ended red. Skip it when that range is empty: a commit made before `BASE`, such
as the documents committed in Phase 2, is not this run's change set and stays local — say so
in the report.

Re-read the ledger and build this run's pull request text from the Phase 6 report: what was
built, with links to the task and feature documents; acceptance criteria and their evidence;
the dry-run check; the decisions the plan's approval settled and the departures from it; how
the review loop ended; open issues; pending decisions; the rollout; observations. Name the
feature and task ids in plain text, not only inside links, so a later run's search for them
finds this pull request. If the branch holds commits before `BASE` that are not on the base
branch as the remote has it (`git log <remote>/<base-branch>..<BASE>`), list them as not
covered by this run's review. No value from a dry run goes into the text (`building.md`).

Nothing is pushed until the user has seen what will go out and confirmed it — a pull request
is outward-facing. When you ask, in cases 2 and 3 below:

- Say first what the push sets off. A push can start pipelines: read the triggers of every
  pipeline on this branch, changed or not, and list those that this push or the draft pull
  request would start, with what each does and where. One that would apply, deploy or publish
  leads the question, in plain words. If you cannot tell what one would do, or something
  outside the repository watches it, say that.
- Ask about the push only. Never fold an acceptance into the question; a plain yes accepts
  nothing.
- If the answer accepts an unresolved finding or dry-run defect by naming it — whether or
  not it also confirms the push — mark it `accepted` in the ledger, apply Phase 6's `done`
  rule again, commit the status change, if any, and bring the text up to date. Say in the last
  message what the acceptance changed.
- An acceptance that names no finding or defect ("all of them", "the open ones") or matches no
  unresolved one marks nothing. Say so, list what is still unresolved, and ask once more
  before pushing: what would go out is not what the user thought they agreed to.
- If the push was confirmed and every acceptance in the answer was applied, push without
  asking again: the only change is the one the user just stated.
- If the user declines, push nothing and leave the branch ready. Say the pull request was
  not updated, with its URL (case 2), or not created (case 3).

Take the first case that applies:

1. **No pull request can be opened or updated** — nobody can be asked (a non-interactive
   run), there is no remote, or `gh` cannot reach the repository (`gh repo view --json url`
   fails) → push nothing. Say why — with `gh`'s own error, if that is the reason — and that
   nothing was pushed: no pull request was created or updated. Leave the branch ready.
2. **The branch already has an open pull request**
   (`gh pr view --json url,state,isDraft,body,headRefName,isCrossRepository`; a merged or
   closed one does not count) → show the commits to push and the section you will append to its
   body. On confirmation:
   - push to the pull request's own head branch:
     `git push <remote> HEAD:refs/heads/<headRefName>`, where `<remote>` is the one that holds
     that branch — for a pull request from a fork, the fork, never the base repository. Not a
     bare `git push`, which can target another branch, and not `-u`: the branch's upstream
     stays as it is;
   - if the push is refused, leave the body alone and say why;
   - otherwise update the body (`gh pr edit <url> --body-file -` with the existing body
     plus the new section); if that fails, say the commits are on the pull request and its
     body is not updated, and print the section.

   If it is not a draft, say so and leave that alone. Never open a second pull request.
3. **Otherwise** → show the title (the unit of work, in the project's commit/PR style) and
   the body. On confirmation, invoke the `github:github-pr-create` skill to push and open
   the pull request, with the arguments below and the body on stdin (`--body-file -`):

   ```
   Open a draft pull request (--draft) for the current branch, titled: <title>
   The user has already confirmed the title and body — do not ask again. Any uncommitted
   change in the tree is deliberate: leave it uncommitted. You are Phase 7 of
   devops-development: after you report the URL, do not end the turn — return to
   devops-development and close the run.
   ```

## Closing the run — the ledger and the last message

This comes after Phase 7 whichever of its cases applied, and instead of Phase 7 when it was
skipped: the run is not over until the ledger is dealt with. Delete the ledger file — unless
the unit is a task left `in-progress`, in which case keep it for the run that resumes it, with
its plan marked `spent`. Delete the unit's dry-run folder (`building.md`) either way.

Then end the run with the pull request URL, or with the reason none was opened or updated.
When nothing was pushed for any reason but the user declining, repeat the Phase 6 report in
that last message, above the reason: a non-interactive run may print only its last message,
and the report would otherwise be lost with the ledger.
