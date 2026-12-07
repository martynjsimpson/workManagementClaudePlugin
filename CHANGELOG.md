# Changelog

All notable changes to this plugin are documented here. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.0.0/). Versions correspond
to `version` in [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) —
bumping that field is what ships a new version to installed users and, via
the release workflow, tags a GitHub Release.

## [Unreleased]

## [1.7.1] - 2026-12-07

### Changed

- **The model now says who reads what, and only three files have a human reader.**
  `requests.md`, the READMEs and `<paths.changelog>` are written for a person.
  `backlog.yml`, `active-release.md`, both archives, spike documents, decision records, code
  comments and every agent report are agent memory — read by the next agent, and by a person
  only indirectly, when something has diverged and they ask an agent to explain it.

  That indirection is the specification. Agent memory does not have to be *readable*; it has
  to be **explainable on demand**, which frees its form and fixes its content. No narrative,
  no introduction, no restating what the thing is — but months later an agent must be able to
  reconstruct the reasoning rather than re-derive it, so a record stating what was decided
  without what forced it, or without why each alternative lost, fails the first time anyone
  asks why.

  What survives is the instruction to write for a reader without this session's context. Not
  because a person reads it, but because it is the only reliable way to extract the thing
  that is *not* in the code. An agent writing for itself writes the mechanism, which is
  already two lines below.

- **The plugin prescribes required fields instead of asking for less prose.** A length cap is
  unenforceable and gets obeyed in the wrong place: length gives an agent no signal about
  which of its own prose is load-bearing, so one told to be brief cuts the paragraph that
  stops the next session making a mistake as readily as the boilerplate. Two mechanisms
  replace it, both in a new "Fields, not prose" section of the model.

  A **floor** on required fields, because a missing field is visible where a thin document is
  not — and because content that fits no field is content belonging in another file, which is
  how implementation detail stays out of decision records. And **addressability**, because
  the cost of a document is dominated by having to open it to find out whether it matters: a
  record 40% shorter still reads end to end to be dismissed, where the same record with its
  conclusion on line three is dismissed in three lines and nothing was cut.

- **Decision records have a required field set.** `Decision:` as a single line, which is what
  the index quotes; `Forced-by:` naming the constraint that made a decision necessary, without
  which a record can be recited but not explained; `Rejected:` as one line per option with the
  consequence that disqualified it; then `Consequences:` and `Verification:`. `Rejected:` is
  now framed as what it actually does — a re-litigation guard that answers "why not X?"
  without re-deriving it — rather than as fairness to a reader who does not exist.

  Where a project's own decision-record template has no slot for a required field, the
  architect says which fields have no home and offers to update the template as its own
  change, recording the decision in the existing shape meanwhile. One record in the old form
  costs less than a directory with two shapes in it.

- **Spike documents open with an `Answer:` line** — one line stating what the investigation
  concluded, before any heading, for the same reason `Decision:` exists. `/work-spike` briefs
  it, verifies it answers the question rather than describing what was looked at, and refuses
  a document without it.

- **Implementers have a report shape and a rule about comments.** The template had no
  communication section at all, and its step 6 asked for "what you built, what you did not
  build, and anything outside scope" — open-ended, so reports arrived as narrative, which
  costs the coordinator the context it needs for the rest of the release. Reports are now five
  named parts: files changed, each acceptance criterion met or not with one line of evidence,
  what was not built, what was found outside the item, and any gap in the brief.
  `/work-release` Step 5 sends narrative back and says which part is missing.

  And a placement rule, since the plugin previously said nothing about comments: a comment
  says why this code is not the obvious thing. Not what the code does — that is below it, and
  the stale copy will be the comment. Not a decision — that goes to the decision record with a
  pointer here. The test that settles most cases: if the comment would become false when code
  in another file changes, it is in the wrong file. Project-specific commenting conventions
  belong in the agent's `stack` file or `<testing.policy_document>`, not in the plugin.

### Note

`model.md` grew by about 5K in this release. That is deliberate and it is not a per-session
cost: since 1.7.0 no command reads it at Step 0, so it is reference material consulted by
section. The two new sections are the ones that decide what every other field is for, which is
why they sit at the front of it.

One thing was deliberately left verbose: `backlog.yml`'s `summary` and `acceptance`. Those are
quoted verbatim into an implementer's brief, and since 1.7.0 the implementer reads nothing
else — so detail cut there is detail that never reaches the agent doing the work.

## [1.7.0] - 2026-12-06

### Added

- **Completed work is archived out of the live files at closeout.** `requests.md` and
  `backlog.yml` are read at the start of every planning session and consulted through every
  release, so their size is a cost paid on every project for ever — and on real projects
  running this model, most of what had accumulated in them was finished work. Four work items
  in five and three requests in four were `done`, still sitting in files nothing selects
  `done` from.

  `/work-plan`'s closeout now moves them. A satisfied request goes to the new
  `requests-done.md`, a `done` work item to the new `backlog-done.yml`, and no planning,
  scoping or implementation step reads either file. `requests.md` drops to three H2 sections;
  `## Done` moves to the archive. `/work-init` scaffolds both files, and `--repair` creates
  them on a project set up before they existed. No manifest key changed, so there is no
  schema bump and no migration to run.

  Archiving and pruning stay separate, and deliberately so: the archive move is cheap,
  reversible and automatic, while `/work-prune` keeps its durable-record check and its
  human approval because it is the step that removes the last copy. `/work-prune` now works
  on the archives, and drains any `done` entries it finds still live. Three consequences are
  stated in the model: IDs are allocated above the highest in the live file *or* its archive,
  referential integrity resolves across both halves, and `partially-done`, `blocked`,
  `deferred` and `rejected` never archive.

