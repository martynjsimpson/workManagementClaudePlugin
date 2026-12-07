---
description: Run the spike work items in the active release — investigation only, producing one Findings/Recommendations document per spike.
---

Coordinate a spike session. Spikes produce investigation documents only. No code ships, no
version is bumped, no release pipeline is triggered.

## Step 0 — Resolve configuration

Follow `${CLAUDE_PLUGIN_ROOT}/skills/work-model/references/config-resolution.md`. Read the
manifest at `<paths.work>/project.yml`. Refuse to proceed if it is missing.

## Step 1 — Read scope and safety-check

Read `<paths.work>/active-release.md` for the selected work items, then look up **only those
IDs** in `<paths.work>/backlog.yml` for each item's `type` and investigation question —
locate each ID and read its entry rather than reading the file. Never read
`backlog-done.yml`; a release selects no completed work.

**Stop if any selected item is not a spike.** Report:

> This release contains non-spike work items: [list]. `/work-spike` only handles spikes.
> Run `/work-release` instead, or ask the PM to split the spike and non-spike items into
> separate releases.

If every item is a spike, list them (ID, title, one-line question) and ask whether to run
all of them or specific ones. Wait for confirmation.

## Step 2 — Run each spike sequentially

**Set `Status: in-progress` in `<paths.work>/active-release.md` before assigning the first
spike.** A spike release moves through the same status line as a code release, and this is
the only signal outside this session that the investigation started: anything watching the
file — a human, a monitoring tool, or `/work-crunch` resuming an interrupted run — sees a
release still sitting at `approved` as one where nothing has begun, and treats re-running
the spikes from the top as safe. Commit that change where `<vcs.system>` is `git` and
`<vcs.stages.commit>` is `agent`, per Step 3.

Finish each spike completely before starting the next. Spike findings frequently change
what the next spike should even ask.

For each spike:

**Assign it.** Use the item's `suggested_agents`, or the architect from `<agents>` if the
spike concerns a cross-cutting or architectural question. Only names in `<agents>`.

**Brief it** with:

- the spike ID and title;
- the full investigation question, and every specific sub-question the release records,
  **quoted rather than cited** — you have already read both files, and the brief is what you
  read them for. Tell the agent plainly that the brief is authoritative and it is not to read
  `backlog.yml` or `active-release.md` to reconstruct the question. Where it reports that it
  had to, that is a fault in this brief: record it under `## Deferred items for PM`;
- the output path: `<paths.spikes>/<ITEM-ID>.md`;
- the required structure — an `Answer:` line before any heading, then a `## Findings`
  section and a `## Recommendations` section. The `Answer:` line is one line stating what the
  investigation concluded, so a later session can tell from it alone whether this document
  bears on what it is doing;
- the standard for recommendations: specific enough that the PM can write follow-on
  backlog items directly from them. Not observations, not "further investigation is
  warranted" — actionable next steps, and where a decision is needed, the options with a
  recommendation;
- **the numbering: every recommendation is `R1`, `R2`, … one number per recommendation.**
  `/work-plan`'s Step 1b accounts for each number separately — routing it to a work item,
  to a request, or declining it in the report — and cites it in `evidence` as
  `<paths.spikes>/<ITEM-ID>.md R4`. Recommendations running as continuous prose cannot be
  accounted for one by one, so a recommendation nobody notices is a recommendation
  silently lost. Sub-points beneath a recommendation are allowed and are cited as
  `R6 item 5`; they are detail within `R6`, not recommendations of their own.

**Verify the output** before accepting it. Confirm the file exists, that it opens with an
`Answer:` line that actually answers the question asked rather than describing what was
looked at, that `## Findings` has substantive content, and that `## Recommendations` is
actionable **and numbered `R1`, `R2`, …, one number per recommendation**. If a recommendation could not be turned into a
backlog item as written, or the recommendations run as prose with no numbers to count,
send it back. A thin spike document is worse than none, because it looks like the question
was answered — and an unnumbered one costs its recommendations later rather than now,
which is worse still, because by then nobody knows what was missed.

**Mark it done** in `<paths.work>/active-release.md`, then move on. That is the work item's
own status line, not the release's — the top-level `Status` stays `in-progress` until Step 3.

## Step 3 — Wrap up

**Set the top-level `Status` in `<paths.work>/active-release.md` to `ready-for-release`.**
Do this first, before reporting anything. It is the step that ends the release: marking
every work item done leaves the release itself still open, `/work-plan`'s closeout runs on
the top-level status alone and does nothing without it, and a release stuck at `approved`
or `in-progress` is one a later session will offer to run again.

Tell the human which documents were produced and where, then: review the Findings and
Recommendations in each, and run `/work-plan`, whose **Step 1b** reads each document this
release closed out and triages its recommendations into work items and requests. It accounts
for every recommendation, so anything it declines is named rather than dropped quietly.

Handle the spike documents per `<vcs>`. When `<vcs.system>` is `none`, there is nothing to
commit — just name the files written. When it is `git` and `<vcs.stages.commit>` is `human`, note
that the documents are uncommitted files for them to commit as normal, along with
`<paths.work>/active-release.md`. When `<vcs.stages.commit>` is `agent`, commit them: spike
documents are the deliverable, and the same ownership rule applies to them as to code.

Where you commit, commit `active-release.md` too, and commit each status transition as it
happens rather than only here — `in-progress` in Step 2, `ready-for-release` above. An
uncommitted status line has not moved as far as the repository is concerned, and a spike
release is the case most likely to be read from outside the session, because there is no
version bump or tag to signal it instead. Name the paths explicitly; never sweep the tree
with a repo-wide `git add`. Where `<scope.root>` is set, `git add -A`, `git add .` and
`git commit -a` are forbidden outright, and every path staged must resolve under the project
root — a spike document written outside the boundary is a spike investigating someone else's
app.

## Constraints

- Never leave the release at `approved` once the first spike has been assigned, or at
  `in-progress` once the last document has been accepted. Both transitions are required
  even where the session is going to report the outcome in chat anyway — the status line
  is what anything outside this session reads.
- Do not write application code. A spike that produces code is not a spike.
- Do not bump a version or update `<paths.changelog>`.
- Do not edit `<paths.work>/backlog.yml`, `<paths.work>/requests.md`,
  `<paths.work>/requests-done.md` or `<paths.work>/backlog-done.yml` — `/work-plan`
  closes those out and archives them.
- Do not read `backlog.yml` whole, or `backlog-done.yml` at all. Look up the selected IDs.
- Do not brief a spike by pointing at a file. Quote the question.
- Do not edit `<paths.work>/project.yml`.
- Do not accept a document missing the `Answer:` line or either required section, or one
  whose recommendations are not numbered.
