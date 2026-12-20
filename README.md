# docs

Human documentation of the ZarishHealth organization: the handbook, architecture
notes, architecture decision records (ADRs), the resolvable problem-type pages,
the field and operations guides, and the reference pages.

`docs` holds **prose for people**. Machine-readable contracts live in `api`, the
FHIR Implementation Guide in `fhir`, clinical content in `content`, and code in
`core`, `app` and `mcp`. This repository explains them and records why they are
the way they are.

| Item | Value |
| --- | --- |
| Repository | `https://github.com/zarishhealth/docs` |
| Pages URL | `https://zarishhealth.github.io/docs/` |
| Problem-type URI base | `https://zarishhealth.github.io/docs/problems/<slug>` (permanent) |
| Raw file URL pattern | `https://raw.githubusercontent.com/zarishhealth/docs/main/<path>` |
| Kind | Documentation (Phase 1 repository) |
| Content language | English first; Bengali (`bn`) beside the English file; Burmese (`my`) later |
| Licence | CC-BY-4.0 (text), Apache-2.0 (code samples and workflows); see `LICENSES/` and `REUSE.toml` |
| Data | synthetic only; never patient data, never secrets |
| Owner team | `docs-content` (GitHub team); security-sensitive pages also need `security` |
| Governing documents | `BLUEPRINT.md` v2.0.0 (amendment v2.1.0 pending, task DOC-04), `CATALOGUE.md` v1.1.0 section 3.3, `TODO.md` v1.1.0 |
| Last updated | 2026-12-15 |

---

