# Plan 011 — Frontend Redesign (B-Phase 1 + B-Phase 2)

> Companion to ADR [`../decisions/0007-frontend-redesign.md`](../decisions/0007-frontend-redesign.md).
> Companion spec: [`../routstack/design-system-v1.md`](../routstack/design-system-v1.md).
> Every task below is atomic and independently verifiable. **Mark `[x]`
> when done; never erase a task.** If a task is dropped, mark `[~]` with a
> one-line reason.
>
> **Workflow rule:** documents are updated *before* code changes are
> committed. Each completed task references the commit SHA(s) that
> implemented it.
>
> **Scope invariants (from ADR 0007):**
> 1. Backend APIs unchanged (except plan-010 Phase-3 envelope).
> 2. i18n key inventory grows only; deprecated keys marked `[~]` for 2
>    minors.
> 3. TanStack Router URLs constant.
> 4. Functional parity.
> 5. Upstream cherry-pick path stays viable; Shape-B notes added.
> 6. AGPLv3 §7(b) attribution untouched.

## Releases

- **v0.2.0-redesign** — B-Phase 1, design-system re-skin (~3 weeks).
- **v0.3.0-ia** — B-Phase 2, information architecture + dense-screen
  restructure (~4–5 weeks).

---

# B-Phase 1 — Design system v1 (v0.2.0-redesign)

## Conventions for B-Phase 1

- Token names locked against `../routstack/design-system-v1.md`. Spec
  status flips from `Draft` → `Frozen` at task 1.3.
- One commit per atomic task. Visual diffs captured per the screenshot
  gate below.
- Two icon libraries only at exit: `lucide-react` + `@hugeicons/react`.
- Two font families only at exit: `Geist Variable` + `JetBrains Mono
  Variable`.

## Phase 1.0 — Pre-work & baselines

- [ ] **1.0.1** Capture current visual baseline via Playwright snapshots
  of the top-N screens. Store under
  `routstack-devdocs/checks/visual-baseline-v0.1.0/`. Screens to capture:
  `/`, `/sign-in`, `/dashboard`, `/keys`, `/usage-logs`,
  `/channels`, `/models`, `/system-settings`, `/playground`,
  `/profile`. Both light and dark themes. Mobile + desktop viewports.
  Commit fixture script + raw PNGs.
- [ ] **1.0.2** Audit current frontend dependency surface. Write
  `routstack-devdocs/inventory/frontend-deps-v0.1.0.md` listing every
  icon library, font, animation library, chart library, form library
  + usage hit-counts (from `grep -r 'from .react-icons.'` style
  audits). This is the deletion-target list for tasks 1.4 / 1.5.
- [ ] **1.0.3** Promote `routstack/design-system-v1.md` from `Draft` to
  `Frozen` once the spec passes a review pass. Lock token names. Any
  later token rename is a `v2` spec.

## Phase 1.1 — Token foundation

- [ ] **1.1.1** Create `web/default/src/styles/tokens.css` implementing
  every token in `design-system-v1.md`. CSS custom properties only;
  no Tailwind config at this stage. Both light and dark colour
  schemes via `:root` + `.dark` (existing convention). Commit
  `feat(design): add tokens.css implementing design-system-v1`.
- [ ] **1.1.2** Wire `tokens.css` into `web/default/src/styles/index.css`
  ahead of `theme.css`. Keep `theme.css` for now as a compatibility
  shim; mark it deprecated with a top-of-file comment. Commit.
- [ ] **1.1.3** Map Tailwind v4 `@theme` variables to the new tokens
  so that `bg-background`, `text-foreground`, `border-border`,
  `ring-ring`, `bg-primary` etc. all resolve to the new tokens.
  Verify no visual regression on a sample screen (`/sign-in`). Commit.
- [ ] **1.1.4** Delete `theme.css` once all consumers are on the token
  layer. Verify `grep -r theme.css web/default/src` returns empty
  except the deletion commit. Commit.

## Phase 1.2 — Typography swap

