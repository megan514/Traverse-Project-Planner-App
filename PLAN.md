# Build Plan: Traverse Project Planner (Smartsheet-lite)

**Purpose of this document:** Complete handoff specification for Claude Code to build a self-hosted project planning tool. Written to be executed phase by phase — each phase is a working, shippable increment with acceptance criteria.

**Owner:** Megan (Traverse Global)
**Target users (day one):** Megan; schema and auth designed to be multi-user-ready so the Traverse team can be added later without migration pain.

---

## 1. Product Overview

A web-based project planning tool covering the core ~80% of Smartsheet usage: an editable task grid with hierarchy, a Gantt view with dependencies and automatic date shifting, filtering, and multiple projects. Explicitly out of scope: email automations, forms, third-party integrations, notifications (deferred to Phase 3 or never).

**Task management extension:** Trello/Asana-style boards, a task detail panel and a cross-project My Tasks view are specified in [`TASK-MANAGEMENT-PLAN.md`](TASK-MANAGEMENT-PLAN.md). They share the same `tasks` table, so a card, a grid row and a Gantt bar are the same record. Read it alongside this document.

**Guiding principles:**

1. Every phase ends with a deployable, usable app. No "big bang" integration at the end.
2. Data portability from day one — CSV/JSON export ships in Phase 1.
3. Multi-user-ready schema from day one, single-user UX until Phase 3.
4. Keep dependencies light. Prefer small, well-understood libraries over heavyweight project-management frameworks.

---

## 2. Tech Stack

| Layer | Choice | Rationale |
|---|---|---|
| Framework | Next.js 15+ (App Router, TypeScript) | Standard, well-documented, RSC where useful; runs as a Node server on Railway |
| Database & Auth | Supabase (Postgres, Auth, RLS) | Managed Postgres, built-in auth, row-level security for later multi-user |
| Styling | Tailwind CSS + shadcn/ui | Fast, consistent, accessible primitives |
| Data fetching/state | TanStack Query + Supabase JS client | Cache + optimistic updates for snappy inline editing |
| Grid | TanStack Table v8 (headless) | Full control over inline editing, hierarchy rows, keyboard nav |
| Gantt | Custom SVG rendering | Avoids heavyweight Gantt libs; full control over dependency arrows, drag interactions, styling |
| Dates | date-fns | Lightweight date math (working-day calculations) |
| CSV | papaparse | Import/export |
| Deployment | Railway (app) + Supabase cloud (DB + auth) | Existing Railway account hosts the Next.js app; Supabase free tier provides Postgres, auth, and RLS |

**Auth approach:** Supabase Auth with email magic link (no password management). Phase 1 supports one user; the schema keys everything to `auth.users` so adding teammates later is a matter of invites + RLS policy review, not migration.

---

## 3. Data Model

Run as Supabase migrations. All tables have RLS enabled from day one.

> **Also create the task-management schema additions (`TASK-MANAGEMENT-PLAN.md` §3) in the Session 1 migrations:** `profiles`, `sections`, `labels`, `task_labels`, `checklist_items`, and the new columns on `projects` and `tasks`.

