# RoutStack Design System v1

> **Status:** Draft — flips to `Frozen` at plan 011 task 1.0.3.
> **Companion ADR:** [`../decisions/0007-frontend-redesign.md`](../decisions/0007-frontend-redesign.md)
> **Companion plan:** [`../plans/011-frontend-redesign.md`](../plans/011-frontend-redesign.md)
> **Brand anchor:** [`../brand/README.md`](../brand/README.md)
>
> This file is the **single source of truth** for design tokens, type
> scale, spacing, motion, and visual-primitive conventions in
> `web/default/`. Implementation lives at
> `web/default/src/styles/tokens.css`; this spec defines what that file
> must contain.
>
> Once status is `Frozen`, any token rename or removal goes to
> `design-system-v2.md`. Additive token additions (new shade in an
> existing ramp, new motion preset) may land in this file behind a
> dated "v1.x additive notes" section at the bottom.

## Design principles

These are the rules that resolve disputes when two designers (or one
designer-LLM-pair-after-tea) disagree.

1. **One accent, one neutral.** Single brand hue (Blue 500), single
   neutral ramp (Slate). A second hue requires a new ADR.
2. **Density-first defaults.** Components default to compact spacing
   suited to dense data screens (this product is an API gateway admin).
   Comfortable / spacious variants are opt-in via `size` props.
3. **Monospace for data, sans for chrome.** Anything that is a value
   the user copies, types, or compares character-by-character (keys,
   tokens, IDs, model names, error codes, prices when shown as raw
   numbers) renders in JetBrains Mono. Headings, body, UI labels render
   in Geist.
4. **Motion is small and fast.** No motion exceeds 240ms. No motion is
   gratuitous. The product is a tool, not a marketing site.
5. **Tokens, not literals.** No hex colour, raw `rem` value, or hand-rolled
   shadow may appear in component source after B-Phase 1 ships.
   Components consume CSS custom properties via Tailwind utilities.
6. **Dark mode is first-class.** Every token has a `:root` value and a
   `.dark` value. Components are designed in dark first (the product's
   primary use mode at 2am is dark).
7. **shadcn/ui remains the primitive layer.** This spec re-skins
   shadcn; it does not replace it. Token names map cleanly onto
   shadcn's Tailwind v4 `@theme` convention.

## Brand foundations (locked from `brand/README.md`)

- **Primary mark stroke (light bg):** Slate 900 `#0F172A`
- **Primary mark stroke (dark bg):** Slate 200 `#E2E8F0`
- **OG background gradient:** Slate 950 → 800 `#0B1120 → #1E293B`
- **Accent / glow:** Blue 500 `#3B82F6` (at 25% opacity for glows;
  100% for interactive primary states)
- **Body text on dark:** Slate 200 / 300 `#E2E8F0` / `#CBD5E1`

These are not negotiable in v1; they predate this spec and shipped in
brand assets.

---

## Token inventory

All tokens are CSS custom properties, defined twice (light + dark). Light
values appear under `:root`; dark values appear under `.dark`. Tailwind v4
`@theme` block maps Tailwind utilities (`bg-background`, `text-primary`,
`border-border`, etc.) onto these tokens.

### Color tokens

#### Brand ramp (Blue, single accent)

| Token | Light | Dark | Use |
|---|---|---|---|
| `--brand-50` | `#EFF6FF` | `#1E3A8A` | brand-tinted backgrounds |
| `--brand-100` | `#DBEAFE` | `#1E40AF` | hover surfaces for brand elements |
| `--brand-300` | `#93C5FD` | `#60A5FA` | accents on dark, focus rings on light |
| `--brand-500` | `#3B82F6` | `#3B82F6` | **canonical accent.** primary buttons, links, focus |
| `--brand-700` | `#1D4ED8` | `#2563EB` | pressed / active state of brand-500 |
| `--brand-glow` | `oklch(from #3B82F6 l c h / 0.25)` | `oklch(from #3B82F6 l c h / 0.25)` | hero glow, OG image accent. **Already locked by `brand/README.md`.** |

#### Neutral ramp (Slate spine)

