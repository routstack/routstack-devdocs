# ADR 0007 — Frontend Redesign: De-new-api via IA + Design-System Re-skin

**Status:** Accepted
**Date:** 2026-05-14
**Companion plan:** [`../plans/011-frontend-redesign.md`](../plans/011-frontend-redesign.md)
**Companion spec:** [`../routstack/design-system-v1.md`](../routstack/design-system-v1.md)
**Related:** ADR 0005 (anti-fingerprinting policy), plan 010 (Phase 3
`/api/status` envelope dovetails with Phase 2 of this plan).
**Supersedes / refines:** part of `0002-product-name-routstack` and the
landing-page redesign commit `33b4a3f7` (which only re-skinned `/`).

## Context

The v0.1.0-rebrand release closed out the **display-brand** rebrand:
`SystemName`, About page, READMEs, Electron app, i18n strings, Docker /
systemd names, placeholder logos, plus a RoutStack-native landing page
(commit `33b4a3f7`). The product *identifies* as RoutStack on every
user-visible surface — values are RoutStack, the home page is RoutStack-shape.

Black-box audit (2026-05-14, ADR 0005) showed that the **HTTP wire surface**
still fingerprints as new-api lineage; plan 010 closes that.

This ADR addresses the third remaining vector:

> **The post-login product still looks, navigates, and reads like new-api.**

Concretely:

- `web/default/` is **124,022 LOC / 142 components / 56 routes /
  20 feature modules** built on React 19 + TanStack Router + shadcn/ui +
  Tailwind v4 — vendored from upstream essentially intact. Aside from the
  landing page, every authenticated screen retains upstream's layout shell
  (sidebar grouping, header, mobile drawer), upstream's information
  architecture (sidebar mirrors backend module boundaries 1:1), and
  upstream's component-level visual decisions (default shadcn slate + blue,
  flat list of ~15 sidebar items, `system-settings` as 7 raw-form sections).
- The three biggest feature modules — `system-settings` (29.7k LOC, 117
  files), `channels` (14.4k LOC, 41 files), `models` (10.4k LOC, 40 files)
  — together hold **44% of frontend LOC**, are the densest-data screens, and
  are the most "backend-mirror-shaped" UIs. They are also upstream's
  highest-churn surfaces.
- Four parallel icon libraries (`lucide-react`, `@hugeicons/react`,
  `@lobehub/icons`, `react-icons`) live in `package.json` simultaneously.
  Font is `public-sans` — a sensible Bootstrap-ish default, no brand identity.
- `src/styles/theme.css` is 124 lines: little more than the shadcn defaults
  with one accent recolour. There is no documented design token system, no
  motion language, no spacing scale, no typography scale.
- Test coverage on the frontend is effectively zero (one component test).

The non-functional risk is real: anyone who has seen new-api recognises this
admin in under five seconds, regardless of how many strings say "RoutStack".

## Decision

Execute a **two-phase frontend redesign that holds functional behaviour and
public APIs constant** while completely changing the visual identity *and*
information architecture. Approved approach: **Plan B** from the 2026-05-14
evaluation — design-system re-skin first (B-Phase 1 / v0.2.0-redesign), then
IA + dense-data-screen restructure (B-Phase 2 / v0.3.0-ia).

### Scope guarantees (held constant across both phases)

These are **invariants**. A change that violates any of them is out of
scope for this ADR / plan and requires its own ADR.

1. **Backend APIs unchanged.** Every endpoint under `/api/*` and `/v1/*`
   keeps its current request/response shape. Exception: the additive
   `/api/status` envelope already designed in plan 010 Phase 3.
2. **i18n key inventory grows only.** The 3692-key locale parity invariant
   (enforced by `scripts/sync-i18n.mjs`) is preserved. Removed keys are
   marked `[~]` not deleted, until two minor releases pass.
3. **TanStack Router file-based routes keep their paths.** Sidebar
   rendering and IA can change freely; URL contracts cannot. External
   bookmarks and OAuth redirects keep working.
