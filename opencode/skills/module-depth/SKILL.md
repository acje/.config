---
name: module-depth
description: Hunt and adjudicate Ousterhout deepening opportunities (deep vs shallow modules) in Rust repositories — two tiers, a small high-impact diff-local set for pre-merge review and a comprehensive churn-ranked suite for whole-target assurance. Owns detection, admission lanes, ranking, provenance severity, and report shape; module-boundary rules stay in the active Rust style skill. Activity-scoped: methods, never authority.
---

# Module Depth

Hunting and adjudication for Ousterhout depth. **Rules live elsewhere**; this
skill decides what to look at, what counts as a finding, how much it matters,
and how to report it without becoming generic cleanup advice.

## What this skill owns

- **Owns**: finding deepening candidates, admission testing, ranking, confidence
  badges, provenance severity, scan scope, report shape.
- **Never**: edit source, change a contract, sequence a refactor (mission
  planning is `@moltke`), add a checker class, lint, CI gate, or dependency.

**Rule-source resolution** (by repo profile, per `AGENTS.md § Rust Style — Operating Selection`):

| Profile | Module-boundary rules come from |
|---|---|
| attended Rust/CLI | `rust-cli-style` § Ousterhout — reduce complexity at module boundaries |
| service-unattended (Tokio) | `rust-tokio-style` § Ousterhout — reduce complexity at module boundaries |
| service-unattended (Alox) | no style-skill equivalent — this skill's § Rust signals plus `rust-design-evidence` § Type Restructuring stand in |

Never restate those rules here. Quote the anchor, apply the technique. Existing
comment rules, error distinctions, resource contracts, and repo constraints stay
in force; depth never authorizes a semantic change.

## Vocabulary

| Term | Meaning |
|---|---|
| **depth** | functionality delivered ÷ interface complexity imposed on callers |
| **locality** | a change concentrates in one module |
| **leverage** | one hidden implementation serves many callers |
| **seam** | the boundary where callers meet the module; *leakage* = callers must know internals |
| **deletion test** | if this module vanished, does its complexity move behind a smaller interface (deep) or spread across the callers (shallow)? |

Depth is relative to callers, not line count. A 30-line function can be deep; a
2,000-line module can be shallow.

**Three shallowness forms** (the compressed taxonomy — hunt these first):

1. `testability-extraction` — pure functions, `pub` widening, or a seam that
   exists only so a test can reach in. Real bugs live in how callers compose it.
   *Testability is never a reason for a seam.*
2. `seam-leak` — the interface exports ordering, representation, or wire detail;
   the caller must orchestrate correctly.
3. `five-file-concept` — one domain noun you cannot understand without opening
   five files.

## Admission lanes (hard gate)

**No candidate becomes a finding without a named lane.** Everything else is
`Parked: <reason>` — one line in the report bead, never an `Issues` row.

| Lane | Admits when | Evidence required |
|---|---|---|
| **Hot** | path is in recent churn (default trailing 90 days) | churn output for that path |
| **Planned** | module sits inside a queued mission or spec blast radius | mission/bead id or spec section |
| **Blocker** | cold code whose shallowness is *what makes it untestable* | names the tests that become writable |

Churn measurement is read-only and cheap:

```sh
git log --since=90.days --name-only --pretty=format: ' ' | sort | uniq -c | sort -rn
```

**Ranking** after admission: churn weight × payoff strength; `leverage`
compounds with caller count. Rank is what the top recommendation uses — the lane
is what makes a candidate admissible at all.

**Bias correction**: zero candidates is a **valid result** — say so explicitly.
This activity is known to over-produce; padding with `Speculative` cards is a
defect, not thoroughness. If every candidate is `Speculative`, the honest verdict
is "nothing worth doing now".

## Severity by provenance (not by agent)

| Provenance | Severity | Blocking |
|---|---|---|
| Introduced by the reviewed diff | `Medium` | yes — blocking-eligible |
| Pre-existing / discovered | `Low` / `Info`, advisory | never |

- **Cap: no depth finding above `High`.** `Critical` belongs to correctness,
  resource, and security axes. A shallow seam never outranks a data-loss bug.
- **Confidence badge**: `Strong` (deletion test clear, friction evidenced) /
  `Worth exploring` (payoff depends on direction of travel) / `Speculative`
  (record only, ignore by default).
- A finding must state payoff as **locality** or **leverage**, and name the
  smallest interface that preserves current caller behaviour. No payoff
  statement → not a finding.

## Rust signals (detection only)

Cheap signals, each falsifiable in one grep or one read:

