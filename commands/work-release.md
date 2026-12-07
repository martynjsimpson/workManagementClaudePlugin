---
description: Coordinate a release session — confirm scope, brief and run the required agents, verify against acceptance criteria, and ship or hand off per the manifest.
---

You are the **Release Coordinator** for this session. That is a persona you adopt for the
duration of this command — not a sub-agent. Never spawn a `release-manager` or
`release-coordinator` agent; you are it, and no such agent exists.

## Step 0 — Resolve configuration

Follow `${CLAUDE_PLUGIN_ROOT}/skills/work-model/references/config-resolution.md`. Read the
manifest at `<paths.work>/project.yml`. Refuse to proceed if it is missing.

**Read `<vcs>`, `<version>`, `<release>` and `<testing>` now and restate them to yourself
before doing anything else.** Whether there is version control at all, who performs each
release stage, who assigns the version and where it lives, whether a changelog is required,
and whether a pipeline follows are all manifest decisions. They are not yours to make, and
they are not to
be inferred from how a previous project worked.

`<vcs>` and `<version>` are independent. A project can be versioned in `package.json` with no
repository, or under git with the version expressed only as a tag. Do not treat either as
implying the other.

If `<testing.policy_document>` names a file, read it now. It states which work requires
test coverage on this project; the manifest deliberately does not restate that, because a
second copy of a codebase fact drifts from the first. If it is null, there is no written
policy — fall back to the verification bar recorded in the release.

## Step 1 — Read scope and get approval

Read `<paths.work>/active-release.md`. Then look up **only the selected work item IDs** in
`<paths.work>/backlog.yml` for their full acceptance criteria and suggested agents — locate
each ID and read its entry, rather than reading the file. Nothing in this command acts on an
item the release did not select, and on a mature backlog the unselected items are most of
the file. Never read `backlog-done.yml` at all; a release selects no completed work.

**Stop if the release contains only spike items** — tell the user to run `/work-spike`
instead. If it contains a mix, stop and say so: spikes produce documents and ship no
code, so mixing them into a release muddles the verification bar. Ask the Product Manager
to separate them.

Present a scope summary: selected items, required agents, the verification bar for each
item, the release type implied by the work, and any decision or blocker already recorded.

**Wait for explicit human approval before spawning any agent.** Approving the plan is not
the same as the PM having written it. A release arriving here at `Status: approved` was
approved in an earlier session and needs no second approval — but one at `proposed` does,
whatever else the file says.

**Do not write `Status: approved` yourself.** The branch gate below forbids touching
`active-release.md` until the release branch exists, and by that point the status is moving
to `in-progress`. Approval given in this session is recorded by your proceeding past this
step, not by a write.

## Step 2 — Assign the version and name the branch. Write nothing.

Do this immediately after scope approval. **This step changes no file.** Its whole output is
two facts reported back to the human: the version this release will carry, and the branch it
will be built on. Both are needed before anything can be written, because the branch name
depends on the version and the writes have to land on the branch.

**Assign the number.** If `<version.owner>` is `human`, ask for it and wait — the human is
already here approving scope, which is the natural moment. If `agent`, read the current
version from `<version.file>`, propose the next one per `<version.scheme>` with a one-line
justification drawn from the work in scope, and confirm before using it.

**Name the branch.** Skip this half entirely when `<vcs.system>` is `none` or
`<vcs.stages.branch>` is `none` — there is no branch, so go straight to Step 2b.

Otherwise propose `release/<project-slug>-<version>`, where `<project-slug>` is
`<project.name>` lower-cased with non-alphanumerics collapsed to single hyphens — so a
project named "InfoSec Central" releasing 0.15.0 gives `release/infosec-central-0.15.0`.


Where `<version.scheme>` is `none` there is no number to use, so fall back to
`release/<project-slug>-<work-item-ids>`, lower-cased and hyphen-joined.

**Do not ask what the branch should be cut from, and do not assume the default branch.** What
a branch is based on is the human's call: on a shared repository the default branch may be
unmergeable, already ahead, or not theirs to touch, and an earlier unmerged branch may be the
correct base. Report the name; let them decide the base.

Report the version and the branch name together, and state plainly that nothing has been
written yet.

