# Design notes

Why the model is shaped the way it is. The [README](README.md) covers what the plugin does;
this covers the decisions behind it, and the failure modes each one is there to prevent.

## Adopting a repository that already has work in it

`/work-init` is built for this case, and it protects existing content in four ways:

- **It requires a clean working tree** (read-only `git status`), so everything it writes
  shows as one reviewable diff you can discard wholesale. Run `--dry-run` first if you'd
  rather see the output before it exists. On a project with no version control it takes
  timestamped backups of the files it will touch instead, and tells you where they are.
- **It never overwrites a work file.** Existing `requests.md`, `backlog.yml`, and
  `active-release.md` are left exactly as they are.
- **It extracts before it generates.** A hand-written agent file usually holds project
  knowledge the manifest has no field for — interface conventions, response envelopes,
  domain formulas, UI consistency rules. On a fresh adoption the `stack` and `domain_rules`
  files those belong in do not exist yet, so generating over the agent would destroy content
  whose new home hasn't been built. Instead it classifies every section, shows you the
  classification, writes the extracted content to its new home, verifies it landed, and only
  then generates. Decline the extraction and it leaves the file untouched.
- **Ownership overlap is a hard stop.** Two agents owning the same path produces two
  contradictory scope tables that each tell the other to keep out, which is painful to
  diagnose from the symptom. Legitimate carve-outs — a test role owning test files inside a
  developer's tree — are declared with `excludes` on both sides so a check can see them.

## Backfilling existing work

`/work-ingest` is a two-pass operation, and the second pass is the point of it. It extracts
candidates from a PRD, `TODO.md`, code comments, or an old planning folder — then **verifies
each one against the codebase** before writing anything.

That matters because a PRD describes the *intended* product, and on an established project much
of it already exists. Ingesting naively produces sixty requests for features that shipped
months ago, which is worse than an empty file: it looks authoritative, and the first
`/work-plan` session starts refining work that is already done. Anything found to be built is
omitted and reported with its evidence, so the judgement is visible and challengeable.
Partially-built items are the highest-value output — the gap is the thing nobody had written
down.

Requests are ingested one per capability, with the individual requirements preserved as prose,
because splitting into work items is `/work-plan`'s job. Everything lands as `inbox`; nothing
is written straight to `backlog.yml`.

A source that exists *only* to capture work — `TODO.md`, `ROADMAP.md`, a superseded planning
folder — is moved to `.work-ingest-backup-<DATE>/` once its requests are on disk, so intake
lives in one place. Mixed-content sources are never moved: not the PRD, not a README, not a
code file with a `TODO` comment, and never anything the manifest points at.

## Scope-enforcement tables are derived, not written

Each agent's redirect table is computed by inverting the ownership map. Adding an agent means
editing the manifest and running `/work-init --repair` — not editing every existing agent
file. Hand-maintained redirect tables across N agents is an O(N²) consistency problem, and it
is the first thing to rot.

## Absent roles are declared explicitly

`inactive_agents` generates a tombstone file for roles like `test-engineer` or
`devops-engineer`. Without one, agents assume the role exists, write briefs for it, and wait
on a handoff that never comes. Declaring the absence is cheaper than debugging the silence.

## The release coordinator is a persona, not an agent

`/work-release` *is* the coordinator for the duration of the session. It is never spawned as a
sub-agent, and it is never listed in `inactive_agents` either — listing it as absent would
imply it could have been present.

## Versioning and version control are separate concerns

An app can carry a version in `package.json` and not be under git; a repo can be under git
with the version expressed only as a tag. Neither implies the other, so `vcs:` and `version:`
are independent blocks and no command infers one from the other.

## The version is written at the start of a release, not at the end

`/work-release` confirms the number immediately after you approve scope, then writes it to
`version.file` and every path in `version.mirrors` before any implementation begins — so
everything built, run, or tested during the session already carries the number it will ship
as. Bumping at ship time means every artefact produced during the release claims the previous
version.

