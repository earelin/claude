# frontend

A Claude Code plugin for developing, reviewing, and refactoring frontend changes on the current
branch (or a pull request).

- **Agent** — `code-reviewer`, a principal-level reviewer for frontend code changes in any
  language or framework. It scopes the diff, reads the project conventions, scores every issue
  for confidence, and reports every finding with its score, grouped by severity (component
  logic, state & data flow, rendering & performance, accessibility, security, UX & contracts).
  Read-only — it has no editing tools and cannot launch subagents of its own. It keeps a
  shell, to read the diff and run the project's checks, so there the rule holds by its
  instructions and by your permission settings.
- **Skill** — `frontend-refactoring`, a principal frontend engineer that iteratively improves
  the internal structure of the code the current branch (or a PR) adds or modifies over small,
  behaviour-preserving passes. It keeps rendered output, component API, and user-facing
  behaviour identical, gates every pass on a known-green safety net, caps at five passes, and
  prints a summary in the terminal.
- **Skill** — `typescript-unit-test`, guidance for writing Vitest unit tests for plain
  TypeScript functions and classes (not React components): the `expect` API, `vi.fn` /
  `vi.spyOn` / `vi.mock` for test doubles, behaviour-named tests, and a preference for stubs
  over mocks.
- **Skill** — `react-component-test`, guidance for writing Vitest + React Testing Library tests
  that exercise a component's behaviour (interactions, state changes, conditional rendering,
  callbacks) rather than static property rendering: accessible `getByRole` queries, `userEvent`
  interactions, `findBy` / `waitFor` for async, and jest-dom matchers.
- **Skill** — `frontend-acceptance-test`, guidance for writing Playwright acceptance tests that
  drive the deployed UI as a black box, with the app's external dependencies stubbed by real
  mock servers (WireMock or similar) brought up via docker-compose so downstream processes are
  in a predictable state: accessible locators, web-first assertions, and scenario-driven user
  journeys.
- **Skill** — `frontend-development`, a principal frontend engineer that takes one unit of
  frontend work — the next unblocked frontend task of a `FEAT-NNNN`, a `TASK-NNNN`, a feature
  or requirements file, or a prompt describing what to build — from requirement to a draft
  pull request. It starts with an implementation plan and builds nothing until you approve it.
  It then implements the task with tests, and loops the `code-reviewer` agent and fixes its
  findings until a review comes back clean or two consecutive rounds are minimal (no
  Critical/Important finding and nothing related to the last change), capped at eight rounds;
  it also stops early when a review of an unchanged tree only repeats findings it already
  declined or deferred. When the app can be run locally and a browser is available, it also
  looks at the changed screens, before the review and again after the refactoring; otherwise
  the report says they were not checked. It then runs `frontend-refactoring` over the change
  set, reports open issues, pending decisions, and observations on the design and the
  implementation, and opens a draft PR. Nothing is pushed before that last step, and it asks
  for confirmation before pushing. During a run it keeps its working state in a self-ignoring
  `.frontend-development/` folder in the session's working directory, so a long run survives
  context compaction and an unfinished task can be resumed.

## Install

```
/plugin marketplace add earelin/claude
/plugin install frontend@earelin-plugins
```

## Usage

