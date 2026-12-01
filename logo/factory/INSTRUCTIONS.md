# Logo factory — instructions for AI image generation

## Purpose

Every murpiano app gets two logo files. This document explains what they are
and how to generate them. The visual content of each logo is **unique per app**
and comes from the owner — do not copy elements from the reference images.

---

## Two files per app

| File | Description |
|------|-------------|
| `<app>-logo.png` | App symbol only. White square, no border. Symbol composed to fit a circle. |
| `<app>.png` | Full brand icon: cat + piano + rounded-rect border. App symbol placed inside the black tail ball. |

---

## Reference images — format only, not content

Look at the files in `references/` to understand the **format**:

- `references/catFlip-logo.png` — shows what `<app>-logo.png` looks like: white background,
  symbol fills the frame, designed to sit inside a circle
- `references/catFlip.png` — shows what `<app>.png` looks like: cat silhouette + piano keys +
  thick rounded-rect border + black tail ball with the symbol inside

**The catFlip symbol (letters A, F, blue arrows) is specific to that app.**
Do not copy it. The symbol for a new app will be completely different.

---

## Step 0 — Ask the owner

Before generating anything, ask:

> What symbol or icon should represent this app in the tail circle?
> Describe it, or attach a sketch / reference image.

Only proceed once you have the answer. Do not invent a symbol.

---

## `<app>-logo.png` — the app symbol

**Spec:**
- 1024×1024 px PNG, white `#FFFFFF` background
- No border, no circle outline — plain white square
- Symbol fills most of the canvas and is **designed to fit inside a circle**:
  all elements stay within an imaginary circle centered on the canvas
- Color: use whatever fits the app — could be black-only, could have color accents,
  could be fully colored. There is no required color scheme.
- Style: clean, minimal, vector-like. No text that would be unreadable at small sizes,
  no shadows, no gradients unless the owner specifies.

**Prompt template for AI image generation:**

```
A minimal app icon on a plain white background. No border, no circle outline.
All elements fit within an imaginary circle centered on the canvas — circular composition.
The symbol represents: [OWNER'S DESCRIPTION OF THE APP SYMBOL].
[COLOR NOTE from owner, or "black and white only" if none given.]
Clean, minimal, vector style. 1:1 square canvas, 1024x1024 px.
No shadows, no gradients, no decorative backgrounds.
```

---

## `<app>.png` — full brand composition

The cat silhouette, piano keys, and rounded-rect border **never change**.
Only the content of the black tail ball is replaced.

**Spec:**
- 1024×1024 px PNG, white `#FFFFFF` background
- Thick black rounded rectangle border
- Black cat silhouette + piano keys (from `murpiano-brand-original.png`)
- Black tail ball (upper-right area, ~160px at 1024 scale); contains the app symbol in white
  (or white + accent color if the symbol uses color)

### Option A — inpainting

1. Upload `murpiano-brand-original.png` as the base.
2. Mask only the tail ball (the black circle at the tail tip, upper-right).
3. Inpaint:

```
Replace the Ω inside the black circle with: [OWNER'S SYMBOL DESCRIPTION].
Keep everything else unchanged: cat, piano, border, background.
Symbol in white[, with accent color if applicable]. Minimal, clean.
```

4. If the cat or piano is distorted, tighten the mask and retry.

### Option B — manual composite (reliable)

1. Open `murpiano-brand-original.png` in an image editor.
2. Erase the Ω from the tail ball.
3. Place the app symbol (from `<app>-logo.png` or drawn fresh) inside the tail ball.
4. Export as `<app>.png` at 1024×1024 px.

---

## Visual spec summary

| Property | `<app>-logo.png` | `<app>.png` |
|----------|-----------------|-------------|
| Background | White, no border | White |
| Outer shape | None — plain square, circular composition | Rounded rectangle, thick black stroke |
| App symbol | Large, fills canvas, any color | Small, inside black tail ball, white or white+color |
| Canvas | 1024×1024 px | 1024×1024 px |

---

## Checklist

- [ ] Ask the owner what symbol goes in the tail circle — do not guess
- [ ] Generate `<app>-logo.png` — white square, circular composition, owner's symbol
- [ ] Generate `<app>.png` — full composition with symbol in tail ball
- [ ] Cat body and piano keys unchanged from original
- [ ] Both files: 1024×1024 px PNG, lowercase project name

---

## Where the files go

Owner places both files in the project, then the agent integrates them (`repo-logo` skill in murpiano-dx):

```
logo/
  <app>.png
  <app>-logo.png
```
