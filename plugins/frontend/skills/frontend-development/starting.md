# Frontend Development — starting phases

The `frontend-development` skill reads this file at the start of a run. Its prime directives,
ledger and hard stops apply here.

Wherever this file has you look for a ledger, list its folder or read the file by its path,
and never search for it: search tools can skip the files git ignores, and a ledger folder
ignores itself.

**If the session is in plan mode**, nothing below that writes may run yet. That rule is yours
to keep: plan mode holds back the file tools, not the shell. Do the read-only part of both
phases — Phase 1's `gh` lookups included, and its fetch, which changes only the
remote-tracking refs; each is added to the skipped steps if plan mode refuses it — write the
plan as `planning.md` says, and present it with the plan-mode exit tool: approving it there is
the approval. An approval given there carries no words, so where the plan would not meet an
acceptance criterion, ask first, in a message, whether it is dropped or postponed, and present
the plan only once it carries the answer among the user's decisions. Then, before building, do
what was skipped — branch, document commit, `BASE`, ledger (with the approved plan),
verification.

Approving a plan there can clear the context, leaving the plan as all that is known. So begin
it with a header that says: this is the Phase 3 plan of the `frontend-development` skill, and
a context holding nothing but this plan received it approved, in plan mode; the unit and its
intent (the governing documents' paths, or the user's prompt verbatim); every decision the
user has given so far, in their words; the steps plan mode skipped, each by name; and what to
do — invoke the `frontend:frontend-development` skill (if it cannot be invoked, read its
`SKILL.md`: give the absolute path), do the skipped steps, build, then follow its Phases 4 to
7. A context that opens with such a plan takes the unit, the intent and the decisions from the
header, and asks again nothing the header answers.

## Phase 1 — Resolve the unit of work

Work out the single task this run builds:

- **A task** (`TASK-NNNN` file or id) → that task. Task numbers restart in every feature: if a
  bare id matches task files in more than one feature, ask which. If it is already `done`,
  stop and say so. If its `domain:` is not `frontend`, stop and name the skill that builds
  that domain, if there is one (`backend:backend-development` for `backend`,
  `devops:devops-development` for `devops`). If a task in its `depends_on:` is not `done`, say
  which and ask whether to build it anyway. If it is `in-progress`, resume it (see below).
- **A feature** (`FEAT-NNNN` id, its folder, or its `README.md`) → the next unblocked frontend
  task in that folder: `domain: frontend`; one already `in-progress` first (resume it, see
  below), otherwise `todo`; every task in its `depends_on:` is `done`; lowest number wins. If
  there is none, report why — all frontend tasks done, blocked by which tasks, or the feature
  has no task files yet — and stop. If tasks of another domain are what is left or what
  blocks, name the skill that builds them, as above.
- **A plan is waiting** — the prompt replies to one (an approval of it, or changes to it), or
  the unit resolved above has a ledger whose plan is `awaiting approval` → that run is still
  open: continue it. Only a ledger in `.frontend-development/` counts: if the prompt replies
  to a plan and none waits there or in this conversation, stop and say so — and if one waits
  in `.backend-development/` or `.devops-development/`, name that domain's skill, as above, as
  the one to give the reply to. If several are waiting and the reply does not say which, ask.
  If the ledger's branch is not the current one, stop and name the branch the run is on. Its
  unit, branch and `BASE` stand; only for a first plan, with nothing built in any run, is
  `BASE` recorded anew, when `HEAD` is no longer the commit saved with the plan. Open no new
  run section; none of the resume cases below applies; and work its plan lists as already
  built is the agreed starting point, not a question for Phase 2.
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
   (`git log <headRefOid>..HEAD`), and say the run must start from the updated default branch —
   work added here would end in a second pull request from a dead branch. Carry on only if the
   user says the branch is long-lived and still in use.
3. **Built elsewhere.** For a task, check that no open pull request from another branch
   already carries it (`gh pr list --state open --search "<FEAT-NNNN> <TASK-NNNN>"`). If one
   does, stop and say which.

**Resuming an `in-progress` task.** An earlier run started it. Find the commit that set it in
progress — the newest one returned by `git log --follow -S'status: in-progress' -- <task file>`
(`--follow`, because the file may have been renamed since) — and take the first case that
applies:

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
findings and their dispositions, the defects the user accepted, and the earlier plan if the
record holds one — re-marked `spent`, as is each decision line under it, in place of `stated`
or `by recommendation`: neither its approval nor the decisions it settled carry over
(`planning.md`). A stop the user lifted in that run is not lifted in this one. Rewrite the
`Skill:` line (the path changes when the plugin is updated). Then open a new section for this
run whose heading states its rule, so that it survives compaction — for example
`## Run 2 — rounds restart at 1, own cap of eight`. Its first lines give this run's branch,
`BASE` and phase, filled in by Phase 2: they replace the earlier run's, which must not be read
as current. Its count of minimal rounds starts at zero.

Then read what governs the work: the task, the parent feature's Design and Edge cases
sections, the ADRs in `adrs:`, the spec criteria the task cites, any design reference it links
(mock-ups, design-system documentation), the contract of every API the change calls,
`docs/features/CLAUDE.md` if present, and the project's `CLAUDE.md` files nearest the code.
State back in one line what you are about to build and where it came from.

Ask before building only when an ambiguity would change what gets built — a missing design,
the wording users will read, an API contract, the outcome of a business rule — and the plan
could not be written without the answer. Otherwise take the conservative reading and put it in
the plan as an assumption, for the user to correct there.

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
4. **`BASE`.** Record the current `HEAD` commit, unless Phase 1 already fixed `BASE`: for a
   resumed task, or for a waiting plan's run, whose `BASE` stands. `BASE..HEAD` is this run's
   change set; it scopes both the review and the refactoring.
5. **Ledger.** List the ledger folder first. A ledger whose unit and intent match this run's
   is the one to open, whatever its file name: a resumed task's, or one whose plan is waiting
   for approval, which Phase 1 continues — in that one, keep the plan, the user's decisions
   and what Phase 1 says stands, and refresh the rest. Otherwise create it as the skill's Run
   ledger section describes. Record the unit, its intent, the branch and `BASE` — in a resumed
   ledger, at the top of this run's section. Record too, in the user's own words, any decision
   the prompt or a Phase 1 answer carries, such as a defect they accept, so that it survives
   compaction. The ledger comes before the verification so that a red baseline has somewhere
   to be recorded.
6. **Verification.** Find the project's local verification commands (tests, linter, type
   checker, production build, accessibility or visual-regression checks), record them in the
   ledger, and run them for a **known-green baseline**. Red → hard stop 1. The one exception
   is a started implementation taken as the starting point: a half-built tree may be red, so
   record the failures in the ledger and go on — they are Phase 3's to finish, and Phase 3
   still has to end green. An acceptance suite the project already has (`building.md`) belongs
   to the full verification, every time this skill runs it: record its command and what it
   needs started. If it cannot be run here, record why; the journeys it covers then count as
   not verified, and the report says so.

Then continue with Phase 3 in the skill, which starts with the plan.