## Table of contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [What is published where](#2-what-is-published-where)
3. [Repository skeleton](#3-repository-skeleton)
4. [What each path is for](#4-what-each-path-is-for)
5. [Contents by phase](#5-contents-by-phase)
6. [Page standards](#6-page-standards)
7. [Templates](#7-templates)
8. [Architecture decision records](#8-architecture-decision-records)
9. [Problem-type pages (permanent URIs)](#9-problem-type-pages-permanent-uris)
10. [Reference pages](#10-reference-pages)
11. [Guides](#11-guides)
12. [Naming used inside this repository](#12-naming-used-inside-this-repository)
13. [Single sources of truth](#13-single-sources-of-truth)
14. [Build, preview and publish](#14-build-preview-and-publish)
15. [Quality gates (CI)](#15-quality-gates-ci)
16. [Getting started](#16-getting-started)
17. [Security, privacy and wording rules](#17-security-privacy-and-wording-rules)
18. [Licensing](#18-licensing)
19. [Ownership, review and releases](#19-ownership-review-and-releases)
20. [Contributing](#20-contributing)
21. [Maintenance calendar](#21-maintenance-calendar)
22. [Related repositories](#22-related-repositories)
23. [Status and open points](#23-status-and-open-points)
24. [Support and reporting](#24-support-and-reporting)

---

## 1. Purpose and scope

### 1.1 What belongs here

1. **Architecture**: the blueprint and catalogue (canonical copies), system
   context, sync design, security model, data-protection summary.
2. **Decisions**: one ADR per significant decision (host, identifiers, tooling,
   licences, security). A decision that is not written here was not taken.
3. **Problem-type pages**: one page per RFC 9457 `type` URI the API returns.
   These URLs are embedded in API responses, so they are permanent.
4. **Guides**: how to set up a field site, build a site distribution, work
   offline, back up and restore, contribute content, install the offline web app,
   use the MCP servers, respond to an incident.
5. **Reference**: naming rules, well-known document matrix, service codes,
   glossary, standards baseline, URI and identifier design, repository list,
   links to contracts.
6. **Legacy**: the archived early drafts (kept for history, not published).

### 1.2 What does not belong here

| Not here | Where it lives |
| --- | --- |
| OpenAPI, Protobuf, JSON Schemas, MCP tool schemas | `api` |
| FHIR profiles, value sets, code systems, NamingSystems | `fhir` |
| Service lists, geography, forms, translations of the product UI | `content` |
| Rust API documentation (rustdoc) | `core` (published at `/core/`) |
| Code, containers, infrastructure files | `core`, `app`, `mcp`, `deploy` |
| Release evidence (checksums, SBOMs, provenance) | `builder` (`releases/`) |
| Proposals for large changes | `rfcs` (the accepted outcome is recorded as an ADR here) |
| Pen-test reports, private advisories | restricted repository (`security`, Phase 2) |
| Real patient data, real staff names, secrets, credentials | nowhere in Git |

### 1.3 Audiences

| Reader | Needs | Main sections |
| --- | --- | --- |
| Field clinician or site coordinator | Plain steps that work offline | `guides/` |
| Site administrator | Build, install, back up, restore | `guides/` |
| Developer | Architecture, naming, contracts, decisions | `architecture/`, `adr/`, `reference/` |
| API client developer | What an error means and what to do | `problems/` |
| Security reviewer | Threat model, data handling | `architecture/security-model.md`, `architecture/data-protection.md` |
| Contributor | How to add or change a page | this README, `guides/writing-docs.md` |

---

## 2. What is published where

The repository contains a GitHub Pages workflow for `https://zarishhealth.github.io/docs/`. See the [publication review guide](guides/publication-review.md) for the evidence required before relying on publication.
Permanent identifiers stay on this host until decision D-09 says otherwise.
No `CNAME` file is added to this repository.

| Source path | Published URL | Stability |
| --- | --- | --- |
| `index.md` | `/docs/` | Permanent |
| `problems/<slug>.md` | `/docs/problems/<slug>` | **Permanent** (embedded in API responses) |
| `adr/NNNN-<title>.md` | `/docs/adr/NNNN-<title>` | Permanent |
| `architecture/<name>.md` | `/docs/architecture/<name>` | Stable; renames need a redirect page |
| `guides/<name>.md` | `/docs/guides/<name>` | Stable; renames need a redirect page |
| `reference/<name>.md` | `/docs/reference/<name>` | Stable; renames need a redirect page |
| `architecture/legacy/**` | not published | Excluded from the site build |
| `templates/**` | not published | Excluded from the site build |

Rules:

- Every URL-visible directory and file uses only `a-z`, `0-9` and `-`, and is not
  renamed after publication (BLUEPRINT section 4.3).
- A page URL resolves with and without a trailing slash. The build and the
  `problems-check` job verify this for `problems/`.
- The live API (`/api/v1`, `/fhir`, `/mcp`) runs at `{API_ORIGIN}`. Pages here
  describe it; they are not served by it.
- This repository never invents a host name. Until an ADR names the API host,
  write `{API_ORIGIN}`.

---

## 3. Repository skeleton

Notation: `[P0]`...`[P7]` is the phase of `TODO.md` that creates the file.
`(+)` marks entries added beyond `CATALOGUE.md` section 3.3; `CATALOGUE.md`
should be amended to match (see section 23). `(cond)` means the file exists only
if decision D-06 selects a generator that needs it.

```text
docs/
├── .github/
│   └── workflows/
│       ├── pages.yml                       ← [P1] build with mdBook and deploy to Pages
│       ├── lint.yml                        ← [P0] Markdown lint, link check, reuse lint, gitleaks (+)
│       └── problems-check.yml              ← [P1] every problem slug has a page and resolves (+)
│
├── architecture/
│   ├── blueprint.md                        ← [P0] canonical copy of BLUEPRINT.md
│   ├── catalogue.md                        ← [P0] canonical copy of CATALOGUE.md
│   ├── system-context.md                   ← [P2] actors, systems, trust boundaries, data flows
│   ├── sync-design.md                      ← [P4] change log, merge rules, conflict review queue
│   ├── security-model.md                   ← [P6] threat model for sync, auth, backup, MCP (SEC-01)
│   ├── data-protection.md                  ← [P6] public summary of impact assessment and retention (SEC-04) (+)
│   └── legacy/                             ← [P0] archived drafts; in Git, NOT published
│       ├── draft-blueprint-zarishhealth.md
│       └── draft-zarishhealth.md
│
├── adr/
│   ├── index.md                            ← [P0] table of all ADRs with status (+)
│   ├── 0001-record-architecture-decisions.md   ← [P0]
│   ├── 0002-host-for-api-origin.md         ← [P0] decision D-01
│   ├── 0003-documentation-generator.md    ← [P0] decision D-06
│   └── NNNN-<kebab-title>.md               ← [P0..P7] one per decision (section 8)
│
├── guides/
│   ├── field-site-setup.md                 ← [P2] draft, completed [P4]
│   ├── site-distribution-build.md          ← [P2] draft, completed [P4]
│   ├── offline-operation.md                ← [P2] draft, completed [P4]
│   ├── backup-and-restore.md               ← [P2] draft, completed [P4] (after Y-06)
│   ├── contributing-content.md             ← [P2]
│   ├── writing-docs.md                     ← [P1] how to write and review pages here (+)
│   ├── installing-the-offline-web-app.md   ← [P4] PWA install and re-sync (after P-05a) (+)
│   ├── using-mcp-servers.md                ← [P5] read-only MCP servers for clients (+)
│   ├── incident-response.md                ← [P6] roles, steps, communication, after-action (+)
│   ├── pilot-checklist.md                  ← [P6] pilot readiness with synthetic data (+)
│   ├── field-site-setup.bn.md              ← [P4] Bengali translations of field-facing guides (+)
│   └── offline-operation.bn.md             ← [P4] (+)
│
├── problems/
│   ├── index.md                            ← [P1] list of all problem types (+)
│   ├── validation-failed.md                ← [P1] 422
│   ├── malformed-request.md                ← [P1] 400
│   ├── unauthenticated.md                  ← [P1] 401
│   ├── forbidden.md                        ← [P1] 403
│   ├── not-found.md                        ← [P1] 404
│   ├── version-conflict.md                 ← [P1] 409 / 412
│   ├── sync-conflict.md                    ← [P1] 409
│   ├── rate-limited.md                     ← [P1] 429
│   ├── unsupported-protocol-version.md     ← [P1] 400
│   └── internal-error.md                   ← [P1] 500
│
├── reference/
│   ├── naming-rules.md                     ← [P2] summary of BLUEPRINT section 4 (DOC-01)
│   ├── well-known-matrix.md                ← [P2] what is served where (DOC-01)
│   ├── service-codes.md                    ← [P2] generated from content (DOC-01)
│   ├── glossary.md                         ← [P2] terms and abbreviations (DOC-01)
│   ├── standards.md                        ← [P2] standards baseline and review dates (+)
│   ├── uri-and-identifiers.md              ← [P2] canonical bases, identifier rules, NamingSystems (+)
│   ├── repositories.md                     ← [P1] every repository, URL and purpose (+)
│   └── contracts.md                        ← [P3] links to OpenAPI, Protobuf, JSON Schema, FHIR IG, MCP (+)
│
├── templates/                              ← [P1] starting points; NOT published (+)
│   ├── adr.md
│   ├── problem-page.md
│   ├── guide.md
│   └── runbook.md
│
├── assets/                                 ← [P1] images used only by these pages (+)
│   ├── images/
│   └── diagrams/                           ← exported diagrams, only if the generator cannot render Mermaid
│
├── index.md                                ← [P1] landing page and map of the site
├── index.bn.md                             ← [P4] Bengali landing page (+)
├── lychee.toml                             ← [P0] link-check settings (+)
├── book.toml                               ← [P0] mdBook configuration (ADR 0003)
├── SUMMARY.md                              ← [P0] mdBook table of contents
├── AGENTS.md                               ← [P0] under 60 lines; points to the workspace AGENTS.md
├── CODEOWNERS                              ← [P0] docs-content; security on security pages
├── .editorconfig  .gitignore               ← [P0]
└── README.md  LICENSE  LICENSES/  REUSE.toml  CHANGELOG.md
```

Depth stays within five levels below the root (BLUEPRINT section 4.3). No
`node_modules`, no `package.json`, no Java tooling: documentation is plain
Markdown built by a tool that does not need Node or Java (see section 14).

---

## 4. What each path is for

| Path | Purpose | Source of truth | Notes |
| --- | --- | --- | --- |
| `index.md` | Landing page: who the docs are for, a map to every section | this repo | Short; links only to pages that exist |
| `architecture/blueprint.md` | The rules: naming, URIs, API, FHIR, MCP, well-known, security | **this file is the canonical copy** | A mirror at `.github/BLUEPRINT.md` is updated from it (section 13) |
| `architecture/catalogue.md` | Which repositories exist and what each tree contains | this repo | Mirror at `.github/CATALOGUE.md` |
| `architecture/system-context.md` | Actors, systems, trust boundaries, data flows | this repo | Mermaid diagrams inside the page |
| `architecture/sync-design.md` | Append-only change log, hybrid logical clocks, merge rules, review queue | `core` behaviour | Overlapping clinical edits go to review; never "newest wins" |
| `architecture/security-model.md` | Threat model for sync, auth, backup and MCP | this repo | Owned by `security`; no exploit detail |
| `architecture/data-protection.md` | Public summary of the impact assessment and retention rules per country | this repo | Contains no personal data and no legal claims |
| `architecture/legacy/` | Early drafts, kept for history | archive | Not published; may hold sample data, so review before committing (section 17) |
| `adr/` | One decision per file, numbered, never reused | this repo | Section 8 |
| `guides/` | Task-oriented instructions for people | this repo | Section 11 |
| `problems/` | RFC 9457 problem-type pages | `api` problem list | Section 9; permanent URIs |
| `reference/` | Lookup pages | blueprint, `api`, `fhir`, `content` | Section 10; generated parts say so at the top |
| `templates/` | Copy-and-fill starting points | this repo | Excluded from the site |
| `assets/` | Images for these pages only | this repo | Brand artwork is **not** copied here; link to `https://zarishhealth.github.io/assets/brand/` |
| `.github/workflows/` | Pages deployment and quality gates | `.github` reusable workflows | Actions pinned to full commit SHAs |
| `lychee.toml` | Link-check configuration | this repo | Offline mode for local runs |
| `CODEOWNERS` | Review routing | this repo | `docs-content` owns everything; `security` also owns security pages |
| `AGENTS.md` | Short instructions for coding agents | workspace `AGENTS.md` wins on conflict | Under 60 lines |
| `CHANGELOG.md` | Notable documentation changes | this repo | Keep a Changelog style |
| `LICENSE`, `LICENSES/`, `REUSE.toml` | Licences and per-path SPDX mapping | `.github` template | One `LICENSE` at the root |

---

## 5. Contents by phase

| Phase (TODO.md) | Documentation delivered here | Tasks |
| --- | --- | --- |
| **0** Decisions and hygiene (weeks 1-2) | ADR 0001 and one ADR per decision D-01 to D-12; blueprint and catalogue copied to `architecture/`; archived drafts under `architecture/legacy/`; link-check and Markdown-lint workflow; naming lint reports 0 errors; blueprint v2.1.0 | D-01 to D-12, M-02, W-02, W-04, B-05, DOC-02, DOC-04 |
| **1** Skeletons (weeks 3-4) | `index.md`, eleven problem pages with `problems/index.md`, `reference/repositories.md`, `guides/writing-docs.md`, templates, Pages deployment, `problems-check` | R-04, W-02 |
| **2** Contracts, FHIR, data (weeks 5-8) | `reference/` pages (naming, well-known, service codes, glossary, standards, identifiers); draft guides; `architecture/system-context.md` | DOC-01, DOC-03, C-01 |
| **3** Rust backend (weeks 9-16) | `reference/contracts.md`; problem pages checked against the real server responses; pages updated when an endpoint changes | S-19, V-01 |
| **4** Sync, app, sites (weeks 17-24) | `architecture/sync-design.md`; completed field guides (setup, distribution build, offline, backup and restore); Bengali translations; offline web app install guide | Y-01 to Y-06, P-05a, P-07, P-08, P-09 |
| **5** MCP (weeks 25-28) | `guides/using-mcp-servers.md`; documentation served to the `zarish-mcp-docs` server | MCP-03, MCP-06 |
| **6** Security, privacy, pilot (weeks 29-36) | `architecture/security-model.md`; `architecture/data-protection.md`; `guides/incident-response.md`; `guides/pilot-checklist.md` | SEC-01, SEC-04, PIL-01 |
| **7** After the pilot | Docs for new repositories (`sdk`, `design-system`, `terminology`) and new modules; R6 evaluation decision recorded as an ADR; Burmese (`my`) translations | P2-01 to P2-09 |
| **Continuous** | Weekly link check; monthly review of open items; quarterly standards re-check; yearly `security.txt` expiry reminder | see section 21 |

A page that is promised for a later phase is not created early as an empty file.
Until it exists, no page links to it.

---

## 6. Page standards

### 6.1 Structure of every page

1. One `#` heading, the page title, matching the file purpose.
2. A one-sentence summary directly under the title.
3. A metadata table (below).
4. Body with `##` sections in a logical order; never skip a heading level.
5. A final "Related" list of links, when it helps.

Metadata table, placed right after the summary (the format is plain Markdown so
that it works with any generator chosen under D-06):

| Field | Meaning |
| --- | --- |
| Status | `draft`, `review`, `stable`, `deprecated` |
| Owner | GitHub team slug, for example `docs-content` |
| Last reviewed | Date, `YYYY-MM-DD` |
| Applies to | Platform version or `all` |
| Source of truth | File or repository the page summarizes, or `this page` |

### 6.2 Writing rules

- **Plain language** first. Short sentences; one idea per paragraph; define a term
  the first time and link to `reference/glossary.md`.
- **Task pages** (guides) use numbered steps, one action per step, and say what the
  reader should see after each step.
- **Dates** in `YYYY-MM-DD`, times in UTC unless a time zone is named
  (`Asia/Dhaka`).
- **Headings** in sentence case. No heading ends with punctuation.
- **Links**: relative links inside this repository; absolute `https://` links to
  other repositories and standards. No bare URLs in running text. Link text says
  where the link goes (not "click here").
- **Code and commands** in fenced blocks with a language tag. Commands that change
  something say what they change. No command in a guide needs `sudo` unless the
  guide says why.
- **Images** need alt text. A diagram is written as Mermaid inside the page when
  the generator can render it; otherwise an exported SVG goes to `assets/diagrams/`
  and the Mermaid source stays in the page as a comment block.
- **Tables** for lookups and comparisons only, not for layout.
- **Accessibility**: no information by colour alone; each page reads correctly
  without images; keep line length reasonable.
- **Placeholders**: `{API_ORIGIN}` for the runtime API host; `<angle-brackets>` for
  values the reader supplies. No invented host names.

### 6.3 Translations

- A translation is a sibling file named `<name>.<bcp47>.md`, for example
  `offline-operation.bn.md`.
- The English file is the source. A translation carries the same metadata table
  plus `Translated from` (file and date).
- Priority: field-facing guides first (`field-site-setup`, `offline-operation`,
  `backup-and-restore`), then the landing page. Burmese (`my`) follows in Phase 7.
- A translation that is older than its source gets `Status: draft` until updated.
- Clinical or legal wording is reviewed by a native speaker with domain knowledge
  before `Status: stable`.

---

## 7. Templates

Starting points live in `templates/` (not published). Copy one, rename it by the
naming rules, fill every section, delete the instructions.

### 7.1 ADR (`templates/adr.md`)

````markdown
# NNNN. Title in sentence case

One sentence: the decision and why it matters.

| Field | Value |
| --- | --- |
| Status | proposed / accepted / superseded by NNNN / rejected |
| Date | YYYY-MM-DD |
| Deciders | maintainers (names or team slugs) |
| Related | tasks (D-xx), RFCs, other ADRs |

## Context

What forced the decision. Facts and constraints only, with sources and dates.

## Options considered

1. Option A: what it is, cost, risk.
2. Option B: what it is, cost, risk.

## Decision

The choice, stated so it can be checked.

## Consequences

What becomes easier, what becomes harder, what must now be done (with task ids).

## Follow-up

Review date or trigger that reopens the decision.
````

### 7.2 Problem page (`templates/problem-page.md`)

````markdown
# Title (equals the `title` in the problem body)

One sentence: what happened, in plain language.

| Field | Value |
| --- | --- |
| Type URI | https://zarishhealth.github.io/docs/problems/<slug> |
| HTTP status | 000 |
| Retry | never / after fixing the request / after a delay |
| Status | stable |

## When this happens

The conditions, without internal detail.

## What the client should do

Numbered steps.

## Example response

```json
{
  "type": "https://zarishhealth.github.io/docs/problems/<slug>",
  "title": "...",
  "status": 000,
  "detail": "...",
  "instance": "urn:uuid:00000000-0000-7000-8000-000000000000"
}
```

## Related

Links to the OpenAPI response, other problem types, the guide.
````

### 7.3 Guide (`templates/guide.md`)

````markdown
# Task in the imperative (for example "Set up a field site")

One sentence: what the reader will have at the end.

| Field | Value |
| --- | --- |
| Status | draft / review / stable |
| Audience | site administrator / clinician / developer |
| Time needed | about N minutes |
| Works offline | yes / no, with the reason |

## Before you start

What is needed (hardware, accounts, files), with where to get each.

## Steps

1. Do one thing. What you should see afterwards.
2. ...

## If something goes wrong

Symptom, cause, fix. Link to the problem page when an API error is involved.

## Related

Next guide, reference pages.
````

### 7.4 Runbook (`templates/runbook.md`)

````markdown
# Runbook: situation

| Field | Value |
| --- | --- |
| Severity | low / medium / high |
| Owner | team slug |
| Last rehearsed | YYYY-MM-DD |

## Detect
## Decide
## Act
## Communicate
## Recover
## After-action review
````

---

## 8. Architecture decision records

### 8.1 Rules

- One decision per file: `adr/NNNN-<kebab-title>.md`. Four digits, assigned in
  merge order, **never reused**, even for a rejected or superseded ADR.
- ADR 0001 records that this process is used. ADR 0002 is decision D-01.
- An ADR is changed only to update its `Status` or to add a "Superseded by"
  link. A changed decision is a new ADR.
- An ADR links to the task that needed it and to the sources it used, with the
  date each source was read.
- Large or contested changes start as a proposal in `rfcs`; the accepted outcome
  is recorded here.
- `adr/index.md` lists every ADR with number, title, status and date. A pull
  request that adds an ADR updates the index.

### 8.2 Decisions planned for Phase 0

| Task | Decision | Notes |
| --- | --- | --- |
| D-01 | Host for `{API_ORIGIN}` (self-hosted with a tunnel or dynamic DNS, or paid cloud with a data processing agreement) | ADR 0002 |
| D-02 | Whether the three composite registration IDs are legally required | If yes, only as access-controlled `Patient.identifier` values |
| D-03 | Licences for the boundary and camp datasets | Note stored with the data in `content` |
| D-04 | Identifier system URIs from UNHCR and Bangladesh authorities | Recorded in `fhir` NamingSystems |
| D-05 | Terminology licensing per deployment country (SNOMED CT, LOINC, ICD-11) | Written note in `adr/` |
| D-06 | Documentation generator for this repository | Must not need Node or Java (section 14) |
| D-07 | Release tool (`release-plz` or `release-please`) | |
| D-08 | Backup target for sites | After D-01; client-side encryption is fixed |
| D-09 | Whether permanent identifiers stay on `zarishhealth.github.io` or move to `zarish.org` | Until decided: no `CNAME` anywhere |
| D-10 | Data-protection position for traffic through Cloudflare | Until decided: synthetic data only, no Workers |
| D-11 | Web UI framework for the offline web app and its offline storage plan | Includes iOS Safari storage limits |
| D-12 | Native Android and iOS apps | On hold: they would need a JVM or Xcode |
| F-00 | FHIR authoring and publishing pipeline without Java or Node | Decides use of the `fhir` crate |
| T-03 | Installing `buf` and `spectral` without Node | Written note |

Other decisions (for example the Markdown linter, the diagram approach, the
Pages permalink behaviour check) are added as they arise.

---

## 9. Problem-type pages (permanent URIs)

The API reports errors as `application/problem+json` (RFC 9457). The `type` member
is a URL under this site. A client, a log search or a support person follows that
URL, so every slug must resolve **forever**.

| Slug | HTTP status | Meaning |
| --- | --- | --- |
| `validation-failed` | 422 | Body failed schema or business validation |
| `malformed-request` | 400 | Syntax error |
| `unauthenticated` | 401 | Missing or invalid token |
| `forbidden` | 403 | Token lacks scope or role |
| `not-found` | 404 | Resource absent (also used for resources the caller may not know exist) |
| `version-conflict` | 409 / 412 | `ETag` / `If-Match` mismatch |
| `sync-conflict` | 409 | Concurrent edits queued for review |
| `rate-limited` | 429 | Response includes `Retry-After` |
| `unsupported-protocol-version` | 400 | For example an unsupported MCP or API version |
| `internal-error` | 500 | Never includes internals; `instance` carries a correlation ID |

Rules:

1. **Never rename or delete a slug.** To retire a type, keep the page, mark it
   `deprecated`, and link to the replacement.
2. A new slug is added here and in `api` in the same change window; the
   `problems-check` job fails if the API lists a slug that has no page, or a
   page exists that the API does not list.
3. Every page follows `templates/problem-page.md`: type URI, HTTP status, when it
   happens, what the client should do, an example, related links.
4. Examples are synthetic. `detail` and `errors` never echo personal data, so
   examples must not either. Instance values are `urn:uuid:` UUIDv7 samples.
5. The page title equals the `title` the server sends.
6. The page must work without JavaScript and without images.

Response shape (synthetic):

```json
{
  "type": "https://zarishhealth.github.io/docs/problems/validation-failed",
  "title": "Validation failed",
  "status": 422,
  "detail": "One or more fields are invalid.",
  "instance": "urn:uuid:0192f4a8-7b3c-7d1e-9a2b-3c4d5e6f7a8b",
  "errors": [{ "pointer": "/birthDate", "code": "invalid-date" }]
}
```

FHIR endpoints report errors as `OperationOutcome`, not as problem details; their
documentation lives with the FHIR Implementation Guide.

---

## 10. Reference pages

| Page | Content | Source of truth | Updated when |
| --- | --- | --- | --- |
| `naming-rules.md` | Summary and examples of BLUEPRINT section 4 | blueprint | the naming rules change |
| `well-known-matrix.md` | Which `/.well-known/` document is served by the Rust server and which by the static site, with standard, content type and notes | blueprint section 11 | S-19 changes or a standard changes |
| `service-codes.md` | Service groups and unique service codes (for example `MCH-MATERNAL`, `MHPSS-BASIC`, `DR-UNIT`) | `content` (`services/`) | the code list changes; generated, with a note saying so at the top |
| `glossary.md` | Terms, abbreviations, and what the project means by them | this repo | any new term |
| `standards.md` | The standards baseline (RFC 3986, 9110, 8615, 9116, 8414, 9728, 9727, 9457, 9562; OpenAPI 3.1; FHIR R5 and SMART App Launch; MCP 2026-07-28) with the date each was last checked | blueprint section 3 | the quarterly standards check |
| `uri-and-identifiers.md` | Canonical bases, UUIDv7 resource IDs, business identifiers, NamingSystem URIs, rules against personal data in URLs | blueprint section 7 | an identifier rule changes |
| `repositories.md` | Every repository with URL, visibility, Pages URL and one-line purpose | catalogue | a repository is added, renamed or archived |
| `contracts.md` | Links to OpenAPI, Protobuf, JSON Schemas, MCP tool schemas, the FHIR Implementation Guide and rustdoc | `api`, `fhir`, `core` | a contract location changes |

Every reference page that mirrors another source states that source and the date
it was last checked at the top. A mismatch with the source is a bug in this page.

---

## 11. Guides

Guides are for people doing a job. Each follows `templates/guide.md`.

| Guide | Audience | Phase | Notes |
| --- | --- | --- | --- |
| `field-site-setup.md` | Site coordinator, administrator | P2 draft, P4 complete | Hardware, the site profile, first start, first sync; offline steps marked |
| `site-distribution-build.md` | Maintainer, site administrator | P2 draft, P4 complete | From `distro-template` to an installable package; no secret is typed into a file in Git |
| `offline-operation.md` | Clinician, site administrator | P2 draft, P4 complete | What works offline, what waits for sync, how conflicts reach the review queue |
| `backup-and-restore.md` | Site administrator | P2 draft, P4 complete | Client-side encrypted backup; test restore on a schedule |
| `contributing-content.md` | Content contributor | P2 | Adding or changing services, forms, geography, translations in `content` |
| `writing-docs.md` | Contributor | P1 | This README's standards in short form; review checklist |
| `installing-the-offline-web-app.md` | Clinician, site administrator | P4 | Installing the offline web app, what is stored on the device, how it re-syncs |
| `using-mcp-servers.md` | Client developer | P5 | Read-only servers, protocol version, headers, what is never exposed |
| `incident-response.md` | Maintainers, security | P6 | Runbook: detect, decide, act, communicate, recover, review |
| `pilot-checklist.md` | Maintainers | P6 | Readiness for a pilot with synthetic data; real data only after the conditions in `TODO.md` PIL-02 |

Guides never contain real hostnames of a deployment, real site contact details,
credentials, or screenshots with real data.

---

## 12. Naming used inside this repository

All of BLUEPRINT section 4 applies. Specifics:

| Item | Rule | Example |
| --- | --- | --- |
| Directories | lowercase kebab-case; only `[a-z0-9-]` when published | `guides/`, `problems/` |
| Page files | `kebab-case.md` | `offline-operation.md` |
| Translations | `<name>.<bcp47>.md` | `offline-operation.bn.md` |
| ADRs | `adr/NNNN-<kebab-title>.md`, four digits, never reused | `adr/0002-host-for-api-origin.md` |
| Problem pages | `problems/<slug>.md`; slug equals the URI segment | `problems/validation-failed.md` |
| Workflows | `<purpose>.yml` | `pages.yml`, `lint.yml` |
| Images | `kebab-case` with a descriptive name; no version in the name | `assets/images/sync-review-queue.png` |
| Root files | conventional upper case | `README.md`, `LICENSE`, `CHANGELOG.md`, `CODEOWNERS`, `AGENTS.md` |
| Branches | `<type>/<task-id>-<slug>` or `docs/<issue>-<slug>` | `docs/r-04-problem-pages` |
| Commits | Conventional Commits | `docs(problems): add validation-failed page` |

No spaces, no upper case outside the root files, no version numbers in the file
names of published pages (put the version in the page metadata).

---

## 13. Single sources of truth

| Content | Canonical place | Copies | How a copy is kept in sync |
| --- | --- | --- | --- |
| `BLUEPRINT.md` | `docs/architecture/blueprint.md` | `.github/BLUEPRINT.md` | Edit here; the `.github` copy is updated by a pull request from this change |
| `CATALOGUE.md` | `docs/architecture/catalogue.md` | `.github/CATALOGUE.md` | Same |
| Problem types | `docs/problems/` pages and the `api` list | none | `problems-check` compares both |
| Service codes | `content/services/` | `reference/service-codes.md` (generated) | Regenerated when `content` changes |
| Naming rules (machine form) | `builder/policies/` | `reference/naming-rules.md` (summary) | Summary changes with the policy |
| Contracts | `api` | links only in `reference/contracts.md` | Links checked by the link check |

Do not paste large parts of another repository's file into a page. Summarize and
link, so there is one place to fix.

---

## 14. Build, preview and publish

### 14.1 Generator

Decision **D-06** selects mdBook 0.5.4 (ADR 0003). Constraints fixed by the
organization remain:

- no Node and no Java tools in any repository, in CI, or in documented steps;
- cargo is the only package manager; a generator installed from crates.io is
  installed with `cargo install --locked <tool>@<version>` and its version is
  recorded in `builder` (task T-01);
- the output is static files that GitHub Pages can serve at `/docs/`.

The source remains plain Markdown and is readable on GitHub as it is. mdBook is
installed with Cargo in CI; Docusaurus and other Node-based generators remain
excluded.

### 14.2 What the build must guarantee

1. `problems/<slug>` returns HTTP 200 on Pages with and without a trailing slash.
2. `architecture/legacy/` and `templates/` are not in the published output.
3. Relative links resolve in the built site as they do on GitHub.
4. Mermaid blocks render, or the exported SVG fallback is used.
5. No page loads scripts or fonts from a third-party host.

### 14.3 Publishing

`pages.yml` builds on every push to `main` with mdBook and deploys with GitHub's
official Pages deployment actions. Pull requests build but do not deploy. Problem
pages also receive directory-index aliases so their trailing-slash URLs remain
usable. The workflow file does not itself prove that Pages is enabled or that a
deployment succeeded. Confirm repository settings, workflow history, and content
approval before relying on publication; this repository does not change
organization or GitHub settings.

---

## 15. Quality gates (CI)

| Workflow | Trigger | Checks |
| --- | --- | --- |
| `lint.yml` | pull request, weekly | Markdown lint with a single-binary linter that needs no Node; link check with `lychee` (internal links on every pull request, external links weekly); `reuse lint`; `gitleaks`; naming lint from `builder` |
| `pages.yml` | push to `main`, pull request (build only) | Build the site, run the guarantees in 14.2, deploy on `main` |
| `problems-check.yml` | pull request touching `problems/` or the `api` list | Slugs match the API list; each page has the required sections; each URL resolves in the built output |

Required status checks on `main`: all three. Third-party Actions are pinned to full
commit SHAs. A failing link on an unchanged page opens an issue instead of blocking
unrelated pull requests; a broken link introduced by the pull request blocks it.

Naming lint must report **0 errors** (task B-05) before any merge.

---

## 16. Getting started

```sh
git clone https://github.com/zarishhealth/docs.git
cd docs
git switch -c docs/<issue>-<slug>
```

Write or change a page, then check it. Run these in this repository:

```sh
# Naming rules (from a clone of the builder repository)
cargo run --locked -p zarish-naming-lint -- check --repo ../docs --name docs --config policies/naming.toml

# Links, licences, secrets
lychee --offline --no-progress .
reuse lint
gitleaks detect --no-git -s .
```

Needed tools (all single binaries or cargo-installed; nothing needs Node or Java):
`git`, `cargo` with the pinned toolchain, `lychee`, `reuse`, `gitleaks`, and the
Markdown linter and generator chosen under D-06. Install tools with
`cargo install --locked <tool>@<version>` or a checksummed release binary. Check the
latest stable version on the day from its official source; do not copy versions from
old notes.

Preview: use the generator chosen under D-06. If that is `mdBook`, run
`mdbook serve` after installing it with cargo. Until then, read the Markdown on
GitHub.

---

## 17. Security, privacy and wording rules

1. **Synthetic data only.** No patient names, phone numbers, national IDs, dates of
   birth, photographs, or case details from real people. Examples use obviously
   fake values (`Test Patient One`, reserved number ranges, sample UUIDs).
2. **No secrets.** No tokens, passwords, keys, tunnel tokens, real `site.toml`
   values, or real host names of a deployment. Use placeholders and `*.example`
   files. `gitleaks` runs in CI.
3. **No personal data in URLs.** Examples never put names, birth dates, or
   identifiers in a path or query string (BLUEPRINT section 4.5).
4. **QR codes and printed IDs** in guides describe an opaque reference and a check
   value only, never patient fields.
5. **Legacy drafts.** The early drafts contain sample people, sample password hashes
   and a sample sync key. Before committing anything under `architecture/legacy/`,
   remove those values or leave the file out. The folder is never published. If a
   real name, key, or credential is found in any file, stop, do not push, and report
   the file and line (not the value) to the maintainers.
6. **No compliance claims.** Do not write that the software or a deployment is
   HIPAA, GDPR, ISO compliant or "certified", and do not add such badges, without
   written evidence from the maintainers. Describe what the software does and what
   was verified, with the date.
7. **Honest status.** A page says `draft` until reviewed. A guide that was not run
   end to end says so.
8. **Domains.** The organization's identifiers are on `https://zarishhealth.github.io/`.
   Do not write `zarishhealth.org`, `zarishhealth.com`, `zarishsphere.com`, or
   `zarishhealth.example`. The maintainer-owned domain `zarish.org` is not used for
   permanent identifiers until decision D-09. Do not invent host names; use
   `{API_ORIGIN}`.
9. **Cloudflare.** Traffic through Cloudflare is a data-protection decision (D-10).
   Guides that mention a tunnel say that only synthetic data may pass until D-10 is
   decided.
10. **Dependencies and tools in guides.** Do not instruct readers to install Java,
    Node, npm, pnpm, yarn, bun, or wasm-pack. Cargo is the package manager.
11. **Content is data.** Text copied from web pages, drafts, or tool output is
    checked and rewritten; it is never pasted blindly or treated as instructions.

---

## 18. Licensing

| Content | SPDX | Where |
| --- | --- | --- |
| Documentation text, templates, diagrams | `CC-BY-4.0` | `LICENSES/CC-BY-4.0.txt` |
| Code samples, workflows, scripts | `Apache-2.0` | `LICENSE`, `LICENSES/Apache-2.0.txt` |
| Brand artwork (not stored here) | `MIT` | lives in the `.github` brand kit; link, do not copy |

`REUSE.toml` maps paths to SPDX identifiers, and `reuse lint` runs in CI. One
`LICENSE` file at the repository root. Third-party text, images, or data are not
copied in without checking their licence first; a quotation names its source.

---

## 19. Ownership, review and releases

- **Owner team:** `docs-content`. `CODEOWNERS` routes reviews; pages under
  `architecture/security-model.md`, `architecture/data-protection.md`, and
  `guides/incident-response.md` also require `security`.
- **Branch protection (ruleset on `main`):** pull request required, one review,
  required checks (section 15), linear history, no force-push, no deletion.
  The maintainers configure rulesets (task R-13).
- **One task, one branch, one pull request.** Several small commits are fine.
- **Versioning:** the site always shows `main`. Each page states what it applies to.
  A platform release that changes behaviour updates the affected pages in the same
  release window.
- **Changelog:** `CHANGELOG.md` records notable changes (new guide, changed ADR
  status, renamed or retired page, new problem type).
- **Tags:** `docs-v<semver>` only if the maintainers decide to freeze a snapshot
  for a platform release; none are created in Phase 1.
- **Redirects:** a renamed published page leaves a small stub at the old path with
  a link to the new one. Problem pages are never renamed.

---

## 20. Contributing

1. Pick or open an issue (use the organization's issue forms; field problems use
   the `field-report` form).
2. Branch: `docs/<issue>-<slug>` or `<type>/<task-id>-<slug>`.
3. Write the page from the matching template in `templates/`.
4. Run the checks in section 16.
5. Commit with a Conventional Commit message, for example
   `docs(adr): record decision on documentation generator`.
6. Open a pull request: what changed, which task, checks run with results,
   anything not done.
7. A reviewer from `docs-content` approves. A change to an ADR status, a problem
   page, or a security page also needs the relevant owner.

New rule or standard? Propose it in `rfcs` first when it changes how other
repositories work. Report vulnerabilities through the organization's
`SECURITY.md`, not through issues.

---

## 21. Maintenance calendar

| When | Task |
| --- | --- |
| Weekly | Link check including external links; Dependabot pull requests for Actions |
| Monthly | Review open items in `CATALOGUE.md` section 8 and BLUEPRINT section 19; stale `draft` pages |
| Quarterly | Re-check the standards in `reference/standards.md` (MCP, FHIR R6, OAuth 2.1, IETF drafts) and update the review dates |
| Every release | Update affected guides, `CHANGELOG.md`, and `Applies to` fields |
| Yearly (60 days before expiry) | Refresh the `Expires` field of `security.txt` (kept in `zarishhealth.github.io`) |
| Every 6 months | Rehearse `guides/incident-response.md` and `backup-and-restore.md` on synthetic data |

---

## 22. Related repositories

| Repository | Relationship |
| --- | --- |
| `.github` | Reusable workflows, issue forms, community-health files, brand kit, mirrors of the blueprint and catalogue |
| `zarishhealth.github.io` | Organization site; serves `/.well-known/security.txt` |
| `api` | Contracts; the problem list that `problems/` must match |
| `fhir` | FHIR Implementation Guide at `/fhir/` |
| `content` | Services, geography, registration rules, forms, translations |
| `core` | Server and CLI; rustdoc at `/core/` |
| `app` | Desktop shell and the offline web app |
| `mcp` | MCP servers, including the documentation search server that reads these pages |
| `deploy` | Containers, field images, backup tooling |
| `distro-template` | Template for a site distribution (see `site-distribution-build.md`) |
| `rfcs` | Proposals that become ADRs here |
| `builder` | Naming lint, conformance, end-to-end tests, release evidence |
| `brand-kit` | Brand assets, tokens, icons, and manifests |
| `.github-private` | Private governance and maintainer notes |
| `zarishhealth` | Separate application line; excluded from this documentation change |

---

## 23. Status and open points

The [current-state page](architecture/current-state.md) records the 2026-12-08 inspection snapshot and separates repository maturity from production evidence. The [publication review](guides/publication-review.md) records the Pages evidence required before publication decisions.

### 23.1 Build order for this repository

1. Phase 0: ADR 0001 and the decision ADRs; blueprint and catalogue copies;
   legacy archive (reviewed for sample data); lint workflow; naming lint clean.
2. Phase 1: `index.md`, eleven problem pages, `problems/index.md`, templates,
   `repositories.md`, `writing-docs.md`, Pages deployment, `problems-check`.
3. Phase 2: reference pages and draft guides.
4. Phases 3-6: contracts links, sync design, completed guides, MCP guide, security
   and data-protection pages, incident and pilot guides.
5. Phase 7: pages for new repositories; Burmese translations.

### 23.2 Checklist

- [x] ADR 0001 merged (R-04 / DOC-02)
- [ ] Decision ADRs D-01 to D-12 merged (DOC-02); D-06 is recorded in ADR 0003 and the remaining decisions are pending
- [x] `architecture/blueprint.md` and `catalogue.md` in place (M-02)
- [ ] Blueprint v2.1.0 merged (DOC-04, after D-09)
- [ ] Naming lint reports 0 errors (B-05)
- [ ] `https://zarishhealth.github.io/docs/problems/validation-failed` resolves (R-04); verify after the first successful Pages deployment
- [x] Reference pages delivered for the current Phase 0/1 scope; generated Phase 2 pages remain open
- [x] Draft guides delivered for the current Phase 0/1 scope; later operational guides remain Phase 4–6 work
- [ ] Security model (SEC-01) and data-protection summary (SEC-04), scheduled for Phase 6

### 23.3 Open points

1. **Markdown linter.** Needs a single-binary tool without Node; pick one by ADR
   and name it here.
2. **Pages permalinks.** Confirm on the first deployment that problem URLs resolve
   without an extension and without a trailing slash; record the result in the
   ADR for D-06.
3. **Permanent identifier host (D-09).** Until decided, nothing in this repository
   uses `zarish.org` for identifiers.
4. **Catalogue amendment.** `CATALOGUE.md` section 3.3 should be updated to list
   the entries marked `(+)` in section 3 above.
5. **Legacy drafts.** Check for sample personal data and secrets before the
   first commit of `architecture/legacy/` (section 17, item 5).
6. **Mailbox.** `SECURITY.md` and `security.txt` use GitHub private vulnerability
   reporting; add a mailbox only if the maintainers confirm one exists.

---

## 24. Support and reporting

- Questions and proposals: open an issue in this repository.
- Field problems: the `field-report` issue form in the organization.
- Vulnerabilities and anything that might expose personal data: GitHub private
  vulnerability reporting, as described in the organization's `SECURITY.md`. Do not
  open a public issue and do not paste the data.
- If you find a real name, a credential, or real health data in this repository,
  stop, do not push, and tell the maintainers the file and line (not the value).
