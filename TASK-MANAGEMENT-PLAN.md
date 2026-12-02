# Build Plan Extension: Task Management Module (Trello/Asana-lite)

**Purpose of this document:** Handoff specification for adding Trello/Asana-style task management to the Traverse Project Planner. It extends `PLAN.md` and does not replace it. Read `PLAN.md` first. Everything there (tech stack, RLS approach, design system, conventions) still applies unless this document says otherwise.

**Owner:** Megan (Traverse Global)
**Status:** Spec only. No code exists yet. The schema additions in §3 should go into the **Session 1 migrations** so they never need a later migration. The UI ships after Phase 1 (see §9).

---

## 1. Product Overview

`PLAN.md` describes a **planning** tool: grid, hierarchy, Gantt, dependencies. This module adds the **day-to-day work management** layer people use Trello or Asana for:

- **Board view:** cards in columns, drag between columns, quick add.
- **Task detail panel:** one place to see and edit everything about a task, including the description, checklist, subtasks, dependencies, labels and priority.
- **My Tasks:** a cross-project personal inbox of everything assigned to me, bucketed by due date.
- **Lightweight board projects:** a project can be "just a board" (for example, a to-do list or a content pipeline) with no Gantt or dates required.

### 1.1 The core design decision: one task, many views

There is **one `tasks` table**. A card on a board, a row in the grid and a bar on the Gantt are the **same record**, shown three ways. This is how Asana and Smartsheet work, and it is the decision everything else in this document depends on:

- No sync logic and no duplicate data. Dragging a card to "Done" sets `status = complete`, and the Gantt bar turns green.
- The scheduling engine, RLS, export and filters already cover board cards.
- A board-only project is an ordinary project whose default view is the board. Dates are optional on tasks (the schema already allows `null`).

**Rejected alternative:** a separate `cards` table for "lightweight" tasks. It is simpler at first, but every planning project would then need two-way sync between cards and tasks, and My Tasks would have to union two models. Not worth it.

### 1.2 Guiding principles (in addition to PLAN.md §1)

1. **The board is a view, not a separate app.** Anything you can do on a card, you can do from the grid row, and the reverse is also true.
2. **Quiet by default.** No automations, no notification spam, no gamification. Trello's and Asana's power-user features are out of scope unless listed here.
3. **Keyboard-first and accessible.** Every drag interaction has a keyboard equivalent.
4. **The export escape hatch covers everything.** Every new table goes into the JSON export in the same session that creates it.

---

## 2. Tech Stack Additions

| Layer | Choice | Rationale |
|---|---|---|
| Drag and drop | `@dnd-kit/core` + `@dnd-kit/sortable` | Small, headless and accessible (built-in keyboard sensor and screen-reader announcements). **Use it for grid row reorder in Phase 1 as well**, so there is one DnD library in the app. |
| Markdown (descriptions) | None in T1. Plain auto-growing textarea. | Optional later: `react-markdown` for read mode only. |

Nothing else is added. Everything else reuses the PLAN.md stack (TanStack Query optimistic updates, date-fns, shadcn/ui popovers and dialogs, lucide icons).

---

## 3. Data Model Additions

These are additive to PLAN.md §3. **Put them in the initial migrations in Session 1.** RLS is enabled on every new table, and all project-scoped tables use the existing `project_member(project_id)` helper.

