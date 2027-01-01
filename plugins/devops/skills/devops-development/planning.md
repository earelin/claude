# DevOps Development — implementation plan and approval

The `devops-development` skill reads this file at the start of Phase 3. Its prime
directives, ledger and hard stops apply here.

Nothing is built before the user has approved a plan for it: no code, no test, no `status:`
change. Until then, only read the repository and write the ledger.

## Is there a plan already?

A run has one plan, and an approval counts only for the run it was given in. The ledger marks
the plan `awaiting approval`, `approved`, `dropped`, or `spent` (an earlier run's). Take the
first case that applies:

- **The context opened with this skill's plan, approved in plan mode** (its header says so) →
  it is this run's approved plan. Phases 1 and 2 have now done what plan mode skipped: save it
  in the ledger and go to "Once approved" below, with the decisions its header carries. If it
  leaves open what becomes of a criterion the plan would not meet, ask for that answer before
  building.
- **The plan is `awaiting approval`** (a first plan or a revision, shown in this session or an
  earlier one) → bring it up to date with the code and show it again. If the user's prompt
  approves that plan and it needed no change, that is the approval.
- **It is `approved`, and this conversation holds that approval** — as the user gave it, or in
  the summary a compaction left → carry on from it.
- **It is `spent`, or was approved in an earlier run or in a session this conversation does
  not continue** (a resumed task, a run that was cut short) → that approval no longer counts,
  nor do the decisions it settled. Write the plan for the work left: what of the earlier plan
  is built, what remains, and what the ledger's open issues need. Restate in it every earlier
  decision that should still hold — a criterion dropped, a choice the user made — quoting what
  the user said then, so that approving this plan settles it again.
- **There is none, or it is `dropped`** → write one.

A started implementation the user agreed to build on is part of the plan: say what of it
stays, what changes, and what is missing.

## Write the plan

Explore first: the code the change touches, its callers, its tests, and the nearest existing
example of the same kind of change. Then write a plan the user can judge in a few minutes,
naming real files and symbols. Leave out a heading that does not apply.

1. **Goal** — the unit of work, where it comes from, and what will be different.
2. **Approach** — how it will be built and why this way; an alternative only where the choice
   is a close one.
3. **DevOps design** — pipelines: triggers, the job graph, and the environments, permissions
   and secrets each job gets; infrastructure: resources and modules, what is reused and what
   is new, state and backends, and what the change creates, changes, replaces or destroys in
   each environment; identities and network exposure; the rollout order and the way back;
   cost, where it moves; operator steps — what a person must do outside the repository, and
   when. Where the change needs something that does not exist yet (an account, a secret, a
   role, support in the application), say so, and list under heading 6 each criterion that
   depends on it.
4. **Files** — to add or change, with a few words on each.
5. **Checks** — for each acceptance criterion, the check that will evidence it and its kind
   (`building.md` says how to choose), and whether it can only be confirmed after applying.
   Say whether the dry-run check will be possible, and which live reads it will use. One
   that Phase 2 did not name goes under heading 6: it runs only if the user's own words allow
   it, and left unanswered it stays out.
6. **Assumptions and decisions** — what the requirement leaves open and the reading you
   propose, and what the user has already decided in this run, in their words. Mark the
   decisions only the user can take, with your recommendation: an architecturally significant
   one that no feature or ADR covers belongs here, and so does the replacement or destruction
   of any resource that holds data. So does every acceptance criterion the plan would not
   meet: say why, and ask whether it is dropped for good or postponed, and until what.
7. **Out of scope** — what this run leaves alone, including work for other domains.

## Get it approved

Save the plan in the ledger, marked `awaiting approval`, with the `HEAD` commit it was written
at. Show it in full in your message, ask whether to build it, and end the turn. Do not ask
through a question dialog, which can hide the plan behind it.

In plan mode the ledger must not be written: present the plan as `starting.md` says for plan
mode, and save it in the ledger once it is approved. Do the same if the session is put in plan
mode while a plan is waiting. A plan first written in plan mode is not in the ledger until it
is approved, so only this session can go on with it: say that, where the rules below speak of
keeping the ledger or of a saved plan.

- **Only an explicit approval of the plan counts.** The prompt that started the run does not
  approve a plan the user had not seen. Nor does silence, a reply about something else, or an
  answer to one of the plan's questions that does not also say to go ahead.
- **Changes requested, or a question answered without approval** → update the plan and the
  ledger, show the plan again, and wait again. As many times as it takes.
- **Approved with a stated change** ("yes, but …") → make that change to the plan and go on,
  unless it makes you rethink the approach: then show it again.
- **Approved with a marked decision left unanswered** → your recommendation was in the plan,
  so it is approved with it, `by recommendation`.
- **Approved without saying what becomes of a criterion the plan would not meet** → not
  approved yet. Only the user's own words drop or postpone a criterion: given now, or quoted
  in the plan from an earlier run and left unchanged. Ask for that one answer and wait.
- **A marked decision the user explicitly leaves open** ("decide that later") → if the rest
  can be built without it, take it out of the plan, record it as a pending decision, and read
  the rest of the answer by the rules above. If it cannot, say so and wait.
- **The user drops the work** → stop: there is no report and no pull request. Say what the run
  leaves behind (a branch, a commit of documents). Delete the ledger — unless the task was
  already `in-progress` when this run started: that ledger is an earlier run's record, so keep
  it and mark this run's plan `dropped`. Delete the unit's dry-run folder (`building.md`)
  either way.

Nobody may be there to answer (a non-interactive run). Do the same: show the plan, keep the
ledger, end. Say what was built — nothing, at the first plan — and how the run goes on: by
continuing this session with an explicit approval, or by starting a new one that asks for the
`devops-development` skill and approves the saved plan.

Once approved, mark the plan `approved` in the ledger with the user's words — in this run's
section, on a resumed task. Record under it, one line each, every decision the approval
settled, and mark each line:

- `stated` — what the user said in their own words: a marked decision they answered, a
  requirement they added or changed, a criterion they dropped for good or postponed (say
  which, and until what). Also a decision they gave earlier in this run, in the prompt or an
  answer, that the plan carried; and one they `stated` in an earlier run that the plan
  restated and they left unchanged — quote the earlier words and add `restated from run N`;
- `by recommendation` — a marked decision they approved without answering it.

The `stated` lines go into the reviewer's brief and bind the review loop and Phase 6; the
others do not. Then continue with Phase 3 in the skill without further check-ins.

## Departing from the plan

- **A detail** (a name, a helper, a file split differently) → build it, and record it in the
  ledger as a departure; the report lists them.
- **Scope (an acceptance criterion dropped or postponed included), approach, a resource
  replaced or destroyed or a permission or exposure widened beyond what the plan named, or any
  architecturally significant decision**, found during Phase 3 → stop building and leave the
  work uncommitted. Mark the plan `awaiting approval` again, show what changes and why and
  what is already built, and get the revised plan approved by the rules above. The decisions
  already settled stand, with their marks, unless the revision changes them; its approval adds
  to them. Three things differ, because work is in the tree:
  - Wherever those rules say nothing was built, say what was.
  - If the user drops the work, also put the task's `status:` line back if this run changed
    it, and list the uncommitted files. Say that they stay in the tree, that the next run of
    this task will ask whether to build on them, and that a run for anything else stops until
    they are committed, stashed or discarded.
  - If the user explicitly leaves the decision open and the work cannot go on without it, that
    is hard stop 2. Mark the plan `spent` first: the run closes there, and the next one plans
    the work left instead of waiting on this plan.
- **From Phase 4 on** the plan is not reopened: the skill's hard stop 2 and the `deferred`
  disposition cover what a fix would change.
