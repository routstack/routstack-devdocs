# Plan 009 — Upstream Sync Triage (2026-05-14)

> Generated: 2026-05-14
> Continues from: [plan 008](008-upstream-sync-2026-05-13.md) + [postmortem](008-upstream-sync-2026-05-13-postmortem.md)
> Previous fetch baseline: `aa56667b` (plan 008 last commit, 🟢 TAKE)
> Upstream HEAD at fetch time: `18282e61` (4 new commits since plan 008)
> Local main HEAD before triage: `0a89dba3` (v0.1.0-rebrand close-out)
> Working branch: `sync/009-2026-05-14`

## Why this plan exists

Upstream `Calcium-Ion/new-api` pushed 4 more commits late on 2026-05-13 after we closed plan 008 + tagged `v0.1.0-rebrand`. Catch up while the muscle memory is fresh.

## Triage rules (unchanged from plan 008)

Per `UPSTREAM.md` §"Pulling updates from upstream" — RoutStack is a Shape-B vendored fork, **no `git merge upstream/main`**. Cherry-pick by area, brand-grep every staged file before commit.

| Label | Action |
|---|---|
| 🟢 **TAKE** | Cherry-pick (path-prune `web/classic/` if needed), brand-grep, commit with `-x` |
| 🟡 **REVIEW** | Read diff, then partial cherry-pick |
| 🔴 **SKIP** | Do not pull |
| ⚫ **DEFER** | Postpone — record reason |

## The 4 commits

