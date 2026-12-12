# Rate limited

Documentation page for the ZarishHealth organization.

| Field | Value |
| --- | --- |
| Status | `proposed` |
| Owner | `docs-content` |
| Last reviewed | 2026-10-19 |
| Applies to | `all` |
| Source of truth | this page |

**Type URI:** `https://zarishhealth.github.io/docs/problems/rate-limited`

**HTTP status:** `429`

Returned as **429 Too Many Requests** with a `Retry-After` header giving the number of
seconds to wait.

## What a client does

Wait for `Retry-After`, then retry once. A client that syncs a large backlog should back off
exponentially and spread the work, rather than hammering the endpoint.
