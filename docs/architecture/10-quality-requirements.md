# 10. Quality requirements

## Quality tree

```mermaid
flowchart LR
  Q["Quality"] --> A["Functional"]
  Q --> B["Portability"]
  Q --> C["Reproducibility"]
  Q --> D["Usability"]
  A --> A1["Scene composition stays the same on resize"]
  B --> B1["Prototype builds on macOS, Linux and MSYS2"]
  C --> C1["Same input gives the same frame"]
  D --> D1["Keys pause, reset and quit"]
```

## Quality scenarios

No performance figures or test results exist in the repo, so no measured targets are given. Each scenario says how the behaviour is checked today.

| ID | Quality | Scenario | How it is checked today |
|----|---------|----------|-------------------------|
| QS-01 | Functional | When the Background window is resized, the scene keeps its layout and scales uniformly. | Visual check. Described in `Background/code.md`. |
| QS-02 | Reproducibility | When the Background program writes a frame with `--dump` and the same `--scroll` value twice, the two files match. | Manual byte comparison of the two PPM files. Described in `Background/code.md`. Not automated. |
| QS-03 | Portability | When a developer runs `make` in `Background/` on macOS, Linux or MSYS2, the matching executable is produced. | Not run in this review. `Background/README.md` describes the steps. |
| QS-04 | Usability | When a player presses P in either program, the motion pauses or resumes on the next timer tick. | Visual check. Timer interval is 16 ms in both programs. |
| QS-05 | Maintainability | When a developer adds an element to the Background scene, they add a drawing function and call it from `display`. | Described in `Background/README.md` ("Add New Elements"). |
