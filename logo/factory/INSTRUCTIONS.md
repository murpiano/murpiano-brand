## Шаг 1 — Логотип (`<name>-logo`)

Create an app icon for: **[DESCRIBE THE APP AND ITS CONCEPT]**

Design this as a **system tray / app store icon** — the same style as Chrome,
Figma, Telegram: works perfectly at both 512×512 and 16×16.

Structure that always works at tray size:
- **Colored background**: a circle or rounded square filled with the app's
  main color — this separates the icon from any taskbar color
- **White or light symbol on top**: the app concept, centered, simplified
  to its most recognizable silhouette
- **Symbol scale: the symbol must occupy ~90% of the icon size.** Its bounding
  box spans about 90% of the canvas width and height — the colored background
  is only a thin rim around it, not a wide frame. Scale the symbol up until
  it nearly touches the background edge; padding above ~5% per side is wrong.
  A small symbol floating in a large colored field is unreadable in the tray.
- Maximum 2–3 colors total. No more.
- Subtle gradients are fine if they add depth to the background,
  but the symbol itself must stay as a clean flat silhouette

The symbol (the white part) must work at small size:
- No thin lines or fine details inside the symbol
- If the symbol has interior cutouts or holes, make them large enough
  to stay visible at 32×32 px

Output: 1024×1024 px PNG, white background.

## Шаг 2 — Полный бренд-иконка (`<name>`)

I'm attaching two images:
1. The original brand logo (cat + piano)
2. The app logo (from Step 1)

Reproduce the brand logo **pixel-perfectly**: the cat silhouette, piano keys,
white background, and thick black rounded-rectangle border must remain absolutely
identical to the original.

The only change: replace the black circle at the tip of the cat's tail (upper-right area)
with the app logo from image 2. Rules:
- The circle's size and position must not change
- The app logo fills the circle exactly — same colors, same symbol, 1:1 match
- If the logo's background color is not black: blend it into the black tail
  with a smooth gradient where the circle meets the tail. The transition must
  look natural, as if the tail itself changes color toward its tip.
- The white symbol inside the circle stays exactly as in the logo

Output: 1024×1024 px PNG.
