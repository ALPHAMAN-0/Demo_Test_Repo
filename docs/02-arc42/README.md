# arc42: architecture of the OpenGL Scene Demos repo

The repo holds two independent C++ programs that draw 2D scenes with legacy OpenGL and GLUT.
`Background/` is an earlier single-file prototype that draws and scrolls a platformer scene.
`Running version/` is the current desert scene, with a running player in its own module. Neither
program calls the other. The prototype builds with GNU Make. The desert scene has no build file
and is built with one `g++` command from its README. There is no server, database or network
access.

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Two learning demos; the three quality goals and the stakeholder roles |
| 2 | [Architecture constraints](02-architecture-constraints.md) | C++11 and legacy OpenGL with GLUT; platforms; no external services |
| 3 | [Context and scope](03-context-and-scope.md) | The user, the OpenGL and GLUT libraries, and an optional PPM file |
| 4 | [Solution strategy](04-solution-strategy.md) | Immediate-mode drawing, separate folders, Make with OS detection, fixed canvas |
| 5 | [Building block view](05-building-block-view.md) | The two programs, their source files, and the player module |
| 6 | [Runtime view](06-runtime-view.md) | The prototype's frame loop and dump, and the desert scene's timer and pause |
| 7 | [Deployment view](07-deployment-view.md) | Desktop builds with `make` or `g++`; committed prebuilt binaries |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Keys, timing, rendering, validation, and error handling |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The five ADRs, with status and date |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and scenarios, with how each is checked today |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | No tests, the unreachable jump, committed binaries, and more |
| 12 | [Glossary](12-glossary.md) | Terms used in the code and in these pages |

## Quick tour

For a ten-minute overview, read §1, §3, §4 and §5. Then open the
[C4 pages](../03-c4-model/README.md) for the diagrams, and the [RTM](../05-rtm/README.md) for the
requirements.

**Evidence:** `README.md`, `Background/README.md`, `Running version/README.md`,
`Background/game.cpp`, `Running version/desert_scene.cpp`, `Running version/player.cpp`