| Token | Light value (`:root`) | Dark value (`.dark`) | Use |
|---|---|---|---|
| `--neutral-0` | `#FFFFFF` | `#0B1120` | page background extreme |
| `--neutral-50` | `#F8FAFC` | `#0F172A` | app background |
| `--neutral-100` | `#F1F5F9` | `#1E293B` | surface 1 (cards, panels) |
| `--neutral-200` | `#E2E8F0` | `#334155` | surface 2 (raised), borders strong |
| `--neutral-300` | `#CBD5E1` | `#475569` | borders default |
| `--neutral-400` | `#94A3B8` | `#64748B` | borders strong / muted icons |
| `--neutral-500` | `#64748B` | `#94A3B8` | muted text |
| `--neutral-700` | `#334155` | `#CBD5E1` | body text secondary |
| `--neutral-900` | `#0F172A` | `#E2E8F0` | body text primary |
| `--neutral-950` | `#020617` | `#F8FAFC` | extreme text emphasis |

#### Semantic aliases (what components actually consume)

These are stable across v1.x; ramp tokens above may shift values without
breaking components.

| Semantic | Light | Dark | Notes |
|---|---|---|---|
| `--background` | `--neutral-50` | `--neutral-50` | page |
| `--foreground` | `--neutral-900` | `--neutral-900` | body text |
| `--surface-1` | `--neutral-100` | `--neutral-100` | cards |
| `--surface-2` | `--neutral-200` | `--neutral-200` | raised surfaces |
| `--muted` | `--neutral-200` | `--neutral-200` | muted surfaces |
| `--muted-foreground` | `--neutral-500` | `--neutral-500` | secondary text |
| `--border` | `--neutral-300` | `--neutral-300` | borders |
| `--input` | `--neutral-300` | `--neutral-300` | form borders |
| `--ring` | `--brand-500` | `--brand-500` | focus ring |
| `--primary` | `--brand-500` | `--brand-500` | primary buttons / links |
| `--primary-foreground` | `--neutral-0` | `--neutral-0` | text on `--primary` |
| `--primary-hover` | `--brand-700` | `--brand-700` | pressed primary |
| `--accent` | `--brand-100` | `--brand-100` | accent backgrounds (dark = Blue 800) |
| `--accent-foreground` | `--brand-700` | `--brand-300` | text on `--accent` |

#### Status colors (success / warning / danger / info)

Single shade each; no ramps in v1 (out of scope until proven needed).

| Token | Light hex | Dark hex |
|---|---|---|
| `--success` | `#10B981` (Emerald 500) | `#34D399` (Emerald 400) |
| `--success-foreground` | `--neutral-0` | `--neutral-0` |
| `--warning` | `#F59E0B` (Amber 500) | `#FBBF24` (Amber 400) |
| `--warning-foreground` | `--neutral-900` | `--neutral-900` |
| `--danger` | `#EF4444` (Red 500) | `#F87171` (Red 400) |
| `--danger-foreground` | `--neutral-0` | `--neutral-0` |
| `--info` | `--brand-500` | `--brand-300` | alias to brand; status banners |
| `--info-foreground` | `--neutral-0` | `--neutral-0` |

#### Chart palette (data viz only)

Used by `@visactor/react-vchart` series. Picked for distinguishability
in light + dark, plus accessibility (avoid red/green only encoding).

| Token | Hex | Series role |
|---|---|---|
| `--chart-1` | `#3B82F6` | primary (Blue, brand) |
| `--chart-2` | `#10B981` | secondary (Emerald) |
| `--chart-3` | `#F59E0B` | tertiary (Amber) |
| `--chart-4` | `#8B5CF6` | quaternary (Violet) |
| `--chart-5` | `#EC4899` | quinary (Pink) |
| `--chart-6` | `#64748B` | "other / muted" (Slate) |

### Typography tokens

Two font families, both variable, both self-hosted via
`@fontsource-variable`. No third font in v1.

#### Family

| Token | Value |
|---|---|
| `--font-sans` | `'Geist Variable', ui-sans-serif, system-ui, sans-serif` |
| `--font-mono` | `'JetBrains Mono Variable', ui-monospace, 'SFMono-Regular', Menlo, monospace` |

Note: `JetBrains Mono Variable` matches plan 011's spec. The earlier ADR
candidate "Geist Mono" is also acceptable; pick one in task 1.2.1, document
in the commit message, freeze.

#### Size scale (rem-based, 16px root)