```sql
-- ─── Profiles (pulled forward from PLAN.md Phase 3 item 2) ───────────────
-- My Tasks needs a real "assigned to me", so profiles arrive now.
-- In single-user mode this table has one row.
create table profiles (
  id           uuid primary key references auth.users(id) on delete cascade,
  display_name text not null,
  avatar_url   text,
  created_at   timestamptz not null default now()
);
-- Trigger on auth.users insert → create profile (display_name = email prefix)
-- and create the user's Personal project (see projects.is_personal).

-- ─── Projects: view + board config ─────────────────────────────────────
alter table projects
  add column default_view     text not null default 'grid',
    -- grid | gantt | board | list
  add column board_group_by   text not null default 'status',
    -- status | section | assignee | priority
  add column board_card_level text not null default 'leaf',
    -- leaf  = cards are tasks with no children (planning projects; phases hidden)
    -- top   = cards are top-level tasks; children are subtasks inside the card (board projects)
  add column is_personal      boolean not null default false;
    -- exactly one per user; home for unfiled My Tasks items; cannot be deleted
create unique index one_personal_project_per_user
  on projects(owner_id) where is_personal;

-- ─── Sections (Trello "lists" / Asana "sections") ───────────────────────
create table sections (
  id              uuid primary key default gen_random_uuid(),
  project_id      uuid not null references projects(id) on delete cascade,
  name            text not null,
  position        double precision not null,
  maps_to_status  text,   -- optional: dropping a card here also sets this status
  created_at      timestamptz not null default now()
);
create index sections_project_idx on sections(project_id);

-- ─── Tasks: task-management fields ──────────────────────────────────────
alter table tasks
  add column assignee_id     uuid references profiles(id) on delete set null,
    -- `owner` (free text) stays, for people who aren't app users.
    -- Display rule everywhere: assignee profile if set, else owner text.
  add column section_id      uuid references sections(id) on delete set null,
  add column board_position  double precision,
    -- fractional order within whichever board column the card is in;
    -- independent of `position` (the grid/hierarchy order)
  add column priority        text not null default 'none',
    -- none | low | medium | high
  add column completed_at    timestamptz;
    -- set/cleared by trigger when status enters/leaves 'complete'
create index tasks_assignee_idx on tasks(assignee_id) where assignee_id is not null;
create index tasks_section_idx  on tasks(section_id);

-- ─── Labels (per project, like Trello) ──────────────────────────────────
create table labels (
  id          uuid primary key default gen_random_uuid(),
  project_id  uuid not null references projects(id) on delete cascade,
  name        text not null,
  color       text not null,  -- one of the label tokens in §8.1, stored as token name
  unique (project_id, name)
);
create table task_labels (
  task_id   uuid not null references tasks(id) on delete cascade,
  label_id  uuid not null references labels(id) on delete cascade,
  primary key (task_id, label_id)
);

-- ─── Checklists (lightweight; NOT tasks; never on the Gantt) ────────────
create table checklist_items (
  id          uuid primary key default gen_random_uuid(),
  task_id     uuid not null references tasks(id) on delete cascade,
  position    double precision not null,
  text        text not null default '',
  done        boolean not null default false,
  created_at  timestamptz not null default now()
);
create index checklist_items_task_idx on checklist_items(task_id);
```

**RLS notes**

- `sections` and `labels` use `project_member(project_id)` directly.
- `task_labels` and `checklist_items` resolve the project through `tasks` (`exists (select 1 from tasks t where t.id = task_id and project_member(t.project_id))`). Wrap this in a `task_member(task_id)` helper for the same reason `project_member` exists.
- `profiles`: everyone can read their own row in Phase 1. In Phase 3, members of shared projects can also read each other's rows.
- The Personal project gets a `before delete` trigger that rejects deletion.

**Why per-project labels:** they keep RLS trivial (`project_member`) and match Trello. My Tasks filters labels **by name** across projects, which is good enough in practice.

**Why `completed_at`:** My Tasks shows "Recently completed" and hides completed items after a day. The board's "hide completed older than N days" filter also needs it. A trigger is required, because if the client set it, the grid, board and API would drift apart.

---

## 4. Behaviour Rules (shared across all views)

These live in `lib/tasks/rules.ts`: pure functions with Vitest tests, next to the scheduler.

### 4.1 Completion

- **Complete toggle** (the checkbox on cards, My Tasks rows and the detail panel) sets `status = complete` and `percent_done = 100`.
- **Reopen** sets `status = in_progress` and keeps `percent_done` unless it was 100, in which case it resets to 0.
- Setting status to `complete` in the grid behaves exactly the same way. There is one code path for both.
- Parent tasks follow PLAN.md rollup rules. A parent is shown as complete when all of its children are complete. Its checkbox is disabled while it has incomplete children, with a tooltip explaining why.

### 4.2 Which tasks are cards (`board_card_level`)

