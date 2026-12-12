# Unauthenticated

Documentation page for the ZarishHealth organization.

| Field | Value |
| --- | --- |
| Status | `proposed` |
| Owner | `docs-content` |
| Last reviewed | 2026-10-19 |
| Applies to | `all` |
| Source of truth | this page |

**Type URI:** `https://zarishhealth.github.io/docs/problems/unauthenticated`

**HTTP status:** `401`

Returned as **401 Unauthorized** when the `Authorization` header is missing, the token is
expired, the signature does not verify, or the issuer is not one this server trusts.

The response carries `WWW-Authenticate` pointing at the protected-resource metadata.

## What a client does

Refresh the token once and retry the request. If the refresh fails, send the user through
the sign-in flow again. Do not loop.
