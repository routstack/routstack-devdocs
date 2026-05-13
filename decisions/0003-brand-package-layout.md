# ADR 0003 — Brand-string package layout

> Output of plan task **0.6** (Define brand-string Go package layout).
> Status: **Accepted — 2026-04-30**.
> Supersedes: nothing. Referenced by: [`../plans/rebrand.md`](../plans/rebrand.md) Phase 2.

## Decision

A single Go package `common/brand` is the **source of truth** for every
product-identity string in the backend. Nothing else hard-codes brand strings.
The package exports compile-time constants only — no I/O, no DB access, no
config loading, no init functions.

```go
// common/brand/brand.go
package brand

const (
    Name         = "routstack"                          // technical: repo, packages, modules
    DisplayName  = "RoutStack"                          // human: UI, banner, emails (default for SystemName)
    Domain       = "routstack.com"                      // primary domain (owned)
    HomepageURL  = "https://routstack.com"              // marketing site
    DocsURL      = "https://docs.routstack.com"         // user docs (placeholder until live)
    SupportEmail = "support@routstack.com"              // user-facing support contact
    RepoURL      = "https://github.com/routstack/routstack"
    IssuesURL    = "https://github.com/routstack/routstack/issues"
)
```

## Why this layout

### Why `common/brand/` and not top-level `brand/`

- `common/` is new-api's existing convention for cross-cutting constants
  (`common.SystemName`, `common.Version`, `common.OptionMap`, …).
- Putting brand under `common/` keeps the import path local to a directory
  reviewers already trust and reduces churn in `go.mod` / module-internal
  references.
- A future split to top-level `brand/` is a one-shot `gofmt`-able rename, so
  this is reversible.

### Why constants and not `var`

- Compile-time constants cannot be mutated at runtime; reviewers can grep for
  `brand.X` and trust the value matches the source.
- Constants force any "deployer override" code path to go through
  `common.SystemName` (DB Option) explicitly — the override is intentional,
  not accidental.

### Why no init / no I/O

- `common/brand` is depended on by `common/`, `controller/`, `service/`,
  `setting/system_setting/`, … — making it package-init-free avoids import
  cycles and surprise side effects.
- A brand string changing because of a misconfigured env var is a category of
  bug we are deliberately ruling out.

## Runtime override semantics

`common.SystemName` is **kept** as a runtime-overridable variable, persisted in
the DB Option table, with `brand.DisplayName` as its default seed value.

| Source                                    | Wins | Used when                              |
| ----------------------------------------- | ---- | -------------------------------------- |
| DB Option `SystemName`                    | 1st  | Deployer set a custom name in admin UI |
| `brand.DisplayName` (compile-time)        | 2nd  | Fresh install, before first DB write   |

This preserves new-api's "deployer can rebrand the running instance" capability
while making sure RoutStack's own brand is the default and is unambiguous in
source.

**Rule for callers**:

- For any string that a deployer might legitimately want to customise per
  installation (UI title, email subjects, passkey RP display name) — read from
  `common.SystemName`, never from `brand.DisplayName` directly.
- For RoutStack's own identity (repo URL, support email, homepage, docs link,
  GitHub org) — read from `brand.X` directly. These do not get a DB override.

## Migration of existing call sites

| Current code                                        | After                                                                    |
| --------------------------------------------------- | ------------------------------------------------------------------------ |
| `var SystemName = "New API"` (`common/constants.go`) | `var SystemName = brand.DisplayName`                                     |
| Email subjects in `controller/misc.go`              | Unchanged — already read `common.SystemName`                              |
| Passkey `RPDisplayName` default                     | Unchanged — already reads `common.SystemName`                             |
| Boot banner in `common/sys_log.go`                  | Unchanged — already reads `common.SystemName`                             |
| Hard-coded `Calcium-Ion/new-api` URLs in `main.go`, `middleware/recover.go` | Replace with `brand.RepoURL` / `brand.IssuesURL`              |
| Upstream URLs in `controller/topup.go`, `channel-billing.go`, `subscription_payment_epay.go`, `relay/channel/openai/adaptor.go`, `common/init.go` | Triaged per Phase 2.7 — keep, replace with brand, or remove entirely |

## What does NOT belong in `common/brand`

- Version strings (`common.Version`) — version is a build artifact, not brand.
- Locale strings — i18n lives in `i18n/` and `web/default/src/locales/`.
- Internal/private code names (e.g. an internal feature flag with a
  brand-shaped name) — only public-facing identity belongs here.
- Anything fetched at runtime (env vars, DB, config files).

## Visibility & contract

- The package is **public Go API surface** but not a stability guarantee
  externally — these are our brand strings, downstream forks should not import
  them. Documented in package doc comment.
- All values are typed as `string` (Go untyped string constants); no helper
  functions in v1.

## Test discipline

A package-level test verifies non-empty values and basic shape:

```go
// common/brand/brand_test.go — minimal sanity check
func TestBrandConstantsNotEmpty(t *testing.T) { ... }
func TestBrandURLsParse(t *testing.T)         { ... }
```

No snapshot tests on values themselves — those would be tautological.

## Future evolution (out of scope for v1)

| Possible later addition                         | Trigger                            |
| ----------------------------------------------- | ---------------------------------- |
| Chinese sub-brand constant (e.g. `DisplayNameZH`) | When ADR locks `路栈` / `路斯` / other |
| Asset-path constants (logo SVG path)            | When we ship assets via `embed.FS`  |
| Build-time overridable `Channel` (oss / pro)    | When commercial edition ships       |

These are explicitly **not** added pre-emptively.

## Consequences locked in

1. Phase 2.1 creates `common/brand/brand.go` with the constants above and a
   single sanity test.
2. Phase 2.2 swaps `common.SystemName`'s default from `"New API"` to
   `brand.DisplayName`.
3. Phase 2.6 / 2.7 swap upstream GitHub URLs to `brand.RepoURL` / `brand.IssuesURL`.
4. Anywhere a hard-coded `routstack`, `RoutStack`, `routstack.com`, etc. string
   appears outside `common/brand/` and outside locale files, it is a bug to be
   fixed in code review (grep gate in Phase 6.1).

- [x] Decision recorded
- [x] Plan task 0.6 unblocked
- [x] Phase 2.1 / 2.2 / 2.6 / 2.7 are now implementable end-to-end without further decisions
