# Template placeholder reference

How `/work-init` fills each `{{PLACEHOLDER}}`. Values in `<angle brackets>` are manifest
lookups from `<paths.work>/project.yml`.

**Resolve every path before substituting it.** Manifest paths are relative to the project
root, with a leading slash anchoring to the VCS root — see the two-roots section of
`skills/work-model/references/config-resolution.md`. A generated agent file carries resolved
paths, never the manifest's shorthand: the manifest is written to stay portable, and the
prompt is written to be acted on.

Placeholders marked **derived** must be computed, not asked about. They are the reason
ownership and release mechanics are declared once — computing them is what keeps N agent
files consistent with one manifest.

## Direct substitutions

| Placeholder | Source |
|---|---|
| `{{PROJECT_NAME}}` | `<project.name>` |
| `{{PROJECT_DESCRIPTION}}` | `<project.description>` — reads as an appositive after the project name, so phrase it "a local-first web app for X", not "This project does X". |
| `{{PRIMARY_REFERENCE}}` | `<project.primary_reference>` |
| `{{WORK_PATH}}` | `<paths.work>` |
| `{{SPIKES_PATH}}` | `<paths.spikes>` |
| `{{REQUEST_PREFIX}}` | `<ids.request_prefix>` |
| `{{REQUEST_TYPES}}` | `<taxonomy.request_types>`, comma-separated |
| `{{WORK_TYPES}}` | `<taxonomy.work_types>`, comma-separated |
| `{{PRIORITIES}}` | `<taxonomy.priorities>`, comma-separated |
| `{{AGENT_NAME}}` | the agent's `name` |
| `{{AGENT_ROLE}}` | the agent's `role` |
| `{{AGENT_MODEL}}` | the agent's `model` |

## Derived — ownership

**`{{PROJECT_BOUNDARY_SECTION}}`** (derived) from `<scope>`:

- **`scope.root` is null** — omit entirely, heading and all. The project is the repository and
  there is no second boundary to describe. Do not emit a paragraph saying so; a generated
  agent that opens by explaining a constraint that does not apply to it has spent its most
  valuable lines on nothing.
- **`scope.root` is set** — a short paragraph, before the owned-paths list, stating the
  project root as a literal path and that nothing outside it may be written. Name the
  repository root too, and say that reading outside is fine. Where `<scope.writes_outside>`
  has entries, list them as the named exceptions with whatever reason the manifest's comments
  give. For example:

  > **This project is `apps/toolA`, one member of a repository rooted at
  > `internal-tools/`.** Everything you write goes inside `apps/toolA`. You may read anything
  > in the repository — a shared package, a root config — but the directories beside yours
  > belong to other projects and are not yours to change, even to fix something obviously
  > broken in them. Report it instead.

  The ordering matters: this comes *before* the owned-paths list because it is the outer
  constraint, and the paths below it are a subdivision of what it permits.

**`{{BOUNDARY_CONSTRAINT}}`** (derived) — the one-line constraint form of the same fact.

- **`scope.root` is null** — emit `You do not write outside the repository.` The line is
  nearly free and it forecloses an agent reaching into a sibling directory on the filesystem.
- **`scope.root` is set** — `You do not write outside `<scope.root>`. Other directories in
  this repository belong to other projects; report problems there rather than fixing them.`
  Append the `<scope.writes_outside>` entries as the exceptions where any exist.

**`{{OWNED_PATHS_LIST}}`** — a markdown list of the agent's `owns` entries, one per line, each
as `` - `path` `` followed by a short gloss of what lives there if the survey established it.

Where `<scope.root>` is set, **render these as full paths from the repository root** —
`apps/toolA/src`, not `src` — even though the manifest stores them project-relative. The
manifest is optimised for portability; a generated prompt is optimised for an agent that has
to act on it, and `src` inside a monorepo is ambiguous in exactly the way that matters.

**`{{OWNED_PATHS_PROSE}}`** — the same paths as a comma-separated inline phrase, for the
frontmatter `description`.

**`{{OWNERSHIP_EXCLUSIONS}}`** (derived) — if the agent has `excludes` entries, a short
paragraph naming them and the agent that owns each instead. For example:

> Except: test files, the harness in `backend/src/test/`, and the Vitest configs sit inside
> your directories but belong to the **test-engineer**.

Put this immediately after the owned-paths list, before the read-only section — an exclusion
is a correction to the claim just made, and it needs to be read alongside it rather than
discovered further down in the scope table.

If `excludes` is empty, omit this placeholder's content entirely.

**`{{READ_PATHS_SECTION}}`** — if the agent has `reads` entries, a paragraph naming them as
read-only. If `reads` is empty, omit the whole section including its heading.

**Where a `reads` entry is `<paths.decisions>` and that directory has a `README.md` or
`index.md`, say to read the index first** and open only the records it points at. A decision
tree grows without bound and an agent given the directory has no way to know which of forty
records bear on its task, so it either reads all of them or guesses. Name the index file
explicitly; "check the ADRs" is the instruction that produces both failures.

