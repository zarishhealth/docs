# Sync conflict

Documentation page for the ZarishHealth organization.

| Field | Value |
| --- | --- |
| Status | `proposed` |
| Owner | `docs-content` |
| Last reviewed | 2026-10-19 |
| Applies to | `all` |
| Source of truth | this page |

**Type URI:** `https://zarishhealth.github.io/docs/problems/sync-conflict`

**HTTP status:** `409`

Returned as **409 Conflict** when an update would overwrite a version that another site
changed while this one was offline. The platform never resolves overlapping clinical data by
"newest timestamp wins": both versions are kept and the difference goes to the review queue.

## What a client does

Take the user to the sync review screen, show both versions side by side, and record the
decision. The response identifies the queued conflict so the client can link straight to it.
