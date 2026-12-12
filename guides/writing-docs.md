# Write and review documentation

Use this guide to add or update a page in the ZarishHealth documentation repository.

| Field | Value |
| --- | --- |
| Status | `stable` |
| Owner | `docs-content` |
| Last reviewed | 2026-12-12 |
| Applies to | `all` |
| Source of truth | this page and `README.md` |

## Before you start

Choose the audience and the one task or idea the page serves. Check the [repository README](../README.md), the matching [template](../templates/), and the canonical source if the page summarizes another repository. Use synthetic examples only. Do not add real hostnames, personal data, credentials, or secrets.

The documentation generator is intentionally undecided under D-06. Until that decision is adopted, write plain Markdown that is readable on GitHub and does not depend on Node.js or Java.

## Steps

1. Choose the canonical directory: `architecture/`, `adr/`, `guides/`, `problems/`, or `reference/`.
2. Create a lowercase kebab-case filename. Use a four-digit prefix for an ADR and a stable slug for a problem page.
3. Start with one `#` title, a one-sentence summary, and the required metadata table.
4. Write short sections with sentence-case headings. Use numbered steps for task guides.
5. Link to the canonical source rather than copying a long explanation.
6. Add a final Related section when it helps the reader find the next page.
7. Run the checks in the README before opening a pull request.

## Review checklist

- The page has one clear audience and purpose.
- Status and last-reviewed date are honest.
- Relative links point to files that exist.
- Examples contain no personal data or secrets.
- Headings are ordered and descriptive.
- The page remains understandable without images or colour.
- Any standards or changing facts link to an authoritative source.

## Related

- [ADR template](../templates/adr.md)
- [Guide template](../templates/guide.md)
- [Problem-page template](../templates/problem-page.md)
- [Contributing content](contributing-content.md)
