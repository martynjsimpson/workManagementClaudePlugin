# The Work Management Model

A small, repo-local delivery model for AI-supported development. It exists to answer
four questions and nothing more:

1. What have we noticed, wanted, or asked for?
2. What actionable work has been refined from those asks?
3. What are we actively building and releasing now?
4. What has shipped?

```text
Request -> Work item -> Active release -> Done
```

There are no slices, batches, phases, or side-car planning documents. A selected group
of work items **is** the active release. The model is intentionally small so it can be
replaced by an issue tracker later without losing anything.

## Project-agnostic by construction

Every project-specific fact — name, paths, ID prefixes, type vocabulary, agent roster,
release mechanics, test policy — lives in one manifest at `<paths.work>/project.yml`.
This document describes only the parts that are the same on every project.

Values written as `<key>` below are manifest lookups. Never substitute a literal path,
project name, or agent name from memory.

## A project is not always a repository

The model manages **a project**, which may be a whole repository or one member of a larger
one — an app in a monorepo, a package in a workspace. `<scope.root>` says which: null for a
whole repository, a path like `apps/toolA` for a member.

Two roots follow from that, and they are not the same thing:

- the **VCS root**, where `.git` lives. Branches, tags, pushes and merges are repository-wide
  by nature and happen here.
- the **project root**, where this project's world begins and ends. Every path in the manifest
  resolves against it, and nothing writes outside it.

Where a project is a whole repository the two coincide, which is why the distinction can go
unnoticed for a long time and then matter all at once. `config-resolution.md` holds the
resolution rules and the write boundary; read it before resolving a path. The git scoping
that follows from the distinction is in `config-reference.md`, read when a git command is
about to run.

The consequence for the model itself is small but real: **the durable record is repository-wide
while the work is not.** A tag, a branch name and a commit all live in a namespace shared with
every other member, so each must carry something that identifies this project — which is why
release branches are slugged and `<version.tag_template>` exists.

## Files

```text
<paths.work>/
  project.yml         <- the manifest; the only project-specific file
  README.md           <- operating guide for humans and agents
  requests.md         <- human-friendly intake, open requests only
  backlog.yml         <- refined work items still in flight
  active-release.md   <- the single current delivery scope
  requests-done.md    <- archive: satisfied requests
  backlog-done.yml    <- archive: completed work items

<paths.spikes>/
  <ITEM-ID>.md        <- one file per spike work item
```

**The two archive files are not read during planning or delivery.** They exist so the
three live files stay the size of the live work rather than the size of the project's
history — see "Archiving completed work" below.

Agents must not create new planning files, phase files, or side-car backlogs without
human approval. Agents must not read superseded planning documents by default.

**An agent works from its brief, not from the work files.** A brief written by
`/work-release` or `/work-spike` carries the work item ID and title, the resolved paths,
the acceptance criteria quoted from `backlog.yml`, the architectural constraints and the
condition of done — it is complete by construction. An agent that re-reads `backlog.yml`
and `active-release.md` to find work it was already given is paying twice for the same
facts, and on a release running three agents in parallel the orchestrator pays for it
four times over. Read a work file only when the brief is genuinely incomplete, and say so
when you do, because an incomplete brief is a fault in the briefing command rather than a
gap for the agent to quietly fill.

## Who reads what

Every artefact this model produces has exactly one audience, and the two want opposite
things. Writing for the wrong one is the most expensive mistake available here, because it is
paid on every read for the life of the project.

**Human-read — three files, and only these three:**

| File | Why a person opens it |
|---|---|
| `requests.md` | to decide what happens next |
| `README.md` (project root, and `<paths.work>/README.md`) | to understand what this is and how to operate it |
| `<paths.changelog>` | to see what shipped |

These are written for someone who has not read the code: effect before mechanism, prose that
stands on its own, the question stated where one is being asked. The request-voice rules
below apply in full, and they apply *only* here.

