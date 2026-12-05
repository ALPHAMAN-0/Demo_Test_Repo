# Requirements Traceability Matrix

These requirements come from the two READMEs (`Background/README.md` and `Running version/README.md`),
from the prototype's code notes (`Background/code.md`), and from the code itself. A requirement
marked "Inferred from code" is not written down in the repo; it was read from the source. Traced
on 2026-12-06 against commit `331290a` by static reading only: nothing was built, run or tested.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | The Background Prototype draws its scene (sky, clouds, stepped platforms, crates and bushes) in one window. | `Background/README.md` (Features) | [§5](../02-arc42/05-building-block-view.md), [ADR-0002](../04-adr/0002-use-cpp-opengl-glut.md), [C4 L3](../03-c4-model/03-component.md#background-prototype) | `Background/game.cpp` | None (no automated test) | Implemented |
| FR-02 | The Background Prototype scrolls the scene left in a seamless loop, with clouds moving slower than the ground. | `Background/README.md` (Infinite Scrolling) | [§6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-fixed-virtual-canvas.md) | `Background/game.cpp` | None (no automated test) | Implemented |
| FR-03 | The Background Prototype pauses and resumes the scroll with SPACE or P, resets the scroll position and speed with R, and quits with ESC. | `Background/README.md` (Controls) | [§8](../02-arc42/08-crosscutting-concepts.md#input-handling) | `Background/game.cpp` | None (no automated test) | Implemented |
| FR-04 | The Background Prototype provides Make targets to build, run, debug, clean, rebuild, show help and show build information. | `Background/README.md` (Building) | [§7](../02-arc42/07-deployment-view.md), [ADR-0004](../04-adr/0004-build-prototype-with-gnu-make.md) | `Background/Makefile` | None (no automated test) | Implemented |
| FR-05 | The Background Prototype writes one frame to a PPM file with `--dump`, and starts the scroll at a chosen offset with `--scroll`. | `Background/code.md` (Headless frame dump) | [§6](../02-arc42/06-runtime-view.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `Background/game.cpp` | None (no automated test) | Implemented |
| FR-06 | The Background Prototype keeps its composition when the window is resized. | `Background/README.md` (Controls, Window Resize) | [ADR-0005](../04-adr/0005-fixed-virtual-canvas.md) | `Background/game.cpp` | None (no automated test) | Implemented |
| FR-07 | The Desert Scene draws the desert: sky, sun, clouds, birds, hills, cacti, rocks, a skull and tumbleweeds. | `Running version/README.md` (What the code is doing) | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-keep-two-implementations-separate.md) | `Running version/desert_scene.cpp` | None (no automated test) | Implemented |
| FR-08 | The Desert Scene animates wrapping scroll layers, bouncing tumbleweeds and flapping birds. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Running version/desert_scene.cpp` | None (no automated test) | Implemented |
| FR-09 | The Desert Scene draws a running character with a run cycle. | `Running version/README.md` (Features list, "can run") | [§5](../02-arc42/05-building-block-view.md) | `Running version/player.cpp`, `Running version/player.h` | None (no automated test) | Implemented |
| FR-10 | The character jumps when the player presses SPACE. | `Running version/README.md` (Features list, "can run and jump"); comment in `Running version/player.cpp` | [§5](../02-arc42/05-building-block-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) (R-03) | `Running version/player.cpp` (`playerJump` and the jump physics) | None (no automated test) | Partial |
| FR-11 | The Desert Scene pauses, resets and quits with P, R and ESC. | `Running version/README.md` (Controls) | [§8](../02-arc42/08-crosscutting-concepts.md#input-handling) | `Running version/desert_scene.cpp` | None (no automated test) | Implemented |
| FR-12 | The Desert Scene is built with one `g++` command, run from its folder. | `Running version/README.md` (How to run it) | [§7](../02-arc42/07-deployment-view.md) | No build file. The command is in `Running version/README.md` | None (no automated test) | Unverified |
| FR-13 | The player runs on its own in a preview window, built with `PLAYER_DEMO` defined. | Inferred from code (comment at top of `Running version/player.cpp`) | [§5](../02-arc42/05-building-block-view.md) | `Running version/player.cpp` | None (no automated test) | Implemented |
| FR-14 | The player preview accepts SPACE (jump), P (pause), R (reset), + and - (run speed) and ESC (quit). | Inferred from code (`keyboard` in `Running version/player.cpp`) | [§8](../02-arc42/08-crosscutting-concepts.md#input-handling) | `Running version/player.cpp` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | The Background Prototype builds and runs on macOS, Linux and Windows (MSYS2). | `Background/README.md` (System Requirements) | [§7](../02-arc42/07-deployment-view.md), [ADR-0004](../04-adr/0004-build-prototype-with-gnu-make.md) | `Background/Makefile` | None (no automated test) | Unverified |
| NFR-02 | The Background Prototype sets the scroll speed in real time, so it does not change with the frame rate. | `Background/code.md` (Animation loop) | [§8](../02-arc42/08-crosscutting-concepts.md#timing) | `Background/game.cpp` | None (no automated test) | Implemented |
| NFR-03 | The Background Prototype output is repeatable: the same input gives the same frame. | `Background/code.md` (Rendering Technique) | [§8](../02-arc42/08-crosscutting-concepts.md#rendering) | `Background/game.cpp` | None (no automated test) | Implemented |
| NFR-04 | The Background Prototype compiles with `-Wall -Wextra` and no warnings. | `Background/Makefile` (CXXFLAGS); `Background/code.md` says it "builds clean" | [§4](../02-arc42/04-solution-strategy.md) | `Background/Makefile` | None (no automated test) | Unverified |
| NFR-05 | The programs make no network calls, and write files only when `--dump` is given. | Inferred from code | [§3](../02-arc42/03-context-and-scope.md), [§8](../02-arc42/08-crosscutting-concepts.md#security-and-privacy) | `Background/game.cpp`, `Running version/desert_scene.cpp`, `Running version/player.cpp` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 19 (14 FR, 5 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 15 / 1 / 0 / 3 / 0 |

## Gaps

- **No automated test:** all 19 requirements. The repo has no test files and no test target.
- **Partial:** FR-10. The jump exists in `Running version/player.cpp`, but only the player preview
  binds SPACE to it. The desert scene's keyboard handler has the call commented out, so the scene
  cannot jump (see [§11](../02-arc42/11-risks-and-technical-debt.md), R-03).
- **Unverified:** FR-12 and NFR-01 need a build on each platform. NFR-04 needs a compiler run. None
  was run here.
- **Documented but not matching the code:** FR-03. `Background/README.md` says R resets only the
  speed; the code also resets the scroll position (see [§11](../02-arc42/11-risks-and-technical-debt.md), R-10).
- **Not covered by a requirement:** the desert scene's animation depends on how often the timer
  fires, not on real time (see [§11](../02-arc42/11-risks-and-technical-debt.md), R-04). No
  requirement states the intended behaviour.
- **Not counted here:** the "Future Enhancements" list in `Background/README.md` and the
  "Good next ideas" list in `Running version/README.md`. They are ideas, not requirements.
