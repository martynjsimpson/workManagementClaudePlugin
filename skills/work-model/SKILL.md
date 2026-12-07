---
name: work-model
description: >
  Explains and enforces the project-agnostic Request -> Work item -> Active release -> Done
  work-management model, including the manifest schema at docs/work/project.yml, the exact
  file formats for requests.md / backlog.yml / active-release.md, all valid statuses, and the
  configuration-resolution protocol every command follows. Use when someone asks how the work
  management model works, what a status means, whether something is blocked or deferred, what
  fields a request or work item takes, how to configure project.yml, what belongs in the
  manifest versus a command, or when validating that requests.md and backlog.yml conform to
  the model. Also use before hand-editing any of the work files, so the edit matches the
  required structure rather than drifting from it.
---

# Work model

Authoritative reference for the work-management model and its manifest. Consult this
before answering a question about the model, before hand-editing any work file, and
before adding a project fact anywhere other than the manifest.

## Resolve configuration first

Read `references/config-resolution.md` and follow it. Project facts come from
`<paths.work>/project.yml` and nowhere else. Report a missing manifest rather than
guessing paths.

That document also defines **the two roots** — the VCS root where `.git` lives, and the
project root where this project's world begins — and the path-resolution and VCS-scoping
rules that follow from telling them apart. Read that section before resolving any path or
running any git command; on a repository holding one project the two roots coincide and
nothing changes, but the assumption that they always coincide is wrong on a monorepo.

**The supported schema is `model_version: 5`.** The compatibility gate in
`references/config-resolution.md` is checked before any other field, by every command. A stale
manifest is a stop with a pointer to `/work-init --upgrade`, never an auto-migration.

`references/schema-history.md` holds every earlier era, the keys that identify it, and its
transition forward. Consult it when asked what changed between versions, or when a manifest does
not match its own declaration — `model_version: 2` covers four distinct shapes, so those files
must be identified by their keys rather than their declaration.

## The model

Read `references/model.md` for the full model: the live files and their two archives, the
request and work item field schemas, all three status vocabularies, spike rules, the active
release lifecycle, and the archiving and pruning rules.

Two sections there govern **how** anything in this model is written, and they come before the
field schemas because they decide what the fields are for:

- **"Who reads what"** — three files have human readers (`requests.md`, the READMEs, the
  changelog) and everything else is agent memory, read by the next agent and by a person only
  when they ask an agent to explain it. Agent memory does not have to be readable; it has to
  be explainable on demand, which frees its form and fixes its content.
- **"Fields, not prose"** — for agent memory, a named field beats a paragraph. The cost is
  mostly in having to open a document at all, so the saving is in making it skippable rather
  than shorter. A floor on required fields beats a cap on length, because length gives an
  agent no signal about which prose is load-bearing.

Answer questions about statuses, fields, and lifecycle from that document rather than
from general project-management knowledge. The vocabularies are deliberately specific —
`blocked` versus `deferred`, and `abandoned` versus `cancelled`, both carry precise
meanings that a plausible-sounding paraphrase will get wrong.

## The dividing line

When something looks like it needs recording, decide where it belongs:

| The fact is... | It belongs in |
|---|---|
| true of this project only (paths, boundary, stack, agents, release mechanics, test policy) | the manifest, `project.yml` |
| true of the model on every project (statuses, field schemas, lifecycle) | `references/model.md` — do not edit per project |
| a change to the manifest schema itself | `references/schema-history.md`, plus a `model_version` bump |
| a piece of work someone wants done | `requests.md`, via the `work-capture` skill |
| refined, actionable, ready for an implementer | `backlog.yml`, via `/work-plan` |
| the current delivery scope | `active-release.md`, via `/work-plan` |
| a request or work item that is finished with | `requests-done.md` / `backlog-done.yml`, via `/work-plan`'s closeout |
| a durable record of something shipped | the changelog, git history, tags, tests, code |
| why the system is shaped this way | `<paths.decisions>`, in the required fields — never a code comment |
| why this code is not the obvious thing | a comment, at the code — never a decision record |

If a command or an agent file would have to change to record a project fact, that is the
signal the fact belongs in the manifest instead.

## Validating conformance

When asked to check the work files, or before a planning session on a project last
touched by hand, verify:

- **Structure** — `requests.md` has the legend and the three H2 sections in order — inbox,
  refined, deferred/rejected; `requests-done.md` carries a single `## Done`. Each request in
  either file is an H3 with `Key: value` lines, no bullets or nested headings. A populated
  `## Done` in `requests.md` is a file written before archiving existed: report it as a drain
  for the next closeout, not as a structural failure.
- **Active release sections** — `active-release.md` holds `Version:` and `Status:` as
  top-of-file lines, then only the sections the model lists, plus `## Deferred items for PM`
  while a release runs and `## Abandonment note` on an abandonment. Any other section is
  drift: name it, say where its content belongs — verification evidence to the changelog, the
  test suite or a decision record; copied acceptance criteria nowhere, since `backlog.yml`
  has them — and report the file's line count, because this is the drift that shows up as a
  release file several times the size of the release.
- **Decision-record shape** — where `<paths.decisions>` is set, check each record against the
  required fields: a one-line `Decision:`, a `Forced-by:` naming the constraint, a `Rejected:`
  line per option with the consequence that disqualified it, `Consequences:` and
  `Verification:`. A record missing `Forced-by:` or `Rejected:` can be recited but not
  explained, which is the one thing a decision record is for. Flag a record that decides more
  than one separable question, or that carries implementation detail (schemas, signatures,
  algorithms, per-release task lists) — both go stale silently, because nothing re-reads a
  record whose decision still holds. Flag a missing or stale index too: every record needs a
  line in the directory's `README.md` or `index.md` carrying its number, title and **the
  decision**, so an agent reads one short file instead of the whole tree. Where the project's
  own template has no slot for a required field, report that as a template change for the
  human rather than a fault in each record.
- **Spike documents** — each opens with an `Answer:` line that answers the question the spike
  was commissioned to settle, and its `## Recommendations` are numbered `R1`, `R2`, one number
  per recommendation. A document describing what was looked at rather than what was concluded
  fails this even where both sections are substantial.
- **Archive coherence** — nothing but `done` appears in `requests-done.md` or
  `backlog-done.yml`, and nothing `done` remains in `requests.md` or `backlog.yml`. A
  `partially-done`, `blocked` or `deferred` entry in an archive is a hard finding: those are
  reviewed every session, and an archived one is invisible from now on. A `done` entry still
  live is the lapsed-archiving signal, and its fix is the next closeout.
- **Vocabulary** — every `Type:` appears in `<taxonomy.request_types>`; every work item
  `type` appears in `<taxonomy.work_types>`; every `Priority:` in
  `<taxonomy.priorities>`; every status is valid for its plane.
- **Field names** — requests use `Work items:` (not `Derived work items:`).
- **Paired fields** — `blocked` carries `Blocked on:` / `blocked_on`; `deferred` does
  not; `done` and `partially-done` carry `Done in:` / `done_in`.
- **Provenance** — every work item sets **exactly one** of `source_request` /
  `source_release`, the other being null. Both set is a contradiction and a hard finding.
  `source_release` holds a release version, never a request ID. Neither set is legacy
  rather than invalid — `source_release` is newer than most backlogs — so report it as a
  backfill to do on next touch, not as a failure.
- **Review pressure** — `Reviewed:` / `reviewed` is a single integer with one accompanying
  line, not a list. A request accumulating a dated paragraph per planning session has drifted
  from the model: the count is stored, the history is the commit history, and only a material
  change is appended to `Notes:`.
- **Completion values** — every entry in `Done in:` / `done_in` is a release version or
  `SPIKE: <ITEM-ID>`. Free text such as a bare date is drift: a spike bumps no version, so
  it records the marker instead.
- **Referential integrity** — resolve every reference against the live file **and** its
  archive: every ID in `Work items:` exists in `backlog.yml` or `backlog-done.yml`; every
  non-null `source_request` exists in `requests.md` or `requests-done.md`; every
  `dependencies` entry resolves in either. An ID that resolves only in an archive is correct,
  not dangling — checking the live file alone turns every shipped item into a false finding.
  Every name in `suggested_agents` exists in `<agents>` and not in `<inactive_agents>`.
- **Ownership** — compute effective ownership as `owns` minus `excludes`, expanding globs and
  treating a parent path as covering its children. No path may then belong to two agents.
  This is a hard failure, not a warning: overlapping ownership generates two contradictory
  scope tables that each tell the other agent to keep out, and the deadlock is hard to trace
  back to its cause. A carve-out must be declared on both sides — excluded by one agent,
  owned by another — never left to a most-specific-path-wins convention, because nothing
  downstream enforces one. A path excluded by one agent and owned by none is a gap. Confirm
  every `owns`, `excludes`, and `reads` path resolves against the tree; a typo produces an
  agent that owns nothing, or hands a path back to the wrong owner.