| # | SHA | Action | Title | Reasoning |
|---|---|---|---|---|
| 1 | `0526a226` | ⚫ DEFER | **feat: require compliance confirmation for paid features** | 57 files / +1806 -216. Tried two-pass cherry-pick. **Both passes blocked by missing prerequisites in RoutStack base:** (a) Frontend depends on `web/default/src/features/system-settings/billing/{index,section-registry}.tsx` and `PaymentSetting.jsx` which were introduced by plan-008-deferred commits `0f9f094a` + `dede1e29` (system-settings UI reorg) — those files don't exist in our tree. (b) Backend Go hunks reference `paymentReturnPath` helper which lives in `controller/return_path.go` + `service/return_path.go`, added by plan-008-`469d3747` (🟡 REVIEW, not pulled). Cherry-pick gives 11 `undefined: paymentReturnPath` build errors. Conclusion: this commit transitively depends on plan-008-deferred Wave-B Base-UI items. Bundle it with the Wave-B sprint when we tackle `8b2b03d2` + `469d3747` + `0f9f094a` + `dede1e29` together. Worktree reset, no commit. |
| 2 | `51b5cbe1` | 🔴 SKIP | fix: prevent combobox over-filtering on focus (#4829) | Fixes a regression introduced by upstream's own newer `combobox-input.tsx` rewrite that added `searchValue` / `selectedOption` / `allowCustomValue` state. RoutStack still carries the **simpler pre-rewrite combobox** (filters directly off `value`, no `searchValue` state). The bug being fixed does not exist in our codebase. Cherry-pick attempt produced expected conflict at line 140 confirming the state-machine divergence. |
| 3 | `3e588b4d` | ⚫ DEFER | chore(deps-dev): bump ip-address 10.1→10.2 in /electron (#4811) | RoutStack rebranded `electron/package.json` + lockfile (Phase 5.7 `c70d82eb`). Need to re-resolve our renamed lockfile; bundle with next electron deps batch instead of one-off. |
| 4 | `18282e61` | 🔴 SKIP | chore(deps): update axios 1.15.0→1.15.2 | **Only touches `web/classic/bun.lock`** which RoutStack deleted. Patch would be no-op or conflict. |

## Action summary

| Action | Count |
|---|---|
| 🟢 TAKE | 0 |
| ⚫ DEFER | 2 |
| 🔴 SKIP | 2 |

**This sync sprint is a no-op for the working tree.** All 4 upstream commits are either upstream-only regressions (51b5cbe1, 18282e61) or transitively depend on plan-008-deferred Wave-B Base-UI commits (0526a226, 3e588b4d).

The plan still has value as a recorded decision artifact:
1. Future-us knows we evaluated all 4 commits and the reasoning
2. The `paymentReturnPath` / `billing/section-registry.tsx` dependency chain is documented for the eventual Wave-B sprint
3. The `combobox-input.tsx` state-machine divergence is recorded — next time we sync, we can SKIP-on-sight similar fixes to that file until we adopt the upstream rewrite

## Execution order

No-op. Plan committed to devdocs. Branch `sync/009-2026-05-14` carries only the `.gitignore` housekeeping commit (`.intent/` exclusion); merge that one commit into `main` and discard the branch.

## Per-commit execution notes

### `0526a226` — compliance confirmation (DEFERRED, dependency chain)

Attempted two passes:

**Pass A — full cherry-pick `-n`:** 14 `web/classic/*` modify/delete conflicts (expected — we deleted classic), 2 `web/default/src/features/system-settings/billing/*` modify/delete conflicts, 8 content conflicts in `web/default/.../wallet/*` and `i18n/locales/*.json`.

Inspection of the 2 `billing/*` files showed they **don't exist in our tree at all** — git interprets their absence as "deleted in HEAD". They were introduced by plan-008-DEFER commits `0f9f094a feat(default): reorganize system settings pricing UI` and `dede1e29 fix(default): improve billing settings forms`. The compliance gate's `section-registry.tsx` patches add `complianceConfirmed` / `complianceDefaults` props — concrete dependencies on those deferred files.

**Pass B — backend-only path-scoped checkout:** `git checkout 0526a226 -- controller/{option,payment_compliance,payment_webhook_availability,redemption,subscription,subscription_payment_*,topup,user}.go i18n/{keys.go,locales/*.yaml} model/user.go router/api-router.go setting/operation_setting/payment_setting.go` — staged 18 files clean. Brand-grep gate passed (only `github.com/QuantumNous/new-api` import hits, all expected per Phase 2.8 D1 deferral).

But `go build ./...` produced **11 `undefined: paymentReturnPath` errors** in `controller/subscription_payment_epay.go`, `controller/subscription_payment_stripe.go`, `controller/topup.go`. `paymentReturnPath` lives in upstream `controller/return_path.go` + `service/return_path.go`, added by **plan-008-`469d3747` fix: defaut ui triage (#4802)** which we labeled 🟡 REVIEW and did not pull.

`469d3747` itself bundles `common.ThemeAwarePath` (Go) with `web/default/src/features/home/components/sections/hero.tsx` + playground UI changes — i.e. it's a Wave-B Base-UI cluster commit too. Pulling its Go-only slice would work but couples us further to the deferred UI work.

**Decision:** worktree reset, no commit. Bundle this commit with the Wave-B Base-UI sprint when `8b2b03d2` + `469d3747` + `0f9f094a` + `dede1e29` are finally tackled together.

### `51b5cbe1` — combobox over-filter fix (SKIPPED)

Attempt produced conflict. Inspection of RoutStack's `combobox-input.tsx` shows it filters directly off `value` (no `searchValue` state machine). Upstream's fix targets a `setSearchValue(allowCustomValue ? value : '')` line that does not exist in our tree. The bug being fixed does not apply. `git cherry-pick --abort` performed; no commit.

### `3e588b4d` — electron `ip-address` bump (DEFERRED, no work)

No attempt. RoutStack's `electron/package*.json` were renamed in Phase 5.7 (`c70d82eb`); applying an upstream lockfile patch onto our rebranded lockfile would touch the `name`/`description` rebrand. Defer to next electron deps batch where we re-run `bun install` from scratch.

### `18282e61` — `web/classic/bun.lock` axios bump (SKIPPED, no work)

`web/classic/` deleted in RoutStack (`c9f7ce06`). Nothing to apply.

## Acceptance criteria

- [x] Plan committed to `routstack-devdocs/`
- [x] `51b5cbe1` evaluated → 🔴 SKIP (upstream-only regression, bug does not exist in RoutStack)
- [x] `0526a226` evaluated → ⚫ DEFER (transitively depends on plan-008 Wave-B Base-UI commits `469d3747` + `0f9f094a` + `dede1e29`)
- [x] `3e588b4d` evaluated → ⚫ DEFER (next electron deps batch)
- [x] `18282e61` evaluated → 🔴 SKIP (web/classic only, deleted in RoutStack)
- [ ] Branch `sync/009-2026-05-14` merged into `main` (only commit is `.gitignore` housekeeping; carries no upstream sync)
- [ ] `routstack/CHANGELOG.md` left alone — no functional change to record

## Out of scope (DEFER list)

- `0526a226` compliance gate — bundle into Wave-B Base-UI sprint
- `3e588b4d` electron ip-address bump — bundle into next electron deps batch
- `469d3747` fix: defaut ui triage — already plan-008 DEFER, now confirmed dependency for `0526a226`
- `0f9f094a` + `dede1e29` system-settings billing reorg — already plan-008 DEFER, now confirmed dependency for `0526a226`
- `8b2b03d2` 302-file mega Base UI refactor — already plan-008 DEFER
- Remaining plan-008 🟡 REVIEW commits — separate evaluation

## Lessons recorded

1. **Re-grep upstream commits for hidden symbol dependencies before cherry-picking.** `0526a226`'s commit message says "compliance gate" but its `topup.go` patch uses `paymentReturnPath`, an undocumented helper added by `469d3747`. Phase-1 inventory should grep new identifiers in the commit's `+` lines against the fork tree before classification.
2. **`modify/delete` conflicts on `web/default/src/features/...` paths in a vendored fork mean the path was never in the fork's vendor baseline.** Treat them as "structural dependency on a previously-deferred commit", not as "we removed this on purpose".
3. **Backend-only path-scoped cherry-pick is a useful triage tool** for evaluating frontend-backend bundled commits, but always run `go build ./...` (with the frontend `dist` stub) before committing — symbol dependencies cross package boundaries.