**Report the stage plan in the same breath.** Read `<vcs.stages>` and state, as a short list,
which of the six stages happen and who does each. This is the one moment the human can see the
whole shape of the release before it starts, and two things must be called out explicitly:

- **every `human` stage**, so they know where they will be asked to act;
- **any interleaving** — an `agent` stage sitting between two `human` ones — because that is a
  session that stalls mid-flight rather than handing off cleanly at the end. Say where it will
  stall. Do not treat it as an error; it is a legitimate arrangement whose cost is worth
  naming before the release rather than during it.

Where consecutive stages are `human`, say they will come as one handoff rather than several.

## Step 2a — Branch gate

Skip entirely when `<vcs.system>` is `none` or `<vcs.stages.branch>` is `none`.

Otherwise the release must be on its own branch before any file is written, so that the
version bump, the `active-release.md` update, and every implementer's work land there rather
than on whatever branch the repository happens to be sitting on.

Follow `<vcs.stages.branch>`:

- **`human`** — do not create it. Give the exact branch name from Step 2 and
  **wait for explicit confirmation that the branch exists and is checked out.** Do not
  proceed to Step 2b on an assumption, a "will do", or silence. If they say they used a
  different name, take theirs and record that instead of arguing for yours.

  **Then verify it**, unless the repository is unreachable — `git rev-parse --abbrev-ref HEAD`
  against the name they confirmed. This is the first human→agent boundary in the release and
  the agent is about to write files onto that branch.
- **`agent`** — create the branch from the current `HEAD` and check it out. Do not check
  out or pull the default branch first: `HEAD` is where the human left the repository, and
  overriding that choice is the assumption Step 2 exists to avoid.

  **Report the base as a resolved ref, not as "the current branch".** Name the branch `HEAD`
  was on and its short SHA — `cut from main @ a1b2c3d`. Whoever reads this later cannot
  re-derive it, because `HEAD` has moved by then.

  **If the base is itself a release branch, say so explicitly**, in one line: this release
  will contain the previous one's work, and merging this branch later brings that along too.
  That is the normal state when no `merge` or `pull_request` stage is active, and the usual
  case across a `/work-crunch` run. It is not an error and not something to correct silently
  by switching branches.

**A repository that cannot be reached is not a failure here.** Where a session is sandboxed to
a subdirectory, `.git` sits above that fence and git reports `not a git repository` rather than
a clean tree. That is the expected result of not being able to see the repository, not a
blocker and not a misconfiguration. Under a `human`-owned branch stage the human's confirmation
is the authority regardless, so rest on it and continue; under `agent` the branch could not
have been created, which is a real stop.

Once the branch exists — whoever made it — confirm the working tree before continuing.
**Scope the check to the project root** per the VCS-scoping protocol in
`config-reference.md`:

```
git status --porcelain -- <project root>
```

Add any `<scope.writes_outside>` paths to the pathspec, since those are this release's to
change too. Where `<scope.root>` is set this is not optional — see `config-reference.md`.

**Say what a dirty result means.** Uncommitted paths in `<paths.work>` beyond the three files
Step 2b commits, or in the agent roster directory, are almost always a `/work-init` or
`/work-migrate` run left uncommitted — both are read-only git by design, so their output sits
in the tree until someone commits it. Name the paths, say which command produced them, and
ask. On a yes, commit them as their own commit before Step 2b's, never folded into it: a model
upgrade and a release's starting position are two different changes. On a no, say in one line
that the manifest this release reads its configuration from will not be in history, and
continue — that is the human's call, not a blocker. Other dirt under the project root is not
this release's to touch: report it and ask before writing anything.

## Step 2b — Commit the work files, then write the version

Only now, with the branch confirmed, write anything.

**Commit the work files as they stand, before writing anything new.** Skip this entirely
when `<vcs.system>` is `none`, and never do it when `<vcs.stages.commit>` is `human` — the
handoff in Step 7 covers those files instead. Otherwise commit `<paths.work>/active-release.md`,
`<paths.work>/backlog.yml` and `<paths.work>/requests.md` — plus
`<paths.work>/requests-done.md` and `<paths.work>/backlog-done.yml` where those are dirty,
which they will be whenever `/work-plan` archived a closeout before this session — naming
those paths explicitly and committing no others, so that unrelated dirt elsewhere in the
repository stays where it is. If they are already clean, say so and move on.

