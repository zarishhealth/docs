# Internal error

Documentation page for the ZarishHealth organization.

| Field | Value |
| --- | --- |
| Status | `proposed` |
| Owner | `docs-content` |
| Last reviewed | 2026-10-19 |
| Applies to | `all` |
| Source of truth | this page |

**Type URI:** `https://zarishhealth.github.io/docs/problems/internal-error`

**HTTP status:** `500`

Returned as **500 Internal Server Error** when the fault is the server's, not the caller's.
The response carries only what a caller can act on, plus the `instance` correlation
identifier. It never contains a stack trace, a SQL fragment, a file path or any part of the
record being handled.

## What a client does

Retry once for an idempotent request. If it fails again, stop and report the problem with
the `instance` value, which links the response to the server's log and audit trail.
