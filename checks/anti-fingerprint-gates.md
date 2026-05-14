# Anti-Fingerprint Gate Fixture

> Companion to ADR [`../decisions/0005-anti-fingerprinting-policy.md`](../decisions/0005-anti-fingerprinting-policy.md)
> and plan [`../plans/010-anti-fingerprinting.md`](../plans/010-anti-fingerprinting.md).
>
> This file is the authoritative gate definition: every leak called out in
> ADR 0005 has a numbered gate (F1–F11) with (a) what leaks, (b) how to
> detect, (c) what passing looks like, (d) which plan-010 phase closes it.
>
> The companion script `scripts/anti-fingerprint-check.sh` automates these
> gates against `${ROUTSTACK_HOST:-http://localhost:3000}`.

## Conventions

- `$HOST` defaults to `http://localhost:3000` (set `ROUTSTACK_HOST` to
  override).
- `$ADMIN_COOKIE` is a logged-in admin session cookie (only needed for gates
  that require auth, marked 🔒 below).
- ✅ = gate passes (no leak observed). ⚠️ = legacy alias still present
  during dual-emit window — allowed during v0.2.x, must vanish by v0.3.0.
  ❌ = leak still present (gate failed).

---

## Gate F1 — `X-New-Api-Version` response header

**Leak:** every response from `PoweredBy()` middleware
(`middleware/cors.go:20`).
**Closes in:** Plan 010 Phase 1.1.

```bash
curl -isk "$HOST/" | grep -i '^X-New-Api-Version:'
# ✅ Expected: no output
# ❌ Failure: X-New-Api-Version: v0.x.x
```

---

## Gate F2 — `X-Oneapi-Request-Id` response header

**Leak:** every response via `middleware/request-id.go:27` (constant in
`common/constants.go:142`). Header *name* exposes both new-api **and**
one-api lineage.
**Closes in:** Plan 010 Phase 2.1 (rename, dual-emit) → Phase 4.1 (drop
legacy).

```bash
curl -isk "$HOST/" | grep -iE '^(X-Oneapi-Request-Id|X-RoutStack-Request-Id):'
# After Phase 2.1: both headers present (⚠️ legacy alias)
# After Phase 4.1: only X-RoutStack-Request-Id (✅)
```

---

## Gate F3 — `Auth-Version` response header 🔒

**Leak:** authenticated routes; constant
`864b7076dbcd0a3c01b5520316720ebf` at `middleware/auth.go:148`.
**Closes in:** Plan 010 Phase 1.2.

```bash
curl -isk --cookie "$ADMIN_COOKIE" "$HOST/api/user/self" | grep -i '^Auth-Version:'
# ✅ Expected: no output
```

---

## Gate F4 — `Cache-Version` response header

**Leak:** cacheable static-asset routes;
`middleware/cache.go:14` ships a 64-char hex constant.
**Closes in:** Plan 010 Phase 1.3.

```bash
curl -isk "$HOST/favicon.ico" | grep -i '^Cache-Version:'
# ✅ Expected: no output
```

---

## Gate F5 — `X-Translate-id` response header

**Leak:** any response that triggers the default `TranslateMessage` shim
(`common/gin.go:232`). In practice, error responses with localised messages.
**Closes in:** Plan 010 Phase 1.4.

```bash
# Trigger a translated error: hit a route that requires auth without auth
curl -isk "$HOST/api/user/self" | grep -i '^X-Translate-id:'
# ✅ Expected: no output
```

---

## Gate F6 — `X-New-Api-Other-Ratios` response header

**Leak:** async-task routes (`/v1/video/generations`, Suno, MJ) via
`relay/relay_task.go:235`.
**Closes in:** Plan 010 Phase 2.2 (rename, dual-emit) → Phase 4.2 (drop
legacy).

```bash
# Requires an active API key; replace $API_KEY
curl -isk -H "Authorization: Bearer $API_KEY" \
  -X POST "$HOST/v1/video/generations" \
  -H "Content-Type: application/json" \
  -d '{"model":"<some-task-model>","prompt":"test"}' \
  | grep -iE '^(X-New-Api-Other-Ratios|X-RoutStack-Other-Ratios):'
# After Phase 2.2: both present (⚠️)
# After Phase 4.2: only X-RoutStack-Other-Ratios (✅)
```