### Changed

- **An agent now works from its brief rather than from the work files.** The generated
  implementer and architect files said "start from `backlog.yml` and `active-release.md`",
  which was the right instruction when a brief was a summary. It no longer is:
  `/work-release` Step 4 and `/work-spike` Step 2 already require the brief to carry the work
  item, the resolved paths, the acceptance criteria quoted from the backlog, the constraints
  and the condition of done. So an agent reading those files was re-deriving what the
  coordinator was holding — and on a release running three agents in parallel, the same two
  files were read four times, costing each agent the context it needed for the code.

  Both templates now say the brief is authoritative, both delivery commands say it in the
  brief as well as the agent file, and the acceptance criteria are quoted in full rather than
  cited. An agent whose brief falls short reads what it needs and **reports that it had to**,
  which makes an incomplete brief visible as a fault in the briefing step rather than a gap
  every agent quietly fills.

- **The work files are read by status, not whole.** Every step in the plugin that touches
  `requests.md` or `backlog.yml` wants a named set of statuses — `blocked` here,
  `inbox`/`needs-refinement` there, `ready`/`needs-audit`/`shippable-candidate` for scope —
  and none of them wants the file. `config-resolution.md` now carries a "Reading the work
  files" protocol with the status each step needs, and `/work-plan`, `/work-release`,
  `/work-spike` and `/work-review-deferred` follow it: locate the entries, read those.
  `/work-release` and `/work-spike` look up only the selected work item IDs and never open
  `backlog-done.yml` at all.

- **`/work-plan` and `/work-crunch` now report the live files' line counts.** Closeout states
  them before and after archiving, and a crunch reports them for the whole run. That number
  is what every session pays to plan on the project, and nothing in the model surfaced it
  before — which is most of why archiving never happened.

- **What every command reads at startup is now separated from what it consults per step.**
  `config-resolution.md` is read before anything else happens, by every command and skill, so
  every line in it is paid for on every invocation. It had grown to carry four things only
  some steps need — the release-stage tables, the git scoping protocol, tag rendering, and the
  degraded-mode exemption only `work-capture` can use. Those move to a new
  `config-reference.md`, read at the step that needs them, and the startup file drops from 385
  lines to 218. What stayed is what resolving a manifest requires: discovery, the schema gate,
  the required fields, the two roots and the path rules.

- **`model.md` is now consulted by section rather than read at Step 0.** `/work-plan`,
  `/work-crunch`, `/work-ingest` and `/work-init` each read it in full "for the field schemas
  and status vocabularies", and between them were paying for the pruning rules, the spike
  rules and the manifest schema every session to use a fraction of it. Each command now
  carries the vocabulary it actually acts on inline — `/work-plan` the two status lists and
  the four distinctions a paraphrase gets wrong, `/work-ingest` the request block it writes —
  and `/work-init` reads it only when conformance turns up something to judge. `model.md`
  remains the authority and is unchanged as a reference; it is no longer a startup cost.

- **`/work-plan` reads the product truth source by section.** It read
  `<project.primary_reference>` whole "before planning any work" — on a real project, one of
  the largest files in the repository, for a session that touches a handful of its sections.
  It now reads the headings and opens only the sections the work in front of it points at,
  via a request's `Source:` or a work item's `evidence`. A request that cannot be placed
  against any section is the finding, not a reason to re-read. The generated
  product-manager agent carries the same instruction.

- **`/work-release` says each thing once.** It carried paragraphs justifying rules stated
  plainly a line above them, and a Constraints block restating most of the file a second time.
  The rationale moved to `DESIGN.md` or went, and Constraints is now labelled as a checklist
  of the rules above, with the step authoritative where the two appear to disagree. No
  instruction was removed or reworded.

  The cut deliberately stopped where rationale **is** the instruction. `/work-crunch`'s Step 1
  warnings are text the command has to say to the human before an unattended run, and
  `/work-plan`'s explanation of why a deferred finding is not a request is what makes the
  triage come out right. Both are untouched.

- **A decision record now records one decision, and keeps an index.** `paths.decisions` is
  read by every architecture consultation and by every implementer whose `reads` covers it,
  and nothing in the plugin said how large a record should be — so on a real project the
  recent records averaged nearly three times the early ones, one of them deciding three
  separable questions across eleven options and closing with a per-release implementation
  plan.

  The generated architect prompt now states the scope rules with the directory: one decision
  per record, each option in a paragraph rather than a section, and no implementation detail —
  schemas, signatures, algorithms and task lists belong in the work item's acceptance
  criteria, the architecture document, or the code, where they do not go stale silently. Every
  record also gets a line in the directory's index carrying its number, title and **the
  decision**, and keeping that current is part of recording the decision rather than a
  follow-up. Any agent whose `reads` includes the decisions directory is now told to read the
  index first and open only what it points at, instead of reading forty records or guessing
  which three matter. The same applies to an architecture document with a table of contents.

  A project's own decision-record template still governs the structure. These rules govern
  the scope.