That has one consequence the command handles explicitly: an abandoned release has already
bumped the version, so restoring the previous value is part of the abandonment note rather than
optional tidying. Under `vcs.system: none` there is no diff to consult, so the previous value is
recorded in the Step 2 report and carried verbatim into the note.

## `/work-crunch` drives the other commands, it does not reimplement them

It reads `work-plan.md`, `work-release.md` and `work-spike.md` and follows them as written, so
there is one copy of the release logic rather than two that drift. What it adds is a
permissions contract asked once up front, and stop conditions checked after every cycle — a
budget, an exhausted backlog, a failed verification, or no measurable progress.

Three of its rules are not configurable. It never guesses a product decision to keep the loop
moving — a question with no human to answer it stays parked as a `needs-refinement` request,
because a backlog of invented intent is worse than a short run. It never auto-bumps a major
version, since that is a promise to the project's users rather than an inference from a
`type:` field. And it never abandons a release: on a failed verification it stops and leaves
everything exactly as it stands, because abandonment means reverting code *and* restoring the
version, and an unattended agent undoing a working tree is the one action worth ruling out
entirely.

It requires every release stage owned by `agent` or set to `none` — a `human` stage waits
indefinitely for someone who is not there, and no run-scoped override can conjure a person —
and a required changelog, since that is the only durable narrative of what a multi-release run
shipped. Where a `pull_request` stage is active it caps itself at one release, because the
merge is yours to time.

## Release stages are owned individually, not collectively

`vcs.owner` asked one question — agent or human — and `vcs.branching` bundled *whether* each
version-control action happens with *which* set of them happens at all. Between them they
offered three shapes out of roughly fifteen sensible ones, and none of the obvious wants was
expressible: cut the branch yourself while the agent commits and opens the pull request; push
a release branch and stop; never tag at all, because the version lives in `package.json` and
the pipeline triggers on a branch push.

Enablement and ownership turned out to be one question asked twice — "does this happen, and if
so who does it?" — so `vcs.stages` asks it once per stage with a single three-value vocabulary.
Six fields replaced two, and the migration is still a mechanical table lookup because every one
of the old six combinations has exactly one destination.

Three things fell out rather than being designed:

**Tag timing stopped needing a field.** An earlier draft had `tag: after-integration` for the
pull-request case. But tagging already follows integration in the stage order, so a
`human`-owned merge defers the tag by construction — which is precisely what the old `pr`
branching mode did by special case.

**Commit is the pivot, not a peer.** Every later stage operates on commits, so `commit: human`
forces everything after it to `human` or `none`. That constraint is not a limitation bolted on;
it *is* the old `vcs.owner: human`, now expressible in the same vocabulary as everything else
instead of living as a special case.

**Verification became mandatory at every human→agent boundary.** The old branch gate already
insisted on confirmation "not on an assumption, a 'will do', or silence". Generalising ownership
generalised that standard: an agent about to tag a merge it did not perform must confirm the
merge actually landed, because it is building on work it cannot see.

The cost is real and worth stating: a release can now stop, wait, resume and stop again where
it previously stopped at most once. Consecutive `human` stages are collapsed into one handoff
to keep that tolerable, and `/work-release` reports the whole stage plan up front so an
interleaved arrangement is visible before the release rather than during it.

## `agent`, not `command`

