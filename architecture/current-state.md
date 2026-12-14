# Organization current state

The 2026-12-08 organization inspection covered 16 visible repositories. This page separates repository existence from implementation maturity, deployment evidence, and production readiness.

| Field | Value |
| --- | --- |
| Status | `adopted` |
| Owner | `docs-content` |
| Last reviewed | 2026-12-15 |
| Applies to | `all` |
| Source of truth | maintainer-provided inspection snapshot |

## What the inspection establishes

The organization has documentation, governance, contract repositories, conformance tooling, and a separate application implementation. The intended `api` → `core` → `app` → `deploy` → `builder` path is not verified end to end.

The inspection found no verified production release. It recorded open gaps in canonical API operations, core server behavior, application integration, MCP tools, FHIR profiles, content data, artifact publication, deployment, backup and restore, monitoring, rollback, and operational runbooks.

The scores in [Repository list](../reference/repositories.md) are evidence scores from the inspection report. They are not completion percentages, certifications, or production-readiness claims.

## Decisions that remain open

This snapshot does not select the authoritative product line, identity provider, first deployment environment, database authority, backup target, MCP scope, or Pages publication approval. Those decisions require an approved decision record or RFC and implementation evidence.

The separate `zarishhealth` application line is outside the scope of this documentation change. It requires an owner-approved baseline decision before it can be treated as the organization platform.

## Safety boundary

Use synthetic data in public documentation, examples, tests, and deployment prototypes. Do not publish credentials, patient data, realistic patient examples, private security material, or unsupported compliance claims.

## Source record

- `ZarishHealth organization inspection report.md` — maintainer-provided inspection record, inspection date 2026-12-08.
- `ZarishHealth production-readiness todo.md` — maintainer-provided roadmap.
- [Repository catalogue](catalogue.md) — repository boundaries and proposal status.
- [Publication review](../guides/publication-review.md) — evidence required for documentation publication.