- **`active-release.md` has a closed list of sections.** The file is re-read at every step of
  the release, on every `/work-crunch` cycle, and then reset at closeout — so anything in it
  that is not needed to *run* the release is paid for repeatedly and then thrown away. On a
  real project it had grown to four times its template's size, carrying two sections the model
  never defined: measurement tables and test transcripts, around a quarter of the file.

  The model, the template, `/work-plan` Step 5 and `/work-release` Step 5 now all say the same
  thing. Verification evidence is a durable record and goes to the changelog entry, the spike
  document, or the test suite as an assertion — the only copy that stays true as the code
  moves. `## Verification bar` states what must be true to call an item done; it does not
  accumulate what was observed. Acceptance criteria are not copied out of `backlog.yml`
  either. Closeout clears any off-list section it finds and reports where the content should
  have gone, and the conformance checks flag one, because "keep it short" is advice nothing
  can enforce while "these sections and no others" is a check.

## [1.6.1] - 2026-09-05

### Fixed

- **The shape of a selected work item in `active-release.md` is now stated, not implied.**
  The file's own template comment showed each item as an H3 heading with plain `Key: value`
  lines, but the comment is written over by the first `/work-plan` and nothing else carried
  the rule: Step 5 listed the fields an item must contain and said nothing about how to lay
  them out, and the model reference described the file by content alone. A planning session
  reading either one had to invent a layout, so the same project produced a list one release
  and a table the next.

  Step 5 and the `## Active release` section of the model reference now prescribe the item
  shape in the same words `requests.md` already uses — an H3 heading carrying the work ID and
  title, then plain `Key: value` lines, not bullets, not a table, not YAML frontmatter — and
  the model reference also states outright that `Version:` and `Status:` are top-of-file
  lines. The reason is `/work-release`, which edits an item's `Status:` in place as delivery
  proceeds: under a table that becomes a cell edit sitting beside the release's own top-level
  `Status:` line, which is what anything outside the session reads.

  Releases already written as tables are untouched and still deliver; the rule applies to the
  next one `/work-plan` writes.

## [1.6.0] - 2026-08-28

### Changed

- **`/work-release` now says what to do about a dirty working tree.** Step 2a told the
  coordinator to run a scoped `git status` and then never said what a dirty result meant, so
  the response was improvised per run. The common case is a `/work-init` or `/work-migrate`
  upgrade — both read-only git by design — whose manifest and regenerated agent roster are
  still sitting uncommitted when the next release starts. Read against Step 2b's instruction
  to commit three named work files and no others, that surfaced as a refusal rather than a
  question, and clearing it took a round trip.

  Step 2a now names the paths, says which command produced them, and asks. On approval they
  are committed as their own commit ahead of Step 2b's — a model upgrade and a release's
  starting position are two separate changes, and folding them together buries one in the
  other. On a decline the release continues, with one line noting that the manifest it reads
  its configuration from will not be in history. Other dirt under the project root stays
  untouched and is reported, as before.

## [1.5.0] - 2026-08-28

### Changed

- **Deferred release findings are no longer all converted into requests.** `/work-plan`'s
  close-out turned every entry in `## Deferred items for PM` into a request in
  `## Inbox / needs refinement`, one for one. A deferred item is written by an agent with the
  code open, so it arrives already specified — and refining an already-specified finding into
  a request and then back out into a work item adds a layer and no information. On a project
  a few months old that one line was producing the majority of the intake file: requests
  phrased as technical instructions, tracing to nothing the human recognised.

  A new **Step 1a** triages each entry into exactly one of three destinations instead. A
  decision only the human can make becomes a request — and anything proposing new user-facing
  behaviour lands here whatever else it looks like, because a finding that specifies a feature
  is not the same as anyone having asked for one. Specified work needing no human input goes
  straight to `backlog.yml`. A finding worth recording but not doing goes to the durable
  record, named in the report rather than parked in the backlog.

  Entries sharing a cause or a file are merged first, into one work item with several
  acceptance criteria. Grouping happens at the work item; it never invents a parent request
  that nobody asked for.

- **`Reviewed:` replaces the per-session note rather than appending to it.** Nothing ever
  instructed sessions to append a dated paragraph to `Notes:` at each re-check, and nothing
  told them not to, so they did — on one project `Notes:` reached 73% of the intake file, one
  request carrying 48 restatements of itself. The transcript was storage for what is really a
  counter, in files that are version controlled and already hold that history in their commits.

  A re-check now overwrites `Reviewed:` with an incremented count and adds nothing to `Notes:`.
  The carve-out is a material change — the question changed shape, a new constraint appeared,
  an adjacent decision overtook it. "Unchanged, still waiting" is not one.

### Added

- **`source_release` on work items, alongside `source_request`.** Exactly one is set: an item
  traces either to a human ask or to the release that found it. Two keys rather than one
  free-text field, because the difference answers a question worth asking regularly — every
  item with a `source_release` and no `source_request` is work nobody asked for. Most is
  legitimate upkeep; some is scope arriving through the back door, and the split makes that a
  grep instead of a full read of the backlog.

  Additive: an existing item with neither key is legacy, not invalid, and is backfilled when
  next touched rather than swept.

