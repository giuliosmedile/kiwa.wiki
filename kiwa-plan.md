**`kiwa-plan` turns the SPEC into a tree of epics and story files, checks that the plan is buildable, and shows progress.**

## When to use it

- You have a final `plan/SPEC.md` (from [kiwa-intent](kiwa-intent.md)). No SPEC: it sends you back to `kiwa-intent`.
- You want the next epic's stories, "where are we", or a readiness check.
- Two or more people or agents will work on one epic at once: it also draws lanes (see [Parallel Teams](Parallel-Teams.md)).
- Skip it for a small fix: use [kiwa-build](kiwa-build.md) alone.

The agent writes the plan itself (judgment); scripts do the mechanical checks.

## Modes

| Mode | Runs when | What it does |
|---|---|---|
| `epics` | default if `epics.yaml` does not exist | Drafts all epics at once as one table; creates the epic folders; then goes on to plan the first epic's stories. |
| `epic` | default once epics exist | Plans the stories of one epic: the one you name, else the next `planned` epic whose dependencies are done. |
| `readiness` | on request | Runs only the readiness check (whole project, or one epic) and reports. |
| `status` | on request | Summarizes progress and recommends the next story per lane. Edits nothing. |

Invocation is plain language (illustrative):

```
create epics from the spec
plan the next epic
plan epic E2
check readiness of E2
where are we?
```

## What it writes

```
plan/
  epics.yaml                    thin index: id, title, goal, caps, depends_on, status
  epics/E1-foundation/
    EPIC.md                     goal, exit criterion, scope, team, epic decisions, Decision Log
    stories.yaml                order and structure only
    stories/E1-1-scaffold.md    one file per story
    CONTRACTS.md                only when the epic runs 2+ lanes
```

Ids and layout in full: [Artifacts and Layout](Artifacts-and-Layout.md).

### Epics

- An epic is a milestone the user can see ("after E2, an analyst can run a search end to end"). Never one epic per technical layer.
- Fewest epics that deliver the spec, in delivery order, no forward dependencies. The first epic produces something runnable.
- Every CAP/QR lands in an epic, or under `uncovered:` with a reason.
- **A feature-sized spec is one epic.** At most three CAPs and no irreversible step (a destructive migration, data deletion, a deploy trigger; an additive migration with a working downgrade is fine): one epic that covers every CAP. The table says so instead of asking; answer `split` to divide it.
- You review the whole `epics.yaml` in one pass.
- Only the first epic gets stories now; the others keep their `EPIC.md` until their turn ("just in time").

```yaml
# plan/epics.yaml (illustrative)
spec: SPEC.md
architecture: ARCHITECTURE.md
uncovered: []
epics:
  - id: E1
    title: Foundation
    folder: epics/E1-foundation
    goal: A user can add a document and see it listed.
    caps: [CAP-1, QR-1]
    depends_on: []
    status: active
  - id: E2
    title: Search
    folder: epics/E2-search
    goal: An analyst can search documents and open a result.
    caps: [CAP-2, CAP-3]
    depends_on: [E1]
    status: planned
```

### Stories

- `stories.yaml` keeps order and structure only. It has no status and no requirement text.
- Each story file is a stub: frontmatter, one sentence, Given/When/Then acceptance. [kiwa-build](kiwa-build.md) grows the same file into the build spec.
- **Stories point, they do not copy.** `caps` holds CAP-/QR-/UJ- ids and `rules` holds AD ids; the text stays in SPEC and ARCHITECTURE.
- A feature-sized epic is **one story**, the *feature story*: it claims every CAP of the epic and its build-spec cap is twice the plain one. Split only along a real seam (an irreversible step that wants its own checkpoint, or a CAP that needs a different security treatment).
- Rules: fewest stories that deliver the epic; thin vertical slices; one user-facing goal each, small enough for the build-spec cap (kiss: 1,000 tokens); no forward dependencies in a lane; every claimed CAP covered. You review the list in one pass.
- `checkpoint: spec` goes on risky, irreversible or ambiguous stories (and `<E>-0`). Default `none`.