---

## Gate F7 — `specific_channel_version` response header

**Leak:** triggered on the "普通用户不支持指定渠道" 403 path
(`middleware/auth.go:433`); constant
`701e3ae1dc3f7975556d354e0675168d004891c8`.
**Closes in:** Plan 010 Phase 1.5.

```bash
# Trigger: non-admin user calling with token format `<token>-<channel-id>`
curl -isk -H "Authorization: Bearer <non-admin-token>-1" \
  "$HOST/v1/chat/completions" -X POST -H "Content-Type: application/json" \
  -d '{}' | grep -i '^specific_channel_version:'
# ✅ Expected: no output
```

---

## Gate F8 — `/api/status` payload schema fingerprint

**Leak:** flat field set on `GET /api/status` is unique to the new-api
lineage. Even after every *value* is rebranded, the field-name combination
fingerprints the schema.
**Closes in:** Plan 010 Phase 3 (additive envelope) → Phase 4.3 (legacy
fields gated off by env flag).

```bash
# Detection: presence of new-api-lineage signature field combo
curl -sk "$HOST/api/status" | jq -r '.data | keys[]' | grep -E '^(linuxdo_minimum_trust_level|passkey_rp_id|telegram_bot_name|mj_notify_enabled|wechat_qrcode|top_up_link|quota_per_unit)$'
# Phase 3.2: legacy fields still present (envelope additive) ⚠️
# Phase 4.3 with ROUTSTACK_STATUS_LEGACY_FIELDS=false: 0 lines ✅

# Positive gate (new envelope must be present):
curl -sk "$HOST/api/status" | jq -e '.data.routstack.version' > /dev/null && echo "✅ envelope present"
```

---

## Gate F9 — `/api/uptime/status` route exposure

**Leak:** route name itself is new-api-specific (one-api / oneapi-pro do
not have this route at this path).
**Closes in:** *Not closed in plan 010* — see ADR 0005, this route is kept
because the frontend depends on it. A future plan may add a brand-neutral
alias `/api/uptime` and deprecate the legacy path, but that is out of scope
here. Listed for completeness; this gate is **informational only**.

```bash
curl -sk -o /dev/null -w '%{http_code}\n' "$HOST/api/uptime/status"
# Expected: 200 (route exists, intentionally)
# Informational — no failure mode for plan 010.
```

---

## Gate F10 — Go module path in binary build info

**Leak:** `github.com/QuantumNous/new-api` baked into every panic stack
and `go version -m routstack` output.
**Closes in:** *Deferred to plan 011* (module-path rename). Tier C in ADR
0005.

```bash
go version -m "$(which routstack 2>/dev/null || echo ./routstack)" 2>/dev/null | head -5
# Phase 5 / plan 011 exit: path → github.com/routstack/routstack
```

Informational; gate ignored by `scripts/anti-fingerprint-check.sh` until
plan 011 ships.

---

## Gate F11 — Frontend HTML brand surface (RoutStack-native, NOT a leak)

**Not a leak.** `<title>RoutStack</title>`, meta description, favicon
already RoutStack-branded. Listed here so future audits don't re-flag it.

```bash
curl -sk "$HOST/" | grep -E '<title>|<meta name="description"'
# Expected: RoutStack-branded strings (intentional)
```

---

## Gate roll-up (machine-readable)

