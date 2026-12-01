# Logo factory — instructions for AI image generation

## What you have

| File | Role |
|------|------|
| `murpiano-brand-original.png` | Base template: black cat on piano keys, Ω in tail circle |
| `references/copycat_small.png` | App icon example — stack-of-documents symbol in tail circle |
| `references/nmea2ip.png` | App icon example — arrows/conversion symbol in tail circle |
| `references/murpiano-developer-experience.png` | App icon example — developer symbol in tail circle |

## What you will produce

For every new app, you need exactly **two PNG files** at 1024×1024:

| File | Description |
|------|-------------|
| `<app>-logo.png` | The tail circle only, transparent background |
| `<app>.png` | Full composition: cat + piano + rounded-rect border, app symbol in tail |

---

## Stage 1 — Design the tail circle symbol

The tail circle is a **solid black circle**, ~160px diameter relative to the full 1024×1024 canvas.
Inside it, the app symbol is centered and white (or white with one accent color).

### How to describe the symbol to the AI

Paste this into any AI image generator after replacing the bracketed part:

```
A single simple icon on a solid black circular background.
The icon is white, centered, minimal, vector-style.
The icon represents: [DESCRIBE THE APP SYMBOL HERE].
Square canvas, 1:1 ratio.
No text, no border, no shadow.
Style reference: app store icon, minimal, clean lines.
```

**Output:** save as `<app>-logo.png` with transparent or black background.
Crop tightly to the circle. 1024×1024 px.

---

## Stage 2 — Assemble the full app icon

The cat body and piano keys are **never redesigned**. Only the tail circle content changes.

### Option A — inpainting (recommended if AI supports it)

1. Upload `murpiano-brand-original.png` as the base.
2. Mask the tail circle area (the small black circle on the cat's tail tip, top-right area).
3. Inpaint with this prompt:

```
Replace the Ω symbol inside the black circle on the cat's tail tip with:
[DESCRIBE THE APP SYMBOL — same description as Stage 1].
Keep everything else pixel-perfect identical.
White symbol on black circle. Minimal, clean vector style. No text.
```

4. If the result distorts the cat or piano, undo and retry with a tighter mask.

### Option B — manual composite (always reliable)

1. Open `murpiano-brand-original.png` in any image editor (Photoshop, GIMP, Figma, etc.).
2. Import `<app>-logo.png` (from Stage 1).
3. Place it over the tail circle, scale to fit the existing black circle (~160px).
4. Flatten and export as `<app>.png` at 1024×1024 px.

---

## Visual spec reference

| Property | Value |
|----------|-------|
| Background | White `#FFFFFF` |
| Cat + piano | Black `#000000` |
| Outer border | Black rounded rectangle, ~40px radius, ~24px stroke |
| Tail circle | Black `#000000`, symbol in white `#FFFFFF` |
| Canvas size | 1024 × 1024 px |
| File format | PNG (lossless) |

---

## Checklist

- [ ] Confirm what symbol goes in the tail circle (ask the owner)
- [ ] Generate `<app>-logo.png` — tail circle only, 1024×1024
- [ ] Generate `<app>.png` — full composition, 1024×1024
- [ ] Cat body and piano keys unchanged from original
- [ ] No text in either file
- [ ] Both files named after the project's short lowercase name

---

## Where the files go

After generating, the owner places them in the project:

```
logo/
  <app>.png
  <app>-logo.png
```

Then the agent runs Stage 2 of the logo workflow (`repo-logo` skill in murpiano-dx)
to integrate them into the project's build, tray, and installer setup.
