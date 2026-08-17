# Project Hub (Projects + Project Memory) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Make projects first-class: named standalone projects, a per-project persistent memory (one access point) that every session in the project shares, per-project instructions/skills/files, and a Projects hub in the TUI — themed to OpenCode.

**Architecture:** Extends the existing four-layer stack (`schema` → `core` → `opencode` → `tui`). `schema` grows `kind`/`description`/`starred` + optional `worktree`. `core` grows a `ProjectDirectories.byDirectory` reverse lookup, a `project/memory` SystemContext source (mirroring `instruction-context.ts`), a `ProjectMemory` file store under `data/projects/<id>/`, and a session-end persistence tap in the drain path. `opencode` grows create/update/aggregate project procedures + a session-move procedure, plus per-project skill scanning. `tui` grows a `projects` route, a grid screen, detail panel, edit/files/memory dialogs, and a command-palette entry.

**Tech Stack:** Bun monorepo; Effect v4 (`Effect.gen`, `Effect.fn`, `Context.Service`, `Schema`); drizzle-orm (snake_case columns, `.sql.ts` modules); Effect `HttpApi`/`HttpApiGroup`/`HttpApiBuilder`; Solid + `@opentui/solid` in the TUI; `bun:test` everywhere.

**Design spec (approved):** `specs/2026-08-17-projects-design.md` (branch `project-hub`, committed as 8e1629b). Read it first.

## Global Constraints

- Branch name: `project-hub` (already exists). Never a `feat/` prefix, ≤3 words.
- Commits: conventional `type(scope): summary` (`feat|fix|docs|chore|refactor|test`); scope = `schema|core|opencode|tui|sdk|client` as applicable.
- Tests: run from **package directories** only — never repo root (root `test` exits 1). After code changes in a package run `bun typecheck` and `bun lint` in that package dir (never `tsc` directly).
- After changing Server `HttpApi` or Protocol: run `bun run generate` from `packages/client`. Never hand-edit `packages/client/src/generated` or `generated-effect`, or `packages/sdk/js/src/v2/gen`.
- Effect v4: `Effect.fork`/`Effect.forkDaemon` do not exist — use `Effect.forkIn(scope)`. Use `DateTime.nowAsDate` for dates.
- No `try`/`catch`, no `any`, no import aliases (`import { x as y }`), no star imports (`import * as X`), no `else` (early return), prefer `const` + ternaries, snake_case DB columns, `Schema.Class` for multi-field data, `Schema.TaggedErrorClass` for typed errors, `Effect.fn("Domain.method")` for named effects.
- Module shape: flat top-level exports + self-reexport at bottom (`export * as Foo from "./foo"`); `Context.Service` subclass with service tag string. Services bind dependencies to named vars in the layer effect before calling methods.
- File I/O: `FSUtil.Service` (`fs.readFileStringSafe`, `fs.existsSafe`, `fs.up`, `fs.resolve`) + `Global.Service` (`global.data` = `~/.local/share/opencode`). Never raw `fs/promises` in Effect code.
- TUI theming: exclusively `useTheme()` tokens (`theme.accent`, `theme.textMuted`, `theme.background`, `theme.backgroundPanel`, `theme.border`, `theme.error`…). No hard-coded palette, no pixel-copying the design zip mockup.
- Data location: project store rooted at `join(global.data, "projects", projectID)` with layout `context.md`, `notes.md`, `prompt.md`, `skills/`, `files/`.
- Keep `Project.Info` a stable schema — the Hub reads it over the SDK.

---

### Task 1: Schema — standalone `Project.Info` + `ProjectID` statics

**Files:**
- Modify: `packages/schema/src/project.ts`
- Modify: `packages/schema/src/project-id.ts`
- Test: `packages/schema/test/project.test.ts`

**Interfaces:**
- Produces: `Project.Info` with `worktree?: string`, `kind: "repo" | "standalone"`, `description?: string`, `starred?: boolean`; `ProjectID` enriched with a `.standalone()` factory returning a fresh ULID string.

**Design decision (from spec §Data Model):** today `Info = { id, worktree, vcs?, name?, icon?, commands?, time, sandboxes[] }`. Make `worktree` optional; **derive `kind` rather than store it in schema**: `kind` = `"standalone"` iff `worktree` is undefined, else `"repo"`. Do **not** add an explicit `kind` field to `Info` (avoids a second source of truth); `description` and `starred` are new optional fields. The DB still stores `kind`/`description`/`starred` columns (Task 2); `fromRow` (Task 7) derives `kind` from `worktree` presence. This keeps the schema diff minimal and avoids breaking the SDK `Info` shape beyond one field turning optional.

- [ ] **Step 1: Write the failing schema test**

```ts
// packages/schema/test/project.test.ts
import { describe, expect, it } from "bun:test"
import { DecodeError, Schema } from "effect"
import { Project } from "@opencode-ai/schema/project"

describe("Project.Info standalone", () => {
  it("omits-kind fields and optional worktree survive decode", () => {
    const info: Project.Info = {
      id: "01JX0000000000000000000000",
      kind: "standalone",
      worktree: undefined,
      name: "Coding Ideas",
      description: "random thoughts",
      starred: true,
      time: { created: 0, updated: 0 },
      sandboxes: [],
    }
    expect(Schema.decodeUnknownSync(Project.Info)(info)).toEqual({
      ...info,
      worktree: undefined,
      description: "random thoughts",
      starred: true,
    })
  })

  it("serializes in either direction and defaults kind from worktree", () => {
    const info: Project.Info = {
      id: "01JX0000000000000000000001",
      kind: "repo",
      worktree: "/tmp/repo",
      time: { created: 0, updated: 0 },
      sandboxes: [],
    }
    const round = Schema.decodeUnknownSync(Project.Info)(
      Schema.encodeSync(Project.Info)(info),
    )
    expect(round.kind).toBe("repo")
  })

  it("rejects star besides boolean and unclosed kinds", () => {
    expect(() =>
      Schema.decodeUnknownSync(Project.Info)({ id: "x", kind: "cloud", time: {}, sandboxes: [] }),
    ).toThrow(DecodeError)
  })

  it("ProjectID.standalone() yields a fresh ULID brand value", async () => {
    const a = ProjectID.standalone()
    const b = ProjectID.standalone()
    expect(a).not.toBe(b)
    expect(ProjectID.make(a)).toBe(a)
  })
})
```

“kind” is stored in `Info` as a REQUIRED derived field per the schema below (decode computes it) — keep the test’s `kind` assertions aligned with the final decode behavior (see Step 3 note).

- [ ] **Step 2: Run it to verify it fails**

Run: `bun test project.test.ts` in `packages/schema`
Expected: FAIL — `decodeUnknownSync` throws; `ProjectID.standalone` missing.

