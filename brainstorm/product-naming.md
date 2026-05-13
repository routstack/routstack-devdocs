# Naming Workstream — Phase 0.7

> Replaces the working name `routstack` / `RootStack`. Triggered after we
> discovered: (a) `rootstack.com` is occupied by a 14-year-old software firm,
> (b) `Routstr` is a direct competitor in the LLM-routing space (1 letter off),
> (c) "Rout" carries a negative English meaning (= rout/decisive defeat),
> (d) the `*Stack` naming pattern is over-saturated in AI infra (TanStack,
> Restack, RUNSTACK, RouteStack ×3, Routstr).
>
> Sunk cost on `routstack.com`: ~$10/year — negligible; not worth keeping a
> bad name for.

## Positioning (assumptions to be confirmed by owner)

| Axis | Assumption |
| ---- | ---------- |
| Product | OpenAI-compatible LLM API gateway + billing + user management |
| Primary market | Chinese-speaking developers/teams/relay-station operators; English secondary |
| Business model | Self-host + subscription + relay/charge-through (not closed-source) |
| Tone | Professional, restrained, not flashy |
| Long-horizon | LLM infrastructure brand, not single-tool |

## Naming filters

**Exclude**

- `*Stack` / `*Route*` / `*Gateway*` word families (saturated in our space)
- `Open*` / `AI*` prefixes (overused)
- Generic English single words (Channel, Bridge, Hub, Stream)
- Length > 8 letters
- Rare letters (standalone x/z/q) that hurt typing

**Prefer**

- 4–7 letters
- Subtle "passage / junction / relay" semantics, not literal
- One-second pronounceable for both EN and zh-CN speakers
- `.com` likely registrable

## Round 1 candidates (15)

### A. Classical passage / junction

| Name | Etymology | Pitch |
| ---- | --------- | ----- |
| Sluice | water sluice gate | Narrow controlled flow — gateway essence |
| Postern | castle's secondary gate | Side-passage — fits relay-station feel |
| Pharos | Lighthouse of Alexandria | Beacon / waypoint, classical |
| Tessera | Latin: tile / token | Same root as LLM "token" |
| Junctura | Latin: junction | Routing semantics without hitting "Route" |

### B. Confluence / flow

| Name | Etymology | Pitch |
| ---- | --------- | ----- |
| Conflu | confluence (truncated) | Multi-source merge |
| Plexa | plexus (nerve plexus) | Many-to-many connection |
| Estua | estuary (truncated) | River-meets-sea convergence |

### C. Coined (highest availability)

| Name | Pitch |
| ---- | ----- |
| Klyo | 4 letters, crisp |
| Modri | unique, no known brand collision |
| Veron | translates well to zh-CN as 维朗 |
| Lirin | softer tone |
| Trovi | sharp, short |

### D. Real word with character

| Name | Pitch |
| ---- | ----- |
| Pylon | transmission tower / relay station |
| Quill | feather / writing instrument |

## Round 1 availability check (2026-04-30)

Legend: ✅ free, ❌ taken, ⚠️ taken but parked / inactive.

| Name      | `.com`                    | `.ai` | `.io` | `github.com/<name>` | Notes                                             |
| --------- | ------------------------- | ----- | ----- | ------------------- | ------------------------------------------------- |
| Sluice    | ❌ 1998                    | ❌     | —     | —                   | Common English word; high collision risk          |
| Postern   | ❌ 1997                    | ❌     | —     | —                   | Real word; gate/passage but obscure               |
| Pharos    | ❌ 1997                    | ❌     | —     | —                   | Used by multiple existing products                |
| Tessera   | ❌ 1993                    | ❌     | —     | —                   | Tessera Therapeutics is public-traded; conflict   |
| Junctura  | ⚠️ 2015 GoDaddy parked    | ✅     | ✅     | ✅ (404)             | **Strongest semantic + only free GH username**    |
| Conflu    | ❌ 2018                    | ❌     | —     | —                   | Confluence association                            |
| Plexa     | ❌ 1996                    | ❌     | —     | —                   | Multiple AI/medtech "Plexa*" exist                |
| Estua     | ⚠️ 2004 GoDaddy parked    | ✅     | —     | —                   | Truncation, no inherent meaning                   |
| Klyo      | ❌ 2007                    | ❌     | —     | —                   | —                                                 |
| Modri     | ⚠️ 2005 GoDaddy parked    | ✅     | ✅     | ❌                   | Luka Modrić association                           |
| Veron     | ❌ 1998                    | ❌     | —     | —                   | "Veron" is a registered insurance brand           |
| Lirin     | ⚠️ 2009 GoDaddy parked    | ✅     | ✅     | ❌                   | Reads as a personal name                          |
| Trovi     | ❌ 2000                    | ❌     | —     | —                   | Past adware association                           |
| Pylon     | ❌ 1997                    | ❌     | —     | —                   | Pylon.com is active business                      |
| Quill     | ❌ 1994                    | ❌     | —     | —                   | Staples-owned site historically                   |

### Round 2 (Latin/Greek passage roots) — 2026-04-30

