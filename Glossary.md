# Glossary

Short definitions for terms that appear across AIppocampus docs.

## Source

The original reachable material that supports a claim. For conversation memory,
this is usually provider-owned transcript data or clean source derived from it.

## Clean Source

The daily recall surface: visible user messages and assistant final answers,
with routine tool payloads and injected noise removed. It is original wording,
not a summary.

## Raw Rollout

The full provider transcript or runtime log. It is valuable for audit and
repair, but too private and noisy for normal recall.

## Source-Backed Snippet

A search result that points to actual source text. It can support claims only
within its displayed scope.

## Recall Scent

A light hint that old context may matter. A scent helps route attention. It is
not evidence.

## Source Reopen

The act of opening the original or clean source behind a route, handle, or
search result before making a stronger claim.

## Registry

The machine-level index of known threads and memory artifacts. It helps
AIppocampus discover where source-backed memory lives.

## MCP

Model Context Protocol. AIppocampus uses MCP to expose read-first tools such as
memory search, progressive recall, latest reply recovery, and health checks.

## Prompt Hook

A hook that runs around prompt submission and may provide a small recall scent,
route, or bounded evidence.

## Lifecycle Hook

A hook that runs on session lifecycle events to refresh clean source, indexes,
registry rows, or bounded maintenance state.

## Progressive Recall

A two-stage recall pattern: first get a route or handle, then deepen that route
into source-backed context when needed.

## Activation Surface

A non-source navigation surface such as ambient cache, working memory, semantic
triggers, or active recall locks. It can guide attention but must not outrank
source.

## Dream Finding

A background hypothesis or route suggestion. It is useful only as navigation
until source supports it.

## Redaction Profile

A named projection that hides sensitive material for a specific context while
preserving enough stable structure for authorized source reopen.

## Public API

The supported external surface: CLI commands, MCP tools, public schemas, and
documented stability rules. Internal helper modules are not the same thing as a
stable SDK.
