# RoutStack — Development Docs (private)

Internal planning, decisions, and exploration for the RoutStack project.
**Not part of the public repo.** Lives at workspace level alongside the repo
and reference projects:

```
codes/routstack/
├── routstack/                # public git repo (source code, user-facing docs)
├── routstack-devdocs/        # this directory (private planning)
└── refs/                     # read-only clones of upstream / reference projects
```

## What goes where

| Belongs in `routstack/` (public repo)                                   | Belongs here (`routstack-devdocs/`)                                       |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Source code, build configs                                              | Internal planning and execution checklists                                |
| `README.md`, `CHANGELOG.md`, `LICENSE`, `NOTICE`, `CONTRIBUTING.md`     | Decision records (why we picked X over Y, including rejected options)    |
| User docs, API docs, deployment guides                                  | Inventory / audit reports of the codebase                                |
| Architecture docs intended for contributors                             | Brand / naming brainstorm, competitor analysis                           |
| Public-facing roadmap                                                   | Commercial strategy notes, pricing thoughts                              |
| Code that needs to compile or be tested                                 | Anything still in flux or sensitive to share                             |

**Hard rule:** the public repo must never reference paths inside this directory
(`../routstack-devdocs/...`) or `../refs/...`. If a document is needed by
contributors, copy/promote the relevant content into `routstack/` first.

## Directory layout

```
routstack-devdocs/
├── README.md                  # this file
├── decisions/                 # locked decisions — ADR-style, numbered, append-only
├── inventory/                 # current-state audits / surveys
├── plans/                     # execution plans with task lists
└── brainstorm/                # exploration; may be discarded or promoted later
```

### `decisions/` — Architectural Decision Records

- **Filename:** `NNNN-kebab-case-title.md` (zero-padded 4-digit serial,
  next free number is the next ADR; never reuse a number)
- **Status:** every ADR has a `Status:` line — `Proposed`, `Accepted`,
  `Superseded by 00NN`, `Deprecated`
- **Content:** Context · Decision · Consequences · (optional) Alternatives considered
- **Mutability:** once `Accepted`, do not edit retroactively. To change a
  decision, write a new ADR that supersedes it and update the old one's
  status line only.

### `inventory/` — current-state audits

- Snapshot of "what exists today" (codebase audits, dependency lists,
  branding surface, etc.)
- **Filename:** descriptive kebab-case, no number prefix
  (e.g. `newapi-branding.md`)
- Update in place when reality shifts; treat as living documents.

### `plans/` — execution plans

- Task lists with checkboxes, scoped to a goal (rebrand, migration, etc.)
- **Filename:** descriptive kebab-case (e.g. `rebrand.md`)
- **Workflow:** mark `[x]` done with the commit SHA, `[~]` dropped with a
  one-line reason, `[!]` blocked with a pointer to what's blocking it.
  **Never delete a task line** — history matters.

### `brainstorm/` — exploration

- Things still being figured out: candidate names, alternative architectures,
  half-formed ideas, competitor research.
- Promote items here into `decisions/` (when locked) or `plans/` (when
  actionable). Otherwise eventually delete.

## Cross-referencing

- Use **relative paths** between docs (e.g. `../decisions/0001-license-agpl-3.0.md`)
- When referencing the repo from here, use `../routstack/<path>`
- When referencing a reference project, use `../refs/<project>/<path>`
- Use Markdown link syntax `[label](relative/path.md)` for clickable refs

## Current index

| Document                                                                          | Type        | Status                                       |
| --------------------------------------------------------------------------------- | ----------- | -------------------------------------------- |
| [`decisions/0001-license-agpl-3.0.md`](decisions/0001-license-agpl-3.0.md)        | Decision    | Accepted — Option A (accept AGPL-3.0)        |
| [`decisions/0002-product-name-routstack.md`](decisions/0002-product-name-routstack.md) | Decision    | Accepted — name locked to RoutStack          |
| [`decisions/0003-brand-package-layout.md`](decisions/0003-brand-package-layout.md) | Decision    | Accepted — `common/brand` package layout     |
| [`inventory/newapi-branding.md`](inventory/newapi-branding.md)                    | Inventory   | Living — based on new-api e0b6eb3            |
| [`plans/rebrand.md`](plans/rebrand.md)                                            | Plan        | In progress — Phase 0 done; Phase 1 next     |
| [`brainstorm/product-naming.md`](brainstorm/product-naming.md)                    | Brainstorm  | Closed — superseded by ADR-0002              |

## Conventions

- **Language:** English in docs, Chinese permitted in inline thinking-out-loud
  blocks (quoted with `>`). Final decision wording stays English.
- **Commit hygiene:** this directory is **not** version-controlled by the
  routstack repo. If you want a history, run `git init` here separately
  (currently not initialized — using filesystem-only timestamps).
- **AI agent rule:** treat this directory as read-write context for planning.
  Never reference its contents from any file inside `routstack/`.
