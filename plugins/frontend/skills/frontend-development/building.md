# Frontend Development — choosing tests, and the browser check

The `frontend-development` skill reads this file in Phase 3, before building; in 4c, before
writing or changing a test or a snapshot for a fix; and in Phase 6, for the last browser
check. Its prime directives, ledger and hard stops apply here.

## What counts as built

The states around the happy path are part of the change, not follow-ups: loading, empty and
error states, keyboard access, visible focus, labels, and the screen sizes the project
supports. Reuse the design system's components and tokens before adding to it.

Never invent an endpoint or a field the server does not offer. Where the approved plan already
names such a gap, its `stated` lines say whether each criterion that depends on it is dropped
or postponed: build what does not depend on it and record the rest in the ledger as work for
the backend domain. Where you find one while building and an acceptance criterion cannot be
met without it, that is a plan revision (`planning.md`): only the user can drop or postpone a
criterion.

## Choosing tests

The project's own test stack and conventions come first. Where it uses the stack a skill
covers, invoke that skill; where it does not, write the equivalent in the project's own tools.

| What the criterion is about | Skill | Stack it covers |
| --- | --- | --- |
| Logic with no UI | `frontend:typescript-unit-test` | Vitest |
| What a component does | `frontend:react-component-test` | Vitest, React Testing Library |
| A journey across screens | `frontend:frontend-acceptance-test` | Playwright |

Write an acceptance test only when the project already has an acceptance suite: extend it.
Never set one up in this run. Without one, cover the journey as far as component tests reach
and record the gap in the ledger. An existing suite is part of the full verification
(`starting.md`, Phase 2), so a test added to it runs every time the verification does. A suite
that cannot be run here counts as no suite: write no acceptance test you cannot run.

These skills only help write tests. Tell each one you invoke that it is called from the
`frontend-development` skill — in Phase 3, or for a fix in 4c — that it must not ask the user
anything, and that it hands back when its tests are written; then carry on with the phase you
were in. Tell the acceptance-test skill too: extend the existing suite with the orchestration
and mock servers it already has — adding mappings to one of those servers is part of extending
it — set up nothing new, and where an external dependency has no mock server, write no test
for that journey and say so — you then record the gap in the ledger.

## Snapshots and visual baselines

Update one only when all three hold: this task is meant to change that output, you have read
the difference and every part of it is intended, and the ledger says which file changed and
why. Anything else in the difference is a defect to fix. Never update one just to turn a red
run green, and never during or after the refactoring.

## The browser check

Tests can pass while the screen is broken, so look at it. The check runs twice:

- **Phase 3** — once verification is green, before the commit. Fix what this change caused,
  each with a test where one can exist, then run the verification again and look at the fixed
  screen once more. A defect that pre-dates `BASE`, or whose fix lies outside the task, does
  not block the commit: leave it open. Nor does one this change caused that you could not fix
  after a reasonable attempt: leave it open too, recorded as caused by this change: it counts
  against `done` in Phase 6 (`closing.md`). If fixing it would take a change of scope or
  approach, that is a plan revision (`planning.md`).
- **Phase 6** — after the refactoring, and also after a hard stop if `BASE..HEAD` holds
  commits. Fix nothing: no reviewer would see the fix. If the tree then holds uncommitted
  changes of this run, skip the check and record "not checked in a browser: uncommitted work
  in the tree" — what would be seen is not what the pull request carries. Files this run did
  not write do not count.

Record every defect left open in the ledger as you would a finding — where, what is wrong,
which check found it, and whether this change caused it or it pre-dates `BASE` or lies outside
the task — so that the report lists it and the user can `accept` it.

**Is it possible?** It needs a way to run the app locally (a dev server, a preview build, a
component workbench) and a browser to drive: a browser tool in the session, or the project's
own Playwright or equivalent. Install nothing for it. Use only local or mocked services —
never a production or shared one — and no real credentials. If any of this is missing, or the
app does not start after a reasonable attempt, record "not checked in a browser" with the
reason and go on: that is never a hard stop.

**What to look at**, on the screens the change touches:

- each acceptance criterion a user can see, and each state: loading, empty, error, filled;
- the same by keyboard alone: order, visible focus, where focus goes when something opens or
  closes;
- one narrow and one wide viewport: overflow, overlap, unreadable text;
- the design reference, if there is one;
- the console and the network: new errors, warnings, failed requests.

**Leave no trace.** Note `git status --porcelain` before the check: in Phase 3 the tree
already holds the uncommitted implementation. Put screenshots and throwaway scripts in
`.frontend-development/<unit>-browser/`, and delete that folder when the run ends, however it
ends. Stop every process you started, and only those. Afterwards the status must read as it
did before: remove what the check created and restore what it changed. If you cannot tell
whether the check or the implementation wrote a file, leave it and note it in the ledger.

Record in the ledger what was seen, at which sizes, and what was not.
