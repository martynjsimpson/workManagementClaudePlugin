# Configuration resolution protocol

Every command and skill in this plugin begins by resolving the manifest. No command may
hardcode a path, project name, agent name, ID prefix, or release rule.

## Discovery order

Walk up from the current working directory to the repository root. At each level, test
in order:

1. `docs/work/project.yml`
2. `.claude/work/project.yml`
3. any `project.yml` sitting beside both a `requests.md` and a `backlog.yml`

Take the first match. Stop at the repository root (the directory containing `.git`).

In Cowork, the connected folder is the repository root — start there.

## When no manifest is found

**First check whether one exists below.** A repository holding several projects — a monorepo
of apps, a workspace of packages — has a manifest per member and none at the top, so walking
up from the repository root correctly finds nothing while three manifests sit two levels
down. Before reporting an unmanaged repository, scan up to three levels below the current
directory for the same three candidates, excluding `node_modules`, `dist`, `build`, `.venv`,
`vendor`, and `target`.

If that finds one or more, **do not pick one.** Report what you found and where, and say the
session needs to start in the project's own directory:

> No manifest at this level. This repository holds N managed projects:
> `apps/toolA`, `apps/toolB`. Start the session in one of those directories, or `cd` there
> and re-run.

Selecting a member on the human's behalf is how work lands in the wrong project. There is no
`--project` flag and there should not be one: the working directory is already an
unambiguous statement of which member is being worked, and a flag would let it disagree
with the files being edited.

If the scan finds nothing either, stop. Report exactly:

> No work-management manifest found. Run `/work-init` to set this project up.

Do not guess paths. Do not create files. Do not fall back to conventional locations. A
missing manifest is the one condition under which every command except `/work-init`
refuses to act — silently inventing a location is how the drift this plugin exists to
prevent gets reintroduced.

## Schema compatibility gate

**The supported schema is `model_version: 5`.** Check this before reading any other field and
before taking any action. A command that proceeds against a schema it does not understand will
misread a key that has moved — silently, and with a plausible-looking result.

| Condition | Action |
|---|---|
| `model_version` == 5 | Continue to the shape cross-check below. |
| `model_version` < 5 | **Stop.** Report: "This manifest uses schema version N; this plugin needs version 5. Run `/work-init --upgrade` to update it." |
| `model_version` > 5 | **Stop.** Report that the manifest is newer than the plugin, and that the plugin should be updated. Do not proceed by ignoring unknown fields. |
| `model_version` absent | **Stop.** Treat as pre-5 and direct to `/work-init --upgrade`. |

**Never auto-migrate.** No command may rewrite the manifest as a side effect of doing something
else — a surprise nobody asked for, and the manifest is the one file meant to stay
human-authoritative. `/work-init --upgrade` (alias `--repair`) is the one deliberate exception:
running it *is* asking for the manifest to be brought current, and it still interviews the human
for every decision the schema change requires rather than filling one in silently. It performs
the same procedure `/work-migrate` describes, in the same session, before regenerating the agent
files that depend on the result. Run `/work-migrate` directly instead when you want to review or
control the manifest edit on its own, separate from agent regeneration.

**Shape cross-check.** A manifest can declare `5` and still be wrong — hand-edited, or
part-migrated. Confirm the current markers are present: a top-level `scope:` block with `root`,
`writes_outside` and `agents_dir`; a top-level `version:` block carrying `tag_template`; `vcs:`
with `system` and a `stages:` map holding all six stage keys, and **no** `owner` or `branching`;
`release:` carrying only `changelog`, `pipeline`, `deploy_steps`; `testing:` with
`policy_document`; `excludes` on every agent. If the declaration and the shape disagree, say so
and stop. Do not repair it inline — except inside `/work-init --upgrade`, which exists for
exactly this.

A surviving `vcs.owner` or `vcs.branching` is the specific tell of a part-migrated version-5
manifest. Those keys do not merely move — their meaning is distributed across six fields — so a
command that reads either one is reading a decision that no longer exists.

For what each earlier era looks like and how it maps forward, read `schema-history.md`. Note
especially that `model_version: 2` covers four different shapes, because the number was left
unchanged across three breaking changes — so a version-2 manifest must be identified by its
keys, not by its declaration.

## Required fields

If a required field is missing (`project.name`, `project.description`,
`project.primary_reference`, `scope.root` — which may be null but must be present,
`paths.work`, `paths.spikes`, `ids.*`, `taxonomy.*`, `vcs.system`, `vcs.stages.*` — all six,
`version.scheme`, `version.owner`, `release.*`), name the missing field and stop. Do not
substitute a default for a required field.

**A missing stage is never assumed.** There is no sensible default for "who tags this
project": guessing `agent` performs an action nobody authorised, and guessing `human` stalls a
session for no reason. Name the missing stage and stop.

A field being **present with a null value** is not the same as missing. `scope.root: null` is
an explicit statement that the project is the whole repository; an absent `scope` block is a
manifest that predates the question.

## The two roots

Every path in the manifest resolves against one of two roots, and confusing them is the
failure this section exists to prevent.

| Root | What it is | How to find it |
|---|---|---|
| **VCS root** | the directory containing `.git`. Where branch, tag, push and merge happen. | `git rev-parse --show-toplevel` |
| **project root** | where this project's world begins and ends | `<VCS root>/<scope.root>`, or the VCS root when `scope.root` is null |