- **A step that actually processes spike recommendations.** `/work-spike` and `/work-crunch`
  both told the human to run `/work-plan` to turn recommendations into requests and backlog
  items, and `/work-plan` had no step that read a spike document — it knew the word "spike"
  only as a completion-value format. The handoff worked by improvisation, which is why on one
  project all seven spike documents were cited dozens of times across the work files and not
  one was referenced by an `evidence:` field.

  **Step 1b** runs over the spikes closed out in that session only, and triages each
  recommendation the three ways Step 1a defines. Three things differ, each following from a
  spike having been commissioned rather than stumbled upon: work derived from a recommendation
  **inherits the spike item's own provenance** — the request that asked the question, or its
  `source_release` — so the chain stays legible and spike output correctly stays out of the
  "nobody asked for this" audit; declining a recommendation costs nothing, because the document
  is already the durable record; and **every recommendation is accounted for** in the report,
  by work item, request, or an explicit decline with a reason. Silence is not an outcome.

  **Spike recommendations are now numbered `R1`, `R2`, …**, one number per recommendation,
  enforced by `/work-spike` when it verifies the document and required before it is accepted.
  Step 1b's guarantee that every recommendation is accounted for is a count rather than a
  judgement only if the recommendations can be counted; a document whose recommendations run
  as continuous prose loses them quietly, and later, when nobody can tell what was missed.
  Sub-points beneath a recommendation are cited as `R6 item 5` and are detail within it, not
  separate recommendations. Numbers are stable once written, which is what lets `evidence`
  cite `<paths.spikes>/<ITEM-ID>.md R4` and stay true. Step 1b numbers an older document's
  recommendations as it triages them rather than rejecting work that is already finished.

  There is deliberately no `source_spike` key. Provenance asks one question — was this asked
  for, or found — and a spike is a route between an ask and the work it leads to, not a third
  origin. `evidence` carries the document path and section.

- **`Parked since:` / `Reviewed:` on requests, `parked_since` / `reviewed` on work items**, and
  an escalation at five. Once an item has been re-checked five times unchanged, restating it
  stops being an acceptable outcome: the next review must put three options to the human — do
  it now, reject it, or park it against a named trigger — and say the count out loud, because
  the count is the argument. **Reject is offered in those words.** An escalation that only
  offers "do it" or "keep waiting" is asking the same question a sixth time.

  This makes an emergent behaviour into a guaranteed one. Sessions had begun noticing the
  pattern by counting their own previous notes — "open and unanswered for twenty-four
  close-outs" — which worked, but degraded as the notes grew and reset silently whenever anyone
  tidied them. Storing the count means compressing the file no longer destroys the pressure.

- **A request-voice rule for `Title:` and `Summary:`.** State the effect, not the mechanism;
  identifiers and paths go in `Notes:`; and a request that asks the human a question ends its
  `Summary:` with that question rather than burying it partway down `Notes:`. `/work-plan` and
  `/work-review-deferred` fix the voice of any request they touch, moving displaced detail into
  `Notes:` rather than discarding it. The rule binds hardest on agent-written requests, which
  are drafted in the voice of the session that found the problem rather than that of the person
  who has to decide about it.

## [1.4.1] - 2026-08-18

### Fixed

- **Upgrading a `model_version: 3` manifest could not reach 5.** Era D's transition in
  `schema-history.md` listed only the moves to era E — `scope`, `version.tag_template` — and
  stopped. Its heading had been renamed to "To reach F" when era F was added, but the stage
  expansion underneath it never was. So `/work-init --upgrade` on a version-3 manifest would
  add the `scope` block, add `tag_template`, write `model_version: 5`, and leave `vcs.owner`
  and `vcs.branching` in place with no `vcs.stages` at all.

  It failed safely rather than silently: `/work-migrate` Step 5 verifies against the shape
  cross-check, which requires a `stages:` map, so the migration stopped and left the backup
  in place. But a failed migration needing diagnosis is not an upgrade path, and era D is the
  most-used one — it is what every project not yet on 1.3 is running.

  Eras C, B and A were unaffected; each already said "chain through D → E → F" explicitly.
  Only the era directly below the new one was wrong, which is precisely the entry whose
  heading rename looks sufficient and is not.

- **Two rules added for introducing a schema era**, because this failure recurs by
  construction. Adding an era now requires fixing the era immediately below it — which had no
  transition before, having been current — and walking every era bottom-up, following each
  chain literally rather than trusting its heading. All five chains were re-verified against
  the current schema.

## [1.4.0] - 2026-08-18

### Added

- **Per-stage release ownership.** `vcs.owner` asked one question — agent or human — and
  `vcs.branching` bundled *whether* each version-control action happens with *which* set of
  them happens at all. Between them they offered three shapes out of roughly fifteen sensible
  ones, and none of the obvious wants was expressible: cut the branch yourself while the agent
  commits and opens the pull request; push a release branch and stop; never tag at all because
  the version lives in `package.json` and the pipeline fires on a branch push.

  Enablement and ownership are one question asked twice, so `model_version: 5` replaces both
  fields with `vcs.stages` — six stages, each valued `none | agent | human`:

  ```yaml
  vcs:
    stages:
      branch: human        # you cut it
      commit: agent        # the release coordinator commits
      push: agent          # and pushes
      merge: none
      pull_request: agent  # it opens the PR
      tag: none            # nobody tags
    delete_branch: after-merge
  ```

  `none` = it does not happen. `agent` = the release coordinator performs it. `human` = the
  session stops, states exactly what to run, waits for confirmation, verifies it landed, and
  continues.

- **`vcs.delete_branch`**, so a merged release branch can survive. Previously forced.

### Changed

- **`command` is now `agent` throughout**, in `vcs.stages.*` and `version.owner` alike.
  `command` was internal jargon leaking into a user-facing value. The word names *who acts* —
  the AI rather than the human — and never authorises spawning a sub-agent: the release
  coordinator remains a persona `/work-release` adopts. `testing.agent` uses the word in its
  other sense, naming a roster member, and the two do not interact.
- **Tag timing is derived, not declared.** Because tagging follows integration in the stage
  order, a `human`-owned merge defers the tag until it lands — which is exactly what the old
  `branching: pr` mode did by special case. No timing field was needed.
