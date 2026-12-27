# Authorship signature variants

Four ready-made implementations of the "Authored by murpiano" badge.
They share the same content and fixed palette; copy the complete chosen snippet.

## Variants

### Dynamic – pointer (default)

**`snippet.html`** — full interactive experience for desktop/pointer devices.

On hover, the cat wakes up: its face turns forward, eyes open and follow the
cursor, the paw rises smoothly onto the name over 800 ms, and the name tilts
slightly under the weight. If the cursor moves into the paw's reach zone,
the cat swats at it twice per second. A soft golden glow breathes inside the badge while
hovered.

On an ordinary click, a white hand cursor marker (20 × 25 CSS px) stays at
the click point while the real cursor is hidden. The cat releases the name,
which springs back with a small residual wobble. If the point is within
reach, the cat strikes it three times; otherwise, its eyes track that point
without paw strikes. With each beat, the red eyes grow and retain their new
size. The final pose holds for one second, then the current page navigates
to the GitHub profile (about 2.3 seconds after the click).

Enter or Space starts the reaction without a cursor marker. Modified clicks
keep the browser's normal link behavior. With `prefers-reduced-motion`,
ordinary clicks follow the link immediately without the animation. Requires
a small inline `<script>` block (vanilla JS, no dependencies).

**This is the default to offer when adding the signature to a project.**
It has been in production since copycat; the interaction logic is also available
as a TypeScript module for React projects (see below).

### Dynamic — touch

**`snippet-touch.html`** — scroll- and tap-driven variant for mobile/tablet
where there is no cursor.

When the badge becomes fully visible in the viewport, the cat waits one
second and then wakes on its own: eyes open (golden glow breathes on eyes
and badge perimeter), the paw rises smoothly onto the name over 800 ms, and
the name tilts. Scrolling the badge out and back in replays the full sequence (with
the same 1 s delay). On tap, the cat swats three times at a
fixed point above the end of the name; eyes grow progressively larger and stay
enlarged with each swat; badge glow jumps to maximum during the swats; then
the GitHub link opens (~2 s after tap). All motion respects
`prefers-reduced-motion`. Requires a small inline `<script>` block.

Use when targeting a touch-only surface (mobile settings screen, tablet app)
where hover events are not available.

### Static

**`snippet-static.html`** — CSS-only fallback.

The badge lifts 2 px on hover (CSS transition). The cat stays in its idle
silhouette frame. No JS required. Use when:
- the target environment doesn't support or allow inline scripts, or
- the host page already has strict CSP rules that would block the script, or
- the project owner explicitly prefers no JS.

### Autonomous loop

**`snippet-loop.html`** — a self-contained HTML/CSS/SVG/JS recreation of the
animated GIF at the end of the repository README. It loads no GIF or raster
frames. Once fully visible, the badge stays static for one second. The cat
then turns forward, gradually lights its eyes, and smoothly raises its paw
from the tucked pose onto the name. After that, the name tips while the eyes
and the plaque's inner edge glow in a seamless 4.4-second loop.
The plaque is 600 × 125 px at full width and scales down with its container.
Click or tap triggers three paw swats with progressively larger red eyes,
then opens the GitHub link after about 2 seconds, as in the Touch variant.
With keyboard focus, Enter activates the link and Space pauses or resumes
the loop; `prefers-reduced-motion` shows a still badge and opens the link
immediately.

## React integration (dynamic)

Before using this adapter, compare it with the current `snippet.html` script.
The module is maintained separately; verify that it includes the click marker,
near/far reactions, progressive eye sizes, and delayed navigation described
above. Copying an older module does not provide those behaviors automatically.

Copy the TypeScript behaviour module from `copycat`:

```
src/renderer/components/murpianoSignature.ts
```

It exports `attachMurpianoSignature(anchorEl)` which returns a cleanup
function; call it inside a `useEffect`:

```tsx
import { useEffect, useRef } from 'react';
import { attachMurpianoSignature } from './murpianoSignature';

function MurpianoSignature() {
  const ref = useRef<HTMLAnchorElement>(null);
  useEffect(() => {
    if (ref.current) return attachMurpianoSignature(ref.current);
  }, []);
  // paste the <span class="mp-signature-zone"><a ...> ... </a></span>
  // markup here, with ref on the <a>
}
```

The HTML markup and CSS come from `snippet.html`; drop the `<script>` block
since the TS module replaces it.

## Vanilla HTML integration (dynamic)

Paste one full dynamic snippet (`snippet.html`, `snippet-touch.html`, or
`snippet-loop.html`) into the page. Its script initialises the badge
automatically.

## Palette (fixed, never themed)

| Token | Value |
|---|---|
| Plaque background | `#eae7df` |
| Text / border | `#272925` |
| Cat silhouette, piano bed | `#000` |
| Piano keys, idle eye, Ω | `#fff` |
| Glow (JS-driven) | `rgba(216,178,92,.5)` |
| Hunt eyes | `#ff6257` |
