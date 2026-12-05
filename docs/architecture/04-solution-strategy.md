# 4. Solution strategy

| Choice | How it is done | Decision record |
|---|---|---|
| C++11 with OpenGL immediate mode and GLUT | Direct `glBegin` and `glEnd` calls. GLUT callbacks drive the frames. | [ADR-0002](../adr/0002-use-cpp-opengl-glut.md) |
| Two independent programs | Separate folders, no shared code | [ADR-0003](../adr/0003-keep-two-implementations-separate.md) |
| Build with GNU Make and OS detection | `Background/Makefile` selects link flags and executable name | [ADR-0004](../adr/0004-build-prototype-with-gnu-make.md) |
| Fixed virtual canvas | Art space mapped to a 1200 x 700 canvas (Background) or an 800 x 450 projection (Running version) | [ADR-0005](../adr/0005-fixed-virtual-canvas.md) |
| Scrolling by repeating one tile | Three copies of the scene tile are drawn side by side at a moving offset | No ADR (minor; see [section 8](08-crosscutting-concepts.md)) |
| Procedural detail with a hash function | `hash01` gives stable jitter with no `rand` calls | No ADR (minor; see [section 8](08-crosscutting-concepts.md)) |
| Player as a separate module | `Running version/player.cpp` with a header, `Running version/player.h` | No ADR (minor; see [section 5](05-building-block-view.md)) |

Quality goals are in [section 1](01-introduction-and-goals.md). Quality scenarios are in [section 10](10-quality-requirements.md).
