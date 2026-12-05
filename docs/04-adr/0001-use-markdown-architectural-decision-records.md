---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the
current design are hard to recover. The two C++ OpenGL programs show their choices in the code
and READMEs, but no file records why they were made. How should decisions be recorded so they
stay next to the code and are easy to review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the
repository, is reviewed with the code, and has a well-known structure that records options and
trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change to the architecture includes a new ADR in the same commit (or pull request) as the
code change. The [ADR index](README.md) lists every record. Reviewers check this with the
checklist in the [Docs as Code guide](../01-docs-as-code/README.md#review-checklist-for-every-pull-request).

## More Information

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`.
The date stays 2026-12-05 because the first git evidence of the decision is commit `331290a`,
which added the `docs/` folder on that day. Decisions made before this ADR were backfilled from
the code on 2026-12-06. See the [ADR index](README.md). MADR: https://adr.github.io/madr/
