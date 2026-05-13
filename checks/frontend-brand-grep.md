# Frontend brand-grep gate (Phase 3.11)

Lock-in fixture for the frontend brand-debt grep. Re-run the commands below
from the repo root after any frontend change. Output should match the
**Expected output** sections verbatim — every other line is a regression
that needs review or annotation.

Companion to [`../plans/rebrand.md`](../plans/rebrand.md) Phase 3.11 / 3.12
and [`../inventory/newapi-branding.md`](../inventory/newapi-branding.md).

## How to run

```bash
cd <repo-root>

# 1. Source-file grep (TS / TSX, excluding tests)
grep -RInE 'New API|NewAPI|new-api|QuantumNous|Calcium-Ion|songquanpeng' \
  web/default/src --include='*.ts' --include='*.tsx' | grep -v _test

# 2. Locale JSON grep (per locale, six files)
for f in web/default/src/i18n/locales/*.json; do
  echo "--- $f ---"
  grep -nE 'New API|NewAPI|new-api|QuantumNous' "$f" || echo "(clean)"
done

# 3. Static asset / index HTML grep
grep -RInE 'New API|NewAPI|new-api|QuantumNous' \
  web/default/public web/default/index.html 2>/dev/null || true
```

## Expected output — Command 1 (source TS/TSX)

Every match below is intentional residue. Each line is annotated in source
with an `// intentional: <why>` comment immediately above (third-party
contracts) or with a multi-line explanatory comment block (upstream-interop
labels, attribution links, legacy cache fallback).

```
web/default/src/features/chat/lib/send-to-fluent.ts:7:  const container = document.getElementById('fluent-new-api-container')
web/default/src/features/chat/lib/send-to-fluent.ts:13:    // intentional: Fluent identifies this provider via the legacy "new-api" key; renaming breaks the integration
web/default/src/features/chat/lib/send-to-fluent.ts:14:    id: 'new-api',
web/default/src/features/chat/lib/chat-links.ts:131:      // intentional: Cherry Studio import format identifies the provider type as "new-api"; do not rename
web/default/src/features/chat/lib/chat-links.ts:132:      id: 'new-api',
web/default/src/features/chat/lib/chat-links.ts:142:      // intentional: AionUI import format identifies the provider platform as "new-api"; do not rename
web/default/src/features/chat/lib/chat-links.ts:143:      platform: 'new-api',
web/default/src/features/system-settings/maintenance/update-checker-section.tsx:46:      // intentional: upstream release feed lives at Calcium-Ion/new-api; RoutStack inherits its release cadence until a routstack release channel exists (see routstack-devdocs/plans/rebrand.md Phase 2.7 D3)
web/default/src/features/system-settings/maintenance/update-checker-section.tsx:48:        'https://api.github.com/repos/Calcium-Ion/new-api/releases/latest',
web/default/src/features/system-settings/maintenance/update-checker-section.tsx:52:            // intentional: GitHub API requires a User-Agent; keep "new-api-dashboard" so upstream maintainers can identify the source of traffic
web/default/src/features/system-settings/maintenance/update-checker-section.tsx:53:            'User-Agent': 'new-api-dashboard',
web/default/src/features/channels/constants.ts:359:  // "New API" here refers to the upstream new-api proxy product as an interop
web/default/src/features/channels/constants.ts:361:  50: 'Format: AccessKey|SecretKey (or just ApiKey if upstream is New API)',
web/default/src/features/channels/constants.ts:368:  // "One API" and "New API" here name the upstream open-source relay projects
web/default/src/features/channels/constants.ts:371:  8: 'If connecting to upstream One API or New API relay projects, use OpenAI type instead unless you know what you are doing',
web/default/src/stores/system-config-store.ts:83:      // Bumped from 1 -> 2 when rebranding from upstream "New API" to RoutStack.
web/default/src/components/layout/components/footer.tsx:108:            href: 'https://github.com/songquanpeng/one-api',
web/default/src/components/layout/components/footer.tsx:116:            href: 'https://github.com/Calcium-Ion/neko-api-key-tool',
web/default/src/lib/constants.ts:12:export const LEGACY_SYSTEM_NAME = 'New API'
```

### Why each surviving match is intentional

