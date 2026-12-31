# backend

A Claude Code plugin for developing, reviewing, and refactoring backend changes on the current
branch (or a pull request).

- **Agent** — `code-reviewer`, a principal-level reviewer for backend code changes in any
  language or framework. It scopes the diff, reads the project conventions, scores every
  issue for confidence, and reports only high-confidence findings (correctness & business
  logic, architecture & boundaries, data & transactions, concurrency & scaling, security,
  API contract & testing). Read-only — it never edits files.
- **Skill** — `backend-refactoring`, a principal backend engineer that iteratively improves the
  internal structure of the code the current branch (or a PR) adds or modifies over small,
  behaviour-preserving passes. It keeps the public API, data contract, and query semantics
  identical, gates every pass on a known-green safety net, caps at five passes, and prints a
  summary in the terminal.
- **Skill** — `backend-development`, a principal backend engineer that takes one unit of
  backend work — the next unblocked backend task of a `FEAT-NNNN`, a `TASK-NNNN`, or a prompt
  describing what to build — from requirement to a draft pull request. It implements the task
  with tests, then loops the `code-reviewer` agent and fixes its findings until a review comes
  back clean or two consecutive rounds are minimal (no Critical/Important finding and nothing
  related to the last change), capped at five rounds. It then runs `backend-refactoring` over
  the change set, reports open issues, pending decisions, and observations on the design and
  the implementation, and opens a draft PR. Nothing is pushed before that last step.

## Install

```
/plugin marketplace add earelin/claude
/plugin install backend@earelin-plugins
```

## Usage

Ask Claude to "review the backend changes on this branch" (or "review this backend pull
request") to invoke the `code-reviewer` agent, or "refactor the backend code of this branch"
to invoke the `backend-refactoring` skill.

Ask Claude to "develop FEAT-0042", "implement TASK-0003 of FEAT-0042", or "implement this
backend change: …" to invoke the `backend-development` skill. Each run builds one task: given
a feature, it picks the next unblocked backend task and stops after it.

## Structure

```
backend/
├── .claude-plugin/
│   └── plugin.json          # plugin manifest
├── agents/
│   └── code-reviewer.md     # read-only backend reviewer
└── skills/
    ├── backend-development/
    │   └── SKILL.md         # implement → review/fix loop → refactor → draft PR
    └── backend-refactoring/
        └── SKILL.md         # behaviour-preserving backend refactorer
```