- [ ] **1.2.1** Add `@fontsource-variable/geist` and
  `@fontsource-variable/geist-mono` to `package.json`. Remove
  `@fontsource-variable/public-sans` and any non-Geist font imports
  from `styles/index.css`. Commit `feat(design): adopt Geist + Geist Mono variable fonts`.
- [ ] **1.2.2** Bind the typography scale tokens (`--font-sans`,
  `--font-mono`, `--text-xs..--text-3xl`, `--leading-*`,
  `--tracking-*`) to the imported font families. Update Tailwind
  `font-sans` / `font-mono` mapping. Verify dense screens (`/usage-logs`,
  `/channels`) render without overflow / clipping. Commit.
- [ ] **1.2.3** Audit all `font-mono`, `font-display`, `font-serif`
  className usages; remove any leftover references to public-sans
  or system stacks. Commit.

## Phase 1.3 — Component re-skin (shadcn/ui, 43 components)

- [ ] **1.3.1** For each component under `web/default/src/components/ui/`,
  rewrite the CVA `variants` defaults and root `className` to consume
  new tokens for color, radius, shadow, motion. Component bodies
  (props, Radix wiring) untouched. Group commits by family:
  - inputs: `button.tsx`, `input.tsx`, `textarea.tsx`, `select.tsx`,
    `combobox.tsx`, `combobox-input.tsx`, `checkbox.tsx`,
    `radio-group.tsx`, `switch.tsx`, `input-otp.tsx`, `input-group.tsx`,
    `label.tsx`, `form.tsx`
  - surfaces: `card.tsx`, `titled-card.tsx`, `alert.tsx`,
    `alert-dialog.tsx`, `dialog.tsx`, `drawer.tsx`, `sheet.tsx`,
    `popover.tsx`, `hover-card.tsx`, `tooltip.tsx`
  - feedback: `progress.tsx`, `skeleton.tsx`, `sonner.tsx`,
    `empty.tsx`, `badge.tsx`
  - navigation: `tabs.tsx`, `dropdown-menu.tsx`, `command.tsx`,
    `accordion.tsx`, `collapsible.tsx`, `sidebar.tsx`,
    `scroll-area.tsx`, `separator.tsx`, `avatar.tsx`
  - data: `table.tsx`, `calendar.tsx`, `markdown.tsx`, `carousel.tsx`
  One commit per family.
- [ ] **1.3.2** Update `components/ui/dropdown-menu.test.tsx` to assert
  token-driven classes (the existing test). Add a second test asserting
  Button variants emit token classes (regression guard for token
  consumption).

## Phase 1.4 — Icon-library consolidation

- [ ] **1.4.1** Audit all `react-icons` imports. Migrate each call site
  to `lucide-react` or `@hugeicons/react`. If an icon has no equivalent,
  raise it in plan-011 follow-ups before deleting. Commit per migration
  batch.
- [ ] **1.4.2** Remove `react-icons` from `package.json`. Run
  `bun run typecheck` + `bun run build` both clean. Commit.
- [ ] **1.4.3** Audit `@lobehub/icons` imports. The `brand-icons/`
  asset directory stays — only the `@lobehub/icons` import path is
  swapped (likely to inline `<img>` against `assets/brand-icons/*.svg`
  or `@hugeicons/react` brand bank where available). Commit per batch.
- [ ] **1.4.4** Remove `@lobehub/icons` from `package.json` once all
  imports migrated. Commit.
- [ ] **1.4.5** Exit gate for Phase 1.4: only `lucide-react` and
  `@hugeicons/react` (and `@hugeicons/core-free-icons` data) remain
  in `package.json`. Verify with `grep -E '"(react-icons|@lobehub/icons)":' package.json` → empty.

## Phase 1.5 — Layout shell + cross-cutting primitives

- [ ] **1.5.1** Redesign `web/default/src/components/layout/components/`
  shell:
  - `public-header.tsx`: rebuild to consume new tokens + Geist; new
    nav layout matching design-system-v1 spec.
  - `footer.tsx`: same.
  - `workspace-switcher.tsx`: same.
  - `sidebar.tsx` (the layout one, not the shadcn primitive):
    consume `--surface-1` / `--surface-2` tokens; keep the **flat**
    grouping for v0.2.0 (3-cluster grouping lands in B-Phase 2).
  One commit per file; or one commit titled
  `feat(design): rebuild layout shell on design-system-v1` if changes
  are tightly coupled.
