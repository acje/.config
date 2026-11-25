---
name: alox-review
description: "Verify AloxStyle conformance at diff-local scope: the deny-set checkoff, `// SAFETY:` marker correctness (soundness argument + lint-exemption separation), comment-free prohibition, assertion messages as diagnostics not commentary, and routing candidate lints into the review-learning loop. Load before reviewing Rust in a no-async Alox service; complements `alox-style`."
---
# Skill: alox-review

Reviewer-side conformance checkoff at **diff-local scope** for a no-async Alox
service. Source-level only: mechanical verification (clippy, tests, guard
proofs) is owned by `@hopper` / `@moltke` and is never re-run by the reviewer.
Rule owner is the canonical `/Users/anders.jensen/code/aloxstyle/aloxstyle.md`
with its table (`cargo-lints.toml`, `clippy.toml`) and `bugs.md`; this skill
applies the rules as a checkoff, never as a competing owner.

## Deny-set checkoff

1. Confirm the diff introduces none of the 8 deny lints
   (`unused_must_use`, `unsafe_op_in_unsafe_fn`, `unwrap_used`, `expect_used`,
   `allow_attributes_without_reason`, `dbg_macro`, `todo`, `unimplemented`).
2. Flag any introduced denied lint, or a workaround that avoids but **violates**
   `-D warnings`, as a source-level defect (mechanical confirmation stays
   `@hopper`'s).
3. Confirm the canonical gate
   (`cargo clippy --all-targets --all-features -- -D warnings`) would pass at
   source level.

## `// SAFETY:` marker correctness

A checkoff across every touched unsafe surface:

- (a) Every touched `unsafe` block/op/fn/trait has an immediately-preceding
  `// SAFETY:` line stating the soundness argument.
- (b) The marker contains **only** the soundness argument — not a lint
  justification or an explanation.
- (c) If the same block also needs a lint exemption, it lives in the `reason` of
  the `#[expect]`/`#[allow]` attribute — the two stay **separate** (soundness in
  the marker / exemption scope in the reason).
- (d) A `// SAFETY:` line with **no** unsafe block is a PROHIBITED plain comment
  → flag it.
- (e) Unsafe fn/trait require `# Safety` rustdoc.
- (f) The soundness argument is real, not a restatement of the operation — it
  must cover unwind/FFI/path soundness where relevant.

## Comment-free prohibition

Flag **any** plain `//` or `/* */` comment — TODO, why-comments, lint
justifications, noted-out code. Remedy is deletion or restructuring to
self-explanatory code. `///` doc comments only for code contracts (public APIs,
unsafe fn/trait, in-scope doctests with `# Errors` / `# Panics` / `# Safety`
where required). Anchor: § "Explain through structure and contracts".

## Assertion messages as diagnostics, not commentary

`assert!(…)` / `assert_eq!(…)` messages are diagnostics **for the assertion
failure**: they state WHAT invariant/condition failed and the operation/typed
outcome, per the § "Keep feedback actionable and bounded" rule in
`aloxstyle.md`. They are not a narrative why-comment and not a substitute for
commentary. `missing_assert_message` is in the lint table (`cargo-lints.toml`).
Flag assertion messages that are empty/uninformative or that carry prose-style
commentary.

## Route a candidate lint (memory loop)

When a review-rejection exposes a recurring defect pattern that is **not** already
covered by the deny set or the style body, record it as a candidate learning:
in-session `.ooda/tmp/<mission_id>/learning.md` plus a durable
`learning,review-driven-lint` `bd` bead; it later aggregates into
`sf-sdlc/docs/learnings/` (see `review-learning-loop`). The
reviewer is a **source** of candidate rules, never a changer of lint levels.

## Cross-references

- `module-depth` § Tier L — diff-local depth (a few minutes, no repo scan;
  cap 3 candidates).
- `rust-design-evidence` — § Type Restructuring (illegal-state-representable),
  § Lint Suppression.
- `code-review` § Phase 5 — Blocking / Advisory / Unknown for verdict
  adjudication.
- `bugs.md` — classify the defect.

Severity/provenance rule: a **diff-introduced** conformance defect is
blocking-eligible; a **pre-existing** one is advisory and never alone drives
NEEDS WORK.
