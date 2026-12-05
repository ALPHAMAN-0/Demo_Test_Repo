# ADR-0005: Draw on a fixed virtual canvas with an orthographic projection

**Date**: 2026-08-07
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-08-07 is the date of the earliest evidence (the "Created" line in `Background/README.md`).

## Context

The window can be resized. The prototype authors its art in a 735 x 412 reference frame. In `Background/game.cpp`, helpers `IX`, `IY`, `IW` and `IH` convert that frame to a fixed 1200 x 700 canvas, and `display` sets `glOrtho(0, CANVAS_W, 0, CANVAS_H, -1, 1)`. The current scene uses `gluOrtho2D(0, 800, 0, 450)` in `init` and `reshape`. `Background/code.md` says resizing rescales the scene and does not change its composition.

## Decision

Each program draws in a fixed virtual coordinate space with an orthographic projection. The viewport maps that space to the window. Resizing changes the scale of the scene, not its layout.

## Alternatives Considered

### Alternative 1: Use window pixel coordinates
- **Pros**: One unit is one pixel.
- **Cons**: The layout changes when the window size changes.
- **Why not**: Not discussed in the repo. The fixed canvas keeps the layout stable (inferred).

### Alternative 2: Use the reference image pixels as the canvas
- **Pros**: No conversion step.
- **Cons**: Small canvas and no room for scale.
- **Why not**: Not discussed in the repo. The prototype uses a larger 1200 x 700 canvas for the same art (inferred).

## Consequences

### Positive
- The composition is the same at every window size.
- Frames can be compared with `--dump` in the prototype, because the layout does not depend on the window.

### Negative
- Non-square scaling makes circles look like ellipses. `Background/code.md` notes this for `blobI`.
- The current scene keeps an 800 x 450 projection while the viewport takes the window size, so a window with a different aspect ratio shows the scene stretched (inferred from the `reshape` code).

### Risks
- Any change to the canvas size changes every coordinate's meaning. Keep the art-space constants in one place.
