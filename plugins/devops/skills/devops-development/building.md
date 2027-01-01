# DevOps Development — what may run, choosing checks, and the dry-run check

The `devops-development` skill reads this file in Phase 2, before running anything; in Phase
3, before building; in 4c, before a fix that changes a check, a lock or golden file, or what
the change would create, alter or run; and in Phase 6, for the last dry-run check. Its prime
directives, ledger and hard stops apply here.

## What may run

This run reads; it changes nothing outside the working tree. Whatever a criterion, a finding
or a failing check seems to need, never:

- apply, destroy or import infrastructure, or write, move or unlock remote state;
- deploy, roll out, roll back or delete a workload, or change anything in a cluster or an
  account;
- start or re-run a pipeline, or push a tag or a branch that one watches — Phase 7's push is
  the only one, and `closing.md` says what the user is told before it;
- publish an image, a package or an artifact;
- create, rotate or reveal a secret.

The same holds for what the change itself does when something runs it here: run a script or a
local pipeline runner only for jobs that touch nothing live.

A command that only **reads** a live environment — a plan against real state, a diff or a dry
run against a cluster or an account — runs only if the ledger says the user allowed it in
this run (`starting.md`, Phase 2), and then in the way that takes no lock and writes no state,
where the tool has one. Never ask for, create or store a credential: use what the session
already has.

Fetching the providers, modules and charts the project pins is not installing. But an
initialisation that contacts a real backend or state store is a live read: without the
allowance, run it with the backend disabled, or not at all.

A live read that stops working for a reason outside the tree — a credential expired, an
environment out of reach — is not red: leave it out from then on, and record what it checked
as not verified.

When you cannot tell whether a command writes, do not run it, and record what it would have
checked as not verified. Install nothing.

## What counts as built

The guard rails around the happy path are part of the change, not follow-ups: least privilege
for every identity, token and network rule the change adds; versions pinned — actions and
images to a commit or a digest, providers and modules to a version; secrets taken by reference
from the project's store, never written into code, arguments or logs; a timeout on what can
hang and a concurrency guard on what deploys; failures that stop the pipeline instead of being
swallowed; dependencies made explicit; a way back for what the change rolls out; health probes
and resource limits for a workload; the tags or labels the project requires. Reuse the
project's modules, reusable workflows and templates before adding to them.

Never invent an account, a region, an environment, a role, a runner, an image or the name of
a secret: take it from the repository or the governing documents. Where the approved plan
already names such a gap, its `stated` lines say whether each criterion that depends on it is
dropped or postponed: build what does not depend on it and record the rest in the ledger — as
an **operator step** when a person must do it outside the repository (create a secret,
bootstrap a state store, grant a role), as work for another domain when the application must
change. Where you find one while building and an acceptance criterion cannot be met without
it, that is a plan revision (`planning.md`): only the user can drop or postpone a criterion.

An operator step that takes nothing from a criterion — the change is complete, but something
must exist before it runs — is recorded the same way, with when it must happen: before
merging, before the first run, or after.

## Choosing checks

The project's own tools and conventions come first: use the checks it already runs, the way
it runs them. Give each acceptance criterion the strongest kind that can run here without
applying:

| Kind | What it does | For example |
| --- | --- | --- |
| A test | Runs the change, or a model of it, and asserts the result | A plan-only or mocked-provider test of a module, a chart unit test, a policy test, a test of a script, a local run of a job that touches nothing live |
| An assertion on the dry run | Fails when the plan or the rendered output stops holding what the criterion asks for | A policy rule over the plan, a comparison with a golden file the project keeps |
| Static validation | Checks form, not effect | Formatting, schema validation, lint |

Add a kind of check the project does not have yet only if it needs no new tool and no new
set-up; otherwise use the next kind down and record the gap in the ledger. Where the strongest
evidence left is your own reading of the dry run, record the command and what its output
showed.

A criterion that can only be observed once the change is applied or the pipeline really
runs — a service answers, a deployment succeeds, a job passes on a pull request — is met when
the strongest check possible here passes. Record it in the ledger as **to confirm after
applying**, with the exact check a person or a later run would make.

