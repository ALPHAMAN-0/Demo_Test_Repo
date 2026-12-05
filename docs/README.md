# Documentation

This folder documents the repo: its architecture, its decisions and its requirements. The repo holds two small C++ OpenGL and GLUT programs, `Background/` and `Running version/`.

## What is in each folder

| Location | Holds |
|----------|-------|
| [architecture/](architecture/README.md) | Architecture documentation in the arc42 structure, 12 sections |
| [adr/](adr/README.md) | Architecture Decision Records, with an index and a template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix: requirement, design, code, tests and status |

The repo root also has existing notes (`README.md`, `ARCHITECTURE.md`, `CLAUDE.md`). They are outside this folder and are not changed by it.

## Docs as code

- Docs live in this repository, next to the code they describe.
- Docs are Markdown. Diagrams are Mermaid, written inline so they render on GitHub.
- A change to the code and its docs goes in the same pull request.
- A new architectural decision gets a new ADR in [adr/](adr/README.md). Never rewrite an accepted ADR. Supersede it with a new one.
- Every new requirement gets a row in the [traceability matrix](requirements/traceability-matrix.md).