- **`/work-release` walks the stages** instead of branching on three presets. It reports the
  whole stage plan in Step 2, before anything is written, and names any interleaved ownership
  — an `agent` stage between two `human` ones — as a session that will stall mid-release.
  Consecutive `human` stages collapse into one handoff rather than several waits.
- **Every human→agent boundary is verified, not trusted.** The branch gate already insisted on
  confirmation "not on an assumption, a 'will do', or silence"; that standard now applies at
  every boundary, with a per-stage verification table. An agent about to tag a merge it did not
  perform confirms the merge actually landed first.
- **A `human`-owned final stage completes the release in-session.** Previously the
  pull-request flow required a second run to move the status line, which left it at
  `ready-for-release` indefinitely whenever nobody came back — and that line is the release's
  external interface. An open pull request remains the one honest exception.
- `/work-crunch` refuses when **any** stage is `human`, naming the offending stages, rather
  than checking a single `vcs.owner`. A `human`-owned push or tag strands an unattended run
  just as completely as the branch gate did, and later in the cycle.
- `/work-init` settles stages by offering **named shapes** — trunk, release branch, pull
  request, "you cut branches and I do the rest", "you own the repository" — and writes the six
  fields explicitly. There is deliberately no preset field in the schema; that would re-bundle
  what the stage table exists to unbundle. Tagging is asked separately, because `tag: none` is
  an ordinary answer a preset should not quietly decide.
- Generated agent files resolve `{{VCS_CONSTRAINT}}` from `vcs.stages.commit` alone. It is the
  only stage an implementer's work depends on; enumerating the other five is noise.
- **Release branches that never integrate now say so.** `branch: agent` with no `merge` or
  `pull_request` is a valid shape — cut, commit, push, stop — but a release branch is cut from
  the current `HEAD` and nothing checks out the base afterwards, so the next release branches
  from the last one. Across several releases that is a linear stack rather than independent
  branches, and merging the newest brings the older ones along. It is invisible in a single
  manual release and easy to inherit unknowingly from a loop.

  `/work-release` now reports the base as a resolved ref — `cut from main @ a1b2c3d` — rather
  than as "the current branch", because `HEAD` has moved by the time anyone reads the report.
  Where the base is itself a release branch it says so explicitly and names the consequence.
  `/work-crunch` warns before a multi-release run in this configuration and offers to cap the
  budget at one, taking the answer either way rather than capping itself.

### Unchanged by design

Tagging before a pull request merges remains unsupported and is not configurable. The tag would
point at a commit that may never reach the base branch, or that a squash or rebase rewrites out
from under it.

### Migration

`/work-init --upgrade` expands the two old fields into the six new ones. It is a mechanical
table lookup — all six combinations of `vcs.owner` and `vcs.branching` have exactly one
destination each, and nothing needs a human decision. The full table is in
`skills/work-model/references/schema-history.md`.

`/work-migrate` shows the expansion as a table rather than a list of renames, since one answer
becoming six is not otherwise legible, and offers — once, without pressing — to change any
stage now that per-stage ownership is expressible for the first time.

## [1.3.0] - 2026-08-18

### Added

- **Monorepo support, via a project boundary that is separate from the repository.** The model
  assumed a project *was* a repository, and every path resolved against the repository root.
  On a monorepo that assumption failed in six places at once: a clean-tree check reported a
  sibling app's uncommitted work as this project's dirt, `/work-init` surveyed every member's
  version file, every ownership path had to carry an `apps/toolA/` prefix, `/work-ingest` swept
  another team's `TODO.md` into these IDs, `/work-prune` read a tag history belonging to
  several projects, and `v1.2.3` was a name the whole repository shared. Those were one
  problem — two roots treated as one — so `model_version: 4` adds a `scope:` block naming the
  second:

  - `scope.root` is the project root relative to the VCS root, or null for an ordinary
    single-project repository, which is the default and preserves existing behaviour exactly.
  - **Every path field now resolves against the project root**, with a leading slash anchoring
    to the VCS root as it does in `.gitignore`. A member's manifest therefore reads
    byte-identically to the standalone version of itself; lifting the app into its own
    repository changes one line.
  - `scope.writes_outside` lists the paths outside the boundary this project may write —
    empty by default. Writes are fenced, reads are not: building against a shared package
    means reading it, while writing to a sibling app being edited in another checkout is the
    actual hazard.
  - `scope.agents_dir` chooses between `<scope.root>/.claude/agents/` and the repository root,
    and agent names gain the project slug as a prefix so two members' rosters cannot be
    confused for each other.

- **`version.tag_template`, because a tag name is repository-global.** The first time two
  members both reach 1.2.3, the second cannot tag at all. The field takes `{version}` and
  `{slug}` — `"toolA/v{version}"` — and defaults to null, which renders the bare version as
  before. `/work-init` reads the existing `git tag` list and offers whatever convention the
  repository already follows rather than inventing one.

  Both `/work-init` and `/work-release` **cross-check the rendered tag against the pipeline's
  trigger filter before anything is tagged**. A workflow watching `v*` does not fire on
  `toolA/v1.2.3`, and a release that tags cleanly, builds nothing and looks shipped is the
  failure here that nobody notices for days.

### Changed

- Every git check is now scoped to the project root — `git status --porcelain -- <root>` —
  across `/work-init`, `/work-release`, `/work-ingest` and `/work-migrate`. `git add -A`,
  `git add .`, `git add :/` and `git commit -a` are forbidden outright where `scope.root` is
  set; every staged path is named and confirmed inside the boundary first.