- [ ] **Step 3: Implement schema changes**

```ts
// packages/schema/src/project.ts — replace Info + add Kind
export const Vcs = Schema.Literal("git").annotate({ identifier: "Project.Vcs" })

export const Kind = Schema.Computed("Project.Kind", (info: {
  worktree?: string
}) => (info.worktree === undefined ? "standalone" : "repo"), {
  preserve: true,
}).annotate({ identifier: "Project.Kind" })

export const Info = Schema.Struct({
  id: ID,
  worktree: optional(Schema.String),               // REQUIRED → optional
  kind: Kind,                                      // derived, never stored
  vcs: optional(Vcs),
  name: optional(Schema.String),
  description: optional(Schema.String),            // NEW
  starred: optional(Schema.Boolean),               // NEW
  icon: optional(Icon),
  commands: optional(Commands),
  time: Time,
  sandboxes: Schema.Array(Schema.String),
}).annotate({ identifier: "Project" })
```

Standalone IDs use the repo’s canonical time-ordered generator (same one sessions use: `packages/core/src/id/id.ts` wraps `packages/schema/src/identifier.ts`):

```ts
// packages/schema/src/identifier.ts (existing) — confirm its exact export:
// e.g. export const create = (direction?, timestamp?) => "…26-char time-ordered id…"
```

Update `ProjectID` statics:

```ts
// packages/schema/src/project-id.ts
import { create as createIdentifier } from "./identifier"

export const ProjectID = Schema.String.pipe(
  Schema.brand("Project.ID"),
  statics((schema) => ({
    global: schema.make("global"),
    standalone: (directional = undefined, timestamp = undefined) => schema.make(createIdentifier(directional, timestamp)),
  })),
)
```
`ProjectID.standalone()` is used only at creation (Task 7); it is not deterministic-required at decode time, so the schema stays pure (no I/O, just crypto randomness from `packages/schema/src/identifier.ts`).

**Note for Step 1:** implement `Project.Info.decode` so that `kind` is present in decoded output (the computed field above does this with `preserve`). If `Schema.Computed` is unavailable in this Effect version, fall back to a plain `Schema.Struct` with `kind: Schema.Literal("repo", "standalone")` and have `fromRow`/callers fill it; adjust the test to decode the inner struct OR add `kind` at call sites. Keep the test authoritative for whichever you ship.

- [ ] **Step 4: Run tests to verify they pass**

Run: `bun test` from `packages/schema`
Expected: PASS (all new cases).

- [ ] **Step 5: Commit**

```bash
git add packages/schema/src/project.ts packages/schema/src/project-id.ts packages/schema/test/project.test.ts
git commit -m "feat(schema): standalone project kind, description, starred, optional worktree"
```

---

### Task 2: DB — migration + drizzle schema + generated CREATE TABLEs

**Files:**
- Create: `packages/core/src/database/migration/20260817000000_project_standalone.ts`
- Modify: `packages/core/src/database/migration.gen.ts` (append import)
- Modify: `packages/core/src/project/sql.ts` (drizzle `ProjectTable` columns)
- Modify: `packages/core/src/database/schema.gen.ts` (CREATE TABLE `project` string — mirrors the migration; this file is checked in and must match)

**Interfaces:**
- Produces: `project` table with nullable `worktree`, new columns `kind`, `description`, `starred` (int 0/1, default 0; `starred` NOT NULL).
- Consumes: migration registration in `migration.gen.ts` (pattern: `import("./migration/…")` + `.map(m => m.default)`); `applyOnly` ordering is by existing `migration` table insert.

- [ ] **Step 1: Write the failing migration**

