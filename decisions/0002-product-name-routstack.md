# 0002 — Product Name: RoutStack

- **Status:** Accepted (2026-04-30)
- **Supersedes:** working name from initial repo skeleton (no prior ADR)
- **Related:** [`../brainstorm/product-naming.md`](../brainstorm/product-naming.md)
  (full exploration log, 5 rounds, ~70 candidates)

## Context

The project — an OpenAI-compatible LLM gateway forked from `new-api` — needed
a product name to replace the working placeholder. Initial discovery surfaced
three concerns with `RoutStack`:

1. `Rout` carries a negative English meaning ("decisive defeat")
2. `Routstr` exists as a 1-letter-different project in adjacent space
3. The `*Stack` naming pattern looked saturated in tech generally

These concerns triggered a 5-round exploration covering ~70 candidates across
classical roots (Junctura, Portula), Chinese-friendly short words (Lyra, Vela,
Volo), pinyin compounds (Tongyu, Qiyun, Shulu), and coined names (Vorana,
Harova, Trolan).

## Decision

Adopt **RoutStack** as the official product name.

- **Display form:** `RoutStack` (CamelCase, signals "Rout" + "Stack" composition)
- **Technical form:** `routstack` (lowercase — repo, packages, modules, domains)
- **Chinese sub-brand:** *to be decided in a follow-up ADR* — leading candidates
  are 路栈 (lùzhàn — "route stack") and 路斯 (lùsī — phonetic). Not blocking;
  English brand stands on its own.

## Rationale

After exhaustive exploration, **RoutStack has the strongest asset position of
any candidate evaluated**:

| Asset                  | Status                          |
| ---------------------- | ------------------------------- |
| `routstack.com`        | ✅ owned by project owner        |
| `routstack.ai`         | ✅ available                     |
| `routstack.io`         | ✅ available                     |
| `routstack.co`         | ✅ available                     |
| `routstack.dev` / `.app` | 🟡 likely available (ambiguous whois) |
| `github.com/routstack` (org)  | ✅ available (404)        |
| `npm/routstack`        | ✅ available (404)               |
| Docker Hub `routstack` | ⚠️ namespace responds 200 — needs human verification, fallback to `routstack-ai` |

No other candidate scored above 6/10 on assets; RoutStack scored 9/10.

### Re-calibration of original concerns

**1. "Rout = defeat" English meaning** — downgraded from blocker to non-issue:

- Primary market is Chinese-speaking developers; `routstack` reads as
  "路特斯塔克" or simply as a Latinization of "route" — no negative trigger
- For English readers, `Rout` is recognizable as a colloquial variant of
  `Route` (cf. Splunk, Anthropic, Vercel — none of these have transparent
  etymologies and it doesn't matter)
- Narrative framing is trivial: "Rout = the colloquial form of Route, plus Stack"

**2. Routstr competitor (1 letter off)** — downgraded from blocker to mild:

- `Routstr/protocol` GitHub repo: 39 stars, 2 forks, "technical specification
  and improvement protocol" for **Bitcoin + Nostr decentralized routing**
- Audience: crypto-native developers. Zero overlap with RoutStack's audience
  (Chinese-speaking developers, self-hosting teams, relay-station operators)
- SEO collision risk near zero — Chinese search queries for "LLM 网关" /
  "openai 兼容 中转站" will not surface a Bitcoin protocol project

**3. `*Stack` pattern saturation** — downgraded from concern to non-issue:

- The pattern is saturated in *frontend tooling* (TanStack, Restack), not in
  the LLM-gateway space
- Direct competitors (LiteLLM, Langfuse, Helicone, Portkey, OpenRouter, One
  API, New API) all use non-`*Stack` names — `*Stack` is differentiating in
  this niche, not generic

### Why not Shulu (the pinyin runner-up)

Shulu (枢路, "hub-route") had stronger Chinese semantic coupling but weaker
asset position:

- `shulu.com` is a 24-year GoDaddy parked domain (`clientTransferProhibited`
  + 3 other locks) — acquisition would be slow and uncertain
- `github.com/shulu` (bare username) is taken; only `shulu-ai` org form is free
- Net asset score: 5/10 vs RoutStack's 9/10

The marginal Chinese-semantic gain does not justify giving up `.com` ownership
or the bare GitHub org name. A Chinese sub-brand layered on top of RoutStack
captures the same upside without the asset penalty.

## Consequences

### Immediate

- All `dev-docs` placeholders that read `RootStack` are corrected to `RoutStack`
- `routstack-devdocs/plans/rebrand.md` Phase 0.7 (naming workstream) closes
- `routstack-devdocs/brainstorm/product-naming.md` marked as `Accepted` and
  archived for reference (not deleted — exploration record has value)

### Near-term (Phase 0.6 onward)

- Owner registers `routstack.ai` and `routstack.io` (defensive)
- Owner creates `github.com/routstack` GitHub organization
- Owner reserves `routstack` on npm and Docker Hub
- Brand package layout (`common/brand/brand.go`) uses `RoutStack` / `routstack`
  consistently — see follow-up ADR for the package contract

### Open items (not blocking)

- Chinese sub-brand decision (`路栈` vs `路斯` vs other) → separate ADR when
  ready
- USPTO / 中国商标局 trademark search before any commercial launch
- Domain acquisition for `.dev` / `.app` if owner wants the full set

## Alternatives considered (summary)

See `../brainstorm/product-naming.md` for the full log. Top-3 alternatives:

| Name        | Best property                       | Disqualifier                                |
| ----------- | ----------------------------------- | ------------------------------------------- |
| Shulu (枢路) | strongest Chinese semantic          | `.com` parked, bare GH name taken           |
| Junctura    | clean Latin etymology, GH free      | 4-syllable, awkward Chinese transliteration |
| Vorana      | coined, no cultural baggage         | zero Chinese semantic anchor                |
