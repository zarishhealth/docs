# 0002. Host for the runtime API origin

Keep the runtime API hostname as configuration until a reviewed hosting decision is adopted.

| Field | Value |
| --- | --- |
| Status | proposed |
| Date | 2026-12-12 |
| Deciders | maintainers |
| Related | D-01, D-09, D-10 |

## Context

The native API, FHIR endpoint, OAuth metadata, and MCP server need an origin at runtime. The organization currently has no confirmed custom domain for these services. GitHub Pages remains the permanent identifier host for documentation and problem-type pages unless a later decision changes it.

The local-first design also requires the same path layout on a laptop, a site LAN, and any optional central service. A hostname is therefore configuration, not application code.

## Options considered

1. **Self-hosted origin.** A maintainer operates the service and TLS termination. This requires a reviewed data-protection and operational plan.
2. **Paid hosted origin.** A provider supplies the runtime environment after contractual coverage, residency, audit, backup, and incident-response requirements are reviewed.
3. **Deferred host decision.** Keep `{API_ORIGIN}` in documentation and code contracts until the deployment and data-protection decisions are complete.

## Decision

No custom API hostname is adopted by this ADR. Until D-01 is accepted, documentation uses `{API_ORIGIN}` and local examples use `http://localhost:8080` or a site-local placeholder. No real patient data is used while the host and data-protection decisions remain open.

## Consequences

- Runtime paths remain `/api/v1`, `/fhir`, and `/mcp` regardless of the eventual host.
- OAuth metadata must be served by the origin it describes; it cannot be substituted with a GitHub Pages URL.
- A later host decision must update this ADR with the selected origin, ownership evidence, TLS model, data path, and rollback plan.
- Existing documentation must not introduce custom domains, mailbox addresses, or deployment-specific hostnames as if they were approved.

## Follow-up

Reopen this ADR when maintainers can provide the evidence required by D-01, D-09, and D-10.