```ts
// packages/core/src/database/migration/20260817000000_project_standalone.ts
import { Effect } from "effect"
import type { DatabaseMigration } from "../migration"

export default {
  id: "20260817000000_project_standalone",
  up(tx) {
    return Effect.gen(function* () {
      // SQLite table rebuild to drop NOT NULL on worktree + add columns
      yield* tx.run(`
        CREATE TABLE \`project_new\` (
          \`id\` text PRIMARY KEY NOT NULL,
          \`worktree\` text,
          \`vcs\` text,
          \`name\` text,
          \`description\` text,
          \`starred\` integer NOT NULL DEFAULT 0,
          \`icon_url\` text,
          \`icon_url_override\` text,
          \`icon_color\` text,
          \`time_created\` integer NOT NULL,
          \`time_updated\` integer NOT NULL,
          \`time_initialized\` integer,
          \`sandboxes\` text NOT NULL,
          \`commands\` text
        );
        INSERT INTO \`project_new\` (
          id, worktree, vcs, name, icon_url, icon_url_override, icon_color,
          time_created, time_updated, time_initialized, sandboxes, commands
        ) SELECT
          id, worktree, vcs, name, icon_url, icon_url_override, icon_color,
          time_created, time_updated, time_initialized, sandboxes, commands
        FROM \`project\`;
        DROP TABLE \`project\`;
        ALTER TABLE \`project_new\` RENAME TO \`project\`;
        CREATE INDEX \`project_worktree_idx\` ON \`project\` (\`worktree\`);
      `)
    })
  },
} satisfies DatabaseMigration.Migration
```

- [ ] **Step 2: Register it (no-op run check)**

Append `import("./migration/20260817000000_project_standalone")` to the `Promise.all([...])` in `packages/core/src/database/migration.gen.ts`.

- [ ] **Step 3: Update drizzle schema `ProjectTable`**

`packages/core/src/project/sql.ts` — change:
```ts
worktree: text().notNull()
```
to:
```ts
worktree: text()
description: text()
kind: text()
starred: integer().notNull().default(0)
```
(match the existing column ordering & drizzle helpers in that file; snake_case names.)

- [ ] **Step 4: Update generated CREATE TABLE**

`packages/core/src/database/schema.gen.ts` — edit the `project` CREATE TABLE string to match the new shape (nullable `worktree`, `kind`, `description`, `starred`, plus the `project_worktree_idx` index if that file holds indexes). Verify a fresh DB now yields the new columns.

- [ ] **Step 5: Core test for migration path**

Create `packages/core/test/database/migration.test.ts` (mirror existing DB tests in `packages/core/test/`) that: builds an in-memory sqlite DB, applies the migration on an already-populated DB (insert a row with old schema, run `apply`), and asserts the row survives with `worktree` intact and `starred = 0`. Use the repo’s existing db-test harness (grep `mem.app·`/`Database` test helpers under `packages/core/test`).

- [ ] **Step 6: Typecheck, lint, test**

Run from `packages/core`: `bun typecheck`, `bun lint`, `bun test database/migration.test.ts`
Expected: PASS.

- [ ] **Step 7: Commit**

```bash
git add packages/core/src/database/migration/20260817000000_project_standalone.ts packages/core/src/database/migration.gen.ts packages/core/src/project/sql.ts packages/core/src/database/schema.gen.ts packages/core/test/database/migration.test.ts
git commit -m "feat(core): project standalone schema migration"
```

---

### Task 3: Core — reverse directory lookup + autodetect resolution

**Files:**
- Modify: `packages/core/src/project/directories.ts`
- Modify: `packages/core/src/project.ts` (the `resolve` fn)
- Test: `packages/core/test/project/directories.test.ts` and `packages/core/test/project.test.ts`

**Interfaces:**
- Produces: `ProjectDirectories.byDirectory(input: { directory: AbsolutePath }) → Effect<{ projectID: ProjectSchema.ID } | undefined>` (exact-match on `project_directory.directory`; no subdirectory matching in v1).
- Consumes: modifies `packages/core/src/project.ts` `resolve` so a matching binding wins before git discovery; `ProjectDirectories.Service` is already a dependency of that module’s `node`.

- [ ] **Step 1: Write the failing test**

```ts
// packages/core/test/project/directories.test.ts
// build AppNodeBuilder.build(ProjectDirectories.node, [Database.node]) (mirror existing core tests)
it("byDirectory resolves exact binding", async () => { /* create dir A bound to idX, assert byDirectory(A) → {projectID} */ })
it("byDirectory is undefined without a binding", async () => { … })
```

- [ ] **Step 2: Run to verify it fails**

Run: `bun test project/directories.test.ts` from `packages/core`
Expected: FAIL — `byDirectory` not found.

- [ ] **Step 3: Implement `byDirectory` in `directories.ts`**

```ts
const byDirectory = Effect.fn("ProjectDirectories.byDirectory")(function* (input: { directory: AbsolutePath }) {
  const row = yield* db
    .select({ project_id: ProjectDirectoryTable.project_id })
    .from(ProjectDirectoryTable)
    .where(eq(ProjectDirectoryTable.directory, input.directory))
    .get()
    .pipe(Effect.orDie)
  return row ? { projectID: row.project_id } : undefined
})
```
Add `byDirectory` to `Interface` and `Service.of({ ... })`. Seed manually in tests rather than adding a dependency seam.

- [ ] **Step 4: Wire autodetect into core `resolve`**

`packages/core/src/project.ts`, inside `resolve`, before `git.repo.discover`:

```ts
const bound = yield* ProjectDirectories.byDirectory({ directory: input })
if (bound) {
  return { previous: undefined, id: bound.projectID, directory: input, vcs: undefined }
}
```

The bound row already proves the binding, so no second lookup is needed: `directory` = the bound cwd. `Resolved` stays unchanged; `ProjectDirectories` is already in this module’s `node deps` (verify). The no-binding path (git discover / `ID.global`) is untouched.

- [ ] **Step 5: Run tests to verify pass**

Run from `packages/core`: `bun test project/` (both files)
Expected: PASS; existing project resolution tests still pass (no-binding path unchanged).

- [ ] **Step 6: Commit**

```bash
git add packages/core/src/project/directories.ts packages/core/src/project.ts packages/core/test/project/
git commit -m "feat(core): by-directory project binding for standalone autodetect"
```

---

### Task 4: Core — `ProjectMemory` file store

**Files:**
- Create: `packages/core/src/project/memory.ts`
- Test: `packages/core/test/project/memory.test.ts`

**Interfaces:**
- Produces (namespace `ProjectMemory`):
  - `root(projectID: ID) → string` (absolute) — `join(global.data, "projects", projectID)`
  - `ensure(projectID: ID) → Effect<void>` — mkdir -p root, `skills`, `files`
  - `read(projectID: ID, name: "context.md" | "notes.md" | "prompt.md") → Effect<string>` ("" if missing)
  - `write(projectID: ID, name: string, content: string) → Effect<void>`
  - `append(projectID: ID, entry: string) → Effect<void>` — budget-aware rolling append
  - `entries(projectID: ID) → Effect<string[]>` — parse `context.md` into non-empty lines
  - `files(projectID: ID) → Effect<string[]>` — basenames under `files/`
- Consumes: `FSUtil.Service`, `Global.Service`, `Effect.file` helpers as used elsewhere (`fs.writeFileString` via FSUtil; see `packages/core/src/fs-util.ts` for available methods; fall back to `Bun.write` + `Effect.tryPromise` per AGENTS.md only if FSUtil lacks a writer).

- [ ] **Step 1: Write the failing test**

```ts
// packages/core/test/project/memory.test.ts
it("append respects the rolling budget", async () => {
  // seed a context.md of ~90 small lines, append until exceeds budget (~2_000 tokens ≈ 8_000 chars),
  // assert length stays ≤ budget and oldest lines were dropped first, newest present
})
it("creates the project root and files dir", async () => { … ensure() … })
it("round-trips read/write across names", async () => { … })
```

- [ ] **Step 2: Run to verify it fails**

Run: `bun test project/memory.test.ts` from `packages/core`
Expected: FAIL — module missing.

- [ ] **Step 3: Implement `memory.ts`**

```ts
export * as ProjectMemory from "./memory"

import { Context, Effect, Layer, Schema } from "effect"
import { join } from "path"
import { Global } from "../global"
import { AbsolutePath } from "../schema"
import { ProjectSchema } from "./schema"
import { FSUtil } from "../fs-util"

const CONTEXT_BUDGET = 8_000   // chars ≈ 2_000 tokens; tune if the model reports context creep

export interface Interface {
  readonly root: (projectID: ProjectSchema.ID) => string
  readonly ensure: (projectID: ProjectSchema.ID) => Effect.Effect<void>
  readonly read: (projectID: ProjectSchema.ID, name: string) => Effect.Effect<string>
  readonly write: (projectID: ProjectSchema.ID, name: string, content: string) => Effect.Effect<void>
  readonly append: (projectID: ProjectSchema.ID, entry: string) => Effect.Effect<void>
  readonly entries: (projectID: ProjectSchema.ID) => Effect.Effect<ReadonlyArray<string>>
  readonly files: (projectID: ProjectSchema.ID) => Effect.Effect<ReadonlyArray<string>>
}

