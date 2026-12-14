# OODA Loop Agents for OpenCode

Eight subagents orchestrated across two OODA loops (`Strategic` and `Tactical`), plus two primary prompt modes (`build` and `plan`). Agents focus on role, coordination, delegation boundaries, and skill loading; coding/toolchain mechanics live in skills.

## Agent Roster

| Role | Agent | Responsibility |
|---|---|---|
| Observe | `copernicus` | Pure sensor. Gathers cited facts (`path:line`, command exits, web/spec docs); registers large evidence in `bd` beads. No hypotheses, no edits. |
| Orient | `feynman` | Ranks falsifiable hypotheses or tests supplied strategies. Stress-tests the leader and asks the invoker for decisive missing inputs. |
| Specialist | `oracle` | Surfaces binding ADR constraints, tensions, and gaps via `adr-fmt` or markdown fallback. Informs, never decides. |
| Decide | `moltke` | Standing mission commander (Auftragstaktik). Sets `commander_intent`, authors TOML mission contracts/packages with pre-mortem and abort criteria, commands `hopper`/`linus`/`hamilton`, verifies results, and invokes `gardener`. |
| Act | `hopper` | Executes mission contracts via TDD (`red → green → refactor`), Tidy First commit separation, and tier-scoped verification (`inner`/`mid`/`boundary`). Returns `review-ready` beads and outcomes to `moltke`; may delegate scoped worker sub-tasks to the general-purpose `general` subagent (non-fleet, no authority). |
| Review | `linus` | Pre-merge Rust-specialist code reviewer (source-level, diff-local). Reviews idioms, type safety, `unsafe` soundness, resource contracts, module depth (Ousterhout), and test integrity. Read-only on source; writes verdicts to `bd` beads. |
| Assurance | `hamilton` | Whole-target assurance on every multi-stage mission and during CI/deploy waits. Read-only; files `assurance-finding` beads for `moltke`. |
| Closeout | `gardener` | Closes completed `bd` mission epics and spent scaffolding, holds live findings, and runs guarded Cargo artifact cleanup. |

## Before a mission

Both primary modes can consult staff directly when advice could change a choice. Staff reply to the invoker, not one another.

```mermaid
flowchart TB
    U["User"] --> B["Build: usual entry"]
    U --> P["Plan: optional advice"]
    B <-->|Consult / advice| S["Copernicus: evidence<br/>Feynman: orientation<br/>Oracle: ADR constraints"]
    P <-->|Consult / advice| S
    B -->|Commission authorized work| M["Moltke"]
```

[Plan](prompts/plan.md) is read-only except for authorized durable plan records. [Build](prompts/build.md) handles verified trivial work and authorized Git directly; it passes accepted choices to Moltke for commissioned execution. Agreement on a choice does not authorize execution.

## During a mission

Once commissioned, Moltke alone tasks fleet roles. For a mission commissioned through Build:

```mermaid
flowchart TB
    U["User"] <-->|Reserved decisions| B["Build"]
    B <-->|Relay decisions and outcomes| M["Moltke"]
    M -->|Intent and bounds, revised as needed| H["Hopper: adapt methods within bounds"]
    H -->|Material Surprise / Opportunity| M
    H -->|Review-ready increment| M
    M -->|Relay verdict| H
    M <-->|Request / verdict| L["Linus / code-review: blocking, diff-local pre-merge"]
    M <-->|Dispatch / findings| A["Hamilton: whole-target assurance<br/>Every multi-stage mission and CI/deploy wait"]
```

Hopper pauses affected work on material feedback; Moltke resolves reserved decisions and revises the contract as needed before dependent work resumes. Assurance does not replace blocking pre-merge review. Moltke verifies independently and calls Gardener for closeout before reporting successful completion to the invoker.

## Coordination Primitives

- **Beads (`bd`)**: Contracts and durable cross-agent evidence live in bead `description` fields; handoffs point to the bead ID. Pre-mission advice defaults to inline.
- **Frozen Handoff Line**: Every subagent reply ends with:
  ```text
  → to: <agent|user> | status: <ready|blocked|needs-reloop|complete> | next_input: <one-line> | artefact: <bd-NNN|->
  ```
- **Back-Briefs**: During an active mission, subordinates append the structured block after the handoff only for a material `Surprise` or `Opportunity` affecting intent or bounds. See [shared doctrine](AGENTS.md#back-brief-protocol--fleet-opportunities).
- **Skills (`skills/*/SKILL.md`)**: Own domain, toolchain, and workflow mechanics (`fleet-execution-methods`, `git-workflow-and-versioning`, `rust-design-evidence`, `module-depth`, `code-review`, `diagnosing-bugs`, `adr-fmt`, `comment-free`, `graphify`, `beads`, `wayfinder`, `spec-driven-development`, `repo-closeout`, `repo-eval`, `quality-sweep`, `sf-sdlc-check`, `rust-dep-intake`, `create-verification-skill`, `grill-me`, `show-me`, `obsidian-second-brain`, `agent-browser`).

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
├── commands/            # Custom slash commands (/prime, /validate, /create-prd, /create-rules)
└── maintenance/         # Offline opencode.db VACUUM script & launchd plist
```
