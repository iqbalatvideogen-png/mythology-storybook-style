# Painting the world and building the cast

## World coordinates

The template uses one world of 2600 x 2400 units: horizon at y 1300, terrace at y 1500. Every layer, prop and character lives in these coordinates; the camera chooses a centre and a visible width. Portrait shots use narrower widths, so the world must extend high enough for the sky (y down to 0).

## Layer recipe

| Layer | Parallax | Base | Strokes | Notes |
| --- | --- | --- | --- | --- |
| Sky | 0.15 | 5-stop vertical gradient, sun glow | 12 bands x 160 horizontal strokes, alpha 0.12 | Sun disc after strokes |
| Far ridges | 0.40 | two sine ridges, violet and rose | 700 strokes per ridge, angle -0.15 | Lighter toward the sun |
| Hill + temple | 0.75 | olive hill polygon; temple boxes | 900 hill strokes, 260 vertical stone strokes | Columns: mid, shade strip, lit rim |
| Ground | 1.00 | warm gradient terrace | 1100 strokes, angle 0.05; paving joints | Contact shadows drawn per frame |
| Foreground | 1.20 | rocks, branches (optional) | dense, darker | Use for occlusion reveals |

Paint layers once at load (half resolution), so per-frame cost is only `drawImage`.

## Temple silhouettes

A Doric-style temple reads with: two-step stylobate, 6 columns (front), architrave band, triangular pediment with an inner shaded triangle. Keep it simple and consistent; do not mix architectural orders inside one building. If the story names a real site, check its actual form (number of columns, setting) before drawing.

## Character construction

- Head: ellipse 40 x 46 units (adult at about 330 units tall). Shade ellipse on the side away from the sun, then the lit face shape on top.
- Hair: one silhouette plus a bun or curls; an accent band (gold, ribbon, wreath).
- Body: garment polygon from shoulders to hem with quadratic sides; hem sway driven by `sin(t)` and by events (wind from the jar).
- Arms: two-bone IK (upper 70, forearm 65), round caps, compact ellipse hands. Back arm drawn before the body in the shade tone; front arm after.
- Expressions: brow offset (-1 worried to +1 raised), mouth shapes (flat, soft, smile, O), eye openness for blinks, pupil look offset.

## Effects

- Escaping troubles / spirits: tapered strokes along sinusoidal paths, drawn opaque in an effect layer, composited at 0.85-0.9 alpha; ember dots at the heads.
- Divine light: radial gradient additive glow plus a thin bright edge on the object; pulse 0.8-1.0 over 1.6 s.
- Transformations: crossfade between two complete drawn states over 0.6-1.0 s with a light bloom; never morph limbs.

## Pacing guide (60 s Short)

| Beat | Time | Shots |
| --- | --- | --- |
| World | 0-6 s | 1 wide |
| Desire/law | 6-15 s | 1-2 medium |
| Transgression | 15-24 s | 1 close + 1 medium |
| Consequence | 24-39 s | 2-3 mixed |
| Turn | 39-51 s | 2 close |
| Echo | 51-60 s | 1 wide, hold 2-3 s |