- **Boundary coherence** — resolve every path field against the project root per
  `references/config-resolution.md`, then confirm each one exists. A path that resolved
  correctly under the old repository-root rule and is now missing is the signature of a
  manifest that kept an `apps/toolA/` prefix it no longer needs; say so rather than reporting
  five unrelated missing files. Where `<scope.root>` is set, confirm it names a directory that
  exists and sits inside the repository, and that every leading-slash path in any agent's
  `owns` also appears in `<scope.writes_outside>` — an owned path outside the boundary that
  nothing has authorised is a write the boundary will refuse at the moment it is attempted.
  Confirm each `<scope.writes_outside>` entry resolves and sits outside `<scope.root>`; an
  entry that is already inside the boundary is redundant and reads as a permission that was
  needed once.
- **Tag coherence** — where `<scope.root>` is set and `<version.tag_template>` is null, flag
  it: the project is claiming the repository's global `v1.2.3` and will collide with the next
  member to reach that number. Where the template is set and
  `<release.pipeline.definition>` names a file with `trigger: tag-push`, read that file and
  confirm its tag filter actually matches what the template renders. A workflow watching `v*`
  does not fire on `toolA/v1.2.3`, and that combination ships a release that builds nothing.
- **Stage coherence** — check `<vcs.stages>` against the validity table in
  `references/config-reference.md`, and report every failure at once rather than the first.
  The rules that catch real misconfigurations: `commit: human` with any later stage set to
  `agent` (nothing downstream works without commits); `merge` and `pull_request` both active;
  either active without `branch`; `pull_request` without `push`; `tag: none` with
  `<version.file>` null, which leaves the version nowhere to live. Also flag interleaved
  ownership — an `agent` stage between two `human` ones — not as an error but as a session
  that will stall mid-flight, which the human should know before a release rather than during
  one.
- **Version-control coherence** — if `<vcs.system>` is `none`, then
  `<version.file>` must be set, because a tag is not available to hold the version — and
  `<version.tag_template>` is inert, since there are no tags to name;
  `<paths.changelog>` should be set, because it is the only remaining narrative record; and
  every stage in `<vcs.stages>` must be `none`, since there is no repository to act on. If
  `<vcs.system>` is `git`, confirm a repository actually exists — a manifest claiming git on
  a directory with no repository will make every release hand off to steps the user cannot
  perform. Test with `git rev-parse --show-toplevel`, not by looking for a `.git` directory
  beside the manifest: on a monorepo member `.git` is legitimately several levels above, and
  a bare directory check reports no repository on a project that has one.
- **Hygiene** — two separate signals with two different fixes. `done` items in a live file
  mean archiving has lapsed; the next closeout drains them. `done` items in an archive older
  than the most recent few releases mean pruning has lapsed; suggest `/work-prune`. Report
  the live files' line counts either way — that number is what every session pays to plan on
  this project, and nothing else surfaces it.
- **Schema** — `model_version` matches the supported version, *and* the file's shape agrees with
  its own declaration. A mismatch either way is a stop; the fix is `/work-init --upgrade`, which
  migrates the manifest and regenerates the agents in one pass.

Report findings as a list with a recommended fix for each. Do not silently repair
vocabulary drift: if `requests.md` uses a type the manifest does not list, the manifest
may be wrong rather than the data. Ask which is authoritative.

## Related commands

`/work-init` sets a project up, and `/work-init --upgrade` brings an older manifest to the
current schema before regenerating agents — it runs the `/work-migrate` procedure itself, which
also stays callable on its own when you want that edit reviewed separately. `/work-ingest`
backfills intake from a PRD or other existing material. `/work-plan`
refines and proposes scope. `/work-release` delivers. `/work-spike` runs investigations.
`/work-crunch` runs those three on a loop under a permissions contract agreed up front.
`/work-review-deferred` re-triages parked items. `/work-prune` trims completed history. The
`work-capture` skill handles quick intake.

On a project adopting the model with work already recorded elsewhere, the order is
`/work-init` then `/work-ingest` then `/work-plan`. Ingesting before the manifest exists has no
vocabulary to validate against; refining before ingesting means refining an empty file.