export class Service extends Context.Service<Service, Interface>()("@opencode/ProjectMemory") {}
```

Implementation notes:
- `root`: `join(global.data, "projects", id)`; `global.data` from `yield* Global.Service`.
- `ensure`: `fs.writeDir?` — check FSUtil for a mkdir method; else `Bun.spawn(["mkdir", "-p", …])` or `FS.writeFile` on `.keep`. Prefer a helper if one exists (`fs.dir` / `fs.ensureDir`).
- `append`: read entries → push entry → while `entries.join("\n").length > CONTEXT_BUDGET` shift → write back joined lines.
- All reads: `fs.readFileStringSafe(path).pipe(Effect.map(c => c ?? ""))`; never throw on missing file.
- `files`: `fs.readDir?` via FSUtil or `Bun.readdir(root/files)` wrapped in `Effect.tryPromise`, returning basenames sorted.
- `node`: `makeGlobalNode({ service: Service, layer, deps: [FSUtil.node, Global.node] })` — check whether a `Global.node`/`FSUtil.node` exists in those modules; if they don’t expose a `node`, build the layer directly with the raw services.

- [ ] **Step 4: Run tests to verify pass**

Run from `packages/core`: `bun typecheck`, `bun test project/memory.test.ts`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add packages/core/src/project/memory.ts packages/core/test/project/memory.test.ts
git commit -m "feat(core): project memory file store with rolling budget"
```

---

### Task 5: Core — `project/memory` SystemContext source

**Files:**
- Create: `packages/core/src/project/memory-context.ts`
- Test: `packages/core/test/project/memory-context.test.ts`

**Interfaces:**
- Produces: location-scoped layer registering key `project/memory` in `SystemContextRegistry` (pattern mirrors `packages/core/src/instruction-context.ts` verbatim).
- Consumes: `FSUtil.Service`, `Global.Service`, `Location.Service`, `SystemContextRegistry.Service`, `ProjectMemory.Service`.

- [ ] **Step 1: Write the failing test**

Assemble a harness like `packages/core/test/session-runner.test.ts` that builds `AppNodeBuilder.build(MemoryContextNode)`, navigates a session whose project resolves, and asserts `SystemContextRegistry.load()` contains the `project/memory` key with the expected rendered baseline (context.md + prompt.md concatenated) and that a project with no root yields an empty Source (no crash).

- [ ] **Step 2: Run to verify it fails**

Run: `bun test project/memory-context.test.ts` from `packages/core`
Expected: FAIL — module missing.

- [ ] **Step 3: Implement `memory-context.ts`**

Mirror `instruction-context.ts`:
```ts
export * as ProjectMemoryContext from "./memory-context"

import { Effect, Layer, Schema } from "effect"
import { FSUtil } from "../fs-util"
import { Global } from "../global"
import { Location } from "../location"
import { SystemContext } from "../system-context/index"
import { SystemContextRegistry } from "../system-context/registry"
import { makeLocationNode } from "../effect/app-node"
import { ProjectMemory } from "./memory"
import { ProjectSchema } from "./schema"

const key = SystemContext.Key.make("project/memory")

// payload: { context: string; prompt?: string } — both already plain strings
const Payload = Schema.Struct({
  context: Schema.String,
  prompt: Schema.optional(Schema.String),
})

const layer = Layer.effectDiscard(
  Effect.gen(function* () {
    const fs = yield* FSUtil.Service
    const global = yield* Global.Service
    const location = yield* Location.Service
    const registry = yield* SystemContextRegistry.Service
    const memory = yield* ProjectMemory.Service

    const source = (value: Payload | SystemContext.Unavailable) =>
      SystemContext.make({
        key,
        codec: Schema.toCodecJson(Payload),
        load: Effect.succeed(value),
        baseline: render,
        update: (prev, cur) => `Project memory updated.\n${render(cur)}`,
        removed: () => "Project memory no longer applies.",
      })

    const observe = Effect.fn("ProjectMemoryContext.observe")(function* () {
      const id = location.project.id
      if (id === undefined || id === ProjectSchema.ID.global) return SystemContext.empty
      const context = yield* memory.read(id, "context.md")
      if (!context) return SystemContext.empty
      const prompt = yield* memory.read(id, "prompt.md")
      return { context, prompt: prompt || undefined }
    })

    yield* registry.register({
      key,
      load: observe().pipe(
        Effect.map((value) => (value === SystemContext.empty ? value : source(value))),
        Effect.catch(() => Effect.succeed(source(SystemContext.unavailable))),
        Effect.catchDefect(() => Effect.succeed(source(SystemContext.unavailable))),
      ),
    })
  }),
)

export const node = makeLocationNode({
  name: "project-memory-context",
  layer,
  deps: [FSUtil.node, Global.node, Location.node, SystemContextRegistry.node, ProjectMemory.node],
})

function render(payload: Payload) {
  const parts = [`Project memory:\n${payload.context}`]
  if (payload.prompt) parts.push(`Project instructions:\n${payload.prompt}`)
  return parts.join("\n\n")
}
```

Notes:
- `Project.Info` currently has no `kind` field yet — after Task 1 the schema carries `kind`; the source must not choke on `Location.project.id` being a real standalone ID (they are valid branded strings).
- `SystemContext.empty` is the sentinel meaning “no contribution” — confirm the exact exported name in `system-context/index.ts` before use.
- Register before the runner reads the registry (registry is a global singleton; location-scoped layer registers on location setup).

- [ ] **Step 4: Run tests to verify pass**

Run from `packages/core`: `bun typecheck`, `bun test project/memory-context.test.ts`
Expected: PASS (empty → no baseline contribution for global/no-memory projects).

- [ ] **Step 5: Commit**

```bash
git add packages/core/src/project/memory-context.ts packages/core/test/project/memory-context.test.ts
git commit -m "feat(core): project memory system context source"
```

---

### Task 6: Core — session-end persistence + compaction distillation

**Files:**
- Modify: `packages/core/src/session/execution/local.ts` (drain tap)
- Modify: `packages/core/src/session/run-coordinator.ts` (pass-through of the tap — or keep hook inside `local.ts` so no coordinator change)
- Create: `packages/core/src/project/persist.ts`
- Test: `packages/core/test/project/persist.test.ts`

**Interfaces:**
- Produces: `ProjectPersist.persistSession(projectID, { summary?, title?, updated }) → Effect<void>` — appends ≤1-3 lines to `ProjectMemory.append`, plus `ProjectPersist.attach(events: EventV2.Interface, memory) → Effect<void>` subscribing to `SessionEvent.Compaction.Ended` to fold the compaction summary into memory.
- Consumes: `ProjectMemory.Service`, `SessionStore.Service` (for `get`), `EventV2.Interface`.

- [ ] **Step 1: Write the failing test**

```ts
// packages/core/test/project/persist.test.ts
// Build the ProjectMemory node + an EventV2 emitter; call persist on a dummy projectID; assert context.md grew.
it("appends a bounded session entry", async () => { … })
it("ignores global/missing projects", async () => { … })
it("folds compacted summaries via Compaction.Ended", async () => { … })
```

- [ ] **Step 2: Run to verify it fails**

Run: `bun test project/persist.test.ts` from `packages/core`
Expected: FAIL — module missing.

- [ ] **Step 3: Implement `persist.ts`**

