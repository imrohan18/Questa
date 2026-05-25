# FormForge — Product Requirements Document (PRD)

**Version:** 1.0 — MVP  
**Status:** Draft  
**Author:** Project Admin  
**Last Updated:** 2026-05-25

---

## Table of Contents

1. [Overview](#1-overview)
2. [Problem Statement](#2-problem-statement)
3. [Goals & Non-Goals](#3-goals--non-goals)
4. [Target Users](#4-target-users)
5. [Differentiators](#5-differentiators)
6. [System Architecture](#6-system-architecture)
7. [Repository Structure](#7-repository-structure)
8. [Feature Specifications](#8-feature-specifications)
   - 8.1 Form Builder (UI)
   - 8.2 Conditional & Branching Logic
   - 8.3 Response Storage
   - 8.4 Analytics Dashboard
   - 8.5 Embed & SDK
   - 8.6 Webhooks & Integrations
   - 8.7 Self-Hosting & DevOps
9. [Data Models](#9-data-models)
10. [API Reference](#10-api-reference)
11. [Plugin System](#11-plugin-system)
12. [Tech Stack Summary](#12-tech-stack-summary)
13. [MVP Roadmap & Milestones](#13-mvp-roadmap--milestones)
14. [Open Source Contribution Guide](#14-open-source-contribution-guide)
15. [Security & Privacy](#15-security--privacy)
16. [Out of Scope (v1)](#16-out-of-scope-v1)

---

## 1. Overview

**FormForge** is a fully open-source, self-hosted form and survey builder designed for developers and product teams who need deep customization, real analytics, and a clean developer experience — without paying $50+/month for Typeform or being locked into vendor infrastructure.

It is TypeScript-first, plugin-extensible, and ships with a time-series-native analytics backend from day one.

### Elevator Pitch

> "Typeform UX + open-source freedom + ClickHouse analytics depth + a clean React SDK."

---

## 2. Problem Statement

### Pain with existing tools

| Tool | Problem |
|------|---------|
| Typeform | Expensive ($50+/mo), closed data, no self-hosting |
| Google Forms | No conditional logic depth, no analytics API |
| Tally / Formbricks | Limited branching logic, shallow analytics |
| SurveyJS | Dev-heavy setup, no hosted analytics layer |

### Core gaps FormForge fills

- Existing tools show "completion rate" but cannot answer: *"At which question do most users abandon, and why?"*
- Conditional logic in all competitors stops at show/hide — no expression-based rules or group-level branching.
- No open-source tool ships a React SDK (`@formforge/react`) with TypeScript schema-first forms.
- Self-hosting options in competitors are Docker wrappers of SaaS code — no clean open architecture.

---

## 3. Goals & Non-Goals

### Goals (v1 MVP)

- Ship a visual drag-and-drop builder with 15+ field types.
- Support expression-based conditional logic with a visual rule editor.
- Store responses in a time-series-friendly backend (ClickHouse or TimescaleDB).
- Deliver an analytics dashboard with per-question metrics, funnel view, and drop-off heatmaps.
- Provide an embeddable `<script>` widget and a `@formforge/react` SDK.
- Ship with Docker Compose for one-command self-hosting.
- Design a plugin system so contributors can add field types, export formats, and analytics modules independently.

### Non-Goals (v1)

- Payment collection inside forms (Stripe integration — v2).
- AI-generated form suggestions (v2).
- Native mobile apps (v2).
- Real-time collaborative editing (v2).
- White-label or multi-tenant SaaS hosting (v2).

---

## 4. Target Users

### Primary: Developer / Technical PM

- Needs to embed forms in their own Next.js or React app.
- Wants TypeScript schemas, clean API, and webhook output.
- Comfortable with Docker for self-hosting.

### Secondary: Non-technical team member (via hosted instance)

- Uses the visual builder in a browser.
- Wants to see response analytics without writing SQL.
- Shares forms via public URL.

### Tertiary: Open source contributor

- Wants to add a new field type (e.g., signature pad, date range picker).
- Wants to contribute a new export format (e.g., Airtable, Notion).
- Clear plugin contracts are critical to enable contribution without touching core code.

---

## 5. Differentiators

### A. Best-in-class drag-and-drop UX

- Built with `dnd-kit` — handles accessibility and complex nested drag operations out of the box.
- "Blocks" UI: drag entire question groups (sections), not just individual fields.
- Undo/redo stack via Zustand middleware (up to 50 history states).
- Real-time form preview pane (live rendering as you build).
- Component-oriented field library with 15+ field types (see section 8.1).

### B. Advanced conditional and branching logic

- Expression-based rules using a safe expression evaluator (`expr-eval`):
  - Example: `score > 10 && age < 30`
- Branch-on-group: jump entire sections based on cumulative answer logic.
- Visual rule editor: no raw JSON editing for end users. A low-code UI renders conditions as "If [field] [operator] [value] → [action]" rows.

### C. Deep response analytics

- Time-series-native backend (ClickHouse preferred, TimescaleDB alternative).
- Per-question metrics: median time on question, drop-off rate, answer distribution.
- Drop-off heatmap: visual overlay on form preview showing where users abandon.
- Funnel view: step-by-step conversion for multi-step forms.
- A/B variant comparison: run two form versions, compare completion rates.
- Export: CSV, JSON, Parquet (for data warehouse pipelines).

### D. Developer-first SDK and API

- `@formforge/react` — React component SDK with full TypeScript support.
- JSON Schema-based form definition (portable, version-controllable).
- Backend-driven forms: serve a schema from your API, FormForge renders it.
- REST + tRPC API for programmatic form management.

---

## 6. System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                          │
│                                                              │
│  ┌──────────────────┐   ┌─────────────────────────────────┐ │
│  │  Builder App      │   │  Responder (embedded / public)  │ │
│  │  React + Vite    │   │  @formforge/react SDK           │ │
│  │  Zustand + dnd-kit│  │  <script> embed widget          │ │
│  └────────┬─────────┘   └────────────┬────────────────────┘ │
└───────────┼──────────────────────────┼──────────────────────┘
            │ tRPC / REST              │ REST
┌───────────▼──────────────────────────▼──────────────────────┐
│                        API LAYER                             │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Node.js + Fastify  (TypeScript)                     │   │
│  │  tRPC router + REST endpoints                        │   │
│  │  Auth: NextAuth / JWT                                │   │
│  │  Plugin registry                                     │   │
│  └────────┬────────────────────┬─────────────────────┬─┘   │
└───────────┼────────────────────┼─────────────────────┼──────┘
            │                    │                     │
┌───────────▼──┐    ┌────────────▼──────┐   ┌─────────▼─────┐
│  MongoDB      │    │  ClickHouse        │   │  Redis         │
│  Form schemas │    │  Response events   │   │  Session cache │
│  User data    │    │  Analytics queries │   │  BullMQ queue  │
│  Settings     │    │                   │   │               │
└───────────────┘    └───────────────────┘   └───────────────┘
```

### Key architectural decisions

- **MongoDB for form schemas** — forms are document-shaped (nested fields, logic trees). MongoDB's flexible schema handles field type evolution without migrations.
- **ClickHouse for responses** — every form submission is an event. ClickHouse handles time-series aggregation (time-per-question, funnel analytics) orders of magnitude faster than PostgreSQL for analytical queries.
- **Redis + BullMQ for async jobs** — webhook delivery, export generation, and analytics pre-computation run as background jobs.
- **tRPC for builder ↔ API** — end-to-end type safety between the React builder and Node.js API without writing separate TypeScript types.

---

## 7. Repository Structure

```
formforge/
├── apps/
│   ├── web/                    # Builder + dashboard (React + Vite)
│   │   ├── src/
│   │   │   ├── builder/        # Drag-and-drop builder UI
│   │   │   ├── analytics/      # Analytics dashboard pages
│   │   │   ├── auth/           # Login / signup pages
│   │   │   └── shared/         # Shared components, hooks, utils
│   │   └── vite.config.ts
│   │
│   └── api/                    # Backend (Node.js + Fastify)
│       ├── src/
│       │   ├── router/         # tRPC routers
│       │   ├── routes/         # REST endpoints (embed, webhooks)
│       │   ├── services/       # Business logic
│       │   ├── db/             # MongoDB + ClickHouse clients
│       │   ├── plugins/        # Plugin registry & loader
│       │   └── jobs/           # BullMQ job definitions
│       └── tsconfig.json
│
├── packages/
│   ├── react/                  # @formforge/react SDK
│   │   ├── src/
│   │   │   ├── components/     # Form, Field, Step components
│   │   │   ├── hooks/          # useForm, useField, useSubmit
│   │   │   └── types/          # Shared TypeScript types
│   │   └── package.json
│   │
│   ├── schema/                 # @formforge/schema — JSON Schema definitions
│   │   ├── src/
│   │   │   ├── form.schema.ts  # FormSchema, FieldSchema, LogicSchema
│   │   │   └── validators.ts   # Zod validators for all schemas
│   │   └── package.json
│   │
│   └── embed/                  # Embeddable <script> widget
│       ├── src/
│       │   └── embed.ts        # Self-contained widget loader
│       └── rollup.config.ts
│
├── plugins/
│   ├── field-signature/        # Example field plugin
│   ├── field-date-range/       # Example field plugin
│   ├── export-airtable/        # Example export plugin
│   └── analytics-segment/     # Example analytics plugin
│
├── infra/
│   ├── docker-compose.yml      # Full stack local setup
│   ├── docker-compose.prod.yml # Production variant
│   ├── Dockerfile.api
│   ├── Dockerfile.web
│   └── clickhouse/
│       └── init.sql            # ClickHouse schema
│
├── docs/
│   ├── getting-started.md
│   ├── plugin-authoring.md
│   ├── api-reference.md
│   └── schema-reference.md
│
├── .github/
│   ├── CONTRIBUTING.md
│   ├── CODE_OF_CONDUCT.md
│   ├── ISSUE_TEMPLATE/
│   └── workflows/
│       ├── ci.yml
│       └── release.yml
│
├── pnpm-workspace.yaml
├── turbo.json
└── README.md
```

---

## 8. Feature Specifications

### 8.1 Form Builder (UI)

**Location:** `apps/web/src/builder/`

#### Field types (15+ in v1)

| Category | Fields |
|----------|--------|
| Text | Short text, Long text, Email, URL, Phone |
| Choice | Single choice (radio), Multiple choice (checkbox), Dropdown, Ranking |
| Scale | Rating (1–10), Opinion scale, NPS |
| Media | File upload, Image choice |
| Date/Time | Date picker, Time picker |
| Structure | Section header, Page break, Statement (no input) |

#### Builder canvas

- Left panel: Field library (draggable field type tiles).
- Center: Canvas (form outline, drag-to-reorder, click-to-edit).
- Right panel: Field settings (label, placeholder, validation, logic).
- Top bar: Form settings, preview toggle, publish button.

#### Undo/redo

- Zustand `temporal` middleware tracks all canvas state mutations.
- Keyboard shortcuts: `Cmd+Z` / `Cmd+Shift+Z`.
- Up to 50 undo steps persisted in-session.

#### Real-time preview

- Splits canvas into builder + preview pane (toggle or side-by-side).
- Preview renders the live `@formforge/react` SDK in an iframe.
- Preview reacts to every field change within 200ms.

#### Blocks (question groups)

- Fields can be grouped into a "Block" — a draggable section with a title.
- Entire blocks can be dragged, duplicated, or collapsed.
- Logic can target an entire block (jump to block, hide block).

#### Acceptance criteria

- Drag a field from library to canvas in under 300ms (no jank on 60fps).
- Undo reverses the last state within one interaction.
- Preview renders correct field type for all 15+ types.
- Section drag reorders all child fields together.

---

### 8.2 Conditional & Branching Logic

**Location:** `packages/schema/src/form.schema.ts` + `apps/web/src/builder/logic/`

#### Logic types

| Type | Description |
|------|-------------|
| Show/hide field | Show or hide a field based on a prior answer |
| Jump to field | Skip ahead to a specific field |
| Jump to section | Skip an entire section (block) |
| Expression rule | Evaluate a mathematical/logical expression across multiple answers |
| End form | Terminate the form early with a custom message |

#### Expression engine

- Uses `expr-eval` (safe, sandboxed — no `eval()`).
- Fields referenced by their `fieldId` as variables.
- Example expressions:
  - `score > 10`
  - `age >= 18 && country == "US"`
  - `q1 + q2 + q3 > 15`
- Expressions validated on save — invalid expressions are flagged inline.

#### Visual rule editor

Each field in the builder has a "Logic" tab in the right panel. The editor renders rules as structured rows:

```
IF  [field selector ▼]  [operator ▼]  [value input]
THEN  [action ▼]  [target selector ▼]

+ Add condition    AND / OR toggle
```

- No raw JSON exposed to end users.
- "Advanced mode" toggle shows the raw logic JSON for power users / contributors.

#### Logic schema (JSON)

```json
{
  "rules": [
    {
      "id": "rule_01",
      "conditions": [
        { "fieldId": "q_score", "operator": "gt", "value": 10 }
      ],
      "conditionOperator": "AND",
      "action": { "type": "jump_to_field", "targetId": "q_followup" }
    }
  ]
}
```

#### Acceptance criteria

- Expression rules evaluate correctly for all operators: `eq`, `neq`, `gt`, `lt`, `gte`, `lte`, `contains`, `not_contains`.
- Visual rule editor saves correctly to JSON schema.
- Invalid expressions show an inline error before the form can be published.
- Jump logic skips fields correctly in the live form renderer.

---

### 8.3 Response Storage

**Location:** `apps/api/src/db/`

#### MongoDB — form schemas and metadata

Collections:

- `forms` — form schema documents (JSON schema + logic + settings).
- `users` — user accounts.
- `workspaces` — team namespaces.
- `webhooks` — webhook endpoint configs per form.

#### ClickHouse — response events

Every field answer is stored as an individual event row. This enables per-question analytics without denormalization.

```sql
CREATE TABLE response_events (
  form_id        String,
  response_id    String,
  session_id     String,
  field_id       String,
  field_type     String,
  value          String,         -- JSON-encoded answer value
  time_on_field  UInt32,         -- milliseconds spent on this field
  sequence       UInt16,         -- order within the response
  variant_id     Nullable(String), -- for A/B experiments
  submitted_at   DateTime64(3),
  user_agent     String,
  country        LowCardinality(String)
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(submitted_at)
ORDER BY (form_id, submitted_at, response_id);
```

A `responses` summary table is also maintained for fast completion-rate queries.

#### Export formats

| Format | v1 |
|--------|----|
| CSV | Yes |
| JSON | Yes |
| Parquet | Yes |
| XLSX | No (v2) |
| Airtable push | Plugin |

Exports are generated as background jobs via BullMQ and delivered via download link.

---

### 8.4 Analytics Dashboard

**Location:** `apps/web/src/analytics/`

#### Views

**Overview tab**

- Total responses (all time, last 30d, last 7d).
- Completion rate % with trend sparkline.
- Avg. time to complete.
- Device breakdown (mobile vs desktop).

**Per-question tab**

- Renders each question with its answer distribution (bar chart for choice, histogram for scale).
- Median time spent on this question (seconds).
- Drop-off rate at this question — % of sessions that abandoned here.
- Drop-off heatmap overlay: visual form preview with color intensity mapped to abandonment rate.

**Funnel tab**

- Step-by-step conversion for multi-step forms.
- Shows absolute count and % conversion at each step.
- Identifies the single biggest drop-off step automatically.

**Responses tab**

- Table of individual responses (paginated, searchable).
- Click any row to expand the full response.
- Filter by date range, field value, device type.

**A/B Experiments tab**

- Create a variant by duplicating a form and changing one element.
- Run traffic split (default 50/50).
- Dashboard shows completion rate, avg. time, and statistical significance indicator (basic z-score test).

#### Analytics query layer

All dashboard queries run against ClickHouse. Query results are cached in Redis with a 5-minute TTL to avoid re-running expensive aggregations on every page load.

---

### 8.5 Embed & SDK

#### `@formforge/react` SDK

**Location:** `packages/react/`

```tsx
import { FormForge } from '@formforge/react';

export default function Page() {
  return (
    <FormForge
      formId="form_abc123"
      apiUrl="https://your-formforge.com"
      onSubmit={(response) => console.log(response)}
      theme={{ primaryColor: '#6366f1' }}
    />
  );
}
```

Props:

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `formId` | `string` | Yes | Form identifier |
| `apiUrl` | `string` | Yes | Your FormForge instance URL |
| `onSubmit` | `(r: Response) => void` | No | Callback on submission |
| `onStepChange` | `(step: number) => void` | No | Callback on page change |
| `theme` | `ThemeConfig` | No | Colour/font overrides |
| `prefill` | `Record<string, unknown>` | No | Pre-fill field values |

#### Backend-driven forms (schema-first)

Your API serves a form schema. FormForge renders it:

```tsx
// Fetch schema from your own API, pass directly
<FormForge schema={myDynamicSchema} onSubmit={handleSubmit} />
```

This allows server-side personalisation (e.g., different questions per user segment) without publishing multiple forms.

#### `<script>` embed widget

**Location:** `packages/embed/`

```html
<div id="ff-form" data-form-id="form_abc123"></div>
<script src="https://your-formforge.com/embed.js" async></script>
```

- Self-contained bundle (~40 KB gzipped target).
- Renders into any `div` on any page (no React required on host page).
- Supports same `theme` and `prefill` options via `data-*` attributes.

---

### 8.6 Webhooks & Integrations

**Location:** `apps/api/src/routes/webhooks/`

#### Outbound webhooks

- Configurable per form: POST to any URL on each submission.
- Payload: full response JSON.
- Retry policy: 3 attempts with exponential backoff (via BullMQ).
- Webhook logs: last 50 delivery attempts visible in dashboard.

#### Zapier / Make connectors

- v1: expose a "Catch Hook" compatible endpoint — users paste it into Zapier's webhook trigger.
- v2: native Zapier app with triggers and actions.

#### Planned native integrations (plugin system, v2+)

- Google Sheets
- Notion
- Airtable
- Slack notifications
- HubSpot CRM

---

### 8.7 Self-Hosting & DevOps

#### Docker Compose (local + production)

`docker-compose.yml` brings up:

- `web` — Vite builder/dashboard app
- `api` — Node.js Fastify API
- `mongo` — MongoDB 7
- `clickhouse` — ClickHouse 24
- `redis` — Redis 7
- `worker` — BullMQ worker process

```bash
# One-command start
docker compose up -d

# With environment config
cp .env.example .env
docker compose up -d
```

#### Environment variables (`.env.example`)

```env
# App
NODE_ENV=production
APP_URL=https://your-formforge.com
JWT_SECRET=change_me

# MongoDB
MONGO_URI=mongodb://mongo:27017/formforge

# ClickHouse
CLICKHOUSE_HOST=clickhouse
CLICKHOUSE_DB=formforge
CLICKHOUSE_USER=default
CLICKHOUSE_PASSWORD=

# Redis
REDIS_URL=redis://redis:6379

# Email (optional, for auth)
SMTP_HOST=
SMTP_PORT=587
SMTP_USER=
SMTP_PASS=
```

#### One-click deploy targets

- **Railway:** `railway.json` config included in repo.
- **Render:** `render.yaml` config included.
- Both deploy web + api services; external MongoDB Atlas + ClickHouse Cloud recommended for production data.

---

## 9. Data Models

### FormSchema (MongoDB)

```typescript
interface FormSchema {
  _id: string;                   // form_abc123
  workspaceId: string;
  createdBy: string;             // userId
  title: string;
  description?: string;
  fields: FieldSchema[];
  logic: LogicSchema;
  settings: FormSettings;
  theme: ThemeConfig;
  status: 'draft' | 'published' | 'archived';
  variants?: VariantConfig[];    // A/B experiments
  createdAt: Date;
  updatedAt: Date;
}

interface FieldSchema {
  id: string;                    // q_01
  type: FieldType;               // 'short_text' | 'multiple_choice' | ...
  label: string;
  description?: string;
  required: boolean;
  validations?: ValidationRule[];
  options?: ChoiceOption[];      // for choice fields
  properties: Record<string, unknown>; // field-type-specific config
  groupId?: string;              // if inside a block/section
}

interface LogicSchema {
  rules: LogicRule[];
}

interface LogicRule {
  id: string;
  conditions: Condition[];
  conditionOperator: 'AND' | 'OR';
  action: LogicAction;
}
```

### ResponseEvent (ClickHouse)

See section 8.3 — ClickHouse DDL above.

---

## 10. API Reference

### Authentication

All API requests require a Bearer JWT token in the `Authorization` header, except public form submission endpoints.

### Core endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/forms` | Create a new form |
| `GET` | `/api/forms/:id` | Get form schema |
| `PUT` | `/api/forms/:id` | Update form schema |
| `DELETE` | `/api/forms/:id` | Archive a form |
| `GET` | `/api/forms/:id/public` | Get published schema (no auth — for embed) |
| `POST` | `/api/forms/:id/responses` | Submit a response (no auth) |
| `GET` | `/api/forms/:id/responses` | List responses (paginated) |
| `GET` | `/api/forms/:id/analytics/overview` | Overview metrics |
| `GET` | `/api/forms/:id/analytics/questions` | Per-question metrics |
| `GET` | `/api/forms/:id/analytics/funnel` | Funnel view data |
| `POST` | `/api/forms/:id/export` | Queue a CSV/JSON/Parquet export |
| `GET` | `/api/exports/:jobId` | Poll export job status |
| `POST` | `/api/webhooks` | Register a webhook |
| `GET` | `/api/webhooks/:id/logs` | Webhook delivery logs |

### tRPC router (builder ↔ API)

Used internally by the builder app. Not part of the public API surface, but documented in `docs/api-reference.md` for contributors.

---

## 11. Plugin System

**Location:** `apps/api/src/plugins/` + `plugins/` (repo root)

FormForge uses a plugin registry pattern. Plugins are npm packages that export a manifest and implementation conforming to one of the plugin contracts.

### Plugin types

| Type | Contract | What it adds |
|------|----------|--------------|
| `field` | `FieldPlugin` | New field type (builder tile + renderer) |
| `export` | `ExportPlugin` | New export format |
| `analytics` | `AnalyticsPlugin` | New analytics view or metric |
| `integration` | `IntegrationPlugin` | New webhook destination with UI |

### Field plugin contract

```typescript
interface FieldPlugin {
  type: string;                  // unique identifier, e.g. 'signature'
  displayName: string;
  icon: string;                  // Tabler icon name
  category: FieldCategory;
  BuilderComponent: React.FC<BuilderFieldProps>;
  RendererComponent: React.FC<RendererFieldProps>;
  defaultSchema: Partial<FieldSchema>;
  validate?: (value: unknown, rules: ValidationRule[]) => string | null;
}
```

### Registering a plugin

```typescript
// apps/api/src/plugins/registry.ts
import { signaturePlugin } from '@formforge/plugin-signature';

pluginRegistry.register(signaturePlugin);
```

Plugins are loaded at API startup. The builder fetches the plugin manifest at boot and renders plugin fields alongside built-in ones.

---

## 12. Tech Stack Summary

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Builder UI | React 18 + Vite | Fast dev experience, ecosystem |
| State management | Zustand + temporal middleware | Lightweight, undo/redo built-in |
| Drag and drop | dnd-kit | Accessible, composable, performant |
| Styling | Tailwind CSS + shadcn/ui | Consistent, contributor-friendly |
| API framework | Fastify + tRPC | High performance, end-to-end types |
| ORM / query | Mongoose (MongoDB) + clickhouse-client | Schema flexibility + analytics speed |
| Background jobs | BullMQ + Redis | Reliable, observable queue |
| Form schema | Zod | Runtime validation + TypeScript inference |
| Expression eval | expr-eval | Safe (no eval), supports custom variables |
| Monorepo tooling | pnpm workspaces + Turborepo | Fast incremental builds |
| Testing | Vitest (unit) + Playwright (e2e) | Modern, fast |
| CI/CD | GitHub Actions | Free for open source |
| Containers | Docker + Docker Compose | Self-hosting portability |

---

## 13. MVP Roadmap & Milestones

### Phase 1 — Foundation (Weeks 1–3)

- [ ] Monorepo setup (pnpm + Turborepo).
- [ ] MongoDB + ClickHouse + Redis Docker Compose stack.
- [ ] Auth (JWT + email/password, GitHub OAuth).
- [ ] `@formforge/schema` package with Zod validators.
- [ ] Basic form CRUD API (create, read, update, delete).
- [ ] Basic builder UI shell (canvas, no drag yet).

### Phase 2 — Builder (Weeks 4–6)

- [ ] dnd-kit canvas integration.
- [ ] All 15+ field types (builder tiles + settings panel).
- [ ] Undo/redo via Zustand temporal.
- [ ] Real-time preview pane.
- [ ] Block/section grouping.
- [ ] Publish form → generate public URL.

### Phase 3 — Logic & Responses (Weeks 7–9)

- [ ] Conditional logic engine (show/hide, jump).
- [ ] Expression-based rules with visual rule editor.
- [ ] Response submission endpoint.
- [ ] ClickHouse event ingestion pipeline.
- [ ] Basic responses table in dashboard.
- [ ] CSV export.

### Phase 4 — Analytics (Weeks 10–12)

- [ ] Overview analytics dashboard.
- [ ] Per-question metrics (time on field, drop-off).
- [ ] Drop-off heatmap overlay.
- [ ] Funnel view for multi-step forms.
- [ ] Redis-cached query layer.

### Phase 5 — Embed & SDK (Weeks 13–14)

- [ ] `@formforge/react` SDK (npm publish).
- [ ] `<script>` embed widget.
- [ ] Webhook outbound delivery + BullMQ retry.
- [ ] Webhook logs dashboard.

### Phase 6 — Ship & Polish (Weeks 15–16)

- [ ] Docker Compose production config.
- [ ] Railway + Render deploy configs.
- [ ] Plugin system foundation (field plugin contract).
- [ ] Two example plugins: `field-signature`, `export-airtable`.
- [ ] Full docs site (getting-started, schema reference, plugin authoring).
- [ ] GitHub Actions CI (lint, typecheck, unit tests, e2e tests).
- [ ] `v1.0.0` release + Product Hunt launch.

---

## 14. Open Source Contribution Guide

### Good first issues

Label these in GitHub Issues for new contributors:

- Add a new field type (follow `FieldPlugin` contract).
- Add a missing operator to the expression rule editor.
- Improve keyboard accessibility in the builder canvas.
- Write a Playwright e2e test for form submission flow.
- Add dark mode to the analytics dashboard.
- Write documentation for a specific API endpoint.

### Contribution areas by skill

| Skill | Where to contribute |
|-------|-------------------|
| React / UI | `apps/web/src/builder/` |
| Node.js / API | `apps/api/src/` |
| Analytics / SQL | ClickHouse queries in `apps/api/src/services/analytics/` |
| Browser extensions | `plugins/embed-chrome-ext/` (v2) |
| DevOps / Docker | `infra/` |
| Documentation | `docs/` |
| Plugin authoring | `plugins/` (any new plugin) |

### Branch naming convention

```
feat/builder-undo-redo
fix/clickhouse-connection-timeout
docs/plugin-authoring-guide
plugin/field-signature
```

### Commit convention

Follows Conventional Commits: `feat:`, `fix:`, `docs:`, `chore:`, `test:`.

---

## 15. Security & Privacy

- All form responses are stored in the user's own self-hosted infrastructure. No data leaves their server.
- Form public endpoints are rate-limited (100 submissions/IP/hour default, configurable).
- File uploads are scanned for MIME type and capped at 10 MB per file (configurable).
- JWT tokens expire in 7 days; refresh tokens in 30 days.
- MongoDB + ClickHouse credentials are never logged or exposed in error responses.
- GDPR: response data can be deleted per-respondent via API (right to erasure endpoint).

---

## 16. Out of Scope (v1)

These are explicitly deferred to v2 or later:

- Payment collection in forms (Stripe).
- AI-assisted form generation from a prompt.
- Real-time collaborative editing (multiple admins building simultaneously).
- Native iOS / Android apps.
- White-label / multi-tenant SaaS hosting mode.
- Native Zapier / Make app (v1 uses generic webhook; native app in v2).
- Video/audio response fields.
- Form versioning and rollback.

---

*FormForge PRD v1.0 — maintained at `docs/PRD.md` in the repository.*