- [ ] **1.5.2** Build the **EmptyState** primitive at
  `web/default/src/components/empty-state.tsx`: takes `icon`,
  `title`, `description`, optional `cta`. Replace all
  ad-hoc "empty list" / "no results" rendering across features with
  this primitive. Commit per feature batch.
- [ ] **1.5.3** Build the **LoadingSkeleton** primitives at
  `web/default/src/components/loading-skeletons/`:
  - `TableSkeleton.tsx`
  - `CardListSkeleton.tsx`
  - `FormSkeleton.tsx`
  - `ChartSkeleton.tsx`
  Replace existing per-feature skeletons. Commit per feature batch.
- [ ] **1.5.4** Rebuild error pages (`features/errors/`): apply tokens,
  Geist, RoutStack illustration tone (no upstream stock illustrations).
  Commit.

## Phase 1.6 — Auth + landing polish

- [ ] **1.6.1** Apply tokens to `features/auth/auth-layout.tsx` and all
  sign-in / sign-up / OTP / forgot / reset / passkey screens.
  No behavioural changes.
- [ ] **1.6.2** Re-check the redesigned landing page (`features/home/`,
  commit `33b4a3f7`) against design-system-v1. Update any out-of-spec
  colour / radius / motion that predates the spec.
- [ ] **1.6.3** Update `web/default/index.html` head: `<title>`, meta
  description, `theme-color` per the new token values. Update favicon
  / og-image if `brand/` exports were refreshed.

## Phase 1.7 — Visual regression + gates

- [ ] **1.7.1** Re-run Playwright snapshots from 1.0.1 against the
  rebuilt frontend. Store under
  `routstack-devdocs/checks/visual-baseline-v0.2.0/`.
- [ ] **1.7.2** Compose a side-by-side comparison fixture at
  `routstack-devdocs/checks/redesign-v0.2.0/before-after.md`. Top 5
  screens, each with v0.1.0 baseline image + v0.2.0 image + 2-line
  what-changed caption.
- [ ] **1.7.3** Update `web/default/src/i18n/locales/_reports/`
  with the post-redesign untranslated audit. No key adds expected in
  B-Phase 1; if any slip through, document.
- [ ] **1.7.4** CHANGELOG entry for `v0.2.0-redesign`. Lists: tokens,
  fonts, icon-library reduction, layout shell, empty states, skeletons.
  Explicitly notes "no functional changes."

**B-Phase 1 exit gate:**

```
bun run typecheck        # ≤ 68 errors (v0.1.0 baseline)
bun run build            # exit 0
bun run lint             # exit 0
playwright snapshot diff # all screens captured, before/after fixture written
grep -E '"(react-icons|@lobehub/icons|@fontsource-variable/public-sans)":' package.json
                         # empty
```

Cut tag `v0.2.0-redesign`.

---

# B-Phase 2 — IA + dense-screen restructure (v0.3.0-ia)

## Conventions for B-Phase 2

- Behavioural parity strictly enforced: every CTA reachable in v0.2 must
  remain reachable in v0.3, even if via a different path. Maintain a
  "click-path delta" log in `routstack-devdocs/checks/v0.3.0-cta-map.md`.
- Deprecated i18n keys marked `[~]` in `scripts/sync-i18n.mjs` audit,
  scheduled for removal in v0.4.0.
- Plan 010 Phase 3 (`/api/status` envelope) lands as a side effect of
  Phase 2.3 and 2.5.

## Phase 2.0 — Pre-work

- [ ] **2.0.1** Author the IA spec at
  `routstack-devdocs/routstack/ia-v1.md`. Contents:
  - 3-cluster sidebar grouping (Workspace / Catalog / Admin).
  - For each cluster, list each route, its title, and its icon.
  - For each feature, list its current sidebar entry and target
    sidebar entry.
  - Command palette index: route entries, action entries, model-search
    entries.
