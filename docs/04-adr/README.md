# Architecture Decision Records

This folder records the significant technical decisions of the OpenGL Scene Demos repo in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.
Each record gives the context, the options considered, the choice and its consequences.
Accepted records are not rewritten. To change a decision, write a new ADR that supersedes the
old one. Use [template.md](template.md) for new records.

Records 0002 to 0005 were reconstructed from the code on 2026-12-05 and converted to MADR on
2026-12-06. Their dates are the earliest git evidence for each decision.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-use-cpp-opengl-glut.md) | Use C++ with OpenGL immediate mode and GLUT | accepted | 2026-08-07 |
| [0003](0003-keep-two-implementations-separate.md) | Keep the two implementations in separate folders | accepted | 2026-08-18 |
| [0004](0004-build-prototype-with-gnu-make.md) | Build the prototype with GNU Make and OS detection | accepted | 2026-08-07 |
| [0005](0005-fixed-virtual-canvas.md) | Draw on a fixed virtual canvas with an orthographic projection | accepted | 2026-08-07 |

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and include it in the same commit (or pull request) as
   the code change.
3. Set `status: accepted` when the change is on `main`, add a row to this table and to
   [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
