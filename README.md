![murpiano](logo/monochrome/murpiano-logo-monochrome.png)

# murpiano brand

The brand identity of murpiano — a personal brand for a developer who also
plays piano, used across social media and as the author name on shipped apps.

[Brand guide](BRAND.md) · [Logo files](logo/) · [Boot animation concept](animation/README.md)

## What you can do

This repository is the single source of truth for the murpiano identity:
who the brand is for, the logo hierarchy, and the rule for deriving a
per-app variant (swapping the object inside the cat's tail-tip circle)
without touching the cat or the piano keys. Read `BRAND.md` first, then pull
the relevant file from `logo/` when building or branding an app under this
name.

## How it works

### Logo hierarchy

`logo/monochrome/` is the base logo (cat, piano keys, wordmark, Ω in the
tail). `logo/icon-mark/` is its compressed form for small sizes (app icon,
favicon, tray icon). `logo/primary/` is a separate decorative variant, not
a source for per-app variants. See `BRAND.md` for the full rule set.

### Authorship signature

`logo/signature/` holds the ready-made "Authored by murpiano" signature —
a flattened PNG (`murpiano-signature.png`, `@2x`) and an HTML/CSS snippet
(`snippet.html`) — for the bottom of an app's settings screen.

### Boot animation

`animation/README.md` documents the agreed storyboard for the brand's
loading animation, built around the Ω (omega) combinator from lambda
calculus, which the tail-tip Ω mark is drawn from.

## Run locally

```bash
git clone https://github.com/murpiano/murpiano-brand.git
cd murpiano-brand
npm install
```

`npm install` only sets up Kysaro, the local commit-message linter; there is
no app to build or run here. Needs Node 22 or newer.

## Where things live

```text
logo/
├── monochrome/   base logo (source .psd + exported .png)
├── icon-mark/    compressed logo for small sizes
├── primary/      decorative color variant, not a variant source
├── signature/    "Authored by murpiano" asset for app settings
└── references/   already-shipped per-app logo variants
animation/        boot/loader animation storyboard
BRAND.md          brand description and usage rules
```

## Usage

Reference the files directly from an app's own repository or build pipeline;
this repo is the source of record, not an installable package.

```html
<!-- bottom of an app's settings screen -->
<img src="logo/icon-mark/murpiano-icon-mark.png" alt="murpiano" width="20" height="20" />
```

See `logo/signature/snippet.html` for the full "Authored by murpiano" markup.

## Rough edges

- The boot animation storyboard is approved but unbuilt: duration per beat,
  sound assets, and the funnel-deformation technique are still open (see
  `animation/README.md`).
- No automated check keeps per-app logo variants (`logo/references/`) in
  sync with the rules in `BRAND.md`; conformance is manual.

---

<sub>[Bogdan Trotsenko](https://github.com/murpiano) · [murpiano](https://github.com/murpiano) · [Telegram](https://t.me/murpiano) · [All rights reserved](LICENSE)</sub>
