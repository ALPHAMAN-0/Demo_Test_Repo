# 3. Context and scope

The purpose of this section is to show who uses the programs, what they exchange with them, and
where the system's boundary lies.

## Business context

| Actor | What it sends to the system | What it gets back |
|-------|------------------------------|-------------------|
| Learner | Keyboard keys (ESC, SPACE, P, R, and + and - in the player preview) and window actions | A drawn 2D scene in a window that animates |
| Maintainer | Source changes and build commands (`make`, `g++`) | Executables and, for the prototype, a PPM frame on `--dump` |

The programs exchange no business data. Their only output is a PPM image file, and only when the
prototype runs with `--dump`.

## Technical context

| Partner | Interface | Protocol / format | Channel |
|---------|-----------|-------------------|---------|
| User | Keys and window | GLUT keyboard and reshape callbacks | Window system |
| GLUT library | Window creation, input callbacks, timer and buffer swap | GLUT API | In-process |
| OpenGL driver | Drawing calls | OpenGL API (immediate mode) | In-process |
| Local file system | Optional frame, written by `--dump` (Background only) | Binary P6 PPM | File path given on the command line |
| Standard output | Start-up messages and the dump confirmation | Plain text (`printf`) | Terminal |

There are no network, database or other external service interfaces. No environment variable
is read.

## Diagram

[C4 Level 1: System Context](../03-c4-model/01-system-context.md) shows the same boundary as a
diagram. [C4 Level 2: Container](../03-c4-model/02-container.md) shows the two programs and the
image file inside it.

## Scope

- **Inside the system:** the two programs, their source files, their build files and their
  READMEs.
- **Outside the system:** the OpenGL and GLUT libraries, the operating system's window manager,
  and the image viewer a learner may use to open a dumped PPM file.

**Evidence:** `Background/game.cpp`, `Running version/desert_scene.cpp`, `Running version/player.cpp`,
`Background/code.md`, `Background/README.md`
