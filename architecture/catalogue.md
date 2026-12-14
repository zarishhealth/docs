# ZarishHealth repository map

Documentation page for the ZarishHealth organization.

| Field | Value |
| --- | --- |
| Status | `adopted` |
| Owner | `docs-content` |
| Last reviewed | 2026-12-15 |
| Applies to | `all` |
| Source of truth | this page for the map; [current state](current-state.md) for maturity evidence |

The 2026-12-08 organization inspection covered 16 visible repositories. This map records their boundaries. It does not infer implementation, deployment, or production readiness from a repository name.

```mermaid
flowchart TB
    org[zarishhealth GitHub organization]
    org --> docs[docs<br/>documentation and architecture records]
    org --> contracts[api + fhir + mcp + rfcs<br/>public contracts, guides, and proposals]
    org --> implementation[core + app + content + deploy + distro-template<br/>private implementation and operations]
    org --> governance[.github + .github-private + builder<br/>governance and evidence tooling]
    org --> website[zarishhealth.github.io + brand-kit<br/>website and brand assets]
    org --> parallel[zarishhealth<br/>separate application line; excluded from this docs change]
```

**Text description:** The inspection snapshot covered 16 repositories. The `docs` repository holds organization guidance and architecture records. The [current state](current-state.md) records each inspected repository's maturity and evidence coverage.

## Current inventory

| Repository group | Repositories | Boundary to verify |
| --- | --- | --- |
| Public contracts and proposals | `api`, `fhir`, `mcp`, `rfcs` | Contract completeness, guide generation, registry material, and publication evidence |
| Private implementation and operations | `app`, `content`, `core`, `deploy`, `distro-template` | Runtime behavior, synthetic-data controls, deployment, and recovery evidence |
| Governance and evidence tooling | `.github`, `.github-private`, `builder` | Policy, workflow, conformance, and release-evidence behavior |
| Documentation, brand, and website | `docs`, `brand-kit`, `zarishhealth.github.io` | Content, asset licensing, site settings, and publication history |
| Separate application line | `zarishhealth` | Excluded from this documentation change; requires an owner-approved baseline decision |

## Proposed architecture versus inspected state

The organization blueprint remains a target-architecture proposal. The inspection confirms that the named repositories exist in the snapshot, but their intended capabilities are not thereby implemented. The [current-state page](current-state.md) keeps repository existence separate from implementation maturity and production evidence.

Create or split repositories only after purpose, owner, visibility, data classification, and maintenance cost are reviewed.

## Source of organization-wide rules

See the [organization blueprint](blueprint.md) for proposed repository, directory, file, URL, API, identifier, licensing, and security conventions. If a repository's actual configuration differs, record the difference and ask its maintainers to resolve it rather than assuming the blueprint is already implemented.
