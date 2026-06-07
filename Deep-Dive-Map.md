# Deep Dive Map

This page is the public wiki map for AIppocampus. It is based on the larger
zread-generated knowledge set, but it keeps the GitHub Wiki simple: friendly
route pages here, canonical contracts in the repository docs.

Use this page when you know the topic you want, but do not yet know which page
or source document owns it.

## First Thirty Minutes

1. [Getting Started](Getting-Started)
2. [First Recall and Onboarding](First-Recall-and-Onboarding)
3. [Privacy and Data Boundary](Privacy-and-Data-Boundary)
4. [Glossary](Glossary)

That is enough for a safe first pass: read-only probe, explicit consent before
onboarding, first source-backed search, and a clear privacy boundary.

## Core Areas

| Area | Start here | Canonical source trail |
| --- | --- | --- |
| Product idea and boundaries | [Architecture and Concepts](Architecture-and-Concepts) | [README](https://github.com/Sapientropic/AIppocampus/blob/main/README.md), [Roadmap](https://github.com/Sapientropic/AIppocampus/blob/main/docs/roadmap.md) |
| Install and first recall | [First Recall and Onboarding](First-Recall-and-Onboarding) | [Install Guide](https://github.com/Sapientropic/AIppocampus/blob/main/docs/guides/install-guide.md) |
| Clean source and retrieval | [Source and Retrieval Pipeline](Source-and-Retrieval-Pipeline) | [Retrieval and Storage](https://github.com/Sapientropic/AIppocampus/blob/main/skills/aippocampus/references/retrieval-and-storage.md) |
| Hooks and progressive recall | [Hooks and Agent Recall](Hooks-and-Agent-Recall) | [Ambient Hooks](https://github.com/Sapientropic/AIppocampus/blob/main/skills/aippocampus/references/ambient-hooks.md) |
| CLI, MCP, and integration | [MCP and Public API](MCP-and-Public-API) | [Public API](https://github.com/Sapientropic/AIppocampus/blob/main/docs/guides/public-api.md) |
| Privacy, sync, redaction | [Privacy, Sync, and Redaction](Privacy-Sync-and-Redaction) | [Privacy Checklist](https://github.com/Sapientropic/AIppocampus/blob/main/docs/guides/privacy-security-checklist.md) |
| Testing and operations | [Quality and Maintenance](Quality-and-Maintenance) | [Public Readiness](https://github.com/Sapientropic/AIppocampus/blob/main/docs/evidence/readiness/public-readiness-verification.md) |
| Research routes | [Background and Research Routes](Background-and-Research-Routes) | [Research Notes](https://github.com/Sapientropic/AIppocampus/blob/main/docs/research/README.md) |

## Zread Topic Coverage

The zread set had 28 pages. This wiki covers them as grouped routes rather than
as 28 long copied pages.

| Zread topics | Wiki route |
| --- | --- |
| Project overview, quick start, 3-5 minute demo, conversation providers | [Getting Started](Getting-Started), [First Recall and Onboarding](First-Recall-and-Onboarding), [Architecture and Concepts](Architecture-and-Concepts) |
| Six-layer architecture, cognitive runtime, metaphor discipline, product profiles | [Architecture and Concepts](Architecture-and-Concepts), [Background and Research Routes](Background-and-Research-Routes) |
| Clean source, registry, FTS5/search scoring, segmented indexes | [Source and Retrieval Pipeline](Source-and-Retrieval-Pipeline) |
| Prompt hooks, lifecycle hooks, progressive recall, activation surface, question tracking | [Hooks and Agent Recall](Hooks-and-Agent-Recall) |
| Subconscious jobs, Dream worker, working memory, cognitive map | [Background and Research Routes](Background-and-Research-Routes) |
| Folder sync, object storage sync, encrypted sync, redaction profiles | [Privacy, Sync, and Redaction](Privacy-Sync-and-Redaction) |
| CLI facade, MCP server, public API and integration boundary | [MCP and Public API](MCP-and-Public-API) |
| Test tiers, benchmark suite, health and maintenance | [Quality and Maintenance](Quality-and-Maintenance) |

## Wiki Rule

The wiki is a friendly front door. If a detail affects compatibility, privacy,
security, release readiness, or runtime behavior, the repository docs and code
remain the source of truth.
