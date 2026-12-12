# Repository guidance for agents

This repository contains human documentation for ZarishHealth. Use plain language and explain acronyms when they first appear.

## Authority and scope

- Work only in this repository unless the user explicitly authorizes another scope.
- Treat `architecture/blueprint.md` as a proposal unless a page records verified implementation evidence.
- Distinguish `draft`, `review`, `stable`, `deprecated`, and verified implementation status.
- Never edit or add real patient data, staff data, credentials, secrets, or deployment-specific hostnames.
- Use `{API_ORIGIN}` for an undecided runtime API host.
- Do not push, publish, or change GitHub settings unless explicitly authorized.

## Layout

- `architecture/`: blueprint, catalogue, system context, and future architecture notes.
- `adr/`: numbered, immutable decision records.
- `guides/`: task-oriented instructions for people.
- `problems/`: permanent RFC 9457 problem-type pages.
- `reference/`: lookup pages and summaries of external sources.
- `templates/`: unpublished starting points.
- `assets/`: images and diagram exports used only by these pages.

## Writing

Every published page has one title, a one-sentence summary, a metadata table, clear headings, and synthetic examples. Use relative links inside this repository and absolute HTTPS links for external sources. Keep translations beside their English source using BCP 47 suffixes.

## Checks

Use the checks documented in `README.md`. The repository must not require Node.js, npm, Java, or a Docusaurus build. Keep workflow actions pinned to full commit SHAs unless the organization reusable workflow is explicitly versioned by tag.