**Agent memory — everything else.** `backlog.yml`, `active-release.md`, both archives, spike
documents, decision records, architecture documents, code comments, and every report an agent
makes to whoever briefed it. These are read by the next agent, and by a human only
indirectly — when something has diverged and they ask an agent to explain it.

That indirection is the whole specification. An agent-memory artefact does not need to be
readable; it needs to be **explainable on demand**, which is a weaker requirement about form
and a stronger one about content:

- **Form is free.** No narrative, no introduction, no restating what the thing is. Named
  fields beat prose — see "Fields, not prose" below.
- **Content has a floor.** Months later an agent must be able to reconstruct the reasoning
  from what is written, not re-derive it. A record that says what was decided and not what
  forced it, or not why each alternative lost, fails the moment someone asks why.

So the instruction for these is not "write less". It is **write for a reader who does not have
this session's context** — which a future agent does not, any more than a person would. That
is what extracts the one thing worth recording: why this and not the obvious thing. An agent
writing for itself writes what it currently has in mind, which is the mechanism, and the
mechanism is already in the code.

Never write an agent-memory artefact for a human reader, and never soften a human-read one
into a technical record. Both failures look like diligence.

## Fields, not prose

For agent memory, prefer a named field over a paragraph wherever the content has a shape.

The reason is not length. A reader with a context window pays mostly for *having to open the
file at all* to find out whether it matters — so the saving comes from making a document
skippable, not from making it shorter. A 40% shorter prose record still has to be read end to
end to be dismissed. The same record with its conclusion on line three is dismissed in three
lines, and nothing was cut.

`backlog.yml` is the worked example: every fact an implementer needs has its own key, so a
brief can quote `acceptance` without the briefing command reading `summary`. A spike's
`## Recommendations` is the other — numbered `R1`, `R2`, precisely because `/work-plan`
Step 1b consumes them one at a time and must account for each. Numbering is addressability.

Two corollaries:

- **Every document that will be one of many gets an index entry carrying its conclusion**,
  not just its title. A title says what a record is about; only the conclusion says whether
  to open it.
- **Length is not the metric, and a floor beats a cap.** An agent told to be brief cuts the
  load-bearing explanation as readily as the boilerplate, because length gives no signal
  about which is which. State the required fields instead: that makes a thin record visible
  as a missing field rather than as a judgement call, and a bloated one visible as content
  that belongs in another file.

## Requests

A request is the human-facing capture of something wanted or noticed. Requests may be
rough; they do not need to be implementation-ready. The human should be able to capture
one without thinking about tickets, agents, releases, or architecture.

`requests.md` has a fixed structure:

1. **Legend** — the valid statuses and what each means. Always at the top.
2. **Three H2 sections, in this order:**
   - `## Inbox / needs refinement`
   - `## Refined requests`
   - `## Deferred / rejected`
3. **Each request** is an H3 heading carrying the request ID, followed by plain
   `Key: value` lines — not bullets, not a table, not YAML frontmatter.

A satisfied request is not one of those three: it moves to `requests-done.md`, which
carries a single `## Done` section. A `requests.md` still holding a populated `## Done`
section was written against an earlier version of this model; closeout drains it, as
"Archiving completed work" describes.

```text
### <request_prefix>-001
Request ID: <request_prefix>-001
Title: <short title>
Type: <one of taxonomy.request_types>
Status: <one of the request statuses below>
Priority: <one of taxonomy.priorities>
Summary: <one or more sentences describing the ask>
Notes: <optional — only when there is something worth noting>
Work items: <backlog item IDs once they exist>
Source: <where it came from, e.g. "human request (direct)">
Done in: <release version, or SPIKE: <ITEM-ID> — only when status is done or partially-done>
Blocked on: <named dependency — only when status is blocked>
Parked since: <version or date the item first stalled — see "Review pressure">
Reviewed: <count> — last <version or date>, <one line on why it is still open>
```

