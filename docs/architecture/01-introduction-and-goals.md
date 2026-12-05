# 1. Introduction and goals

## Purpose

The repo holds two C++ OpenGL and GLUT programs that draw 2D scenes. Both are learning projects.

- **Background** (`Background/`): an earlier single-file prototype. It draws a sky, clouds, stepped grass and brick platforms, crates and bushes, and scrolls them left forever. The README calls it an "Educational GLUT/OpenGL 2D graphics demonstration".
- **Running version** (`Running version/`): the current desert scene. It draws a sky, sun, clouds, birds, hills, cacti, rocks, a skull and tumbleweeds. A girl character runs in front of it. The README calls it a "learning project".

## Key features

| Program | Features (from the READMEs and code) |
|---|---|
| Background | Parallax clouds, infinite scroll, speed ramp up to a cap, pause, reset, one-frame PPM dump |
| Running version | Animated desert scene, run cycle for the player, pause and reset keys |

The full list of requirements is in the [traceability matrix](../requirements/traceability-matrix.md).

## Quality goals

1. **Stable composition.** The scene keeps its layout across frames and window sizes. See [ADR-0005](../adr/0005-fixed-virtual-canvas.md).
2. **Easy to run.** A learner can build and start each program with one command, on macOS first. See [ADR-0004](../adr/0004-build-prototype-with-gnu-make.md).
3. **Easy to read.** Each drawing step is a small named function, so a learner can follow how the scene is built. See [ADR-0002](../adr/0002-use-cpp-opengl-glut.md).

## Stakeholders

| Stakeholder | Interest |
|---|---|
| Repository maintainers | Keep the code and docs correct and current (inferred: the repo owner) |
| Learners who read or run the code | Understand how a 2D scene is built from drawing functions |

No other stakeholders are named in the repo.