```sql
-- Projects ("sheets" in Smartsheet terms)
create table projects (
  id          uuid primary key default gen_random_uuid(),
  owner_id    uuid not null references auth.users(id),
  name        text not null,
  description text,
  color       text default '#4A6FA5',
  created_at  timestamptz not null default now(),
  updated_at  timestamptz not null default now(),
  archived    boolean not null default false
);

-- Tasks (hierarchical via parent_id)
create table tasks (
  id           uuid primary key default gen_random_uuid(),
  project_id   uuid not null references projects(id) on delete cascade,
  parent_id    uuid references tasks(id) on delete cascade,
  position     double precision not null,       -- fractional ordering within siblings
  name         text not null default '',
  owner        text,                             -- free-text in Phase 1; FK to profiles in Phase 3
  status       text not null default 'not_started',
    -- enum-ish: not_started | in_progress | blocked | complete | on_hold
  start_date   date,
  end_date     date,
  duration     integer,                          -- working days; derived, stored for convenience
  percent_done integer not null default 0 check (percent_done between 0 and 100),
  notes        text,
  is_milestone boolean not null default false,   -- zero-duration diamond on Gantt
  created_at   timestamptz not null default now(),
  updated_at   timestamptz not null default now()
);
create index tasks_project_idx on tasks(project_id);
create index tasks_parent_idx on tasks(parent_id);

-- Dependencies (finish-to-start with optional lag)
create table dependencies (
  id             uuid primary key default gen_random_uuid(),
  project_id     uuid not null references projects(id) on delete cascade,
  predecessor_id uuid not null references tasks(id) on delete cascade,
  successor_id   uuid not null references tasks(id) on delete cascade,
  lag_days       integer not null default 0,
  unique (predecessor_id, successor_id),
  check (predecessor_id <> successor_id)
);

-- Saved views (filters/sort/column config) — Phase 2
create table saved_views (
  id         uuid primary key default gen_random_uuid(),
  project_id uuid not null references projects(id) on delete cascade,
  owner_id   uuid not null references auth.users(id),
  name       text not null,
  config     jsonb not null default '{}'
);
```

**RLS (Phase 1):** every table gets policies restricting all operations to rows where the project's `owner_id = auth.uid()`. Write these as a `project_member(project_id)` helper function even in Phase 1, so Phase 3 only changes the function body (owner → membership table lookup), not every policy.

**Ordering:** fractional `position` values (insert between 2.0 and 3.0 → 2.5) with a periodic rebalance. Simple, avoids reindexing whole sibling lists on every drag.

**Parent task behaviour (Smartsheet convention):** parent rows roll up from children — start = min(child starts), end = max(child ends), percent_done = duration-weighted average. Parents are not directly editable for dates/percent while they have children. Compute rollups client-side; do not store separate rollup columns.

---

## 4. Scheduling Engine (core logic — build carefully, test thoroughly)

Pure TypeScript module (`lib/scheduler.ts`), no framework dependencies, fully unit-tested. This is the highest-risk component; build and test it before wiring any Gantt UI.

Responsibilities:

1. **Duration ↔ dates:** working days only (Mon–Fri; no holiday calendar in Phase 1). Editing any two of start/end/duration derives the third.
2. **Dependency propagation:** on task date change, shift all downstream successors so each starts no earlier than predecessor end + lag (finish-to-start only in Phase 1). Topological traversal; preserve existing gaps larger than the minimum (Smartsheet-style "push, don't pull" — moving a predecessor earlier does NOT pull successors earlier).
3. **Cycle detection:** reject any dependency creation that would create a cycle; surface a clear error toast.
4. **Rollups:** compute parent aggregates as described above.

Unit tests must cover: chain propagation (A→B→C), diamond dependencies (A→B, A→C, B→D, C→D), lag handling, weekend skipping, cycle rejection, rollups with mixed-duration children, milestone (zero-duration) handling.

---

## 5. Phase 1 — Core Working Version

**Goal:** replace day-to-day Smartsheet use for one person. Everything below is in scope for Phase 1; nothing else is.

### 5.1 Features

1. **Auth:** magic-link sign-in; all data scoped to the signed-in user.
2. **Project list:** create, rename, archive, delete projects; simple card/list home page.
3. **Grid view (the heart of the app):**
   - Columns: row number, task name (with indent/hierarchy), owner, status (colored pill + dropdown), start date, end date, duration, % complete (inline editable number + thin progress bar), notes.
   - Inline editing: click-to-edit every cell; Enter commits, Esc cancels, Tab moves right.
   - Keyboard: arrow-key cell navigation; Enter on last row appends a new task.
   - Hierarchy: indent/outdent buttons (and Tab/Shift+Tab when the name cell is selected); collapse/expand parent rows; parent rows visually distinct (bold, rollup values, not date-editable).
   - Row operations: add above/below, delete (with children warning), drag-to-reorder within and across parents.
   - Optimistic updates via TanStack Query — no spinners on cell edits; rollback + toast on failure.
