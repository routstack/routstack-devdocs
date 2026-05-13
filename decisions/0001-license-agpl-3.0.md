# License Findings — Phase 0.5 Output

> Output of plan task **0.5** (Verify LICENSE compatibility).
> Status: **DECIDED — Option A (Accept AGPL-3.0, publish source).**

## What we found

| Project                      | License        | Notes                                  |
| ---------------------------- | -------------- | -------------------------------------- |
| `songquanpeng/one-api`       | **MIT**        | Ancestor project (permissive)          |
| `Calcium-Ion/new-api`        | **AGPL-3.0**   | Direct fork source — re-licensed under copyleft |
| Our fork (`RoutStack`)       | *forced AGPL-3.0* | Inherited; cannot relax the parent license |

## Why this matters

AGPL-3.0 is **strong copyleft**, materially different from MIT/Apache-2.0:

1. **Network-use trigger (§13)** — if we run the modified software as a network
   service (which is exactly what a paid API gateway is), users who interact
   with the service over a network must be **offered the complete source
   code** of our modified version, on the same terms.
2. **Same-license requirement** — any derivative we publish must also be
   licensed under AGPL-3.0. We cannot ship a "closed-source paid SaaS based
   on new-api"; the source must be available to paying users on request.
3. **Attribution + license notice preservation** — original copyright and
   license headers must be retained (manageable; this is normal).
4. **Patent grant** — included.

## Implications for the RoutStack business model

The original brief is "去品牌化、收费、自有品牌的中转站". Under AGPL-3.0:

- ✅ **Allowed**: charge money, run as SaaS, change the brand, sell access,
  add proprietary infrastructure (deploy configs, hosting, support).
- ⚠️ **Required**: publish modified source to anyone who uses the network
  service. We cannot keep the codebase private once anyone uses our hosted
  service, even if they pay.
- ❌ **Not allowed**: re-license as MIT/Apache/proprietary; ship closed-source
  binaries while denying users access to the source.

## Options

### Option A — Accept AGPL-3.0, publish source

- Keep `Calcium-Ion/new-api` as the fork base.
- Publish RoutStack source on GitHub under AGPL-3.0.
- Business model relies on hosting/support/SLA, not source secrecy.
- Pros: keeps all of new-api's added features (Midjourney, more channels, modern UI).
- Cons: competitors can run our code; brand and ops become the moat.

### Option B — Switch fork base to `songquanpeng/one-api` (MIT)

- Ditch `../refs/new-api`, clone `../refs/one-api` instead.
- License-wise free to keep proprietary or release under any license.
- Pros: maximum freedom; closed-source paid SaaS is allowed.
- Cons: lose new-api's enhancements; need to assess feature gap (Midjourney, channel adapters, modern web/default UI, etc.).

### Option C — Cherry-pick from new-api into a one-api base

- Start from one-api (MIT), selectively port specific features from new-api.
- Each ported chunk inherits AGPL unless we re-implement it; mixing licenses
  in one binary effectively forces the whole work to AGPL.
- Pros: full feature set if we re-implement carefully.
- Cons: high engineering cost; legal risk if "re-implementation" is too close
  to the AGPL original. Generally not worth the effort.

### Option D — Use a different upstream entirely

- Candidates: `LobeHub/lobe-chat` (MIT, but chat-focused not gateway),
  Helicone (MIT, observability-leaning), `BerriAI/litellm` (MIT, library),
  `Portkey-AI/gateway` (MIT, gateway).
- Pros: clean license + maintained alternative.
- Cons: feature parity with new-api requires investigation.

## Recommendation

If the business case for closed-source matters → **Option B** (one-api MIT base).
If we are happy publishing source and competing on hosting/ops → **Option A** (accept AGPL-3.0).
**Option C is not recommended** — high effort, legal grey area.
**Option D requires a separate evaluation cycle** before deciding.

## Decision

**Owner decision: Option A — Accept AGPL-3.0, publish source.**

Recorded by project owner. Rationale:

- Keep all of new-api's value-add features (Midjourney, modern React UI in
  `web/default/`, additional channel adapters) without re-implementing them.
- The business model does **not** depend on source secrecy; competitive moat
  will come from operations, brand, hosting, and support — not from hiding
  code.
- Avoid the cost and uncertainty of negotiating a private commercial license
  from QuantumNous (no published price; small/new vendor as of 2025 ICP filing).

### Consequences locked in

1. **License of RoutStack**: AGPL-3.0 (inherited, unchangeable while we
   keep `Calcium-Ion/new-api` as the fork base).
2. **Source publication**: the RoutStack repository will be published
   publicly on GitHub. Anyone interacting with a hosted RoutStack instance
   over the network is entitled to the corresponding source under §13.
3. **Attribution**: original copyright headers and the upstream LICENSE
   are preserved. A `NOTICE` file will record attribution to
   `Calcium-Ion/new-api` (AGPL-3.0) and `songquanpeng/one-api` (MIT).
4. **No re-licensing**: we cannot relax to MIT/Apache. Any third-party
   contributions we accept must be compatible with AGPL-3.0.
5. **Plan task 5.4** stays scoped as: keep the inherited AGPL-3.0
   `LICENSE` file unchanged, add a `NOTICE` file for attribution.

- [x] Owner decision recorded above
- [x] Plan task 0.5 unblocked
- [x] Plan task 5.4 (LICENSE/NOTICE) re-scoped per Option A
