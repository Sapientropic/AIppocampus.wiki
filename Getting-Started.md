# Getting Started

AIppocampus is easiest to understand if you try it as a local Codex skill first.
You do not need a cloud account or hosted service to begin.

## The Short Version

1. Use Python 3.10 or newer.
2. Copy `skills/aippocampus` into your Codex skills folder.
3. Restart Codex or reload skills.
4. Run the health check from the repository.
5. Search old clean source from a workspace.

The full install guide lives here:

- [Install Guide](https://github.com/Sapientropic/AIppocampus/blob/main/docs/install-guide.md)
- [README First Checks](https://github.com/Sapientropic/AIppocampus#first-checks)

## First Useful Commands

From this repository, after installation:

```sh
python "${CODEX_HOME}/skills/aippocampus/scripts/aippocampus_health.py" --cwd "$PWD"
python "${CODEX_HOME}/skills/aippocampus/scripts/search_clean_source.py" "your query" --cwd "$PWD"
```

To onboard existing Codex threads:

```sh
python "${CODEX_HOME}/skills/aippocampus/scripts/onboard_codex.py" --all --format json
```

## What To Expect

The first run may feel more like preparing a library than opening a chat app.
AIppocampus scans source, builds indexes, and keeps private memory artifacts out
of the public repository.

Once the local memory is prepared, the useful moment is small and ordinary:

> "I found the earlier source. We can continue from there."

That is the product shape.

## Where To Ask

- Installation or usage questions: start a
  [Q&A Discussion](https://github.com/Sapientropic/AIppocampus/discussions/categories/q-a).
- Feature ideas or product questions: start an
  [Ideas Discussion](https://github.com/Sapientropic/AIppocampus/discussions/categories/ideas).
- Bugs or clearly actionable implementation work: open an
  [Issue](https://github.com/Sapientropic/AIppocampus/issues).
