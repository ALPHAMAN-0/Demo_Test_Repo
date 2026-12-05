# 4. Solution strategy

The purpose of this section is to show the main technical choices and how they meet the quality
goals in [§1](01-introduction-and-goals.md).

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Learners see how a scene is drawn | Direct OpenGL immediate-mode calls, with GLUT callbacks that drive each frame | [ADR-0002](../04-adr/0002-use-cpp-opengl-glut.md) |
| Keep two independent programs | Separate folders, no shared code or build | [ADR-0003](../04-adr/0003-keep-two-implementations-separate.md) |
| Build on three platforms with one command | `Background/Makefile` selects link flags and the executable name from the OS | [ADR-0004](../04-adr/0004-build-prototype-with-gnu-make.md) |
| Stable composition on resize (Reproducibility) | Art is drawn on a fixed virtual canvas with an orthographic projection | [ADR-0005](../04-adr/0005-fixed-virtual-canvas.md) |
| Endless scroll | The scene is one 735-unit tile, drawn three times side by side at a moving offset. Clouds use 0.35 times the ground's offset | No ADR (minor; see [§8](08-crosscutting-concepts.md)) |
| Repeatable jitter | `hash01` gives the same value for the same input, with no `rand` calls | No ADR (minor; see [§8](08-crosscutting-concepts.md)) |
| Player as a separate module | `Running version/player.cpp` with the header `Running version/player.h` | No ADR (minor; see [§5](05-building-block-view.md)) |

Quality scenarios are in [§10](10-quality-requirements.md).

**Evidence:** `Background/game.cpp`, `Background/Makefile`, `Running version/desert_scene.cpp`,
`Running version/player.cpp`, `Running version/player.h`
