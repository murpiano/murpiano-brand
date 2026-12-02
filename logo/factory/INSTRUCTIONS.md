# Как использовать

Это двухшаговый процесс. Сначала создаётся логотип, потом он вставляется в бренд.

---

## Шаг 1 — Логотип (`<name>-logo`)

Отправь в AI-чат только этот блок. Без оригинала.

---

Create an app icon for: **[DESCRIBE THE APP AND ITS CONCEPT]**

Requirements:
- Square canvas, 1024×1024 px, white background
- Design one bold, recognizable symbol that represents the app
- The symbol must be composed to fit inside a circle — all elements within
  an imaginary circular boundary, centered, with padding from the edges
- Use solid filled shapes only. **No lines, no strokes, no details inside
  the white area** — imagine pouring paint into the shape. If any line
  appears inside the main element, it is too detailed.
- Must be instantly readable at 16–32 px (system tray size): one main shape,
  no fine details, high contrast
- Any colors allowed

Output: 1024×1024 px PNG, white background, no border.

---

## Шаг 2 — Полный бренд-иконка (`<name>`)

Когда логотип готов — отправь в AI-чат этот блок.
Прикрепи два файла: `murpiano-brand-original.png` и логотип из шага 1.

---

I'm attaching two images:
1. The original brand logo (cat + piano)
2. A symbol to place into the cat's tail circle

Reproduce the brand logo **pixel-perfectly**: the cat silhouette, piano keys,
white background, and thick black rounded-rectangle border must remain absolutely
identical to the original.

The only change: inside the black circle at the tip of the cat's tail (upper-right area),
remove the Ω symbol and place the attached symbol image inside it.
- The black circle's size, position, and shape must not change
- Scale the symbol to fit within the circle's boundaries
- Keep the black background of the circle

Output: 1024×1024 px PNG.