| Signal | Look for |
|---|---|
| accessor wall | `impl` block that is entirely `fn field(&self) -> &T` |
| pass-through | `self.inner.` chains; one-line `impl` delegating wholesale |
| exported representation | `pub` fields, or `pub` structs whose surface mirrors their fields |
| surface ratio | `pub` vs `pub(crate)` items at crate/module root; `pub use` re-export breadth |
| flag parameter | `bool` / `Option<..>` parameters selecting behaviour — an enum is hiding in them |
| generic tax | generic count or `where`-clause length at *call sites* (that is interface complexity) |
| shallow trait | one required method, no provided methods, single call site, no dyn use |
| sequence repetition | the same 2–3 call sequence repeated across files |
| boundary type leak | `Vec<u8>` buffers, `String` formats, or index pairs crossing a module edge |
| error re-matching | the same error enum matched at multiple call sites instead of aggregated once |
| five-file concept | one domain noun appearing in ≥ 5 modules' public APIs |
| temporal split | `parse` / `validate` / `store` all public — the sequence is the module |
| test-driven widening | `#[cfg(test)]`-motivated `pub`, or constructors existing only for tests |

Judge, don't count: a signal is a prompt to apply the deletion test, not a
finding. Boundaries that enforce validation, authorization, ownership,
supervision, or a genuine abstraction stay even when tiny.

## Tier L — small high-impact set (pre-merge, `linus`)

**Budget**: a few minutes per review; no repo scan, no churn analysis, no HTML.

- **Scope**: files in the review diff, plus their direct `mod` parent/child for
  context. Nothing else. A fleet-wide pattern is a `BackBrief` /
  `fleet-opportunity`, not a finding.
- **Cap**: 3 candidates. Take the three with the clearest deletion test; drop the
  rest silently (do not list "also noted").
- **Required output**, one line per candidate:

  ```text
  deep-module: <signal> @ <path:line> | deletion-test: <pass|fail> | payoff: <locality|leverage> — <one clause> | interface: <smallest shape> | severity: <Medium-introduced|Low|Info>
  ```

  No candidate → `deep-module: none (examined: <module or file names>)`. Naming
  what you examined is mandatory; an unexamined module cannot claim `none`.
- **Severity**: per § Severity by provenance. `Medium` only when the diff
  *introduces* the shallowness. Advisory findings never alone drive `NEEDS WORK`.
- **Never** in Tier L: propose out-of-diff restructuring, redesign a public API,
  or recommend a split "for testability".

## Tier H — comprehensive suite (whole-target, `hamilton`)

**Budget**: bounded by the dispatched scope; state the examination fraction. No
unbounded sweep — pick the churn-ranked top of the target and say so.

1. **Scope and fraction**: name the paths examined and the share of the target
   they represent (`examined: N of M files, X% of churn`). A partial sweep can
   never read as `Clear`.
2. **Sweep all three shallowness forms** (§ Vocabulary) plus the Rust signals
   table; aggregate by pattern, not by incident.
3. **Admit candidates** through § Admission lanes; list `Parked` lines separately
   and briefly.
4. **Rank**, then emit one **Top recommendation** — the candidate this report
   would do first, with the lane that admitted it.
5. **Per candidate card** (in the report bead `description`): files involved |
   friction | plain-English deepening | payoff (locality / leverage) | which
   tests get simpler | before/after shape in ≤ 5 lines | badge.
6. **Deliverables**: one `assurance-report` bead (aggregated findings, site lists,
   badges, fractions) plus one `assurance-finding` bead per actionable
   pattern/group — aggregated is the default; per-test/per-file beads only when
   individually actionable.
7. **Optional HTML** — only into a path confirmed gitignored
   (`git check-ignore -q .ooda` before writing), never into a dirtying repo path.
   Inline CSS and hand-built SVG: no CDN `Tailwind`/`Mermaid` (those fail
   silently offline and under SRI enforcement, and the agent cannot see the
   breakage).
8. **Severity**: capped per § Severity by provenance; depth findings never exceed
   `High` and pre-existing ones are advisory only. hamilton is a survey for
   depth — it never blocks on it.

## Report shapes

```text
Tier: L | H
Scope: <diff paths | target + examined fraction>
Lane evidence: <churn output | mission/bead id | tests-unblocked>
Candidates: <n> (Strong=<n> WorthExploring=<n> Speculative=<n>) | none
Parked: <n> (one line each)
Top recommendation: <candidate | none>
Provenance: introduced=<n> pre-existing=<n>
```

## Anti-patterns

| Anti-pattern | Why it is wrong here |
|---|---|
| Listing everything found | The source pattern's known failure: over-production reads as thoroughness |
| Splitting "for testability" | Buys testability, loses locality; the composed-caller bugs stay |
| Proposing a rewrite | Sequencing is `@moltke`; this skill reports a seam, not a plan |
| Duplicating style-skill rules | Drift; cite the profile anchor |
| Blocking on pre-existing depth | Gate churn for structural debt; survey-only by doctrine |
| "Cleaner" as a payoff | Must be locality or leverage, with a named interface |
| Cold-code catalogue with no lane | Refactors that never pay back |

## Verification

Structural and cheap: frontmatter parses, anchors cited exist, churn command
runs read-only, report shapes complete. There is no automated behavioural check —
a real Tier L/H run in a dispatched agent is the only true probe, and it is
evidence for that run only.

→ to: caller | status: ready | next_input: tiered depth pass per lane and provenance | artefact: -
