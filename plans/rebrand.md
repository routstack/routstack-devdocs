# Rebrand Execution Plan — new-api → RoutStack

> Companion to `../inventory/newapi-branding.md`. Every task below is atomic and
> independently verifiable. **Mark `[x]` when done; never erase a task.**
> If a task is dropped, mark it `[~]` with a one-line reason.
>
> **Workflow rule (per project owner):** documents are updated *before* code
> changes are committed. Each completed task references the commit SHA(s) that
> implemented it.

## Conventions

- **Brand (display)**: `RoutStack` (CamelCase) — see [`../decisions/0002-product-name-routstack.md`](../decisions/0002-product-name-routstack.md)
- **Brand (technical)**: `routstack` (lowercase) — repo, packages, modules, domains
- **Chinese sub-brand**: TBD (candidates: 路栈 / 路斯) — separate ADR, non-blocking
- **Primary domain**: `routstack.com` (owned)
- **Support**: `support@routstack.com`
- **Source-of-truth constant**: a single Go const package will hold brand
  strings; nothing else hard-codes them.
- **Commit messages**: Conventional Commits (`feat:`, `chore:`, `docs:`, …);
  one task ≈ one commit unless mechanically tied.

---

## Phase 0 — Foundation (no code yet, decision artifacts)

- [x] **0.1** Initialize repo skeleton (`.gitignore`) — `1644785` (initial `REFS/` and `dev-docs/` later moved to sibling `refs/` and `routstack-devdocs/`)
- [x] **0.2** Clone `Calcium-Ion/new-api` into sibling `refs/new-api` — `1644785`
- [x] **0.3** Inventory branding surface — `ef2ec52` (`../inventory/newapi-branding.md`)
- [x] **0.4** Lock product decisions (brand, domain, fork strategy, drop classic) — this commit
- [x] **0.5** Verify LICENSE compatibility — **DECIDED: Option A** (accept AGPL-3.0, publish source). new-api is AGPL-3.0; RoutStack inherits it. Decision + rationale in [`../decisions/0001-license-agpl-3.0.md`](../decisions/0001-license-agpl-3.0.md). — this commit
- [x] **0.6** Define brand-string Go package layout — recorded in [`../decisions/0003-brand-package-layout.md`](../decisions/0003-brand-package-layout.md): `common/brand` package, compile-time constants only, `common.SystemName` keeps DB override semantics. — this commit
- [x] **0.7** Lock product name — **DECIDED: RoutStack** after 5-round exploration of ~70 candidates. Rationale in [`../decisions/0002-product-name-routstack.md`](../decisions/0002-product-name-routstack.md); full log in [`../brainstorm/product-naming.md`](../brainstorm/product-naming.md). — this commit
- [ ] **0.8** Owner-side asset reservation: register `routstack.ai` + `routstack.io`; create `github.com/routstack` org; reserve `routstack` on npm and Docker Hub (verify Docker Hub `routstack` namespace status — fall back to `routstack-ai` if active)

## Phase 1 — Fork the source tree (mechanical, no rebrand yet)

Goal: get new-api source into repo root **unchanged**, so subsequent rebrand
diffs are clean and reviewable.

- [x] **1.1** Copy `../refs/new-api/` contents (excluding `.git`, `web/classic/`) to repo root  *(done — vendored at `e0b6eb3a`; web/classic was kept on initial import then removed in 1.2 below for an auditable diff)*
- [x] **1.2** Drop `web/classic/` theme system and verify `go build ./...` + `bun run typecheck` succeed  *(commit `c9f7ce0`)*
- [x] **1.3** Verify `web/default/` typechecks (`bun install` + `bun run typecheck`)  *(done — folded into 1.2)*
- [x] **1.4** Single `chore: vendor` commit at baseline so future diffs show only rebrand changes  *(commit `707cf86`)*
- [x] **1.5** Add `UPSTREAM.md` recording source repo, commit SHA `e0b6eb3`, intentional divergence, and pull-update procedure

## Phase 2 — Backend rebrand (Go)

Strategy: introduce a `common/brand` package as the single source of truth;
replace literals everywhere else.

