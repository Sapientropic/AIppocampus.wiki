# Privacy, Sync, and Redaction

AIppocampus is local first because memory is intimate. The public repository can
contain code and documentation. Real memory artifacts should remain private
unless a user deliberately publishes a safe example.

## Private By Default

Treat these as private:

- raw rollouts
- clean-source exports
- registry rows
- sync bundles
- generated indexes
- vault exports
- cookies, tokens, API keys, and local machine paths

Clean source is safer than raw rollout, but it can still contain personal text.

## Sync Boundaries

Sync is useful for cross-device continuity. It should not blur ownership.

| Sync route | Boundary |
| --- | --- |
| Local folder sync | Good for trusted local transfer and inspection |
| Object storage sync | Requires careful endpoint and credential handling |
| Encrypted sync | Required when raw rollout or sensitive archives leave a trusted device |
| Raw rollout sync | Explicit, opt-in, and encrypted only |

## Redaction Profiles

Redaction profiles produce safer projections for different contexts without
rewriting the canonical source. A redacted row can help external or public
surfaces avoid leaking secrets while preserving stable join keys for authorized
source reopen.

Redaction is a safety layer. It is not a reason to publish private archives.

## External Models

External model routes are optional. When they are used, outgoing payloads should
be sanitized, credential-like material should be blocked or redacted, and model
findings should remain navigation until source backs them.

## Public Outputs

Public JSON and CLI outputs should avoid raw private paths, raw prompt text,
credential values, and unbounded private memory text. Diagnostic labels are
better than leaking the thing being diagnosed.

## Source Trail

- [Privacy and Data Boundary](Privacy-and-Data-Boundary)
- [Privacy Security Checklist](https://github.com/Sapientropic/AIppocampus/blob/main/docs/guides/privacy-security-checklist.md)
- [Clean Source Redaction Profiles](https://github.com/Sapientropic/AIppocampus/blob/main/docs/architecture/clean-source-redaction-profiles.md)
- [Encrypted Sync v1](https://github.com/Sapientropic/AIppocampus/blob/main/docs/architecture/encrypted-sync-v1.md)
- [Object Storage Providers](https://github.com/Sapientropic/AIppocampus/blob/main/docs/guides/object-storage-providers.md)