- **`leaf`** (the default for projects created from the grid): cards are tasks with no children. Each card shows a muted breadcrumb of its parent ("Phase 2 › Design"). Phases and other summary rows do not clutter the board.
- **`top`** (the default for projects created as boards, and for the Personal project): cards are top-level tasks. Their children are **subtasks**, shown inside the card as "2/5 subtasks" and listed in the detail panel, Asana-style.
- In `leaf` mode, adding the first subtask to a card turns the card into a parent. The card then leaves the board and its children appear in its place. The detail panel says this before you confirm: *"This card will become a group. Its subtasks will appear on the board instead."* In `top` mode, nothing moves.
- **Checklists** are the lighter way to break down a card. They never change the hierarchy and never appear on the Gantt or in the grid. The grid shows a "3/5" checklist indicator in the name cell.

### 4.3 Board grouping and drag semantics

A board column is a value of the `board_group_by` field. **Dropping a card in a column sets that field.** The behaviour is generic, so the four groupings share one implementation:

| Group by | Columns | Drop sets | Notes |
|---|---|---|---|
| `status` | the 5 statuses, in fixed order | `status` (with §4.1 side effects) | Default for planning projects. Columns cannot be added or renamed. |
| `section` | the project's sections + "No section" first | `section_id`; plus `status` if the section has `maps_to_status` | Default for board projects. Sections can be added, renamed, reordered and deleted (cards fall back to "No section"). |
| `assignee` | "Unassigned" + each assignee present in the project | `assignee_id` | |
| `priority` | High / Medium / Low / None | `priority` | |

- Order within a column is `board_position`, compared fractionally as with `position` in PLAN.md. Reordering a card never changes `position`, the grid's hierarchy order.
- **Board moves never change dates**, and so never invoke the scheduler. Changing a date from the board, through the detail panel or a card's due-date chip, goes through the scheduler exactly as a grid edit does.
- A new board project gets three default sections, **To do / Doing / Done**, where Done has `maps_to_status = 'complete'`. It also gets `board_group_by = 'section'` and `board_card_level = 'top'`.

### 4.4 Due dates and the scheduler

Task-management users think in **due dates**; the planner thinks in start/end/duration. The mapping is:

- **Due date = `end_date`.** The board and My Tasks show it as "Due".
- A task with only `end_date` set is a **due-date task**. It has no Gantt bar. Instead the Gantt shows a small hollow due marker (an outline of the milestone diamond in `--text-secondary`).
- **Scheduler extension:** for dependency propagation, a due-date task is treated as a 1-working-day task (`start = end`). If it is pushed as a successor, only `end_date` moves and `start_date` stays `null`.
- **New unit tests:** due-date task as successor, as predecessor, and in a diamond; and a check that board moves (status, section, assignee or priority changes) produce no scheduler output.

### 4.5 Creating tasks from the board

- **"+ Add card"** at the bottom of a column opens an inline textarea. Enter creates the card and keeps the composer open for the next one. Esc closes it. The new task gets the column's group-by value.
- Its `position` appends to the end of the top level. In `leaf` mode on a planning project, the user can then indent it under a phase in the grid. Its `board_position` appends to the end of the column.

---

## 5. Features

### 5.1 Board view (`components/board/`)

- Fourth tab in the project view switcher: **Grid | Gantt | Board | List**. The project opens in `default_view`. The last-used view is remembered per project in localStorage.
- Columns are 272px wide with a fixed width and scroll horizontally. Each column header shows the name, the card count and a "⋯" menu (rename, set maps-to-status, delete, for sections only).
- **Card contents** (only fields that are set are shown, in this order): labels (thin colour bars), name, parent breadcrumb (leaf mode), then a footer row with the due date, priority, checklist "3/5", subtask "2/5", dependency icon if blocked by an incomplete predecessor, and the assignee avatar at the far right.
- Due dates render in `--health-red` text when overdue and not complete, and in `--text-secondary` otherwise. High priority shows a `--health-red` flag icon. Medium and low show text only.
- Completed cards render at 60% opacity with the name struck through. The "Hide completed" toggle in the filter bar is on by default for board projects.
- **Interactions:** click opens the detail panel. Drag moves the card (between columns and within a column). Dragging a column header reorders sections (section grouping only). Cards have a hover checkbox for completing them.
- **Keyboard:** arrow keys move focus between cards and columns. Enter opens a card. Space toggles complete. With a card focused, **M** then an arrow key moves it to the adjacent column, using the dnd-kit keyboard sensor, which announces moves to screen readers. **N** opens "+ Add card" in the focused column.
- **Filters:** the Phase 1 filter bar (status, owner/assignee, text) plus labels, priority, due (overdue / this week / no date) and hide completed. **Filter state is shared across Grid, Gantt, Board and List for the same project**, so switching views keeps your filter.