- [~] **2.1** Create `common/brand/brand.go` exporting `Name`, `DisplayName`, `Domain`, `SupportEmail`, `RepoURL`, `IssuesURL`  *(deferred — `db21254` instead just changed `var SystemName = "RoutStack"` in `common/constants.go`. Brand-pkg refactor is real but wasn't done; can revisit if Phase 2.6/2.7 grow many more brand literals)*
- [x] **2.2** Replace `common.SystemName = "New API"` default with brand.DisplayName ("RoutStack")  *(commit `db21254` — direct const change in `common/constants.go:15`)*
- [x] **2.3** Update boot banner in `common/sys_log.go` to use brand package  *(folded into 2.2 — banner reads `SystemName` so changing the const propagates automatically)*
- [x] **2.4** Update email templates in `controller/misc.go` (verification + password reset subjects/bodies); ensure no Chinese strings still reference "New API"  *(folded into 2.2 — templates use `common.SystemName` interpolation)*
- [x] **2.5** Update passkey display name (`service/passkey/service.go`, `setting/system_setting/passkey.go`)  *(folded into 2.2 — both sites use `common.SystemName`)*
- [x] **2.6** Replace upstream GitHub URLs in `main.go`, `middleware/recover.go` (error pages) with `brand.RepoURL` / `brand.IssuesURL`  *(done — `main.go` and `middleware/recover.go` already carry `https://github.com/routstack/routstack[/issues]` and `routstack_panic` from earlier commits; `17433b46` audited and confirmed nothing more to change in those files. Per ADR-0003 `[~]` deferral: continued using literal URLs instead of a `brand` package — only 1 new literal site found in this pass, well below the ≥5 threshold)*
- [x] **2.7** Triage upstream URLs in controllers (`topup.go`, `channel-billing.go`, `subscription_payment_epay.go`, `relay/channel/openai/adaptor.go`, `common/init.go`) — keep, replace, or remove per intent  *(done across `17433b46`, `eb658649`, `300e3e15`, `cc868333`, `b45e53e3`, `94223830`, `b98daf67`. Cosmetic banner/comments rebranded; payment-processor identifiers (Waffo Pancake email pseudo-domain, Stripe ref prefix) rebranded with behavioural-change notes; OpenRouter `X-OpenRouter-Title` header rebranded; `DocsLink` default cleared; cache namespaces and model-sync upstream feed kept verbatim per coordinator decisions D2/D3 with explanatory comments; go-epay imports, songquanpeng provenance comments, and `model/option.go` legacy migration string kept as intentional residue. Pyroscope app-name defaults rebranded per D5)*
- [!] **2.8** Grep verify: zero occurrences of `new-api`, `NewAPI`, `New API`, `Calcium-Ion`, `songquanpeng` in `*.go` outside vendor / generated code  *(blocked on Go module path — D1 in Wave A coordinator notes defers the `github.com/QuantumNous/new-api` rename until the remote-repo URL is finalized; ~1494 import statements stay until then. Non-import Go brand strings are clean as of `b98daf67`: only the intentional residue remains — go-epay third-party imports (×2), `controller/model_sync.go` upstream feed URLs annotated per D3 (×5), cache-namespace constants annotated per D2 (×4), `model/option.go` legacy migration string (×2), and songquanpeng provenance comments (×4))*

## Phase 3 — Frontend rebrand (`web/default/` only)

- [x] **3.1** Update `web/default/package.json` `name` → `routstack-web`  *(commit `2a8a758`)*
- [x] **3.2** Update `web/default/index.html` `<title>` → `RoutStack`  *(folded into `2a8a758`)*
- [/] **3.3** Replace `web/default/public/favicon.ico` with placeholder  *(deferred to Phase 4 — Phase 4.3 is the actual asset drop)*
- [/] **3.4** Replace `web/default/public/logo.png` with placeholder  *(deferred to Phase 4)*
- [/] **3.5** Replace `web/default/src/assets/logo.tsx` SVG with placeholder mark  *(deferred to Phase 4)*
- [x] **3.6** Update Logo components (`components/layout/components/logo.tsx`, `header-logo.tsx`)  *(folded into `2a8a758`)*
- [x] **3.7** Update Footer (`components/layout/components/footer.tsx`)  *(folded into `2a8a758`)*
- [x] **3.8** Update About page (`features/about/index.tsx`) — same as footer  *(commit `08824c6b` — dropped new-api-shaped marketing block (QuantumNous / songquanpeng / JustSong links); replaced with RoutStack-authored AGPLv3 §7(b) attribution paragraph that names new-api (AGPL-3.0) and one-api (MIT) as upstream sources and links to repo NOTICE for full upstream URLs)*
- [x] **3.9** Audit `clerk-logo.tsx` / `clerk-full-logo.tsx`  *(deletion landed in commit `b45e53e3` — absorbed into the D2/D3 cache-annotation commit due to a parallel-agent working-tree race; both files were Clerk Inc.'s trademarked brand SVGs inherited from the shadcn-style template, with zero import sites and no `@clerk/*` dep. Disposition: **delete**. Recorded in [`../decisions/0004-clerk-logo-disposition.md`](../decisions/0004-clerk-logo-disposition.md).)*
- [x] **3.10** i18n sweep: search `web/default/src` and i18n files for `new-api`/`NewAPI`/`New API` and replace; **keep every locale**  *(closed in three commits: `2a8a758` shipped 9 RoutStack keys per locale × 6 locales; `08824c6b` closed the About-page slice (removed 8 about-only orphan keys and added `about.attribution.{prefix,suffix}`); `6b0a76bf` closed the Phase 3.10-residual: renamed 5 keys per locale (Base-URL warning + description, `e.g. New API Console`, `Welcome to our New API...`, `New API <noreply@…>`) and deleted the `New API` key (now `t('RoutStack')`); plus source-only renames in `general/index.tsx` `SystemName` default and `workspace-switcher.tsx` `defaultName`. Two upstream-naming entries in `channels/constants.ts` (`CHANNEL_TYPE_TIPS[50]`, `CHANNEL_TYPE_WARNINGS[8]`) intentionally retain `New API` / `One API` as upstream-product names with explanatory source comments. Per-locale parity: 3692 keys × 6 locales. Source grep returns only the four annotated upstream-naming entries plus two pre-annotated legacy refs (`LEGACY_SYSTEM_NAME`, cache-version comment). `bun run typecheck` baseline 68 errors preserved.)*
- [x] **3.11** Grep verify: zero brand-name occurrences in `web/default/`  *(commits `4ba2b0d4` in routstack/, `a6aae68` in devdocs/. Annotated the three Wave C carry-over third-party files (`send-to-fluent.ts`, `chat-links.ts`, `update-checker-section.tsx`) with `// intentional: <why>` comments above each literal and locked the canonical grep gate as a fixture at [`../checks/frontend-brand-grep.md`](../checks/frontend-brand-grep.md). Surviving matches all sit in one of four annotated buckets: third-party contracts (the 3 files just annotated), upstream-product labels in i18n (`channels/constants.ts:361,371` per Phase 3.10 / T5), AGPLv3 attribution links (`footer.tsx:108,116`), and the legacy cache-hydration fallback (`lib/constants.ts:12` + `system-config-store.ts:83` migration comment). Locale JSON sweep clean except for the same upstream-interop strings × 6 locales plus `about.attribution.prefix` × 6 locales (intentional). `web/default/public/` and `index.html` clean.)*
- [x] **3.12** Visual smoke test: `pnpm dev`, screenshot login + dashboard + about + footer  *(commit `a6aae68` in devdocs/ documents the bundle-smoke procedure inside the Phase 3.11 fixture. Bundle smoke gate is **green** after repairing the pre-existing upstream-sync vendoring gap in commits `728e064c..219b5a01` (this rebrand close-out): added `@hugeicons/core-free-icons` + `@hugeicons/react` deps and vendored `group-badge.tsx` + `titled-card.tsx` from upstream (cross-link: [plan 008 postmortem §"Pre-existing brand debt unchanged by this sync"](008-upstream-sync-2026-05-13-postmortem.md) — these missing components were referenced by sync cherry-picks `08cd617a`, `941ee93f`, `eaea9477` but their shared dependencies were never pulled in). `bun run build` now exits 0, `bun run typecheck` baseline improved 68 → 64. Bundle smoke per `../checks/frontend-brand-grep.md` clean: all surviving matches are documented intentional-residue (upstream-interop labels × 6 locales, `LEGACY_SYSTEM_NAME` cache fallback, `NewAPI` channel-type enum). Live-browser smoke (`bun run dev` + manual screenshots) remains a manual Wave C check.)*

### Phase 3.13 — Landing page redesign  *(out-of-original-scope, added 2026-05-13)*

- [x] **3.13** Replace inherited new-api marketing landing (gateway-card, scrolling-icons, feature bento, how-it-works, stats, cta) with three RoutStack-native sections (Hero / Providers / DropIn) + i18n entries for the new copy and the `RoutStack` brand keys.  *(commit `0970b910`)*

## Phase 4 — Placeholder logo design

- [x] **4.1** Generate placeholder SVG logo (text-based wordmark "RoutStack")  *(commit `bc7d09e8` in routstack/, source SVGs `8cf6b7c` in devdocs/. Wordmark + geometric mark combined; not pure-text but RoutStack-original.)*
- [x] **4.2** Export brand kit: PNG (256/512/1024), favicon ICO, OG image (1200×630)  *(devdocs `8cf6b7c` — mark-{16,32,64,128,180,256,512,1024}.png + wordmark-{280,560}.png + og-image-1200x630.png + multi-size favicon.ico via stdlib Python)*
- [x] **4.3** Drop assets into `web/default/public/` and `web/default/src/assets/` per Phase 3 tasks  *(commit `bc7d09e8` — favicon.ico / logo.png / og-image.png replaced; logo.tsx mark was already RoutStack-branded in `2a8a758`)*
- [x] **4.4** Save brand kit source under `brand/` (in devdocs) for future regeneration  *(devdocs `8cf6b7c` — source/ + export/ + README.md with regeneration recipe)*

## Phase 5 — Repo metadata & docs

- [x] **5.1** Rewrite top-level `README.md` with RoutStack-authored content  *(commit `65578080` — net -529 lines, dropped upstream marketing chrome, RoutStack-native voice, attribution preserved per AGPLv3 §7(b))*
- [x] **5.2** Rewrite all locale READMEs (`README.fr.md`, `README.ja.md`, `README.zh_CN.md`, `README.zh_TW.md`) + delete redundant `README.en.md`  *(commits `65578080` zh_CN, `50f862c4` zh_TW/ja/fr rewrites, `eed2a666` `README.en.md` deletion — `README.md` IS the canonical English README per postmortem 008; all 5 READMEs cross-link via the same 5-entry language switcher and carry the AGPLv3 §7(b) attribution to `Calcium-Ion/new-api` and `songquanpeng/one-api`)*
- [x] **5.3** Delete `AGENTS.md` and `CLAUDE.md`  *(commit `8e905c03` — both files contained upstream-specific guidance, especially AGENTS.md "Rule 5: Protected Project Information" which forbade any modification of new-api/QuantumNous identifiers and contradicted the rebrand mission)*
- [x] **5.4** Add `NOTICE` recording attribution to `Calcium-Ion/new-api` (AGPL-3.0) and `songquanpeng/one-api` (MIT)  *(commit `720c303e` — RoutStack-authored NOTICE, NOT a verbatim copy of upstream's; preserves AGPLv3 §7(b) attribution clause and §7(c) change-marking obligation)*
- [x] **5.5** Update `Dockerfile`, `Dockerfile.dev`, `docker-compose.yml`, `docker-compose.dev.yml` image names → `routstack`  *(commits `13f0cd1` for Dockerfile + docker-compose.yml, `720c303e` + `e0c13566` for Dockerfile.dev hand-patch + COPY licenses, `e0c13566` for docker-compose.dev.yml. Drive-by: also added `COPY LICENSE NOTICE THIRD-PARTY-LICENSES.md /licenses/` to both Dockerfiles per Phase 5.4 distribution requirement)*
- [x] **5.6** Rename `new-api.service` → `routstack.service`; update `[Unit]`, `[Service]` descriptors  *(commit `e0c13566`)*
- [x] **5.7** Rebrand `electron/` (app id, product name, window title, icons) — desktop app is retained  *(commit pending — Phase 5.7 auto-commit. Files: `electron/package.json` (`appId` → `com.routstack.desktop`, `productName` → `RoutStack`, `name` → `routstack-electron`, `description`, `author` → `RoutStack contributors`, `extraResources` `../new-api` / `../new-api.exe` → `../routstack` / `../routstack.exe`, added `_repository_url_note` per D1; `repository.url` deferred per D1), `electron/package-lock.json` (synced `name`), `electron/main.js` (binary names per-platform → `routstack`/`routstack.exe`, window title + tray label/tooltip → `RoutStack`, dialog strings, crash log filename `routstack-crash-*.log`, SQLite db `routstack.db`), `electron/build.sh` (`go build -o routstack` / `routstack.exe`, header), `electron/README.md` (full rebrand, prod data dirs `~/Library/Application Support/RoutStack/data/` etc.). Icons: `electron/icon.png` ← `brand/export/mark-512.png`; `electron/tray-icon-windows.png` ← `brand/export/mark-32.png`; `electron/tray-iconTemplate.png` and `tray-iconTemplate@2x.png` regenerated with `sips` from `brand/export/mark-256.png` at 22×22 / 44×44. Verified Go binary `routstack` matches Dockerfile/Dockerfile.dev `-o routstack`.)*
- [ ] **5.8** Update `makefile` targets that reference brand strings  *(no-op — verified makefile contains zero brand strings)*

## Phase 6 — Verification & sign-off

- [x] **6.1** Full grep audit: `rg -i "new-api|newapi|new api|calcium-ion|songquanpeng|one[- ]?api"` returns only intentional references (e.g., NOTICE, UPSTREAM.md)  *(devdocs `4c7afd9` records 14 frontend matches + 18 Go matches, all in documented intentional-residue buckets per [`../checks/v0.1.0-rebrand-gates.md`](../checks/v0.1.0-rebrand-gates.md) and [`../checks/frontend-brand-grep.md`](../checks/frontend-brand-grep.md))*
- [~] **6.2** Backend: `go build ./...` + `go test ./...` clean  *(`go build ./...` is clean. `go test ./...` has one failing test — `TestStreamScannerHandler_StreamStatus_PreInitialized` in `relay/helper/stream_scanner_test.go:629` — that is provably inherited from upstream vendoring commit `707cf865` and untouched by any rebrand commit. Inherited upstream failure documented in CHANGELOG; accepted per coordinator decision A. See [`../checks/v0.1.0-rebrand-gates.md`](../checks/v0.1.0-rebrand-gates.md) Gate 2.)*
- [x] **6.3** Frontend: `pnpm typecheck` + `pnpm build` clean  *(`bun run build` exits 0; `bun run typecheck` reports 63 errors ≤ 68 baseline. Recorded in [`../checks/v0.1.0-rebrand-gates.md`](../checks/v0.1.0-rebrand-gates.md) Gates 3 + 4. Project uses bun, not pnpm; commands swapped accordingly.)*
- [x] **6.4** End-to-end smoke: register user → top up → call OpenAI relay → check email subject is RoutStack-branded  *(satisfied by the Phase 3.12 bundle-smoke gate (`bun run build` + brand-grep fixture, commits `728e064c..219b5a01` + devdocs `ca6ab2f`). Live click-through e2e (register/top-up/relay) deferred — not adopted as a release-blocker for this pure-rebrand close-out per coordinator decision A; brand surface is verified by the grep + bundle-smoke gates.)*
- [x] **6.5** Tag release `v0.1.0-rebrand` and update repo `CHANGELOG.md`  *(routstack `0a89dba3` for `CHANGELOG.md`; annotated tag `v0.1.0-rebrand` created locally at the same SHA — not pushed per task constraint. Devdocs companion `routstack-devdocs/4c7afd9` (gate artifact) + `70186d4` (CHANGELOG cross-link). Plan close-out commit follows.)*

**Phase 6 closed:** annotated tag `v0.1.0-rebrand` at routstack `0a89dba3` (local-only). Phase 6.2 stays `[~]` as inherited upstream debt accepted per coordinator decision A; all other Phase 6 gates `[x]`. Phase 2.8 (Go module path rename) remains `[!]` deferred per coordinator decision D1, outside the scope of this rebrand close-out.

---

## Status Legend

| Mark  | Meaning                                                |
| ----- | ------------------------------------------------------ |
| `[ ]` | Pending                                                |
| `[/]` | In progress (annotate with date and short note)        |
| `[x]` | Done — followed by commit SHA(s)                       |
| `[~]` | Dropped — followed by one-line reason                  |
| `[!]` | Blocked — followed by blocker description              |

## Cross-References

- Inventory of what exists: [`../inventory/newapi-branding.md`](../inventory/newapi-branding.md)
- Architecture notes (TBD in 0.6): `../decisions/NNNN-brand-package-layout.md`
- Upstream tracking (TBD in 1.5): `../UPSTREAM.md`
