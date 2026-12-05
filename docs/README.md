# OpenGL Scene Demos: documentation

The repo holds two small C++ programs that draw 2D scenes with legacy OpenGL and GLUT: the
`Background/` prototype (a scrolling platformer scene) and the `Running version/` desert scene
with a running player. They are learning projects for readers who want to see how a scene is
built from drawing functions.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or building it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files are outside `docs/`. They are the project's own notes and were not changed by this
documentation.

- [README.md](../README.md): the repo title only.
- [Background/README.md](../Background/README.md): the prototype's features, build steps and controls.
- [Background/code.md](../Background/code.md): notes on the prototype's code, scroll and frame dump.
- [Running version/README.md](../Running%20version/README.md): the desert scene's features, build command and controls.
- [ARCHITECTURE.md](../ARCHITECTURE.md) and [CLAUDE.md](../CLAUDE.md): older notes at the repo root. They were not reviewed for these pages.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `331290a` | Whole repository: migrated from the 2026-12-05 layout, facts re-checked against the code |
