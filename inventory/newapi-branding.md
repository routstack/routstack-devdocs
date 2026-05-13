# Rebrand Inventory — new-api → RoutStack

> Source of truth for all branding elements that must be replaced when forking
> `Calcium-Ion/new-api` into our own product. Compiled from a scan of
> `../refs/new-api` at commit `e0b6eb3`.

## 1. Scope

We are forking [`Calcium-Ion/new-api`](https://github.com/Calcium-Ion/new-api)
(itself a fork of [`songquanpeng/one-api`](https://github.com/songquanpeng/one-api))
and rebranding the result. **Functionality (including billing/quota) stays
intact**; only branding elements change.

## 2. Keyword Footprint

Counts are *file* counts inside `../refs/new-api` (excluding `.git`, `node_modules`).

| Keyword       | Files | Nature                          |
| ------------- | ----- | ------------------------------- |
| `new-api`     | 458   | Current brand (kebab)           |
| `NewAPI`      | 152   | Current brand (PascalCase)      |
| `New API`     | 55    | Current brand (display name)    |
| `One API`     | 30    | Ancestor project leftover       |
| `one-api`     | 16    | Ancestor project leftover       |
| `OneAPI`      | 19    | Ancestor project leftover       |
| `Calcium-Ion` | 17    | new-api maintainer              |
| `songquanpeng`| 14    | One API original author         |

## 3. Backend (Go) — Concentrated Touch Points

Brand strings are mostly funneled through a single constant `common.SystemName`,
which makes the backend low-effort.

| File                               | What                                                          |
| ---------------------------------- | ------------------------------------------------------------- |
| `common/constants.go:16`           | `var SystemName = "New API"` — **single source of truth**     |
| `common/sys_log.go:50`             | Boot banner uses `SystemName`                                 |
| `controller/misc.go:287/290/316/320` | Email subjects/bodies (verification, password reset)        |
| `model/option.go:70/460-461`       | `SystemName` is persisted in DB Option table — **runtime-overridable** |
| `service/passkey/service.go:34`    | Passkey display name                                          |
| `setting/system_setting/passkey.go:23` | Passkey RP display name                                   |
| `main.go`, `middleware/recover.go` | Hard-coded upstream GitHub URLs (in error pages, banner)      |

> **Implication**: A deployer can already override the visible name today
> via DB Option without code changes. We will still hard-replace the default
> for cleanliness.

## 4. Frontend — Two UIs, Both Need Work

The repo ships **two** frontends:

- `web/default/` — modern (TypeScript, rsbuild, Radix UI)
- `web/classic/` — legacy (JSX, Semi UI)

Per-UI brand surface:

| Type           | `web/default/`                                           | `web/classic/`                                  |
| -------------- | -------------------------------------------------------- | ----------------------------------------------- |
| HTML title     | `index.html` → `<title>New API</title>`                  | `index.html` → `<title>New API</title>`         |
| Package name   | `package.json` → `"name": "newapi-web"`                  | `package.json` → `"name": "react-template"`     |
| Logo (raster)  | `public/logo.png`, `public/favicon.ico`                  | `public/logo.png`, `public/favicon.ico`         |
| Logo (vector)  | `src/assets/logo.tsx`                                    | —                                               |
| Logo component | `src/components/layout/components/{logo,header-logo}.tsx`| `src/components/layout/headerbar/HeaderLogo.jsx`|
| Footer link    | `src/components/layout/components/footer.tsx`            | `src/components/layout/Footer.jsx`              |
| About page     | `src/features/about/index.tsx`                           | `src/pages/About/index.jsx`                     |

> `web/default/src/assets/clerk-{logo,full-logo}.tsx` look like third-party
> Clerk auth provider logos (not new-api self-branding). **TBD: confirm and
> keep if they belong to an integration.**

## 5. Repo Metadata (non-product, but ship-clean)

- `README.md`, `README.en.md`, `README.fr.md`, `README.ja.md`, `README.zh_CN.md`, `README.zh_TW.md`
- `LICENSE` (new-api is **AGPL-3.0**; RoutStack inherits AGPL-3.0 — see `../decisions/0001-license-agpl-3.0.md`)
- `AGENTS.md`, `CLAUDE.md` (development guides; either replace or remove)
- `Dockerfile`, `docker-compose.yml`, `new-api.service` (image names, service names)
- `electron/` (desktop app metadata, app id)
- `i18n/` (translation strings — likely contain brand name in many locales)

## 6. Outbound URLs to Upstream

Files referencing `github.com/Calcium-Ion` or `github.com/songquanpeng`:

```
README.md, README.en.md, README.fr.md, README.ja.md, README.zh_CN.md, README.zh_TW.md
main.go
middleware/recover.go
controller/topup.go
controller/channel-billing.go
controller/subscription_payment_epay.go
common/init.go
relay/channel/openai/adaptor.go
web/classic/src/components/settings/SystemSetting.jsx
web/classic/src/components/settings/OtherSetting.jsx
web/classic/src/components/layout/Footer.jsx
web/classic/src/pages/About/index.jsx
web/default/src/features/about/index.tsx
web/default/src/components/layout/components/footer.tsx
```

> Most are version/update-check endpoints, error-page issue links, and footer
> attribution. Need triage: replace, remove, or repoint to our own repo.

## 7. Effort Estimate

| Layer            | Effort | Note                                               |
| ---------------- | ------ | -------------------------------------------------- |
| Go backend       | S      | Core change is one constant + a few email strings  |
| Frontend default | M      | Logo + title + footer + about + a few brand strs   |
| Frontend classic | M      | Same surface, duplicated work                      |
| Asset production | ?      | Depends on whether brand assets are ready          |
| README / docs    | M      | Six languages, plus replace dev guides             |
| i18n strings     | S–M    | Pending audit of `i18n/` directory                 |

## 8. Decisions (locked in)

All blocking decisions are resolved as of 2026-04-29:

- [x] **Brand name (English)** — `RoutStack` (display) / `routstack` (technical) — locked in [`../decisions/0002-product-name-routstack.md`](../decisions/0002-product-name-routstack.md)
- [x] **Brand name (Chinese)** — sub-brand TBD (candidates: 路栈 / 路斯); use English form `RoutStack` until decided
- [x] **Logo assets** — placeholder logo to be designed in-repo (text/SVG mark); production assets later
- [x] **Domain / homepage URL** — `routstack.com` (owned); `routstack.ai` / `routstack.io` to be reserved
- [x] **Support contact** — `support@routstack.com`
- [x] **GitHub repo target** — local-only for now; remote URL deferred (avoid hard-coding it; route through a single config constant)
- [x] **Drop `web/classic/`** — yes, legacy UI dropped; only `web/default/` is carried forward
- [x] **Fork strategy** — **Fork-and-rebrand**: copy `../refs/new-api` source tree to repo root as our own code; keep `../refs/new-api` as read-only upstream reference for diff/cherry-pick
- [x] **Electron desktop app** — retained; rebrand alongside web
- [x] **i18n locales** — keep all upstream languages (no language pruning)
- [x] **Multi-language READMEs** — rewrite all six locales (en/fr/ja/zh_CN/zh_TW + main) consistently with i18n decision
- [x] **AGENTS.md / CLAUDE.md** — delete; project-specific dev guides will be authored later

## 9. Next Step

Detailed execution plan lives in `../plans/rebrand.md`. Each task there
is atomic and check-off-able; this inventory is the source of truth for *what*
exists, the plan is the source of truth for *how* and *when* it changes.
