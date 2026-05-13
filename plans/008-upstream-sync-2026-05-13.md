# Plan 008 — Upstream Sync Triage (new-api → RoutStack)

> Generated: 2026-05-13
> Vendor baseline: `e0b6eb3a` (new-api 2026-04-29)
> Upstream HEAD at fetch time: `aa56667b` (51 commits ahead, 999 files, +57841 / -14473)
> Local main HEAD before triage: `0970b910` (RoutStack landing redesign)

## Triage rules

Per `UPSTREAM.md` §"Pulling updates from upstream", we **do not** `git merge upstream/main`. Each commit is classified into one of:

| Label | Action | Rationale |
|---|---|---|
| 🟢 **TAKE** | Cherry-pick file-by-file (`git checkout upstream/main -- <path>`) and re-grep | Safe: backend/relay fix, narrow scope, no brand surface |
| 🟡 **REVIEW** | Read diff, then decide subset; usually drop UI churn but keep i18n / fix bits | UI redesigns conflict with our landing & sidebar tweaks |
| 🔴 **SKIP** | Do not pull | `web/classic/` (deleted in RoutStack), upstream brand strings, tooling we don't want |
| ⚫ **DEFER** | Postpone — needs separate plan | Big refactors that interact with intentional divergence |

## Decision matrix (51 commits, oldest → newest)

