# 11. Risks and technical debt

The purpose of this section is to list the real risks found in the code, highest priority first.

| ID | Risk or debt | Evidence | Impact | Suggested mitigation |
|----|--------------|----------|--------|----------------------|
| R-01 | No automated tests. Every check is visual or manual. | No test files or test targets in the repo | Regressions in the drawing code are found by eye, if at all | Add a headless check that runs `--dump` twice and compares the output, as `Background/code.md` describes by hand |
| R-02 | Committed prebuilt executables and object file whose contents were not reviewed. | `Background/game.o`, `Background/game_macos`, `Running version/game`, `Running version/desert_scene`, `Running version/player` | A learner may run a binary that does not match the source. The repo history includes a commit titled "remove injected malware" (2026-11-01, `2859a86`), and these files were not checked for that | Delete the binaries from version control, add them to `.gitignore`, and rebuild from source |
| R-03 | The jump is not reachable from the keyboard in the desert scene. | `Running version/desert_scene.cpp`: the SPACE line in `keyboard` is commented out. `Running version/README.md` lists no jump key | The README promises a character who can jump, but the scene cannot do it | Bind SPACE to `playerJump` in `keyboard`, and document the key in `Running version/README.md` |
| R-04 | Animation in the desert scene depends on timer frequency. | `tick` adds a fixed 0.016 seconds per call in `Running version/desert_scene.cpp` | On a slow or busy machine, the scene runs slower | Use elapsed time, as `update` does in `Background/game.cpp` |
| R-05 | The desert scene builds only on macOS, with no build file. | `Running version/desert_scene.cpp` and `Running version/player.cpp` include the macOS GLUT header (GLUT/glut.h, written as a plain include path) on non-Windows systems. The build command uses `-framework` | Linux users cannot build it from the repo | Add a Makefile with OS detection, like `Background/Makefile` |
| R-06 | The desert scene keeps an 800 x 450 projection while the viewport follows the window size. | `reshape` in `Running version/desert_scene.cpp` calls `glViewport` with the window size and `gluOrtho2D` with fixed values | A window with another aspect ratio shows a stretched scene | Keep the aspect ratio in `reshape`, or document the stretch |
| R-07 | Legacy OpenGL immediate mode. | `Background/README.md` says modern OpenGL is needed for production | Long-term support on new systems is uncertain | Migrate when the project needs it. Not urgent for a teaching project |
| R-08 | Committed build outputs can drift from the source. | Same files as R-02. `.gitignore` lists only `node_modules` | Stale binaries and object files | Covered by R-02 |
| R-09 | Duplicated drawing helpers across programs. | `drawRect` and `drawEllipse` appear in several files | A fix in one program can be missed in the other | Share helpers only if the two programs are merged (see [ADR-0003](../04-adr/0003-keep-two-implementations-separate.md)) |
| R-10 | The README's reset rule does not match the code. | `Background/README.md` says R resets only the speed. `keyboard` in `Background/game.cpp` also sets `scrollX` to 0 | Readers may expect the position to keep moving | Fix the README sentence, or the code, so they agree |
| R-11 | A personal absolute path appears in the prototype's usage notes. | `Background/code.md`, "Usage Instructions" | Leaks a home-folder name in a public repo | Replace it with a relative path such as `cd Background` |
| R-12 | Frame dump ignores file-open and memory errors. | `writePPM` in `Background/game.cpp` returns silently | A missing frame is not reported | Print a message on failure |

**Evidence:** `Background/game.cpp`, `Running version/desert_scene.cpp`, `Running version/player.cpp`,
`Background/Makefile`, `Background/README.md`, `Background/code.md`, `Running version/README.md`,
`.gitignore`, git history (`git log --oneline`)