4. **Gantt view:**
   - Toggle between Grid and Gantt (shared left-hand task-name column in Gantt, à la Smartsheet).
   - Timescale: week and month zoom levels; today marker; weekend shading.
   - Bars colored by status; % complete as inner fill; milestones as diamonds; parent rows as summary spanner bars.
   - Dependency arrows (finish-to-start elbow connectors).
   - Interactions: drag bar to move dates, drag bar edge to resize (updates duration), drag from bar edge handle to another bar to create a dependency. All interactions run through the scheduling engine.
5. **Filtering & sorting:** filter by status and owner; text search on task name; sort by any column (hierarchy-aware: sorts within sibling groups).
6. **Export:** CSV export (flattened with an indent-level column) and JSON export (full fidelity: hierarchy + dependencies). This is the escape hatch — never let it break.

### 5.2 Acceptance criteria (Phase 1 done means)

- Create a 50-task project with 3 levels of hierarchy and 15 dependencies; edit any predecessor's dates and all successors shift correctly with weekends skipped.
- All grid edits persist and survive refresh; no data loss on rapid successive edits.
- Gantt renders that project at 60fps-ish; drag interactions feel immediate.
- Cycle creation is blocked with a clear message.
- CSV and JSON exports reimport-ably represent the full project (JSON at least).
- Deployed to Railway, DB on Supabase, sign-in works on the deployed URL.

### 5.3 Build order within Phase 1

1. Scaffold: Next.js + Supabase + auth + project CRUD + deploy pipeline (get the Railway deploy working on day one).
2. Scheduling engine + unit tests (before any grid/Gantt UI).
3. Grid view: rendering → inline editing → hierarchy → reorder → filters.
4. Gantt view: static render → dependency arrows → drag interactions.
5. Export, polish, empty states, error toasts.

---

## 6. Phase 2 — Expand As Needed

Pick items on demand; each is independent. Rough priority order:

1. **CSV import** (map columns on import; the reverse of the Phase 1 export) — likely first, to migrate existing Smartsheet data.
2. ~~**Kanban/card view** grouped by status with drag between columns.~~ Superseded by the Board view in `TASK-MANAGEMENT-PLAN.md` (Phase T1).
3. **Conditional formatting** — simple rule builder (e.g., "if end_date < today and status ≠ complete → row red").
4. **Critical path highlighting** on the Gantt (longest-path computation lives in the scheduling engine).
5. **Baselines** — snapshot start/end dates per task; render baseline ghost bars under current bars; variance column in grid.
6. **Saved views** (persist filter/sort/column config per project — table already exists).
7. **Additional dependency types** (start-to-start, finish-to-finish) if ever actually needed.
8. **Printable/PDF Gantt export** for client-facing use.

## 7. Phase 3 — Multi-user (only if it earns it)

1. `project_members` table + invite flow; swap the `project_member()` RLS helper implementation.
2. Owner column becomes a real user reference (profiles table with display names). *The `profiles` table and `tasks.assignee_id` are pulled forward to Session 1 by `TASK-MANAGEMENT-PLAN.md`; this item becomes listing project members in the assignee picker.*
3. Comments per task; simple activity log.
4. Realtime sync via Supabase Realtime subscriptions (Postgres changes → invalidate TanStack Query caches). Note: cell-level conflict handling stays last-write-wins; true concurrent editing (CRDT-style) is explicitly out of scope.

---

## 8. Project Conventions for Claude Code