## Lock files, golden files and generated output

Update one only when all three hold: this task is meant to change that output, you have read
the difference and every part of it is intended, and the ledger says which file changed and
why. Anything else in the difference is a defect to fix. Never update one just to turn a red
run green, and never during or after the refactoring. A generated file is regenerated with the
project's generator, never edited by hand; a lock file that a command rewrote on its own is
restored, not committed.

## The dry-run check

Checks can pass while the plan replaces a database, so read what the change would do. The dry
run is whatever shows that without doing it: the plan of an infrastructure change, the
rendered manifests of a chart or an overlay, the resolved configuration and job graph of a
pipeline. Save each one in `.devops-development/<unit>-dryrun/`: Phase 2's baseline as the
record of what was there before this run built anything, and from Phase 3 on the latest one
as the **reference**.

- **Phase 3** — once verification is green, before the commit. Fix what this change caused,
  each with a check where one can exist, then run the verification again and read the dry run
  once more. A defect that pre-dates `BASE`, or whose fix lies outside the task, does not
  block the commit: leave it open. Nor does one this change caused that you could not fix
  after a reasonable attempt: leave it open too, recorded as caused by this change: it counts
  against `done` in Phase 6 (`closing.md`). If fixing it would take a change of scope or
  approach, that is a plan revision (`planning.md`).
- **4c** — after a fix that changes what would be created, altered or run, before the round's
  commit. Produce the dry run again and read what differs from the reference: anything the
  fix was not meant to change is a defect of the fix. Then save it as the reference.
- **Phase 6** — after the refactoring, and also after a hard stop if `BASE..HEAD` holds
  commits. Fix nothing: no reviewer would see the fix. The dry run should equal the
  reference, since the refactoring may change nothing. Trace each difference to what brought
  it in: one a recorded fix was meant to make is noted; one no commit explains, under a live
  read, is the environment having moved, and is noted as that; any other is a defect this
  change caused. If the tree then holds uncommitted changes of this run, skip the check and
  record "no dry run: uncommitted work in the tree" — what would be read is not what the pull
  request carries. Files this run did not write do not count.

Record every defect left open in the ledger as you would a finding — where, what is wrong,
which check found it, and whether this change caused it or it pre-dates `BASE` or lies outside
the task — so that the report lists it and the user can `accept` it.

**Is it possible?** It needs the tool that produces the dry run, already installed, and, for
whatever it reads from a live environment, the user's allowance (What may run). Without that
allowance, produce what can be produced offline: rendered output, a plan against empty or
mocked state where the tool offers one, a pipeline's resolved configuration. If nothing can be
produced, or the tool fails after a reasonable attempt, record "no dry run" with the reason
and go on: that is never a hard stop.

**What to read**, for everything the change touches:

- each acceptance criterion the output can show: the resource, field, trigger or job is there,
  with the intended value;
- what is created, changed, replaced and destroyed. A replacement or a destruction the
  approved plan does not name is, in Phase 3, a plan revision (`planning.md`); in 4c, a defect
  of the fix; in Phase 6, a defect this change caused;
- what the change was not meant to touch: other resources, other environments, drift that
  pre-dates `BASE`;
- identities and exposure: roles, policies, token permissions, network rules, public
  endpoints — none wider than the plan named;
- for a pipeline: the events that start it, forks, tags and schedules included; the job graph
  and its order; which jobs get secrets or an environment; concurrency and timeouts;
- the tool's new warnings and deprecations.

**Leave no trace.** Note `git status --porcelain` before the check: in Phase 3 the tree
already holds the uncommitted implementation. A dry run can hold secrets: keep its output only
in the dry-run folder — move there what the refactoring skill saved elsewhere — and copy no
value from it into a commit, the ledger, the report or the pull request: name resources and
fields, not what they hold. Delete that folder when the run ends, however it ends. Stop every
process you started, and only those. Afterwards the status must read as it did before: remove
what the check created and restore what it changed. If you cannot tell whether the check or
the implementation wrote a file, leave it and note it in the ledger.

Record in the ledger what was produced and against what — real state, empty state or none: a
plan against empty state shows what would be created, not what would be replaced — and what
was not.
