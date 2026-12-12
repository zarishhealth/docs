# Malformed request

Documentation page for the ZarishHealth organization.

| Field | Value |
| --- | --- |
| Status | `proposed` |
| Owner | `docs-content` |
| Last reviewed | 2026-10-19 |
| Applies to | `all` |
| Source of truth | this page |

**Type URI:** `https://zarishhealth.github.io/docs/problems/malformed-request`

**HTTP status:** `400`

Returned as **400 Bad Request** when the server cannot parse what arrived: broken JSON, an
unsupported `Content-Type`, a malformed query parameter, or a required header missing or
inconsistent.

If the body parsed and the values are wrong, the answer is
[validation-failed](./validation-failed.md) instead.

## What a client does

Treat this as a bug in the client: check the request construction, the headers and the
serialisation. Retrying the same bytes will fail the same way.