- **Repo layout:** standard Next.js App Router. `lib/scheduler.ts` (pure logic), `lib/supabase/` (client + typed queries), `components/grid/`, `components/gantt/`, `app/(app)/projects/[id]/`. Task management adds `lib/tasks/rules.ts`, `components/board/`, `components/task-detail/`, `components/my-tasks/` and `app/(app)/my-tasks/`. Use `@dnd-kit` for all drag-and-drop, including grid row reorder.
- **Types:** generate Supabase types (`supabase gen types typescript`) and use them everywhere; no `any` in the scheduler or data layer.
- **Testing:** Vitest for the scheduling engine (mandatory, written alongside the engine). UI testing optional in Phase 1.
- **Migrations:** all schema changes via `supabase/migrations/`, never dashboard-only changes.
- **Commits:** small, per-feature; keep the app deployable at every commit.
- **Env vars:** `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` (client), `SUPABASE_SERVICE_ROLE_KEY` (server-only, only if needed). Never commit keys.
- **Railway deployment:** the app runs as a standard Node server (`next start`). Ensure `package.json` has proper `build` and `start` scripts and that the server binds to Railway's injected `PORT` env variable (`next start -p $PORT`). Railway auto-deploys from the connected GitHub repo's main branch; keep main deployable at all times. A `railway.json` or Nixpacks default build is fine — no Dockerfile needed unless build issues arise.

## 9. Setup Prerequisites (Megan, before first Claude Code session)

1. Create a Supabase project (free tier) at supabase.com; note the URL and anon key.
2. Create a GitHub repo (e.g., `traverse-planner`).
3. In Railway: create a new project, connect it to the GitHub repo, and add the Supabase env vars (`NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`) in the service's Variables tab. Note the generated public domain (or attach a custom one).
4. In Supabase Auth settings, add the Railway app URL to the allowed redirect URLs (required for magic-link sign-in to work on the deployed domain).
5. Point Claude Code at the repo with this document saved as `PLAN.md` in the repo root.

## 10. Suggested Claude Code Session Breakdown

| Session | Scope | Exit test |
|---|---|---|
| 1 | Scaffold, auth, project CRUD, Railway deploy (incl. `PORT` binding + redirect URL check) | Sign in on the deployed Railway URL, create/rename/delete a project |
| 2 | Scheduling engine + tests | All unit tests pass, including diamond + cycle cases |
| 3 | Grid: render + inline editing | Edit every column type; refresh; data persists |
| 4 | Grid: hierarchy + reorder + filters | Indent/outdent, collapse, drag-reorder, filter by status |
| 5 | Gantt: static render + arrows | 50-task project renders with dependencies and rollup bars |
| 6 | Gantt: drag interactions | Move/resize bars, create dependency by drag, propagation correct |
| 7 | Export + polish | CSV/JSON export round-trips; empty states; error handling |
| 8–13 | Task management (board, detail panel, My Tasks) | See `TASK-MANAGEMENT-PLAN.md` §9.1 |

Each session: start by reading `PLAN.md`, confirm scope, end with a commit + deploy.

---

## 11. Design System

**Design intent:** deliberately plain, dense, and Smartsheet-like. This is a working tool, not a brand piece. The aesthetic comes from density, alignment, and restraint — not from decoration. Claude Code must not introduce shadows, gradients, illustrations, oversized whitespace, or additional accent colours beyond what is specified here. When in doubt, choose the quieter option.

### 11.1 Colour tokens

Define these as CSS variables and map them into the Tailwind theme (`tailwind.config` `colors`). All UI colour usage must reference tokens, never ad-hoc hex values.

```
/* Neutrals */
--surface:        #FFFFFF;  /* grid, cards, panels */
--app-bg:         #F1F3F9;  /* app background, home screen, chrome */
--toolbar-bg:     #FAFBFC;  /* toolbar strip */
--grid-line:      #E4E7EC;  /* 1px cell borders */
--header-rule:    #1F3B63;  /* 2px heavy rule under grid header row */
--gutter-bg:      #F7F8FA;  /* row-number gutter */

/* Text */
--text-primary:   #1F2937;
--text-secondary: #5B6B85;  /* row numbers, metadata, timestamps */
--text-disabled:  #9AA5B5;

/* Accent (single accent colour) */
--accent:         #2F6FBA;  /* links, active tab, primary buttons, focus */
--accent-hover:   #275E9E;
--selection-bg:   #E3F0FC;  /* selected cell/row fill */
--selection-ring: #2F6FBA;  /* 2px selected-cell border */

/* Semantic (data only — never for chrome) */
--health-green:   #3BA55D;
--health-yellow:  #E7B416;
--health-red:     #CC3D3D;
--health-grey:    #B4BCC8;  /* not started / n/a */
```