| Token | Value | Use |
|---|---|---|
| `--text-xs` | `0.75rem` (12px) | captions, dense table cells |
| `--text-sm` | `0.875rem` (14px) | body in dense UI, form labels |
| `--text-base` | `1rem` (16px) | comfortable body, default |
| `--text-md` | `1.125rem` (18px) | comfortable headings |
| `--text-lg` | `1.25rem` (20px) | h4 |
| `--text-xl` | `1.5rem` (24px) | h3 |
| `--text-2xl` | `2rem` (32px) | h2 |
| `--text-3xl` | `2.5rem` (40px) | h1 / hero |

#### Line-height + tracking

| Token | Value |
|---|---|
| `--leading-tight` | `1.1` |
| `--leading-snug` | `1.25` |
| `--leading-normal` | `1.5` |
| `--leading-relaxed` | `1.65` |
| `--tracking-tight` | `-0.02em` |
| `--tracking-normal` | `0` |
| `--tracking-wide` | `0.04em` |

#### Weight (Geist Variable)

| Token | Value | Use |
|---|---|---|
| `--weight-regular` | `400` | body |
| `--weight-medium` | `500` | UI labels, table headers |
| `--weight-semibold` | `600` | headings |
| `--weight-bold` | `700` | hero, emphasis |

### Spacing (4px base, 9 steps)

| Token | Value | Use |
|---|---|---|
| `--space-0` | `0` | reset |
| `--space-1` | `0.25rem` (4px) | tight icon-to-text |
| `--space-2` | `0.5rem` (8px) | tight cell padding |
| `--space-3` | `0.75rem` (12px) | dense form gaps |
| `--space-4` | `1rem` (16px) | default gaps |
| `--space-5` | `1.5rem` (24px) | section spacing |
| `--space-6` | `2rem` (32px) | comfortable section spacing |
| `--space-8` | `3rem` (48px) | between major page blocks |
| `--space-10` | `4rem` (64px) | hero / landing breaks |

### Radius (5 steps)

| Token | Value | Use |
|---|---|---|
| `--radius-none` | `0` | reset |
| `--radius-sm` | `0.25rem` (4px) | input corners |
| `--radius-md` | `0.5rem` (8px) | **default for cards / buttons** |
| `--radius-lg` | `0.75rem` (12px) | dialog / sheet |
| `--radius-full` | `9999px` | pill badges, avatar |

### Shadow (4 steps, dark-aware)

Light values use soft drop-shadows; dark values use subtler shadows + a
ring for separation.

| Token | Light | Dark |
|---|---|---|
| `--shadow-sm` | `0 1px 2px 0 rgb(0 0 0 / 0.05)` | `0 1px 2px 0 rgb(0 0 0 / 0.4)` |
| `--shadow-md` | `0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.05)` | `0 4px 6px -1px rgb(0 0 0 / 0.5)` |
| `--shadow-lg` | `0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.05)` | `0 10px 15px -3px rgb(0 0 0 / 0.6)` |
| `--shadow-glow` | `0 0 0 1px var(--brand-500), 0 0 24px var(--brand-glow)` | same | focus emphasis, OG-image glow at small scale |

### Motion (4 durations, 4 easings)

Hard cap at 240ms in v1.

| Token | Value | Use |
|---|---|---|
| `--duration-instant` | `60ms` | micro-interactions (icon swap) |
| `--duration-fast` | `120ms` | hover, focus |
| `--duration-base` | `180ms` | default open/close |
| `--duration-slow` | `240ms` | dialogs, drawers |
| `--ease-out` | `cubic-bezier(0.16, 1, 0.3, 1)` | default for entry |
| `--ease-in` | `cubic-bezier(0.7, 0, 0.84, 0)` | exit |
| `--ease-in-out` | `cubic-bezier(0.65, 0, 0.35, 1)` | reversible state |
| `--ease-linear` | `linear` | progress bars |

### Z-index (named bands)

| Token | Value | Use |
|---|---|---|
| `--z-base` | `0` | default flow |
| `--z-raised` | `10` | sticky headers, cards-with-hover |
| `--z-overlay` | `100` | dropdowns, popovers, tooltips |
| `--z-modal` | `1000` | dialogs, sheets, drawers |
| `--z-toast` | `1100` | sonner / toast |
| `--z-cmdk` | `1200` | command palette is on top of everything |

---

## Visual primitives (composition rules)

These are not tokens but conventions for how primitives compose tokens
into recognisable RoutStack-ness.

### EmptyState

```
[Icon (lucide, --neutral-400, 48px)]
[Title --text-md --weight-semibold --foreground]
[Description --text-sm --muted-foreground]
[Optional CTA button]
```

