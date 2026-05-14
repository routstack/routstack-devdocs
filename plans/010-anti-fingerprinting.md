# Plan 010 — Anti-Fingerprinting Pass

> Companion to ADR [`../decisions/0005-anti-fingerprinting-policy.md`](../decisions/0005-anti-fingerprinting-policy.md).
> Gate fixture: [`../checks/anti-fingerprint-gates.md`](../checks/anti-fingerprint-gates.md).
> Every task below is atomic and independently verifiable. **Mark `[x]` when
> done; never erase a task.** If a task is dropped, mark it `[~]` with a
> one-line reason.
>
> **Workflow rule:** documents are updated *before* code changes are
> committed. Each completed task references the commit SHA(s) that
> implemented it.

## Conventions

- **Header prefix (new):** `X-RoutStack-*` (CamelCase per RFC 7230 §3.2 doesn't
  care, but match the existing `X-New-Api-*` casing style for grep-ability).
- **Compatibility window:** for any header *with* a known consumer (frontend
  reads it), dual-emit old + new for **one minor release**, then drop legacy
  in the next minor. Headers with no consumer are dropped immediately.
- **Test target:** a locally-built RoutStack instance on `localhost:3000`
  (configurable via `ROUTSTACK_HOST` env in gate fixture).
- **Sync-debt rule:** every cherry-pick from upstream that touches the files
  in scope below (Phase 0 hot-list) must re-run the gate fixture or call out
  why a leak is being re-introduced. Owned by the
  `fork-upstream-sync-evaluation` skill's Shape-B checklist.

---

## Phase 0 — Baseline & guard rails (no behavioural changes)

Goal: lock in the current fingerprint surface as a regression artefact so
every following phase can be measured against it.

- [ ] **0.1** Record current `curl -isk http://localhost:3000/` and
  `curl -isk http://localhost:3000/api/status` against a fresh `bun run build`
  + `go run .` instance. Save raw output under
  `routstack-devdocs/checks/_baseline/2026-05-14-pre-fingerprint-pass.txt`
  (gitignored value bodies, but headers tracked). Commit.
- [ ] **0.2** Author `checks/anti-fingerprint-gates.md` (companion file).
  Document the 11 named gates F1–F11, each as: (a) leak description,
  (b) detection command, (c) expected post-fix output, (d) which phase
  closes it. Commit.
- [ ] **0.3** Author a short script `scripts/anti-fingerprint-check.sh` that
  runs all Phase 0–4 gates against a `$ROUTSTACK_HOST` (default
  `http://localhost:3000`) and exits non-zero on any leak. Will be invoked
  from local pre-commit and CI later. Commit.
- [ ] **0.4** Add a one-line entry to `fork-upstream-sync-evaluation` skill's
  Shape-B triage checklist: "if cherry-pick touches `middleware/auth.go`,
  `middleware/cache.go`, `middleware/cors.go`, `common/gin.go`,
  `controller/misc.go`, `controller/uptime_kuma.go`, `relay/relay_task.go`,
  re-run `scripts/anti-fingerprint-check.sh`." Edit skill, mark commit SHA.
- [ ] **0.5** Snapshot the **hot-list of files in scope** for grep visibility:

  | File | Leak gates |
  |------|------------|
  | `middleware/cors.go` | F1 |
  | `middleware/auth.go` | F3, F7 |
  | `middleware/cache.go` | F4 |
  | `middleware/request-id.go` | F2 |
  | `common/constants.go` | F2 (`RequestIdKey` definition) |
  | `common/gin.go` | F5 |
  | `relay/relay_task.go` | F6 |
  | `controller/misc.go` | F8 (`GetStatus` payload) |
  | `router/api-router.go` | F9 (`/api/uptime/status` route) |
  | `go.mod` + ~1494 import sites | F10 (Tier C, deferred) |

  Mark as ADR appendix; commit.

---

## Phase 1 — Tier A: silent leaks (no consumer, drop immediately)

Goal: zero output from `curl -I` for leaks F1, F3, F4, F5, F7. One commit
per leak for blame-friendly history.

- [ ] **1.1** **F1 `X-New-Api-Version`** — delete `PoweredBy()` middleware
  body (or delete the middleware and its registration in `main.go:168`).
  Verify: `curl -I http://localhost:3000/ | grep -i x-new-api` → empty.
  Commit `fix(anti-fingerprint): drop X-New-Api-Version response header`.
- [ ] **1.2** **F3 `Auth-Version`** — delete `c.Header("Auth-Version", …)`
  at `middleware/auth.go:148`. Verify: authenticated request response has no
  `Auth-Version` header. Commit
  `fix(anti-fingerprint): drop Auth-Version vestigial header`.