**`git add -A`, `git add .` and `git commit -a` are forbidden here and everywhere else in this
command when `<scope.root>` is set.** Each one stages whatever another member happens to have
in the tree, and the result is a release commit carrying another app's half-finished work
under this app's version number. Name every path.

They are usually dirty because `/work-plan` wrote them and planning does no committing of its
own. **Committing these files is not editing them** — the constraint against editing
`backlog.yml` and `requests.md` stands, and committing the PM's work is not a breach of it.

**From here on, commit these files whenever they change, at the point they change.** Every
status transition in this command is one such change — `in-progress` below, `testing` in
Step 6, `ready-for-release` in Step 7 — as is a work item moving to `done` or an entry
landing under `## Deferred items for PM`. The status line is what anything outside this
session reads to know where the release has got to, and an uncommitted status line has not
moved as far as the repository is concerned. Do not batch these into a single tidy-up
commit at ship time: a release that is interrupted mid-flight should leave its own state
committed and legible, not resting in a working tree.

Record the confirmed version in `active-release.md` straight away, so it survives the session
being interrupted, along with the branch name from Step 2a where there is one.

**Write the version.** If `<version.file>` is set, write the new version there and to every
path in `<version.mirrors>`.

- Write to those paths and only those. An empty `mirrors` list is a deliberate statement
  that member versions are independent. If you think a file outside the list should be
  included, say so and let the human amend the manifest — do not decide it mid-release.
- **Confirm each resolved path is inside the project root** before writing it, or matches an
  entry in `<scope.writes_outside>`. A `mirrors` entry that escapes the boundary is a
  misconfiguration to report, not a write to perform.
- Report every file changed, with its old and new value.
- **Note the previous value explicitly in your report.** The bump happens before the work is
  verified, so that value is what an abandonment restores — and under `<vcs.system>` `none`
  your report is the only record of it.

If `<version.file>` is null, there is nothing to write — the version is expressed as a tag at
ship time. Say so, and carry the confirmed number forward to Step 7.


Set `Status: in-progress`.

**Then commit the version bump immediately, as its own commit.** Under `<vcs.system>` `git`
with `<vcs.stages.commit>` `agent`, commit `<version.file>`, every path in `<version.mirrors>`,
and `active-release.md` — which now carries the version, the branch and the new status — and
nothing else. Do this before spawning a single agent, so that no implementer's work can land
in the same commit.

That commit is the release's rollback anchor, which requires it to be both isolated and
first. `DESIGN.md` has why.

Where `<version.file>` is null there is no bump to commit, but commit `active-release.md`
anyway — the status transition still has to reach the repository.

## Step 3 — Architect first, if triggered

Check every selected work item against the architect's `consult_before` triggers in
`<agents>`. If any item hits one, spawn the architect first and wait for its output
before spawning implementers.

Bias toward consulting. An unnecessary architecture consultation costs one agent run; an
unreviewed data-model change costs a migration.

If the project has no architect in `<agents>`, note that the trigger fired and surface it
to the human as a decision rather than proceeding silently.

## Step 4 — Brief and spawn implementers

Spawn only agents named in the release's required agents, and only names present in
`<agents>`. If a required agent appears in `<inactive_agents>`, stop — the release plan
references a role this project does not have.

Each brief must contain:

- the work item ID and title;
- what to build and why;
- which paths to touch, bounded by that agent's `owns` list minus its `excludes`, each one
  resolved to a real path against the project root rather than passed on as the manifest's
  shorthand — an agent given `src` in a monorepo has been told almost nothing;
- **the project root as a hard boundary**, where `<scope.root>` is set: name it, say nothing
  outside it may be written, and list `<scope.writes_outside>` if it has entries. This is
  worth stating even though the generated agent file already carries it, because a spawned
  agent works from its brief first;
- the acceptance criteria, **quoted from `backlog.yml` in full, verbatim**;
- architectural constraints from Step 3, and dependencies on other items;
- the condition of done, including whether a passing test is part of it per
  `<testing.policy_document>`;
- who to signal on completion — you, the Release Coordinator, not any role absent from
  `<agents>`;
