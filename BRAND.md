# murpiano

Personal brand description. Read by agents as default context when working
in this repository, and in any project where the author publishes under the
name murpiano.

## 1. Who I am and what murpiano is

murpiano is the personal brand of a developer who also plays piano. The
handle is used consistently across every point of presence: social media,
authorship of apps and open-source projects, and the signature embedded in
products. The name is a fusion of "мур" (a cat's purr) and "piano".

## 2. Why the brand exists

So the context does not need re-explaining in every project and to every
agent: who the author is, what their identity looks like, and which logo to
use in which situation. This repository is the single source of truth for
murpiano's visual identity across every other project by the author.

## 3. Visual identity

### Mascot

A black cat, sitting, in profile. The cat's body merges into piano keys — a
signature element that directly links music and the brand. The tail curls
into a thick, round tip — this is a **slot**: in the base version of the
brand it holds the `Ω` (omega) symbol; in per-app logo variants, a different
object/icon characteristic of that app is placed in the same spot (example: a
stack of documents for the clipboard app copycat). The cat and the keys
themselves are the brand's unchanging "root", never redesigned between apps;
only the content of the circle on the tail changes.

`Ω` in the base version is the symbol of infinite self-reproduction (the
omega combinator of lambda calculus, `(λx.xx)(λx.xx)`, which reproduces
itself under reduction). It is not decorative: it is narratively grounded in
the brand's boot animation (see `animation/README.md`).

### Logo hierarchy

1. **monochrome** (`logo/monochrome/`) — the brand's primary logo. Pure
   black and white (not a cream background), cat + keys + the `murpiano`
   wordmark + the tagline `music & code`, Ω in the tail. All further
   variation is derived from it.
2. **icon-mark** (`logo/icon-mark/`) — a compressed form of monochrome for
   small sizes: app icon, favicon, tray icon. Cat + keys + Ω, no text. Not a
   separate logo, but the natural simplification of the primary mark at
   reduced detail.
3. **primary** (`logo/primary/`) — a separate decorative variant (gold
   outline on a transparent background). Not a basis for per-app variation.
   Used on its own for showcases, merchandise, and presentations where a
   color style fits.

### The "tail-slot" principle

For each specific app/project, an icon-mark variant is made where the cat,
the keys, and the round tail-tip shape stay unchanged, while the object
placed inside the circle conveys the essence of that app. This achieves
recognizability (the same cat silhouette with its characteristic round tail
everywhere) and each product's individuality at the same time.

Examples of already-existing variations (`logo/references/`):
- `murpiano-developer-experience.png` — the logo for murpiano-dx (the
  framework for running agents in the author's projects).
- `copycat/` — the logo for the clipboard app copycat; a stack of documents
  sits in the tail.

## 4. Usage rules

- Do not change the shape or proportions of the round tail tip — it is the
  anchor, recognizable element and must stay identical in silhouette across
  every variation.
- Do not recolor primary (the gold variant) into other colors, and do not
  use it as a basis for new apps — it is a separate decorative variant, not
  a source of variation.
- A new app's logo = monochrome/icon-mark with the tail content replaced.
  The cat and the keys are never redesigned.
- The base version (with Ω) is used wherever the logo represents the
  murpiano brand as a whole rather than a specific app (this repository,
  general social media, the author's profile).

## 5. Authorship signature

In every app, in the settings screen area:

```
Authored by murpiano [icon]
```

- **Look and content are fixed — this is a brand rule.** Text + icon form
  one inseparable element (treat it as a single component): they cannot be
  split across different places in the interface, the icon cannot be
  removed separately from the text, and the text cannot be changed. The
  whole line is a clickable link to `https://github.com/murpiano`. The
  icon is `logo/icon-mark/murpiano-icon-mark.png`, unmodified. The text is
  never translated or changed from app to app.
- **The palette is fixed — the same everywhere, not themeable.** The
  plaque background is `#eae7df`, the text is `#272925`, the cat
  silhouette and the piano bed are pure black (`#000`), and the piano keys
  and the idle-frame eye and Ω are pure white (`#fff`). Every embedding of
  the signature looks identical regardless of the host app's own theme.
- **On-screen placement is not fixed, decided separately per app** based on
  that app's settings-screen layout (can be a standalone line at the bottom,
  to the left of the close button, in a corner — anything, as long as the
  element itself stays intact and clickable).
- Four ready-made HTML variants (choose by surface and motion):
  - `logo/signature/snippet-static.html` — **static** (CSS only). The badge
    lifts 2 px on hover; the cat stays in its idle frame. Use when inline
    scripts are unavailable or the owner prefers no animation.
  - `logo/signature/snippet-loop.html` — **autonomous GIF-style loop**.
    Self-contained HTML/CSS/SVG/JS; recreates the 4.4-second signature GIF
    without loading a GIF or raster frames. After a one-second static pause
    on becoming fully visible, the cat wakes, raises its paw smoothly onto
    the name, and gradually lights its eyes. The inner edge, eyes, name, and
    paw then animate continuously. Click or tap adds three paw swats and
    three progressive eye enlargements before opening the link. Honors
    `prefers-reduced-motion`.
  - `logo/signature/snippet-touch.html` — **dynamic, touch**. For
    mobile/tablet surfaces with no cursor. The cat wakes when the badge
    scrolls fully into view and raises its paw smoothly onto the name;
    on tap the cat swats three times with
    progressive eye growth and an inner badge glow, then the link opens
    (~2 s). Requires a small inline `<script>` block.
  - `logo/signature/snippet.html` — **dynamic, pointer** (default for pointer
    devices). On hover the cat wakes, eyes follow the cursor, the paw rises
    smoothly onto the name, then swats at the cursor when it moves within
    reach. The golden glow breathes inside the badge. On an ordinary click,
    a white hand cursor marker stays at the click point and the name springs
    back with residual wobble. The cat strikes reachable points three times;
    for distant points, only its eyes track the point. Red eyes grow with
    each of the three beats and retain their size. The final pose holds for
    one second before same-page navigation to the GitHub profile (about
    2.3 seconds after clicking). Keyboard activation has no cursor marker;
    modified clicks preserve normal browser behavior. Reduced motion skips
    the reaction and follows the link immediately.
    Requires a small inline `<script>` block.
- `logo/signature/murpiano-signature.png` (and `@2x` for retina) is a flattened
  raster fallback when HTML is unavailable. The GIF at the end of the README
  is an animation reference, not the Loop snippet.
- See `logo/signature/README.md` for integration details. The extracted React
  TypeScript module implements the Desktop variant only.

## 6. Repository structure

- `logo/primary/` — the color decorative logo.
- `logo/monochrome/` — the primary black-and-white logo (source of
  variation).
- `logo/icon-mark/` — the compressed form for small sizes.
- `logo/references/` — examples of already-shipped logo variations for
  specific apps (kept as reference for future variations, not part of the
  brand guide itself).
- `logo/signature/` — the ready-made authorship signature (raster + HTML/CSS)
  for inserting into app settings.
- `animation/` — the storyboard for the brand's animated boot/loader.