- [ ] **1.3** **F4 `Cache-Version`** — delete `c.Header("Cache-Version", …)`
  at `middleware/cache.go:14`. Verify: cached route response has no
  `Cache-Version` header. Commit
  `fix(anti-fingerprint): drop Cache-Version vestigial header`.
- [ ] **1.4** **F5 `X-Translate-id`** — delete `c.Header("X-Translate-id", …)`
  at `common/gin.go:232`. Note this lives inside the **default**
  `TranslateMessage` shim that's replaced at i18n init; double-check the
  real i18n implementation under `i18n/` doesn't reintroduce the header.
  Verify: any localised error response has no `X-Translate-id`. Commit
  `fix(anti-fingerprint): drop X-Translate-id default-shim header`.
- [ ] **1.5** **F7 `specific_channel_version`** — delete
  `c.Header("specific_channel_version", …)` at `middleware/auth.go:433`.
  Verify: trigger the "普通用户不支持指定渠道" 403 path and confirm header
  absent. Commit
  `fix(anti-fingerprint): drop specific_channel_version vestigial header`.
- [ ] **1.6** Re-run gate fixture; F1, F3, F4, F5, F7 should all show
  "✅ no leak." Update `checks/anti-fingerprint-gates.md` task table.

**Phase 1 exit gate:** `scripts/anti-fingerprint-check.sh` passes gates
F1, F3, F4, F5, F7.

---

## Phase 2 — Tier A with consumer (rename, dual-emit window)

Goal: rename `X-Oneapi-*` / `X-New-Api-*` headers that the frontend or
documented external integrators read, with a one-minor dual-emit grace
period.

- [ ] **2.1** **F2 `X-Oneapi-Request-Id`** — rename the constant.
  - Change `common/constants.go:142`:
    `RequestIdKey = "X-Oneapi-Request-Id"` → `RequestIdKey = "X-RoutStack-Request-Id"`.
  - Confirm via grep that no frontend code reads the header by name
    (audit shows zero hits in `web/default/src/**`). The `request_id`
    surfaces via response **body**, not header, on error paths.
  - During the dual-emit window (this commit): also emit the legacy header
    name alongside the new one in `middleware/request-id.go:27`. Comment:
    `// TODO(anti-fingerprint): drop legacy X-Oneapi-Request-Id alias in next minor (tracked in plan 010 Phase 4)`.
  - Verify: both headers present on a single response. Commit
    `fix(anti-fingerprint): rename request-id header to X-RoutStack-Request-Id (dual-emit)`.
- [ ] **2.2** **F6 `X-New-Api-Other-Ratios`** — rename header.
  - Edit `relay/relay_task.go:235` to emit *both* `X-New-Api-Other-Ratios`
    (legacy) and `X-RoutStack-Other-Ratios` (new). Both carry the same JSON.
  - Frontend: locate the task-status hook that reads this. Update to read
    new header first, fall back to legacy. Likely in
    `web/default/src/features/tasks/` or similar — search before editing.
  - Verify: task-status polling works against both old-style and new-style
    upstream. Commit
    `fix(anti-fingerprint): rename X-New-Api-Other-Ratios to X-RoutStack-Other-Ratios (dual-emit)`.
- [ ] **2.3** CHANGELOG entry under a new `v0.2.0` (or `unreleased`)
  section documenting the rename + dual-emit window + planned removal of
  legacy aliases in `v0.3.0`. Commit.

**Phase 2 exit gate:** new headers present; legacy headers still present
(dual-emit). Frontend operates correctly. `scripts/anti-fingerprint-check.sh`
passes the F2-new and F6-new gates while still tolerating the legacy
aliases (the script flags them as `⚠️ legacy still present, scheduled
removal: v0.3.0`, not as failures).

---

## Phase 3 — Tier B: `/api/status` payload reshape (additive envelope)

Goal: introduce a stable, RoutStack-authored shape under a new top-level
`routstack` key without breaking the ~40 flat-field consumers in the
frontend.

- [ ] **3.1** Design the `routstack` envelope. Draft schema in
  `routstack-devdocs/decisions/0006-status-envelope-schema.md` (placeholder
  ADR; promote when accepted). Minimum:
  ```jsonc
  {
    "routstack": {
      "version": "v0.2.0",
      "system_name": "RoutStack",
      "features": {
        "passkey": true,
        "linuxdo": false,
        "telegram": false,
        "discord": false,
        "github": true,
        "wechat": false,
        "stripe": true,
        "creem": false,
        "waffo": false,
        "epay": false,
        "uptime_kuma": false,
        "checkin": true
      },
      "branding": {
        "logo": "/favicon.svg",
        "footer_html": "",
        "docs_link": ""
      }
    }
  }
  ```
