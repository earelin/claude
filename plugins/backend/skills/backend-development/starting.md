# Backend Development — starting phases

The `backend-development` skill reads this file at the start of a run. Its prime directives,
ledger and hard stops apply here.

## Phase 1 — Resolve the unit of work

Work out the single task this run builds:

- **A task** (`TASK-NNNN` file or id) → that task. Task numbers restart in every feature: if
  a bare id matches task files in more than one feature, ask which. If its `domain:` is not
  `backend`, or it is already `done`, stop and say so. If a task in its `depends_on:` is not
  `done`, say which and ask whether to build it anyway. If it is `in-progress`, resume it
  (see below).
- **A feature** (`FEAT-NNNN` id, its folder, or its `README.md`) → the next unblocked backend
  task in that folder: `domain: backend`; one already `in-progress` first (resume it, see
  below), otherwise `todo`; every task in its `depends_on:` is `done`; lowest number wins. If
  there is none, report why — all backend tasks done, blocked by which tasks, or the feature
  has no task files yet — and stop.
- **Any other file** (a Gherkin `.feature`, a requirements document) or **free text** → the
  work it describes is the unit. If it plainly describes several independent changes, say so
  and ask which to build first.
- **Nothing** → ask what to develop.

**Is this checkout the place to build?** Task status is read from the current checkout, which
can lag behind the remote. Whatever the unit, take these checks in order and stop at the
first that applies. Skip one whose tool is missing (no remote, `gh` unavailable); if the
fetch fails, say so and carry on.

1. **Checkout behind.** Run `git fetch --all`, then compare the current branch with its
   upstream (`git rev-list --count HEAD..@{u}`):
   - no upstream, or a detached `HEAD` → nothing to compare;
   - a branch other than the default branch whose upstream is the default branch (a
     worktree or feature branch cut from it) → not behind, whatever the count;
   - otherwise, a count above zero → stop and say by how much: a task that reads `todo`
     here may already be merged. This includes the default branch itself, not pulled.
     Carry on only if the user says the missing commits do not matter here.

   Whatever that comparison gave — a detached `HEAD` included — stop too, for a task, if
   its file on the remote's default branch (`git show <remote>/<default-branch>:<path>`,
   `<remote>` being the one the default branch tracks — failing that, `origin` or the only
   remote; absent there → not done) already reads `done`.
2. **Branch already merged.** Look at the current branch's own pull request
   (`gh pr view --json state,url,headRefOid`; none, or a detached `HEAD` → skip). If it has
   merged, stop: name the pull request, list any commits the branch holds beyond its head
   (`git log <headRefOid>..HEAD`), and say the run must start from the updated default
   branch — work added here would end in a second pull request from a dead branch. Carry on
   only if the user says the branch is long-lived and still in use.
3. **Built elsewhere.** For a task, check that no open pull request from another branch
   already carries it (`gh pr list --state open --search "<FEAT-NNNN> <TASK-NNNN>"`). If one
   does, stop and say which.

**Resuming an `in-progress` task.** An earlier run started it. Find the commit that set it in
progress — the newest one returned by
`git log --follow -S'status: in-progress' -- <task file>` (`--follow`, because the file may
have been renamed since) — and take the first case that applies:

1. **The status change is not committed** — `git diff HEAD -- <task file>` shows the
   `status:` line changing to `in-progress`; a file shown as wholly new is not this case →
   the earlier run stopped while implementing. Phase 2 records `BASE` as for a new task and
   decides what happens to the uncommitted work.
2. **The log returns nothing** → the search found no commit on this branch: an uncommitted
   rename or new file, a rewritten history, or a `status:` line not written exactly
   `status: in-progress` (the search is literal). Stop and say which.
3. **That commit is already in the default branch** — it is an ancestor of the local default
   branch or of its remote-tracking ref (`git merge-base --is-ancestor <commit> <ref>`, once
   for each) → the earlier work has merged. Phase 2 records `BASE` as for a new task: the
   commit's parent would pull everything merged since into this run's review and
   refactoring.
4. **Otherwise** → `BASE` is that commit's parent, so the review covers the earlier work
   too.

The ledger starts from the earlier run's record: its ledger file if it is still there, else
the open issues and pending decisions in that run's pull request body. Keep the earlier
findings and their dispositions, and the defects the user accepted; a stop the user lifted in
that run is not lifted in this one. Rewrite the `Skill:` line (the path changes when the
plugin is updated). Then open a new section for this run whose heading states its rule, so
that it survives compaction — for example `## Run 2 — rounds restart at 1, own cap of five`.
Its first lines give this run's branch, `BASE` and phase, filled in by Phase 2: they replace
the earlier run's, which must not be read as current. Its count of minimal rounds starts at
zero.

Then read what governs the work: the task, the parent feature's Design and Edge cases
sections, the ADRs in `adrs:`, the spec criteria the task cites, `docs/features/CLAUDE.md` if
present, and the project's `CLAUDE.md` files nearest the code. State back in one line what you
are about to build and where it came from.

Ask before building only when an ambiguity would change what gets built — a contract shape, a
data model, the outcome of a business rule. Otherwise take the conservative reading, proceed,
and record the assumption as a pending decision.

## Phase 2 — Baseline

1. **Working tree.** `git status --porcelain` should be empty. If it holds a started
   implementation of this task, ask now whether to take it as the starting point. A refusal,
   or anything that is neither that nor a document this run builds from, stops the run
   here — before any branch is created — until the user has committed or stashed it.
2. **Branch.** If the current branch is the repository's default branch, or `HEAD` is
   detached, create a working branch — a pull request cannot come from the default branch,
   or from no branch. Follow the project's branch naming; failing that,
   `feat/<kebab-summary>`. On any other branch, stay where you are.
3. **What the tree held.** Now, on the working branch:
   - the feature or task documents this run builds from → commit them as their own commit;
   - the started implementation, if taken → leave it uncommitted: it is the first part of
     Phase 3's work and is committed with it, after `BASE`, so the review and the
     refactoring cover it.
4. **`BASE`.** Record the current `HEAD` commit, unless Phase 1 already fixed `BASE` for a
   resumed task. `BASE..HEAD` is this run's change set; it scopes both the review and the
   refactoring.
5. **Ledger.** Create it as the skill's Run ledger section describes, or open the one being
   resumed, and record the unit, its intent, the branch and `BASE` — in a resumed ledger, at
   the top of this run's section. Record too, in the user's own words, any decision the
   prompt or a Phase 1 answer carries, such as a defect they accept, so that it survives
   compaction. The ledger comes before the verification so that a red baseline has somewhere
   to be recorded.
6. **Verification.** Find the project's local verification commands (tests, linter, type
   checker, architecture/boundary tests), record them in the ledger, and run them for a
   **known-green baseline**. Red → hard stop 1. The one exception is a started
   implementation taken as the starting point: a half-built tree may be red, so record the
   failures in the ledger and go on — they are Phase 3's to finish, and Phase 3 still has to
   end green.

Then continue with Phase 3 in the skill.
