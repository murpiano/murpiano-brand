# murpiano boot sequence

The murpiano brand's animated splash/loader. Used while sites and apps are
loading: it plays once and ends by forming the static logo
([`logo/icon-mark`](../logo/icon-mark)) and moving it to wherever the logo
normally lives in the UI (the favicon slot, the app icon, a header corner).

The idea: music and code collide literally on screen — the cat runs into
lambda calculus's infinite loop, the system hangs, and the logo is born out
of the failure.

## Storyboard (locked, v1)

1. **The keys sit idle.** The piano keyboard is at rest, nothing happening.
2. **The cat approaches** the keyboard.
3. **One questioning meow** — the cat looks at something new, unfamiliar
   (not fear, not a demand — specifically curiosity).
4. **The cat runs across the keys** left to right.
5. While the cat runs, a **terminal typing sound** plays (mechanical
   keyboard/teletype), **roughly** in sync with its steps on the keys
   (~20 characters, more than the cat could physically trigger during the
   run — there is no full 1:1 correspondence, and none is needed).
6. At the same time, **above the keyboard and the running cat**, the symbols
   `(λx. x x)(λx. x x)` appear — each character "types" as the matching key
   is struck: it fades in from 0 opacity to full color, and the expression's
   string assembles in full as the cat moves.
7. **The last key → the last character, `)`.** The moment the expression
   completes, self-application happens — the infinite loop. A **system
   beep** sounds (an error).
8. **The cat jumps off** the last key — not a reaction to the glitch, but the
   natural continuation of its left-to-right run: the keys ran out, and it
   would have kept running if not for the loop.
9. Because of the loop, **a vortex is born at the center of the keyboard**.
10. The vortex **pulls everything inward**: the keys, the code above, the
    cat — all of it **deforms as it gets pulled in** (a classic vortex
    distortion, not an instant disappearance).
11. Once everything has been pulled in and vanished at the center, the vortex
    **does not reverse its spin direction** — it keeps turning the same
    way, and it is from that same rotation that **the final, finished logo**
    (icon-mark) **emerges** — the rotation is not reversed; the process
    itself reverses (sucking in → giving out), not the rotation axis.
12. As soon as the logo is fully formed, **the vortex dissolves**.
13. **The logo travels** to its final place in the UI (the favicon zone, the
    app icon, a header corner) and settles there.

## Why it's built this way

- `(λx. x x)(λx. x x)` is the classic Omega combinator: the one lambda
  calculus expression that reproduces itself infinitely under reduction.
  It is not arbitrary "code for show" — it is the actual cause of the loop
  and the beep, grounded in the story.
- The `Ω` symbol, already used in the tail of the icon-mark/primary logo, is
  a direct consequence of this scene: the error collapses into the very
  symbol that then lives on in the static logo.
- The cat is not mere decoration — its reactions (curiosity → running →
  startled by the glitch) carry the clip's entire emotional rhythm.

## Open technical questions (for the prototyping/implementation stage)

- Timing per beat: the whole clip should land around ~1-3 sec (per earlier
  discussion); needs to be broken down across each of the 13 steps and
  checked for annoyance on repeated loads.
- Sound: the system beep and the typing sound can be synthesized/stock; the
  meow and the cat's hiss/startle reaction need a real sound asset (not
  synthesized) — either a recording or licensed SFX.
- Implementation medium: easy on web (Lottie/CSS/SVG/WebGL); native apps
  have their own OS-level splash screen and cannot host a custom animation
  there — there it would be "an animation right after launch" rather than
  part of the actual loading. Needs a decision on whether it runs the same
  way everywhere or differently for web vs. native.
- Vortex deformation: technically either an SVG filter (turbulence/
  displacement map) or a WebGL shader; not convincingly achievable in plain
  CSS.

## Status

The storyboard is approved by the brand's author. Next step: a rough
prototype (timing/vortex/deformation) before writing the final
implementation plan.
