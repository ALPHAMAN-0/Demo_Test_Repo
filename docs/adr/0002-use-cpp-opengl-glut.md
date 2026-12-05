# ADR-0002: Use C++ with OpenGL immediate mode and GLUT

**Date**: 2026-08-07
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-08-07 is the date of the earliest evidence (the "Created" line in `Background/README.md`).

## Context

The repo is a learning project about 2D game scenes. Both programs draw with direct OpenGL calls (`glBegin` and `glEnd`), open their window with GLUT, and animate with `glutTimerFunc`. The `Background/README.md` calls the code "a basic 2D rendering example" that runs on systems with OpenGL 2.0 or later. There is no package manifest, no third-party engine and no asset loader.

## Decision

We write both programs in C++ (`-std=c++11` in `Background/Makefile`), draw with legacy OpenGL immediate mode, and use GLUT for the window, input and timer.

## Alternatives Considered

### Alternative 1: Modern OpenGL with vertex buffers and shaders
- **Pros**: Current API. `Background/README.md` names it as the choice for production use.
- **Cons**: More setup code for a teaching example.
- **Why not**: Deferred for the learning purpose (inferred).

### Alternative 2: A game engine such as Unity or Godot
- **Pros**: Scene, input and asset tools included.
- **Cons**: Hides the drawing code that the project teaches.
- **Why not**: Not discussed in the repo (inferred).

## Consequences

### Positive
- Few dependencies: OpenGL and GLUT only.
- Every shape is drawn by visible code, so the drawing order is easy to follow.

### Negative
- Immediate mode is a legacy API. The README says it is not for production.
- OpenGL is deprecated on macOS, the main target platform. This is a general platform fact, not a statement in the repo.

### Risks
- The code may need changes to build on newer systems. The `Running version` player and scene include `GLUT/glut.h` on every non-Windows platform, so they build only where that header exists.