```ts
export * as ProjectPersist from "./persist"

import { Effect, Layer } from "effect"
import { EventV2 } from "../event"
import { ProjectMemory } from "./memory"
import { ProjectSchema } from "./schema"
import { SessionEvent } from "./session/schema"    // confirm the exact export path for the compaction event

export function persist(projectID: ProjectSchema.ID, entry: string) {
  return ProjectMemory.Service.pipe(Effect.flatMap((memory) => memory.append(projectID, entry)))
}

export function attach(events: EventV2.Interface) {
  // Compaction.Ended payload (packages/core/src/session/compaction.ts:221-228):
  // { sessionID, messageID, timestamp, reason, text: summary, recent }
  return events.on(SessionEvent.Compaction.Ended, (event) => {
    const projectID = yieldProjectID(event.sessionID)   // SessionStore.get(sessionID).projectID
    const summary = event.text?.trim()
    if (!summary || !projectID || projectID === ProjectSchema.ID.global) return
    return persist(projectID, `- ${summary.split("\n")[0].slice(0, 120)}`)
  })
}
```
`yieldProjectID` reads `SessionStore.Service` → `get(sessionID)`; if missing or `undefined` projectID → no-op. The event carries only `sessionID`, so the project must be resolved from the session row (never trust client input).
```

`local.ts` drain: wrap the existing `SessionRunner.Service.use((runner) => runner.run({ sessionID, force }))` with
```ts
Effect.tap(() => persistSessionEntry(sessionID)),
```
where `persistSessionEntry` uses `SessionStore.get(sessionID)`; builds a line like
```ts
`- ${Date.now().toISOString().slice(0,10)}: ${title.truncate(60)}`
```
Guard on `projectID !== global` and on drain `Exit` success (only persist on success). Do **not** add coordinator coupling unless the tap must run outside the runner’s provided layers — prefer keeping it in `local.ts` (it already has `store` and Session location context).

- [ ] **Step 4: Run tests to verify pass**

Run from `packages/core`: `bun typecheck`, `bun test project/persist.test.ts`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add packages/core/src/project/persist.ts packages/core/src/session/execution/local.ts packages/core/test/project/persist.test.ts
git commit -m "feat(core): persist session summaries into project memory on drain"
```

---

### Task 7: OpenCode package — project service create/update + aggregates + standalone init handlers

**Files:**
- Modify: `packages/opencode/src/project/project.ts`
- Modify: `packages/opencode/src/server/routes/instance/httpapi/groups/project.ts`
- Modify: `packages/opencode/src/server/routes/instance/httpapi/handlers/project.ts`
- Test: extend existing `packages/opencode/test/project/project.test.ts` (it already exists; add cases there rather than a new file)

**Interfaces:**
- Produces:
  - `Project.Interface.createStandalone(input: { id?: string; name?: string; description?: string; starred?: boolean; directory?: string }) → Effect<Info>` — inserts a `project` row (`kind: "standalone"`, `worktree` NULL for rootless, `sandboxes: []`), names `info.time` created/updated = now; if `directory` given, also `ProjectDirectories.create({ projectID, directory, strategy: undefined })` so cwd autodetect works.
  - `Project.Interface.update` accepts `description` and `starred` (extends `UpdateInput`).
  - `Project.Interface.aggregates() → Effect<Array<{ info: Info; sessions: number; updated: number }>>` — one query joining session counts/recency; keep `Project.Info[]` list untouched (backward compat); the Hub uses the new endpoint below.
  - HttpApi procedures: `project.listAggregates` (`GET /project/aggregates`, returns aggregates), `project.create` (`POST /project/create`), `project.update` extended payload.
- Consumes: `ProjectDirectories.Service` from core (`@opencode-ai/core/project/directories`), `SessionTable` from core for aggregation, `ProjectTable` from core, `FSUtil/Global` if path-hygiene needed.

- [ ] **Step 1: Write the failing service tests**

```ts
// packages/opencode/test/project/project.test.ts (extend the existing file)
it("createStandalone inserts a row and resolves via list", async () => { … expect(list()).toContain(id with kind standalone) })
it("update sets description and starred", async () => { … })
it("aggregates counts sessions and latest update per project", async () => { … })
```

- [ ] **Step 2: Run to verify it fails**

Run: `bun test test/project/project.test.ts` from `packages/opencode`
Expected: FAIL — `createStandalone`/`aggregates` missing.

- [ ] **Step 3: Implement service methods**

In `fromRow` (extend): after building the current fields add
```ts
description: row.description ?? undefined,
starred: row.starred ? true : undefined,
kind: row.worktree === null || row.worktree === undefined ? "standalone" : "repo",
```
`createStandalone`:
```ts
const createStandalone = Effect.fn("Project.createStandalone")(function* (input) {
  const id = input.id ?? ProjectSchema.ID.standalone()
  const now = Date.now()
  yield* db.insert(ProjectTable).values({
    id,
    worktree: input.directory ?? null,   // NULL for rootless standalone
    name: input.name ?? null,
    description: input.description ?? null,
    starred: input.starred ? 1 : 0,
    time_created: now,
    time_updated: now,
    sandboxes: "[]",
  }).run().pipe(Effect.orDie)
  if (input.directory) {
    const dirs = yield* ProjectDirectories.Service
    yield* dirs.create({ projectID: id, directory: AbsolutePath.make(input.directory) })
  }
  const info = { id, worktree: input.directory, kind: "standalone" as const, name: input.name ?? undefined, description: input.description ?? undefined, starred: input.starred ? true : undefined, time: { created: now, updated: now }, sandboxes: [] }
  yield* emitUpdated(info)
  return info
})
```
`aggregates`:
```ts
const aggregates = Effect.fn("Project.aggregates")(function* () {
  const rows = yield* db
    .select({
      id: ProjectTable.id,
      sessions: sql<number>`count(${SessionTable.id})`,
      updated: sql<number>`max(${SessionTable.time_updated})`,
    })
    .from(ProjectTable)
    .leftJoin(SessionTable, eq(SessionTable.project_id, ProjectTable.id))
    .groupBy(ProjectTable.id)
    .all()
    .pipe(Effect.orDie)
  const stats = new Map(rows.map((row) => [row.id, { sessions: row.sessions ?? 0, updated: row.updated ?? 0 }]))
  return (yield* list()).map((info) => ({ info, ...(stats.get(info.id) ?? { sessions: 0, updated: 0 }) }))
})
```
Extend `UpdateInput` with `description: optional(String)`, `starred: optional(Boolean)` and add SET clauses. Add all three to `Interface` and `Service.of`.

- [ ] **Step 4: Extend HttpApi (`groups/project.ts` + `handlers/project.ts`)**

Follow `HttpApi AGENTS.md`: declare endpoints on the `project` group.