When `<scope.root>` is null the two are the same directory and everything below collapses to
the behaviour that has always applied. When it is set — `apps/toolA` — they differ, and the
distinction is load-bearing.

### Path resolution

**Every path field in the manifest is relative to the project root.** That covers all of
`paths.*`, `project.primary_reference`, `project.domain_rules`, `version.file`,
`version.mirrors`, `testing.policy_document`, `release.pipeline.definition`, each agent's
`stack`, and every entry in an agent's `owns`, `excludes` and `reads`.

**A leading slash anchors to the VCS root instead**, exactly as it does in `.gitignore`:

| Manifest value | `scope.root: null` | `scope.root: apps/toolA` |
|---|---|---|
| `docs/work` | `docs/work` | `apps/toolA/docs/work` |
| `CHANGELOG.md` | `CHANGELOG.md` | `apps/toolA/CHANGELOG.md` |
| `/CHANGELOG.md` | `CHANGELOG.md` | `CHANGELOG.md` |
| `/.github/workflows/release.yml` | `.github/workflows/release.yml` | `.github/workflows/release.yml` |

Three fields are the exception and are **always** VCS-root-relative, with or without a leading
slash: `scope.root` itself, and every entry in `scope.writes_outside`. They describe where the
boundary sits, so they cannot be expressed relative to it.

The point of this rule is that a member's manifest reads exactly like a standalone project's.
Lift `apps/toolA` out into its own repository and the only line that changes is `scope.root`.

### The write boundary

**Never write outside the project root.** When `<scope.root>` is set, a write is permitted
only when its path resolves under the project root, or matches an entry in
`<scope.writes_outside>`. This binds every command in this plugin and every agent it spawns.

Reads are not fenced. Building against a shared package means reading it, and an allowlist for
reads would be pure friction.

If a task appears to require a write outside the boundary, **stop and say so** rather than
doing it. The fix is a `writes_outside` entry the human adds deliberately, not a judgement
call made mid-session. This matters most in the case the field exists for: a repository where
a sibling directory is another team's app, being worked in another checkout, right now.

## Reading the work files

`requests.md` and `backlog.yml` grow with the project and are read at the start of every
session, so **how** they are read is a standing cost rather than a detail. Two rules, and
they apply to every command and skill in this plugin.

**Read by status, not whole, whenever you need a subset.** Every step in this plugin that
touches these files wants a named set of statuses, never the file:

| Step | Wants |
|---|---|
| `/work-plan` Step 2 — blocked items | requests `blocked`; work items `blocked` |
| `/work-plan` Step 3 — partially-done | requests `partially-done` |
| `/work-plan` Step 4 — refine intake | requests `inbox`, `needs-refinement` |
| `/work-plan` Step 5 — propose scope | work items `ready`, `needs-audit`, `shippable-candidate` |
| `/work-release`, `/work-spike` | only the work item IDs the release selected |
| `/work-review-deferred` | requests `deferred`; work items `deferred` |
| `/work-prune` | the archive files, `done` entries only |

So locate the entries first and read only those. `grep -n` for the status lines to get
their positions, then read the ranges around them — the same head-and-tail discipline that
applies to any large file. Reading a 2,000-line backlog to act on six `ready` items spends
the session's context on work that is finished, and recall degrades across everything else
in the window as it fills.

Read a file whole only when the task genuinely is the whole file: a conformance validation,
a prune, or an explicit human request to review it.

**Never read an archive file to plan, scope or implement.** `requests-done.md` and
`backlog-done.yml` are history. They are read for `/work-prune`'s cutoff and changelog
verification, to resolve a reference during a conformance check, to allocate the next ID,
and to answer a human asking what happened to an item. Nothing else.

## Optional path handling

`paths.architecture`, `paths.decisions`, `paths.product`, and `paths.changelog` may be
null. When a path is null, skip the step that would have used it and say so once. Do not
create the directory and do not treat its absence as an error.

## Inactive agents

Before routing work to any agent, check `<inactive_agents>`. If the target role appears
there, route to its `redirect_to` value instead and state why. Never spawn an agent that
is not in `<agents>`.

## What is not in this file

This document is read at the start of every command, so it holds only what resolving a
manifest needs. Four things that only some steps need live in `config-reference.md`,
alongside this one — read the section there when you reach the step:

| You are about to | Read |
|---|---|
| run, validate, or hand off a release stage | **Release stages** — the six stages, the `none`/`agent`/`human` vocabulary, the validity table, and the verification required at every human→agent boundary |
| run a git command on a project with `<scope.root>` set | **VCS scoping protocol** — the pathspec every status, diff and stage command must carry, and the ban on sweeps |
| create a tag | **Tag rules** — rendering `<version.tag_template>`, and the cross-check against the pipeline's trigger filter |
| capture a request against a stale manifest | **Degraded mode for capture** — the one exemption from the gate above, and its exact conditions |

It also holds **Using resolved values**, a table of the literals to stop reaching for once
the manifest is resolved. Worth reading once; not worth reading every session.

Nothing in that file is needed to resolve a manifest, and a command that reads it at Step 0
is paying for four tables to use one.
