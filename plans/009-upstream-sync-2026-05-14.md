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
| 1 | `0526a226` | 🟡 REVIEW → 🟢 TAKE-with-path-prune | **feat: require compliance confirmation for paid features** | 57 files / +1806 -216. Touches `web/classic/` (deleted in RoutStack — must path-prune those 8 files). Touches `payment-settings-section.tsx` where RoutStack rebranded Stripe/Waffo/epay strings — high collision risk; review hunks. High value: payment compliance gate is commercially relevant. |
| 2 | `51b5cbe1` | 🟢 TAKE | fix: prevent combobox over-filtering on focus (#4829) | 1 file / 1 line `web/default/src/components/ui/combobox-input.tsx`. Trivial. |
| 3 | `3e588b4d` | ⚫ DEFER | chore(deps-dev): bump ip-address 10.1→10.2 in /electron (#4811) | RoutStack rebranded `electron/package.json` + lockfile (Phase 5.7 `c70d82eb`). Need to re-resolve our renamed lockfile; bundle with next electron deps batch instead of one-off. |
| 4 | `18282e61` | 🔴 SKIP | chore(deps): update axios 1.15.0→1.15.2 | **Only touches `web/classic/bun.lock`** which RoutStack deleted. Patch would be no-op or conflict. |

## Action summary

| Action | Count |
|---|---|
| 🟢 TAKE | 2 (one with path-prune) |
| ⚫ DEFER | 1 |
| 🔴 SKIP | 1 |

## Execution order

Cheapest-first to verify toolchain:

1. **Sprint S1** — Cherry-pick `51b5cbe1` (combobox, 1 line)
2. **Sprint S2** — Cherry-pick `0526a226` with path-prune of `web/classic/*` + brand-grep gate on the staged diff
3. **Sprint S3** — Verification: `bun run build`, `bun run typecheck`, brand-debt grep gate, `go build ./...`
4. **Sprint S4** — Update CHANGELOG; tag follow-on if any

## Per-commit execution notes

### `51b5cbe1` — combobox over-filter fix

```bash
git cherry-pick -x 51b5cbe1
# expect clean apply — 1 line in web/default/src/components/ui/combobox-input.tsx
```

Brand-grep gate is trivial (no upstream-name in a 1-line ui fix).

### `0526a226` — compliance confirmation (the big one)

Strategy: **stage in two passes**:

1. **Pass A — pull all hunks except `web/classic/*`**:
   ```bash
   git cherry-pick -n -x 0526a226
   # if it complains about web/classic paths missing (they should — those files are deleted in RoutStack):
   git reset HEAD -- 'web/classic/**'
   git checkout -- 'web/classic/**' 2>/dev/null || true   # restore deletion
   ```

2. **Pass B — brand-grep gate on the staged diff**:
   ```bash
   # the 5 brand patterns from rebrand verification + payment-processor rebrand patterns
   git diff --cached | grep -E '^\+' | \
     grep -iE 'new-api|newapi|new api|calcium-ion|songquanpeng|quantumnous' \
     | grep -vE 'intentional:|LEGACY_SYSTEM_NAME|i18n source-key'
   # MUST be empty. Any hit blocks the commit.
   ```

3. **Pass C — payment-processor rebrand re-check**:
   ```bash
   # we previously rebranded Stripe ref prefix to 'routstack-ref-' (commit cc868333)
   # and Waffo fallback email to '...@routstack.local' (commit 300e3e15)
   git diff --cached -- '**/payment-settings-section.tsx' \
                       '**/subscription_payment_*.go' \
                       '**/topup.go' \
                       | grep -E '^[-+].*?(new-api|newapi)'
   # if any hit appears here, hand-resolve to keep RoutStack constants
   ```

4. **Pass D — commit**:
   ```bash
   git commit -m "$(cat <<'EOF'
   chore(upstream-sync): cherry-pick 0526a226 — feat: require compliance confirmation for paid features

   Imported upstream's payment compliance acknowledgement gate for payment,
   redemption, subscription, and invitation reward flows.

   Path-pruned web/classic/ hunks (RoutStack deleted classic theme in c9f7ce06).

   Brand-grep gate clean. Payment-processor rebrand strings (Stripe ref prefix
   'routstack-ref-', Waffo fallback email '@routstack.local') preserved.

   (cherry picked from commit 0526a226 — partial, web/classic excluded)
   EOF
   )"
   ```

## Acceptance criteria

- [ ] Plan committed to `routstack-devdocs/` before any cherry-pick (single commit)
- [ ] `51b5cbe1` cherry-picked clean
- [ ] `0526a226` cherry-picked with `web/classic/` pruned, brand-grep gate green, payment-rebrand strings preserved
- [ ] `bun run build` exits 0
- [ ] `bun run typecheck` ≤ 63 errors (current baseline)
- [ ] `go build ./...` exits 0
- [ ] Branch `sync/009-2026-05-14` ready to merge into `main`
- [ ] `routstack/CHANGELOG.md` v0.1.0-rebrand frozen; new entry under "Unreleased" notes the upstream commits absorbed

## Out of scope (DEFER list)

- `3e588b4d` electron ip-address bump — wait for next electron deps batch
- Plan 008 ⚫ DEFER items (14 commits including `8b2b03d2` 302-file Base UI refactor) — separate plan when ready
- Plan 008 🟡 REVIEW remnants — separate evaluation