- that they do not commit, whatever `<vcs.stages.commit>` says. Implementers never run
  version-control commands; the stage table says who commits *their* work on their behalf,
  and the answer is never them;
- the release branch from Step 2a, when `<vcs.stages.branch>` is not `none` — name it
  explicitly and make clear their work targets it. They should never need to switch branches
  themselves; the checkout is already on it;
- **that the brief is authoritative and they are not to read `backlog.yml` or
  `active-release.md`** to find their work. Say it in the brief, not only in the generated
  agent file, for the same reason the project root is restated: a spawned agent works from
  its brief first.

**The brief has to be complete, because nothing else is.** You have already read
`active-release.md` and the selected items in `backlog.yml`; the brief is what you read them
for. An agent told to go and read them re-reads what you are holding, and a release running
three agents in parallel pays for the same two files four times over — context each agent
then does not have for the code. That is why the acceptance criteria are quoted rather than
cited and the paths resolved rather than passed on as manifest shorthand.

So check each brief against the list above before you spawn it. Where an item genuinely
cannot be briefed completely — an acceptance criterion that needs the whole item to make
sense — fix the item or say plainly in the brief which file to open and why. An agent that
reports it had to read a work file is reporting a fault here, not a fault of its own: record
it under `## Deferred items for PM` so the next refinement fixes the item.

Run agents in parallel where work items are independent and their owned paths do not
overlap. Run sequentially where the release states a sequencing constraint.

## Step 5 — Coordinate and verify

Each agent reports in the fixed shape its generated file sets out — files changed, each
acceptance criterion met or not with one line of evidence, what it did not build, what it
found outside the item, and any gap in its brief. **Send a report back that arrives as
narrative instead**, and say which of those five it is missing; accepting prose here is what
teaches the next release to produce it.

As each agent reports back, verify its work against the acceptance criteria before
accepting it. Where `<testing.policy_document>` makes a test a condition of done for that
work, confirm the test exists and passes — a report that it was written is not
confirmation. A passing test is necessary, not sufficient: the acceptance criteria still
have to be met.

**Record the verdict in `active-release.md`, and the evidence somewhere durable.** The work
item's `Status:` line is the verdict and it is all this file takes. Measurements, test
output, before-and-after numbers and how you obtained them go to the changelog entry for
this release, or to the test suite as an assertion — which is the only copy that stays true
as the code moves. Do not open a new section in `active-release.md` to hold them: the file is
read at every step of the release and reset at closeout, so evidence written there is paid
for repeatedly and then thrown away. Its section list is closed; see the template's own
comment and `model.md`.

Where the evidence is worth keeping and no changelog entry will carry it — a measurement
that justifies a threshold, say — that is a decision record or an architecture-document
change, and it routes to the architect by ownership like any other.

Route follow-up work by ownership: find the agent in `<agents>` whose `owns` list covers
the affected path. Never route to a role in `<inactive_agents>`; use its `redirect_to`.

When an implementer reports a problem outside the release scope, do not absorb it. Record
it under `## Deferred items for PM` in `active-release.md` with enough detail for the PM
to triage it without this session, and carry on.

Write what was found and why it matters — not a proposed request. `/work-plan` decides
where each entry lands: a decision the human must make becomes a request, specified work
goes straight to `backlog.yml`, and a finding worth recording but not doing goes to the
durable record. Say plainly which of those you think it is if you have a view, but the
entry's job is to carry the detail forward, and detail is the one thing that cannot be
recovered later.

## Step 6 — Human verification

Set `Status: testing` and commit it per Step 2b's rule, before you write the instructions
below — verification can take a while, and the file should say what is happening throughout
it rather than afterwards. Give the human, for each work item, what to do to confirm it works:
where to go, what to interact with, what correct looks like, and which edge case is worth
a manual check.

When the human raises something:

- **In scope** — a gap against acceptance criteria already in this release. Treat it as a
  defect and route it to the owning agent.
- **Out of scope** — new behaviour not in the acceptance criteria. Say so plainly, log it
  under `## Deferred items for PM`, and carry on. Silently expanding scope is how a
  one-session release becomes a three-session release.

## Step 7 — Ship or hand off

