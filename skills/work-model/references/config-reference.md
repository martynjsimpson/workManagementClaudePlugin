# Configuration reference

Detail consulted at the step that needs it, not at startup. Every command resolves the
manifest through `config-resolution.md`, which is short by design; this file holds the
tables that only some steps read — release stages and their validity rules, the git
scoping protocol, tag rendering, and the one degraded-mode exemption.

Read the section you need. Nothing here is required to resolve a manifest — `config-resolution.md`
is the file every command reads at Step 0, and it defines the discovery order, the schema gate,
the two roots and the path-resolution rules that the sections below assume.

## Release stages

A release performs six things. `<vcs.stages>` says, for each one separately, whether it happens
and who does it. There is no global "who owns version control" switch — that question is asked
six times because its answer legitimately differs six ways.

| Stage | What it is |
|---|---|
| `branch` | cut a release branch from `HEAD` |
| `commit` | commit the work |
| `push` | publish to the remote — one owner covers every push, branch and tag alike |
| `merge` | merge the release branch into the branch it was cut from |
| `pull_request` | open a pull request instead of merging |
| `tag` | create the version tag |

That order is the release order, and `merge` and `pull_request` occupy the same position in it:
both are integration, and only one may be active.

Each stage takes one of three values:

| Value | Meaning |
|---|---|
| `none` | it does not happen |
| `agent` | the release coordinator performs it |
| `human` | the session **stops**, states exactly what to run, waits for explicit confirmation, **verifies it landed**, and continues |

**`agent` names who acts — the AI rather than the human.** It does not mean a sub-agent is
spawned. The release coordinator is a persona `/work-release` adopts, and there is never a
`release-manager` agent on any project. Note that `<testing.agent>` uses the word in its other
sense, naming a roster member; these do not interact.

### Validity

Check all of these before acting. Report every failure at once.

| Rule | Why |
|---|---|
| `commit: human` forces every **later** stage to `human` or `none` | Nothing downstream works without commits. This is the total-handoff shape. |
| `commit: none` is invalid | A release that commits nothing is not a release. |
| `merge` and `pull_request` may not both be active | They are two answers to one question. |
| Either requires `branch` to be active | There is nothing to integrate otherwise. |
| `pull_request` additionally requires `push` to be active | A pull request needs a remote branch. |
| `tag: none` requires `<version.file>` to be set | Otherwise the version has nowhere to live. |
| `<vcs.system>` is `none` → every stage must be `none` | There is no repository to act on. |
| Any stage is `human` → `/work-crunch` refuses | An unattended loop cannot wait. |

**Tagging before a pull request merges is not supported and is not configurable.** With
`pull_request` active, the tag stage runs only after the merge has landed — which, because
integration precedes tagging in the order above, is what a `human`-owned `merge` already
produces. A tag created at PR time points at a commit that may never reach the base branch, or
that a squash or rebase rewrites out from under it.

### Handing off a human stage

At a `human` stage, stop and give the exact command to run — the real branch name, the rendered
tag, the actual base — not a description of the action. Then wait. Do not proceed on an
assumption, a "will do", or silence.

**Verify before continuing.** A human stage followed by an `agent` stage is a boundary where
the agent is about to build on work it did not do, so confirm it actually happened:

| After | Verify |
|---|---|
| `branch` | the branch exists and is checked out |
| `commit` | the working tree is clean for the project's paths |
| `push` | the ref is on the remote — `git ls-remote` |
| `merge` | the base contains the release commits |
| `pull_request` | the PR exists and is open |
| `tag` | the tag exists and points where expected |

**Collapse consecutive human stages into one handoff.** `merge`, `tag` and `push` all owned by
the human is one instruction at the end, not three waits. Only an `agent` stage sitting between
two `human` ones forces a genuine mid-session stall — say so at the start of the release rather
than surprising the human at the point it happens.

**A human-owned final stage still completes the release.** Once the last stage is confirmed and
verified, mark the release `released` in the same session. Requiring a second run to move the
status line leaves it sitting at `ready-for-release` indefinitely whenever the human does not
come back, and that line is the release's external interface.

## VCS scoping protocol

`<scope.root>` changes how git is used, not whether it is used. Git itself is unaffected by
the boundary — it walks up to find `.git` from any subdirectory, so a session started in
`apps/toolA` has full access to commit, tag, branch and push. What changes is the pathspec
every command must supply.

Skip this whole section when `<vcs.system>` is `none`. Where a stage is `human`-owned, the
scoping below is what you put in the handoff instruction rather than what you run yourself.

**Scope every status and diff check to the project.** A repo-wide `git status --porcelain`
reports another member's uncommitted work as this project's dirt, which turns a clean-tree
precondition into a blocker no one here can clear:

```
git status --porcelain -- <project root>
```

Where a check covers `<scope.writes_outside>` paths too, add them to the pathspec. Where
`<scope.root>` is null, the pathspec is the whole repository and the command is what it always
was.

**Stage by explicit path, never by sweep.** `git add -A`, `git add .`, `git add :/` and
`git commit -a` are forbidden outright when `<scope.root>` is set — each one stages another
member's work into this project's release. Name every path, and confirm each resolves under
the project root or matches `<scope.writes_outside>` before staging it.

**Tag with `<version.tag_template>`.** A tag name is repo-global. See the tag rules below.

**Branch names already carry the project slug** — `release/<project-slug>-<version>` — which
is what keeps two members' release branches from colliding on a shared remote. That was true
before `scope` existed and needs no change.

**Fetch before merging into a shared base.** Two checkouts of one repository — a second clone,
or a `git worktree` — mean the base branch may have moved since this checkout last saw it.
Fetch and report whether the base was behind, rather than merging onto a stale ref.

### Tag rules

Render the tag from `<version.tag_template>`:

- **null** — the version alone, per `<version.scheme>`: `v1.2.3` under `semver-v`, `1.2.3`
  under `semver`, `2026.07.27` under `date`. This is the historical behaviour.
- **set** — substitute `{version}` with that same rendering, and `{slug}` with
  `<project.name>` lower-cased with non-alphanumerics collapsed to single hyphens. So
  `"{slug}/v{version}"` on a project named ToolA gives `toola/v1.2.3`, and a literal
  `"toolA/v{version}"` gives `toolA/v1.2.3`.

**A null `tag_template` on a project with `<scope.root>` set is a warning, every time a tag is
about to be created.** It means this member is claiming the repository's global `v1.2.3`, and
the second member to reach that number cannot tag at all. Say so and offer to set the field;
do not refuse to tag, because the human may have a convention that genuinely works.

**Cross-check the tag against the pipeline trigger.** Where `<release.pipeline.definition>`
names a file and `<release.pipeline.trigger>` is `tag-push`, read the file and compare its tag
filter with the rendered tag. A workflow watching `v*` does not fire on `toolA/v1.2.3`. Report
a mismatch **before** tagging — a release that tags cleanly and silently builds nothing is
worse than one that fails loudly.

## The one exception: degraded mode for capture

The `work-capture` skill may proceed on a stale manifest. Refusing to log a bug because the
release block moved is disproportionate — the note gets lost instead of the schema getting
fixed.

It may do so only when all of these hold:

- the fields it actually reads are present and well-formed — `paths.work`, `ids.*`,
  `taxonomy.request_types`, `taxonomy.priorities`;
- an absent `scope` block is treated as `root: null`, which resolves `paths.work` exactly as
  the older schema did. This is safe here and only here: capture writes one file, at a path
  the older manifest already spelled correctly, so there is nothing for the boundary to
  protect that the path itself does not;
- an absent `requests-done.md` is treated as an empty archive, not as a fault. On a project
  that has not closed a release out since archiving arrived, every ID is still in the live
  file and the highest one found there is the right answer;
- it says once, briefly, that the manifest is on an older schema and `/work-migrate` will update
  it;
- it writes nothing outside `requests.md`.

If any field it needs is missing or malformed, it stops like everything else. No other command
gets this exemption — they all read blocks that have moved between eras.


## Using resolved values

After reading the manifest, treat it as the only source of project facts for the rest of
the session:

| Instead of | Use |
|---|---|
| a project name | `<project.name>` |
| `docs/work/requests.md` | `<paths.work>/requests.md` |
| `docs/spikes/` | `<paths.spikes>/` |
| `CHANGELOG.md` | `<paths.changelog>` (skip the step entirely if null) |
| `REQ-` / `WORK-` | `<ids.request_prefix>-` / `<ids.work_prefix>-` |
| a hardcoded agent name | a `name` from `<agents>` |
| "the human tags the release" | `<vcs.stages.tag>` — and each other stage separately |
| a single "who owns git" answer | six stage values; there is no global owner |
| a restated rule about what needs tests | read `<testing.policy_document>` |
| assuming the project is under git | `<vcs.system>` — it may be `none` |
| assuming the project is the whole repository | `<scope.root>` — it may be one member of many |
| a bare `git status --porcelain` | the same scoped to the project root |
| `v<version>` as the tag | `<version.tag_template>`, rendered |
| reading `backlog.yml` or `requests.md` whole | the statuses the step needs — see "Reading the work files" |
| the highest ID in `requests.md` | the highest in `requests.md` **or** `requests-done.md` |