4. **Feature behaviour at parity.** No user-observable behavioural change.
   "I can do X in v0.1 → I can do X in v0.3, possibly via a different click
   path."
5. **Upstream cherry-pick path stays viable.** Restructured screens must
   not become so divergent that Shape-B triage (the
   `fork-upstream-sync-evaluation` skill) becomes impossible. Where a
   restructure makes a hot-area cherry-pick painful, document the trade-off
   in the affected feature's `README.md` as a Shape-B note.
6. **Public AGPLv3 §7(b) attribution.** About page, NOTICE, READMEs, and
   `i18n/about.attribution.prefix` are not touched. ADR 0005's non-goal
   applies here too.

### Approach: design system first, IA second

**B-Phase 1 — Design system v1 (target: v0.2.0-redesign, ~3 weeks)**

Scope: change the *look* of every screen without restructuring any.

- Introduce a versioned design-token spec under
  `routstack-devdocs/routstack/design-system-v1.md` and a runtime CSS-vars
  layer in `web/default/src/styles/tokens.css`. Token categories: color
  (semantic + brand hue), typography (variable-font axes + scale),
  spacing (4px base, 9-step scale), radius (5-step), shadow (4-step),
  motion (4 named easings + 4 durations), z-index (named bands).
- Choose a brand hue. **Adopt the existing brand-kit anchor**:
  Slate 950–200 neutral spine with **Blue 500 at 25%** as the canonical
  glow accent (already documented in `brand/README.md`). Promote Blue 500
  from "OG image accent" to the product-wide single accent hue. No
  secondary accent in v1; if a second hue is needed in v2, it gets its
  own token (`--accent-2`) and its own ADR.
- Font axis change. **Body:** `Geist Variable`. **Display / data:**
  `JetBrains Mono Variable`. Both self-hosted via `@fontsource-variable`.
  Replaces `@fontsource-variable/public-sans`. Two fonts only; no third.
  Rationale: Geist has the "developer tool" register routstack.com sits in,
  JetBrains Mono signals "API console" without resorting to retro 80s
  terminal pastiche.
- Update all 43 shadcn components in `components/ui/*.tsx` to consume the
  new tokens. Do not rewrite component bodies; only adjust variant
  className defaults and CVA recipes.
- Consolidate four icon libraries to **two**: `lucide-react` (primary UI
  glyphs) + `@hugeicons/react` (already vendored, used for feature-page
  hero icons). Migrate or delete every usage of `@lobehub/icons` (only
  used in `brand-icons` fallback — preserve the brand-icons assets
  themselves but switch the import path) and `react-icons` (audit each
  site; convert to lucide or remove). Net dependency reduction.
- Rebuild three cross-cutting visual primitives that the user sees on
  every page: layout shell (`components/layout/`), empty states, and
  loading skeletons. These three changes alone replace the upstream
  "default admin template" feel.
- No business-feature file is edited. Risk envelope = visual only.

**B-Phase 2 — Information architecture + dense-screen restructure
(target: v0.3.0-ia, ~4–5 weeks)**

Scope: change *where things are* and *what shape they take* on the
high-fingerprint screens.

- Re-group the sidebar from a flat new-api-style list into three intent
  clusters:
  - **Workspace** — dashboard, chat, playground, keys, usage-logs, wallet
  - **Catalog** — models, pricing, channels
  - **Admin** — users, subscriptions, redemption-codes, system-settings
  URLs stay; sidebar grouping is a render-layer concern.
- Ship a **command palette** (`cmdk` is already in dependencies, currently
  unused at this layer). Bind ⌘K / Ctrl+K globally. Index: routes, recent
  actions, current page's primary actions, models. This single feature
  shifts the product register from "admin dashboard" to "developer
  console" more than any visual change can.
- Restructure **`system-settings`** (29.7k LOC, 7 sections). Today every
  `/api/option` field group is a tab; the result is a backend-mirror UI.
  Reorganise around **task journeys** (e.g., "Set up sign-in",
  "Configure billing", "Wire integrations") with field-level search.
  Keep underlying options endpoints / values unchanged.
