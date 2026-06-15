# Minkowski Spacetime Diagram

An interactive Minkowski spacetime diagram in a single, self-contained `index.html`
— inline SVG + vanilla JavaScript, no frameworks and no build step.

It draws the "bare stage" of special relativity: the rest-frame axes, the light
cone, and a second observer's boosted frame whose axes scissor symmetrically
toward the light line as you change their velocity.

## Run it

Just open `index.html` in any modern browser — double-click the file, or drag it
onto a browser window. There's nothing to install or build.

## Controls

- **β (beta) slider** — the velocity of the second observer (S′), in units where
  `c = 1`, ranging from −0.9 to +0.9. Drag it and the blue `ct′` / `x′` axes tilt
  in real time.
- **Reset** — snaps β back to 0, where S′ coincides exactly with the rest frame S.
- **Readout** — shows the current β and the Lorentz factor γ = 1 / √(1 − β²).

## The math (units: c = 1)

- Horizontal axis = `x` (space); vertical axis = `ct` (time), increasing upward.
- Equal pixels-per-unit on both axes, so the light cone `ct = ±x` sits at exactly 45°.
- The boosted frame's axes in `(x, ct)` coordinates:
  - **ct′ axis** (the observer's worldline): the line `x = β·ct`, direction `(β, 1)`.
  - **x′ axis** (their line of simultaneity): the line `ct = β·x`, direction `(1, β)`.
- `(β, 1)` and `(1, β)` are mirror images of each other across the line `ct = x`,
  so the two S′ axes close symmetrically onto the light cone — the "scissor."

## Contributing

This is a single file, so hacking on it is easy:

1. Edit `index.html` directly.
2. Refresh the browser to see changes.

Ideas for next steps: a Play button that auto-sweeps β, plotting events and their
coordinates in both frames, light signals, or simultaneity/length-contraction
overlays.
