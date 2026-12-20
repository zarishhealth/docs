# 0003. Use mdBook for the documentation site

Use mdBook 0.5.4 to build the plain-Markdown documentation site because it is a Rust tool and does not require Node.js or Java.

| Field | Value |
| --- | --- |
| Status | accepted |
| Date | 2026-12-12 |
| Deciders | `docs-content` |
| Related | D-06, R-04, W-02 |

## Context

The repository must publish static documentation without Node.js, npm, Java, or Docusaurus. The pages workflow previously depended on an organization reusable workflow whose `v1` reference was unavailable when the Phase 0/1 migration was pushed. The repository needs a reproducible build that can run directly in GitHub Actions.

## Options considered

1. mdBook: Rust-native, supports Markdown navigation, produces static HTML, and fits the repository's no-Node and no-Java constraint.
2. A Node-based generator: familiar, but explicitly excluded by the organization blueprint.
3. A custom generator: adds maintenance and security burden before the documentation structure is stable.

## Decision

Use mdBook `0.5.4`, installed with `cargo install --locked mdbook --version 0.5.4`. `book.toml` and `SUMMARY.md` define the published navigation. Templates and future-phase pages are not included in the summary and are not published.

The Pages workflow builds the book with the pinned mdBook version and deploys the generated `build/` directory using GitHub's official Pages actions. It also creates directory-index aliases for problem pages so their published paths remain usable with a trailing slash.

## Consequences

The documentation can be built on a runner without Node.js or Java. The navigation is explicit, so adding a published page requires updating `SUMMARY.md`. Problem-page URLs remain stable, but the no-trailing-slash behavior must be confirmed on the first successful deployment and recorded in this ADR.

## Follow-up

After the first successful deployment, verify the ten problem URLs with and without a trailing slash. Reopen this ADR if a different generator is required for Mermaid rendering or permalink behavior.
