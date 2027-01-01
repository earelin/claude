# Backend Development — reviewer brief

The `backend-development` skill builds the brief for the `backend:code-reviewer` subagent
from this file in Phase 4a. Fill in the placeholders and send nothing else — no earlier
findings, nothing about what was fixed or declined, no opinion of the code. A reviewer handed
your conclusions tends to return them confirmed.

## Every round

```
Review the backend change set for <unit of work>.

Scope — use this instead of your default merge-base diff, and state the scope you reviewed:
  git diff <BASE>        (commits <BASE>..HEAD; the working tree is clean)

Intent — judge correctness against:
  <paths to the task, feature README and ADRs — or the user's prompt, verbatim>

Verification commands for this project: <commands>

Leave the .backend-development/ folder unread: it holds the author's working notes and is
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