Do not invent additional fields. Do not use sub-headings inside a request block.

### Write a request the human can read

A request is the one file in this model addressed to a person. It is read by whoever
decides what happens next, which is usually someone who has not read the code the request
came out of — so `Title:` and `Summary:` are written for that reader, not for the agent
that will implement it.

- **`Title:` states the effect, not the mechanism.** "Security guidance is written out
  twice — keep both copies or cite one?" rather than "Decide whether C4's
  guidance-placement rule should be de-duplicated between the standard and the update
  skill". A title that cannot be understood without opening two other files is a title
  that will be skipped.
- **`Summary:` must stand alone.** Rule ids, file paths, symbol names and item IDs may
  appear, but only after the sentence that says what is at stake without them.
- **A request that asks the human a question ends its `Summary:` with that question.**
  Not in `Notes:`, and not under a heading partway down it. `Notes:` is background for
  whoever picks the work up; a question buried there has not been asked.
- **Mechanism, evidence and history go in `Notes:`.** Nothing is lost by moving them —
  they are simply below the part that has to be read.

This applies to every request whoever writes it, and it binds hardest on requests written
by an agent, because those are the ones drafted in the voice of the session that found the
problem rather than the voice of the person who has to decide about it.

### Request statuses

| Status | Meaning |
|---|---|
| `inbox` | Captured, not yet reviewed. |
| `needs-refinement` | Reviewed, but needs clarification, splitting, or human input before reliable work items exist. |
| `refined` | One or more work items exist, but none are currently selected for delivery. |
| `in-active-release` | One or more derived work items are selected in `active-release.md`. |
| `partially-done` | Some of the outcome has shipped, but meaningful scope remains. Reviewed every planning session — see below. |
| `done` | The intended outcome is satisfied. Closeout moves the entry to `requests-done.md`. |
| `blocked` | Cannot proceed until a named dependency resolves. **Must** carry `Blocked on:`. Reviewed every planning session. |
| `deferred` | Valid but deliberately parked with no specific dependency. **Not** surfaced automatically; reviewed only on request. |
| `rejected` | Out of scope or deliberately not pursued. |
| `duplicate` | Covered by another request or work item. |

`blocked` and `deferred` are not interchangeable. If there is a specific thing that has
to happen first, it is `blocked`, and the thing must be named.

A `partially-done` request must record what remains in `Notes:` — otherwise the
remaining scope has nowhere to live and gets lost. `/work-plan` checks every
`partially-done` request each session and drafts a fresh `## Inbox / needs refinement`
request for the remaining scope once it is not already covered by an existing request
or work item; nothing else revisits it. A `partially-done` request belongs in `##
Refined requests` in the live file — archiving it as done, or filing it under a legacy
`## Done` heading, hides it from that check for good.

## Work items

A work item is an actionable, refined unit of work in `backlog.yml`. It must be clear
enough that an implementer can start from it without reading any historical planning
document.

The file begins with `model_version: 1` and contains an `items:` list.

```yaml
- id: <work_prefix>-001
  source_request: <request_prefix>-001   # or null — set when a human asked for this
  source_release: <version>              # or null — set when a release found it
  title: short description
  type: <one of taxonomy.work_types>
  capability: product area or capability
  status: <one of the work item statuses below>
  priority: <one of taxonomy.priorities>
  confidence: high | medium | low
  summary: multi-sentence description of the work
  acceptance:                            # testable criteria
    - ...
  remaining: what is still to do
  dependencies: []                       # work item IDs
  suggested_agents: []                   # names from manifest agents[]
  evidence: reference to the spec section, file, or note justifying this item
  done_in: []                            # only when status is done — versions, or SPIKE: <ITEM-ID>
  blocked_on: ...                        # only when status is blocked
  parked_since: <version>                # when it first stalled — see "Review pressure"
  reviewed: <count>                      # times re-checked without changing
```