Ask Claude to "review the frontend changes on this branch" (or "review this frontend pull
request") to invoke the `code-reviewer` agent, or "refactor the frontend code of this branch"
to invoke the `frontend-refactoring` skill. Ask Claude to "write unit tests for this
TypeScript class" to invoke the `typescript-unit-test` skill, "write tests for this React
component" to invoke the `react-component-test` skill, or "write acceptance tests for this
user journey" to invoke the `frontend-acceptance-test` skill.

Ask Claude to "develop FEAT-0042", "implement TASK-0003 of FEAT-0042", "implement
docs/checkout.feature", or "run the frontend development workflow for: …" to invoke the
`frontend-development` skill. Each run builds one task: given a feature, it picks the next
unblocked frontend task and stops after it. It is a full workflow with several review runs,
not a tool for quick edits or small fixes. With the `backend` or `devops` plugin installed
too, say which side you mean ("develop the frontend of FEAT-0042") or name the task: asked for
a task of another domain, or handed a reply to a plan another one left waiting, the skill
stops and names the one to use.

Every run first shows an implementation plan and waits, a run that resumes an unfinished task
included: an approval given in an earlier run does not carry over. Reply to change it, as
often as you like; only an explicit approval starts the work. After that the run does not
check in again until it asks to push, unless the plan turns out to need a real change. What
you state when approving — a choice the plan left to you, a criterion you drop or postpone —
is passed to the reviewer and holds to the end of the run. A choice you leave unanswered goes
ahead with the plan's recommendation, and the review can still challenge it. The exception is
an acceptance criterion the plan proposes to drop or postpone: that takes your own answer, and
a postponed criterion keeps the task `in-progress`. Started in plan mode, the skill presents
its plan there, and approving it is the approval. In plan mode the skill saves nothing of its
own, so that approval has to be given in the same session: a new one cannot take the plan up.

Each task is built on a short-lived working branch and ends in a draft pull request. A run
stops at the start when the checkout is behind its remote, when the branch's own pull request
has already merged, or when another open pull request already carries the task.

A task is marked `done` only when the loop ended on a review, every acceptance criterion is
met (one the last browser check shows broken is not), verification is green, and neither a
Critical or Important finding nor a defect of this change found by the browser check is left
unresolved — unless you explicitly accept that finding or defect by naming it, in your prompt,
in an answer to one of its questions, or when it asks you to confirm the pull request; a
finding you accept also stops counting in the review loop. Otherwise the task stays
`in-progress`, the report says what would close it, and the next run of the feature resumes it
before any other task.

Tests are written with the three test skills above where the project uses their stack, and in
the project's own tools otherwise. Acceptance tests are added only when the project already has
an acceptance suite; without one, the report names the journeys left uncovered.

The plugin grants no permissions of its own. Unless your settings already allow them, an
interactive run asks as it goes: to edit files, and to run `git` (fetch, branch, commit and,
once you confirm it, push), `gh` (to read pull requests and open the draft) and the project's
own tests. The reviewer's requests appear in your session too. The skill launches the reviewer
by name; to have that enforced rather than instructed, deny `Agent(fork)` in your permission
settings, which stops Claude from starting any subagent as a fork of the conversation with the
session's own tools.

Run it in an interactive session. A non-interactive run (`claude -p`) ends after printing the
plan, with nothing built; continue it with your approval
(`claude -p --continue "I approve the plan"`, or a new session whose prompt approves the saved
plan). `--continue` takes up the most recent conversation in that directory: if another has
run there since, name the run instead, with `--resume <session id>` (the id is in the run's
`--output-format json` result). Nobody can confirm the push in such a run either, so nothing
is pushed (no pull request is opened or updated) and the branch is left ready; the report is
repeated in the run's last message, which may be the only one such a run prints.

Such a run also needs:

- permission to edit files and to run git, `gh` and the project's tests: nobody is there to
  answer a prompt, so what is not allowed beforehand is refused;
- access to the plugin's own directory: a read outside the working directories can be refused,
  in the default mode as in `dontAsk`, and the skill stops if it cannot read its supporting
  files. `--add-dir <plugin directory>` is the simple way. In a `Read(...)` allow rule, write
  an absolute path with two leading slashes (`//`) or from your home directory (`~/`): with a
  single slash the path is taken from the settings file's own location, so the rule names a
  different path, not the plugin's;
- more time than the defaults give. `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` (10 minutes after
  Claude's last turn, `0` for no cap): the skill waits for each review where it can, but a
  review left in the background is stopped at the cap. `BASH_DEFAULT_TIMEOUT_MS` (2 minutes
  when Claude asks for none) and `BASH_MAX_TIMEOUT_MS` (the most it can ask for, 10 minutes),
  where one of the project's tests takes longer: a command still running at its timeout can be
  moved to the background, and the run can end before it finishes.

## Structure

```
frontend/
├── .claude-plugin/
│   └── plugin.json          # plugin manifest
├── agents/
│   └── code-reviewer.md     # read-only frontend reviewer
└── skills/
    ├── frontend-development/
    │   ├── SKILL.md         # standing rules, implementation, review/fix loop, refactor
    │   ├── starting.md      # Phases 1–2: resolve the unit of work, baseline
    │   ├── planning.md      # Phase 3: the implementation plan and its approval
    │   ├── building.md      # building and fixing: tests, snapshots, the browser check
    │   ├── reviewer-brief.md  # the reviewer's brief; checking its report
    │   └── closing.md       # Phases 6–7: report and draft PR
    ├── frontend-refactoring/
    │   └── SKILL.md         # behaviour-preserving frontend refactorer
    ├── typescript-unit-test/
    │   └── SKILL.md         # writing Vitest unit tests (plain TS functions & classes)
    ├── react-component-test/
    │   └── SKILL.md         # writing Vitest + RTL behaviour tests (React components)
    └── frontend-acceptance-test/
        └── SKILL.md         # writing Playwright black-box acceptance tests (WireMock + docker-compose)
```