```yaml
# plan/epics/E2-search/stories.yaml (illustrative, single lane)
epic: E2
lanes: []
stories:
  - id: E2-1
    title: Search by keyword
    file: stories/E2-1-keyword-search.md
    lane: ''
    depends_on: []
  - id: E2-2
    title: Open a result
    file: stories/E2-2-open-result.md
    lane: ''
    depends_on: [E2-1]
```

```markdown
---
id: E2-1
title: 'Search by keyword'
epic: E2
lane: ''
caps: [CAP-2]
rules: [AD-2]
seams: []
checkpoint: none
status: todo
blocked_reason: ''
---

# E2-1 — Search by keyword

A user types a keyword and gets matching documents (CAP-2).

## Acceptance

- Given 3 documents and one containing "invoice", when the user searches "invoice", then only that document is listed.
- Given no match, when the user searches, then an empty-state message is shown.
```

Frontmatter written by `kiwa-plan`: `id`, `title`, `epic`, `lane`, `caps`, `rules`, `seams`, `checkpoint`, `status`, `blocked_reason`. `kiwa-build` adds its own keys later (route, hashes, metrics); see [kiwa-build](kiwa-build.md).

### Status values

| Where | Values |
|---|---|
| Story file (`status`, the only home) | `todo`, `draft`, `ready`, `in-progress`, `in-review`, `done`, `blocked`, `retired` |
| `epics.yaml` and `EPIC.md` | `planned`, `active`, `done` |

- `blocked` needs `blocked_reason`. `retired` stories stay listed but do not count.
- After drafting stories, `kiwa-plan` sets the epic `active` in `epics.yaml` and `EPIC.md`.
- Who builds a story right now is a claim, not a status ([CLI Plan Tooling](CLI-Plan-Tooling.md)).

## The headcount question

Before drawing stories, `kiwa-plan` asks, in one message (not for a feature-sized epic: it records `One person, one agent, single lane` under `## Team` and says so in the stories table; answer `team` to be asked):

1. How many people or parallel agents work on this epic at the same time?
2. If more than one: names, ownership split, integration branch, merge cadence.
3. If more than one: are the builders agents run by one person (`contracts: lite`) or separate people (`contracts: full`)?

The answers go under `## Team` in `EPIC.md`.

- **One lane:** nothing else changes.
- **2+ lanes:** it needs the module table in ARCHITECTURE.md (else it recommends [kiwa-architecture](kiwa-architecture.md) first). It writes `lanes` into `stories.yaml` and a `CONTRACTS.md`. Story `<E>-0` implements the contracts and comes before any lane story. Details: [Parallel Teams](Parallel-Teams.md).

## Readiness check

Closes each epic plan. One question: could each developer build these stories without inventing decisions nothing records, and will the pieces fit?

It runs `node _kiwa/bin/kiwa.js check --epic <E>` first, then reads what a script cannot judge: decisions recorded, document conflicts, buildable stories.

| The script flags | Level |
|---|---|
| Missing folder, `EPIC.md` or story file; story file not listed in `stories.yaml`; active epic without `stories.yaml` | error |
| Bad or duplicate ids; frontmatter id or epic not matching the index; unknown lane | error |
| Status in `stories.yaml`; unknown status; `blocked` without `blocked_reason` | error |
| Unknown or cyclic dependency; forward dependency in the same lane | error |
| Lanes without `CONTRACTS.md` or `<E>-0`; overlapping lane modules; seam without an owner (or, in `full`, a checkpoint) | error |
| Story `caps` outside the epic's caps; unknown AD in `rules`; lane first story waiting on more than `<E>-0`; overdue decision; a point due by a whole epic whose stories exist; an `exit` row the Exit criterion does not name | warning |
| `Decisions due` row with a bad or repeated id, no `Decide by`, or a decide-by story missing from an epic that has its story list | error |

Project-wide CAP coverage (every CAP/QR is in an epic or `uncovered:`) is checked only by a full `check`, not by `--epic`. Errors must be fixed; warnings are reported. Verdict:

- **PASS:** one line; next is `kiwa-build` on `<E>-0` (multi-lane) or the first `todo` story.
- **CONCERNS:** each gap named; you choose: proceed or fix.
- **FAIL:** findings by severity, each naming the skill that fixes it.