The stage values name *who acts* — the AI or the human. `command` was internal jargon (the
plugin's own commands) leaking into a user-facing value, and it read as though the alternative
to a human was a piece of software rather than something making decisions.

The word is deliberately not a promise about spawning. The release coordinator remains a
persona `/work-release` adopts, never a sub-agent, and `agent` in `vcs.stages` never authorises
creating one. `testing.agent` uses the word in its other sense — naming a roster member — and
the two do not interact.

## The schema is versioned, and the gate is real

`model_version` is the schema contract. Every command checks it before reading anything else
and stops on a mismatch, pointing at `/work-init --upgrade`. Nothing auto-migrates — rewriting
the manifest as a side effect of a planning session is a surprise, and the manifest is the one
file meant to stay human-authoritative.

A newer-than-plugin manifest is also a stop, not a shrug: a stale plugin silently ignoring a
field it does not recognise is worse than a refusal.

## `/work-init --repair` and `--upgrade` are the same flag, and both check the gate too

Regenerating agents off a manifest the gate would otherwise refuse is the same silent-misread
risk under a friendlier name, so `--repair`/`--upgrade` runs the gate first like everything
else. When it finds a stale manifest it doesn't just point elsewhere — it performs the
`/work-migrate` procedure itself, in the same session, then continues into agent regeneration.
That procedure edits the file **textually rather than round-tripping the YAML**, because a
manifest in real use carries hand-written comments explaining why the project is configured as
it is — and a parse-and-redump destroys every one of them while producing a file that parses
identically. It asks about anything with no correct default (`version.mirrors` especially)
rather than filling it in. Run `/work-migrate` directly instead when you want that edit
reviewed on its own, before anything touches the agent files.

## The project root and the VCS root are different things

The model originally assumed a project *was* a repository, and every path was relative to the
repository root. That holds right up until the project is one app in a monorepo, at which
point the assumption fails everywhere at once: a clean-tree check reports a sibling app's
uncommitted work as your dirt, `/work-init` offers thirty `package.json` files to pick a
version from, every ownership path carries an `apps/toolA/` prefix, and `v1.2.3` is a name
the whole repository shares.

Those look like six problems. They are one — two roots being treated as one — so `scope.root`
names the second root and the rest follows from it. When it is null the two coincide and
nothing changes, which is why existing manifests needed no path rewriting to reach schema 4.

**Paths resolve against the project root, not the repository root**, with a leading slash
escaping upward as it does in `.gitignore`. The alternative — keeping paths
repository-relative and letting each carry the prefix — was rejected because it makes the
manifest non-portable for no gain: under the chosen rule a member's manifest is byte-identical
to the standalone version of itself, and lifting the app into its own repository changes one
line.

**Writes are fenced; reads are not.** An allowlist for reads would be constant friction —
building against a shared package means reading it — while contributing nothing, since reading
a sibling app harms nobody. Writing to one is the actual hazard, particularly when that
sibling is checked out somewhere else and being edited right now.

**Blacklisting was the obvious alternative and is the wrong shape.** A denylist of sibling
apps is open-ended: it has to enumerate every peer, and it silently stops being correct the
day someone adds another. An allowlist anchored on one root is closed and stays correct
without maintenance — the same reasoning that makes agent ownership `owns` plus `excludes`
rather than a global ignore list.

**A repository-global namespace needs project-local names.** Tags, branches and commits all
live in a namespace shared with every other member, which is why release branches were already
slugged and why `version.tag_template` now exists. The trap worth naming: namespacing a tag can
silently disable the release pipeline, because a workflow watching `v*` does not fire on
`toolA/v1.2.3`. That produces a release that tags cleanly, builds nothing, and looks shipped —
so both `/work-init` and `/work-release` read the workflow file and cross-check its filter
against the template before anything is tagged.

## Version control is optional

`vcs.system: none` is a first-class configuration, not a degraded one. Every VCS step is then
skipped rather than failed — no command asks for a commit, a tag, or a clean tree, and
`version.file` becomes required since there is no tag to hold the number.

Two things change as a consequence, and the commands handle both. `/work-init` takes file
backups instead of relying on a clean tree, because there is no diff to discard. And the
changelog becomes the *only* narrative record of what shipped, which makes `/work-prune`
genuinely destructive — so it refuses to prune at all without a changelog, and retains more
by default.

## The manifest points at codebase facts rather than copying them

What needs test coverage belongs with the project's technical documentation, so
`testing.policy_document` is a link and the commands read it. Same for the pipeline:
`release.pipeline.definition` is a path to the real workflow file, which stays accurate as the
workflow changes, where a prose description would not. Anything the manifest can reference
instead of restating, it references.

## Archiving and pruning are two separate moves

Completed items leave the live files at closeout, automatically, and leave the repository
later via `/work-prune`, manually. Collapsing those into one step fails whichever way you
collapse it.

Make it all automatic and the destructive half loses its gate: `/work-prune` exists to
confirm that an item's delivery is actually present in the changelog or the tags before
removing the only other copy of it, and under `vcs.system: none` that check is the
difference between tidying and data loss.

Make it all manual — which is what the model did until now — and the cheap half never
happens. `/work-prune` was the only thing that trimmed the work files, it is correctly gated
on a durable-record check and a human's approval, and the result was predictable: on real
projects running this model, four work items in five and three requests in four were `done`
and still sitting in files that every planning session reads from end to end. Nothing in the
model surfaced that, because the cost is invisible at the point it is paid.

So the archive move is the one that had to become automatic. It is reversible, it needs no
judgement, it deletes nothing, and the item stays in the same directory under version
control. What it changes is which file a session reads, and that is the whole of the saving.

The archives are not a third plane of status. An archived item's status is still `done`;
archiving records that nothing more will happen to it, which is a fact about the file rather
than about the work.

## An agent works from its brief, not from the work files

`/work-release` and `/work-spike` are required to write a brief containing the work item, the
resolved paths, the acceptance criteria quoted in full, the constraints and the condition of
done. Given that, an agent reading `backlog.yml` and `active-release.md` to find its work is
re-deriving what the coordinator is already holding — and on a release running three agents
in parallel, the same two files get read four times.

The generated agent files used to say "start from `backlog.yml` and `active-release.md`",
which was the natural instruction when the brief was a summary. Once the brief became
complete by construction, that line was buying nothing and costing each agent the context it
needed for the code.

The rule has a reporting obligation attached, which is what keeps it honest: an agent that
finds its brief incomplete reads what it needs and **says so**. That makes an incomplete
brief visible as a fault in the briefing step, where it can be fixed once, instead of a gap
every agent quietly fills for ever.

## Startup reads are separated from consulted references

`config-resolution.md` is read by every command and skill before anything else happens, so
every line in it is paid for on every invocation for ever. It had grown to hold four things
only some steps need: the release-stage tables, the git scoping protocol, tag rendering, and
the degraded-mode exemption that only `work-capture` can use. A planning session was reading
all four to use none of them.

Those moved to `config-reference.md`, read at the step that needs them. What stayed is what
resolving a manifest actually requires: discovery, the schema gate, the required fields, the
two roots and the path rules, and the protocol for reading the work files.

`model.md` went the other way for the same reason. It was read at Step 0 by `/work-plan`,
`/work-crunch`, `/work-ingest` and `/work-init` "for the field schemas and status
vocabularies" — but each of those needs a different small part of it, and between them they
were paying for the pruning rules, the spike rules and the manifest schema every session. So
each command now carries the vocabulary it actually acts on, inline, and `model.md` is
consulted by section when a question arises. It remains the authority; it is no longer a
startup cost.

The same logic applies to `project.primary_reference`. `/work-plan` read the whole PRD before
planning anything; it now reads the headings and opens the sections the work in front of it
points at. A planning session touches a handful of a product document's sections, and reading
the rest spends the session's context on areas nothing under refinement belongs to.

## Rationale lives with the decision, not in the instruction

A command file is read in full every time it runs, so prose in it should change what the
session does. Explaining *why* a rule exists usually does not — that belongs here, where it
is read by a person deciding whether the rule is right.

`/work-release` carried several paragraphs of justification for rules stated plainly a line
above them, and a Constraints block that restated most of the file a second time. Those were
cut: the rationale moved here or went, and Constraints is now labelled as a checklist of the
rules above rather than a second specification, with the step authoritative where the two
appear to disagree.

The cut stopped where rationale is the instruction. `/work-crunch`'s Step 1 warnings are
text the command has to say out loud to the human before an unattended run, and `/work-plan`'s
explanation of why a deferred finding is not a request is what makes the triage come out
right. Neither is restatement, and shortening either would change the output. "Minimal" is
not "short".

## A decision record records one decision

`paths.decisions` is read by every architecture consultation and by every implementer whose
`reads` covers it, so the size of that tree is a cost the project keeps paying. Left
unconstrained it grows two ways, and the generated architect prompt now forecloses both.

A record that decides three separable questions — where the data lives, which pool runs the
work, which library decodes it — is three records sharing a date. Splitting them is what lets
a later reader cite the one they mean, and what stops a revisit to one reopening the other
two.

A record that carries the implementation — schemas, signatures, algorithms, thresholds, a
per-release task list — goes stale the first time the implementation changes, and it goes
stale *silently*, because nobody re-reads a record whose decision still holds. That content
belongs in the work item's acceptance criteria, the architecture document, or the code.

The index is the other half. A directory of forty records gives an agent no way to know which
bear on its task, so it reads all of them or guesses. One line per record carrying the number,
the title and **the decision** turns that into one short read. Keeping it current is part of
recording the decision rather than a follow-up, because a follow-up is what does not happen.

## `active-release.md` is status and pointers

The file is re-read at every step of the release it describes, on every `/work-crunch` cycle,
and by anything that opens it afterwards — and then it is reset at closeout. So content that
is not needed to *run* the release is paid for repeatedly and then thrown away.

Its section list is therefore closed, and the two things that drifted into it are named. One
is verification evidence: measurements, test output, methodology notes. That is a durable
record, so it belongs where durable records live — the changelog entry, the spike document, or
the test suite, which is the only copy that stays true as the code moves. `## Verification
bar` says what must be true to call an item done; it is not a place to accumulate what was
observed. The other is acceptance criteria copied out of `backlog.yml`, which disagree with
the original the first time either is edited, and which the brief does not read anyway.

Closing the list is what makes the drift checkable. "Keep it short" is advice nothing can
enforce; "these sections and no others" is a conformance check.

## Two audiences, and only three files have the human one

`requests.md`, the READMEs and the changelog are read by a person. Everything else this model
produces — `backlog.yml`, `active-release.md`, both archives, spike documents, decision
records, code comments, every agent report — is read by the next agent, and by a person only
indirectly: when something has diverged and they ask an agent to explain it.

That indirection is the whole specification for agent memory, and it is weaker in one
direction than "write it for a human" and stronger in the other. **Form is free**: no
narrative, no introduction, no restating what the thing is. **Content has a floor**: months
later an agent must be able to reconstruct the reasoning rather than re-derive it, so a record
that says what was decided and not what forced it, or not why each alternative lost, fails the
first time anyone asks why.

What survives the reframing is the instruction to write for a reader who does not have this
session's context. Not because a person reads it — because it is the only reliable way to
extract the thing that is *not* in the code. An agent writing for itself writes what it
currently has in mind, and what it has in mind is the mechanism, which is already two lines
below. Dropping that instruction does not produce terser records; it produces records that
restate the code.

So the plugin does not tell agents to be less verbose. It tells them who the reader is, and
what the required fields are.

## Length is not the metric

A cap on length is unenforceable and gets obeyed in the wrong place. Length gives an agent no
signal about which of its own prose is load-bearing, so an agent told to be brief cuts the
paragraph that stops the next session making a mistake as readily as the boilerplate — the
warning reads as the most discretionary thing on the page precisely because it is prose.

Two mechanisms work instead.

**A floor on required fields.** A missing `Forced-by:` is visible as a missing field; a thin
record is not visible at all. This is also what makes the opposite failure checkable: content
that does not fit any field is content that belongs in another file, which is how
implementation detail gets kept out of decision records.

**Addressability.** The cost of a document to a reader with a context window is dominated by
having to open it to discover whether it matters — not by its length once opened. A decision
record 40% shorter still has to be read end to end to be dismissed; the same record with its
conclusion on line three is dismissed in three lines, and nothing was cut. Hence `Decision:`
on records, `Answer:` on spike documents, an index line carrying the conclusion rather than
the title, and `R1`/`R2` numbering on recommendations. Every one of those is addressability,
and together they are worth far more than any amount of trimming.

The one place verbosity is correct is `backlog.yml`'s `summary` and `acceptance`. Those are
quoted verbatim into an implementer's brief, and since the implementer reads nothing else,
detail cut there is detail that never reaches the agent doing the work.