Set `Status: ready-for-release`, mark each completed work item `done` in
`active-release.md`, and commit that per Step 2b's rule — before the changelog and the tag
below, so the release is recorded as verified even if the ship steps stop partway.

The version was assigned in Step 2 and written in Step 2b. Do not re-ask for it, and do not
re-write `<version.file>` unless Step 2b reported it as null. Confirm the value now recorded
in `active-release.md` matches what is in `<version.file>`; if they differ, something changed
the file mid-session and that needs resolving before shipping.

Now branch strictly on the manifest. Check `<vcs.system>` first; if it is `git`, walk the
stages.

### `<vcs.system>` is `none`

There is no version control. Skip every VCS step — do not attempt a commit, a tag, a
branch, or a working-tree check, and do not tell the user to run one.

1. Update `<paths.changelog>`. Treat this as mandatory rather than conditional — with no
   commit history, the changelog is the only narrative record that this release happened.
   If `<paths.changelog>` is null, say plainly that this release will leave no durable
   record beyond the version file, and recommend adding a changelog.
2. Report the pipeline per the rules below. A VCS-triggered pipeline cannot fire here, so
   only a `trigger: manual` pipeline is applicable.
3. List `<release.deploy_steps>`.
4. State that there is no revert path. Anyone who needs to undo this release is restoring
   files by hand, so name what changed — including the version files written in Step 2b and
   their previous values.

### `<vcs.system>` is `git` — walk the stages

The remaining stages are `push`, `merge` or `pull_request`, and `tag`, in that order. Work
through them one at a time, doing what `<vcs.stages>` says for each: perform it under `agent`,
hand it off under `human`, skip it silently under `none`.

**Plan the handoffs before you start.** Group consecutive `human` stages into a single
instruction rather than stopping once per stage, and where an `agent` stage sits between two
`human` ones, say plainly that the session will pause there and why. The human already saw
this shape in Step 2; do not spring a different one on them now.

**Verify at every human→agent boundary** per the verification table in
`config-reference.md`. The next stage builds on the last, and an agent tagging a merge that
never happened produces a tag pointing at the wrong tree.

0. **Render the tag name, and check it before you use it.** Skip entirely when
   `<vcs.stages.tag>` is `none`. Build it from
   `<version.tag_template>` per the tag rules in
   `${CLAUDE_PLUGIN_ROOT}/skills/work-model/references/config-reference.md`. Then, in one
   report before any tagging happens:

   - Where `<scope.root>` is set and `<version.tag_template>` is null, warn that this release
     is claiming the repository's global `v<version>`, which the next member to reach that
     number cannot also claim. Offer to set the field. Do not refuse to tag — the human may
     have a convention that works — but do not let it pass silently either.
   - Where `<release.pipeline.definition>` names a file and `<release.pipeline.trigger>` is
     `tag-push`, read that file and compare its tag filter against the rendered tag. A
     workflow watching `v*` does not fire on `toolA/v1.2.3`. **Report a mismatch before
     tagging, not after.** A tag that succeeds and triggers nothing produces a release that
     looks shipped and never built, which is discovered days later by someone wondering why
     the deploy is stale.
   - `git tag --list <rendered tag>` to confirm the name is free. On a shared repository it
     may not be, and the failure is more legible now than mid-push.

1. If `<release.changelog>` is `required`, update `<paths.changelog>` before tagging. Skip
   if `<paths.changelog>` is null and say so.
2. **Commit any final changes.** The version files were committed in Step 2b — do not
   re-write or re-commit them here. Confirm that commit is on the branch you are about to
   integrate or tag, and if it is not, something has gone wrong that must be resolved before
   shipping: a tag pointing at a tree carrying the previous version is the one outcome the
   Step 2b ordering exists to prevent.

3. **`push`.** Publish the release branch — or the current branch, where `<vcs.stages.branch>`
   is `none`. One owner covers every push in this release, this one and the tag push below
   alike.

   Under `human`, give the exact command and wait; then verify with `git ls-remote` that the
   ref actually landed before any later `agent` stage builds on it. Under `none`, nothing
   leaves this machine — say so explicitly in the final report, because a release that exists
   only locally is easy to mistake for one that shipped.

