![N8XLINK — EKN8XT project cover](assets/preview.svg)

# N8XLINK

**From scattered bookmarks to connected knowledge.**

[Overview](#project-overview) · [Architecture](#system-architecture) · [Screenshot](#authentic-application-screenshot) · [Validation](#testing-and-validation) · [Roadmap](#future-roadmap)

## Project overview

N8XLINK is a private link organizer with a web interface and browser extension sources. The reviewed implementation includes bookmark handling, URL normalization, notes and favorites, alongside cloud integration and project-related code.

This is a documentation showcase. The original application remains private; no executable application, private source history or production configuration is distributed here.

## Project vision and objectives

Bring saved resources into a coherent workspace while making the boundaries between browser context, local state and cloud data explicit.

## Key features

| Area | Implemented state and evidence boundary |
| --- | --- |
| Link library and URL normalization | Implemented in the reviewed source; normalization has a small isolated test suite. |
| Notes and favorites | Present in the source; the preview uses an empty library. |
| Browser extension | Manifest V3 sources are present; full extension-to-cloud acceptance remains open. |
| Project organization and sharing | Related source exists, but the captured dashboard still marks Project Spaces as “Soon”; this is not presented as an accepted end-to-end feature. |
| Billing integration | Routes exist in the private source; live purchase and webhook acceptance are not claimed. |

## Technology stack

**Next.js** · **React** · **TypeScript** · **Supabase** · **Manifest V3**

These technologies describe the reviewed project, rather than a claim of independent mastery or a list of earned qualifications.

## System architecture

The web application and extension are separate client contexts. Next.js routes provide application endpoints; local browser state and Supabase cover different persistence paths. The diagram describes reviewed components, not a guarantee of accepted synchronization, payments or extension authentication.

![N8XLINK conceptual component overview](assets/architecture.svg)

```mermaid
flowchart LR
  WEB["Web interface"] --> API["Next.js routes"]
  EXT["Manifest V3 extension"] --> API
  WEB --> LOCAL["Local browser state"]
  API --> CLOUD["Supabase integration"]
  CLOUD --> DATA["Saved links and related data"]
```

[Architecture notes and integration boundaries](docs/architecture.md)

## Authentic application screenshot

![N8XLINK — original local application view](assets/screenshots/application.jpg)

*Original dashboard with an empty library and local preview values for backend configuration. No production Supabase project or payment service connected. “System Online” is existing interface copy. The “Project Spaces / Soon” dashboard tile is unchanged; project workflows were not accepted through this capture.*

The capture was made from the original application interface during the local review. Existing German interface text is retained. It has not been translated, restyled or replaced with a generated application mockup. A visible screen is not proof of an executed backend, model or device workflow.

[Capture context and image provenance](docs/screenshots.md)

## My role and contributions

I own the product direction and have selected N8XLINK as a career reference project. I asked for a separate showcase while keeping commercial application internals private. Individual implementation contributions to the extension, data model and APIs need to be explained through specific changes rather than inferred from a release commit.

The application is developed with AI assistance. This presentation does not attribute every line of code to me or infer independent authorship from a commit author name. I discuss implementation contributions through concrete changes, the reasoning behind them and the checks performed.

## AI-assisted development

I use ChatGPT and Codex for planning, implementation support, debugging and test work. The audit runs quoted below and the preparation of this documentation were carried out by Codex. My product decisions, AI-generated implementation work and independently evidenced contributions are described separately.

## Technical challenges and solutions

### Deciding when two links are equivalent

Use a normalization utility with focused tests. Fragment-based applications and meaningful query parameters still need explicit product rules.

### Handling extension and web origins

Treat the extension origin and web session as separate integration concerns; a successful web build does not validate the full extension path.

### Showing progress accurately

Retain the existing interface and explicitly identify the Project Spaces placeholder rather than promoting it as completed functionality.

## Testing and validation

The following are recorded results from earlier local reviews, **not new full-application runs for this showcase**. The private implementation is not shipped with this repository, so these results cannot be reproduced from this documentation alone.

| Check | Recorded result | Scope |
| --- | --- | --- |
| Production build and TypeScript | Passed | Earlier private review; preview build repeated in Phase 4 |
| ESLint | 0 errors; 1 warning | Earlier private review |
| URL normalization extraction | 2 passed | Phase 3 isolated synthetic tests |

[Validation scope and limitations](docs/validation.md)

## Current development status

The application is functional and continuously developed according to Eric’s confirmed report. Technical acceptance and production readiness are separate assessments.

Cloud, payment and browser extension flows have not received complete end-to-end acceptance in this review. A separately tested dependency candidate is not the same as an integrated main-branch fix. The screenshot’s “System Online” label is interface copy, not a connectivity result.



## Future roadmap

These are proposed next steps, not completed features or release commitments.

- Validate extension authentication and cloud persistence with synthetic accounts.
- Review normalization rules against fragment routing and meaningful query parameters.
- Accept project and sharing workflows independently of dashboard placeholders.
- Complete payment and webhook acceptance before claiming a production purchase flow.

## About and links

**Eric Klauß — Aspiring Software Engineer | Full-Stack Development & AI Integration**

[Portfolio](https://ekn8xt.com) · [LinkedIn](https://www.linkedin.com/in/eric-klauss) · [GitHub](https://github.com/TGrayFox) · [WBS learning work](https://github.com/lane26independentmovies-gif)

## License and credits

No software or media license has been assigned to this showcase. Public availability alone does not grant reuse rights. Application imagery and any visible third-party marks remain subject to their respective rights. The original application interface is retained; the project cover and architecture graphics were prepared specifically for this presentation.
