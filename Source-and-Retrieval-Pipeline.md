# Source and Retrieval Pipeline

AIppocampus works because source stays reachable. The retrieval pipeline turns
local conversation history into clean, searchable, reopenable evidence without
making summaries the truth.

## Pipeline

```text
provider transcript
  -> clean source
  -> registry and local indexes
  -> search, MCP, hooks, sync
  -> source reopen when claims matter
```

## Conversation Providers

Providers adapt different host formats into a normalized source interface. The
current public story is strongest for Codex and Claude-style local agent
history, with a provider-neutral generic JSONL import path for integrations.

Provider code should answer:

- Where is the source?
- What visible messages can be read?
- How do we form stable source references?
- Which private paths or payloads must stay hidden?

## Clean Source

Clean source is the daily recall surface. It keeps visible user messages and
assistant final answers, while removing routine tool payloads, debug envelopes,
and injected workspace instructions.

Clean source is still private conversation text. It is cleaner than raw
rollout, not public by default.

## Registry and Indexes

The registry answers "which memories exist on this machine, and where are
their artifacts?" Local indexes answer "which snippets match this cue?"

AIppocampus can use lexical search, SQLite FTS, RAG-lite chunks, semantic
sidecars, concept routes, and segmented indexes. These improve navigation. They
do not replace source.

## Scoring Is Not Truth

A high score means "look here first." It does not mean "claim this as fact."
For strong answers, exact quotes, sensitive context, or stale/disputed claims,
the agent should reopen source and stay within the source boundary.

## Large Threads

Very large rollouts need segmented indexes. The segment layer lets AIppocampus
search across large histories without forcing one fragile monolithic index.
Small and medium threads should stay on the simpler path.

## Source Trail

- [Retrieval and Storage Reference](https://github.com/Sapientropic/AIppocampus/blob/main/skills/aippocampus/references/retrieval-and-storage.md)
- [Architecture Overview](https://github.com/Sapientropic/AIppocampus/blob/main/docs/architecture/architecture-overview.md)
- [Provider Entrypoint Inventory](https://github.com/Sapientropic/AIppocampus/blob/main/docs/architecture/provider-entrypoint-inventory.md)
- [Coding-Agent Memory Lane](https://github.com/Sapientropic/AIppocampus/blob/main/docs/guides/coding-agent-memory.md)
