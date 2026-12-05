# Architecture (arc42)

This folder holds the architecture documentation for the repo, in the arc42 structure. Each section is one file.

The repo has two independent C++ OpenGL and GLUT programs. `Background/` is an earlier single-file prototype that draws and scrolls a platformer scene. `Running version/` is the current desert scene with a running player. Both use immediate-mode OpenGL. The prototype builds with GNU Make. The current scene has no build file and uses one `g++` command from its README.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

Decision records are in [../adr/](../adr/README.md). Requirements are in [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).