```ts
HttpApiEndpoint.get("aggregates", `${root}/aggregates`, {
  query: WorkspaceRoutingQuery,
  success: described(Schema.Array(Aggregate), "Project aggregates"),
})
HttpApiEndpoint.post("create", `${root}/create`, {
  query: WorkspaceRoutingQuery,
  payload: CreateStandalonePayload,
  success: described(Project.Info, "Created standalone project"),
})
```
`Aggregate = Struct({ info: Project.Info, sessions: NonNegativeInt, updated: NonNegativeInt })`; `CreateStandalonePayload = Struct({ name?, description?, starred?, directory? })`; extend `UpdatePayload` with `description`/`starred`. Handlers yield `Project.Service` once, then `handlers.handle("aggregates", …)` / `handle("create", …)`. After editing, run `bun run generate` from `packages/client` (regenerates client SDK; do not hand-edit generated).

- [ ] **Step 5: Verify**

Run from `packages/opencode`: `bun typecheck`, `bun lint`, `bun test test/project/project.test.ts`.
Run from `packages/client`: `bun run generate`.
`git status` should show regenerated sdk + client files — include them in the commit.

- [ ] **Step 6: Commit**

```bash
git add packages/opencode/src/project/project.ts packages/opencode/src/server/routes/instance/httpapi/groups/project.ts packages/opencode/src/server/routes/instance/httpapi/handlers/project.ts packages/opencode/test/project/project.test.ts packages/client packages/sdk
git commit -m "feat(opencode): project create, update description/starred, list aggregates"
```

---

### Task 8: OpenCode package — move session to a project

**Files:**
- Modify: `packages/core/src/session/store.ts` (add `move`)
- Modify: `packages/opencode/src/server/routes/instance/httpapi/groups/session.ts` (new endpoint)
- Modify: `packages/opencode/src/server/routes/instance/httpapi/handlers/session.ts` (handler)
- Modify: `packages/opencode/src/session/session.ts` (SDK surface `session.setProject`)
- Test: `packages/opencode/test/session-move.test.ts`

**Interfaces:**
- Produces: `SessionStore.move(sessionID, { projectID, directory, path }) → Effect<void>` — `db.update(SessionTable).set({ project_id, project: JSON, directory, path, time_updated: now })`.
- HttpApi: `POST /session/{sessionID}/project` (`projectID`, optional `directory`) → `Session.Info`; recomputes `path` as `relative(project.worktree, directory)` when `directory` given, else keeps current. Fails `ApiNotFoundError` when session/project missing, `SessionBusyError` when the session is running.
- Consumes: `SessionStore.Service` from core `@opencode-ai/core/v2/session` (check export), `Session.Info` from core.

- [ ] **Step 1: Write the failing test**

```ts
it("move relocates a session row across projects", async () => { … target project, assert project_id + path updated … })
```

- [ ] **Step 2: Run to verify it fails**

Run: `bun test test/session-move.test.ts` from `packages/opencode`
Expected: FAIL — `setProject` missing.

- [ ] **Step 3: Implement `SessionStore.move`**

Add to `SessionStore.Interface` and implementation (uses `SessionTable` columns `project_id`, `project`, `directory`, `path`, `time_updated`):
```ts
readonly project: (sessionID: SessionSchema.ID, input: { projectID: string; directory: string; path?: string }) => Effect.Effect<SessionSchema.Info, NotFoundError>
```
Implementation: find row; if missing → NotFoundError; compute `path` = input.path ?? relative of directory under target worktree (worktree queried from `ProjectTable`); update; return `fromRow`.

- [ ] **Step 4: HttpApi + handler**

`groups/session.ts` — add
```ts
HttpApiEndpoint.post("setProject", `${root}/:sessionID/project`, {
  params: { sessionID: SessionID },
  query: WorkspaceRoutingQuery,
  payload: Schema.Struct({ projectID: ProjectV2.ID, directory: Schema.optional(Schema.String) }),
  success: described(Session.Info, "Moved session to project"),
  error: [ApiNotFoundError, SessionBusyError],
})
```
Handler: probe `SessionStatus` busy-state (mirror `prompt`/`abort` handlers) before mutating; call `sdk…store.project(...)`, map domain NotFoundError → `ApiNotFoundError`. Run `bun run generate` from `packages/client` after.

- [ ] **Step 5: Verify + Commit**

Run from `packages/opencode`: `bun typecheck`, `bun lint`, `bun test test/session-move.test.ts`; then `bun run generate` in `packages/client`.

```bash
git add packages/core/src/session/store.ts packages/opencode/src/server/routes/instance/httpapi/groups/session.ts packages/opencode/src/server/routes/instance/httpapi/handlers/session.ts packages/opencode/src/session/session.ts packages/opencode/test/session-move.test.ts packages/client packages/sdk
git commit -m "feat(opencode): move session between projects"
```

---

### Task 9: OpenCode package — per-project skills discovery

**Files:**
- Modify: `packages/opencode/src/skill/index.ts` (`discoverSkills`)
- Test: `packages/opencode/test/skill-project.test.ts`

**Interfaces:**
- Produces: `discoverSkills` also scans `ProjectMemory.root(project.id)/skills` (when project has a root) with `SKILL_PATTERN`; standalone + repo projects both covered; `global` no-op.
- Consumes: `ProjectMemory.Service`, project id from `InstanceState.context.project` (the same `discoverSkills` already receives directory/worktree — wire the project id in).

- [ ] **Step 1: Write the failing test**

Seed a project root with `skills/hello-tool/` (matching the schema the repo uses for skills), assert `discoverSkills` registers the entry; assert absence for `global`.

- [ ] **Step 2: Run to verify it fails**

Run: `bun test test/skill-project.test.ts` from `packages/opencode`
Expected: FAIL.

- [ ] **Step 3: Implement**

In `discoverSkills` (after config `paths` loop), when the instance carries a project id ≠ `global` and `ProjectMemory.files(…)/ensure` shows a `skills` dir:
```ts
const projectSkills = yield* ProjectMemory.ensure(id).pipe(Effect.flatMap(() => scan(state, ProjectMemory.root(id) + "/skills", SKILL_PATTERN)))
```
Confirm `SKILL_PATTERN` export name (it may be named differently, e.g. `SKILL_PATTERN` in `packages/opencode/src/skill/index.ts` — grep). Add `ProjectMemory.node` to the deps of the skill module’s node.

- [ ] **Step 4: Verify + Commit**

From `packages/opencode`: `bun typecheck`, `bun lint`, `bun test test/skill-project.test.ts`.

```bash
git add packages/opencode/src/skill/index.ts packages/opencode/test/skill-project.test.ts
git commit -m "feat(opencode): per-project skills discovery"
```

---

### Task 10: TUI — projects route, palette command, keybind