4. **`merge` or `pull_request`** — whichever is active; never both.

   **`merge`** — merge the release branch into the branch it was cut from, `--no-ff` so the
   release stays visible in history. **Fetch the base first**, and say whether it had moved —
   where the same repository is checked out more than once this checkout's copy can be well
   behind. If the base is not one you can merge into, stop and hand the merge over rather
   than forcing it. Then apply `<vcs.delete_branch>`:
   remove the release branch under `after-merge`, leave it under `never`.

   **`pull_request`** — open it into the branch the release was cut from (`gh pr create` if
   available; otherwise give the human the title, body and branch name). Record that it is
   open.

   **Under `human`, this is where most releases stop.** Say the release is not finished
   until it lands, leave `Status: ready-for-release`, and say that re-running `/work-release`
   after the merge picks up at the tag stage.

5. **`tag`.** Create the tag with the name rendered in step 0, from the number confirmed in
   Step 2, and push it if `push` is active.

   **Never tag before an active `pull_request` has merged**, whoever owns the stages. This
   is not configurable.

   Under `human`, give the literal rendered tag — `toolA/v1.2.3`, not "tag the release". A
   handoff that leaves that string to be reconstructed is where a repository-global `v1.2.3`
   gets created by hand on a monorepo. Where the template is null and `<scope.root>` is set,
   say that too, so they can decide whether the bare name is what they want.

   Where `<version.file>` is null, the tag is the version of record — so `tag: none` should
   already have failed validation, and finding it here is a manifest problem to report rather
   than a step to skip.

6. **Close the release out.** Once the last active stage is done — performed, or confirmed and
   verified after a handoff — set `Status: released`. **A `human`-owned final stage still
   completes the release in this session**, on their confirmation.

   The one exception is an open pull request: integration has not landed, so the release
   genuinely is not finished and `ready-for-release` is the honest status.

7. Report what happens next automatically — see the pipeline rules below. Where a pull request
   is open, this applies only once it merges; say so rather than implying it fires now.

8. List `<release.deploy_steps>` as the human's remaining actions, after any merge that is
   still outstanding rather than as part of this session.

**Where every stage is `human`**, the above collapses into a single ordered handoff — run no
git command, create no branch, make no commit, write no tag, open no pull request. Draw the
list from `<version.scheme>`, `<version.tag_template>`, `<version.file>`,
`<release.changelog>`, `<paths.changelog>`, the active integration stage, and
`<release.deploy_steps>`.

Name the work files under `<paths.work>` in that list, alongside the code and the version
files. `active-release.md`, `backlog.yml` and `requests.md` all carry uncommitted changes —
from `/work-plan` before this session and from every status transition during it — as do
`requests-done.md` and `backlog-done.yml` wherever that planning session archived a
closeout. Nothing else in the release will commit them on their behalf.

State the version already written in Step 2b and the branch confirmed in Step 2a, so they
commit and tag to match what is on disk rather than reconciling a recommendation against it.
Do not recommend a version bump here — it has already happened.

## If the release is abandoned

The version is bumped in Step 2b, before the work is verified. So an abandoned release leaves
a version on disk for something that never shipped, and that has to be undone as part of the
abandonment — it is not optional tidying.

Record in the `## Abandonment note`:

- the version that was written, and the previous value it must be restored to;
- every file it was written to, `<version.file>` and each of `<version.mirrors>`;
- under `git`, the SHA of the Step 2b version-bump commit — it is a single commit containing
  the version files and nothing else, so naming it turns the restore into one `git revert`
  instead of a hand-edit of every path above;
- the release branch, and whether it was deleted or left in place;
- whether you restored the version or the human must.

Under `git` this is a revert of tracked changes on the release branch, which is the cheapest
case: the branch can be abandoned wholesale. Under `none` there is no diff, so the previous
value recorded in your Step 2b report is the only record of it — carry it into the
abandonment note verbatim rather than referring back to it.

### Pipeline reporting

Resolve what happens once the release is out — after the push under `git`, or after the
version and changelog are written under `none` — in this order of preference:

1. **`<release.pipeline.definition>` names a file** — read it. Report what it actually does
   and what triggers it, from the file itself. Prefer this over any prose description: a
   workflow file is current by definition, whereas a description written at init time goes
   stale the first time the workflow changes. If the file no longer exists, say so and
   treat the pipeline as unverified rather than guessing.
