# Privacy and Data Boundary

AIppocampus is local first because memory is intimate.

The project can contain public code and public documentation. Your memory data
is different. Conversation source, clean-source exports, registry rows, sync
bundles, generated indexes, and thread anchors should be treated as private
unless you deliberately publish a safe example.

## The Simple Rule

If it came from your actual conversations, do not put it in the public repo by
accident.

That includes:

- raw Codex rollouts
- clean-source memory exports
- generated `.aippocampus` indexes
- registry data
- private vault exports
- API keys, cookies, tokens, and local machine paths

## What The Public Repo Contains

The public repository contains:

- the installable skill package
- local scripts and tools
- docs and research notes
- public API and packaging surfaces
- tests, benchmarks, and public-safe examples

The public core boundary is documented here:

- [Public Core Boundary](https://github.com/Sapientropic/AIppocampus/blob/main/docs/guides/public-core-boundary.md)
- [Public API](https://github.com/Sapientropic/AIppocampus/blob/main/docs/guides/public-api.md)

## Sync

Sync is useful, but it should not blur ownership.

Local-folder and object-storage sync are designed around clean source and
portable manifests. Raw rollout sync should stay explicit, opt-in, and encrypted
when it leaves a trusted device.

Start here:

- [Privacy, Sync, and Redaction](Privacy-Sync-and-Redaction)
- [Encrypted Sync v1](https://github.com/Sapientropic/AIppocampus/blob/main/docs/architecture/encrypted-sync-v1.md)
- [Object Storage Providers](https://github.com/Sapientropic/AIppocampus/blob/main/docs/guides/object-storage-providers.md)
- [Privacy Security Checklist](https://github.com/Sapientropic/AIppocampus/blob/main/docs/guides/privacy-security-checklist.md)

## External Models

External model routes are optional. When they are used, they should pass through
redaction and stay clearly documented.

AIppocampus should help with continuity. It should not quietly leak the private
archive that makes continuity possible.
