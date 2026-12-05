# 9. Architecture decisions

The purpose of this section is to list every architecture decision record and its status. Each
row links to the full record in [docs/04-adr/](../04-adr/README.md).

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-use-cpp-opengl-glut.md) | Use C++ with OpenGL immediate mode and GLUT | accepted | 2026-08-07 |
| [0003](../04-adr/0003-keep-two-implementations-separate.md) | Keep the two implementations in separate folders | accepted | 2026-08-18 |
| [0004](../04-adr/0004-build-prototype-with-gnu-make.md) | Build the prototype with GNU Make and OS detection | accepted | 2026-08-07 |
| [0005](../04-adr/0005-fixed-virtual-canvas.md) | Draw on a fixed virtual canvas with an orthographic projection | accepted | 2026-08-07 |

**Evidence:** `docs/04-adr/README.md`, git history of `Background/game.cpp`,
`Running version/desert_scene.cpp`