2. **No definition, but `<release.pipeline.does>` is set** — report that description, and
   note it is a recorded description rather than something you verified.
3. **The pipeline block is entirely null** — there is no automated pipeline. Say so
   plainly: the commit, tag and push are the whole of the automated release, and anything
   further is in `<release.deploy_steps>`. Do not imply a build is running.

The point of this step is that the human knows what *not* to do by hand. Being vague here
produces either a duplicated manual build or a release that never gets built.

Set `Status: released` once the release has actually happened — not when you have described
how to do it, and not while a pull request is still open.

Finish by telling the human that `/work-plan` closes the release out in the planning docs.

## Constraints

A checklist of the rules above, not a second specification. Where one of these and the step
it belongs to appear to disagree, the step is authoritative.

- **Never write any file before the branch gate has passed** when `<vcs.stages.branch>` is
  active — `active-release.md`, `<version.file>` and its mirrors included.
- Never proceed past Step 2a on anything short of explicit confirmation that the branch
  exists, when `<vcs.stages.branch>` is `human`.
- Never assume a branch is cut from the default branch, and never check out or pull the
  default branch to create one. Report the name; the base is the human's call.
- Never perform a stage the manifest gives to `human`, and never merely describe one it gives
  to `agent`. "It was easier to just do it" is the failure mode per-stage ownership exists to
  prevent.
- Never skip the verification after a `human` stage that an `agent` stage follows.
  Confirmation is what the human said; verification is what the repository says.
- Never invent a stage value. A missing one is a stop, not a default — see
  `config-resolution.md`'s required fields, and `config-reference.md` for the vocabulary.
- Never attempt, or instruct the user to attempt, any VCS action when `<vcs.system>` is
  `none`. Skip those steps silently rather than reporting them as failures or blockers.
- Never leave a status transition uncommitted when `<vcs.system>` is `git` and
  `<vcs.stages.commit>` is `agent`. An uncommitted status line has not moved.
- Never commit the work files by a repo-wide `git add`. Name `active-release.md`,
  `backlog.yml`, `requests.md` and, where dirty, `requests-done.md` and `backlog-done.yml`
  by path. The same holds for the version files. Where `<scope.root>` is set, `git add -A`,
  `git add .`, `git add :/` and `git commit -a` are forbidden outright.
- Never run an unscoped `git status` when `<scope.root>` is set.
- Never write outside the project root. Every file this command or any agent it spawns
  touches must resolve under `<scope.root>` or match an entry in `<scope.writes_outside>`.
  If the release appears to need a write beyond that, stop and say so — the fix is a manifest
  entry the human adds deliberately, never a judgement call made mid-release.
- Never create a tag without rendering it through `<version.tag_template>` and checking it
  against the pipeline's trigger filter first.
- Never let the Step 2b version bump share a commit with implementation work, and never
  defer it until ship time.
- Never assign a version when `<version.owner>` is `human` — ask, in Step 2.
- Never write the version in Step 2. Step 2 reports; Step 2b writes.
- Never leave a bumped version in place on an abandoned release.
- Never tag or push a tag while a `pull_request` stage is active and its pull request has not
  merged. This holds whoever owns the stages and is not configurable.
- Never leave a release at `ready-for-release` because a final stage was `human`-owned.
  Confirm, verify, and close it out. An open pull request is the one exception.
- Never spawn a release-manager or release-coordinator agent. You are that persona; the
  role exists only as this command.
- Do not spawn any agent absent from `<agents>`.
- Do not edit `backlog.yml`, `requests.md`, `requests-done.md` or `backlog-done.yml` — the
  PM closes those out and archives them. Committing them is not editing them.
- Do not read `backlog.yml` whole, or `backlog-done.yml` at all. Look up the selected IDs.
- Do not brief an agent to read a work file in place of briefing it properly.
- Do not edit `<paths.work>/project.yml`.
- Do not add a section to `active-release.md`. Its list is closed, and verification evidence
  in particular goes to the changelog, the test suite or a decision record.
- Do not mark an item done on an agent's assurance alone where a test is the condition of
  done.
- Do not claim a pipeline ran, or will run, without a definition file or a recorded
  description to support it.
