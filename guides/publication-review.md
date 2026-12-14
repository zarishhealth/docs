# Review documentation publication

The repository contains a GitHub Pages workflow, but a workflow file alone does not prove that Pages is enabled or that a deployment succeeded. Publication requires a separate review of repository settings, workflow evidence, and published content.

| Field | Value |
| --- | --- |
| Status | `adopted` |
| Owner | `docs-content` |
| Last reviewed | 2026-12-15 |
| Applies to | `all` |
| Source of truth | this page for publication review |

## Current repository evidence

`.github/workflows/pages.yml` runs on pushes to `main`, pull requests, and manual dispatch. It delegates the build and deployment to `zarishhealth/.github/.github/workflows/reusable-docs-pages.yml@v1`. Pull requests are configured for build-only behavior in the repository guidance.

The 2026-12-08 organization inspection recorded HTTP 200 responses for the documentation URL and the organization homepage. That is reachability evidence for the inspection date. It does not replace a review of Pages settings, workflow history, deployment permissions, or published content.

## Required review

1. Confirm repository visibility and the Pages source in GitHub repository settings.
2. Review the latest Pages workflow run and record whether the build and deployment jobs succeeded.
3. Review published Markdown, static assets, generated metadata, links, licenses, and diagrams for unintended private or sensitive material.
4. Confirm that factual implementation claims have current evidence. Keep proposals, adopted policies, and verified implementation distinct.
5. Record the publication decision, reviewer, date, repository revision, and resulting site URL in an approved decision record or release record.

Do not infer publication approval from the presence of `pages.yml`, a passing link check, or a reachable URL. Do not publish private architecture, security material, credentials, patient data, or realistic patient examples.

## Related guidance

- [Organization current state](../architecture/current-state.md)
- [Repository list](../reference/repositories.md)
- [GitHub Pages publishing sources](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [Contributing content](contributing-content.md)
