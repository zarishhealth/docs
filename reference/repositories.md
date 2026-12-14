# Repository list

The 2026-12-08 organization inspection covered the 16 visible repositories listed below. This page records the inspected snapshot, not a production certification.

| Field | Value |
| --- | --- |
| Status | `adopted` |
| Owner | `docs-content` |
| Last reviewed | 2026-12-15 |
| Applies to | `all` |
| Source of truth | inspection snapshot; see [current state](../architecture/current-state.md) |

| Repository | Visibility | Role in the inspected snapshot | Maturity | Production evidence |
| --- | --- | --- | ---: | ---: |
| `.github` | Public | Organization profile and governance | 62 | 35 |
| `.github-private` | Private | Private governance and maintainer notes | 38 | 20 |
| `api` | Public | OpenAPI, Protobuf, JSON Schema, and MCP contracts | 24 | 10 |
| `app` | Private | Intended Tauri application shell | 18 | 8 |
| `brand-kit` | Private | Brand assets, tokens, icons, and manifests | 78 | 25 |
| `builder` | Private | Naming, conformance, E2E, and release-evidence tooling | 67 | 28 |
| `content` | Private | Clinical and reference content | 24 | 15 |
| `core` | Private | Intended Rust server, storage, sync, auth, and FHIR workspace | 18 | 8 |
| `deploy` | Private | Container and deployment scaffolding | 25 | 12 |
| `distro-template` | Private | Site-distribution configuration template | 35 | 8 |
| `docs` | Public | Dated documentation and architecture records | 76 | 48 |
| `fhir` | Public | FHIR R5 Implementation Guide source | 26 | 10 |
| `mcp` | Public | MCP workspace and registry descriptors | 16 | 8 |
| `rfcs` | Public | RFC process and governance | 28 | 15 |
| `zarishhealth` | Private | Separate Tauri/Axum/SQLite application | 61 | 43 |
| `zarishhealth.github.io` | Public | Organization website and brand mirror | 58 | 25 |

The scores reproduce the organization inspection report. They are evidence scores, not completion percentages, certifications, or proof of production readiness. The separate `zarishhealth` application line is excluded from this documentation change and requires an owner-approved baseline decision.

Repository existence, visibility, ownership, implementation, and deployment status must be rechecked in each repository when making a current operational decision. Do not infer runtime behavior from a repository name.