| Name     | `.com`                   | `.ai` | `github.com/<name>` | Notes                                          |
| -------- | ------------------------ | ----- | ------------------- | ---------------------------------------------- |
| Portula  | ⚠️ 2004 NetSol parked    | ✅     | ❌                   | Latin "small gate"; GH user taken              |
| Trinari  | ⚠️ 2025-07 GoDaddy *new* | ✅     | ❌                   | Recent .com registration → someone may launch  |
| Klivora  | ⚠️ 2025-04 NameCheap *new* | ✅   | —                   | Recent .com → likely active project            |
| Vexillo  | ⚠️ 2025-01 GoDaddy *new* | ✅     | —                   | Recent .com → likely active project            |
| Foramen  | ❌                        | ✅     | ❌                   | Medical anatomical term                        |
| Hodia    | ❌ 2000 NetSol           | ✅     | ❌                   | Coined; GH user taken                          |
| Dromus   | —                        | ✅     | ❌                   | Coined Greek; GH user taken                    |

### Eliminated

All Round 1 candidates except Junctura — collision on at least two of
{`.com`, `.ai`, GitHub username, established competitor}.

All Round 2 candidates with GH username taken (Portula, Trinari, Modri,
Foramen, Hodia, Dromus, Lirin) → unworkable for a code-first project.

### Survivor

**Junctura** is currently the only candidate where:

- `.ai` is registrable (primary AI domain)
- `.io` is registrable (technical fallback)
- GitHub username `junctura` returns 404 (the only one)
- Latin meaning ("a joining / junction") fits LLM-gateway semantics
- No existing competitor in AI infrastructure space

Caveats:

- 4 syllables (`jun-c-tu-ra`) → relatively long for English
- Chinese transliteration is awkward (`junkutula` / `君克图拉` etc.)
- `.com` is parked but inactive — would need workaround (use `.ai` as primary)

## Round 3 — Chinese-friendly short words (2026-04-30)

After confirming Chinese-market priority, criteria switched to: 4–5 letters,
CVCV structure, natural pinyin or Latin pronunciation. 12 candidates tested
(Lyra, Vela, Mira, Volo, Vado, Cito, Lumen, Nimbus, Bora, Helo, Kima, Tamo).

**Result: all eliminated.** Every `.com` registered before 2003; all `.ai`
registered during 2022–2024 AI boom. Volo had a free GitHub username but
collides with ByteDance CloudWeGo Volo (Go RPC framework) — fatal in the
Chinese developer market. Lumen collides with NYSE-listed Lumen Technologies.

## Round 4 — relaxed (drop `.com` requirement)

16 candidates across pinyin (tongtu, qitu, yuntong), Latin coined (junio,
vorto, plexor), and natural words (limen, nodus, vexa, loom).

**Result: every bare GitHub username taken.** Confirms hypothesis: any
pronounceable 4–6 letter name on GitHub is squatted in 2026.

## Round 5 — accept `{name}-ai` GitHub org pattern (industry standard)

26 candidates. Filter: `github.com/{name}-ai` org name available
(LiteLLM/BerriAI, Portkey-AI, OpenRouterTeam pattern).

| Survivor | `.ai` | `.io` | GH `{name}-ai` | Note                          |
| -------- | ----- | ----- | -------------- | ----------------------------- |
| shulu    | ✅     | ✅     | ✅              | Strong: 枢路 = "hub-route"    |
| xunda    | ✅     | ✅     | ✅              | ❌ collides with Schindler 迅达 |
| vorana   | ✅     | ✅     | ✅              | Coined, no cultural anchor    |
| harova   | ✅     | ✅     | ✅              | Coined, no cultural anchor    |
| trolan   | ✅     | ✅     | ✅              | "trol-" → troll association   |

## Final round — re-evaluation of RoutStack against the survivors

After 5 rounds, owner asked: "what about the current name?" — triggering a
fresh availability scan with the same methodology.

| Asset                  | RoutStack | Shulu (best alt) |
| ---------------------- | --------- | ---------------- |
| `.com`                 | ✅ owned   | ❌ parked since 2002 |
| `.ai`                  | ✅         | ✅                |
| `.io`                  | ✅         | ✅                |
| `.co`                  | ✅         | ❌                |
| `github.com/<name>` (bare org) | ✅ | ❌                |
| `github.com/<name>-ai`         | ✅ | ✅                |
| npm                    | ✅         | ✅                |
| **Score**              | **9/10**  | **5/10**         |

Original concerns about RoutStack re-evaluated:

- **"Rout = defeat"**: invisible in Chinese-first market; framable in English
- **Routstr competitor**: 39 stars, Bitcoin/Nostr protocol, zero audience overlap
- **`*Stack` saturation**: not present in LLM-gateway niche specifically

## Decision — **RoutStack** (Accepted 2026-04-30)

Locked. See [`../decisions/0002-product-name-routstack.md`](../decisions/0002-product-name-routstack.md)
for full rationale and consequences.

- Display: `RoutStack`
- Technical: `routstack`
- Chinese sub-brand: TBD in a follow-up ADR (candidates: 路栈 / 路斯)
