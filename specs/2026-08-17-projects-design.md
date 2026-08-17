# Project Hub — Design

Date: 2026-08-17
Status: Approved (pending implementation plan)

## Problem

OpenCode treats a "project" as a git worktree: identity is derived from the repo
hash and there is no way to have a named, standalone project (e.g. "School",
"Coding Ideas"). Sessions group by project implicitly via `session.projectID`,
but there is no Projects hub UI, no per-project persistent memory, no per-project
instructions, skills, or files. The result: no place for project-scoped memory
that "stays in that project unless explicitly referenced elsewhere."

The goal is a Claude/ChatGPT-projects-style feature: named projects as
first-class containers, each with a shared memory access point that sessions in
that project read and update, their own instructions and skills, and their own
files/media — surfaced in a professional Projects UI themed to OpenCode.

## Goals

1. Named projects: allow standalone (folderless) projects and first-class
   `name`/`description`/`starred` metadata, alongside existing worktree projects.
2. Per-project persistent memory: an auto-loaded, writable, low-bloat memory that
   every session in a project shares and updates (the "one access point").
3. Per-project custom instructions (`prompt.md`) and per-project skills.
4. A Projects hub UI in the TUI (themed to OpenCode, not a pixel copy of any
   mockup) that lists projects, groups sessions under them, and manages them.
5. Hybrid session→project resolution: auto-detect from working directory plus a
   manual override to move a session into/out of any project.
6. Per-project files/media storage that feeds the existing attachment pipeline.

## Non-goals (v1)

- No cloud / server-side projects or sharing.
- No import/export of projects or memories.
- No per-project themes.
- No multi-user.
- No thumbnail generation or media dedupe (hardening, later).

## Architecture Overview

- `schema`: extend `Project.Info` + Storage with `kind`, `description`,
  `starred`; keep `worktree` optional for standalone projects.
- `core`: new `project/memory` SystemContext source mirroring
  `instruction-context.ts`; a session-end persistence hook; project-scoped skills
  registration; project-directory bindings for auto-detection.
- `opencode`: extend project list/aggregates so the hub can show sessions count +
  last-updated per project; extend `session.list` scoping.
- `tui`: new `projects` route, grid + dialogs, all styles via `useTheme()`.

## Data Model

Today (`packages/schema/src/project.ts`):

```ts
Info = { id, worktree, vcs?, name?, icon?, commands?, time, sandboxes[] }
```

Changes:

- `worktree` becomes `optional`. A standalone project has no worktree.
- Add `kind: "repo" | "standalone"`.
- Add `description?: string`, `starred?: boolean`.
- `ProjectID` for standalone projects is a fresh ULID (brand unchanged). Repo
  projects keep the existing git-derived ID resolution
  (`packages/core/src/project.ts:110-122`).
- SQLite migration (`packages/core/src/database` + `data-migration.sql.ts`):
  - `project` table: make `worktree` nullable, add `kind`, `description`,
    `starred` columns (or a `meta` JSON column per existing `session` pattern).
  - `project_directory` table already maps `(project_id, directory)` — reuse it
    to bind a folder to a standalone project for cwd auto-detection.

## Project Memory

New SystemContext source keyed `project/memory` in `packages/core/src/system-context`
mirroring `instruction-context.ts:40-74`. When a session's project is resolved,
the source loads that project's memory files and merges them into the system
prompt (before skill/reference guidance). No project → empty baseline.

Per-project store, under the existing data-dir pattern (cf. `snapshot/{id}`):

```
~/.local/share/opencode/projects/<projectID>/
  context.md   # auto-loaded; fixed-size rolling summary; always tight
  notes.md     # knowledge; loaded on demand, not auto-injected
  prompt.md    # optional per-project custom instructions
  skills/      # per-project skills
  files/       # per-project files/media
```

### Session-end persistence

A core lifecycle hook (fires at session end / compaction boundary) asks the model
to distill 1-3 lines of durable state and merges them into `context.md` as a
rolling summary. Caps: keep context.md under a fixed budget (e.g. ~512 tokens of
buffer); if exceeded, summarize-and-replace oldest entries. Notes.md grows
unbounded but is never auto-injected.

Global memory files (`~/.opencode/*.md` via `instructions` config) remain fully
reachable. Project memory is additive and takes priority within that project's
sessions.

## Instructions & Skills Per Project

- `prompt.md` is merged by the `project/memory` source directly after AGENTS.md
  resolution; global rules still apply on top (existing precedence kept).
- Project skills: when a session runs in a project that has `skills/`, register
  that directory in the skill-path resolution alongside configured
  `skills.paths`. Drop when session ends.

## Session → Project Resolution

1. Directory matches a project binding (`project_directory`), or resolves to a
   repo project via the existing `projects.resolve` → autodetect.
2. Otherwise reuse existing behavior (old repo-hash / `ID.global`).
3. Manual override: extend `DialogMoveSession` (already groups by project
   directories) to move a session to any standalone or repo project.

## Projects Hub UI (TUI)

- New route variant `projects` (`tui/src/context/route.tsx`), rendered in the
  route `Switch/Match` in `app.tsx`; command-palette entry + keybind alongside
  the existing `session.list` pattern.
- **Projects grid**: cards with name, optional description, "updated Xh ago",
  session count, and a star toggle; `Starred` group first, then `All projects`;
  search box; sort by Last updated / Name / Sessions. Backed by the project list
  API extended with the new fields + aggregates.
- **New/Edit project**: dialog (name, optional description, starred, optional
  folder binding for autodetect).
- **Project detail**: sessions in the project (`session.list({scope:"project"})`),
  open/resume session, view project memory/notes/prompt/skills/files.
- **Theme**: exclusively `useTheme()` tokens (e.g. `theme.accent`, borders,
  backgrounds). No hard-coded palette.

## Files / Media Per Project

- Store: `~/.local/share/opencode/projects/<id>/files/`.
- Add-file dialog: copy files in, or register paths.
- Consumption: reuse the existing attachment pipeline (`tui local-attachment.ts`,
  `core/image.ts` normalize → media parts). Project files surface in the prompt's
  file/attachment picker when the active session's project is set.

## Build Order

1. Schema: `kind`/`description`/`starred`, optional worktree, ULID standalone IDs.
2. DB migration + project store (`opencode` package) + aggregates.
3. `project/memory` SystemContext source + `context.md`/`notes.md`/`prompt.md`.
4. Session-end persistence hook.
5. Project-scoped skills registration.
6. Projects route + grid + dialogs + session move/bind.
7. Files/media store + picker.
8. Full verification (below).

## Verification

- Per package dir only (never repo root): `bun typecheck`, `bun lint`,
  `bun test` from `packages/opencode` (and any package whose dirs change).
- Add schema contract tests for the new `Project` fields (optional-omission,
  no accidental `Schema.Any`).
- Manual: create standalone + repo project, bind a folder, autodetect + move a
  session, confirm memory auto-loads and persists across sessions, confirm
  theme-consistent UI.