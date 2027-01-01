# devops

A Claude Code plugin for developing, reviewing, and refactoring DevOps changes — CI/CD
pipelines and infrastructure-as-code — on the current branch (or a pull request).

- **Agent** — `code-reviewer`, a principal-level reviewer for pipeline and infrastructure
  changes in any tool or platform (GitHub Actions, GitLab CI, Jenkins, Argo; Terraform,
  Pulumi, CloudFormation, Kubernetes, Helm, Ansible; AWS, GCP, Azure). It scopes the diff,
  reads the project conventions, scores every issue for confidence, and reports every finding
  with its score, grouped by severity (pipeline logic, infrastructure correctness & drift,
  secrets & supply chain, security & least privilege, reliability & rollout safety, cost &
  caching). Read-only — it has no editing tools and cannot launch subagents of its own. It
  keeps a shell, to read the diff and run the project's checks, so there the rule (no edits,
  nothing applied) holds by its instructions and by your permission settings.
- **Skill** — `devops-refactoring`, a principal platform engineer that iteratively improves the
  internal structure of the pipeline and infrastructure code the current branch (or a PR) adds or modifies
  over small, behaviour-preserving passes. It keeps the planned infrastructure, rendered
  output, resource identities, and pipeline graph identical, gates every pass on a known-green
  `validate`/`plan`/`lint` safety net, caps at five passes, and prints a summary in the
  terminal.
- **Skill** — `devops-development`, a principal DevOps engineer that takes one unit of DevOps
  work — the next unblocked devops task of a `FEAT-NNNN`, a `TASK-NNNN`, a feature or
  requirements file, or a prompt describing what to build — from requirement to a draft pull
  request. It starts with an implementation plan and builds nothing until you approve it. It
  then implements the task with checks, and loops the `code-reviewer` agent and fixes its
  findings until a review comes back clean or two consecutive rounds are minimal (no
  Critical/Important finding and nothing related to the last change), capped at eight rounds;
  it also stops early when a review of an unchanged tree only repeats findings it already
  declined or deferred. It never applies, deploys or triggers anything: it verifies with
  read-only commands, and it reads what the change would do — the plan, the rendered
  manifests, the pipeline's job graph — before the review and again after the refactoring,
  when the tools to produce that are installed; otherwise the report says there was no dry
  run. It then runs `devops-refactoring` over the change set, reports open issues, pending
  decisions, the rollout, and observations on the design and the implementation, and opens a
  draft PR. Nothing is pushed before that last step, and it asks for confirmation before
  pushing. During a run it keeps its working state in a self-ignoring `.devops-development/`
  folder in the session's working directory, so a long run survives context compaction and an
  unfinished task can be resumed.

## Install

```
/plugin marketplace add earelin/claude
/plugin install devops@earelin-plugins
```

## Usage

Ask Claude to "review the pipeline changes on this branch" (or "review this infrastructure
pull request") to invoke the `code-reviewer` agent, or "refactor the infrastructure code of
this branch" to invoke the `devops-refactoring` skill.

Ask Claude to "develop FEAT-0042", "implement TASK-0003 of FEAT-0042", "implement
docs/release-pipeline.md", or "run the devops development workflow for: …" to invoke the
`devops-development` skill. Each run builds one task: given a feature, it picks the next
unblocked devops task and stops after it. It is a full workflow with several review runs, not
a tool for quick edits or small fixes. With the `backend` or `frontend` plugin installed too,
say which side you mean ("develop the devops tasks of FEAT-0042") or name the task: asked for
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

**Nothing is applied.** The skill never applies or destroys infrastructure, deploys, starts a
pipeline, writes remote state, publishes an artifact, or creates or reveals a secret, and it
installs no tool. A command that only reads a live environment — `terraform plan` against the
real backend, `kubectl diff` — runs only if you allow it: the skill asks once per run, before
the plan, naming each command, the environment and the identity it would use. Without your
answer it works offline, and the report says what was not verified. Dry-run output is kept in
the run's own folder and deleted when the run ends, and none of its values are copied into
the report or the pull request.

The plan names every resource the change would replace or destroy; one that holds data is
yours to decide, and a replacement the plan did not name, found while building, sends the plan
back to you. What a person must do outside the repository — create a secret, bootstrap a state
store, grant a role — is listed as operator steps, with when each must happen.

A task is marked `done` only when the loop ended on a review, every acceptance criterion is
met (one the last dry run shows broken is not), verification is green, and neither a Critical
or Important finding nor a defect of this change found by the dry-run check is left
unresolved — unless you explicitly accept that finding or defect by naming it, in your prompt,
in an answer to one of its questions, or when it asks you to confirm the pull request; a
finding you accept also stops counting in the review loop. A criterion that can only be
observed once the change is applied or the pipeline really runs counts as met on the strongest
check that runs without applying, and the report lists it under what to confirm after
applying, with the check to make. Otherwise the task stays `in-progress`, the report says what
would close it, and the next run of the feature resumes it before any other task.

Pushing a branch can itself start pipelines. Before it asks you to confirm the push, the skill
says which pipelines the push or the draft pull request would start and what each does,
leading with any that would apply, deploy or publish.

The plugin grants no permissions of its own. Unless your settings already allow them, an
interactive run asks as it goes: to edit files, and to run `git` (fetch, branch, commit and,
once you confirm it, push), `gh` (to read pull requests and open the draft) and the project's
own checks. The reviewer's requests appear in your session too. The skill launches the
reviewer by name; to have that enforced rather than instructed, deny `Agent(fork)` in your
permission settings, which stops Claude from starting any subagent as a fork of the
conversation with the session's own tools. Allowing a live read when the skill asks is not a
permission rule: Claude Code can still ask when the command runs.

Run it in an interactive session. A non-interactive run (`claude -p`) ends after printing the
plan, with nothing built and no live read beyond what its prompt allowed; continue it with
your approval (`claude -p --continue "I approve the plan"`, or a new session whose prompt
approves the saved plan). `--continue` takes up the most recent conversation in that
directory: if another has run there since, name the run instead, with `--resume <session id>`
(the id is in the run's `--output-format json` result). Nobody can confirm the push in such a
run either, so nothing is pushed (no pull request is opened or updated) and the branch is left
ready; the report is repeated in the run's last message, which may be the only one such a run
prints.

Such a run also needs:

- permission to edit files and to run git, `gh` and the project's checks: nobody is there to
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
  where one of the project's checks takes longer: a command still running at its timeout can
  be moved to the background, and the run can end before it finishes.

## Structure

```
devops/
├── .claude-plugin/
│   └── plugin.json          # plugin manifest
├── agents/
│   └── code-reviewer.md     # read-only pipeline & infrastructure reviewer
└── skills/
    ├── devops-development/
    │   ├── SKILL.md         # standing rules, implementation, review/fix loop, refactor
    │   ├── starting.md      # Phases 1–2: resolve the unit of work, baseline
    │   ├── planning.md      # Phase 3: the implementation plan and its approval
    │   ├── building.md      # what may run, choosing checks, the dry-run check
    │   ├── reviewer-brief.md  # the reviewer's brief; checking its report
    │   └── closing.md       # Phases 6–7: report and draft PR
    └── devops-refactoring/
        └── SKILL.md         # behaviour-preserving pipeline & infrastructure refactorer
```
