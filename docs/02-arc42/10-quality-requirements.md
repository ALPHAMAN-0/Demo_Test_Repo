# 10. Quality requirements

The purpose of this section is to show the quality goals of §1 as scenarios, and to say how each
one is checked today.

## Quality tree

```mermaid
flowchart LR
  Q["Quality"] --> A["Reproducibility"]
  Q --> B["Portability"]
  Q --> C["Maintainability"]
  Q --> D["Usability"]
  A --> A1["QS-01 scene composition stays the same on resize"]
  A --> A2["QS-02 same input gives the same frame"]
  B --> B1["QS-03 prototype builds on macOS, Linux and MSYS2"]
  C --> C1["QS-05 a new element is one function and one call"]
  D --> D1["QS-04 keys pause and resume the motion"]
```

## Quality scenarios

The repo states no performance figures and has no test results, so no measured targets are
given. Each scenario says how the behaviour is checked today.

| ID | Quality | Scenario | Measure | How it is checked today | Related requirement |
|----|---------|----------|---------|-------------------------|---------------------|
| QS-01 | Reproducibility | Source: a player resizes the Background window. Stimulus: the resize. Response: the scene keeps its layout and scales uniformly. | Target not defined | Visual check. Described in `Background/code.md` | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-02 | Reproducibility | Source: a developer runs the Background program with `--dump` and the same `--scroll` value twice. Response: the two files match. | Target not defined | Manual byte comparison of the two PPM files. Described in `Background/code.md`. Not automated | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-03 | Portability | Source: a developer runs `make` in `Background/` on macOS, Linux or MSYS2. Response: the matching executable is produced. | Target not defined | Not run for these docs. `Background/README.md` describes the steps | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-04 | Usability | Source: a player presses P in either program. Response: the motion pauses or resumes on the next timer tick. | Timer interval is 16 ms | Visual check. The interval is set in code | FR-03, FR-11 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-05 | Maintainability | Source: a developer adds an element to the Background scene. Response: they add a drawing function and call it from `display`. | Target not defined | Described in `Background/README.md` ("Add New Elements") | None (no requirement ID) |

**Evidence:** `Background/code.md`, `Background/README.md`, `Background/Makefile`,
`Background/game.cpp`, `Running version/desert_scene.cpp`, `Running version/player.cpp`