| File | Lines | Category | Why it stays |
|---|---|---|---|
| `features/chat/lib/send-to-fluent.ts` | 7, 14 | Third-party DOM/event contract | Fluent dispatcher hard-codes the container ID and provider key |
| `features/chat/lib/chat-links.ts` | 132, 143 | Third-party import payload | Cherry Studio + AionUI import schemas identify this provider as `"new-api"` |
| `features/system-settings/maintenance/update-checker-section.tsx` | 48, 53 | Upstream release feed | RoutStack consumes the upstream release channel; see Phase 2.7 D3 |
| `features/channels/constants.ts` | 361, 371 | Upstream-product label (i18n) | "New API" / "One API" name the upstream relay products users may be connecting to (Phase 3.10 — annotated with explanatory header comment) |
| `stores/system-config-store.ts` | 83 | Cache-version explanatory comment | Migration comment preserves rationale for `version: 2` (Phase 3.10) |
| `components/layout/components/footer.tsx` | 108, 116 | Attribution link | Footer "Related" column links to upstream open-source projects per AGPLv3 §7(b) attribution |
| `lib/constants.ts` | 12 | Legacy cache-hydration fallback | `LEGACY_SYSTEM_NAME` is matched during cache hydration so pre-rebrand localStorage entries fall back to the current default (Phase 3.10) |

The two `features/channels/constants.ts` upstream-interop entries (lines 361
and 371) were annotated by Phase 3.10 / T5 with an explanatory comment
block above each literal — see those comments in source for the full
rationale.

## Expected output — Command 2 (locale JSON)

Each locale carries the same three keys: the `about.attribution.prefix`
sentence (intentional — names the upstream projects) and translations of
the two upstream-interop strings from `channels/constants.ts`. All other
keys must be clean.

```
--- web/default/src/i18n/locales/<locale>.json ---
84:    "about.attribution.prefix": "<RoutStack ... new-api ... one-api ...>"
1539:  "Format: AccessKey|SecretKey (or just ApiKey if upstream is New API)": "..."
1705:  "If connecting to upstream One API or New API relay projects, use OpenAI type instead unless you know what you are doing": "..."
```

Six locales: `en.json`, `fr.json`, `ja.json`, `ru.json`, `vi.json`,
`zh.json`. Line numbers are stable as of commit `4ba2b0d4`.

## Expected output — Command 3 (static assets / index.html)

```
(no output)
```

`web/default/public/` and `web/default/index.html` must be brand-clean.

## Verification — sanity-filter command

The smoke filter `grep -v 'intentional:'` removes the inline annotation
lines so reviewers can see only the literal occurrences:

```bash
grep -RInE 'New API|NewAPI|new-api|QuantumNous' \
  web/default/src --include='*.ts' --include='*.tsx' \
  | grep -v _test | grep -v 'intentional:'
```

Expected output: **12 lines** — the 17 matches under the smaller pattern
`New API|NewAPI|new-api|QuantumNous` (footer attribution links don't match
this narrower pattern) minus the **5** `// intentional:` annotation lines
in the three third-party files. Any difference is a regression and must
be reviewed: either a new annotation is needed, or a brand string slipped
into source and should be replaced.

## Bundle smoke (Phase 3.12)

Build the frontend and grep the bundled JS for survivors:

```bash
cd web/default && bun install && bun run build
grep -RhE 'New API|NewAPI|QuantumNous' dist/assets/*.js 2>/dev/null | head -50
```

Functionally-required tokens (third-party API names like the upstream
release URL and import-payload identifiers above) staying in the bundle
is fine. User-facing "New API" branding strings reaching the bundle is
a regression.

**Status as of commit `4ba2b0d4`:** bundle smoke is **deferred**.
`bun run build` fails on pre-existing missing-module errors inherited from
upstream-sync cherry-picks (`@/components/group-badge`,
`@/components/ui/titled-card` referenced from `features/keys`,
`features/wallet`, `features/subscriptions`). This is unrelated to the
brand grep gate and is tracked separately. Once the build is green, run
the bundle smoke and append the expected output here.

Live-browser smoke (`bun run dev` + manual screenshots of login /
dashboard / about / footer) remains a manual Wave C task.