**Files:**
- Modify: `packages/tui/src/context/route.tsx`
- Modify: `packages/tui/src/app.tsx`
- Modify: `packages/tui/src/config/keybind.ts`
- Modify: `packages/tui/src/context/project.tsx` (expose `project.list()` and aggregates via `sdk.client.project`)

**Interfaces:**
- Produces: `Route` gains `ProjectsRoute = { type: "projects" }`; app renders `<Projects />` for that type; palette command `project.list` (`title: "Projects"`, `slashName: "projects"`, category `Project`, suggested always) replacing the dialog with the Projects route; keybind `project.hub`.
- Consumes: all TUI StandardLib contexts already in provider order (RouteProvider already inside DialogProvider; a route-based screen uses `useSync`/`useSDK`/`useTheme` inside it).

- [ ] **Step 1: Write the failing test (pure helpers)**

`packages/tui/test/component/projects-query.test.ts` — test pure sort/group/format helpers (below).

- [ ] **Step 2: Run: `bun test test/component/projects-query.test.ts` from `packages/tui` → FAIL (missing).

- [ ] **Step 3: Implement route variant**

`route.tsx`:
```ts
export type ProjectsRoute = { type: "projects" }
export type Route = HomeRoute | SessionRoute | ProjectsRoute | PluginRoute
```
`initialRoute`: accept `{ type: "projects" }`. `app.tsx` Switch:
```tsx
<Match when={route.data.type === "projects"}><Projects /></Match>
```
Palette command inside `appCommands`:
```ts
{
  name: "project.list",
  title: "Projects",
  category: "Project",
  slashName: "projects",
  slashAliases: ["hub"],
  run: () => route.navigate({ type: "projects" }),
},
```
Add `project.hub` to `config/keybind.ts` under the `app` group (pair it to `"g p"`, verifying no clash with existing defaults like `session_list`).

- [ ] **Step 4: Verify + Commit**

From `packages/tui`: `bun typecheck`, `bun lint`, `bun test test/component/projects-query.test.ts`.

```bash
git add packages/tui/src/context/route.tsx packages/tui/src/app.tsx packages/tui/src/config/keybind.ts packages/tui/test/component/projects-query.test.ts
git commit -m "feat(tui): projects route, palette entry, keybind"
```

---

### Task 11: TUI — Projects grid screen + search/sort/star

**Files:**
- Create: `packages/tui/src/routes/projects.tsx` (+ `projects-query.ts` pure helpers)
- Test: `packages/tui/test/routes/projects-query.test.ts`

**Interfaces:**
- Produces: `Projects()` route component rendering a header (title, search box, sort selector, filters: All/Starred), a grid of cards (name, description, `updated Xh ago`, `N sessions`, star), keyboard-navigable cards; opens `DialogProjectEdit`, a project detail panel, or navigates to a session; a back action returns to `{ type: "home" }`.
- Consumes: `useSDK` (`project.listAggregates`, `project.update`), `useTheme`, `useRoute`, `useSync` (session counts for display), `useDialog`, `useToast`.

- [ ] **Step 1: Write the failing helpers test**

```ts
// packages/tui/src/routes/projects-query.ts (pure)
export type SortKey = "updated" | "name" | "sessions"
export function groupProjects(input: { projects: ProjectAggregate[]; starred?: boolean }) → { starred: ProjectAggregate[]; rest: ProjectAggregate[] }
export function sortProjects(list: ProjectAggregate[], key: SortKey) → ProjectAggregate[]
export function relativeTime(updatedMs: number) → "2h ago" | "3d ago" | "now"
```
Test sort stability, star filter, localeSafe truncate of names, and empty-state.

- [ ] **Step 2: Run to verify fail**

Run: `bun test test/routes/projects-query.test.ts` from `packages/tui` → FAIL.

- [ ] **Step 3: Implement helpers then the route**

`projects-query.ts` as above (pure, sync).

`routes/projects.tsx` shape (Solid):
```tsx
export function Projects() {
  const sdk = useSDK()
  const route = useRoute()
  const { theme } = useTheme()
  const dialog = useDialog()
  const toast = useToast()

  const [projects, { refetch }] = createResource(() => sdk.client.project.listAggregates().then(r => r.data ?? []))
  const [search, setSearch] = createSignal("")
  const [starredOnly, setStarredOnly] = createSignal(false)
  const [sortKey, setSortKey] = createSignal<SortKey>("updated")
  const [selected, setSelected] = createSignal<ProjectAggregate>()

  const visible = createMemo(() => {
    const items = groupProjects({ projects: projects() ?? [], starred: starredOnly() })
    const q = search().trim().toLowerCase()
    return sortProjects([...items.starred, ...items.rest], sortKey())
      .filter(p => !q || (p.name ?? p.info.worktree ?? "").toLowerCase().includes(q))
  })

  async function toggleStar(info: Project.Info) {
    const res = await sdk.client.project.update({ projectID: info.id, starred: !info.starred })
    if (res.error) toast.show({ variant: "error", title: "Failed to update project", message: errorMessage(res.error) })
    void refetch()
  }

  // grid layout: chunk `visible()` into rows; each cell a <box> with border
  // useUseTerminalDimensions to compute columns from width; card = name, desc,
  // footer relativeTime(updated) + `${sessions} session(s)`, star glyph toggles starred()
  // navigation: up/down/left/right move selection; Enter opens DialogProjectDetail; p/[star] toggles star; q/Esc → home
}
```
Use opentui `box`/`text`/`span` with `fg`/`borderType`/`padding` from the existing card-ish components (check `component/` for any existing bordered surface, e.g. `Spinner`, `DialogSelect` internals). Follow `home.tsx` conventions. Reuse `errorMessage` from `../util/error`, `useCommandShortcut` for hints. Theme tokens only.

Empty/error state: text with `theme.textMuted`. Loading state: `<Spinner />`.

- [ ] **Step 4: Verify + Commit**

From `packages/tui`: `bun typecheck`, `bun lint`, `bun test test/routes/`.

```bash
git add packages/tui/src/routes/projects.tsx packages/tui/src/routes/projects-query.ts packages/tui/test/routes/projects-query.test.ts
git commit -m "feat(tui): projects grid screen with search, sort, star"
```

---

### Task 12: TUI — Projects detail panel + edit / memory / files dialogs

**Files:**
- Create: `packages/tui/src/routes/projects-detail.tsx`
- Create: `packages/tui/src/component/dialog-project-edit.tsx`
- Create: `packages/tui/src/component/dialog-project-memory.tsx`
- Create: `packages/tui/src/component/dialog-project-files.tsx`
- Modify: `packages/tui/src/component/dialog-move-session.tsx` (add a “Move to project” path)
- Test: `packages/tui/test/component/dialog-project-files.test.ts` (pure helpers)