All four spacing gaps are `--space-3`. Container max-width
`28rem`, centered, padded `--space-8` vertical.

### LoadingSkeleton

- Bone colour: `--neutral-200` on light, `--neutral-200` on dark.
- Shimmer optional, `--duration-slow` linear infinite.
- Match the silhouette of the eventual content. Don't show generic bars
  when the real content is a 7-column table.

### Code / value rendering

- Inline values: `<code>` with `font-mono`, `--surface-1` background,
  `--radius-sm`, `--space-1` horizontal padding.
- Block code: Shiki dual themes. Background `--neutral-100` light /
  `--neutral-100` dark. Line numbers in `--muted-foreground`.
- Copy button: `--neutral-400` default, animates to `--success` on
  copy. 1200ms total: 120ms in, 800ms hold, 280ms out.

### Form layout

- Label above input, `--text-sm --weight-medium --foreground`.
- Help text below input, `--text-xs --muted-foreground`.
- Error text replaces help text, same size, `--danger`.
- Field spacing within a section: `--space-4`.
- Section spacing: `--space-6`.

### Data table

- Default density: **compact** (row height = `--space-8` = 32px).
- Row hover: `--surface-1`.
- Selected row: `--accent` background, `--accent-foreground` text.
- Column header: `--text-xs --weight-medium --muted-foreground`,
  uppercase, `--tracking-wide`.
- Cell typography: `--text-sm`. Mono values render in `--font-mono`.
- Sticky first column on horizontal scroll for tables > 6 columns.

### Command palette (`cmdk`)

- Width: `min(640px, calc(100vw - --space-8))`.
- Position: `top: 20vh` (not centered — it's a tool, not a modal).
- Backdrop: `--neutral-950 / 0.5`, blurred 8px.
- Items: `--text-sm`, icon left, label center, kbd shortcut right.
- Selected item: `--accent` background.
- Group headers: `--text-xs --weight-medium --muted-foreground`,
  uppercase, `--tracking-wide`.
- Empty state inside palette: small, single line, no illustration.

### Sidebar (after IA Phase 2.1)

- Three clusters: Workspace, Catalog, Admin.
- Cluster header: same style as cmdk group header.
- Item: `--text-sm`, icon left (`size-4`), label, optional badge right.
- Active item: `--surface-2` background, `--foreground` text,
  `--brand-500` left rail (2px).
- Collapsed: icon-only, hover reveals label as tooltip.

---

## Implementation contract (Tailwind v4 mapping)

`tokens.css` defines the CSS custom properties under `:root` and
`.dark`. A single Tailwind `@theme` block maps utility names to these
properties, e.g.:

```css
/* tokens.css (excerpt) */
:root {
  --background: var(--neutral-50);
  --foreground: var(--neutral-900);
  --primary: var(--brand-500);
  --primary-foreground: var(--neutral-0);
  /* … */
}

.dark {
  --background: var(--neutral-50);   /* same NAME, different value pulled from .dark ramp */
  --foreground: var(--neutral-900);
  /* … */
}

@theme {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --font-sans: var(--font-sans);
  --font-mono: var(--font-mono);
  --radius-md: var(--radius-md);
  /* … */
}
```

Components consume utilities (`bg-background`, `text-primary`,
`font-mono`, `rounded-md`) and never CSS-prop-direct except in
tokens.css itself.

---

## Anti-patterns (what v1 forbids)

- **Hex colours in component source.** Use semantic tokens.
- **Hand-rolled rem / px values for spacing.** Use spacing tokens.
- **Multiple shades of the same hue chosen ad hoc.** All blues must come
  from the brand ramp.
- **Multi-stop gradients in product chrome.** Reserved for marketing
  surfaces (landing hero, OG image). Product UI uses solid surfaces or
  single-stop subtle tints.
- **Custom animations exceeding 240ms.** If a motion truly needs more
  duration, it's not chrome — it's a feature, and gets its own ADR.
- **Generic empty illustrations from upstream stock.** Use the
  EmptyState primitive with a lucide icon; no illustration art in v1.
- **Inline `style={{...}}`** for design properties. Only allowed for
  truly dynamic computed values (e.g., progress bar widths).

---

## v1.x additive notes

Reserve this section for additive tokens added after `Frozen`. Each
entry must include date and rationale.

*(empty at v1.0 — populated as additive tokens land in v1.x)*
