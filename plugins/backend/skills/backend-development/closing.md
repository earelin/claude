# Backend Development — closing phases

The `backend-development` skill reads this file at the start of Phase 6. Its prime
directives, ledger, stop rule and hard stops still apply here.

## Phase 6 — Close out and report

Re-read the ledger. Run the full verification once more. Re-locate every open finding against
`HEAD` — the refactoring may have moved the code.

A finding is **open** when it was raised in the final round (those are never fixed) or is
`deferred`. If the unit is a task file, set its `status:` to `done` only when every
acceptance criterion is met, verification is green, and no open finding scores ≥ 76;
otherwise leave its status alone. Commit the status change, if any.

Then print the report **as a summary in the terminal**, not to a file. A section with nothing
in it says "None", so the reader can tell "nothing to report" from "not checked".

1. **Outcome** — the unit of work, the `BASE..HEAD` range and its commits, and each
   acceptance criterion with the test or code that evidences it (or that it is unmet).
2. **Review loop** — per round: findings by severity; how many fixed, declined, deferred; the
   result. Then why the loop ended.
3. **Refactoring** — passes, termination reason, and the range of commits it made, stated as
   not reviewed. Do not repeat its report.
4. **Open issues** — a red verification first, if any; every finding not `fixed`, with score
   and location (the final round's, the deferred, the declined with their evidence); unmet
   acceptance criteria; work left to other domains.
5. **Pending decisions** — each with its options, what you assumed meanwhile, and what
   changes if it is decided the other way.
6. **Observations on the design** — gaps and contradictions in the feature, task, spec, or
   ADRs; where what was built diverges from what was designed; decisions with no ADR.
7. **Observations on the implementation** — trade-offs taken, known limitations, thin test
   coverage, debt left behind, recommended follow-ups.
8. **Next** — the next unblocked task of the feature, and where the next run must start: on
   this branch (it stacks on this pull request) or from the default branch once this one has
   merged.

## Phase 7 — Draft pull request (last step)

Runs whenever this run produced commits — after the cap, after a hard stop, and when
verification ended red. Skip it when nothing was committed.

Re-read the ledger and build this run's pull request text from the Phase 6 report: what was
built, with links to the task and feature documents; acceptance criteria and their evidence;
how the review loop ended; open issues; pending decisions; observations. If the branch holds
commits before `BASE` that are not on the base branch (`git log <base-branch>..<BASE>`), list
them as not covered by this run's review.

Before anything is pushed, show what will go out and wait for confirmation — a pull request
is outward-facing:

1. **The branch already has an open pull request** (check with `gh pr view`) → show the
   commits to push and the section you will append to its body. On confirmation, push, then
   update the body (`gh pr edit --body-file -` with the existing body plus the new section).
   If it is not a draft, say so and leave that alone. Never open a second pull request.
2. **Otherwise** → show the title (the unit of work, in the project's commit/PR style) and
   the body. On confirmation, use the `github:github-pr-create` skill to push and open the
   pull request with `--draft`, passing the body on stdin (`--body-file -`).
3. **No pull request** — nobody can be asked (a non-interactive run), the user declines,
   there is no remote, or `gh` is not authenticated → push nothing. Say the pull request was
   not created and why, and leave the branch ready.

Finally, delete the ledger file — unless the unit is a task left `in-progress`: keep it for
the run that resumes it. End the run with the pull request URL.
