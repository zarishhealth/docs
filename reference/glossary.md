# Glossary

Plain-language terms used across ZarishHealth documentation.

| Field | Value |
| --- | --- |
| Status | `draft` |
| Owner | `docs-content` |
| Last reviewed | 2026-12-15 |
| Applies to | `all` |
| Source of truth | this page |

## Core platform terms

### API

An **application programming interface (API)** is a defined way for software systems to exchange requests and responses. The blueprint separates clinical FHIR resources from the proposed native `/api/v1` interface.

### API contract

An **API contract** describes what an interface accepts and returns, including paths, fields, error responses, and compatibility rules. The blueprint proposes publishing machine-readable contracts in a separate `api` repository if that repository is created.

### Architecture

An **architecture** is the high-level arrangement of a system: its parts, their responsibilities, and how they communicate. The ZarishHealth organization blueprint is a proposal for how future repositories and services could fit together.

### Local-first

**Local-first** means that a site can continue its essential work using local resources even when its internet connection is unavailable. The blueprint proposes local storage and optional central synchronization; this design has not been verified as implemented.

### Monorepo

A **monorepo** stores multiple related software components in one repository. The blueprint proposes a Rust workspace in a future `core` repository so related crates can share tooling.

### Repository

A **repository** is a version-controlled project on GitHub. The 2026-12-08 organization inspection snapshot lists 16 visible repositories; repository existence remains separate from implementation maturity and production evidence. See the [current state](../architecture/current-state.md).

## Data integration

### Authentication

**Authentication** checks who or what is making a request. A system should not treat a name in a request as proof of identity.

### Authorization

**Authorization** determines what an authenticated user or service may do. The blueprint proposes role- and scope-based access, but a deployment must implement and test its own access rules.

### Audit event

An **audit event** records an action relevant to accountability, such as a change or access. Logs can themselves contain sensitive information; define access and retention with qualified reviewers before deployment.

### Offline synchronization

**Offline synchronization** transfers changes between devices or services after connectivity returns. The blueprint proposes an append-only change history and review for conflicting clinical edits. It does not describe a deployed sync service.

### Personally identifiable information

**Personally identifiable information (PII)** is information that identifies, or can be linked to, a person. Health information and combinations of indirect details can also be identifying. Do not use real personal data in public examples.

## Development and deployment

### Build

A **build** turns source files into an output that can be run or published. This repository keeps the documentation in plain Markdown; the selected future generator must publish only approved static files.

### Continuous integration

**Continuous integration (CI)** automatically checks proposed changes. This repository's CI checks links, licences, secrets, and problem-page coverage; passing checks do not validate a clinical, legal, or security claim.

### Deployment

A **deployment** makes a built application or site available in a target environment. Publication requires an explicit visibility and content review.

### GitHub Pages

**GitHub Pages** is a static website hosting service. This repository contains a Pages workflow for the project-site pattern `https://zarishhealth.github.io/docs/`. A workflow file does not replace review of repository settings, workflow history, published content, or publication approval; see the [publication review](../guides/publication-review.md).

### MCP

The **Model Context Protocol (MCP)** is a protocol for connecting AI applications to tools and data sources. The blueprint describes possible MCP servers as future work; this repository does not provide an MCP server.

## Governance and operations

### Architecture decision record

An **architecture decision record (ADR)** captures an important technical choice, why it was needed, alternatives considered, and its consequences. The blueprint proposes numbered ADR files; use the [ADR template](../templates/adr.md).

### Adopted decision

An **adopted decision** is one maintainers have explicitly approved. Approval does not prove the decision has been implemented; implementation status requires separate evidence.

### Blueprint

A **blueprint** describes an intended structure or design. The organization blueprint is a proposal and includes open questions. Do not use it as a deployment manual or assume every listed repository exists.

### Source of truth

A **source of truth** is the designated place to maintain a piece of information. When a value has one canonical source, other pages should link to it instead of copying it and allowing versions to drift.

### Status labels

- **Draft:** unfinished content for discussion.
- **Proposed:** a design or rule that awaits approval.
- **Adopted:** maintainers have approved the rule.
- **Implemented:** someone has verified the described behavior in the relevant repository or deployment.
- **Deprecated:** retained for history, but no longer recommended.

## Healthcare standards

### FHIR

**Fast Healthcare Interoperability Resources (FHIR)** is a standard from Health Level Seven International (HL7) for representing and exchanging health information. The blueprint proposes FHIR for clinical data interfaces. The existence of the proposal does not mean a FHIR server or implementation guide is available.

### FHIR release

A **FHIR release** is a published version of the FHIR specification. R5 (`5.0.0`) is the proposal baseline checked in the blueprint. Implementers must name and test the exact release they support.

## Related

- [Organization blueprint](../architecture/blueprint.md)
- [Contracts and interfaces](contracts.md)
- [Standards baseline](standards.md)
- [Repository list](repositories.md)