- [ ] **3.2** Implement the envelope in `controller/misc.go:GetStatus`
  alongside (not replacing) the existing flat fields. Commit
  `feat(api): add /api/status routstack envelope alongside legacy fields`.
- [ ] **3.3** Document the envelope in a public-facing API doc page
  (probably `web/default/src/pages/docs/` or `routstack-devdocs/routstack/api/`
  — TBD where public API docs live; resolve before writing).
- [ ] **3.4** Migrate the frontend's `/api/status` consumers to prefer the
  envelope, falling back to flat fields. One PR per feature area:
  - auth/login (uses `github_oauth`, `passkey_login`, `telegram_oauth`, …)
  - branding (uses `system_name`, `logo`, `footer_html`)
  - pricing (`quota_per_unit`, `display_in_currency`, `quota_display_type`)
  - console (`api_info_enabled`, `uptime_kuma_enabled`, `announcements_enabled`)
  - oauth-providers (`github_client_id`, `linuxdo_client_id`, `telegram_bot_name`, …)
- [ ] **3.5** Add env flag `ROUTSTACK_STATUS_LEGACY_FIELDS=true|false`
  (default `true` for the v0.2.x window). When `false`, the flat field set is
  omitted; only the `routstack` envelope ships. Document in CHANGELOG.
- [ ] **3.6** Add a gate: `curl /api/status | jq '.routstack'` returns a
  non-null object. Add to gate fixture.

**Phase 3 exit gate:** `/api/status` carries both envelope and legacy fields;
frontend works with either; env flag tested in both modes; new ADR 0006
accepted.

---

## Phase 4 — Cleanup (drop legacy aliases)

Goal: in `v0.3.0`, end the dual-emit window and ship a wire surface that no
longer mentions `new-api` or `oneapi` anywhere on the response side.

- [ ] **4.1** Drop legacy `X-Oneapi-Request-Id` emit in
  `middleware/request-id.go`. Remove TODO comment. CHANGELOG entry.
- [ ] **4.2** Drop legacy `X-New-Api-Other-Ratios` emit in
  `relay/relay_task.go`. Remove TODO comment. CHANGELOG entry.
- [ ] **4.3** Flip `ROUTSTACK_STATUS_LEGACY_FIELDS` default to `false`. Keep
  the env flag for one more minor as an escape hatch; remove in `v0.4.0`.
- [ ] **4.4** Refresh gate fixture: F2 and F6 gates now also fail if legacy
  header names appear.

**Phase 4 exit gate:**
```
$ curl -isk http://localhost:3000/ http://localhost:3000/api/status | \
    grep -iE '^(X-New-Api|X-Oneapi|Auth-Version|Cache-Version|X-Translate-id|specific_channel_version):'
(empty)
```

---

## Phase 5 — Module-path rename (Tier C, deferred)

Goal: kill F10 (`github.com/QuantumNous/new-api` baked into binary).

- [~] **5.1** *Out of scope of this plan.* Tracked under `plans/rebrand.md`
  "Intentionally preserved" → module-path-rename. Will become plan 011 once
  the canonical remote URL is decided (`github.com/routstack/routstack` vs
  alternative). 1494 import sites; mechanical but blast-radius is large
  enough to warrant its own ADR + plan + cutover commit.

---

## Out of scope (documented)

These appear in the ADR's Tier C and are *not* anti-fingerprinting tasks:

- Cache-key namespaces `new-api:*` — runtime upgrade-compat anchor.
- External metadata feed at `basellm.github.io/.../newapi/...` — read-only
  upstream contract.
- About page / NOTICE / README / `i18n/about.attribution.prefix` keys —
  AGPLv3 §7(b) attribution, preserved by license obligation.
- `go-epay` SDK import path — third-party library, not ours.

## Definition of done

This plan closes when:

1. Gate fixture `checks/anti-fingerprint-gates.md` passes all gates F1–F9
   (F10 deferred, F11 not a leak).
2. `scripts/anti-fingerprint-check.sh` is wired into a CI step or local
   pre-commit hook (TBD with project owner — for now, run manually before
   each `vX.Y.0` tag).
3. `fork-upstream-sync-evaluation` skill mentions the gate fixture as a
   Shape-B triage trigger when the hot-list files (Phase 0.5 table) are
   touched.
4. CHANGELOG documents the v0.2.0 rename + dual-emit and the v0.3.0
   removal.