### Where a work item came from

`source_request` and `source_release` record provenance, and **exactly one of them is
set**. A work item traces either to something a person asked for or to something a
release discovered — never both, never neither.

- `source_request: <request_prefix>-nnn` — a human-facing ask was refined into this.
- `source_release: <version>` — a release surfaced this while building something else,
  and it needed no human decision to specify. There is no request, deliberately.

They are two keys rather than one free-text field because the difference is the only
cheap way to answer a question worth asking regularly: **every work item carrying a
`source_release` and no `source_request` is work that nobody asked for.** Most of it is
legitimate upkeep on code that already exists. Some of it is scope arriving through the
back door. Collapsing both origins into one field makes the two indistinguishable, and
the question then costs a full read of the backlog instead of a grep.

`evidence` is a different field and does not substitute for either: it points at the spec
section or file that justifies the work, not at who wanted it.

**Both fields are additive, and older backlogs predate `source_release`.** An existing item
carrying `source_request: null` and nothing else is legacy, not invalid. Backfill it when you
next touch that item for another reason, from its `evidence` or the release it shipped in;
do not sweep the file to fix them all, and do not block on one. New items written from this
version on always set exactly one.

### Work item statuses

```text
needs-refinement   ready   needs-audit   shippable-candidate
in-progress        needs-test           blocked   done   deferred
```

- `blocked` **requires** a `blocked_on` field naming the dependency.
- `deferred` must **not** carry `blocked_on`. If there is a dependency, use `blocked`.
- `done` carries completion metadata in `done_in`, never encoded in the status value, and
  closeout moves the item to `backlog-done.yml`.

## Status boundaries

Three status planes, deliberately independent:

- **Request status** reflects what happened to the human-facing ask.
- **Work item status** reflects what happened to the refined implementation work.
- **Active release status** reflects what is currently being built and released.

Do not try to make request status mirror every downstream work item status. A request
with three work items, one shipped and two outstanding, is `partially-done` — not three
statuses at once.

## Review pressure

Some items are re-checked every planning session — `blocked` and `partially-done`
requests, `blocked` work items — and `deferred` items are re-checked whenever
`/work-review-deferred` runs. An item that survives many of those checks unchanged is not
a neutral fact about the backlog. **It is a decision nobody has made**, and the longer it
sits the more likely the right answer is to drop it rather than to keep carrying it.

Two fields make that visible, on requests as `Parked since:` / `Reviewed:` and on work
items as `parked_since` / `reviewed`:

```text
Parked since: 0.18.4
Reviewed: 7 — last 0.22.0, still waiting on a risk call only the human can make
```

- `Parked since:` is written once, when the item first stalls, and never changed after.
- `Reviewed:` is **replaced** at every re-check, with the count incremented by one.

### Replace the review note; do not append to it

A re-check that finds nothing changed **overwrites** the `Reviewed:` line and adds
nothing to `Notes:`. It does not append a dated paragraph restating the item.

The rule of thumb: *if the note would read the same as last time with a new date on it, it
replaces rather than appends.*

This matters more than it looks. A restatement per session turns `Notes:` into a
transcript that grows without bound, and the transcript is storage for what is really a
counter — so the file pays hundreds of lines to hold an integer. These files are version
controlled; the history of a request is its commit history, and duplicating that history
inside the working copy makes the live file harder to read without making the record any
more durable.

**The carve-out is a material change.** Append to `Notes:` when the situation actually
moved — the question changed shape, a new constraint appeared, the human answered with
something other than yes or no, an adjacent decision overtook it. Those are information.
"Unchanged, still waiting" is not, and it belongs in the `Reviewed:` line where one copy
of it lives.

### Escalation at five

Once `Reviewed:` reaches **5**, restating the item is no longer an acceptable outcome of a
review. The next review must stop and put three options to the human explicitly:

1. **Do it now** — promote it into the next release scope.
2. **Reject it** — it has been carried five times without anyone wanting it enough to act.
3. **Park it with a named trigger** — a specific thing that would make it live again. Where
   that trigger is a dependency, the item is `blocked` and the trigger goes in
   `Blocked on:` / `blocked_on`; where it is a condition rather than a dependency, it goes
   in `Notes:` and the `Reviewed:` count resets to 0, because the item is now waiting on
   something stated rather than on nobody having decided.

**Reject must be offered as a first-class option, in those words.** An item reviewed five
times is evidence about how much it is wanted, and the escalation exists to convert that
evidence into a decision. An escalation that only ever offers "do it" or "keep waiting"
asks the same question a sixth time.

Report the count when you escalate — "this has been reviewed five times since 0.18.4" is
the whole point, and it is the part the human is being asked to weigh.

## Spike work items

A spike is investigation-only work. It produces knowledge, not shippable code.

Use `type: spike` when the correct implementation approach is unknown and must be
researched before a feature can be scoped, or when a cross-cutting concern needs to be
explored and documented before work items can be written.

**Output:** a document at `<paths.spikes>/<ITEM-ID>.md` containing at minimum:

- `Answer:` — one line, before any heading: what the investigation concluded. The spike was
  commissioned to settle a question, and this is the answer to it. It exists for the same
  reason a decision record's `Decision:` line does — a later session can tell from one line
  whether this document bears on what it is doing, where a title cannot say that. Where the
  honest answer is that the question could not be settled, say that in the line and say what
  blocked it.
- `## Findings` — what was discovered.
- `## Recommendations` — specific, actionable next steps, phrased so follow-on backlog
  items can be written directly from them. Not high-level observations.

**Recommendations are numbered `R1`, `R2`, … and each number is one recommendation.** The
number is the unit of triage: what becomes a work item, a request, or an explicit decline
when the spike's release closes out. A recommendation may carry sub-points beneath it —
cited as `R6 item 5` — but those are detail within one recommendation, not separate
recommendations, and they are not triaged individually.

Numbers are stable once written. A later session citing `R4` must find the same
recommendation there, so recommendations are never renumbered and a superseded one is
marked rather than removed. This is what lets `evidence` point at
`<paths.spikes>/<ITEM-ID>.md R4` and stay true.

**Done for a spike** means that document exists with both sections populated. No code
ships. No version is bumped. No test coverage is expected.

**The recommendations are the deliverable, and they are processed when the spike's release
closes out** — not left in the document for someone to find. Work derived from them
**inherits the spike work item's own provenance**: the `source_request` that commissioned
the investigation, or its `source_release` where the spike itself came from a release
finding. A spike is a route between an ask and the work it leads to, not a third kind of
origin, which is why there is no `source_spike` key. The link to the document is carried by
`evidence`, as `<paths.spikes>/<ITEM-ID>.md` plus the section it came from — a mention in
prose is not a reference anything can follow.

**Completion is recorded as `SPIKE: <ITEM-ID>`**, in the work item's `done_in` and in the
`Done in:` of any request it completes — never a version, and never free text. A spike bumps
no version, so there is no number to record; without a fixed form, what lands in a field
every other item parses as a version is improvised prose like
`spike completed 2026-08-03 (no release/code change)`, which is neither comparable to a
cutoff nor a pointer to anything.

The ID is the whole value. The document is at `<paths.spikes>/<ITEM-ID>.md` by construction,
so the path is derived when needed rather than stored — a stored path goes stale the first
time `<paths.spikes>` moves, whereas the ID stays true.

A `done_in` therefore holds versions or spike markers, and may hold both: a request satisfied
by an investigation and then an implementation legitimately carries
`SPIKE: <ITEM-ID>` alongside a version.

