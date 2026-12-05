# 3. Context and scope

## Business context

A learner or reader runs a program to see a 2D scene drawn with OpenGL. The programs exchange no business data. The only output is a PPM image file, and only when the prototype is run with `--dump`.

## Technical context

| Partner | Interface |
|---|---|
| User | Keyboard keys (ESC, SPACE, P, R) and the window |
| GLUT library | Window creation, input callbacks, timer and buffer swap |
| OpenGL driver | Drawing calls |
| Local file system | Optional PPM file written by `--dump` (Background only) |
| Standard output | Start-up messages and the dump confirmation |

There are no network, database or other external service interfaces.

## Context diagram

```mermaid
flowchart LR
  User["User"] -- "keyboard and window" --> Prog["Demo program"]
  Prog -- "OpenGL drawing calls" --> GL["OpenGL driver"]
  Prog -- "window, input and timer calls" --> GLUT["GLUT library"]
  Prog -- "PPM file on --dump" --> File["Local PPM file"]
```
