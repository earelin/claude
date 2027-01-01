# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is a **Claude Code plugin marketplace** (`earelin-plugins`) — a catalog of custom
plugins, skills, and agents, authored entirely as Markdown and JSON. There is no application
code, build step, test suite, or linter. Work consists of editing manifests, `SKILL.md`
content, and agent definitions. "Testing" a change means installing the marketplace in
Claude Code and exercising the component (`/plugin marketplace add earelin/claude`, then
`/plugin install <name>@earelin-plugins`, then `/reload-plugins` or restart).

## Structure

- `.claude-plugin/marketplace.json` — the marketplace catalog. Every installable plugin must
  have an entry in its `plugins` array. Each entry's `source` is the path from the repo root:
  `"./plugins/<name>"` (there is no `metadata.pluginRoot`, so the full `./plugins/` prefix is
  required).
- `plugins/<name>/` — one directory per plugin. Each contains:
  - `.claude-plugin/plugin.json` — the plugin manifest (**only** this file lives under
    `.claude-plugin/`).
  - Components at the plugin root, auto-discovered from conventional locations:
    `skills/<skill-name>/SKILL.md` (model-invoked skills), `agents/*.md` (custom subagents),
    and if added `commands/*.md`, `hooks/hooks.json`, `.mcp.json`.

Current plugins:

- `github` — the `github-*` family of PR/issue skills wrapping `gh` CLI workflows.
- `specs` — a `specs-review` skill.
- `architecture` — an `architecture-review` skill.
- `backend` — a `code-reviewer` agent (read-only, confidence-scored reviewer) plus a
  `backend-refactoring` skill (behaviour-preserving refactorer) and a `backend-development`
  skill (approved plan → implement → review/fix loop → refactor → draft PR workflow for one
  backend task).
- `frontend` — the same shape (`code-reviewer` agent, `frontend-refactoring` skill), adapted to
  client-side concerns (`frontend-development` included), plus the
  `typescript-unit-test`/`react-component-test`/`frontend-acceptance-test` skills.
- `devops` — the same shape (`code-reviewer` agent, `devops-refactoring` skill), for CI/CD
  pipeline and infrastructure-as-code changes (`devops-development` included).

The `specs`, `architecture`, `backend`, `frontend`, and `devops` manifests declare
`"dependencies": ["github"]`, so installing any of them also installs `github`.

## Conventions

- **SKILL.md frontmatter** has exactly two fields: `name` (must match the skill's directory
  name) and `description`. The `description` should state both *what* the skill does and a
  *"Use when…"* trigger clause — this is what Claude matches against to decide invocation.
- **Review skills follow a shared shape** (`specs-review`, `architecture-review`): a
  one-paragraph purpose statement, then the instruction that the criteria are "independent
  prompts, not sequential steps — work through the ones relevant" to the subject, followed by
  `## Review criteria` grouped into `###` themed subsections of checklist questions. Match
  this style when adding or editing review skills.
- **Agent definitions** (`agents/*.md`) have YAML frontmatter (`name`, `description`, `tools`,
  and optionally `model`/`effort`/`color`) followed by a system prompt. Claude Code
  ignores `permissionMode` in a plugin's agents, so an agent is held only by its `tools` list
  and its prompt.
  `backend`, `frontend`, and `devops` share a deliberately parallel `code-reviewer` agent
  (read-only, scores each issue 0–100 and reports every finding with its score). When editing one
  plugin's `code-reviewer`, keep its counterparts in the sibling plugins in sync; they differ
  only in server-side vs. client-side vs. delivery-path framing. Their `tools` are
  `Read, Grep, Glob, Bash`: no editing tool, and no `Task`/`Agent`, since a subagent a reviewer
  launched would not be bound by the brief the `*-development` skills give it (its scope, which
  commands it may run, the tree left as found). `Bash` stays, for the diff and the project's
  checks, so there the read-only rule holds by instruction. On macOS, Linux and WSL a subagent
  that lists `Bash` gets no Grep or Glob tool (unless the session was started with `--tools`
  or `--allowedTools` naming them), so the prompts say to search with `grep` and `find` where
  those are missing. The `*-development` skills launch a reviewer by its name, never as a
  fork: a fork has the conversation and the session's tools, not the agent's.
- **The `*-refactoring` skills** (`backend-refactoring`, `frontend-refactoring`,
  `devops-refactoring`) are the other parallel set — an iterative, behaviour-preserving
  refactorer capped at five passes, gated on a known-green safety net, reporting only as a
  terminal summary. Keep the three in sync when editing one; they differ only in the
  domain lens (API/data contract vs. rendered output/component API vs. plan/pipeline graph).
  An invocation that names the refactor surface or the verification commands replaces
  their defaults: all three `*-development` skills name the surface, and the devops one
  names the commands too, which keeps a live read the user did not allow from running.