**Ownership exception.** Whichever agent is assigned a spike may write its document, even
where `<paths.spikes>` sits in another agent's `owns` list. Spike output is a defined
deliverable of the work item, not a reach across an ownership boundary. Without this
exception a spike assigned to a developer would be unwritable by the only agent tasked
with it.

## Active release

The selected group of work items for the current delivery cycle, in
`active-release.md`. It is not a second backlog.

It contains: the release goal, selected work item IDs with their status, out-of-scope
items, decisions made and decisions needed, required agents, blockers, verification
bar, and the version once known.

**That list is closed.** Those sections, plus `## Deferred items for PM` while a release is
running and `## Abandonment note` on an abandonment, are the whole of what the file may hold.
A release is read from this file repeatedly — by the coordinator at every step, by every
`/work-crunch` cycle, and by anything that opens it afterwards — so a section that is not
needed to *run* the release is paid for on every one of those reads.

Two kinds of content drift into it and neither belongs:

- **Verification evidence.** Measurements, test transcripts, before-and-after numbers,
  methodology notes: the proof that an acceptance criterion was met. `## Verification bar`
  states what must be true to call an item done; it does not accumulate what was observed.
  The evidence is a durable record, so it goes where durable records go — the changelog entry
  for the release, the spike document for a spike, or the test suite, which is the only copy
  that stays true. A release file carrying it is both larger and less trustworthy, because
  the file is reset at closeout and the evidence goes with it.
- **Acceptance criteria copied out of `backlog.yml`.** Point at the work item. Two copies
  disagree the first time one is edited, and the brief quotes the backlog, not this file.

`Version:` and `Status:` are plain `Key: value` lines at the top of the file, above the
first section — the release's external interface, read by anything outside the running
session. Each selected work item is written the way a request is: an H3 heading carrying
the work ID and title, followed by plain `Key: value` lines — not bullets, not a table,
not YAML frontmatter. `/work-release` edits an item's `Status:` line in place as delivery
proceeds, and a table turns that into a cell edit sitting beside the release's own
top-level `Status:` line.

A release may open as:

```text
Version: TBD
Status: proposed
```

Who assigns the version is set by `<version.owner>`. Whether there is any version control at
all is set by `<vcs.system>`, and who performs each release stage by `<vcs.stages>`.

**There is no global "who owns version control" answer.** A release performs six things —
branch, commit, push, merge or pull request, and tag — and each says separately whether it
happens and who does it: `none`, `agent`, or `human`. Cutting the branch yourself while the
agent commits and opens the pull request is an ordinary configuration, not a special case.
`config-reference.md` holds the stage order, the vocabulary, and the validity rules.

**Versioning and version control are independent.** A project may carry a version in
`package.json` with no repository, or sit under git with the version expressed only as a tag.
Neither implies the other, which is why they are separate manifest blocks.

**The version is assigned at the start of a release, not at the end.** `/work-plan` always
writes `Version: TBD`; `/work-release` confirms the number immediately after scope approval and
writes it to `<version.file>` and `<version.mirrors>` before any implementation begins, so
everything built during the session carries the number it will ship as. The consequence is that
an abandoned release has already bumped the version, and restoring it is part of the
abandonment rather than optional tidying. Under `git` with `<vcs.stages.commit>` `agent` the
bump is committed on its own, immediately and before any agent is spawned, so it is the first
release-owned commit on the branch: the anchor a rollback rewinds to, and a single revert
rather than a hand-restore of every versioned path.

**The release coordinator is a persona, not an agent.** It is the role `/work-release`
adopts for the duration of a release session. There is no `release-manager` or
`release-coordinator` sub-agent on any project, and one must never be spawned. When
a stage is owned by `agent`, it is that persona performing it. The stage value `agent` names
who acts — the AI rather than the human — and never authorises spawning a sub-agent for it.

