---
name: alox-deep-review
description: "Assure AloxStyle conformance and architectural quality at whole-target scope: module depth (Ousterhout), resource contracts, cross-component failure, test-suite integrity (weakened assertions / test-to-impl coupling), recovery/shutdown, and the 'equivalence-not-green-tests' judgement. Load before a system-scope assurance pass on a no-async Alox service; complements `alox-style`."
---
# Skill: alox-deep-review

System-scope assurance for a no-async Alox service, distinct from `@linus`'s
diff-local review. The canonical `/Users/anders.jensen/code/aloxstyle/aloxstyle.md`
(plus `cargo-lints.toml`, `clippy.toml`, `bugs.md`) is the rule owner; this skill
applies it at whole-target scope.

**Assurance never replaces mandatory pre-merge gates** — `@linus`, `code-review`,
CI, and guard proofs remain required. "Let the deep reviewer catch it" is a
defect.

## Module depth (Ousterhout)

Load `module-depth` § **Tier H**. The three shallowness forms:
`testability-extraction`, `seam-leak`, `five-file-concept`. Admit candidates via
§ Admission lanes (**Hot** / **Planned** / **Blocker** — everything else is
`Parked`); rank by churn × payoff; report the smallest interface that preserves
current behaviour; sweep the Rust signals table.

**Important for Alox**: per `module-depth` § Rule-source resolution, the Alox
profile has **no** style-skill Ousterhout equivalent — `module-depth`'s § Rust
signals plus `rust-design-evidence` § Type Restructuring stand in. Never restate
a module-boundary rule. State the **examined fraction** so a partial sweep can
never read as Clear. Severity per § Severity by provenance: pre-existing depth is
advisory and capped at **High**; it never blocks.

## Resource contracts

Per `aloxstyle.md` § "Bound execution" and § "Budget memory across lifecycles":

- Explicit work in **bounded increments** between reachable timer and shutdown
  checks.
- Bounded **aggregate** memory and work (not just per-item/per-visit).
- Fallible startup setup and **preallocation** before serving; startup failures
  reported through `Result`; no code before `main()`.
- `try_reserve` / prevent implicit growth beyond reserved capacity.
- Bounded, non-blocking `Drop`; fallible shutdown/flush as explicit `Result`
  methods.
- Distinguish readiness/no-progress outcomes from EOF / protocol / TLS / capacity
  rejection.
- Reserve fixed capacity at startup.

Cross-reference `rust-design-evidence` § Rust/Tokio Resource Contracts (permit
lifetimes / RAII, exhaustion behavior, shutdown).

## Cross-component failure

Check contract drift across seams, ordering assumptions, partial-failure
handling, and ADR tensions per `AGENTS.md` § Fleet engineering priorities. Closed
error enums preserved; acceptance-vs-completion distinctions preserved.

## Test-suite integrity (global)

Sweep by module/group, not by diff. Aggregate by **pattern** into one
`assurance-finding` bead with a site list; state the fraction of the suite
examined.

- **tautological-test** — assertion restates the implementation or a fixture the
  test itself built.
- **structure-sensitive-test** — pins private internals / call counts / order /
  representations.
- **mock-reality-drift** — a mock returns shapes / error variants / latency the
  real dependency cannot produce; always-success mocks over fallible paths.

## Recovery / shutdown

Check partial-I/O cancellation, drain/cancel policy, supervised task
termination; fail-stop on unexpected panics; reusing owner state after a caught
panic requires a demonstrated recovery contract.

## "Equivalence-not-green-tests" judgement

Green tests prove only what they assert; they do **not** establish that the
tested behaviour is **equivalent** to the production contract. A Rust API passing
~98% of its tests yet matching only ~25% of production inputs is a real, serious
failure mode. Hunt it:

- Compare test-fixture shapes against the real validation / wire / domain
  contract.
- Check tests assert observable contract/behaviour rather than an implementation
  transcription.
- Look for test-to-impl coupling that hides a domain mismatch (tests written
  against the implementation's view of the world, not the caller's).
- Find input space the tests never explore: valid-but-unusual production inputs,
  error-variant distinctions, resource exhaustion.

State the examined fraction so a partial pass can never read as Clean. This is a
judgement, not a green/red toggle.

## Memory-loop pointer

For system-scope recurring patterns that suggest a durable rule, emit a candidate
learning via `.ooda/tmp/<mission_id>/learning.md` plus a
`learning,review-driven-lint` `bd` bead; it later aggregates into
`sf-sdlc/docs/learnings/` (see `review-learning-loop`), in addition
to any `assurance-finding` bead.

## Classification frame

Anchor to `bugs.md` — fault propagation, state inconsistency,
over-permissiveness, under-checking — as the classification frame for
system-scope findings.
