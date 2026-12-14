---
name: rust-tokio-style
description: "Apply self-contained Tokio Rust rules before writing or review in async service repos: scoped budgets, queue item/byte accounting, cancellation, supervised shutdown, and Ousterhout guidance."
---
# Skill: rust-tokio-style
Apply the embedded common and Tokio rules on load, before Rust writing or review
in a matching async service repository. No follow-up source reads are needed for
runtime use. The embedded profile is not permission to disregard
repository-specific contracts.

The documents in `/Users/anders.jensen/code/sf-sdlc/docs/` remain the authoring
SSOT: update those documents first, then refresh the marked sections together
in all affected skills. Embedded link paths are relative to that docs directory,
not this skill directory.

The inline common source deliberately corrects its profile-applicability claims
and Alox link: Alox uses standalone AloxStyle, not sf-sdlc common rules. These
source-reference corrections do not change the CLI or Tokio rules.

<!-- BEGIN INLINE: rust-style.md -->
# Rust Style — Common House Rules (SSOT)

Single source of truth for the fleet's shared Rust house rules. Adopted by
`rust-cli-style` (attended-app) and `rust-tokio-style` (service-unattended). The
[`rust-alox-style`](rust-alox-style.md) lens records the enum/type-state subset
this file shares with
[standalone AloxStyle](https://github.com/acje/aloxstyle/blob/main/aloxstyle.md),
which remains canonical for the full Alox profile. The profiles hold what they
distinguish; this file holds what they share. Target classes are unchanged: the
two checker classes (`attended-app`, `service-unattended`) and the three
documentation profiles remain separate.

**Provenance (grounded recovery, not live authority).** The original house rules
below were recovered from the
archived pre-slim global `references/shared-opencode/AGENTS.md.ref` sections
House style — Rust comments (:428-464), House style — Rust control flow
(:465-513), Rustling — selective TigerStyle adaptation (:515-528),
Construction-path review inventory (:530-551), and Rust/Tokio resource contracts
(:563-632). Same rules are cited by `templates/AGENTS.attended.md`,
`templates/AGENTS.unattended.md`, `AGENTS.md`, and the `rust-design-evidence`,
`code-review`, and `linus` guidance. The live `~/.config/opencode/AGENTS.md`
no longer hosts these sections; this file re-homes the backed rules. Do not
blindly restore drift — recovery claims require a backing citation above. The
Ousterhout section is a separate, user-authorized addition, not recovered text.

## Rust comments (house)

No plain comments in `*.rs`: no `//`, no `/* … */`, and no exceptions (`SAFETY`,
`TODO`, `#[allow]` justification, commented-out code). Doc comments (`///`,
`//!`) exist only where documentation is part of the code contract: `pub` API
surfaces (`# Errors`/`# Panics`/`# Safety` where the signature warrants),
`unsafe fn`/`unsafe trait` (mandatory `# Safety`), and in-scope doctests. A doc
comment is not a rationale host; durable rationale lives in ADRs, commit
messages, or beads. Code that needs a why-comment is wrong: restructure.

## Control flow (house)

One decision must not be split between leading `if … { return … }` guards and a
`match` deciding the rest. Fix the type first (make illegal states
unrepresentable — sentinel `""`/`0`/magic default) so the guards have nothing
to reject; the single match then falls out. This is **not** "always
exhaustive": guards, `?`, `let else`, `continue` guards in loops, early-return
short-circuits, and guards establishing scrutinee validity are exempt. No
clippy lint or CI gate; review surfaces it as `guard-then-match-split`.

## Construction-path inventory

For each changed invariant-bearing type, name the invariant and caller boundary
(including module visibility) and distinguish untrusted DTOs from validated
values; inventory every construction route, recording valid and invalid
evidence (artefact `illegal-state-representable`): public fields/struct
literals, constructors/builders, `Default`, `From`/`TryFrom`, serde/custom
deserialization, and mutation routes (setters, mutable references, `DerefMut`). Mark absent routes explicitly; a safe primary constructor
does not excuse an unchecked alternate route; private fields constrain outside
callers, not the defining module. For each route cite how the invariant is
preserved or give a constructible counterexample. Record a valid boundary case,
an invalid-state witness, the enum/newtype/private-cx remedy when needed, and
an accept/reject verdict with a named compile-fail or runtime test —
distinguish read-level assessment from an executed test. Incomplete
route evidence is a review gap, not proof of safety. Do not invent artificial
restrictions: independent booleans stay booleans, genuine optionality stays
`Option`, and a boundary returning `None`/`Err` is valid.

## Closed error enums

Public error and state enums MUST NOT carry `#[non_exhaustive]` (C4.5/C4.6):
variant sets are complete within a major semver line, so unhandled states are
unrepresentable at compile time. Matching discipline is profile-scoped; the
attended profile forbids `_` catch-alls on closed error/state enums where a new
variant needs an explicit handling decision — see `rust-cli-style.md` § Closed
errors & exit taxonomy. Enforcement is repository-owned and layered: the
compiler, the `[lints.clippy]` roster (`clippy::wildcard_enum_match_arm`,
`clippy::match_wild_err_arm`) under `-D warnings`, the lexical
`#[non_exhaustive]` guard in `scripts/verify.sh` (defense-in-depth; no clippy
lint forbids the attribute itself), and the `[[inventory.evals]]`
`exhaustive-enum-usage` registry entry ([`../AGENTS.md`](../AGENTS.md) § Closed
Error Enum Policy).

## TigerStyle / TigerBeetle provenance

Selective adaptation, never a blanket import. Sources: TigerStyle (2024)
`https://tigerstyle.dev/` and TigerBeetle "A database without dynamic memory"
(2022-10-12) `https://tigerbeetle.com/blog/2022-10-12-a-database-without-dynamic-memory/`,
assessed in `docs/aspect-quality-assessment.md:22-23` and in gh-report beads
`ghr-9e7f5`/`ghr-d4nk2` (2026-09-06). Adopted: explicit limits as scoped
budgets (items/bytes/tasks, deadlines, ownership), assertions at validated input
boundaries assessing both valid and invalid cases, illegal-state modelling, and
the construction-path inventory. Rejected as blanket imports: static-memory-only,
no-recursion, u32-preference, "zero dependencies", and new naming mandates.
Strict no-allocation applies only when a scoped phase explicitly requires it; a
finite run is evidence for that run, never a universal guarantee. Type
grounding lives in `rust-design-evidence` § Type Restructuring and § Evidence
Selection.

## Ousterhout — reduce complexity at module boundaries

Selective Rust adaptation of John Ousterhout's principles from the
user-supplied structural refactoring checklist (2026-11-02), not verbatim
quotations or a wholesale adoption of his coding style. Applies to all three
profiles; each profile gives concrete applications. Existing comment rules,
error distinctions, resource contracts, and repository-specific constraints
remain in force. This guidance adds no checker class, lint, or mandatory gate.

### Module boundaries: deep modules, not layers for their own sake

- Pull complexity downward: let a module handle specialized logic, internal
  configuration choices, and bookkeeping behind a small, useful interface.
  A deep module provides substantial capability with little caller knowledge;
  it need not be a large module. Do not hide caller obligations, resource
  costs, externally meaningful policy choices, or failure behavior.
- Merge shallow, tightly coupled components when one cohesive module reduces
  the concepts and coordination callers must understand. Do not combine
  unrelated responsibilities merely to reduce the number of types or files.
- Remove pass-through methods and layers that only repeat another interface;
  let callers communicate directly with the actual owning module. Preserve
  boundaries that enforce validation, authorization, ownership, supervision,
  or a genuine abstraction, even when their implementation is small.

### Information hiding: one owner for each design decision

- Consolidate shared knowledge of a format, representation, or configuration
  rule in the module/type that owns it. Parse and validate at its boundary;
  dependent modules consume meaningful operations or validated values instead
  of repeating the rule or accessing representation details directly.
- Hide internal data structures and changeable algorithms behind an abstract
  API. Share the abstraction, not mutable internals; do not build a global
  catch-all module or conceal information callers need for correctness.

### Interfaces and errors: fewer concepts, honest semantics

- Define avoidable errors out of existence through simpler semantics: an empty
  collection for a valid no-results query, or an already-completed operation
  treated as success when the contract is genuinely idempotent. Validate once
  and use types inward. Never turn malformed input, permission/I/O failures,
  resource exhaustion, or Unknown into empty success; preserve meaningful
  `Option`, `Result`, and closed error distinctions. Changes to observable
  semantics require the normal contract approval, not just a refactoring label.
- Prefer somewhat general-purpose operations that cover related current uses
  without exposing implementation details. Generality should simplify today's
  callers, not introduce speculative extension points, flag combinations, or
  frameworks for hypothetical future requirements.
- Bundle repeatedly co-travelling parameters into a cohesive, named request,
  configuration, or context type. Keep invariants at its construction boundary;
  do not replace explicit inputs with an opaque parameter bag, unrelated
  dependencies, or fabricated relationships between independent values.

### Before and during structural refactoring

- Establish passing automated tests for the affected observable behavior before
  restructuring; add missing characterization/regression coverage first. Prefer
  contract-level assertions that survive changes to private structure, with
  focused unit tests where useful. Keep behavior changes separate and follow
  the existing TDD and tier-scoped verification cadence.
- Before a major rewrite, sketch at least two materially different designs and
  compare caller knowledge, information leakage, failure paths, ownership, and
  profile-specific resource costs. Record the choice and rationale in the
  appropriate ADR or bead, not plain Rust comments; no diagram tool is required.
- Reserve roughly 10–20% of task effort for design improvement and nearby
  cleanup while planning the task. This is an investment guideline, not a
  measured compliance quota or authority to expand scope. Keep cleanup relevant,
  small, reversible, and separate from behavioral changes; defer larger work to
  a bead rather than silently growing the task.

Profile applications: [attended CLI](rust-cli-style.md#ousterhout--cli-application),
[Tokio](rust-tokio-style.md#ousterhout--tokio-application),
[Alox lens](rust-alox-style.md),
[standalone AloxStyle](https://github.com/acje/aloxstyle/blob/main/aloxstyle.md#design-deep-modules).
<!-- END INLINE: rust-style.md -->

<!-- BEGIN INLINE: rust-tokio-style.md -->
# Rust Style — Tokio (Service-Unattended / Async)

Documentation lens for the `service-unattended` target class under
`unattended-async-tokio` (`templates/AGENTS.unattended.md:86-95`). Adopts the
common rules in `rust-style.md`; this file adds only what distinguishes Tokio
services. It is a documentation lens, not a third checker class — `sf-sdlc`
decides controls from `opt_in_controls`, never from Markdown. `resilient_tokio`
is opt-in for services on a Tokio/tokio-style runtime. Recovery source:
archived `AGENTS.md.ref:563-632` + template FLEET-RES-01.

## Resource budgets (scoped, FLEET-RES-01)
- Name limits with units (bytes, items, tasks, attempts, depth, elapsed time).
  Unknown limits are gaps, not invented constants.
- Account queue **items and bytes separately**, plus active tasks, waiting
  producers, retries, and completed results awaiting consumption. A bounded
  channel alone does not bound memory.
- Admission: bound work before unbounded spawning or payload retention; if
  admission waits, bound the waiters and what they retain.
- Keep permits/charges alive for the actual resource lifetime via ownership and
  RAII, released exactly once, including error paths and cancellation. Use
  checked size/accounting arithmetic; overflow is an explicit failure, never
  wrapped admission credit.
- No blanket no-allocation or no-runtime ban: prefer idiomatic safe Rust (RAII,
  `Result`, async I/O, bounded channels, synchronization suited to the
  workload). Strict no-allocation only for a declared scoped phase with
  measurement.

## Progress, cancellation, shutdown
- Bound individual work units, retry attempts/deadlines, and recursion depth —
  never a finite iteration count on the service's lifetime loop.
- Lifetime loops need reachable, supervised shutdown (`CancellationToken`) and
  bounded work between shutdown checks; use `tokio::select!` to make progress.
- Dropping a task handle does not cancel an async task: cancel explicitly and
  await task completion during shutdown.
- Cancellation accounts for partial I/O, protocol state, and ownership transfer;
  dropping a future is not rollback of external effects.
- Fairness uses bounded batches and deliberate scheduling opportunities; an
  `await` that is immediately ready is not proof of yielding.
- Blocking work uses a bounded admission path with a shutdown policy;
  `spawn_blocking` alone guarantees neither admission control nor cancellation.
- Record the contract in the mission bead (Boundary / Budget / Exhaustion /
  Evidence). Named review artefacts: `resource-contract-gap` and
  `resource-bound-violated`. Backpressure names where execution waits, the
  deadline, and data retained while waiting.

## Closed errors & exit taxonomy
- Closed error and state (domain) enums, no `#[non_exhaustive]` (C4.5/C4.6).
  Variant sets are complete within a major semver line.
- Prefer explicit variant arms. Do not use `_` catch-alls on closed error or
  state enums where the compiler can prove exhaustiveness and a new variant
  would require an explicit handling decision.
- Wildcards remain idiomatic, and are not violations, for: external
  `#[non_exhaustive]` enums; non-enum scrutinees; and deliberate fail-closed
  defaults documented in place.
- Enforcement: `clippy::wildcard_enum_match_arm` + `clippy::match_wild_err_arm`
  under `-D warnings`; the lexical `#[non_exhaustive]` gate covers the attribute
  side only.
- Map a domain failure to exit `1` and an environmental or unknown result to
  exit `2` at the process boundary; an Unknown service outcome is never clean.
  Stream separation (`stdout` findings, `stderr` telemetry) is a shared common
  rule (`rust-style.md`).

## Ousterhout — Tokio application
Applies the [common complexity-reduction guidance](rust-style.md#ousterhout--reduce-complexity-at-module-boundaries)
to async services while preserving the resource and shutdown contracts above.

- Let a cohesive service owner manage its task state, admission accounting,
  retries, and shutdown. Expose domain operations rather than making callers
  coordinate raw channels, join handles, and permit bookkeeping. Hide mechanism,
  not item/byte limits, admission outcomes, deadlines, or cancellation semantics.
- Remove task/channel chains that merely forward the same request without a
  distinct responsibility. Retain stages that provide real isolation,
  backpressure, protocol translation, or supervision; merging components must
  not create unbounded work, starve peers, or weaken fault handling.
- Give protocol/configuration knowledge one owner; use typed requests and
  cohesive related parameters instead of leaking transport details into every
  caller. Keep ownership and the lifetime of resource charges explicit.
- Make repeated shutdown requests harmless when that is the declared contract,
  but still cancel and await owned tasks. Closed channels, partial I/O, exhausted
  capacity, and timeouts must not become fabricated success or automatic
  unbounded retries. Dropping a future remains distinct from rollback.
- Before restructuring, test admission and exhaustion, cancellation during work,
  partial progress, and supervised shutdown at the affected boundary. Compare
  alternative designs by retained bytes/items, task ownership, scheduling, and
  failure recovery, not just by the number of API methods.
<!-- END INLINE: rust-tokio-style.md -->
