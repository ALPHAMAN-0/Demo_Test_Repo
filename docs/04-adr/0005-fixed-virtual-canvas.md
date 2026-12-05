---
status: accepted
date: 2026-08-07
decision-makers: project maintainers
---

# Draw on a fixed virtual canvas with an orthographic projection

## Context and Problem Statement

The window can be resized. The prototype authors its art in a 735 x 412 reference frame. A
resize must not move or reshape the scene. How should the drawing space relate to the window?

## Decision Drivers

* The composition must stay the same at every window size
* Frames must be comparable between runs (`--dump` output)

## Considered Options

* A fixed virtual coordinate space with an orthographic projection (chosen)
* Window pixel coordinates
* The reference image pixels as the canvas

## Decision Outcome

Chosen option: "A fixed virtual coordinate space with an orthographic projection", because the
viewport maps that space to the window, so resizing changes the scale of the scene and not its
layout.

### Consequences

* Good, because the composition is the same at every window size.
* Good, because frames can be compared with `--dump` in the prototype, because the layout does
  not depend on the window.
* Bad, because non-square scaling makes circles look like ellipses. `Background/code.md` notes
  this for `blobI`.
* Bad, because the desert scene keeps an 800 x 450 projection while the viewport takes the window
  size, so a window with a different aspect ratio shows the scene stretched (inferred from the
  `reshape` code).

### Confirmation

In `Background/game.cpp`, the helpers `IX`, `IY`, `IW` and `IH` convert art space to the fixed
1200 x 700 canvas, and `display` calls `glOrtho(0, CANVAS_W, 0, CANVAS_H, -1, 1)`. In
`Running version/desert_scene.cpp`, `init` and `reshape` call `gluOrtho2D(0, 800, 0, 450)`. Any
change to the canvas size changes every coordinate's meaning, so it needs a new ADR.

## Pros and Cons of the Options

### Window pixel coordinates

* Good, because one unit is one pixel.
* Bad, because the layout changes when the window size changes.
* Neutral, because the repo does not discuss it. The fixed canvas keeps the layout stable (inferred).

### The reference image pixels as the canvas

* Good, because there is no conversion step.
* Bad, because the canvas is small and there is no room for scale.
* Neutral, because the repo does not discuss it. The prototype uses a larger 1200 x 700 canvas
  for the same art (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Background/game.cpp`, `Background/code.md`, `Running version/desert_scene.cpp`. The date is the
first commit that added `Background/game.cpp`, 2026-08-07. The original reasoning was not
recorded; points marked (inferred) are reconstructed.
