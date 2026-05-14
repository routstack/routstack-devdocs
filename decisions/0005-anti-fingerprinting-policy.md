# ADR 0005 — Anti-Fingerprinting Policy

**Status:** Accepted
**Date:** 2026-05-14
**Companion plan:** [`../plans/010-anti-fingerprinting.md`](../plans/010-anti-fingerprinting.md)
**Companion gate fixture:** [`../checks/anti-fingerprint-gates.md`](../checks/anti-fingerprint-gates.md)
**Supersedes / refines:** part of `0002-product-name-routstack` (which covered
display brand only — HTTP-level identity was not in scope).

## Context

The v0.1.0-rebrand release (commit `cfb3497a`, tag `v0.1.0-rebrand`) closed out
the **display-brand** rebrand from new-api → RoutStack: `SystemName`, About
page, READMEs, Electron desktop app, i18n keys, Docker/systemd unit names,
placeholder logos, and the redesigned landing page are all RoutStack-native.

A follow-up audit (2026-05-14, this ADR) inspected the **black-box HTTP
surface** of a running RoutStack instance and found that it is still trivially
fingerprintable as a `Calcium-Ion/new-api` derivative from a single anonymous
`curl` — without authenticating, without inspecting JS bundles, and without
needing the binary.

Concrete leaks observed on every response from a vanilla deployment:

| # | Leak | Source | Strength |
|---|------|--------|----------|
| F1 | `X-New-Api-Version: <ver>` response header | `middleware/cors.go:20` (`PoweredBy()` middleware, wired in `main.go:168` for all routes) | ★★★★★ |
| F2 | `X-Oneapi-Request-Id: <uuid>` response header on every request | `common/constants.go:142` `RequestIdKey` + `middleware/request-id.go:27` | ★★★★★ (also exposes one-api ancestry) |
| F3 | `Auth-Version: 864b7076dbcd0a3c01b5520316720ebf` header on authenticated routes | `middleware/auth.go:148` (upstream "version conflict guard") | ★★★★★ |
| F4 | `Cache-Version: b688f2fb5be447c25e5aa3bd063087a83db32a288bf6a4f35f2d8db310e40b14` header on cacheable routes | `middleware/cache.go:14` | ★★★★★ |
| F5 | `X-Translate-id: d5e7afdfc7f03414b941f9c1e7096be9966510e7` header on any translated response | `common/gin.go:232` | ★★★★★ |
| F6 | `X-New-Api-Other-Ratios: <json>` header on async-task routes (video / Suno / MJ) | `relay/relay_task.go:235` | ★★★★ |
| F7 | `specific_channel_version: 701e3ae1dc3f7975556d354e0675168d004891c8` header on permission-denial path | `middleware/auth.go:433` | ★★★ (only on a specific error) |
| F8 | `GET /api/status` payload includes field set `{linuxdo_minimum_trust_level, passkey_rp_id, passkey_origins, telegram_bot_name, wechat_qrcode, top_up_link, docs_link, quota_per_unit, mj_notify_enabled, ...}` — this **field-name combination** is unique to the new-api lineage and acts as a perfect schema fingerprint even after every value is changed | `controller/misc.go:GetStatus` | ★★★★★ |
| F9 | `GET /api/uptime/status` route name (new-api's Uptime Kuma proxy — neither one-api nor oneapi-pro has it) | `router/api-router.go:24` | ★★★★ |
| F10 | Go module path `github.com/QuantumNous/new-api` baked into binary build info, every panic stack, every `go version -m routstack` output | `go.mod`, ~1494 import sites | ★★★★★ (binary-side, but trivially extractable from any error response that leaks a stack) |
| F11 | Frontend `<title>RoutStack</title>` + `index.html` meta — RoutStack-native, **not a leak**, listed here for completeness | `web/default/index.html` | n/a |

Items F1–F10 collectively make the current black-box surface a 100% reliable
new-api/one-api derivative classifier. F8 alone is sufficient: it survives
every value-level rebrand, because it fingerprints the **shape** of the
contract, not its contents.

## Decision

Adopt a **tiered anti-fingerprinting policy** that distinguishes "cheap and
safe to neutralise" from "expensive or contract-breaking, leave alone with
explicit documentation."

### Tier A — Neutralise (must do)

Remove or rename. These are **pure cosmetic leaks**: they carry zero
functional contract value and breaking them affects no documented client.

- F1 `X-New-Api-Version` → drop entirely. Version is already discoverable via
  authenticated admin endpoints; there is no legitimate consumer for an
  anonymous, all-routes version banner.
- F2 `X-Oneapi-Request-Id` constant → rename to `X-RoutStack-Request-Id`.
  Verified zero references in `web/default/src` (frontend reads it from
  response body, not header). External callers that rely on the legacy header
  name must migrate; document in `CHANGELOG.md`.
- F3 `Auth-Version`, F4 `Cache-Version`, F5 `X-Translate-id`, F7
  `specific_channel_version` — drop all four. These are upstream's
  "different-version-conflict-guard" hex constants; nothing in the codebase
  *reads* them. They are write-only artefacts and pure beacons.
- F6 `X-New-Api-Other-Ratios` → rename to `X-RoutStack-Other-Ratios`. Known
  consumed by the frontend's task-status hook; rename in lockstep.
- F9 `/api/uptime/status` — **keep the route** (frontend depends on it) but
  consider also exposing a brand-neutral alias `/api/uptime` in the next
  major. Out of scope for Tier A.

### Tier B — Reshape (should do)

Higher-effort but high-yield. Owner-side change without external blast radius.

- F8 `/api/status` payload reshape: introduce a stable RoutStack-versioned
  shape under a new field `routstack` (e.g. `{ "routstack": { "version": …,
  "features": { "passkey": true, "linuxdo": false, … } } }`) and **gate the
  legacy flat field set behind a compatibility flag** (default on for now,
  flip to off in a later minor). Plan 010 Phase 2 carries this in detail.

### Tier C — Defer (document only)

Real cost or external contract; leave for a separate plan with its own ADR.

- F10 Go module path `github.com/QuantumNous/new-api` — tracked under the
  existing "module rename" deferred item in `plans/rebrand.md`; will be its
  own plan once the canonical remote URL is decided. Mention here for
  completeness.
- Documented intentional retentions (cache-key namespaces `new-api:*`,
  external metadata feed `basellm.github.io/.../newapi/...`, `go-epay` SDK,
  historical attribution comments, About-page §7(b) attribution): **out of
  scope of anti-fingerprinting** by design. These are either functional
  contracts, AGPLv3 §7(b) obligations, or upgrade-compat anchors. Listed in
  the v0.1.0-rebrand CHANGELOG "Intentionally preserved" section; this ADR
  does not reopen them.

### Out of scope (explicit non-goals)

- **Active evasion / obfuscation.** This policy is "stop broadcasting
  ancestry on every response"; it is **not** "make RoutStack
  indistinguishable from a generic OpenAI-compatible gateway." A
  knowledgeable analyst with the binary, the open-source repo, the Electron
  installer, or the About page will always be able to confirm the lineage.
  We are removing the casual single-`curl` fingerprint, not the AGPLv3 §7(b)
  attribution.
- **AGPLv3 §7(b) attribution removal.** All upstream attribution
  (`NOTICE`, About page, `i18n/about.attribution.prefix`, `README` "fork of"
  language, historical code comments) is preserved verbatim. This ADR
  changes the wire protocol's *gratuitous* fingerprints; it does not touch
  documented attribution.
- **Field-renaming churn in `/api/status` body** beyond the additive
  `routstack` envelope. The frontend reads ~40 flat fields from this
  endpoint; renaming them in place is a frontend rewrite, not an
  anti-fingerprint fix.

## Consequences

### Positive

- After Tier A: a single anonymous `curl -I https://<host>/` no longer
  identifies the deployment as new-api lineage. The strongest remaining
  black-box fingerprint becomes F8 (`/api/status` field set), which requires
  the caller to *request* `/api/status` and *know* what new-api's field set
  looks like — a much higher analyst bar than reading a single response
  header.
- Code becomes RoutStack-authored at the wire-protocol layer, not just at
  the display layer. Two header names (`X-RoutStack-Request-Id`,
  `X-RoutStack-Other-Ratios`) and zero "version-guard" beacons.
- Gate fixture (`checks/anti-fingerprint-gates.md`) becomes the
  always-on regression guard: future upstream cherry-picks that reintroduce
  any of F1–F7 are caught in CI / the cherry-pick triage step (see the
  `fork-upstream-sync-evaluation` skill).

### Negative

- Any external integrator who hand-wrote a client against new-api's response
  headers (`X-New-Api-Version`, `X-Oneapi-Request-Id`,
  `X-New-Api-Other-Ratios`) breaks. CHANGELOG must call this out. Mitigation:
  for `X-Oneapi-Request-Id` and `X-New-Api-Other-Ratios`, ship one minor
  release that emits **both** the old and new header (dual-write) before
  removing the old one. `X-New-Api-Version` we just drop — no documented
  consumer.
- The `_version` constants (F3/F4/F5/F7) being dropped means we lose
  upstream's already-broken "I'll detect myself talking to a different-version
  copy of myself" heuristic. Since nothing in the codebase reads them and the
  hex constants are baked in at compile time, this heuristic was always
  vestigial; no regression.

### Risk

- **Upstream-sync churn.** Future `Calcium-Ion/new-api` cherry-picks will
  routinely touch `middleware/auth.go`, `middleware/cache.go`,
  `middleware/cors.go`, `common/gin.go`, `controller/misc.go`. Each one risks
  reintroducing F1–F8. **Mitigation:** plan 010 ships a frontend-grep-style
  gate fixture (`checks/anti-fingerprint-gates.md`) that runs a curated set
  of `curl` checks against a fresh dev instance; the
  `fork-upstream-sync-evaluation` skill is updated to call it out as a
  Shape-B triage signal.
- **F8 reshape (Tier B)** touches the frontend in ~40 call sites. Phase the
  reshape: dual-emit legacy + new envelope for one minor, then flip
  frontend, then drop legacy in next minor. Plan 010 spells out the phases.

### Non-consequence (worth stating)

- **No license / attribution implication.** AGPLv3 §7(b) requires preserving
  *reasonable, conspicuous* upstream attribution in user-facing material; it
  does not require leaking upstream identity in HTTP response headers. The
  About page, NOTICE file, READMEs, and `i18n/about.attribution.prefix` keys
  continue to name `new-api` and `one-api` upstream. Tier A only removes
  wire-protocol beacons that nobody reads.

## Alternatives considered

1. **Do nothing.** Rejected: F1–F8 reduce the black-box rebrand from "subtle
   product distinction" to "trivially-identified new-api skin" with one
   `curl`. The display rebrand investment in v0.1.0-rebrand is undermined by
   leaving the wire protocol unchanged.
2. **Replace all `new-api` strings with `routstack` strings 1:1, including
   in headers.** Rejected: this is what the current `X-New-Api-Version` and
   `X-New-Api-Other-Ratios` patterns look like *after* a naive rebrand —
   the structural pattern still fingerprints. Better to drop the gratuitous
   ones (F1, F3–F5, F7) and only rename the ones with a real consumer (F2,
   F6).
3. **Full active obfuscation (random / per-deployment header names,
   payload-shape morphing, route-table randomisation).** Rejected as
   out-of-scope: explicit non-goal above. This is a self-hosted AGPLv3 fork,
   not an evasion product. AGPLv3 §7(b) attribution remains intact.
4. **Module-path rename now.** Rejected as Tier C: 1494 import sites is its
   own ADR + plan, blocked on canonical remote URL decision. Including it
   here would make Phase 1 of plan 010 unshippable.

## Acceptance signal

This ADR's success criterion is the gate fixture in
`checks/anti-fingerprint-gates.md`:

```
$ curl -isk https://<routstack-host>/ | grep -iE '^(X-New-Api|X-Oneapi|Auth-Version|Cache-Version|X-Translate-id|specific_channel_version):'
(no output)
```

When that produces no output on a fresh build, Tier A is closed. Tier B
closes when `/api/status` exposes the `routstack` envelope and the legacy
flat fields can be hidden behind an env flag without breaking the frontend.
