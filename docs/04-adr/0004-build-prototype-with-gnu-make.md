---
status: accepted
date: 2026-08-07
decision-makers: project maintainers
---

# Build the prototype with GNU Make and OS detection

## Context and Problem Statement

The prototype must build on macOS, Linux and Windows through MSYS2 MinGW. The GLUT and OpenGL
link flags and the executable name differ by platform. How should the build be described so
one command works on each platform?

## Decision Drivers

* One build command per platform, with no flags typed by hand
* Windows support only through MSYS2 MinGW, not MSVC (`Background/README.md`)

## Considered Options

* GNU Make with OS detection (chosen)
* CMake
* One direct `g++` command for every platform
* Visual Studio project for Windows

## Decision Outcome

Chosen option: "GNU Make with OS detection", because `Background/Makefile` reads `uname -s` and
the `OS` variable to pick the link flags and the executable name, and one `make` command builds
the prototype on each platform.

### Consequences

* Good, because one `make` command builds the prototype on macOS and Linux, and on Windows in
  MSYS2.
* Good, because `make run` builds and starts the program.
* Bad, because the desert scene is built another way, so the repo has two build styles.

### Confirmation

Read `Background/Makefile`: the `ifeq` blocks for `Linux`, `Darwin` and `Windows_NT` set
`GLUT_LIBS` and `EXECUTABLE`. The targets are `all`, `run`, `debug`, `run-debug`, `clean`,
`rebuild`, `help` and `info`. The build has not been run for this record. A new build tool needs
a new ADR.

## Pros and Cons of the Options

### CMake

* Good, because it generates build files for several platforms.
* Bad, because it is one more tool and more files.
* Neutral, because the repo does not use it (inferred).

### One direct `g++` command for every platform

* Good, because there is nothing to learn.
* Bad, because each platform needs different flags typed by hand.
* Neutral, because the Makefile already selects the flags per OS (inferred from the design).

### Visual Studio project for Windows

* Good, because it uses native Windows tooling.
* Bad, because it needs a separate project and separate code paths.
* Neutral, because Windows support is MSYS2 MinGW only, as `Background/README.md` states.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Background/Makefile`, `Background/README.md`, `Running version/README.md`. The date is the first
commit that added the Makefile, 2026-08-07. The Windows branch came later, in commit `0767f7b`
on 2026-08-09. The committed `Background/game.o` and `Background/game_macos` can be out of date
with `Background/game.cpp`: `make clean` removes them locally, but nothing in the repo rebuilds
them. If the OS is not recognised, the Makefile falls back to the executable name `game`.
