---
name: review-learning-loop
description: "Turn review-rejections into durable AloxStyle rules: in-session accumulation under `.ooda/tmp/<mission_id>/learning.md`, durable cross-session registration as a `learning,review-driven-lint` bd bead, and a discrete harvest at mission closeout (moltke / feynman clustering) that aggregates learnings into the committed `sf-sdlc/docs/learnings/` folder and proposes candidate AloxStyle lint/style additions for user approval. Owner doc for the loop; emitters: alox-review, alox-deep-review, code-review."
---
# Skill: review-learning-loop

Owner documentation for the loop that converts review-rejections into durable
AloxStyle rules. Emitters: `alox-review` (linus), `alox-deep-review` (hamilton),
`code-review` (non-Rust).

## Purpose & scope

Reviewers keep discovering recurring defect patterns not yet in the deny set or
the style body. This loop converts those rejections into durable rules so the
fleet stops re-learning them. It is a **memory** mechanism only — it never
changes a lint level on its own. The **durable, committed aggregation home** is
`sf-sdlc/docs/learnings/` (the doctrine repo's tracked learnings folder); the
`bd` beads are the coordination substrate and this skill is the owner doc.

## Canonical aggregation (committed)

Aggregated learnings are committed under `sf-sdlc/docs/learnings/` as one file
per recurring pattern (convention: `YYYY-MM-DD-<snake-case-topic>.md` with
Observation / Recurring pattern / Sites / Proposed rule / Status). `.ooda/` and
`bd` beads are ephemeral or coordinating; this folder is the tracked corpus that
survives bead lifecycle and is reviewable in the doctrine repo. Follow the
file convention in `sf-sdlc/docs/learnings/README.md`.

## In-session accumulation

Deterministic path `.ooda/tmp/<mission_id>/learning.md` (never `$TMPDIR`). Each
reviewer appends one entry per candidate pattern: the pattern, `path:line` (or
bead id), why it is a recurring defect, and a proposed rule. `.ooda/` is
gitignored scratch — **never staged**.

## Durable cross-session

Register each candidate learning as a `bd` bead:

```sh
bd create "learning: <pattern>" --type task --labels "learning,review-driven-lint,mission:<id>"
```

with `description` populated: **Observation**, **Recurring pattern**, **Proposed
rule**, **Priority alignment** per Fleet engineering priorities. Populate a
non-empty `description` before handoff.

## Discrete harvest at mission closeout (the step that owns conversion)

`@moltke` (or a `@feynman` clustering pass if volume is high) collects all
`learning,review-driven-lint` beads for the mission, clusters the accumulated
pattern-flags into a few recurring patterns, and **aggregates them into
`sf-sdlc/docs/learnings/`** as one committed file per recurring pattern. Then it
**proposes** candidate AloxStyle additions (new deny/warn lints or style
clauses). **User approves** (medium/high-risk decision per `AGENTS.md`
§ Autonomy). On approval they become additions to the canonical `aloxstyle` repo
(`cargo-lints.toml` / `aloxstyle.md`).

**Lint levels are never changed without explicit user approval.** A mission that
would touch the lint set is a **separate, separately-authorized** change — the
doctrine mission left the lint set fixed at 8 deny + 144 warn. Cluster before
proposing; never carry a single one-off straight to the canonical set.

## Owner & wiring

- **Owner doc**: this skill.
- **Emitters**: `alox-review` (linus), `alox-deep-review` (hamilton),
  `code-review`.
- **Harvest**: `@moltke` at mission closeout, with `@gardener` holding open
  findings. Harvesting learning beads into candidate rules is a
  moltke/feynman step; @moltke's harvest duty is also recorded in
  `agents/moltke.md`.

## Keep overhead minimal

One entry per genuinely recurring pattern; do not emit a bead for a one-off;
cluster before proposing.
