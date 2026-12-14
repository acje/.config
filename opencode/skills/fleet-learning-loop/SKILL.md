---
name: fleet-learning-loop
description: Retain useful Surprise or Opportunity evidence in local Beads, decide whether to promote it, or run an explicitly requested read-only fleet retro.
---

# Fleet learning loop

## Record useful evidence

Record only when the evidence may prevent a repeat or improve a decision, and only within existing bead authority. No routine audit, nil report, extra dispatch or central store. Follow the independent material BackBrief rule in `AGENTS.md`; neither record creation nor tracker failure changes it. Alox review learning stays in `review-learning-loop`.

Use the existing `fleet-opportunity` label for both triggers, plus `mission:<id>` when applicable. Recognize `opportunity:fleet` on legacy records. Use a mission label or evidence link, not a child task or dependency that blocks mission closure.

Keep the description terse: **Trigger** (`Surprise` or `Opportunity`); **Observed vs expected**; **Evidence** (`path:line`, command + exit or bead; mission if known); **Impact and scope**; **Priority** (Beads priority and affected fleet priority); **Possible remedy** (optional, `Unknown` is fine); **Success check** (observable outcome).

Check scoped records before filing. Match the expectation, affected boundary and decision context, not just titles. Link corroborating evidence to the matching record within authority; keep distinct contexts separate. If the lookup is `Unknown`, keep the evidence inline rather than creating a possible duplicate.

## Local Beads access

Pin the verified installed executable by absolute path as `bd_bin` and the authorized canonical repository root as `repo`. Every call uses that executable, `--sandbox` and `-C "$repo"`; reads also use `--readonly`. This path supersedes generic `beads` prime, discovery, and command examples.

Before lookup and again before any mutation, require `"$bd_bin" --sandbox --readonly -C "$repo" where --json` to succeed with `path` exactly the canonical `$repo/.beads` and `database_path` exactly its canonical `$repo/.beads/embeddeddolt`. Check that both are real contained directories on the repository device and that local metadata identifies an embedded backend. Refuse mismatches, symlinks, missing stores, scope or backend overrides, and unverifiable identity. A configured remote mapping does not make an embedded store remote; a remote datastore, push, pull, remote backup, sync, initialization, migration or workspace fallback is not authorized.

## Lookup and select

Use one complete lookup for both recognized labels, including closed tasks. Start with an empty Bash `scope` array; if a mission is explicitly requested, validate its nonempty ID as a single literal of letters, digits, dot, underscore or hyphen, then set `scope=(--label "mission:$mission_id")`. Never fall back to an unscoped lookup on invalid input.

```bash
"$bd_bin" --sandbox --readonly -C "$repo" list --all --limit 0 \
  --label-any 'fleet-opportunity,opportunity:fleet' "${scope[@]}" --json
```

The label union intersects any mission label. Require a complete JSON issue list with usable IDs, status and matching labels; count each ID once, and treat conflicting duplicates as `Unknown`. A failed, denied, incomplete or unparseable required lookup is `Unknown`, not empty: keep the evidence inline, make no deduplication, recurrence or absence claim, and do not write from that result.

Select open or closed candidates by the context match above, not by status alone. Use `"$bd_bin" --sandbox --readonly -C "$repo" show "$id" --json` on the complete returned ID, rechecking label, mission and status before changing that record; follow evidence links only within scope.

## Authorized writes only

For new records, use `labels=fleet-opportunity`, adding `,mission:<id>` when applicable, with `"$bd_bin" --sandbox -C "$repo" create "fleet: $summary" --type task --priority "$priority" --labels "$labels" --description "$body"`. Do not use the legacy alias as a creation label.

For corroboration within existing authority, quote a nonempty new note containing the evidence link and append it without replacing the description or notes. Do not append the same corroboration twice or change status as a side effect:

```bash
"$bd_bin" --sandbox -C "$repo" update "$id" --append-notes "$note" --json
```

Moltke may reopen a matched closed record under existing authority via `"$bd_bin" --sandbox -C "$repo" reopen "$id" --json`. After any write, use the same pinned read-only `show` to verify the intended note, fields or state, preserving unrelated values. If scope, authorization, write success or readback is uncertain, report `Unknown`, retain evidence inline, and do not retry blindly or switch to generic Beads commands.

## Promote and check effect

Moltke may promote a demonstrated contradiction, serious impact or corroborated recurrence into a separately authorized follow-up, with cited evidence, decision owner and success check. No automatic edits or dispatch. After an approved change, check the intended effect against fresh evidence; reopen on recurrence or a failed check, and leave an unmeasured effect `Unknown`. Gardener holds unresolved records across closeout without blocking closure of the completed mission.