- Restructure **`channels`** (14.4k LOC). Today it conflates two audiences:
  admin-configuring-providers and user-seeing-available-models. Split into
  an admin "Providers" view and a user-facing "Models" view; the latter
  was previously absent. Both consume existing endpoints.
- Redesign **`dashboard`** (3.4k LOC). Convert metric-card grid into
  narrative charts via the already-installed `@visactor/react-vchart`
  (cost-over-time, model-mix, error-rate-distribution). Headline cards
  shrink to top strip.
- **First-run onboarding flow** (3-step: create key → choose model →
  copy curl). Extend `features/setup` from "deployer first-boot wizard"
  into "any-user first-login wizard"; the two modes share the component
  shell.
- **Dovetails with plan 010 Phase 3**: while migrating `system-settings`
  and `dashboard`, switch `/api/status` consumers from flat fields to the
  new `routstack` envelope. Counts toward both plans.

### What we are explicitly NOT doing

- No move off **shadcn/ui** as the component baseline. Re-skinning shadcn
  via tokens gives 90% of the visual differentiation at ~10% of the cost
  of replacing it. Re-evaluate at v0.4.0 if shadcn becomes a limiting
  factor (no signal it will).
- No move off **TanStack Router** to Next.js App Router / React Router v7.
  File-based routing is already ergonomic; switching would burn weeks for
  no user-visible win.
- No rewrite of `system-settings` field schemas — only the navigation /
  grouping / search layer changes. The 117 form files stay in place.
- No removal of upstream-shaped routes (e.g., `/api/uptime/status`).
  Frontend still calls them.
- **No drift from the upstream-sync workflow.** The
  `fork-upstream-sync-evaluation` skill stays the cherry-pick playbook;
  Shape-B triage gains a note: "if cherry-pick touches a restructured
  screen, prefer extracting upstream's fix into the new structure rather
  than reverting the restructure."

## Consequences

### Positive

- After B-Phase 1: black-box visual fingerprint vs new-api drops to ~0
  on every screen. Anyone who knows new-api by sight no longer recognises
  RoutStack at first glance, even on dense-data screens.
- After B-Phase 2: structural fingerprint also drops. The product
  *reads* differently — sidebar groups, command palette, narrative
  dashboard, journey-based system-settings — none of these exist in
  new-api or any direct fork. Lineage is still detectable to a
  determined analyst (Phase 2 of plan 010 covers the wire side; the
  underlying business logic is the same shape), but the casual "this is
  just new-api with different colours" reading becomes unsupportable.
- Design tokens become RoutStack's own asset: future visual evolutions
  (dark-mode tuning, brand-event themes, white-label deployments) edit
  one token file rather than 142 component files.
- Frontend dependency surface shrinks: 2 icon libraries instead of 4.
  Two fonts instead of one + ad-hoc system fonts.

### Negative

- **i18n churn.** B-Phase 2 reorganises navigation copy. ~80–120 new keys
  expected; ~30–50 keys deprecated. The deprecation window is two minors
  per scope rule 2 above.
- **Upstream cherry-pick friction on three modules.** `system-settings`,
  `channels`, `dashboard` are upstream hot zones. Restructuring them
  makes mechanical cherry-pick harder. Mitigation: Shape-B notes in each
  module's feature `README.md` mapping "upstream file → new RoutStack
  location"; the cherry-pick playbook references these maps.
- **Build size, short-term.** Adding tokens, two new fonts, design-system
  primitives, and the command palette grows the bundle. Net should be
  flat-to-positive after removing two icon libraries; measure at each
  phase exit.
- **Visual regressions inevitable.** No screenshot-diff CI today. Adding
  one (Playwright + Percy-equivalent OSS, or just Playwright snapshots
  in a follow-up plan) is in scope of B-Phase 1's exit conditions.

### Risk

