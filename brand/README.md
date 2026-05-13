# RoutStack Brand Kit

This directory contains the source SVGs and exported PNG/ICO assets for the
RoutStack visual identity. **All assets here are RoutStack-original work**,
not derived from upstream new-api branding.

## Layout

```
brand/
├── README.md           — this file
├── source/
│   ├── mark.svg        — primary geometric mark (24×24 viewBox, scalable)
│   ├── wordmark.svg    — mark + "RoutStack" text (280×64 viewBox)
│   └── og-image.svg    — social preview card (1200×630, two-line tagline + provider chips)
└── export/
    ├── mark-{16,32,64,128,180,256,512,1024}.png  — square mark, transparent BG
    ├── wordmark-{280,560}.png                    — mark + text combined
    ├── og-image-1200x630.png                     — Open Graph / Twitter Card preview
    └── favicon.ico                               — multi-size ICO (16/32/64/128/256)
```

## Live use

These assets are deployed into the public repo at:

- `routstack/web/default/public/favicon.ico` — browser tab icon
- `routstack/web/default/public/logo.png` — 180×180 social/PWA icon
- `routstack/web/default/public/og-image.png` — `<meta property="og:image">`
- `routstack/web/default/src/assets/logo.tsx` — inline SVG component (mirrors `mark.svg`)

## Color palette (current pass)

| Use | Color | Hex |
|---|---|---|
| Primary stroke (mark on light bg) | Slate 900 | `#0F172A` |
| Mark stroke (on dark bg) | Slate 200 | `#E2E8F0` |
| Background gradient (OG dark) | Slate 950 → 800 | `#0B1120 → #1E293B` |
| Glow accent | Blue 500 | `#3B82F6` (25% opacity) |
| Body text on dark | Slate 200 / 300 | `#E2E8F0` / `#CBD5E1` |
| Muted text on dark | Slate 400 | `#94A3B8` |

## Regeneration recipe

Requires `rsvg-convert` (`brew install librsvg`) and Python 3.

```bash
cd brand

# Mark — multiple sizes
for sz in 16 32 64 128 180 256 512 1024; do
  rsvg-convert -w $sz -h $sz source/mark.svg -o export/mark-$sz.png
done

# Wordmark
rsvg-convert -w 560 -h 128 source/wordmark.svg -o export/wordmark-560.png
rsvg-convert -w 280 -h 64  source/wordmark.svg -o export/wordmark-280.png

# OG image
rsvg-convert -w 1200 -h 630 source/og-image.svg -o export/og-image-1200x630.png

# favicon.ico (multi-size, PNG-encoded — Vista+ compatible)
python3 << 'EOF'
import struct
sizes = [16, 32, 64, 128, 256]
pngs = [(s, open(f"export/mark-{s}.png","rb").read()) for s in sizes]
out = struct.pack("<HHH", 0, 1, len(pngs))
hdr = 6 + 16*len(pngs)
off = hdr
for s, d in pngs:
    w = 0 if s >= 256 else s
    out += struct.pack("<BBBBHHII", w, w, 0, 0, 1, 32, len(d), off)
    off += len(d)
for _, d in pngs:
    out += d
open("export/favicon.ico","wb").write(out)
EOF

# Then drop into the public repo
cp export/favicon.ico               ../../routstack/web/default/public/
cp export/mark-180.png              ../../routstack/web/default/public/logo.png
cp export/og-image-1200x630.png     ../../routstack/web/default/public/og-image.png
```

## Future work

- Light-mode + dark-mode mark variants (currently mark stroke is `#0F172A` on
  light surfaces; on dark we override to `#E2E8F0` directly in OG/SVG)
- Animated SVG mark for product UI (subtle hover state)
- PWA manifest icons (192/512/maskable)
- Avatar/social profile crops
- Terminal favicon with full color (current is monochrome stroke only)