- [ ] **2.0.2** Build the CTA inventory at
  `routstack-devdocs/checks/v0.3.0-cta-map.md`: every primary
  user-visible action in v0.2.0, what page it lives on, what page it
  lives on in v0.3.0. This is the parity ledger for the release gate.

## Phase 2.1 — Sidebar IA regroup

- [ ] **2.1.1** Edit `components/layout/config/` (or wherever sidebar
  config lives) to render three groups: Workspace, Catalog, Admin.
  Existing routes route to the same URLs; only their sidebar parent
  changes.
- [ ] **2.1.2** Update i18n keys for new group headings. Add
  `nav.cluster.workspace`, `nav.cluster.catalog`, `nav.cluster.admin`
  in all 6 locales.
- [ ] **2.1.3** Smoke test on mobile: 3-cluster grouping must render
  legibly in the mobile drawer. Adjust collapsing rules if needed.

## Phase 2.2 — Command palette

- [ ] **2.2.1** Wire `cmdk` at the root layout level. Bind ⌘K / Ctrl+K
  globally. Open-state managed via Zustand.
- [ ] **2.2.2** Indexers (one per group, registered at startup):
  - Routes (all 56 file-based routes, with localised titles).
  - Quick actions (Create API key, New chat, Sync upstream models,
    Toggle dark mode, Sign out, …).
  - Models (search backend `/api/models` for keyword match).
