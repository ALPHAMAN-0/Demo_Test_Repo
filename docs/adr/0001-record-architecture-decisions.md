# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-12-05 is the date this record was written.

## Context

The repository has two small C++ OpenGL programs. Their design choices are visible in the code and READMEs, but no file records why they were made. The root `ARCHITECTURE.md` describes the layout, not the reasons. Without a record, later changes can undo a choice without anyone noticing.

## Decision

We record each significant architecture decision as an Architecture Decision Record (ADR) in `docs/adr/`. We use the Nygard format from adr.github.io, with the sections Context, Decision, Alternatives Considered and Consequences. The index is in [docs/adr/README.md](README.md) and a blank template is in [docs/adr/template.md](template.md).

## Alternatives Considered

### Alternative 1: No decision records
- **Pros**: No extra files to keep up to date.
- **Cons**: Reasons are lost when the people who made the choices move on.
- **Why not**: The repo is a teaching project, and its reasons are worth keeping (inferred).

### Alternative 2: A wiki or external document
- **Pros**: Easy to edit in a browser.
- **Cons**: Not versioned with the code, so it drifts from it.
- **Why not**: The docs-as-code rule keeps docs in the same repository as the code (inferred).

## Consequences

### Positive
- Each decision has one place to read the context and the trade-offs.
- Decisions change through pull requests, next to the code.

### Negative
- Someone has to write an ADR for each new decision.

### Risks
- Records can become stale if an accepted ADR is edited instead of superseded. Supersede it with a new ADR instead.