Launch-stakes projects, epics over about 15 stories, and multi-lane epics also get a `check` worker run against the doc rubric; the agent verifies its findings.

## Decisions due

**A point whose wrong answer is costly must have a place, a deadline and a proof, so it cannot be lost between the review that found it and the story that has to handle it.** It is for four consequences only: confirmed data is lost, state diverges between two attempts, an external effect happens twice, a trust boundary is crossed. Everything cheaper stays in the SPEC's Open Questions or `deferred.md`.

Each point is a row of the epic's `EPIC.md` → `## Decisions due`, in every epic:

```
## Decisions due
| ID | Point (scenario -> consequence) | Source | Decide by | Outcome |
|---|---|---|---|---|
| R-1 | A late result of attempt A rewrites attempt B | SPEC Open Questions | E3-2 | open |
| R-2 | A restart loses a file already confirmed with 200 | AD-3 | exit | open |
```

| Column | Meaning |
|---|---|
| ID | `R-n`, global, never renumbered or reused |
| Decide by | the story that cannot start before it; `exit` (the epic cannot close before it); or the epic id while its stories do not exist yet, narrowed to a story when they are planned |
| Outcome | `open` · `decided: <where recorded>` · `proved: <test or demo>` · `accepted: <who, date>`. `decided` and `accepted` are your words; `kiwa-build` writes `proved` when the test that names the point passes (`kiwa-change retro` for an `exit` row) |

The point and its source can be in your language; `R-n`, `open`, `decided`, `proved`, `accepted` and `exit` stay in English because the scripts read them. Rows come from the SPEC's Open Questions, ARCHITECTURE's Deferred and the findings of the architecture review, copied when the epic is created or its stories are planned. [kiwa-architecture](kiwa-architecture.md) asks the four cases *delay, duplicate, restart, second attempt* of every asynchronous flow, which is where most rows start.

What the scripts do with them, with no new step:

| Moment | Effect |
|---|---|
| `kiwa next` | a story with an open row due before it is listed as `waiting`, not offered |
| `kiwa-build` start (`check --story`) | `decisions/open` is an error: build stops and asks you, with options. In `--auto` the story is set `blocked` |
| `freeze` | refused until every `decided` row of the story is named on an `AC-n` line of its frozen block, so a test that names the criterion covers the point |
| epic close | `check` errors on a `done` epic with a row neither `proved` nor `accepted`, or without exit evidence |

Only a human moves a due date or accepts a risk. The scripts check that the point is named and the evidence written; whether the proof really shows the behavior is for the reviewers and the retro.

## Status, deferred items, closing an epic

`status` runs `next` and `check`, then reports an epics table, a per-lane table for each active epic, blocked stories, stories `waiting` on an open decision, due seam checkpoints, overdue decisions, pending contract changes, deferred items worth promoting, and `Next:`.

- **Deferred items** live in each epic's `deferred.md` and in `plan/deferred.md` (ad-hoc and cross-epic). [Review and Triage](Review-and-Triage.md) and `kiwa-build` append to them. `status` points out which deserve a story; a promoted item becomes a story in `stories.yaml` with the next free id.
- **All stories `done`:** `kiwa-plan` recommends `kiwa-change retro` and sets the epic `done` in `epics.yaml` and `EPIC.md` once its exit evidence is written and every `Decisions due` row is `proved` or `accepted`; otherwise it stays `active` and `status` names what is missing. `check` warns when a done epic with no rows has no `## Exit evidence`, and errors when it has rows.
- **Blocked stories, failed checkpoints, or deferred items that point at a plan problem:** it recommends `kiwa-change course` ([kiwa-change](kiwa-change.md)).

## See also

- [Artifacts and Layout](Artifacts-and-Layout.md): the `plan/` tree, ids and statuses in full
- [Parallel Teams](Parallel-Teams.md): lanes, `<E>-0`, `CONTRACTS.md`, seams
- [CLI Plan Tooling](CLI-Plan-Tooling.md): `check`, `next`, `claim` in detail
- [kiwa-build](kiwa-build.md): what happens to a story file next
- [kiwa-change](kiwa-change.md): `course` and `retro`
