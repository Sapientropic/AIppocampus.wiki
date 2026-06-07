# MCP and Public API

AIppocampus exposes stable behavior through a small set of public surfaces:
CLI commands, MCP tools, and documented data schemas. The internal runtime can
change more freely.

## Which Surface Should I Use?

| Need | Use |
| --- | --- |
| Human or script checks | `aippocampus` CLI |
| Agent host read tools | MCP |
| Provider-neutral import | Generic JSONL import |
| CI or local automation | CLI `--json` and documented return codes |
| In-process trusted Python command dispatch | `run_command(capture_output=True)` |

Do not depend on internal helper imports as if they were a stable SDK.

## The Ten-Minute Public Path

Start with:

```sh
uvx aippocampus --help
uvx aippocampus onboard --provider codex --status --format json
```

After explicit consent:

```sh
uvx aippocampus onboard --provider codex --all --format json
uvx aippocampus search "a distinctive old phrase"
```

For MCP discovery:

```sh
aippocampus mcp list-tools
```

## MCP Tool Shape

The MCP surface is designed to be read-first. Important tools include memory
search, latest reply recovery, turn context, thread listing, progressive recall,
sync status, and memory health.

Tool output should avoid raw private paths and raw prompt text unless the
caller explicitly asks for a local debugging mode that is safe for the machine.

## Stability Model

The public contract is additive:

- existing command names should not silently change
- existing required fields should keep their meaning
- JSON consumers should tolerate unknown extra fields
- human-readable text is less stable than JSON
- private memory artifacts are not public API

## No Broad SDK Yet

AIppocampus does not currently promise a broad stable Python or TypeScript
domain SDK. Add one only when CLI, MCP, public schemas, import manifests, and
trusted command dispatch cannot satisfy a real downstream use case.

## Source Trail

- [Public API](https://github.com/Sapientropic/AIppocampus/blob/main/docs/guides/public-api.md)
- [Public Core Boundary](https://github.com/Sapientropic/AIppocampus/blob/main/docs/guides/public-core-boundary.md)
- [MCP Tool Catalog](https://github.com/Sapientropic/AIppocampus/blob/main/skills/aippocampus/scripts/aippocampus_runtime/mcp/tool_catalog.py)
- [Claude Code MCP Guide](https://github.com/Sapientropic/AIppocampus/blob/main/docs/guides/claude-code-mcp.md)