### 5.2 List view (Asana-style list)

This is **not a new component.** It is the Phase 1 grid with a "group by section" mode: section header rows (collapsible, inline-renamable, with "+ Add task" at the end of each group), a leading complete checkbox column, and the Due, Assignee, Priority and Labels columns visible by default. It exists because board projects need a dense list without the planning columns (duration, % complete, health). Column visibility presets are a `saved_views` config (PLAN.md Phase 2 item 6), so List view and saved views ship together.

### 5.3 Task detail panel (`components/task-detail/`)

This is the single place where all of a task's fields are edited. It is shared by every view, which makes it the highest-leverage component in this module.

- A right-side drawer, 480px wide, that does not block the view underneath, so you can click another card and the panel swaps.
- It is deep-linkable with `?task=<id>` on the project route, and works from My Tasks as well. Esc closes it.
- **It opens from:** clicking a card, the hover "open" icon on a grid row, double-clicking a Gantt bar, or clicking a My Tasks row.
- **Contents, top to bottom:**
  1. Complete checkbox, task name (inline edit) and a breadcrumb (project › parent).
  2. Field grid (label column on the left): assignee, status, section, start, due, duration, % complete (leaf only), priority, labels. All fields edit inline, with the same commit/cancel semantics as grid cells.
  3. Description: the existing `notes` field, as an auto-growing textarea.
  4. Checklist: add with Enter, tick to complete, drag to reorder, and delete. Shows a "3/5" progress line.
  5. Subtasks: the child tasks, each with a checkbox, name and due date. "+ Add subtask" follows §4.2.
  6. Dependencies: "Waiting on" (predecessors) and "Blocking" (successors), with an add picker. Adding a dependency goes through scheduler cycle detection and shows the same error toast as the Gantt.
  7. Footer metadata: created, updated and completed timestamps in 12px `--text-secondary`.
  8. *(Phase T3)* Comments and activity.
- Parent tasks show rollup values as read-only, following PLAN.md rules.

### 5.4 My Tasks (`app/(app)/my-tasks/`)

- A new tab on the home screen: **Projects | My Tasks**, using the existing tab pattern (PLAN.md §11.6).
- Shows every task where `assignee_id = auth.uid()`, across all non-archived projects, as a single dense list grouped into **Overdue · Today · This week · Later · No due date**, with **Recently completed** collapsed at the bottom (completed in the last 7 days).
- **Row contents:** checkbox, name, a project chip (16px colour square and project name, which links to the project), due date and priority. Clicking a row opens the detail panel.
- **Quick add** at the top. The new task is assigned to me, filed in the **Personal project**, and due today if it was added under "Today". A project picker on the composer can file it elsewhere.
- Rows can be dragged between buckets, which changes the due date (Today = today, This week = Friday of this week, Later = Monday of next week, No due date = clear). The change goes through the scheduler.
- Filters: text search, project, label (by name) and priority.
- **Single-user note:** until Phase 3, "assigned to me" is mostly "assigned to the only user". Assigning yourself should be one click: the assignee picker lists "Me" first, and a "Assign new tasks to me by default" project setting is stored in `saved_views` config.

### 5.5 Labels and priority

