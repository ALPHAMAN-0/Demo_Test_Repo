---
status: accepted
date: 2026-08-07
decision-makers: project maintainers
---

# Use C++ with OpenGL immediate mode and GLUT

## Context and Problem Statement

The repo is a learning project about 2D game scenes. Both programs draw with direct OpenGL
calls (`glBegin` and `glEnd`), open their window with GLUT and animate with `glutTimerFunc`.
The `Background/README.md` calls the code "a basic 2D rendering example" that runs on systems
with OpenGL 2.0 or later. Which language, graphics API and windowing library should the
programs use?

## Decision Drivers

* Small code base that a learner can read end to end (inferred)
* Few dependencies: the repo has no package manifest and no third-party engine
* Runs on macOS first, and on Linux and Windows (MSYS2)

## Considered Options

* C++ with legacy OpenGL immediate mode and GLUT
* Modern OpenGL with vertex buffers and shaders
* A game engine such as Unity or Godot

## Decision Outcome

Chosen option: "C++ with legacy OpenGL immediate mode and GLUT", because it needs only OpenGL
and GLUT, and every shape is drawn by visible code.

### Consequences

* Good, because there are few dependencies: OpenGL and GLUT only.
* Good, because every shape is drawn by visible code, so the drawing order is easy to follow.
* Bad, because immediate mode is a legacy API. The README says it is not for production.
* Bad, because OpenGL is deprecated on macOS, the main target platform. This is a general
  platform fact, not a statement in the repo.
* Bad, because the desert scene includes `GLUT/glut.h` on every non-Windows platform, so it
  builds only where that header exists.

### Confirmation

`Background/Makefile` sets `-std=c++11` and links GLUT and OpenGL. The `glBegin` and `glEnd`
calls are in `Background/game.cpp` and `Running version/desert_scene.cpp`. The repo has no
package manifest, so no third-party library is added by accident. A change to a different
graphics API needs a new ADR.

## Pros and Cons of the Options

### Modern OpenGL with vertex buffers and shaders

* Good, because it is the current API, and `Background/README.md` names it for production use.
* Bad, because it needs more setup code for a teaching example.
* Neutral, because the choice was deferred for the learning purpose (inferred).

### A game engine such as Unity or Godot

* Good, because scene, input and asset tools are included.
* Bad, because it hides the drawing code that the project teaches.
* Neutral, because the repo does not discuss it (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Background/game.cpp`, `Background/Makefile`, `Background/README.md`,
`Running version/desert_scene.cpp`. The date is the first commit that added `Background/` on
2026-08-07 (`git log --diff-filter=A -- Background/game.cpp`). The original reasoning was not
recorded; points marked (inferred) are reconstructed.
