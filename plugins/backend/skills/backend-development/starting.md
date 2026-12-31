# Backend Development — starting phases

The `backend-development` skill reads this file at the start of a run. Its prime directives,
ledger and hard stops apply here.

## Phase 1 — Resolve the unit of work

Work out the single task this run builds:

- **A task** (`TASK-NNNN` file or id) → that task. Task numbers restart in every feature: if
  a bare id matches task files in more than one feature, ask which. If its `domain:` is not
  `backend`, stop and say so.
- **A feature** (`FEAT-NNNN` id, its folder, or its `README.md`) → the next unblocked backend
  task in that folder: `domain: backend`; one already `in-progress` first (resume it, see
  below), otherwise `todo`; every task in its `depends_on:` is `done`; lowest number wins. If
  there is none, report why — all backend tasks done, blocked by which tasks, or the feature
  has no task files yet — and stop.
- **Any other file** (a Gherkin `.feature`, a requirements document) or **free text** → the
  work it describes is the unit. If it plainly describes several independent changes, say so
  and ask which to build first.
- **Nothing** → ask what to develop.

**Built elsewhere?** Task status is read from the current checkout, which lags behind
unmerged work. Before building a task, check that no open pull request from another branch
already carries it (`gh pr list --state open --search "<FEAT-NNNN> <TASK-NNNN>"`; skip the
check if `gh` is unavailable). If one does, stop and say which.

**Resuming an `in-progress` task.** Find the commit that set it in progress
(`git log -S'status: in-progress' -- <task file>`). If no such commit is on the current
branch, the task is being built elsewhere: stop and say so. Otherwise this run's `BASE` is
that commit's parent, so the review covers the earlier work too, and the ledger starts from
the earlier run's record — its ledger file if it is still there, else the open issues and
pending decisions in the branch's pull request body.

Then read what governs the work: the task, the parent feature's Design and Edge cases
sections, the ADRs in `adrs:`, the spec criteria the task cites, `docs/features/CLAUDE.md` if
present, and the project's `CLAUDE.md` files nearest the code. State back in one line what you
are about to build and where it came from.

Ask before building only when an ambiguity would change what gets built — a contract shape, a
data model, the outcome of a business rule. Otherwise take the conservative reading, proceed,
and record the assumption as a pending decision.

## Phase 2 — Baseline

1. **Branch.** If the current branch is the repository's default branch, create a working
   branch — a pull request cannot come from the default branch. Follow the project's branch
   naming; failing that, `feat/<kebab-summary>`. On any other branch, stay where you are.
2. **Working tree.** `git status --porcelain` should be empty. If it is not:
   - the feature or task documents this run builds from → commit them as their own commit;
   - a started implementation of this task → ask whether to commit it as the starting point;
   - anything else → stop until the user has committed or stashed it.
3. **`BASE`.** Record the current `HEAD` commit (for a resumed task, the commit found in
   Phase 1). `BASE..HEAD` is this run's change set; it scopes both the review and the
   refactoring.
4. **Verification.** Find the project's local verification commands (tests, linter, type
   checker, architecture/boundary tests) and run them for a **known-green baseline**. Red →
   hard stop 1.
5. **Ledger.** Create it as the skill's Run ledger section describes, or open the one being
   resumed, and record the unit, the branch, `BASE`, and the verification commands.

Then continue with Phase 3 in the skill.
