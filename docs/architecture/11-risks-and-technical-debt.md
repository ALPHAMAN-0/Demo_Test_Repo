# 11. Risks and technical debt

Each risk cites the file where it was seen.

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| R-01 | No automated tests. Checks are visual or manual. | No test files or test targets in the repo. | Add a headless check that runs `--dump` twice and compares the output, as `Background/code.md` describes by hand. |
| R-02 | The jump is not reachable from the keyboard in the current scene. | `Running version/desert_scene.cpp` has the Space line commented out. `Running version/README.md` does not list a jump key. | Bind SPACE to `playerJump` in `keyboard` and document the key in `Running version/README.md`. |
| R-03 | Animation in the current scene depends on timer frequency. | `tick` adds a fixed 0.016 seconds per call in `Running version/desert_scene.cpp`. | Use elapsed time, as `update` does in `Background/game.cpp`. |
| R-04 | The current scene builds only on macOS, with no build file. | `Running version/player.cpp` and `Running version/desert_scene.cpp` include `GLUT/glut.h` on non-Windows systems. The build command uses `-framework`. | Add a Makefile with OS detection, like `Background/Makefile`. |
| R-05 | The current scene's window keeps an 800 x 450 projection while the viewport follows the window size. | `reshape` in `Running version/desert_scene.cpp` calls `glViewport` with the window size and `gluOrtho2D` with fixed values. | Keep the aspect ratio in `reshape`, or document the stretch. |
| R-06 | Legacy OpenGL immediate mode. | `Background/README.md` says modern OpenGL is needed for production. | Migrate when the project needs it. Not urgent for a teaching project. |
| R-07 | Committed build outputs can drift from the source. | `Background/game.o`, `Background/game_macos`, `Running version/game`, `Running version/desert_scene`, `Running version/player` are in the repo. `.gitignore` lists only `node_modules`. | Add build outputs to `.gitignore` and remove them from version control once the team agrees. |
| R-08 | Duplicated drawing helpers across programs. | `drawRect` and `drawEllipse` appear in several files. | Share helpers only if the two programs are merged (see [ADR-0003](../adr/0003-keep-two-implementations-separate.md)). |
| R-09 | A personal absolute home-directory path appears in the prototype's usage notes. | `Background/code.md`, "Usage Instructions". | Replace it with a relative path such as `cd Background`. |
| R-10 | Frame dump ignores file-open and memory errors. | `writePPM` in `Background/game.cpp` returns silently. | Print a message on failure. |