- **The `*-development` skills** (`backend-development`, `frontend-development`,
  `devops-development`) are the orchestrating skills: each plans a single task and waits for
  the user to approve the plan, implements it, loops its plugin's `code-reviewer` agent and
  fixes the findings, then invokes its plugin's `*-refactoring` skill and `github-pr-create`.
  They hand those components an explicit scope (a base commit recorded at the start) instead
  of relying on their default diffs, and their stop rule reads the reviewer's score bands
  (findings count from 26 up; Critical/Important = ≥ 76). When a reviewer's output format or
  bands, or the inputs of any of those skills, change, update the briefs to match.
  - Keep the three in sync when editing one. They differ only in the domain lens (the trigger
    in the description, what Phase 1 reads and asks about, what the plan covers, what counts
    as architecturally significant, what the baseline runs) and in what the backend does not
    have: `building.md`, the places that refer to it, and the part its check plays in the
    `done` rule and the report. Each names the others as the skills for the other domains.
    - The frontend's `building.md`: what counts as built, choice of test skill, snapshot rule,
      browser check.
    - The devops one: what may run (nothing is applied, deployed or triggered; a command that
      reads a live environment only with the user's allowance, asked once per run in Phase 2),
      what counts as built, choice of check (a criterion that can only be confirmed after
      applying is met on the strongest check that runs here), lock- and golden-file rule,
      dry-run check (Phase 3, 4c after a fix that changes what would be created, Phase 6).
    - Only devops, besides: it gives the refactoring skill its verification commands and the
      reviewer the offline ones, its report has a Rollout section, and its push question says
      first what the push sets off.
  - Their runs are long enough to be compacted, and only the first 5,000 tokens of a skill
    survive that. (Re-attached skills also share 25,000 tokens, most recent invocation first.
    Each of these invokes two skills after itself, which fits; in a session that went on to
    invoke several more it is the first dropped, and the ledger's `Skill:` line is what brings
    it back.) So each `SKILL.md` holds just the standing rules and the loop and is kept
    under the cap with at least a tenth to spare: about 4,355 (backend), 4,455 (frontend) and
    4,495 (devops) tokens as loaded — the whole file, frontmatter included, with
    `${CLAUDE_SKILL_DIR}` expanded to an installed path and the base-directory line Claude
    Code puts before it. The devops one has almost no room left: its name costs more tokens
    than its siblings' wherever it appears. This Markdown runs near 3 characters per token, so
    measure after editing rather than estimating: the difference in input tokens between two
    `claude -p --output-format json` runs, with and without the loaded text in the prompt,
    gives these figures to within a few tokens.
  - What is needed at one point only lives beside it in `starting.md`, `planning.md`,
    `building.md` (frontend, devops), `reviewer-brief.md` (the brief, and how a returned
    report is checked) and `closing.md`, read on demand, and run state, the approved plan and
    the decisions settled with it included, lives in an on-disk ledger.
- **GitHub skills** (`plugins/github/skills/github-*`) wrap `gh` CLI workflows. They share
  precondition patterns: confirm wording before anything outward-facing (PRs, issues,
  comments), never open a PR from the default branch, and accept a PR/issue number, URL, or
  nothing (defaulting to the current branch). A skill that pushes works out the branch's own
  remote (`github-pr-create` says how) rather than assuming `origin`.
- License is **GPL-3.0**; set it in both `plugin.json` and the `marketplace.json` entry.

## Adding a plugin

1. Create `plugins/<name>/.claude-plugin/plugin.json` (copy an existing manifest as a
   template — keep `$schema`, `author`, `license`, `version`, `keywords`).
2. Add components at the plugin root (e.g. `skills/<name>/SKILL.md` or `agents/<name>.md`).
3. Register it in `marketplace.json`'s `plugins` array with `name`, `source`
   (`"./plugins/<name>"`), `description`, `version`, and `license`.
4. To make a plugin depend on another, add a `"dependencies": ["<plugin>"]` array to its
   `plugin.json` (bare names resolve against this marketplace). Bump the dependent's
   `version` in both `plugin.json` and its `marketplace.json` entry.

## Source of truth

Prefer `marketplace.json` as the source of truth for the installable plugin set, and keep
`README.md` (and each plugin's `README.md`) in sync when touching it.