- Labels are managed from the label picker ("Create label 'X'" appears when typing a name that doesn't exist) or the project settings dialog. Each label has a name and one of the 8 colour tokens in §8.1.
- Priority is a fixed 4-value field. It is not a custom field, and custom fields remain out of scope.
- Both get grid columns (hidden by default in planning projects and visible in List view), filters, and CSV/JSON export.

### 5.6 Export updates (PLAN.md §5.1 item 6)

- **CSV** adds the columns `section`, `assignee`, `priority`, `labels` (semicolon-separated), `checklist` (as "3/5", lossy by design) and `completed_at`.
- **JSON** adds `sections`, `labels`, `task_labels` and `checklist_items` arrays, plus the new task and project fields. It must still round-trip through JSON import (PLAN.md acceptance criterion).

---

## 6. Explicitly Out of Scope

These are listed so they don't creep in. Each can be reconsidered on demand.

- **Automations and rules** (Trello Butler, Asana Rules). The one exception is `maps_to_status` on sections.
- **Notifications** of any kind (email, in-app, push), including due-date reminders.
- **File attachments.** Paste links into the description. Supabase Storage can be added later.
- **Recurring tasks.**
- **Multiple assignees, followers and guests.**
- **Custom fields** beyond the fixed `priority`.
- **Portfolios, goals and workload views.**
- **Swimlanes** on the board (a second grouping axis).
- **Card cover images, stickers and other Trello decoration.** This also follows the design-system rules.
- **Mobile layouts** (consistent with PLAN.md).

---

## 7. Phasing

This module is split into three increments. Each one ships as a working, usable app.

### Phase T1: Board + detail panel (after PLAN.md Phase 1)

**Scope:** §3 schema (already in place from Session 1), §4 rules and tests, the task detail panel, the board view grouped by status and by section, sections CRUD, board DnD and keyboard support, quick add, the board-project creation flow ("New project → Plan (grid) / Board"), shared filter state, and export updates for sections.

**Acceptance criteria**

- Create a board project and it opens on a To do / Doing / Done board. Add 20 cards with quick add without touching the mouse.
- Drag a card to Done: status becomes complete, `completed_at` is set, and the grid and Gantt reflect the change after a refresh.
- Open the 50-task planning project from PLAN.md acceptance testing as a board grouped by status. Only leaf tasks appear, each with its parent breadcrumb, and no dates change when cards are moved.
- Do every card operation (open, move column, reorder, complete, add) with the keyboard only, and confirm the screen reader announces moves.
- Adding a dependency from the detail panel that would create a cycle is rejected with the same message as the Gantt.
- Board drags are optimistic. Simulate a failed write and the card snaps back and a toast appears.

### Phase T2: Personal work management

**Scope:** My Tasks and the Personal project, labels, priority, checklists, assignee and priority board groupings, List view (together with saved views), due-date tasks on the Gantt (§4.4), and full export of labels and checklists.

**Acceptance criteria**

- Tasks assigned to me across three projects appear in the correct My Tasks buckets. Dragging from "Later" to "Today" sets the due date to today. If the task has successors, they shift correctly.
- Quick add in My Tasks lands in the Personal project, assigned to me.
- The Personal project cannot be deleted, and deletion fails both in the UI and at the database trigger.
- A due-date-only task with a predecessor is pushed correctly when the predecessor moves (unit test plus a manual check).
- JSON export, then import into a fresh account, reproduces labels, checklists, sections and assignments.

### Phase T3: Collaboration (folds into PLAN.md Phase 3)

These items attach to existing Phase 3 work rather than standing alone:

- **Comments** on the detail panel (PLAN.md Phase 3 item 3), shown above the activity log in the panel footer.
- **Activity log** entries for board moves ("moved from Doing to Done").
- **Assignee picker** lists project members, and My Tasks becomes genuinely per-person.
- **Realtime:** board, My Tasks and the detail panel subscribe through Supabase Realtime (PLAN.md Phase 3 item 4). Boards are where concurrent editing is most visible, so realtime matters more here than for the grid.

---

## 8. Design System Additions (extends PLAN.md §11)

All PLAN.md §11 rules still apply: no shadows beyond the card shadow, no gradients, Inter only, and 13px as the workhorse size.

### 8.1 Label colour tokens (data only, never chrome)

Labels are the one place the app needs a categorical palette. It is muted and fixed at 8 tokens; users cannot enter arbitrary hex values.

```
--label-slate:  #5B6B85;
--label-blue:   #2F6FBA;
--label-teal:   #2B8A8A;
--label-green:  #3BA55D;
--label-yellow: #C99A06;  /* darker than health-yellow for contrast on white */
--label-orange: #D2702A;
--label-red:    #CC3D3D;
--label-purple: #7A5BB5;
```

On cards, labels render as 32×6px rounded bars. In the detail panel and the grid, they render as 20px-tall muted pills: a 12% tint background with full-colour text, at a minimum 4.5:1 contrast. Check `--label-yellow` and `--label-orange` against their tints.

### 8.2 Board

- The board background is `--app-bg`. Columns have no fill. The column header is 13px semibold with the count at 12px in `--text-secondary`.
- Cards use `--surface`, a 1px `--grid-line` border, a 6px radius and 8px/12px padding, with no shadow at rest. The card name is 13px and the footer is 12px. The gap between cards is 8px.
- When dragged, a card gets the optional card shadow (`0 1px 2px rgba(16,24,40,0.05)`) and a 2px `--selection-ring`. The drop placeholder is a dashed 1px `--grid-line` outline at the card's height. The keyboard-focused card gets the 2px accent outline (PLAN.md §11.7).
- "+ Add card" is 13px text in `--text-secondary` with a hover fill of `--gutter-bg`. It is not a button.

### 8.3 Detail panel

- `--surface`, a 1px `--grid-line` left border, no overlay scrim and no shadow.
- The panel title (task name) is 18px semibold. Field labels are 12px `--text-secondary` in a 112px label column. Field rows are 32px tall.
- The slide-in transition is 150ms transform, and is disabled under `prefers-reduced-motion`.

### 8.4 My Tasks

- Same structure as the home screen card (PLAN.md §11.6): one white card, 36px rows, 1px dividers and a `--gutter-bg` hover.
- Bucket headers are 13px semibold with a count. The "Overdue" header text uses `--health-red`.

---

## 9. Changes to PLAN.md Execution

| PLAN.md item | Change |
|---|---|
| §3 Data model / Session 1 | Include all §3 schema additions in the initial migrations, plus the profile and Personal-project trigger. |
| §5.1 Grid (row reorder) | Use `@dnd-kit` (see §2) so the board and grid share one DnD library. |
| §5.1 Filtering | Implement filter state as a per-project store that is independent of the view, so the board and List view can reuse it. |
| Phase 2 item 2 (Kanban) | **Superseded** by Phase T1. |
| Phase 2 item 6 (Saved views) | Ships with List view in Phase T2. |
| Phase 3 item 2 (Profiles) | **Pulled forward** to Session 1 (schema only). |
| Phase 3 items 3–4 | Extended by Phase T3. |
| §8 Repo layout | Add `lib/tasks/rules.ts`, `components/board/`, `components/task-detail/`, `components/my-tasks/` and `app/(app)/my-tasks/`. |

### 9.1 Suggested Claude Code session breakdown (continues PLAN.md §10)

| Session | Scope | Exit test |
|---|---|---|
| 8 | `lib/tasks/rules.ts` + tests; scheduler due-date extension + tests | All rule and scheduler tests pass, including the due-date diamond |
| 9 | Task detail panel (all fields except checklist and labels), opened from grid and Gantt | Edit every field from the panel; the grid updates live; cycle rejection works |
| 10 | Board view: render, group by status/section, sections CRUD, board-project creation | A new board project opens on To do / Doing / Done; leaf mode is correct on the 50-task project |
| 11 | Board DnD, keyboard support, quick add, shared filters, export of sections | T1 acceptance criteria pass |
| 12 | Labels, priority, checklists, assignee/priority grouping | Label, prioritise and check off items from the board and the panel; they survive refresh and export |
| 13 | My Tasks, Personal project, due-date drag, List view + saved views | T2 acceptance criteria pass |

Each session: read `PLAN.md` **and** this document, confirm scope, and end with a commit and a deploy.

---

## 10. Open Questions for Megan

The defaults are chosen so that building can start without answers. Change any of them before Session 1 if you disagree.

1. **Board card level for planning projects.** The default is `leaf`, so cards are the actual work items and phases are hidden. The alternative is `top`, where cards are phases and the work sits inside them as subtasks.
2. **Personal project.** The default is an auto-created, undeletable Personal project for unfiled tasks. The alternative is to require every task to belong to a project you pick.
3. **Labels scope.** The default is per project, like Trello. The alternative is one shared label set across all your projects, like Asana tags. That makes My Tasks filtering exact, but needs an extra RLS helper in Phase 3.
4. **Reopen behaviour.** The default sets reopened tasks to `in_progress`. Some teams prefer `not_started`.