**Interfaces:**
- Produces:
  - `ProjectDetail({ projectID })` — panel header (name/desc/star), session list via `sdk.client.session.list({ scope: "project" })`, each row opens/resumes (`route.navigate({ type: "session" })`), actions: Edit, Memory, Files.
  - `DialogProjectEdit({ project })` — name/description/starred + remove-folder binding; PATCH via `project.update`.
  - `DialogProjectMemory({ projectID })` — read-only view of context.md / notes.md / prompt.md; “append” quick-action for notes.md; edits via a lightweight text input dialog (mirror `DialogSessionRename` for a single-line prompt, plus a multi-line text area if one exists in the TUI; else single-line scope).
  - `DialogProjectFiles({ projectID })` — lists `files/`, adds a file by absolute path (copies into projects dir), removes one.
  - Reuse `DialogMoveSession` on a “move session here” action.
- Consumes: no new SDK surface beyond Tasks 7–8 (files/memory via the same files read by the memory context — no HTTP endpoints required; the TUI reads/writes by path via an added `project.fileList`/`fileRead` if a path-based API exists; otherwise implement through existing `path.get` + local attachment).

- [ ] **Step 1: Write the failing helper test** (files list path normalization + edit validation)

- [ ] **Step 2: Run to verify fail** → same pattern as Task 11.

- [ ] **Step 3: Implement dialogs + detail panel** following `dialog-session-list.tsx`/`dialog-move-session.tsx` structure (`createResource`, `DialogSelect`-style list, `onMount(dialog.setSize)`).

`dialog-move-session.tsx` addition — append a new final option:
```ts
{ title: "Move to another project…", value: { type: "project" } }
```
Handled by a new `MoveSessionSelection` union member; opening the project picker uses the `project.listAggregates` endpoint, then calls `sdk.client.session.setProject({ sessionID, projectID })` (Task 8). The existing “directories” flow stays intact.

- [ ] **Step 4: Wire `Projects` route → detail via `selected()`; support `Enter` → detail, `Esc` → back to hub.

- [ ] **Step 5: Verify + Commit**

From `packages/tui`: `bun typecheck`, `bun lint`, `bun test test/component/`.

```bash
git add packages/tui/src/routes/projects-detail.tsx packages/tui/src/component/dialog-project-edit.tsx packages/tui/src/component/dialog-project-memory.tsx packages/tui/src/component/dialog-project-files.tsx packages/tui/src/component/dialog-move-session.tsx packages/tui/test/component/dialog-project-files.test.ts
git commit -m "feat(tui): project detail panel and edit/memory/files dialogs"
```

---

### Task 13: TUI — project media/files in the attachment pipeline

**Files:**
- Modify: `packages/tui/src/component/prompt/local-attachment.ts`
- Modify: `packages/tui/src/context/local.ts` (project file list source)
- Test: `packages/tui/test/component/local-attachment.test.ts`

**Interfaces:**
- Produces: when the active session/project has `files/`, the attachment picker shows an extra “Project files” group listing those basenames; selecting one attaches by its absolute path (existing `readLocalAttachment` path — no new backend).
- Consumes: `useProject`, `useSDK`; only path-based reads.

- [ ] **Step 1: Write the failing helper test** (project files join into available attachment sources).

- [ ] **Step 2: Run to verify fail** → same pattern.

- [ ] **Step 3: Implement**

Complete `LocalAttachment` with a `projectFiles()` memo (basenames + absolute path from `ProjectMemory.root` equivalent = `join(global.data,"projects", id, "files")`, resolved on the TUI side through a new `project.files` SDK call if the path is not derivable client-side — derive where possible and keep the backend readonly). Attach by absolute path → reuses `readLocalAttachment`.

- [ ] **Step 4: Verify + Commit**

From `packages/tui`: `bun typecheck`, `bun lint`, `bun test test/component/local-attachment.test.ts`.

```bash
git add packages/tui/src/component/prompt/local-attachment.ts packages/tui/src/context/local.ts packages/tui/test/component/local-attachment.test.ts
git commit -m "feat(tui): project files in attachment picker"
```

---

### Task 14: Full verification + final review

**Files:** repo-wide (no new code).

- [ ] **Step 1: Constraint check**

Grep the diff for: `try/`, `: any`, `import .* as ` (star), ` as \w+ from` (aliases), ` else ` — fix or justify each. Confirm every service class uses `Context.Service` + tag string, every module has the bottom `export * as` self-reexport, snake_case columns.

- [ ] **Step 2: Run per-package gates**

```bash
cd packages/schema && bun typecheck && bun lint && bun test
cd packages/core    && bun typecheck && bun lint && bun test
cd packages/opencode && bun typecheck && bun lint && bun test
cd packages/client  && bun run generate   # regenerated before commit
cd packages/tui     && bun typecheck && bun lint && bun test
```
All must pass. If `packages/sdk/openapi.json` shows drift, regenerate per `packages/sdk/js/script/build.ts` and include.

- [ ] **Step 3: Manual smoke (bg run)**

```bash
cd packages/opencode && tmux new-session -d -s ocdev 'bun dev'
tmux capture-pane -pt ocdev
# drive through TUI: ctrl+p → “Projects” → new standalone project → bind folder → open session → memory file created
tmux kill-session -t ocdev
```
Verify: `data/projects/<id>` exists and contains a `context.md` after a few turns; a second session in the same project loads the same baseline.



- [ ] **Step 4: Commit any leftover regenerated files**

```bash
git add -A && git commit -m "chore: final project hub verification fixes"
```

- [ ] **Step 5: Report**

Summarize what changed per package, what was verified, and any deviations from this plan (flag anything that required splitting the DB migration or changing the SDK shape).

---

## Notes on risk / verification for the executing engineer

- **Schema computed `kind`:** if `Schema.Computed` misbehaves under decode in this Effect version, use the simpler explicit `kind: Literal("repo","standalone")` field and set it in `fromRow` (Task 7) and every Info construction site in Task 4–5. The TUI never needs to write `kind`.
- **`starred` upgrade safety:** DB column is `integer NOT NULL DEFAULT 0`; drizzle `.boolean()` will read it as bool — verify `fromRow` typing after Task 2.
- **SDK regeneration** must be committed with every HttpApi change or `packages/client` tests fail. Run `bun run generate` from `packages/client` (per repo AGENTS.md) and verify `git status` delta is expected (not a full-file rewrite).
- **`ProjectMemory` FSUtil writer:** if `FSUtil` lacks a write helper, use `Bun.write(path, contents)` inside `Effect.tryPromise` and add a tiny private helper — do not `try/catch`.
- Keep `Project.Info` and `Session.Info` decodable both ways (encode+decode round-trip test included in Task 1).