- [ ] **2.2.3** Empty-state copy + onboarding hint surface ("Press ⌘K
  to navigate"). Add as a Toast on first authenticated session.
- [ ] **2.2.4** Accessibility: keyboard traversal, focus trap, screen
  reader announcements.
- [ ] **2.2.5** i18n: palette UI copy across 6 locales.

## Phase 2.3 — `system-settings` task-journey restructure

- [ ] **2.3.1** Identify top-3 task journeys:
  1. **Set up sign-in** (consolidates current OAuth / Passkey /
     LinuxDO / Telegram / WeChat / OIDC sections under
     `system-settings/auth/*`).
  2. **Configure billing** (Stripe / Creem / Waffo / Epay /
     redemption codes integration → currency display).
  3. **Wire integrations** (Uptime Kuma / Discord notify / MJ notify /
     external feeds).
- [ ] **2.3.2** Build a journey-driven view layer in
  `features/system-settings/` that composes the existing 117 form
  files into the three journeys above. Form files themselves
  unchanged. Each journey is a stepped page that surfaces only the
  options relevant to that journey, with field-level search.
- [ ] **2.3.3** Add a **"Legacy view"** tab on `/system-settings` that
  routes to the existing 7-section flat layout. Marked deprecated;
  removed in v0.4.0.
- [ ] **2.3.4** Field-level search box in the new layout: fuzzy match
  across all option labels in the current locale; jumps to and
  highlights the matched field.
- [ ] **2.3.5** Migrate `/api/status` consumers in `system-settings` to
  the `routstack` envelope from plan 010 Phase 3. Counts toward plan
  010 Phase 3.4.

## Phase 2.4 — `channels` split

- [ ] **2.4.1** Split current `channels` UI into two views under
  existing URL roots:
  - `/channels` (Admin "Providers") — current admin-configuring-providers
    flow, with the dense data table reshaped per design-system-v1.
  - New user-facing "Models I can use" — reachable from sidebar's
    Catalog cluster, lives under `/models` (existing route, currently
    admin-leaning); the user-facing slice is the new top-level view,
    admin views become tabs.
- [ ] **2.4.2** Audit upstream cherry-pick risk for `channels/`; write
  a Shape-B note in `features/channels/README.md`.
- [ ] **2.4.3** Backwards-compat: deep links to `/channels?...` from
  v0.2 keep working.

## Phase 2.5 — `dashboard` narrative redesign

- [ ] **2.5.1** Build three narrative charts using
  `@visactor/react-vchart` already installed:
  - Cost over time (line + area, by model family).
  - Model mix (stacked bar, daily / weekly toggles).
  - Error rate distribution (heatmap or grouped bar by status code).
- [ ] **2.5.2** Compact existing metric cards into a single top strip
  (5–6 KPIs max, horizontally scrollable on mobile).
- [ ] **2.5.3** Migrate `/api/status` consumers in `dashboard` to
  `routstack` envelope.

## Phase 2.6 — First-login onboarding

- [ ] **2.6.1** Extend `features/setup/` (currently deployer-only
  first-boot wizard) to cover authenticated user first-login. Detect
  "first login" via `users.created_at == users.last_login_at` or a
  per-user `onboarding_seen` flag (introduce flag if missing — backend
  contract change limited to a single boolean column; **flag this**
  as the *one* allowed backend touch in this plan).
- [ ] **2.6.2** Three steps:
  1. **Create API key** (auto-generates default key with explanation).
  2. **Choose a model** (shows top-N models by current pricing).
  3. **Copy curl** (pre-fills curl with the user's key + chosen model).
- [ ] **2.6.3** Skip-and-do-later affordance; never block product
  access on completion.

## Phase 2.7 — i18n parity + deprecation

- [ ] **2.7.1** Run `bun run i18n:sync`. Resolve any missing keys
  across 6 locales. New keys: navigation cluster labels, command
  palette copy, journey titles, onboarding copy. Aim for parity
  3692 → ~3800–3850 keys.
- [ ] **2.7.2** Mark deprecated keys (legacy system-settings section
  titles superseded by journey titles) in
  `scripts/sync-i18n.mjs` audit output with `[~]` tag. Schedule
  removal in v0.4.0 CHANGELOG.

## Phase 2.8 — Gates + release

- [ ] **2.8.1** Playwright snapshots refresh into
  `routstack-devdocs/checks/visual-baseline-v0.3.0/`.
- [ ] **2.8.2** Run plan-010 `scripts/anti-fingerprint-check.sh`:
  envelope gate F8 should now pass (envelope consumed everywhere).
- [ ] **2.8.3** CTA parity check: walk `v0.3.0-cta-map.md` end-to-end;
  every v0.2.0 CTA reachable.
- [ ] **2.8.4** Bundle-size delta vs v0.2.0: target ≤ +5%. If above,
  investigate — likely command palette indexer needs lazy import.
- [ ] **2.8.5** CHANGELOG entry for `v0.3.0-ia`. Explicitly notes "no
  user-visible feature loss; some click paths changed — see CTA map."

**B-Phase 2 exit gate:**

```
bun run typecheck        # ≤ 68 errors
bun run build            # exit 0
bun run i18n:sync        # parity preserved
playwright snapshots     # captured into v0.3.0 baseline
cta-map.md               # 100% covered
plan-010 F8 envelope gate passes on all consumer screens
```

Cut tag `v0.3.0-ia`.

---

# Out-of-scope follow-ups (becomes plans 012+ if pursued)

- **Visual-regression CI**: Playwright + diff threshold gate wired into
  the build. Sketched in B-Phase 1 task 1.7.1; promoting it to "block
  release on diff > threshold" is plan 012.
- **Plugin / theme marketplace**: token-driven theming opens up
  white-label deployments; design-system-v2 spec would carry that.
- **Dark-mode tuning pass**: design-system-v1 ships dark mode; a
  dedicated polish pass on dense screens is a v0.3.x patch.
- **screenshot-driven release notes generator**: auto-render
  before/after fixture into the release announcement.

# Definition of done

This plan closes when:

1. Both `v0.2.0-redesign` and `v0.3.0-ia` tags are cut and visual-baseline
   fixtures are committed under
   `routstack-devdocs/checks/visual-baseline-v0.{2,3}.0/`.
2. All scope invariants in ADR 0007 hold across both releases.
3. CHANGELOG carries both release entries, each calling out scope and
   non-scope explicitly.
4. `routstack/design-system-v1.md` and `routstack/ia-v1.md` are status
   `Accepted` and referenced by both releases.
5. The `fork-upstream-sync-evaluation` skill's Shape-B note mentions the
   restructured modules (`system-settings`, `channels`, `dashboard`) and
   their feature-level README map.