- Version control is now detected with `git rev-parse`, not by looking for a `.git` directory
  beside the manifest. The old test reported "no version control" on a monorepo member, whose
  repository legitimately sits several levels above it.
- Discovery reports sibling projects instead of an unmanaged repository. Walking up from a
  monorepo root correctly finds no manifest while several sit two levels down, so
  `config-resolution.md` now scans downward before declaring the repository unmanaged, and
  names what it found rather than picking one. Selecting a member on the human's behalf is how
  work lands in the wrong project; the working directory is the unambiguous statement of
  intent, which is why there is no `--project` flag.
- `/work-release` fetches the base branch before merging into it and reports whether it had
  moved. Where the same repository is checked out twice — the usual arrangement when two of
  its apps are worked in parallel — merging onto a stale ref silently builds a release on a
  tree nobody has.
- `/work-prune` filters the tag history by `version.tag_template`. Reading it unfiltered gives
  a version history belonging to several projects, and a cutoff drawn from that prunes the
  wrong things in both directions.
- `/work-crunch` states the boundary back as part of its pre-flight facts, warns when an
  unattended run would claim repository-global tags, and may never widen
  `scope.writes_outside` to make a cycle proceed.
- Generated agent files carry the boundary as a paragraph before their owned-paths list and as
  the first row of the scope table — one catch-all row rather than an enumeration of sibling
  directories, which would go stale the day another is added. Owned paths are rendered
  resolved rather than in the manifest's project-relative shorthand: the manifest is written
  to stay portable, a prompt is written to be acted on.

### Migration

`/work-init --upgrade` brings a `model_version: 3` manifest to 4. On an ordinary repository
the change is purely additive — `scope.root: null`, `writes_outside: []`,
`agents_dir: project`, `tag_template: null` — and no path is rewritten.

Where the manifest is found *below* its repository root, it is a monorepo member that has been
managed as a whole repository. `/work-migrate` says so, proposes the `scope.root`, and offers
to strip the now-redundant prefix from every path, showing the full before/after list first. It
will not do it silently: a wrong root breaks every ownership table at once.

## [1.2.2] - 2026-08-13

### Fixed

- The work files were never committed by a release. `/work-release` committed code and
  version files and left `active-release.md`, `backlog.yml` and `requests.md` in the working
  tree — including the planning state `/work-plan` had written before the session, which the
  release branch simply carried across uncommitted. So a status line could move correctly on
  disk and still never move for anything reading the repository, and an interrupted release
  left its own state in a working tree rather than on the branch. `/work-release` Step 2b now
  commits those three files immediately after the branch gate and before the version bump, so
  the release's starting position is its own commit and the bump reads as a bump; every status
  transition after it is committed as it happens rather than batched into a tidy-up at ship
  time. `/work-spike` does the same for its transitions alongside the spike documents. Both
  name the paths explicitly rather than sweeping the tree, so a monorepo's unrelated changes
  stay put; both do nothing where `<vcs.system>` is `none`; and where `<vcs.owner>` is `human`
  the work files are now named in the handoff, which previously listed only code, version
  files and the changelog.

- The version bump was not committed when it was made. Step 2b wrote `<version.file>` and its
  mirrors before any agent was spawned — deliberately, so everything built in the session
  carries the shipping number — but the commit came at ship time, by which point the bump was
  mixed into whatever the implementers had produced. It now commits immediately and on its
  own, before the first agent is spawned, making it the first release-owned commit on the
  branch: the anchor a rollback rewinds to, the commit a bisect lands on, and a single
  `git revert` for an abandoned release rather than a hand-restore of every versioned path
  from a value buried in a session report. The abandonment note now records that commit's
  SHA, Step 7 confirms it is on the branch being tagged rather than re-committing the files,
  and `/work-crunch` names it when it stops a failed cycle.

## [1.2.1] - 2026-08-12

### Fixed

- A spike release left `active-release.md` sitting at `Status: approved` for the whole run.
  `/work-spike` wrote the status exactly once, as a prose line at the top of its wrap-up
  step, where `/work-release` writes it three times as its own instruction — so the release
  had no `in-progress` state at all, and its single transition to `ready-for-release` was
  the most droppable line in the command. Beyond leaving nothing outside the session able
  to tell a running spike from an idle one, the failure mode was quiet and compounding:
  `/work-plan`'s closeout keys off the top-level status alone, so at `approved` it skipped
  closeout entirely and refined-and-proposed straight over the release, leaving the spike's
  work items un-`done` in `backlog.yml` and their requests without their `SPIKE: <ITEM-ID>`
  completion value. `/work-crunch` reads `approved` as "run the delivery step", so an
  interrupted spike release was also a candidate to be run again from the top —
  `/work-release` gets that protection from its `in-progress` write, and spikes had no
  equivalent.

  `/work-spike` now sets `in-progress` before the first spike is assigned and
  `ready-for-release` as the first action of its wrap-up, both as constraints rather than
  passing mentions, giving `approved → in-progress → ready-for-release` against a code
  release's `approved → in-progress → testing → ready-for-release`. `/work-crunch` verifies
  the status actually reads `ready-for-release` before closing out, rather than asserting
  both delivery paths end there, and stops if a delivery step left it behind. The
  `work-model` skill and the `active-release.md` template now state that the top-level
  status is the release's external interface and that per-item statuses are not a
  substitute for it.

