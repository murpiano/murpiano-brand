# Authorship signature variants

Two ready-made implementations of the "Authored by murpiano" badge.
Both share the same HTML structure, palette, and CSS rules.

## Variants

### Dynamic (default)

**`snippet.html`** — full interactive experience.

On hover, the cat wakes up: its face turns forward, eyes open and follow the
cursor, the paw reaches out and rests on the name, and the name tilts slightly
under the weight. If the cursor moves into the paw's reach zone, the cat swats
at it twice per second. A soft golden glow breathes around the badge while
hovered. All motion respects `prefers-reduced-motion`. Requires a small inline
`<script>` block (vanilla JS, no dependencies).

**This is the default to offer when adding the signature to a project.**
It has been in production since copycat; the interaction logic is also available
as a TypeScript module for React projects (see below).

### Static

**`snippet-static.html`** — CSS-only fallback.

The badge lifts 2 px on hover (CSS transition). The cat stays in its idle
silhouette frame. No JS required. Use when:
- the target environment doesn't support or allow inline scripts, or
- the host page already has strict CSP rules that would block the script, or
- the project owner explicitly prefers no JS.

## React integration (dynamic)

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

Paste the full `snippet.html` contents into the page. The script initialises
all `.mp-signature` elements on the page automatically — no extra call needed.

## Palette (fixed, never themed)

| Token | Value |
|---|---|
| Plaque background | `#eae7df` |
| Text / border | `#272925` |
| Cat silhouette, piano bed | `#000` |
| Piano keys, idle eye, Ω | `#fff` |
| Glow (JS-driven) | `rgba(216,178,92,.5)` |
| Hunt eyes | `#ff6257` |
