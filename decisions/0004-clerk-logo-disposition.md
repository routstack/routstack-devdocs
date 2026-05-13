# ADR 0004 — Disposition of `clerk-logo.tsx` / `clerk-full-logo.tsx`

> Output of plan task **3.9** (Audit `clerk-logo.tsx` / `clerk-full-logo.tsx`).
> Status: **Accepted — 2026-05-13**.
> Supersedes: nothing. Referenced by: [`../plans/rebrand.md`](../plans/rebrand.md) Phase 3.9.

## Decision

**Delete** both `web/default/src/assets/clerk-logo.tsx` and
`web/default/src/assets/clerk-full-logo.tsx`. They are unused third-party
brand assets belonging to Clerk Inc. (clerk.com) and have no place in
RoutStack.

## Findings

Audit performed against the `web/default/` source tree on 2026-05-13.

### What the files contain

Both files are official Clerk Inc. brand SVGs lifted from a shadcn-style
template:

- `clerk-logo.tsx` — the Clerk C-mark icon. Contains `<title>Clerk</title>`
  and `id='clerk'`; the SVG path is the canonical Clerk logomark.
- `clerk-full-logo.tsx` — the Clerk wordmark + mark, including Clerk's
  signature linear gradient `#17CCFC → #5D31FF → #F35AFF` (the published
  Clerk brand gradient) and the 5-glyph "Clerk" wordmark in `#1F0256`.

Neither file is RoutStack-original content. Both are recognisably Clerk's
trademarked identity.

### Where they are referenced

```
$ grep -RIn 'clerk-logo\|clerk-full-logo\|ClerkLogo\|ClerkFullLogo' web/
web/default/src/assets/clerk-full-logo.tsx:3:export function ClerkFullLogo(...)
web/default/src/assets/clerk-logo.tsx:4:export function ClerkLogo(...)
```

Only the file definitions themselves. **Zero import sites.** No `@clerk/*`
package in `web/default/package.json`. No Clerk authentication integration
anywhere in `web/default/src`. The files are dead code.

### How they got here

Most likely artefacts from the shadcn/ui-style template that
`web/default/` was bootstrapped from. They were never wired up in the
RoutStack frontend.

## Why neither "keep" nor "replace" fits

The Phase 3.9 audit framing offered a binary choice. Neither side applies:

- **Keep** would only be correct if RoutStack actually integrated Clerk
  as an auth provider and rendered Clerk's mark next to a "Sign in with
  Clerk" button. We don't. Keeping an unused third-party trademark asset
  in our repo serves no functional purpose and adds a small amount of
  trademark surface area we have no reason to carry.
- **Replace** assumes there is a render site to swap to a RoutStack mark.
  There is no render site — nothing imports either file. A replacement
  would just be a renamed second copy of `logo.tsx`.

The correct disposition is **delete**.

## Consequences

1. Two files removed:
   - `web/default/src/assets/clerk-logo.tsx`
   - `web/default/src/assets/clerk-full-logo.tsx`
2. No code changes elsewhere required (no imports to update).
3. Frontend type-check / build remain green for clerk-related symbols.
4. `routstack-devdocs/plans/rebrand.md` Phase 3.9 closes as `[x]`.

**Implementation note.** The deletions live in commit `b45e53e3` in
`routstack/`. That commit's headline message is about Wave A D2/D3
(cache-key + upstream-feed annotations) by a sibling agent — the staged
clerk-logo deletions were absorbed into it during a brief parallel-agent
working-tree race. `git show b45e53e3 -- web/default/src/assets/clerk-*`
confirms the file removals are present.

## What this ADR explicitly does NOT do

- Does not add a Clerk integration. Auth in RoutStack continues to use
  the existing first-party flow plus passkeys (see ADR 0003 Migration
  notes for `RPDisplayName`).
- Does not touch other `web/default/src/assets/*` files. The remaining
  assets — `logo.tsx`, `brand-icons/`, `custom/` — are RoutStack-owned or
  in-use and out of scope for this ADR.
- Does not change anything in `web/classic/` or `web/admin/`.

## Verification

```
$ grep -RIn 'clerk-logo\|clerk-full-logo\|ClerkLogo\|ClerkFullLogo' web/
(no output)
$ ls web/default/src/assets/clerk-*.tsx 2>&1
ls: ...: No such file or directory
```

- [x] Decision recorded
- [x] Plan task 3.9 closed