- `Status: approved` had no defined writer. `/work-plan` writes `proposed`, `/work-release`
  requires approval to exist but cannot record it — its branch gate bars writing
  `active-release.md` before the release branch exists — and `/work-crunch` said to "record
  the approval" without saying where. The value was reached by inference, which is fragile
  for a state `/work-crunch`'s entry table resumes from. `/work-plan` now writes it when the
  human approves in that session, `/work-crunch` writes it when its contract approves,
  `/work-release` is explicitly barred from it, and the model documents which command owns
  the transition.

## [1.2.0] - 2026-08-12

### Changed

- `/work-plan` no longer turns a release's "Out of scope" section into a second backlog. The
  section was defined in one line — "what a reasonable reader might assume is included but is
  not" — with no admission test and nowhere else for the PM to put its reasoning about the
  candidates it passed over, so in practice it filled up with every unselected `ready` item and
  its rationale. That duplicated `backlog.yml`, went stale as soon as it was written, and was
  read on every cycle by `/work-release`, `/work-spike` and `/work-crunch` as part of the
  implementer briefing. The definition now carries an explicit admission test, a prohibition on
  listing unselected backlog items, and a size expectation ("None." is a correct answer), in
  both the command and the `active-release.md` template. The reasoning that was landing there
  now has a home: Step 5's proposal report covers what else was ready and why it was not
  chosen, in the chat rather than in the file.

- Documentation only, no behaviour change. The README now opens with the model itself — the
  flow, the four work files, and the three status planes — before install and setup, and the
  command table is ordered as you meet the commands (set up, backfill, the delivery loop,
  then maintenance) rather than arbitrarily. The design rationale that made up roughly a
  third of the README moved to a new [DESIGN.md](DESIGN.md), linked from the sections that
  depend on it, so the README stays a reference and the reasoning stays available in full.

## [1.1.0] - 2026-08-11

### Added

