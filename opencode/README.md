# OODA Loop Agents for OpenCode

Two primary modes ([Build](prompts/build.md) and [Plan](prompts/plan.md)) and eight fleet subagents follow the [shared OODA doctrine](AGENTS.md). OpenCode's built-in `general` and `explore` are not fleet roles. See [configuration](opencode.json) for current model bindings, including the built-in overrides.

## Agent Roster

| Role | Agent | Responsibility |
|---|---|---|
| Observe | [Copernicus](agents/copernicus.md) | Gathers cited facts and evidence gaps without hypothesizing. |
| Orient | [Feynman](agents/feynman.md) | Ranks falsifiable hypotheses or stress-tests proposed strategies. |
| Specialist | [Oracle](agents/oracle.md) | Identifies binding architectural decisions, tensions, and gaps; does not decide. |
| Decide | [Moltke](agents/moltke.md) | Sets mission intent and bounds, writes the contract, and commands execution. |
| Act | [Hopper](agents/hopper.md) | Implements the contract, runs verification, and reports to Moltke. |
| Review | [Linus](agents/linus.md) | Gives a blocking, diff-local Rust pre-merge verdict; read-only on source. |
| Assurance | [Hamilton](agents/hamilton.md) | Reviews architecture and resource risks across the whole target. |
| Closeout | [Gardener](agents/gardener.md) | Closes completed epics and spent scaffolding, preserves live findings, and runs guarded Cargo cleanup. |

## Strategic loop: decide and reconsider

Build is the usual user entry. Plan is optional and advisory: read-only except for authorized durable plan records. Before a mission, either can consult Copernicus, Feynman, or Oracle when their advice could change a choice. Staff return evidence or advice only to the invoker, who decides whether to reconsider.

Build handles permitted, verified trivial work and authorized Git directly. For commissioned execution, Build passes the accepted choice and its authorization to Moltke. Agreement on a choice is not permission to act. Once commissioned, Moltke alone tasks fleet roles and can consult the same strategic staff as needed. Build remains the user contact, relaying reserved decisions and outcomes. Commissioning does not change permissions or gates.

```mermaid
flowchart LR
    B["Build"] -->|Commission| M["Moltke<br/>Decide or revise"]
    M <-->|Questions / advice| S["Strategic staff<br/>Observe and orient"]
    M -->|Contract| T["Tactical loop<br/>Write and review"]
    M -.->|If material| A["Hamilton<br/>Architecture review"]
    M -->|Verified| G["Gardener<br/>Closeout"]
    T -->|Evidence or surprise| M
    A -.->|Findings| M

    classDef lead fill:#DBEAFE,stroke:#3B82F6,color:#172554,stroke-width:2px;
    classDef advice fill:#F5F3FF,stroke:#8B5CF6,color:#2E1065;
    classDef work fill:#CCFBF1,stroke:#0F766E,color:#042F2E;
    class B,M lead;
    class S,A advice;
    class T,G work;
```

Approved increments return to Moltke with verification evidence. A material Surprise or Opportunity returns to Moltke to reconsider the affected decision; Hopper pauses affected work.

- **Assurance:** Only Moltke calls Hamilton, in the outer mission/package loop after material architectural work. A single task can qualify; task count or a CI/deploy wait alone never triggers dispatch. Moltke assigns the exact candidate and bounded scope and triages findings. Assurance does not replace pre-merge review.
- **Closeout:** Moltke independently checks Hopper's evidence against the exact candidate and contract, then calls Gardener before reporting the outcome through Build.

## Tactical loop: write, verify, review

The diagram shows the Rust path. Non-Rust review uses the same handoffs through Moltke.

```mermaid
flowchart TB
    H["Hopper · write + verify"] -->|Review-ready + evidence| D["Moltke · dispatch review"]
    D --> L["Linus · review Rust"]
    L -->|Verdict| V{"Moltke<br/>Relay verdict"}
    V -->|Needs work| H
    V -->|Approved| O["Hopper · report to Moltke"]

    classDef lead fill:#DBEAFE,stroke:#3B82F6,color:#172554,stroke-width:2px;
    classDef work fill:#CCFBF1,stroke:#0F766E,color:#042F2E;
    classDef check fill:#FEF3C7,stroke:#A16207,color:#451A03;
    class D,V lead;
    class H,O work;
    class L check;
```

- **Execution:** Hopper alone runs the mission's mechanical checks, returns evidence and review-ready increments to Moltke, and pauses affected work on material feedback. Hopper may delegate scoped non-gate tasks to `general`; the worker reports to Hopper and cannot review the candidate or exercise fleet authority.
- **Blocking review:** Moltke routes Rust to Linus. For non-Rust, a fresh `general` session or another authorized reviewer independently applies [`code-review`](skills/code-review/SKILL.md), read-only and within existing permissions. Neither the implementer nor a worker on the candidate can review it. Moltke relays the verdict to Hopper.

## Coordination Primitives

- **Beads (`bd`)**: Contracts and durable cross-agent evidence live in bead `description` fields; handoffs point to the bead ID. Pre-mission advice defaults to inline.
- **Frozen Handoff Line**: Every subagent reply ends with:
  ```text
  → to: <agent|user> | status: <ready|blocked|needs-reloop|complete> | next_input: <one-line> | artefact: <bd-NNN|->
  ```
- **Back-Briefs**: During an active mission, subordinates append the structured block after the handoff only for a material `Surprise` or `Opportunity` affecting intent or bounds. See [shared doctrine](AGENTS.md#back-brief-protocol--fleet-opportunities).
- **Skills and commands**: [Skills](skills/) own domain, toolchain, and workflow mechanics. [Commands](commands/) define custom slash commands.

## Runtime Notes (OpenCode)

Relocated out of `AGENTS.md`: product behaviour, not fleet doctrine. Check here before treating a config edit as a doctrine question.

- **Config reload**: Config files reload automatically; a request already in progress keeps the settings it started with ([models#caveats](https://opencode.ai/v2/docs/models#caveats)). A session stores its selected agent/model separately and they take precedence over config defaults; selecting a primary agent by ID does not change the session model ([agents](https://opencode.ai/v2/docs/agents)).
- **Force reload**: `/reload` client command (per the OpenCode skill; V2 docs gap) or `opencode api post /api/location/reload` (verified in current OpenAPI: shuts down and rebuilds every loaded location next step boundary, cancelling pending permissions/forms). Do not run these for routine config edits. Restart the service (`opencode service restart`) only when the service is stuck/unhealthy or to activate an installed update, never for config changes ([troubleshooting](https://opencode.ai/v2/docs/troubleshooting)).
- **Tracing**: no per-session trace files are written; the v1 `tracer.mjs` plugin was removed 2026-10-24. Session history lives in the global `~/.local/share/opencode/opencode.db`.

## Layout

```text
~/.config/opencode/
├── opencode.json        # Model bindings, permissions, MCP servers, plugins
├── cli.json             # CLI/theme/session preferences (v2)
├── AGENTS.md            # Shared fleet doctrine (auto-loaded)
├── README.md            # Overview (this file)
├── DB-MAINTENANCE.md    # Offline SQLite maintenance runbook
├── prompts/             # Mode prompts (build.md, plan.md)
├── agents/              # Subagent definitions (8 agents)
├── skills/              # Reusable toolchain & workflow skills
├── commands/            # Custom slash commands
└── maintenance/         # Offline opencode.db VACUUM script & launchd plist
```
