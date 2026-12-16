<!-- AGENT: if your task is to add murpiano authorship or branding to a
     project, stop reading this README and read BRAND.md instead — it
     specifies which logo variant applies to which case and how the
     integration works. -->

![Primary logo](logo/primary/murpiano-logo-primary.png)

# murpiano brand

The brand identity of murpiano — a personal brand for a developer who also
plays piano, used across social media and as the author name on shipped apps.

[![License: All rights reserved](https://img.shields.io/badge/license-All%20rights%20reserved-informational)](LICENSE)

[About](#about) · [Rough edges](#rough-edges)

## About

This repository is the single source of truth for the murpiano identity: the
logo hierarchy, the rule for deriving a per-app variant (swapping the object
inside the cat's tail-tip circle) without touching the cat or the piano keys,
and the "Authored by murpiano" signature used at the bottom of app settings
screens. Full rules: [BRAND.md](BRAND.md). The animated boot/loader storyboard
lives in [animation/README.md](animation/README.md).

<table width="100%">
<tr>
<td align="center" width="33%">
<img src="logo/primary/murpiano-logo-primary.png" width="100%" alt="Primary logo"><br>
<sub>Primary</sub>
</td>
<td align="center" width="33%">
<img src="logo/monochrome/murpiano-logo-monochrome.png" width="100%" alt="Monochrome logo"><br>
<sub>Monochrome</sub>
</td>
<td align="center" width="33%">
<img src="logo/icon-mark/murpiano-icon-mark.png" width="100%" alt="Icon mark"><br>
<sub>Icon mark</sub>
</td>
</tr>
</table>

## Authorship signature

Four variants of the "Authored by murpiano" badge — pick the one that fits the
target surface. Integration details: [logo/signature/README.md](logo/signature/README.md).

<table width="100%">
<tr>
<th align="center" width="360">Static<br><sub>CSS only · no JS required</sub></th>
<th align="center" width="360">Loop<br><sub>Autonomous · matches the GIF</sub></th>
</tr>
<tr>
<td align="center" width="360">
<img src="logo/signature/preview-static-parity.png" alt="Static badge" width="190"><br>
<sub><a href="logo/signature/snippet-static.html"><code>snippet-static.html</code></a></sub>
</td>
<td align="center" width="360">
<img src="logo/signature/preview-loop-entrance.gif" alt="Loop badge — pauses, raises its paw smoothly, then animates" width="190"><br>
<sub><a href="logo/signature/snippet-loop.html"><code>snippet-loop.html</code></a></sub>
</td>
</tr>
<tr>
<th align="center" width="360">Touch<br><sub>Scroll-triggered · tap to open</sub></th>
<th align="center" width="360">Desktop<br><sub>Hover &amp; cursor-tracking</sub></th>
</tr>
<tr>
<td align="center" width="360">
<img src="logo/signature/preview-touch-parity.gif" alt="Touch badge — wakes on scroll, raises its paw smoothly, swats on tap" width="190"><br>
<sub><a href="logo/signature/snippet-touch.html"><code>snippet-touch.html</code></a></sub>
</td>
<td align="center" width="360">
<img src="logo/signature/preview-desktop-parity.gif" alt="Desktop badge — hover to wake, smooth paw lift, cursor tracked" width="190"><br>
<sub><a href="logo/signature/snippet.html"><code>snippet.html</code></a></sub>
</td>
</tr>
</table>

## Rough edges

- The boot animation storyboard is approved but unbuilt: duration per beat,
  sound assets, and the funnel-deformation technique are still open.
- No automated check keeps per-app logo variants (`logo/references/`) in
  sync with the rules in `BRAND.md`; conformance is manual.

---

<a href="https://github.com/murpiano"><img src="logo/signature/murpiano-signature.gif" alt="Authored by murpiano" height="75"></a>