Apply the same wording to `<paths.architecture>` where that names a document with a table of
contents: read the contents, then the sections the task points at.

**`{{SCOPE_TABLE}}`** (derived) — build a two-column markdown table, `| Requested task |
Redirect to |`, by inverting the *effective* ownership map (`owns` minus `excludes`, globs
expanded):

- one row per path owned by a *different* agent -> redirect to that agent's name in bold;
- one row per entry in this agent's own `excludes` -> redirect to whichever agent owns it.
  These rows matter more than the rest of the table: an excluded path sits *inside* a
  directory the agent otherwise owns, so it is the boundary the agent is most likely to cross
  without noticing;
- one row per entry in `<human_owns>` -> redirect to **the human**;
- one row per entry in `<inactive_agents>` whose work might plausibly land here -> redirect to
  that entry's `redirect_to`, noting the role does not exist;
- for the architect's `consult_before` triggers, one row on every *other* agent's table
  redirecting to the architect;
- where `<scope.root>` is set, **one row as the first in the table**, covering everything
  outside the project root at once:

  | Change anything outside `apps/toolA` | **The human** — that is another project in this repository |

  Do not enumerate the sibling directories. There may be twenty, the list goes stale the day
  someone adds the twenty-first, and the catch-all is both shorter and correct by
  construction. Where `<scope.writes_outside>` has entries, name them in this row as the
  exceptions rather than giving each its own.

**One exception: never emit a row that blocks `<paths.spikes>`.** Spike output is a defined
deliverable of a spike work item, and `suggested_agents` may assign a spike to any agent. If
the spikes directory appears in one agent's `owns` list, a naive inversion would forbid every
other agent from writing the document it was assigned to produce. Instead, add a row to every
agent's table reading:

| Write a spike document for a spike work item assigned to you | Allowed — `<paths.spikes>/<ITEM-ID>.md`, despite the ownership above |

Never hand-write this table and never copy it between agents. Adding an agent to the manifest
and re-running `/work-init --repair` must be sufficient to update every file.

Do not emit a row for a `release-manager` or `release-coordinator`. That role is a persona
`/work-release` adopts and is never an agent, so there is nothing to redirect to.

## Derived — release and testing

**`{{VCS_CONSTRAINT}}`** (derived) from `<vcs>`:

- `system: none` -> `This project is not under version control. Do not run git commands, and
  do not ask anyone to commit, tag, or branch — there is no repository. Changes you make take
  effect immediately and cannot be reverted, so confirm anything destructive first.`
- `system: git`, `stages.commit: human` -> `You do not commit, branch, tag, or push. The human
  performs every version-control operation on this project, including committing your work.`
- `system: git`, `stages.commit: agent` -> `You do not commit. The /work-release command
  commits your work as part of the release.`

**Resolve this from `<vcs.stages.commit>` alone.** It is the only stage an implementer's work
depends on — whether the human or the release coordinator later pushes, merges or tags changes
nothing about what the implementer does, and enumerating the other five in a generated prompt
is noise the agent has no use for.

In no case does the implementing agent run VCS commands. What differs is who does, or whether
anyone can — and stating it explicitly prevents the agent from inventing an answer, which on a
project with no repository means inventing a repository.

The no-VCS wording carries a second job: it tells the agent its edits are unrecoverable. That
should make it more cautious about destructive changes than it would be with a clean tree
behind it.

**`{{VERSION_CONSTRAINT}}`** (derived, product-manager only) from `<version.owner>`:

- `human` -> `You do not assign version numbers. /work-plan always writes Version: TBD; the
  human supplies the number at the start of the release session.`
- `agent` -> `You do not assign version numbers. /work-plan always writes Version: TBD;
  /work-release assigns it at the start of the release session.`

Either way the PM writes `TBD`. What differs is who fills it in, and when — which is always at
the start of `/work-release`, not at ship time.

**`{{TESTING_SECTION}}`** (derived) from `<testing>`:

- **`policy_document` is set** -> instruct the agent to read that document and treat it as the
  authority on what requires test coverage. **Link to it; do not summarise it.** Summarising
  creates a second copy of a codebase fact in a generated file, which is exactly the drift the
  manifest exists to prevent — and the generated file is the copy nobody thinks to update.
- **`policy_document` is null** -> state that the project has no written testing policy, so
  the condition of done is whatever the work item's acceptance criteria and the release's
  verification bar specify. Do not invent a policy to fill the gap.

If `<testing.agent>` names an agent, add that tests are written by it; otherwise state that the
implementing developer writes their own.

**`{{CONSULT_TARGET_SENTENCE}}`** (derived) — if an architect exists in `<agents>`, name it and
list its `consult_before` triggers inline. If none exists, write: `This project has no
architect — raise the decision with the human instead.`

## Derived — architect sections

**`{{CONSULT_TRIGGERS_LIST}}`** — the architect's `consult_before` entries as a markdown list.

**`{{DECISIONS_SECTION}}`** — if `<paths.decisions>` is set, instruct that decisions are
recorded there, numbered sequentially from the last existing record, each stating context,
decision, consequences, and alternatives considered. If null, instruct that decisions are
recorded in the relevant architecture document, and note the project has no decision-record
directory.

