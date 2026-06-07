# Getting Started

AIppocampus is easiest to understand if you try it as a local Codex skill first.
You do not need a cloud account or hosted service to begin.

## The Short Version

1. Use Python 3.12 or newer.
2. Probe the packaged CLI with `uvx aippocampus --help`.
3. Check local conversation providers without writing anything.
4. Register local history only after you are ready.
5. Search old source-backed snippets from a workspace.

The full install guide lives here:

- [Install Guide](https://github.com/Sapientropic/AIppocampus/blob/main/docs/guides/install-guide.md)
- [README First Checks](https://github.com/Sapientropic/AIppocampus#first-checks)
- [First Recall and Onboarding](First-Recall-and-Onboarding)

## First Useful Commands

Start with read-only checks:

```sh
uvx aippocampus --help
uvx aippocampus onboard --provider codex --status
```

To onboard existing Codex threads after explicit consent:

```sh
uvx aippocampus onboard --provider codex --all
uvx aippocampus search "a distinctive old phrase"
```

## What To Expect

The first run may feel more like preparing a library than opening a chat app.
AIppocampus scans source, builds indexes, and keeps private memory artifacts out
of the public repository.

Once the local memory is prepared, the useful moment is small and ordinary:

> "I found the earlier source. We can continue from there."

That is the product shape.

For the deeper explanation of what each command does, continue to
[First Recall and Onboarding](First-Recall-and-Onboarding). For the mental model
behind source-backed continuity, read
[Architecture and Concepts](Architecture-and-Concepts).

## Where To Ask

- Installation or usage questions: start a
  [Q&A Discussion](https://github.com/Sapientropic/AIppocampus/discussions/categories/q-a).
- Feature ideas or product questions: start an
  [Ideas Discussion](https://github.com/Sapientropic/AIppocampus/discussions/categories/ideas).
- Bugs or clearly actionable implementation work: open an
  [Issue](https://github.com/Sapientropic/AIppocampus/issues).
