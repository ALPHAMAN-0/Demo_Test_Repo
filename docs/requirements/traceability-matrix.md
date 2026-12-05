# Requirements traceability matrix

**Reviewed**: 2026-12-05 (static reading of the source; nothing was built or run).

## Sources and status legend

Requirements come from the two READMEs (`Background/README.md`, `Running version/README.md`), from the prototype's code notes (`Background/code.md`) and from the code itself. A requirement marked "Inferred from code" is not written down in the repo; it was read from the source.

| Status | Meaning |
|--------|---------|
| Implemented | The code does what the requirement says. |
| Partial | Some of the requirement is in the code, and some is missing or not reachable. |
| Not implemented | Described in the docs, but missing from the code. |
| Unverified | Cannot be confirmed by reading the code. Needs a build or a run. |

Verification: no automated tests exist in the repo, so every row says "None (no automated test)" unless it names a test file. No test file exists.

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Draw the Background scene (sky, clouds, stepped platforms, crates and bushes) in one window. | `Background/README.md` (Features) | [§5](../architecture/05-building-block-view.md), [ADR-0002](../adr/0002-use-cpp-opengl-glut.md) | `Background/game.cpp` | None (no automated test) | Implemented |
| FR-02 | Scroll the Background scene left in a seamless loop, with clouds moving slower than the ground. | `Background/README.md` (Infinite Scrolling) | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-fixed-virtual-canvas.md) | `Background/game.cpp` | None (no automated test) | Implemented |
| FR-03 | Pause and resume the Background scroll with SPACE or P, reset the speed with R, and quit with ESC. | `Background/README.md` (Controls) | [§8](../architecture/08-crosscutting-concepts.md) | `Background/game.cpp` | None (no automated test) | Implemented |
| FR-04 | Provide Make targets to build, run, debug, clean, rebuild, show help and show build info for the Background program. | `Background/README.md` (Building) | [§7](../architecture/07-deployment-view.md), [ADR-0004](../adr/0004-build-prototype-with-gnu-make.md) | `Background/Makefile` | None (no automated test) | Implemented |
| FR-05 | Write one frame to a PPM file with `--dump`, and start the scroll at a chosen offset with `--scroll`. | `Background/code.md` (Headless frame dump) | [§6](../architecture/06-runtime-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `Background/game.cpp` | None (no automated test) | Implemented |
| FR-06 | Keep the Background composition when the window is resized. | `Background/README.md` (Controls, Window Resize) | [ADR-0005](../adr/0005-fixed-virtual-canvas.md) | `Background/game.cpp` | None (no automated test) | Implemented |
| FR-07 | Draw the desert scene: sky, sun, clouds, birds, hills, cacti, rocks, a skull and tumbleweeds. | `Running version/README.md` (What the code is doing) | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-keep-two-implementations-separate.md) | `Running version/desert_scene.cpp` | None (no automated test) | Implemented |
| FR-08 | Animate the desert scene with wrapping scroll layers, bouncing tumbleweeds and flapping birds. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Running version/desert_scene.cpp` | None (no automated test) | Implemented |
| FR-09 | Draw a running character with a run cycle. | `Running version/README.md` (Features list, "can run") | [§5](../architecture/05-building-block-view.md) | `Running version/player.cpp`, `Running version/player.h` | None (no automated test) | Implemented |
| FR-10 | The character jumps when the player presses SPACE. | `Running version/README.md` (Features list, "can run and jump"); comment in `Running version/player.h` | [§5](../architecture/05-building-block-view.md), [§11](../architecture/11-risks-and-technical-debt.md) (R-02) | `Running version/player.cpp` (jump physics and `playerJump`) | None (no automated test) | Partial |
| FR-11 | Pause, reset and quit the desert scene with P, R and ESC. | `Running version/README.md` (Controls) | [§8](../architecture/08-crosscutting-concepts.md) | `Running version/desert_scene.cpp` | None (no automated test) | Implemented |
| FR-12 | Build the desert scene with one `g++` command, run from its folder. | `Running version/README.md` (How to run it) | [§7](../architecture/07-deployment-view.md) | No build file. The command is in `Running version/README.md`. | None (no automated test) | Unverified |
| FR-13 | Run the player on its own in a preview window, built with `PLAYER_DEMO` defined. | Inferred from code (comment at top of `Running version/player.cpp`) | [§5](../architecture/05-building-block-view.md) | `Running version/player.cpp` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | The Background program builds and runs on macOS, Linux and Windows (MSYS2). | `Background/README.md` (System Requirements) | [§7](../architecture/07-deployment-view.md), [ADR-0004](../adr/0004-build-prototype-with-gnu-make.md) | `Background/Makefile` | None (no automated test) | Unverified |
| NFR-02 | The Background scroll speed is set in real time, so it does not change with the frame rate. | `Background/code.md` (Animation loop) | [§8](../architecture/08-crosscutting-concepts.md) | `Background/game.cpp` | None (no automated test) | Implemented |
| NFR-03 | The Background output is repeatable: the same input gives the same frame. | `Background/code.md` (Rendering Technique) | [§8](../architecture/08-crosscutting-concepts.md) | `Background/game.cpp` | None (no automated test) | Implemented |
| NFR-04 | The Background code compiles with `-Wall -Wextra` and no warnings. | `Background/Makefile` (CXXFLAGS); `Background/code.md` says it "builds clean" | [§4](../architecture/04-solution-strategy.md) | `Background/Makefile` | None (no automated test) | Unverified |

## Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 13 |
| Non-functional requirements (NFR) | 4 |
| Total requirements | 17 |
| With automated tests | 0 |
| Implemented | 13 |
| Partial | 1 (FR-10) |
| Not implemented | 0 |
| Unverified | 3 (FR-12, NFR-01, NFR-04) |

## Gaps

**Requirements without automated tests:** all 17. The repo has no test files and no test target.

**Documented features missing or not reachable in the code:**

- FR-10: the jump. `playerJump` and the jump physics exist in `Running version/player.cpp`. The keyboard handler in `Running version/desert_scene.cpp` does not call it, because the SPACE line is commented out. The scene can never jump.

**Behaviour not covered by a requirement:**

- The current scene's animation depends on how often the timer fires, not on real time (see [§11](../architecture/11-risks-and-technical-debt.md), R-03). No requirement states the intended behaviour.
- The Background README's "Future Enhancements" and the Running version README's "Good next ideas" are not counted here. They are ideas, not requirements.
