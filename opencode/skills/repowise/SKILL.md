---
name: repowise
description: Use when exploring or answering questions about a RepoWise-indexed codebase, including architecture, implementation, relationships, and relevant source files.
---

# RepoWise exploration

**Modified for OpenCode on 2026-11-08.** Adapted from Repowise's
[codebase-exploration skill at 7ccd63f1b97d4f9f15dd79f930233f75e66d3e94](https://github.com/repowise-dev/repowise/blob/7ccd63f1b97d4f9f15dd79f930233f75e66d3e94/plugins/codex/skills/codebase-exploration/SKILL.md).
This adaptation is AGPL-3.0-only; the adjacent `LICENSE` applies to this
adaptation, not the surrounding configuration repository.

This is optional guidance, not a fleet routing mandate. The consuming repo's
AGENTS instructions and security policy take precedence; Graphify guidance is
unchanged. Identify the intended OpenCode Location and selected repo explicitly;
do not assume the config directory is the repo. Send only necessary paths,
identifiers, and brief questions; never send secrets.

## Exploration

- Exact identifier, string, or path: Grep, Glob, or Read is often fastest.
- Unfamiliar area: `get_overview` once; a specific how/where/why question:
  `get_answer` first, one subject per question. Cite evidence and confidence;
  even at high confidence verify decisive behavior and invariants in live source.
- For an uncertain answer, follow named evidence, `candidate_files`, and actual
  returned targets into one batched `get_context`; retrieve only needed bodies
  via `get_symbol` with returned IDs. Read source directly when appropriate.
- For a concept: `search_codebase`, batch relevant hits with `get_context`, then
  retrieve only needed bodies. Do not scan a file one symbol at a time.
- For callers or a proposed rename, request context `references`. A complete
  edit set requires a `complete` marker covering the actual scope and fresh
  input; otherwise verify against live source. `get_why` provides history and
  decisions; `get_risk` evaluates changes or history, not every read.

Indexed facts can be stale, including for uncommitted changes even without a
warning. Completeness does not extend beyond stated coverage or freshness.
Errors and unavailable tools are **Unknown**, not empty results or no matches.

## Code Mode

Discover current signatures first; MCP tools are callable only inside `execute`:

```js
return search({namespace: "repowise", limit: 50})
```

Use the exact discovered paths and object-shaped arguments, for example:

```js
const repo = "<selected-repo-path-or-alias>"; // replace with the intended repo
return await tools.repowise.get_answer({repo, question: "How does request routing work?"})
```

These abbreviated calls are also **inside `execute`**, prefixed with
`await tools.repowise.`; variables are selected inputs or actual returned values.
Return results needed by the caller; never use positional calls or bare paths as
symbol IDs.

| Purpose | Object call |
|---|---|
| Orient; search | `get_overview({repo})`; `search_codebase({repo, query})` |
| Batch relationships, including callers | `get_context({repo, targets, include: ["references"]})` |
| One needed body | `get_symbol({repo, symbol_id})`, with ID from a previous result |
| History and change risk | `get_why({repo, query, targets})`; `get_risk({repo, targets})` |
| Optional change, health, cleanup evidence | `get_change_risk({repo})`; `get_health({repo, targets})`; `get_dead_code({repo})` |

Assessments are evidence, not permission to edit or delete. A whole-file Read or
context skeleton is preferable to a separate body call for every symbol.

## Index and CLI safeguards

If the index is missing, report it and request explicit approval for guarded
setup of the selected target; never initialize automatically. Before approved
initialization, inspect existing `.repowise/` config and index without reading
dotenv contents; deliberately keep generated `.repowise/` out of commits.
Never read or log `.repowise/.env`; consuming user and repo policies govern
process access. Local MCP permission is not general consent. Loading this skill
or exploring never runs init or update.

For optional status, discover the executable first. Refresh is a write and needs
explicit target-specific authorization; inspect its effects first. Replace the
placeholder with the selected path, never a default CWD:

```sh
rw=$(command -v repowise || true)
if [ -z "$rw" ] && [ -x /Users/anders.jensen/.local/bin/repowise ]; then rw=/Users/anders.jensen/.local/bin/repowise; fi
if [ -z "$rw" ]; then printf '%s\n' 'RepoWise executable not found'; else
  target='<selected-repo-path>'
  env REPOWISE_OFFLINE=1 REPOWISE_SKIP_EDITOR_SETUP=1 REPOWISE_PLUGINS='' PYTHONPATH='' PYTHONHOME='' PYTHONNOUSERSITE=1 "$rw" status "$target" --no-workspace
  # Only after explicit authorization, e.g.:
  # env REPOWISE_OFFLINE=1 REPOWISE_SKIP_EDITOR_SETUP=1 REPOWISE_PLUGINS='' PYTHONPATH='' PYTHONHOME='' PYTHONNOUSERSITE=1 "$rw" update "$target" --no-workspace --index-only --no-agents
fi
```

Add `--working-tree` only when authorized to index uncommitted files. Offline
mode is not a network sandbox and does not change the OpenCode model; mock
embeddings do not provide semantic search. Do not propose provider onboarding
or generation merely because results are empty.
