# backend

A Claude Code plugin for developing, reviewing, and refactoring backend changes on the current
branch (or a pull request).

- **Agent** — `code-reviewer`, a principal-level reviewer for backend code changes in any
  language or framework. It scopes the diff, reads the project conventions, scores every
  issue for confidence, and reports every finding with its score, grouped by severity
  (correctness & business logic, architecture & boundaries, data & transactions, concurrency
  & scaling, security, API contract & testing). Read-only — it never edits files.
- **Skill** — `backend-refactoring`, a principal backend engineer that iteratively improves the
  internal structure of the code the current branch (or a PR) adds or modifies over small,
  behaviour-preserving passes. It keeps the public API, data contract, and query semantics
  identical, gates every pass on a known-green safety net, caps at five passes, and prints a
  summary in the terminal.
- **Skill** — `backend-development`, a principal backend engineer that takes one unit of
  backend work — the next unblocked backend task of a `FEAT-NNNN`, a `TASK-NNNN`, a feature or
  requirements file, or a prompt describing what to build — from requirement to a draft pull
  request. It implements the task with tests, then loops the `code-reviewer` agent and fixes
  its findings until a review comes back clean or two consecutive rounds are minimal (no
  Critical/Important finding and nothing related to the last change), capped at five rounds; it
  also stops early when a review of an unchanged tree only repeats findings it already declined
  or deferred. It then runs `backend-refactoring` over the change set, reports open issues,
  pending decisions, and observations on the design and the implementation, and opens a draft
  PR. Nothing is pushed before that last step, and it asks for confirmation before pushing.
  During a run it keeps its working state in a self-ignoring `.backend-development/` folder in
  the session's working directory, so a long run survives context compaction and an unfinished
  task can be resumed.

## Install

```
/plugin marketplace add earelin/claude
/plugin install backend@earelin-plugins
```

## Usage

Ask Claude to "review the backend changes on this branch" (or "review this backend pull
request") to invoke the `code-reviewer` agent, or "refactor the backend code of this branch"
to invoke the `backend-refactoring` skill.

Ask Claude to "develop FEAT-0042", "implement TASK-0003 of FEAT-0042", "implement
docs/checkout.feature", or "run the backend development workflow for: …" to invoke the
`backend-development` skill. Each run builds one task: given a feature, it picks the next
unblocked backend task and stops after it. It is a full workflow with several review runs, not
a tool for quick edits or small fixes.

Each task is built on a short-lived working branch and ends in a draft pull request. A run
stops at the start when the checkout is behind its remote, when the branch's own pull request
has already merged, or when another open pull request already carries the task.

A task is marked `done` only when the loop ended on a review, every acceptance criterion is
met, verification is green, and no Critical or Important finding is left unresolved — unless
you explicitly accept that finding by naming it, in your prompt, in an answer to one of its
questions, or when it asks you to confirm the pull request; a finding you accept also stops
counting in the review loop. Otherwise the task stays `in-progress`, the report says what would
close it, and the next run of the feature resumes it before any other task.

Run it in an interactive session. In a non-interactive run (`claude -p`) nobody can confirm the
push, so nothing is pushed (no pull request is opened or updated) and the branch is left ready;
the report is repeated in the run's last message, the only one such a run prints. Such a run
also needs permission to edit files and to run git and the project's tests, and should raise
`CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` (10 minutes by default, `0` for no cap): a review can
take longer than that, and background subagents still running at the cap are stopped. In
`dontAsk` mode a read outside the working directory is denied, which can include the skill's
own supporting files: if the skill stops because it cannot read one, add the plugin's directory
to the session (`--add-dir`).

## Structure

```
backend/
├── .claude-plugin/
│   └── plugin.json          # plugin manifest
├── agents/
│   └── code-reviewer.md     # read-only backend reviewer
└── skills/
    ├── backend-development/
    │   ├── SKILL.md         # standing rules, implementation, review/fix loop, refactor
    │   ├── starting.md      # Phases 1–2: resolve the unit of work, baseline
    │   ├── reviewer-brief.md  # the brief sent to code-reviewer each round
    │   └── closing.md       # Phases 6–7: report and draft PR
    └── backend-refactoring/
        └── SKILL.md         # behaviour-preserving backend refactorer
```
