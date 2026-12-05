# 1. Introduction and goals

The purpose of this section is to say what the two programs do, for whom, and which qualities
matter most.

## Requirements overview

The repo holds two small desktop programs. Both are learning projects.

- **Background Prototype** (`Background/`): an earlier single-file program. It draws a sky, clouds,
  stepped grass and brick platforms, crates and bushes, and scrolls them left in a loop. The
  README calls it an "Educational GLUT/OpenGL 2D graphics demonstration".
- **Desert Scene** (`Running version/`): the current program. It draws a sky, a sun, clouds, birds,
  hills, cacti, rocks, a skull and tumbleweeds. A girl character runs in front of them. The README
  calls it a "learning project".

Key features:

| Program | Features (from the READMEs and the code) |
|---------|------------------------------------------|
| Background Prototype | Parallax clouds, infinite scroll, speed ramp-up to a cap, pause, reset, and a one-frame PPM dump |
| Desert Scene | Animated desert scene, run cycle for the player, pause and reset keys. A preview program adds a jump on SPACE |

The full list of requirements, with IDs and status, is in the [traceability matrix](../05-rtm/README.md).

## Quality goals

| Priority | Quality goal (ISO 25010) | Motivation |
|----------|--------------------------|------------|
| 1 | Reproducibility: the same input gives the same frame, and the layout does not change on resize | The prototype's `--dump` option is meant for visual checks. The motivation is `(inferred)` from the code and `Background/code.md`. See [ADR-0005](../04-adr/0005-fixed-virtual-canvas.md) and NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 2 | Portability: one command builds and runs each program on macOS, Linux and Windows (MSYS2) | Stated in `Background/README.md`. See [ADR-0004](../04-adr/0004-build-prototype-with-gnu-make.md) and NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 3 | Maintainability: each drawing step is a small named function that a learner can follow | The learning purpose is stated in both READMEs. See [ADR-0002](../04-adr/0002-use-cpp-opengl-glut.md) and [ADR-0003](../04-adr/0003-keep-two-implementations-separate.md). No requirement ID covers it, because it is a goal and not a testable behaviour |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Learner | Reads or runs the code and understands how a 2D scene is built from drawing functions |
| Maintainer | Keeps the code, the build files and these docs correct and current |

The repo names no other stakeholders.

**Evidence:** `README.md`, `Background/README.md`, `Running version/README.md`, `Background/code.md`,
`Background/game.cpp`, `Running version/desert_scene.cpp`
