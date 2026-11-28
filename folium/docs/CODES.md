# CODES.md

## Aim (client of one)
For a stranger who opens the link expecting a list of projects,
the work is handed over to be handled rather than described.
It should feel like finding a drawer nobody mentioned.
I will know because three first-time visitors, given no instructions,
each open a second object within a minute.

## Spec
- Inputs: a visitor's hands (touch, pointer, keyboard). Nothing else.
- Outputs: a cabinet of objects, each a playable instrument (it makes a drawing, a sound or a motion), plus one plain
  path (About / Source / Case study) always one click away.
- Non-goals: accounts, backend, leaderboards, ads, analytics,
  tutorials, modals.
- Failure behavior: every object loads, or fails with a sentence a
  stranger could act on. Reduced-motion users get every discovery as
  a static state.
- Evals: 20 parameter sets with expected properties: same
                  link gives the same result; closed curve when
                  frequency ratios are rational; amplitude decays
                  monotonically. Three-person first-visit test at M2.

## Codes
- Voice: museum caption. Short, factual, one odd detail. Never explains
  the joke. No exclamation marks.
- Material: objects, not cards. Each has an honest mechanism (a tray
  slides, a lid lifts). One imagined light. No glass blur, no glow.
- Proportion and density: wide quiet field, small objects, one lit at
  a time. 8-unit base. Emptiness is a material.
- Tempo and motion: 150-300 ms, ease-out. Nothing moves unless the
  visitor caused it. Motion shows the mechanism.
- Color: decided last, at M2. Tinted neutral ramp, one accent that marks
  only what responds to touch, body text at 4.5:1 or better.
- Structure: every object implements one interface (open, play, close),
  so a new drawer costs days, not a rewrite. Tokens defined once,
  exported to Dart and CSS.

## Never
- Gating the plain path behind a puzzle
- Purple-to-blue gradients, emoji bullets, three-column heroes,
  "elevate", "seamless"
- Streaks, nags, confetti, autoplay sound, fake loading theatre
- Cultural motifs as decoration
- Wonder that depends on motion alone

## References (all outside software)
- Hakone secret boxes (himitsu-bako): take moves discovered by touch,
  tolerances that give nothing until the right move, a physical reward.
  Not the marquetry patterns or any "zen" styling.
- Joseph Cornell's boxes: take a whole world in a few inches, chosen
  objects with silence around them, wonder from juxtaposition rather
  than quantity. Not the vintage-ephemera look.
- Bruno Munari, Libri illeggibili: take a familiar form rebuilt so it
  must be explored by hand. That is the twist on the medium, with the
  medium's honesty intact. Not his shapes or palette.
- Italo Calvino, Invisible Cities: take each object as a small invented
  place, short, with the order as the composition. Not the prose voice.
- Alexander Calder, Cirque Calder: take humour in the mechanism, visible
  joins, motion the visitor causes. Not the primary-color mobile look.
- Victorian harmonograph and the pinned-cylinder
                  music box: take a machine whose result is made by
                  the visitor and whose workings are visible.
                  Not the brass-and-mahogany costume.

## The hidden delight
Every instrument ends in a "keep": a link
                  that carries what you made. No server. Named here so
                  no cutting pass deletes it. The "Yours" drawer is
                  gone; this is the same delight with one less object.

## Decisions
- 2026-11-29: cabinet you operate, chosen over a case-study-first site
  and over one big puzzle-box that gates everything. Criteria: wonder,
  usability in the first minute, cost per new release.
2026-11-29: instruments chosen over puzzles and
                  dioramas. Lost: puzzles (the median), dioramas
                  (asset cost).

## Lessons
-