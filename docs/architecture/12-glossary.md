# 12. Glossary

| Term | Meaning in this repo |
|------|----------------------|
| Art space | The 735 x 412 reference frame in which the Background scene is drawn. |
| Canvas space | The 1200 x 700 virtual canvas that art space maps to (Background). |
| Brick face | The brick section under a grass cap, drawn as courses of bricks. |
| Crate | A rivetted orange box drawn in the Background scene. |
| Cumulus | A cloud shape built from overlapping round lobes. |
| Ellipse | A circle drawn with unequal x and y scales, which happens when art space maps to canvas space. |
| `--dump` | Background command-line option. It writes one frame to a PPM file and exits. |
| `--scroll` | Background command-line option. It sets the starting scroll offset. |
| GLUT | OpenGL Utility Toolkit. Provides windows, input and timers. |
| freeglut | A free GLUT implementation used on Linux and Windows (MSYS2). |
| Immediate mode | OpenGL style where each vertex is sent by a separate call such as `glVertex2f`. |
| Orthographic projection | A flat projection with no perspective, set with `glOrtho` or `gluOrtho2D`. |
| Parallax | Layers that move at different speeds to suggest depth. Clouds move slower than the ground. |
| PPM | Portable Pixmap, a simple uncompressed image format. Written with a `P6` header. |
| Run cycle | The repeating leg and arm motion of the player while running. |
| Scroll offset | The distance the world has moved, in art-space units (`scrollX`). |
| Slab | The Background struct that describes one block of ground or platform. |
| Tile | One copy of the Background scene. Three copies are drawn side by side to make the scroll loop. |
| Tumbleweed | A rolling ball of dry plant material in the Running version scene. |
| Wrap | A position that restarts on the other side of the screen when it leaves (`wrapX`). |
| ADR | Architecture Decision Record. See [ADR-0001](../adr/0001-record-architecture-decisions.md). |
| arc42 | The architecture documentation template used in this folder. |
| Mermaid | A text format for diagrams that GitHub renders. |
| RTM | Requirements traceability matrix. See [the matrix](../requirements/traceability-matrix.md). |
