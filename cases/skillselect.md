# SkillSelect

### Building a reliable analytics product from fragmented migration data

**Independent product · Product design · Data engineering · Application development**

[← Back to profile](https://github.com/xinrusd)

## Overview

SkillSelect is an independent analytics product for people exploring Australian skilled migration Expression of Interest (EOI) data. It brings together occupation-level statistics, historical trends, regional information and self-service analysis through a WeChat mini app and a web application.

I initiated the project, defined its product requirements and led technical delivery. My responsibilities included architecture decisions, data interpretation, integration design, release acceptance and ongoing product maintenance.

I used AI-assisted development tools throughout the project while retaining responsibility for technical decisions and verification.

## The problem

People comparing occupations, visa categories, points distributions and historical snapshots need to interpret datasets published at different levels of detail. A monthly release can arrive late, an incomplete import can affect every downstream chart and similar-looking metrics can have different statistical meanings.

The challenge was to make the information useful while preserving the meaning and limitations of the source data.

## System architecture

```mermaid
flowchart TD
    A[Published data sources] --> B[Python ingestion]
    B --> C[Normalisation and validation]
    C --> D[Versioned datasets]
    D --> E[Cloud database]
    E --> F[Application services]
    F --> G[WeChat mini app]
    F --> H[Web application]
    F --> I[Analytics dashboard]
    F --> J[AI reporting workflow]
    J --> K[Output validation]
    K --> G
    K --> H
```

## Making monthly releases verifiable

A download can succeed while returning an earlier reporting month. A file may contain valid rows while missing an entire category. A database import may partially succeed.

I introduced a staged release process.

| Stage | Verification |
|---|---|
| Source selection | Confirm reporting period and data dimensions |
| Collection | Check expected files and required fields |
| Transformation | Validate categories, field types and record structure |
| Reconciliation | Compare selected aggregates against official source values |
| Import | Check existing content and prevent duplicate writes |
| Read-back | Compare stored records with the expected dataset |
| Publication | Make the completed reporting period available to the application |

I separated the update of the available reporting periods from the underlying data import. This lets me investigate an incomplete release before users see it and choose the appropriate recovery action for a failed collection, a partial import or a source that has yet to publish.

## Preventing misleading data interpretation

An occupation can appear in multiple state preference categories. A user looking at a regional breakdown might assume that the displayed state issued an invitation.

I compared the source definitions with archived data and examined how the same information appeared at different aggregation levels.

- A state preference and an issuing authority describe different things.
- An expression of interest may be associated with multiple preferences.
- Adding regional breakdowns can double-count records.
- Historical snapshots cannot establish current policy eligibility.

The investigation showed how a technically correct import can still mislead users. I treated metric definitions, explanatory labels and reporting boundaries as part of data quality.

## Sharing functionality across platforms

The mini app and web application operate in different authentication environments. Duplicating business rules across clients would increase maintenance costs and risk inconsistent account behaviour.

I introduced a backend-for-frontend layer for the web application and maintained shared server-side business capabilities. I focused on verifying identity on the server, keeping membership information consistent, handling repeated notifications safely and preserving compatibility with existing clients.

Individual integrations followed separate release and acceptance processes.

## Adding AI-generated analysis

A model can generate persuasive explanations from incomplete statistical information. I separated data preparation, rule-based decisions and language generation.

```mermaid
flowchart LR
    A[Verified data] --> B[Business rules]
    B --> C[Structured report inputs]
    C --> D[AI generation]
    D --> E[Output checks]
    E --> F{Accepted?}
    F -->|Yes| G[Versioned report cache]
    F -->|No| H[Reject or retry]
```

The application prepares relevant facts and valid options before requesting generated analysis. Output checks prevent incomplete results from entering the report cache.

## What I learned

Collection, storage, presentation and interpretation introduce different failure modes. Checking each boundary separately helped me decide when a release was ready and when to stop. I applied the same principle to generated reports by keeping factual inputs and release decisions under application control.

**Technology** · Python, pandas, JavaScript, Node.js, CloudBase, cloud functions, REST APIs, WeChat Mini Programs

[← Back to profile](https://github.com/xinrusd)
