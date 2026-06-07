# Hooks and Agent Recall

Hooks are how AIppocampus becomes useful before the user manually remembers to
search. They should be quiet, opt-in, and safe to fail.

## Two Hook Families

| Hook | When it runs | Job |
| --- | --- | --- |
| Prompt hook | Before a user prompt reaches the agent | Notice relevant recall routes or small evidence |
| Lifecycle hook | Session start, stop, compact, and related events | Refresh clean source, indexes, registry state, and due maintenance |

Prompt hooks should not rebuild heavy indexes or mutate raw source. Lifecycle
hooks handle deterministic maintenance with bounded work.

## Recall Scents

A recall scent is a light signal that prior source may matter. It can influence
where the agent looks next, but it is not evidence.

Good agent behavior looks like:

1. Notice scent.
2. Open the smallest useful route.
3. Reopen source before strong claims.
4. Mark uncertainty when source is missing, stale, blocked, or weak.

## Progressive Recall

Progressive recall separates "find the route" from "open the evidence."

| Stage | Purpose |
| --- | --- |
| `recall_context` | Return a small handle or route without exposing too much source |
| `recall_deepen` | Use the handle to reopen source-backed context when needed |

This keeps vague user cues from immediately dumping private memory into the
foreground prompt.

## Activation Surfaces

Activation surfaces are non-source navigation rows: ambient cache, working
memory candidates, semantic triggers, active recall locks, and similar sidecars.

They need authority budgets because stale or conflicting navigation can drag
the agent in the wrong direction. When in doubt, source wins.

## Question Tracking

Question tracking helps AIppocampus notice recurring unresolved questions
across threads. It is useful for continuity, but it should not turn every idea
into a task. Questions become actionable only when source and context support a
clear next step.

## Source Trail

- [Ambient Hooks Reference](https://github.com/Sapientropic/AIppocampus/blob/main/skills/aippocampus/references/ambient-hooks.md)
- [Maintenance and Operations](https://github.com/Sapientropic/AIppocampus/blob/main/skills/aippocampus/references/maintenance-and-operations.md)
- [Question Tracking Architecture](https://github.com/Sapientropic/AIppocampus/blob/main/docs/architecture/question-tracking-subconscious.md)
- [MCP and Public API](MCP-and-Public-API)