- `/work-crunch` — runs plan → deliver → close out on a loop, so a backlog can be worked
  through in one sitting instead of one command at a time. It drives the existing commands
  rather than reimplementing them: each cycle reads `work-plan.md` and then either
  `work-release.md` or `work-spike.md` and follows it as written, so there is no second copy
  of the release logic to drift. Both delivery paths end at `ready-for-release`, so closeout
  is identical either way.

  Permissions are asked once up front — release budget, scope auto-approval, release size,
  version bump rule, manual-verification pause, spike confirmation, and a run-scoped
  `version.owner` override where the manifest reserves numbering for the human. Those answers
  are scoped to the run and never written to `project.yml`.

  It refuses to run where an unattended loop cannot be safe: `vcs.owner: human` stops at
  `/work-release`'s branch gate by design, and a run without a required changelog leaves no
  durable record of what it shipped. Under `vcs.branching: pr` it caps itself at one release,
  since the merge is the human's to time. A null `testing.policy_document` combined with no
  manual verification is a hard warning requiring explicit confirmation.

  Stop conditions are checked after every cycle: budget reached, backlog exhausted,
  verification failed, no measurable progress (the shippable work-item ID set unchanged, or a
  proposal repeating the previous cycle's items), a major version bump, or an architect
  trigger with no architect on the project. On failure it stops and leaves the release exactly
  as it stands — it never marks a release `abandoned`, reverts code, or restores a version.
  It never guesses a product decision either; a question with no human to answer it stays
  parked as a `needs-refinement` request and is surfaced in the final report.

  Spike work is a first-class path through the loop, not an exclusion. Because `/work-release`
  refuses a release containing spikes and `/work-spike` refuses one containing anything else,
  a mixed proposal would deadlock the loop from both sides — so planning selects all-spike or
  all-code scope for a given cycle, never both.

  The run is resumable: an interrupted crunch is re-entered by running the command again,
  which resolves its entry point from `active-release.md`. An `in-progress` or `testing`
  release found on entry stops and asks rather than resuming blind, since which agents
  completed is unknowable from the file.

### Fixed

- Completion of a spike had no defined value for `Done in:` / `done_in`. The field is
  specified as a release version, and a spike bumps none — so agents improvised prose like
  `spike completed 2026-08-03 (no release/code change)` into a field every other item parses
  as a version. Spike completion is now recorded as `SPIKE: <ITEM-ID>`: a fixed, comparable
  form that points at the work item whose document is the actual deliverable. The ID is
  stored rather than the path, since `<paths.spikes>/<ITEM-ID>.md` is derivable and a stored
  path goes stale the first time that setting moves. A `done_in` may hold both forms — a
  request satisfied by an investigation and then an implementation carries a spike marker
  alongside a version.

  This also fixes a false positive in `/work-prune`. Its Step 3 verifies each candidate
  appears in the changelog before removing it, so every spike-completed item was reported as
  a changelog gap, sending the human to add an entry that must not exist. Prune now checks
  the right durable record for a `SPIKE:` marker — that the spike document exists with both
  required sections — and never age-gates a marker against the version cutoff, since it has
  no version to compare. Legacy free-text values are listed for correction rather than
  interpreted; `/work-plan` rewrites them to the current form as it closes items out.

## [1.0.1] - 2026-08-11

### Fixed

- `/work-plan`: `blocked` requests were checked every planning session, but `partially-done`
  requests had no equivalent — once a request's remaining scope wasn't turned into a new
  request or work item on the spot, nothing ever came back to it, so it just accumulated
  silently. Added a dedicated step that checks every `partially-done` request each session,
  drafts a fresh inbox request for remaining scope that isn't already tracked, and corrects
  requests misfiled outside `## Refined requests`. Documented the same in `model.md` and
  `templates/requests.md`.

## [1.0.0] - 2026-08-10

First stable release. The model (schema `model_version: 3`) and command surface are
considered settled — this and future 1.x releases are docs, templates, and tooling
polish rather than behavioral changes, unless a changelog entry says otherwise.

### Added

- `SECURITY.md` — how to report a vulnerability privately, and the supported-versions
  policy (latest release only, via auto-update or `/plugin update`).

### Fixed

- `/work-init`: the "survey the repository" instruction got stranded under the `Step 1a`
  heading added in 0.9.0, positioned *after* Step 1a's own conclusion ("continue directly
  into Step 5"). An agent upgrading a stale manifest would hit a dangling, contradictory
  survey instruction on the way out. That survey only ever applies to the no-manifest path
  that reaches Step 2's interview, so it's now Step 2's lead-in instead, where it's
  unambiguous.
- `work-capture` skill: a broken line wrap left "malformed," orphaned on its own line
  mid-sentence, also from 0.9.0. Rejoined into one sentence.

### Changed

- Trimmed `templates/active-release.md`'s HTML-comment block by about a third. It's hidden
  from rendered Markdown, but still re-read by `/work-plan` and `/work-release` on every
  load, and most of its version/branch-ordering detail duplicated `/work-release`'s own
  Steps 2 through 2b almost verbatim. Kept the section skeleton in full — it's the actual
  scaffold `/work-plan` writes from — and compressed the status legend and version/branch
  paragraphs to pointers at the authoritative source. Same pass as `project.yml`,
  `backlog.yml`, and `requests.md` in 0.9.1/0.9.2.

Pre-v1.0 audit pass: read every command, skill, and template end to end looking for stale
cross-references, leftover verbosity, and formatting glitches. No field, status, or behavior
changed beyond the Step 1a fix above — doesn't require a schema bump.

## [0.9.3] - 2026-08-10

### Fixed

- Release workflow: bumped `actions/checkout` from `v4` to `v7`, clearing the "Node.js 20
  is deprecated" warning. Node 24 support landed in `actions/checkout@v5.0.0`; `v4` still
  ships a Node 20 action, so it was being force-run on a runtime it wasn't built for. No
  behavior change, just a clean run.

## [0.9.2] - 2026-08-10

### Changed

- Trimmed `templates/backlog.yml`'s field-reference comment from a full per-field
  description list (duplicating `model.md`'s annotated schema almost verbatim) to a
  compact field list pointing at the `work-model` skill for semantics. Kept the
  `blocked`/`deferred`/`done` rules in full since commands actually enforce them.
- Reformatted `templates/requests.md`'s status legend from prose bullets to a table,
  matching how `model.md` itself presents the same statuses, and tightened the intro.
  The legend stays complete — the model requires it at the top of every `requests.md` —
  just more compact.

Both files are live working files, not one-time scaffolding, so their comments get
re-read on every load; this is the same "say what to put where, point elsewhere for the
why" pass as `project.yml` in 0.9.1. No field, placeholder, or status changed — verified
`backlog.yml` still parses to the same data and every `{{PLACEHOLDER}}` is intact. Doesn't
require a schema bump.

## [0.9.1] - 2026-08-10

### Changed

- Trimmed the comments in `templates/project.yml` by about a third. The `vcs`,
  `version`, and `release` blocks had grown into essays duplicating rationale
  that already lives in the README and the `work-model` skill; this file
  lives in every adopting project, so it now says what to put where and
  points elsewhere for the why. `model_version`'s comment no longer carries
  plugin-maintainer instructions (schema-history.md already has those).
  No field, default, or structure changed — this does not require a schema
  bump, and existing manifests are unaffected.

## [0.9.0] - 2026-08-10

### Added

- `/work-init --upgrade`, an alias for `--repair` with identical behavior.

### Changed

- `/work-init --repair`/`--upgrade` now runs the schema compatibility gate before doing
  anything, instead of skipping straight to agent regeneration. A stale manifest no longer
  risks a silent misread from a moved key — it's the one condition that previously slipped
  past the gate every other command enforces.
- When it finds a stale manifest, `/work-init --repair`/`--upgrade` now performs the
  `/work-migrate` procedure itself, in the same session, before regenerating agents — so
  upgrading after a plugin version bump is one command instead of two you have to know to run
  in order.
- `config-resolution.md`'s schema-gate messages, and every other pointer to a stale schema
  across the commands and skills, now recommend `/work-init --upgrade` instead of bare
  `/work-migrate`.

`/work-migrate` is unchanged and still directly callable — for reviewing or controlling the
manifest edit on its own, separate from agent regeneration.

## [0.8.2] - 2026-08-10

### Changed

- Simplified the license from MIT + Commons Clause to plain MIT.

## [0.8.1] - 2026-08-10

### Added

- Release automation: a workflow tags a GitHub Release whenever `version`
  bumps in `.claude-plugin/plugin.json`, using the matching section of this
  file as release notes.

## [0.8.0] - 2026-08-10

### Added

- Initial public release, commands: `/work-init`, `/work-ingest`,
  `/work-migrate`, `/work-plan`, `/work-prune`, `/work-release`,
  `/work-review-deferred`, `/work-spike`.
- `work-model` and `work-capture` skills.
- Templates for `project.yml`, `requests.md`, `backlog.yml`,
  `active-release.md`, and the `.claude/agents/*.md` roster.
- Repo restructured to also serve as a self-hosted plugin marketplace
  (`.claude-plugin/marketplace.json`), so it installs via
  `/plugin marketplace add` instead of distributing the `.plugin` file
  by hand.
- MIT + Commons Clause license.