**A project need not be under version control.** When `<vcs.system>` is `none`, every VCS
step is skipped rather than failed: no commit, no tag, no branch, no working-tree check, and
no instruction to the human to perform one. The version is written to
`<version.file>` instead of expressed as a tag. This is a supported configuration,
not a degraded one — but see the consequences for the durable record below.

### Active release statuses

| Status | Meaning |
|---|---|
| `none` | No release in flight. |
| `proposed` | Scope drafted, awaiting human approval. |
| `approved` | Scope approved, implementation not started. Written by whoever takes the approval — `/work-plan` when the human approves the proposal in that session, `/work-crunch` when its pre-flight contract approves it — never by a delivery command. |
| `in-progress` | Implementation under way — or, on a spike release, investigation under way. |
| `testing` | Implementation complete, verification under way. Not used by a spike release, which has no separate verification phase. |
| `ready-for-release` | Verified, awaiting the release action. |
| `released` | Shipped, with the version recorded. |
| `abandoned` | Started but not completed, **and all code changes reverted**. Requires an `## Abandonment note`. |
| `cancelled` | Scope withdrawn **before implementation started**. No code was written, so nothing needs reverting. |

**The status line is the release's external interface.** It is the only record of where a
release has got to that survives outside the session running it, and the only thing
`/work-plan`'s closeout and `/work-crunch`'s entry point read. So every delivery command
moves it as it goes, and a spike release is no exception: `/work-spike` sets `in-progress`
before the first spike is assigned and `ready-for-release` once the last document is
accepted, giving `approved → in-progress → ready-for-release` where a code release gives
`approved → in-progress → testing → ready-for-release`. Marking individual work items done
is not a substitute — nothing downstream reads them to infer that the release finished.

Where `<vcs.system>` is `git` and `<vcs.stages.commit>` is `agent`, that interface extends to the
repository: the delivery command commits `active-release.md`, `backlog.yml` and
`requests.md` as they change, starting with a commit of the planning state once the release
branch exists and continuing through each status transition. An uncommitted status line has
not moved for anything reading the repository rather than the working tree. Where
`<vcs.stages.commit>` is `human`, the command commits nothing and names those files in its
handoff instead — which, because commit is the pivot every later stage depends on, means the
whole release is a handoff.

The difference between `abandoned` and `cancelled` is whether code was written and
undone. An abandonment note must state why, what was not delivered, what must happen
before re-proposing, and any manual cleanup required (stale changelog entries, database
state). It is processed at the start of the next planning session.

## Archiving completed work

Completion happens in two moves, and they are deliberately separate:

1. **Archive**, at closeout, immediately and without asking. A satisfied request moves
   from `requests.md` to `requests-done.md`; a `done` work item moves from `backlog.yml`
   to `backlog-done.yml`. Nothing is deleted and nothing leaves the repository.
2. **Prune**, later, via `/work-prune`, which removes archived items whose delivery is
   confirmed present in the durable record. This is the destructive step, and it stays
   behind a human's approval.

**Archiving is what keeps the live files the size of the live work.** The three live files
are read at the start of every planning session and consulted through every release, so
their size is a per-session cost paid on every project, for ever. The items that
accumulate in them are overwhelmingly finished: a backlog where four items in five are
`done` costs five times what the live work costs to read, and every one of those reads
buys nothing, because no command selects from `done`. Pruning alone does not solve this,
because pruning is correctly gated on a durable-record check and a human's approval, and
so it happens rarely or never.

Separating the two moves is what makes each one safe to get right. The archive move is
cheap, reversible and needs no judgement, so it can be automatic. The prune is neither,
so it stays manual.

**The archive files are read only for history**: `/work-prune`'s cutoff and
changelog verification, a conformance check resolving a reference, a duplicate scan
reaching for whether something was already asked and answered, and a human asking what
happened to an item. No planning, refinement, scoping or implementation step reads them.

Three consequences follow, and all three are load-bearing:

- **ID allocation reads both halves.** The next request or work item ID is one above the
  highest that exists in the live file *or* its archive. Archiving does not free an ID,
  and reusing one makes old commit history and old `Done in:` values ambiguous.
- **Referential integrity spans both halves.** A live work item's `dependencies`, a
  request's `Work items:` line and a work item's `source_request` all resolve against
  live plus archive. An ID that resolves only in an archive is correct, not dangling.
- **`partially-done` and `deferred` never archive.** Both are live by definition: one has
  scope remaining that `/work-plan` checks every session, the other is surfaced by
  `/work-review-deferred`. So are `rejected` and `duplicate` requests, which stay in
  `## Deferred / rejected` — they are short, and the section is where someone looks to ask
  whether a thing was already turned down.

**A file written against an earlier version of this model is drained, not swept.** A
`requests.md` carrying a populated `## Done` section, or a `backlog.yml` carrying `done`
items, is migrated by the next closeout that touches it: move those entries to the
archive, remove the now-empty `## Done` heading from `requests.md`, and report how many
moved. This is the one case where moving entries the current session did not close out is
correct, because the move is mechanical, loses nothing, and the alternative is paying for
them on every session until someone remembers to run a command.

## Completion and pruning

This model is an operating model for live work, not a historical archive. Archived items
are pruned once their outcome is recorded somewhere durable.

**What counts as the durable record depends on `<vcs.system>`.**

Under `git`, it is the changelog, commit history, release tags, tests, code, and decision
records — several independent copies, so pruning is low-risk.

Under `none`, it is the changelog and `<version.file>`, and nothing else. There is
no commit history to fall back on. Pruning is therefore genuinely destructive rather than
merely tidy: once an item is removed from `requests.md`, if it was not written into the
changelog, the information is gone. Prune conservatively, and never without confirming the
changelog entry exists first.

Prune from the archive files, which is where completed items live. Prune when:

- a request has `Status: done` and all `Done in:` versions are older than the cutoff;
- a work item has `status: done` and all `done_in` versions are older than the cutoff;
- the item has no unresolved remaining work.

**A `SPIKE: <ITEM-ID>` marker is not a version and is not age-gated.** There is no number to
compare against a cutoff, and the durable record is the spike document rather than the
changelog. An item completed by spike is prunable once that document exists at
`<paths.spikes>/<ITEM-ID>.md` with both required sections — subject to the same dependency
and referential checks as anything else. Do not report its missing changelog entry as a gap:
a spike correctly has none.

Never prune `partially-done`, `deferred`, `blocked`, `needs-audit`,
`needs-refinement`, `ready`, or `in-active-release` items. None of those can reach an
archive file in the first place, so an archive holding one is a closeout bug to report
rather than a prune candidate to skip.

If a *live* file holds `done` entries, archiving has lapsed — the next closeout drains
them. If an *archive* file has grown past a few hundred entries, pruning has lapsed.
Both are maintenance signals rather than normal states, and they have different fixes.

## Rules

1. `requests.md` is for rough human intake, open requests only.
2. `backlog.yml` is for refined, agent-readable work still in flight.
3. `active-release.md` is the only current delivery scope.
3a. Completed items are archived to `requests-done.md` / `backlog-done.yml` at closeout,
   and nothing reads those files to plan, scope or implement.
3b. An agent works from its brief. Reading a work file to find work it was already
   given is paying twice for the same facts.
4. There is no batch or slice concept.
5. Completion metadata is separate from status (`Status: done` + `Done in:`).
   Provenance is likewise its own field: exactly one of `source_request` / `source_release`
   on every work item.
6. Version assignment follows `<version.owner>`; each version-control action follows its own
   entry in `<vcs.stages>`. These are independent, and none is decided per session.
7. Nothing is written outside the project root unless `<scope.writes_outside>` authorises
   that exact path. Reads are unrestricted.
8. If a work item is uncertain, its first action is audit or clarification, not
   implementation.
9. Keep the model small.
