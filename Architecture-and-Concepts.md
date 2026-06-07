# Architecture and Concepts

AIppocampus is a source-backed continuity layer for agents. It helps a later
agent find prior source and continue carefully, without claiming the model has
innate memory.

The shortest version is:

> Source is the ground. Summaries are weather.

## What It Is

AIppocampus keeps conversation source reachable across threads, projects,
devices, and ordinary long-running context. It can support project work, but it
is not only a project task memory system.

It is for continuity: old corrections, unfinished work, style preferences,
recurring questions, reading notes, and relationship context that should not
vanish just because a thread changed.

## What It Is Not

AIppocampus is not:

- a simple vector database
- a generic hosted RAG service
- proof that a foreground model remembers you
- a cloud profile service
- a replacement for opening source when claims matter

If all you need is a vector store or a managed team knowledge base, a narrower
tool may be better.

## The Six Layers

| Layer | Job | Boundary |
| --- | --- | --- |
| Conversation source | Preserve provider-owned transcripts | Audit path, not the daily recall surface |
| Clean source | Keep visible user messages and final answers | Original wording, not summary memory |
| Registry and indexes | Find threads, snippets, and source refs | Search is navigation until source backs it |
| Ambient hooks | Notice when old context may matter | Quiet, opt-in, fail-open |
| Optional semantic routes | Organize attention and propose routes | Navigation, not fact |
| Access and distribution | CLI, MCP, sync, package surfaces | Public contracts stay additive |

## Action Grammar

AIppocampus uses a trust-shaped vocabulary so agents do not overclaim.

| Grammar | Meaning |
| --- | --- |
| `direction_only` | Scent or background direction. It cannot support factual claims. |
| `direction_with_ref` | Candidate direction with a source reference. Reopen before claiming. |
| `reopenable_route` | Follow the route or handle before broad search. |
| `bounded_evidence` | Usable within declared scope. Reopen for exact or high-risk claims. |
| `source_open` | Source is open; quote or reason only within scope and privacy limits. |
| `ignore_or_blocked` | Do not use it except to explain the boundary. |

## Product Profiles

AIppocampus separates low-friction personal continuity from governed or
experimental surfaces:

| Profile | Use |
| --- | --- |
| Personal default | Source search, local recall, quiet hooks |
| Power user optional | Diagnostics and extra control |
| Enterprise governed | High-risk review, audit, policy boundaries |
| Research garden | Exploratory routes that must not pollute the core path |

## Source Trail

- [README](https://github.com/Sapientropic/AIppocampus/blob/main/README.md)
- [Architecture Overview](https://github.com/Sapientropic/AIppocampus/blob/main/docs/architecture/architecture-overview.md)
- [Product Profiles](https://github.com/Sapientropic/AIppocampus/blob/main/docs/architecture/product-profiles.md)
- [The Unfinished Map](https://github.com/Sapientropic/AIppocampus/blob/main/docs/the-unfinished-map.md)