- **Schedule slip on B-Phase 2 if `system-settings` restructure expands.**
  Strict gate: B-Phase 2 ships when the **top 3 task journeys** of
  system-settings are restructured. The remaining 4 stay in their current
  form behind a "Legacy view" tab, deprecated but not removed, and become
  B-Phase 3 backlog. Refusing this gate is what makes admin redesigns
  miss two quarters.
- **Token-rename blast radius if tokens are mis-named v1.** Lock token
  names against the spec in `routstack/design-system-v1.md` *before*
  refactoring components. Mark the spec status as `Frozen` once
  B-Phase 1 starts; later changes go to `design-system-v2.md`.
- **Concurrent upstream sync during B-Phase 2.** Coordinate with the
  upstream-sync schedule: do not run a sync wave during the
  `system-settings` restructure window.

## Alternatives considered

1. **Re-skin only (the original "Plan A").** Rejected: ships a much
   prettier new-api. Sidebar IA, dashboard shape, and
   system-settings raw-form layout are the strongest non-visual
   fingerprints; leaving them untouched keeps the "this is new-api"
   reading intact for anyone who has seen the product before.
2. **Full rewrite (the original "Plan C").** Rejected: 124k LOC,
   3692 i18n keys, 56 routes, and 20 features rewritten end-to-end is
   a 12-20 week project that re-introduces bugs already fixed in
   upstream and burns the fork's largest asset — cheap upstream
   security/correctness cherry-picks. Only justifiable if RoutStack
   commits to permanently leaving the upstream-sync track, which is its
   own ADR and not currently on the table.
3. **Re-skin + IA only, skip system-settings restructure.** Rejected:
   system-settings is the single largest LOC mass and the densest
   backend-mirror UI surface. Leaving it intact undermines B-Phase 2's
   narrative. Mitigated cost via the "top-3 journeys" gate above.
4. **Replace shadcn/ui with Mantine / Park UI / Tremor.** Rejected for
   the same reason as 2 — high cost, marginal user-visible delta over
   token-level re-skinning, and a component-library swap is the kind of
   churn that yields a v1 that ships in 9 months instead of 3.
5. **Adopt a third-party design system (Vercel Geist UI, Untitled UI,
   Park UI).** Rejected: outsources brand identity. RoutStack's
   long-term differentiation requires owning the design tokens; using
   someone else's system makes RoutStack look like a Vercel clone
   instead of a new-api clone — net-zero originality.

## Acceptance signal

- **B-Phase 1 ships when:**
  - `routstack/design-system-v1.md` exists, status `Frozen`, all token
    names locked.
  - `web/default/src/styles/tokens.css` ships and is consumed by all 43
    components in `components/ui/`.
  - Fonts switched (Geist + JetBrains Mono), icon libraries reduced to
    two, layout shell + empty states + loading skeletons rebuilt.
  - `bun run build` exits 0; `bun run typecheck` baseline preserved (≤ 68
    errors per the v0.1.0-rebrand gate).
  - Playwright visual baseline captured (new `checks/visual-baseline-v0.2.0/`).
  - One side-by-side screenshot comparison (v0.1 → v0.2) for the top 5
    screens, captured into `checks/redesign-v0.2.0/`.

- **B-Phase 2 ships when:**
  - Sidebar IA changed to 3-cluster grouping with stable URLs.
  - `cmdk`-backed command palette wired and indexes routes + actions.
  - `system-settings`: top-3 task journeys restructured; remaining four
    sections behind a "Legacy view" tab.
  - `channels`: split into "Providers" (admin) and "Models" (user-facing)
    views.
  - `dashboard`: narrative charts shipped; metric cards reduced to top
    strip.
  - Onboarding flow live for first login.
  - `/api/status` consumers prefer `routstack` envelope (closes plan 010
    Phase 3.4 by side effect).
  - i18n parity gate passes; deprecated keys marked `[~]` in
    `scripts/sync-i18n.mjs` audit output.
  - All B-Phase 1 build/visual gates re-pass on the new code.

When both pass, the redesign is closed and RoutStack's frontend is
RoutStack-shaped end-to-end. Plan 011 carries the executable detail; this
ADR carries the decision.