| # | SHA | Action | Title | Reasoning |
|---|---|---|---|---|
| 1 | `3b592895` | 🟢 TAKE | fix: required marker styling | 1 file, default-UI, low risk |
| 2 | `b44faec6` | ⚫ DEFER | feat(ui): channel editor full param override | 15 files default-UI; conflicts with our channel UI bias; standalone plan |
| 3 | `b2232f43` | 🟡 REVIEW | feat(ui): system settings sidebar + frontend theme switcher | "frontend theme switcher" assumes web/classic exists → must filter |
| 4 | `2f863704` | 🟢 TAKE | fix: 默认主题 API 密钥分组行为 | bugfix, 5 files default-UI |
| 5 | `9b0ec8ed` | 🟢 TAKE | fix: use post for email binding | 2 files, security/correctness fix |
| 6 | `8bff6910` | ⚫ DEFER | feat(ui): reusable dashboard + log controls | new abstractions; lands as part of #18 redesign anyway |
| 7 | `8f3c41ae` | ⚫ DEFER | feat(ui): improve table controls + analytics filters | 35 files; better wait until #18 redesign decision |
| 8 | `5f86839c` | 🟢 TAKE | fix: tiered pricing number input | 1 file bugfix |
| 9 | `987b7ecd` | 🟢 TAKE | **fix(vertex): honor custom base_url as gateway prefix** | relay/provider bugfix, 3 files; high value |
| 10 | `d2b30dfc` | ⚫ DEFER | feat(ui): redesign model square pricing | 34 files; visual redesign; part of bigger UI wave |
| 11 | `aa730395` | 🔴 SKIP | fix(ui): polish landing page and navigation | **directly conflicts with our landing redesign** (just shipped) |
| 12 | `d46df94f` | ⚫ DEFER | feat(ui): mobile responsive layouts | 84 files; touches every page; bundle with #18 |
| 13 | `938dc952` | 🟡 REVIEW | fix(web): tiered pricing Base64 decode + label | classic:9 + default:5 → take only the default-UI hunks |
| 14 | `dac55f0f` | 🔴 SKIP | feat(ui): add classic frontend switch | 9 files all in `web/classic/` — irrelevant, our classic gone |
| 15 | `8b2b03d2` | ⚫ DEFER | **MEGA: unified UI overhaul, Base UI migration, theme presets, rankings dashboard, table toolbar refactor** | **302 default-UI files** — this is the rebase-or-rebuild fork-in-road; needs its own plan, possibly fresh re-vendor |
| 16 | `9acf5fec` | 🟡 REVIEW | feat: collect model performance metrics | spans backend(7)+default-UI(14)+main.go; backend bits OK, UI conflicts with #15 |
| 17 | `0f9f094a` | ⚫ DEFER | feat(default): reorganize system settings pricing UI | depends on #15 |
| 18 | `f8cf9c57` | 🟡 REVIEW | feat(default): real rankings data | backend(7) safe; UI(30) blocked by #15 |
| 19 | `dc8deb0c` | 🟢 TAKE | fix: enable channel table server-side sorting | bugfix backend(2)+UI(7) |
| 20 | `446a8420` | 🟢 TAKE | fix(default): subscription payment display | 3-file bugfix |
| 21 | `dede1e29` | 🟡 REVIEW | fix(default): improve billing settings forms | 17 files; bugfix flavor but lots of touch — read first |
| 22 | `ee190b60` | 🟢 TAKE | docs(security): bulk reporting policy | 1 file in `.github/`; safe; brand-strip needed |
| 23 | `5c793d79` | 🟡 REVIEW | refactor: move top_up_link from status to topup info API | classic(1)+controller(2); take controller hunks only |
| 24 | `38a3314b` | 🟢 TAKE | **fix: preserve OpenAI image edit reference fields** | dto+relay/provider fix, 3 files; high value |
| 25 | `d98f0e8a` | ⚫ DEFER | fix: migrate select to Base UI items API | 38 files; coupled to #15 Base UI migration |
| 26 | `e8cfb546` | ⚫ DEFER | feat(default): model performance badges | depends on #16/#18 |
| 27 | `a7d019e3` | ⚫ DEFER | feat(default): redesign dashboard overview | 30 files; visual redesign |
| 28 | `abc255dd` | 🟢 TAKE | fix(default): SectionPageLayout description hidden | 1 file fix |
| 29 | `415d21d0` | 🟡 REVIEW | refactor(layout): rename workspace switcher to "system brand" | **brand surface** — conflict-prone; must hand-translate to RoutStack constants |
| 30 | `a7475a1e` | ⚫ DEFER | fix(web): align UI and charts with theme tokens | 19 files; depends on #15 theme presets |
| 31 | `c19d5aa6` | ⚫ DEFER | feat: model performance metrics on dashboard | depends on #16/#18 |
| 32 | `948780e3` | ⚫ DEFER | fix(theme): align UI controls with global radius tokens | 64 files; depends on #15 |
| 33 | `560ba57c` | 🟡 REVIEW | feat: DeepChat deeplink support | 9 files; classic(3) drop, default-UI(5) read first |
| 34 | `d146e45e` | 🔴 SKIP | chore(web/default): copyright header tooling | **865 files** — adds new-api/QuantumNous copyright headers across the tree; lethal to our brand if pulled |
| 35 | `543cc64e` | 🟢 TAKE | feat(licenses): add LICENSE/NOTICE/THIRD-PARTY-LICENSES to Docker | overlaps with our Phase 5.4; **adopt their NOTICE structure as basis** |
| 36 | `5fa103fa` | 🟢 TAKE | fix: exclude THIRD-PARTY-LICENSES from .dockerignore | trivial follow-on to #35 |
| 37 | `ba474393` | 🟡 REVIEW | fix(default): resolve v1 frontend issue regressions | 27 files; only take if we adopt #15, otherwise skip |
| 38 | `19fc384e` | 🟡 REVIEW | feat(performance): update performance metrics handling | classic(9)+default(20)+docs(6); take backend slice if any |
| 39 | `03d53732` | ⚫ DEFER | fix(default): performance health panel layout | depends on #38 |
| 40 | `3057f04a` | 🟢 TAKE | fix(wallet): topup gateway flags from topupInfo | bugfix; pairs with #23 |
| 41 | `7fe896d2` | 🟢 TAKE | fix: getUserGroups respects GroupGroupRatio | 1 file logic fix |
| 42 | `2b89989f` | 🟢 TAKE | fix(default): support DropdownMenuItem onSelect | 4 files small fix |
| 43 | `fde2cac9` | 🟢 TAKE | fix(web/default): guard playground messages against legacy classic shape | bugfix; ironically protects against classic remnants |
| 44 | `469d3747` | 🟡 REVIEW | fix: default ui triage (#4802) | spans backend-core+misc+controller+default-UI(14); read first |
| 45 | `3856b9d2` | 🔴 SKIP | chore(deps): axios bump in **web/classic** | classic only |
| 46 | `428e3d91` | 🟡 REVIEW | chore: refresh related resources | classic(1)+default(10)+docs(6); brand-grep mandatory |
| 47 | `aa56667b` | 🟢 TAKE | **feat: track upstream request ID + prevent response header override** | backend+relay/provider feature; 6 files; observability win |

**Skipped from index numbering (merge commits, already counted):** `5114ad06` (#11 vertex merge → already represented by #9), `95648353` (#5 email merge), `22fd1741` (#5 email merge), `a720064d` (intra-fork merge).

## Action summary

| Action | Count | Notes |
|---|---|---|
| 🟢 TAKE | **18** | All low-risk bugfixes + 4 high-value features (vertex base_url, image edit refs, request ID tracking, NOTICE structure) |
| 🟡 REVIEW | 11 | Need eyeballs on each diff before partial cherry-pick |
| 🔴 SKIP | 4 | classic-only, landing-conflict, copyright header injection |
| ⚫ DEFER | 14 | Wait for the "UI overhaul vs re-vendor" decision (commit #15 `8b2b03d2`) |

## The 🟢 TAKE list (execution order, dependencies first)

Recommended cherry-pick sequence — backend safer first, then frontend:

```
# Backend / relay (highest value, narrowest blast radius)
git checkout upstream/main -- relay/channel/vertex/      # 987b7ecd
git checkout upstream/main -- dto/openai_image.go relay/channel/openai/image_*.go  # 38a3314b — verify exact files
git checkout upstream/main -- common/request_id*.go relay/relay-text.go  # aa56667b — verify exact files

# Backend bugfixes
git checkout upstream/main -- controller/topup.go relay/...  # 3057f04a
git checkout upstream/main -- model/user.go service/...      # 7fe896d2
git checkout upstream/main -- controller/channel*.go         # dc8deb0c (backend slice)
git checkout upstream/main -- controller/payment*.go         # 446a8420 (backend slice if any)

# Licenses (Phase 5.4 alignment) — biggest single-take
git checkout upstream/main -- LICENSE NOTICE THIRD-PARTY-LICENSES.md Dockerfile .dockerignore  # 543cc64e + 5fa103fa
# REQUIRED post-step: replace QuantumNous/Calcium-Ion strings in NOTICE with RoutStack chain

# Frontend bugfixes (small, safe)
git checkout upstream/main -- web/default/src/...  # 3b592895, 2f863704, 9b0ec8ed, 5f86839c, 938dc952(default-only), abc255dd, 2b89989f, fde2cac9, 5c793d79(controller-only)

# Security policy
git checkout upstream/main -- .github/SECURITY.md  # ee190b60
```

**After every cherry-pick group**, mandatory:

```bash
rg -i "new[- ]?api|newapi|calcium-ion|songquanpeng|quantumnous" <pulled_paths>
go build ./...
```

If grep hits, fix to `common/brand` constants before commit. If build breaks, abort and revert that file group.

## The big decision blocking ⚫ DEFER bucket

Commit **#15 `8b2b03d2`** ("unified UI overhaul — Base UI migration, theme presets, rankings dashboard, table toolbar refactor", **302 default-UI files**) is the fork-in-road:

- **Path A (rebase-onto-overhaul)**: take #15 + everything that depends on it (#7, #10, #12, #16-18, #25-27, #30-32, #37-39). RoutStack stays in lockstep with new-api UI; our landing redesign needs to be re-applied on top of new sidebar/dashboard primitives. Estimated 1-2 days work.
- **Path B (fork the UI for real)**: skip #15 and everything depending on it. RoutStack UI permanently diverges. Future upstream syncs become harder (fewer file-level cherry-picks possible).
- **Path C (re-vendor, re-rebrand)**: treat upstream HEAD as a new vendor baseline (`git checkout upstream/main -- :/!web/classic`), re-apply RoutStack rebrand on top. Estimated 2-3 days. Cleanest long-term, biggest one-shot cost.

Recommend **deciding Path A vs B vs C in a separate session** before touching the ⚫ DEFER bucket. The 🟢 TAKE batch above is independent and can land first.

## Next step

After your sign-off, I'll execute the 🟢 TAKE batch (18 commits → ~10 cherry-pick groups), commit each group separately with `chore(upstream-sync): cherry-pick <sha> — <one-line>` and a final tally commit. ETA ~30 min.

🟡 REVIEW bucket needs your eyes (11 diffs × ~2 min each = 20 min). I'll lay them out one at a time.

⚫ DEFER bucket waits for the Path A/B/C decision.
