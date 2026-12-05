# 12. Glossary

The purpose of this section is to define the terms used in the code and in these pages, in
alphabetical order.

| Term | Definition in this repo |
|------|-------------------------|
| Art space | The 735 x 412 reference frame in which the Background scene is drawn |
| ADR | Architecture Decision Record. See [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |
| arc42 | The architecture documentation template used in this folder |
| Brick face | The brick section under a grass cap, drawn as courses of bricks |
| Canvas space | The 1200 x 700 virtual canvas that art space maps to (Background Prototype) |
| C4 model | The architecture diagram method used in the [C4 pages](../03-c4-model/README.md) |
| Crate | A rivetted orange box drawn in the Background scene |
| Cumulus | A cloud shape built from overlapping round lobes |
| Ellipse | A circle drawn with unequal x and y scales, which happens when art space maps to canvas space |
| freeglut | A free GLUT implementation used on Linux and on Windows (MSYS2) |
| GLUT | OpenGL Utility Toolkit. Provides windows, input and timers |
| Immediate mode | OpenGL style where each vertex is sent by a separate call such as `glVertex2f` |
| MADR | Markdown Architectural Decision Records, the ADR format used in [docs/04-adr](../04-adr/README.md) |
| Mermaid | A text format for diagrams that GitHub renders |
| Orthographic projection | A flat projection with no perspective, set with `glOrtho` or `gluOrtho2D` |
| Parallax | Layers that move at different speeds to suggest depth. The clouds move slower than the ground |
| PPM | Portable Pixmap, a simple uncompressed image format. Written with a `P6` header |
| Player preview | The stand-alone player window, built with `PLAYER_DEMO` defined |
| RTM | Requirements traceability matrix. See [the matrix](../05-rtm/README.md) |
| Run cycle | The repeating leg and arm motion of the player while running |
| Scroll offset | The distance the world has moved, in art-space units (`scrollX`) |
| Slab | The Background struct that describes one block of ground or platform |
| Tile | One copy of the Background scene. Three copies are drawn side by side to make the scroll loop |
| Tumbleweed | A rolling ball of dry plant material in the Desert Scene |
| `--dump` | Background Prototype command-line option. It writes one frame to a PPM file and exits |
| `--scroll` | Background Prototype command-line option. It sets the starting scroll offset |
| Wrap | A position that restarts on the other side of the screen when it leaves (`wrapX`) |