Status → colour mapping: `complete` green, `in_progress` yellow-leaning-blue (use accent for the bar, yellow only for health), `blocked` red, `on_hold` grey, `not_started` grey. Health dots in the grid are 10px filled circles, no borders.

### 11.2 Typography

- **One typeface:** Inter (variable), system-ui fallback. No display face, no monospace except code-like values if ever needed.
- Scale: 13px grid cells and body (the workhorse size), 12px metadata/row numbers, 13px semibold column headers, 15px semibold panel titles, 18px semibold page/project titles. Nothing larger than 20px anywhere in the app.
- Weights: 400 body, 600 for column headers, parent task rows, and titles. Never 700+.
- Numbers in date/percent columns: `font-variant-numeric: tabular-nums`.

### 11.3 Layout & chrome

- App background `--app-bg`; content sits on white cards with 8px radius and a 1px `--grid-line` border. No drop shadows except an optional 0 1px 2px rgba(16,24,40,0.05) on cards.
- Toolbar: 44px tall, `--toolbar-bg`, icon buttons 28px square with 4px radius and grey icons (lucide, 16px, `--text-secondary`); hover state is a light grey fill, active/toggled state is `--selection-bg` with accent icon.
- Tabs (home screen, view switcher): text with 2px accent underline on the active tab, exactly like the Recents/Favorites pattern in Smartsheet's home.
- Buttons: primary = accent fill, white text, 4px radius, 32px tall, 13px semibold. Secondary = white fill, 1px grid-line border. No ghost/tertiary variants in Phase 1.
- Spacing scale: 4/8/12/16/24. Compact by default.

### 11.4 Grid view specifics

- Row height 36px; row-number gutter ~48px wide with `--gutter-bg` and `--text-secondary` numbers.
- Header row: white, 13px semibold, with a 2px `--header-rule` bottom border (the signature Smartsheet detail). Column resize handles on hover.
- Cell borders 1px `--grid-line` on all sides; selected cell gets a 2px `--selection-ring` inset border; selected row gets `--selection-bg` fill on the gutter cell.
- Hierarchy: children indent 20px per level in the task-name column; parent rows are 600 weight with a collapse caret; parent date/percent cells render slightly muted to signal they're rollups.
- Status column: plain text label (no pill) at 13px, preceded by nothing; Health column is the coloured dot. This mirrors the screenshot exactly. (If a combined column is preferred later, a muted pill is the fallback — but Phase 1 copies Smartsheet.)
- Owner column: 20px circular avatar (initials fallback) + email/name at 13px.
- Editing states: single click selects, double click or typing enters edit; the editing cell shows a white background with the accent ring.

### 11.5 Gantt view specifics

- Timeline header: two-tier (month row over day/week row), 12px `--text-secondary`, weekend columns shaded `#F7F8FA`, today line 2px accent.
- Bars: 20px tall, 3px radius, filled with the task's status colour at full saturation; inner % complete fill as a darker overlay of the same hue at ~35% width opacity treatment. Parent rows render as thin (8px) dark navy (`--header-rule`) spanner bars with end caps. Milestones: 14px rotated-square diamonds in `--header-rule`.
- Dependency arrows: 1.5px `--text-secondary` elbow connectors with a small arrowhead; highlight both arrow and connected bars in accent on hover.
- Bar labels: task name at 12px to the right of the bar when space allows.

### 11.6 Home screen

Copy the Smartsheet home pattern from the screenshot: `--app-bg` page, a single white card containing a simple table (Name / Last modified), 16px colour-coded project icons, rows separated by 1px `--grid-line`, row hover = `--gutter-bg` fill. Tabs above the card. No hero, no stats, no dashboard widgets in Phase 1.

### 11.7 Quality floor

Visible keyboard focus (accent 2px outline) on all interactive elements; respects `prefers-reduced-motion` (transitions are 100–150ms opacity/transform only, and none are load-bearing); minimum 4.5:1 contrast for all text tokens on their backgrounds; grid remains usable at 1280px width (mobile is explicitly out of scope for Phase 1).
