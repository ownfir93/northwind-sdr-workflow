# CRM AI Context Layer

A runnable GTM engineering reference implementation for turning CRM events into grounded, quality-checked sales outreach.

**By [Josh Buchanan](https://gtmjosh.com)** · [Read the architecture guide](https://gtmjosh.com/guides/crm-ai-context-layer) · [Explore the interactive demo](https://gtmjosh.com/guides/crm-ai-context-layer/demo/workflow)

## The problem

A CRM event tells you *when* to act, but rarely provides the context needed to decide *what* to do or say. This demo makes the context layer explicit: reusable business knowledge, deterministic record hygiene, account research, orchestration, drafting and quality evaluation are separate concerns.

The result is a rep-facing **AI Next Email** field written back to a CRM-shaped PostgreSQL database. The demo does **not** automatically send email.

## Architecture

```mermaid
flowchart TD
    A["CRM event or scheduled job"] --> B{"Existing contact?"}
    B -- Yes --> E["Research / enrich"]
    B -- No --> C["Ingest lead"]
    C --> D["Hygiene and reconciliation"]
    D --> E
    E --> F["Account research gate"]
    F --> G["Build structured AI context"]
    G --> H["Draft next email"]
    H --> I["Quality evaluation"]
    I --> J["CRM writeback / review outcome"]
    J --> K["Run analytics"]
```

The React Flow visualization exposes individual workflow steps, prompts, and outputs. Next.js API routes call Anthropic directly; no separate n8n instance is required.

| Layer | Responsibility |
| --- | --- |
| `context/` | Reusable business context: ICP, messaging, field glossary, enrichment policy and source rules |
| `coordination/` | Triggers, hygiene policy, handoffs and QA rubric |
| `execution/` | Ordered skills and model prompts |
| `memory/` | Committed account-research fallbacks |
| `lib/llm.ts` | Model invocation and deterministic demo fallback |
| `prisma/schema.prisma` | CRM-shaped entities, reconciliation and workflow run data |

## What the demo demonstrates

- CRM event-driven workflows for existing contacts and newly discovered leads
- Deterministic exact matching and fuzzy reconciliation, with explicit review outcomes
- Account research and reusable context construction before generation
- Grounded email drafting and a separate QA stage
- Record-level writeback rather than automated sending
- Workflow observability, including run timing, QA outcomes, ingestion and duplicate handling

**Stack:** Next.js · React · TypeScript · PostgreSQL · Prisma · React Flow · Anthropic.

## Try it

1. Open the workflow page.
2. Choose **Opp stage changed** and select a Pipeline lead.
3. Run the workflow.
4. Inspect **03 Build Context**, **04 Draft**, and **05 QA** to see the individual prompts and outputs.
5. Use **Try It** to upload demo leads or run the seeded Clay batch, and **Analytics** to inspect run outcomes.

## Run locally

A PostgreSQL database is required. A model API key is optional.

```bash
npm install
cp .env.example .env
# Set DATABASE_URL to a local/demo PostgreSQL database.
npm run db:migrate
npm run db:seed
npm run dev
```

Open [http://localhost:3000/guides/crm-ai-context-layer/demo/workflow](http://localhost:3000/guides/crm-ai-context-layer/demo/workflow).

The Next.js app uses a fixed base path so the deployed demo can be proxied under the GTMJosh guide. Keep the configured base path when running locally.

### Environment variables

```env
DATABASE_URL=""
ANTHROPIC_API_KEY=""
ANTHROPIC_KEY=""

# Optional model overrides
ANTHROPIC_CONTEXT_MODEL=""
ANTHROPIC_DRAFT_MODEL=""
```

Without an Anthropic key, the app uses deterministic fallback drafts and committed account-research fallbacks. Use synthetic records in the demo rather than uploading confidential customer information.

## Scope

This is a reference implementation, not a production CRM or a live enrichment integration. The database models CRM-shaped records and the demo uses seeded and uploaded lead data. Production deployment would require separately validated provider connections, access controls, monitoring, and human review policies.

The repository accompanies the [CRM AI context layer guide on GTMJosh](https://gtmjosh.com/guides/crm-ai-context-layer).
