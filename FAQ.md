# FAQ

## Is AIppocampus a vector database?

No. It may use indexes and optional semantic layers, but the core idea is
source-backed continuity. Summaries and embeddings help navigation. They do not
replace the original source.

## What is source-backed continuity?

It means the agent should recover or reopen prior source before making strong
claims about old context. A summary can help the agent navigate, but the source
is what supports the answer.

## Does it make the model actually remember me?

No. The foreground model does not gain innate memory. AIppocampus helps the
agent recover relevant prior source so it can honestly catch up.

## Are Dream or semantic findings facts?

No. Background findings, Dream probes, semantic labels, and recall scents are
navigation. They may tell the agent where to look next, but they do not become
evidence until source is reopened.

## Is this only for coding projects?

No. Coding continuity is useful, but AIppocampus is also meant for casual
conversation, reading notes, recurring questions, personal reflection, and idea
threads that cross projects.

## What should stay private?

Your real memory artifacts: raw rollouts, clean-source exports, registry rows,
sync bundles, generated indexes, vault exports, and local thread anchors.

See [Privacy and Data Boundary](Privacy-and-Data-Boundary).

## Which integration surface should I use?

Start with the CLI or MCP tools. AIppocampus does not currently promise a broad
stable Python or TypeScript domain SDK. See [MCP and Public API](MCP-and-Public-API).

## When should I open an Issue?

Open an issue when the work is actionable: a bug, a missing doc, a release
blocker, or a focused feature slice with acceptance criteria.

Use Discussions for questions, ideas, and feedback that is still taking shape.

## Where is the roadmap?

The detailed roadmap is in the repository:

- [Roadmap](https://github.com/Sapientropic/AIppocampus/blob/main/docs/roadmap.md)
- [Roadmap Project](https://github.com/users/Sapientropic/projects/1)

The roadmap doc explains direction. The GitHub Project tracks executable work.

## Where should new users begin?

Start with:

- [Home](Home)
- [Getting Started](Getting-Started)
- [First Recall and Onboarding](First-Recall-and-Onboarding)
- [Reading Paths](Reading-Paths)
