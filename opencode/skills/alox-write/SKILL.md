---
name: alox-write
description: "Produce AloxStyle-conforming Rust: the hard-bar 8-lint deny set, the `// SAFETY:` carve-out, explain-via-structure/contracts (no plain comments), the `#[expect]` vs `#[allow]` choice, and running the canonical `-D warnings` gate in the inner loop. Load before writing Rust in a no-async Alox service; complements `alox-style`."
---
# Skill: alox-write

Producer-side application guidance for the **write** loop in a no-async Alox
service. Layered on the canonical rule owner — `/Users/anders.jensen/code/aloxstyle/aloxstyle.md`
(public: https://github.com/acje/aloxstyle/blob/main/aloxstyle.md) — and the
inline body in `alox-style`. This skill maps the canonical rules to the write
gate; it does not restate the style body.

## Anchor block

| Build-side concern | Canonical owner | Maps to the write gate |
|---|---|---|
| Lint levels (8 deny + 144 warn) | `aloxstyle/cargo-lints.toml` | Hard bar — must not introduce a deny lint |
| Deny `unwrap`, `expect` policy, closed error enums | `aloxstyle.md` § "Make outcomes explicit" | Production error handling |
| `// SAFETY:` carve-out + plain-comment prohibition | `aloxstyle.md` § "Explain through structure and contracts" | Unsafe + comment discipline |
| Illegal states unrepresentable | `aloxstyle.md` § "Model valid states" | Type-driven invariants |
| One decision one owner | `aloxstyle.md` § "Give each decision one owner" | Control flow |
| Execution / memory budgets | `aloxstyle.md` § "Bound execution", § "Budget memory across lifecycles" | Resource contracts |
| Test exemptions (unwrap/expect allowed) | `aloxstyle/clippy.toml` (`allow-unwrap-in-tests`, `allow-expect-in-tests`) | Tests only, documented as such |
| Bug classes to avoid | `aloxstyle/bugs.md` | Acceptance + risk-mgmt bar |

## The deny set as a hard bar

The canonical gate is
`cargo clippy --all-targets --all-features -- -D warnings`. The 8 **deny**
lints are a hard bar — introducing any of them FAILS the build:

1. `unused_must_use` (rust)
2. `unsafe_op_in_unsafe_fn` (rust)
3. `unwrap_used` (clippy)
4. `expect_used` (clippy)
5. `allow_attributes_without_reason` (clippy)
6. `dbg_macro` (clippy)
7. `todo` (clippy)
8. `unimplemented` (clippy)

The write bar: **never introduce any of these**, and keep `-D warnings` green
on every edit in the inner loop. The `clippy.toml` test exemptions
(`allow-unwrap-in-tests`, `allow-expect-in-tests`) apply **in tests only**;
unwrapping/expecting in a `#[test]` body is permitted and is documented as a
test-only carve-out, never as a production precedent.

## The `// SAFETY:` carve-out

The single permitted plain comment. It must immediately precede an `unsafe`
block or unsafe operation, and state **only** the soundness argument. Extended
rationale goes in the design decision, commit message, or issue.

- **Scope of the marker**: soundness only. A `// SAFETY:` line that also carries
  a lint justification or an explanation is a defect — trim it to the soundness
  argument.
- **Lint exemption stays separate**: if the same block also needs a lint
  exemption, keep the two distinct. Soundness lives in the `// SAFETY:` marker;
  the exemption's **scope** lives in the `reason` of the `#[expect]`/`#[allow]`
  attribute — never in the comment. Do not merge them.
- **Unsafe fn/trait**: require `# Safety` rustdoc (see below).

## Explain via structure and contracts

Plain line and block comments are prohibited — including safety notes, TODOs,
lint justifications, and commented-out code. If code needs a comment to be
understood, rename/extract/restructure it. `///` doc comments are used **only**
for code contracts: public APIs, unsafe functions and traits, and in-scope
doctests, including `# Errors`, `# Panics`, and `# Safety` where required
(unsafe fn/trait always require `# Safety`). Anchor: § "Explain through
structure and contracts".

## Idiomatic patterns

- **Model valid states**: enums, newtypes, private fields, state machines,
  checked constructors / `TryFrom` to make illegal states unrepresentable;
  reserve `From` for infallible, lossless conversions.
- **Give each decision one owner**: one decision in one place; no split
  guard-then-`match` over the same cases. Guards for genuine preconditions and
  early short-circuits; `?` / `let else` / loop `continue` where they read well.
- **Make outcomes explicit**: closed public error enums (omit
  `#[non_exhaustive]`, keep variant sets complete within a major semver line);
  deny production `unwrap()`, permit `expect()` **only** for a construction-proven
  invariant with a justified per-site lint expectation; checked arithmetic where
  overflow is not excluded by construction; keep validation active in release
  builds. Resource budgets per § "Bound execution" / § "Budget memory across
  lifecycles" table.

## `#[expect(…, reason="…")]` vs `#[allow(…, reason="…")]`

Because `allow_attributes_without_reason` is **denied**, both forms must carry a
`reason="…"`.

- **Prefer `#[expect(…, reason="…")]`**: it errors if the lint stops firing, so
  a dead exemption surfaces immediately and the deny set stays honest. Use it
  whenever you can guarantee the lint fires at this site.
- **Use `#[allow(…, reason="…")]` only** when the lint may legitimately **not**
  fire (e.g. feature-gated / conditional code paths), so `#[expect]` would
  falsely error. `allow` silently permits future occurrences.

Real example: an `expect()` for a construction-proven invariant needs
`#[expect(expect_used, reason="caller has already validated the value; see
<invariant>")]`. A legitimately-conditional path may need `#[allow(...)]`
instead. Cross-reference `rust-design-evidence` § Lint Suppression.

## Run the canonical gate in the inner loop

Per-edit, for fast feedback:
`cargo clippy --all-targets --all-features -- -D warnings`. The 8 deny are a
hard bar that must not be introduced; keep the gate green as part of every
edit, not just at sub-mission boundaries.

## Bug taxonomy link

Point the producer at `aloxstyle/bugs.md` so the write bar includes avoiding
the **under-implementation** (incomplete behavior, under-checking, fault
abandonment), **over-permissiveness** (excessive behavior, state inconsistency,
fault propagation), and **incorrect-implementation** (over-checking, incorrect
logic, invalid code structure, incorrect coordination, resource mismanagement)
classes — its purpose is products that match intended outcomes and leave no risk
unmanaged.

## Memory-loop pointer

If review rejects a defect class, that rejection feeds the durable-rule loop —
see `review-learning-loop`. Two rejections on the **same** defect class →
`SurpriseKind::ReviewRejected`.