```yaml
# Format consumed by scripts/anti-fingerprint-check.sh.
# Each gate: id, closes_phase, severity, detection (shell), expected_post.

gates:
  - id: F1
    closes_phase: "1.1"
    severity: critical
    check: |
      curl -isk "$HOST/" | grep -i '^X-New-Api-Version:' | wc -l
    expect_exit_zero_on: "stdout == 0"

  - id: F2
    closes_phase: "2.1 (dual-emit) / 4.1 (legacy drop)"
    severity: critical
    check: |
      curl -isk "$HOST/" | grep -i '^X-RoutStack-Request-Id:' | wc -l
    expect_exit_zero_on: "stdout >= 1"
    legacy_check: |
      curl -isk "$HOST/" | grep -i '^X-Oneapi-Request-Id:' | wc -l
    legacy_allowed_until: "v0.3.0"

  - id: F3
    closes_phase: "1.2"
    severity: critical
    check: |
      curl -isk --cookie "$ADMIN_COOKIE" "$HOST/api/user/self" | grep -i '^Auth-Version:' | wc -l
    expect_exit_zero_on: "stdout == 0"
    requires: admin_cookie

  - id: F4
    closes_phase: "1.3"
    severity: critical
    check: |
      curl -isk "$HOST/favicon.ico" | grep -i '^Cache-Version:' | wc -l
    expect_exit_zero_on: "stdout == 0"

  - id: F5
    closes_phase: "1.4"
    severity: critical
    check: |
      curl -isk "$HOST/api/user/self" | grep -i '^X-Translate-id:' | wc -l
    expect_exit_zero_on: "stdout == 0"

  - id: F6
    closes_phase: "2.2 / 4.2"
    severity: high
    check: |
      # requires API key; check guarded by HAVE_API_KEY env
      [ -z "$API_KEY" ] && { echo "SKIPPED (set API_KEY)"; exit 0; }
      curl -isk -H "Authorization: Bearer $API_KEY" \
        -X POST "$HOST/v1/video/generations" \
        -H "Content-Type: application/json" -d '{}' \
        | grep -i '^X-RoutStack-Other-Ratios:' | wc -l
    expect_exit_zero_on: "stdout >= 1 OR skipped"

  - id: F7
    closes_phase: "1.5"
    severity: high
    check: |
      [ -z "$NON_ADMIN_TOKEN" ] && { echo "SKIPPED (set NON_ADMIN_TOKEN)"; exit 0; }
      curl -isk -H "Authorization: Bearer ${NON_ADMIN_TOKEN}-1" \
        -X POST "$HOST/v1/chat/completions" \
        -H "Content-Type: application/json" -d '{}' \
        | grep -i '^specific_channel_version:' | wc -l
    expect_exit_zero_on: "stdout == 0 OR skipped"

  - id: F8
    closes_phase: "3 / 4.3"
    severity: critical
    check: |
      curl -sk "$HOST/api/status" | jq -e '.data.routstack.version' > /dev/null && echo OK
    expect_exit_zero_on: "stdout == OK"
    legacy_check: |
      curl -sk "$HOST/api/status" \
        | jq -r '.data | keys[]' \
        | grep -E '^(linuxdo_minimum_trust_level|passkey_rp_id|telegram_bot_name|mj_notify_enabled|wechat_qrcode|top_up_link|quota_per_unit)$' \
        | wc -l
    legacy_allowed_until: "ROUTSTACK_STATUS_LEGACY_FIELDS=false default in v0.3.0"

  - id: F9
    closes_phase: "informational"
    severity: info
    check: |
      curl -sk -o /dev/null -w '%{http_code}' "$HOST/api/uptime/status"
    expect_exit_zero_on: "stdout == 200"
    notes: "route intentionally kept; tracked only for future deprecation"

  - id: F10
    closes_phase: "plan 011 (deferred)"
    severity: info
    check: |
      go version -m "$(which routstack 2>/dev/null || echo ./routstack)" 2>/dev/null \
        | grep 'path' | head -1
    expect_exit_zero_on: "skipped until plan 011"
```

## Operational notes

- The script `scripts/anti-fingerprint-check.sh` is the executable form of
  this fixture. Spec lives here; the script is the artefact.
- For local dev: `bun run build && go run . &` then
  `ROUTSTACK_HOST=http://localhost:3000 ./scripts/anti-fingerprint-check.sh`.
- For CI: wire into the same job that runs `bun run typecheck` and
  `go test ./...` for the integration-test target; skip if no running
  instance.
- For upstream-sync triage (Shape-B): run before committing any cherry-pick
  that touches a Phase-0.5 hot-list file. If a leak resurfaces, the
  cherry-pick must either drop the offending change or be paired with a
  patch in the same commit that re-suppresses the leak.
