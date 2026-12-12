# Contracts and interfaces

Links to machine-readable contracts owned by other ZarishHealth repositories.

| Field | Value |
| --- | --- |
| Status | `draft` |
| Owner | `docs-content` |
| Last reviewed | 2026-12-12 |
| Applies to | `all` |
| Source of truth | the linked contract repositories |

## Contract locations

| Contract | Canonical repository | Expected location | Status |
| --- | --- | --- | --- |
| OpenAPI | [`api`](https://github.com/zarishhealth/api) | OpenAPI 3.1 document | proposed |
| Protobuf | [`api`](https://github.com/zarishhealth/api) | Sync envelope definitions | proposed |
| JSON Schema | [`api`](https://github.com/zarishhealth/api) | Request, response, and problem schemas | proposed |
| FHIR profiles and value sets | [`fhir`](https://github.com/zarishhealth/fhir) | FHIR Implementation Guide | proposed |
| MCP tool schemas | [`mcp`](https://github.com/zarishhealth/mcp) | Read-only server tool definitions | proposed |
| Rust API documentation | [`core`](https://github.com/zarishhealth/core) | Published rustdoc | proposed |

These links describe the organization proposal. They are not evidence that the repositories, files, servers, or contracts have been implemented. A contract change should update its owning repository first, then update this page if its location changes.

## Error surfaces

The native API uses RFC 9457 Problem Details with `application/problem+json`. The FHIR surface uses `OperationOutcome`. The permanent native API problem pages are listed in [`problems/`](../problems/index.md).

## Related

- [Organization blueprint](../architecture/blueprint.md)
- [Repository list](repositories.md)
- [Standards baseline](standards.md)
