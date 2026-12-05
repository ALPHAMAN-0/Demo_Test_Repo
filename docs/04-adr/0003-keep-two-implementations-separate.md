---
status: accepted
date: 2026-08-18
decision-makers: project maintainers
---

# Keep the two implementations in separate folders

## Context and Problem Statement

The repo holds two programs. `Background/` is an earlier single-file prototype
(`Background/game.cpp`). `Running version/` is the current desert scene, with a player module
(`Running version/desert_scene.cpp`, `Running version/player.cpp`, `Running version/player.h`).
Neither folder includes code from the other. Should the two programs share one folder, one
build or one library?

## Decision Drivers

* Each program can be read and run on its own by a learner
* Shared code would need a shared build and an owner for it
* The two programs have different scene code

## Considered Options

* Keep each implementation in its own top-level folder (chosen)
* One program with a shared module
* Delete the prototype
* Use git branches for the two versions

## Decision Outcome

Chosen option: "Keep each implementation in its own top-level folder", because each folder can
be built and run without the other, and a learner can compare the two side by side.

### Consequences

* Good, because each folder builds and runs without the other.
* Good, because learners can compare the prototype with the current version side by side.
* Bad, because helpers are duplicated. `drawRect` appears in `Running version/desert_scene.cpp`
  and `Running version/player.cpp`, and `Background/game.cpp` has its own primitives.

### Confirmation

Each folder has its own README with its own build steps: `Background/README.md` and
`Running version/README.md`. `ARCHITECTURE.md` at the repo root records that no shared build
configuration exists. A shared module needs a new ADR that supersedes this one.

## Pros and Cons of the Options

### One program with a shared module

* Good, because drawing helpers such as `drawRect` and `drawEllipse` exist once.
* Bad, because it needs a shared build and a clear owner for the shared code.
* Neutral, because the repo does not discuss it. The two versions have different scene code (inferred).

### Delete the prototype

* Good, because there is less code to maintain.
* Bad, because the reference scene that `Background/code.md` documents is lost.
* Neutral, because the repo does not say why it is kept. It appears to be kept on purpose (inferred).

### Use git branches for the two versions

* Good, because there are no duplicate files on the default branch.
* Bad, because both versions are not visible in one checkout.
* Neutral, because the repo does not discuss it (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Background/README.md`, `Running version/README.md`, `Running version/desert_scene.cpp`,
`Running version/player.cpp`, `ARCHITECTURE.md`. The date is 2026-08-18, the commit `7cca1e8`
that added the second program. The prototype alone dates from 2026-08-07, so the decision to
keep two folders could not be made before that date. The original reasoning was not recorded;
points marked (inferred) are reconstructed.
