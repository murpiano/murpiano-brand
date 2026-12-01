# Logo factory — instructions for AI image generation

## Reference images (look at these first)

| File | What it shows |
|------|---------------|
| `references/catFlip-logo.png` | **`<app>-logo.png` example** — white square, no border or circle, app symbol centered (here: outline A and F letters + blue exchange arrows) |
| `references/catFlip.png` | **`<app>.png` example** — full composition: cat + piano keys + thick rounded-rect border. Tail ball is black; inside it: white A/F letters + blue arrows |
| `murpiano-brand-original.png` | **Base template** — same composition with Ω in the tail ball instead of an app symbol |
| `archive/` | Earlier examples from other apps — for extra context, not canonical |

The catFlip pair is the canonical reference. When in doubt, match it.

---

## What you produce

For every new app, exactly **two PNG files** at 1024×1024:

| File | Description |
|------|-------------|
| `<app>-logo.png` | Standalone app icon — white background, the app symbol centered, may include color accent |
| `<app>.png` | Full composition — cat + piano + rounded-rect border, app symbol placed in the black tail ball |

---

## `<app>-logo.png` — standalone icon

**Visual spec** (from catFlip-logo.png):
- Background: white `#FFFFFF`, plain square — no border, no circle outline, no clipping mask
- App symbol is **composed within an imaginary circle** that fills most of the canvas — so it fits naturally inside the tail ball of `<app>.png` when placed there
- May use one accent color (catFlip uses blue `#2196F3` for arrows; letters are light-gray outline)
- Style: clean, minimal, vector-like. No text labels, no shadows, no gradients.
- Canvas: 1024×1024 px PNG

**Prompt for AI image generation:**

```
A minimal app icon on a plain white background, no border, no circle outline.
The symbol is designed with a circular composition in mind — all elements
fit within an imaginary circle centered on the canvas.
The symbol represents: [DESCRIBE THE APP SYMBOL HERE].
[DESCRIBE COLOR SCHEME: e.g. "Blue accent color for the main element, light gray for secondary shapes."]
Clean vector style, no text, no shadows, no gradients, no background texture.
1:1 square canvas, 1024x1024.
```

> Example for catFlip: "A↔F font conversion symbol: ghost-outline capital A (top-left) and ghost-outline capital F (bottom-right), with two curved blue arrows showing exchange between them."

---

## `<app>.png` — full composition

The cat silhouette, piano keys, and rounded-rect border are **never redesigned**.
Only the content of the black tail ball changes.

**Visual spec** (from catFlip.png):
- Background: white `#FFFFFF`
- Border: thick solid black rounded rectangle (~40px radius, ~24px stroke)
- Cat: solid black silhouette, sitting, facing left; tail curls up to the right
- Piano keys: visible at cat's base, black and white
- Tail ball: solid black circle (~160px diameter at 1024×1024 scale); sits at the tip of the curled tail, upper-right area
- Inside tail ball: app symbol in white + accent color (same as `<app>-logo.png`)

### Option A — inpainting (use when AI supports image+mask)

1. Upload `murpiano-brand-original.png` as the base image.
2. Mask only the tail ball area (the small black circle at the tail tip, upper-right).
3. Inpaint prompt:

```
Replace the Ω symbol inside the black circle on the cat's tail tip with:
[DESCRIBE THE APP SYMBOL — same as logo prompt above].
Keep the rest pixel-perfect: cat silhouette, piano keys, border, background.
Symbol in white[+ accent color if applicable]. Minimal, clean vector style.
```

4. If the cat or piano is distorted, tighten the mask and retry.

### Option B — manual composite (always reliable)

1. Open `murpiano-brand-original.png` in an image editor (Photoshop, Figma, GIMP, etc.).
2. Erase the Ω inside the tail ball.
3. Import the app symbol (from `<app>-logo.png` or draw it fresh) and place it inside the tail ball, scaled to fit (~160px).
4. Export as `<app>.png` at 1024×1024 px.

---

## Visual spec summary

| Property | `<app>-logo.png` | `<app>.png` |
|----------|-----------------|-------------|
| Background | White, no visible border | White |
| Outer shape | None — plain square, but symbol composed circularly | Rounded rectangle, thick black stroke |
| App symbol | Large, centered, full color | Small, inside black tail ball |
| Symbol colors | White + 1 accent color | White + same accent color |
| Canvas | 1024×1024 px | 1024×1024 px |
| File format | PNG | PNG |

---

## Checklist

- [ ] Look at `references/catFlip-logo.png` and `references/catFlip.png` before starting
- [ ] Confirm app symbol with the owner (what it represents, any color preference)
- [ ] Generate `<app>-logo.png` — white background, full-size symbol
- [ ] Generate `<app>.png` — full composition with symbol in tail ball
- [ ] Cat body and piano keys unchanged from original
- [ ] Both files: 1024×1024 px PNG, named after the project's short lowercase name

---

## Where the files go

Owner places both files in the project, then the agent integrates them (`repo-logo` skill in murpiano-dx):

```
logo/
  <app>.png
  <app>-logo.png
```
