# First Recall and Onboarding

This page walks through the first useful AIppocampus loop: verify the CLI,
check local conversation providers, register local history only after consent,
then search for an old source-backed snippet.

The goal is not to configure everything. The goal is to prove that an agent can
find old source without pretending it remembers.

## The Shape

```text
read-only probe
  -> provider status
  -> explicit onboarding
  -> source-backed search
  -> optional hooks
```

## 1. Probe Without Writing

Start with the public CLI. This should not register history or write memory
artifacts:

```sh
uvx aippocampus --help
uvx aippocampus onboard --provider codex --status
```

The status command is for orientation. It tells you whether local conversation
sources are visible enough to onboard later.

## 2. Register Only After Consent

Onboarding scans local conversation source, builds clean source, and prepares
indexes. Do it only when this machine is allowed to create local memory
artifacts:

```sh
uvx aippocampus onboard --provider codex --all
```

For a cautious preview, use the dry-run option described in the
[Install Guide](https://github.com/Sapientropic/AIppocampus/blob/main/docs/guides/install-guide.md).

## 3. Search For One Old Phrase

Use a phrase you know appeared in an older conversation:

```sh
uvx aippocampus search "a distinctive old phrase"
```

Exact phrase hits are the first magic moment: not a summary, not a vague
profile, but a source-backed snippet that can be reopened or cited within its
scope.

## 4. Understand Result Types

| Result type | How to treat it |
| --- | --- |
| Exact source-backed snippet | Usable evidence within its displayed scope |
| Project cue | Navigation until a source snippet appears |
| Time cue | Navigation until a source snippet appears |
| Recall scent | Attention hint only, not evidence |
| Background or Dream finding | Hypothesis or route suggestion only |

## 5. Add Hooks Later

Manual search proves the substrate. Hooks make continuity easier in future
sessions:

```sh
aippocampus update status
aippocampus update apply --surface hooks
```

Prompt hooks notice recall scents near the start of a prompt. Lifecycle hooks
refresh clean source and indexes after session events. They should be opt-in,
visible, and reversible:

```sh
aippocampus hooks prompt uninstall
aippocampus hooks lifecycle uninstall
```

## Stop Conditions

Pause before onboarding if the workspace contains material you do not want in
local memory artifacts. Do not publish raw rollouts, clean-source exports,
registry data, sync bundles, generated indexes, cookies, tokens, or local
machine paths.

## Source Trail

- [README Quick Start](https://github.com/Sapientropic/AIppocampus/blob/main/README.md#quick-start)
- [Install Guide](https://github.com/Sapientropic/AIppocampus/blob/main/docs/guides/install-guide.md)
- [Coding-Agent Memory Lane](https://github.com/Sapientropic/AIppocampus/blob/main/docs/guides/coding-agent-memory.md)
