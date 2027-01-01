# DevOps Development — reviewer brief

The `devops-development` skill builds the brief for the `devops:code-reviewer` subagent
from this file in Phase 4a, and follows its last section when the report arrives. Fill in the
placeholders and send nothing else — no earlier findings, nothing about what was fixed or
declined, no opinion of the code, not the implementation plan, and nothing about the dry-run
check: the change is judged against the requirement, not against your design. A reviewer
handed your conclusions tends to return them confirmed. What the user `stated` when approving
this run's plan is part of the requirement: copy those ledger lines as they stand — what was
decided, never how the code does it. A decision approved only `by recommendation` is still
yours, and a `spent` line is an earlier run's: leave both out.

## Every round

```
Review the devops change set for <unit of work>.

Scope — use this instead of your default merge-base diff, and state the scope you reviewed:
  git diff <BASE>        (commits <BASE>..HEAD; the working tree is clean)

Intent — judge correctness against:
  <paths to the task, feature README and ADRs — or the user's prompt, verbatim>

Decided by the user for this change — part of the intent, not defects:
  <the ledger's line for each decision the user stated when approving this run's plan — or "nothing">

Verification commands for this project: <the ledger's commands that read nothing live>
Run nothing that reaches a live environment, and leave the working tree as you found it.

Leave the .devops-development/ folder unread: it holds the author's working notes and is
not part of the change.

Give every finding its confidence score, and end with one line. In it, nitpick counts only
the findings scoring 26-50; those scoring below 26 go in below-26:
  Tally: critical=<n> important=<n> low=<n> nitpick=<n> below-26=<n>
```

## From round 2, add

```
Last change — commits <PREVIOUS_REVIEW_HEAD>..HEAD were made since the previous review.
Review the whole change set, not only that range, and mark every finding that is located
in or caused by that range with [last-change]. Add last-change=<n> to the tally.
```

If nothing was committed since the previous review, add this line instead:

```
No commits were made since the previous review.
```

## When the report arrives

The reviewer normally runs in the background, and its report arrives as a notification in a
later turn: until then, launch no second reviewer and put nothing in the report's place. A
non-interactive run can have the launch wait for the report instead: do so there. Background
work still running when such a run reaches its wait cap
(`CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS`) is stopped, and a review lost that way is a failed
attempt.

When it returns, check that `HEAD` is still the commit under review and
`git status --porcelain` is still empty. Never delete or commit a file you did not write:
untracked output is a ledger note; a moved `HEAD` or a changed tracked file means the tree is
no longer the one reviewed — hard stop 5.

A report with scored findings but no tally is usable: count them yourself. A report stating
there are no findings is Clean. An unusable report, one on a scope other than
`git diff <BASE>`, or a review stopped before it reported → launch the review once more; a
failed attempt is not a round. Two failed attempts in a row are hard stop 5; if the wait cap
stopped them, the Phase 6 report names that setting as the one to raise.
