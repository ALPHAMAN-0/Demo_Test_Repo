# ADR-0003: Keep the two implementations in separate folders

**Date**: 2026-08-07
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-08-07 is the date of the earliest evidence (the "Created" line in `Background/README.md`).

## Context

The repo holds two programs. `Background/` is an earlier single-file prototype (`Background/game.cpp`). `Running version/` is the current scene with a player module (`Running version/desert_scene.cpp`, `Running version/player.cpp`, `Running version/player.h`). Neither folder includes code from the other. The root `ARCHITECTURE.md` records that no shared build configuration exists. Each folder has its own README.

## Decision

We keep each implementation in its own top-level folder. Each folder is self-contained, with its own README and its own build instructions. We do not share a library between them.

## Alternatives Considered

### Alternative 1: One program with a shared module
- **Pros**: Drawing helpers such as `drawRect` and `drawEllipse` exist once.
- **Cons**: Needs a shared build and a clear owner for the shared code.
- **Why not**: Not discussed in the repo. The two versions have different scene code (inferred).

### Alternative 2: Delete the prototype
- **Pros**: Less code to maintain.
- **Cons**: Loses the reference scene that `Background/code.md` documents.
- **Why not**: Not stated in the repo. The prototype appears to be kept on purpose (inferred).

### Alternative 3: Use git branches for the two versions
- **Pros**: No duplicate files on the default branch.
- **Cons**: Both versions are not visible in one checkout.
- **Why not**: Not discussed in the repo (inferred).

## Consequences

### Positive
- Each folder builds and runs without the other.
- Learners can compare the prototype with the current version side by side.

### Negative
- Helpers are duplicated. For example, `drawRect` appears in `Running version/desert_scene.cpp` and `Running version/player.cpp`, and `Background/game.cpp` has its own primitives.

### Risks
- A fix made in one folder can be missed in the other.