**Where the directory is set, emit the required field set with it.** A decision record is
agent memory: nobody reads it as a document, and it is consulted when a later session needs to
know why something is the way it is, or when a human asks an agent to explain a decision they
have just noticed they dislike. So it does not have to be readable — it has to be
**explainable on demand**, which fixes the content and frees the form. Instruct that every
record carries these fields and nothing else:

```text
# NNNN. <the decision, stated as a statement>
Status: proposed | accepted | superseded by NNNN | rejected
Date: YYYY-MM-DD
Decision: <one line. This is the line the index quotes.>
Forced-by: <the constraint, conflict or open question that made a decision necessary.
            One or two sentences. Without this the record cannot be explained, only recited.>
Rejected:
  - <option> — <the consequence that disqualified it>
  - <option> — <...>
Consequences: <what this commits the project to, and any follow-up work with when it falls due>
Verification: <how the decision was validated and what was observed; name untested assumptions>
```

Three things to say about that shape, because each replaces a habit:

- **`Decision:` exists so the record is skippable.** An agent consulting a directory of forty
  records pays mostly for having to open each one to find out whether it matters. One line
  carrying the conclusion is what makes thirty-nine of them unnecessary, and it costs nothing.
- **`Rejected:` is one line per option, and it is a re-litigation guard, not a courtesy.**
  There is no reader to be fair to. Its job is to stop a later session proposing something
  already ruled out, and to answer "why not X?" without re-deriving it — which takes the
  option and the consequence that killed it, and nothing more. An option that needs a section
  to dismiss is the signal this record is deciding more than one thing.
- **One decision per record.** A record weighing three separable questions — where the data
  lives, which pool runs the work, which library decodes it — is three records sharing a date.
  Splitting them is what lets a later session cite the one it means, and what stops a revisit
  to one reopening the other two.

And one exclusion: **no implementation detail.** Schemas, signatures, algorithms, thresholds
and per-release task lists are not decisions. They belong in the work item's acceptance
criteria, the architecture document, or the code. A record that specifies the implementation
goes stale the first time the implementation changes, and it goes stale *silently*, because
nothing re-reads a record whose decision still holds — so the next session is told something
false by a document it has every reason to trust.

**Where the project has its own decision-record template**, read it and compare. If it has a
slot for every field above, follow it — the template governs structure. If it does not —
typically a prose template with `## Context` and a section per option, written before this
rule — do not silently write a different shape into a directory that follows another, and do
not force the fields into headings that were not meant for them. Say which fields have no
home, and offer to update the template as its own change for the human to approve. Record the
decision in the existing shape meanwhile; one record in the old form costs less than a
directory with two.

**`{{DECISIONS_INDEX_SECTION}}`** (derived) — emit only where `<paths.decisions>` is set and
a `README.md` or `index.md` exists in that directory. Name it, and instruct that every new
record gets a line in it carrying the number, the title, and **the decision itself** — not
just the title, which tells a reader nothing about whether to open the file. Say that keeping
the index current is part of recording the decision, not a follow-up.

Where no index exists, instruct the agent to create one with the same shape when it next adds
a record, and say why in one line: the index is what lets any other agent read one short file
instead of the whole directory, or guess.

**`{{ARCHITECTURE_SECTION}}`** — if `<paths.architecture>` is set, name it. If null, omit the
maintenance instruction and say the project keeps no separate architecture documents.

## Derived — stack and domain

**`{{STACK_SECTION}}`** — if the agent's `stack` field names a file, link to it and instruct the
agent to read it before implementing. If null, write a short stack summary from the `/work-init`
survey, and add a note that moving this into a dedicated file keeps the generated prompt short.

Do not inline a long stack table into the generated prompt. The prompt is the portable part; the
stack is not, and a stack table in a generated file is a fact that will go stale where nobody
looks for it.

**This is also where a project's own commenting and documentation conventions belong** — the
`stack` file, or `<testing.policy_document>` for anything about test files. The implementer
template carries the generic rule (a comment says why this is not the obvious thing; a decision
goes to the decision record), which is true on every project. How *this* project wants its
modules headed or its fixtures explained is a codebase fact, so it is referenced, not restated
here.

**`{{DOMAIN_RULES_SECTION}}`** — if `<project.domain_rules>` names a file, link to it and
instruct the agent to treat its contents as invariants. If null, omit the section and its
heading entirely rather than emitting an empty one.

## Derived — inactive agents

| Placeholder | Source |
|---|---|
| `{{INACTIVE_REASON}}` | the entry's `reason`, as a complete sentence |
| `{{REDIRECT_TO}}` | the entry's `redirect_to` |

## Rules

1. Every placeholder must be substituted. A generated file containing `{{` is a bug — check for
   this before reporting success.
2. Omit optional sections entirely, including their headings, rather than emitting a heading
   with "none" or "N/A" beneath it.
3. Keep the `<!-- generated-by: -->` marker. `/work-init --repair` uses it to tell generated
   files from hand-written ones, and will not overwrite a file that lacks it.
