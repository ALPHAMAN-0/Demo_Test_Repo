# 8. Crosscutting concepts

The purpose of this section is to describe the concerns that run through both programs: input,
timing, rendering, errors, validation and output.

## Input handling

Both programs use one GLUT keyboard callback.

| Key | Background Prototype | Desert Scene | Player preview (`PLAYER_DEMO`) |
|-----|----------------------|--------------|--------------------------------|
| ESC | Quit | Quit | Quit |
| SPACE | Pause or resume | Not bound (the jump call is commented out) | Jump |
| P | Pause or resume | Pause or resume | Pause or resume |
| R | Reset scroll position and speed | Reset time to zero | Reset the ground scroll |
| + and - | Not bound | Not bound | Faster or slower run, from 2 to 20 radians per second |

## Timing

- Background Prototype: `update` measures real elapsed time with `glutGet(GLUT_ELAPSED_TIME)`. The
  scroll speed is the same at any frame rate.
- Desert Scene: `tick` adds a fixed 0.016 seconds on each timer call. The animation speed depends
  on how often the timer fires.
- Both use a 16 ms timer interval.

## Rendering

- Shapes are built from quads, triangle fans and strips, all in immediate mode.
- The Background Prototype draws the cloud masses as opaque fills, not alpha-blended, to avoid
  visible seams where lobes overlap. `Background/code.md` documents this.
- `hash01` in `Background/game.cpp` gives the same jitter for the same input on every frame, so
  output is repeatable. The file does not use `rand`.
- Each frame of the Background Prototype sets the projection again in `display`. The desert scene
  sets it once in `init` and again in `reshape`.

## Error handling

- Background Prototype: `writePPM` returns without a message if the memory allocation or the file
  open fails. Nothing else checks for errors.
- Desert Scene: no error handling. The code has no file or network access that could fail.

## Logging and output

- Start-up text goes to standard output with `printf`. The prototype also prints the dump file
  name and size.
- No log files and no logging library.

## Validation

- Background Prototype: `main` scans the command-line arguments. `--scroll` takes its value with
  `atof`, with no range check. The `--dump` path is not checked.
- Desert Scene: no command-line options.

## Persistence

Not applicable: the programs keep no state between runs. The only file they write is the optional
PPM image.

## Security and privacy

Not applicable: no network access, no user accounts, no stored personal data and no secrets.
A check of the tracked text files found no keys, tokens or e-mail addresses.

## Internationalisation

Not applicable: all text is English, in the window titles and `printf` messages.

## Code organisation

- Background Prototype: one file. Helpers are `static` where they are used only inside the file.
- Desert Scene: the scene and the player are split. `Running version/player.h` has an include
  guard. `PLAYER_DEMO` selects a separate preview `main`.
- Shared names such as `drawRect` appear in more than one file. Some are `static` and some are not,
  so the linker does not see a clash today.

**Evidence:** `Background/game.cpp`, `Running version/desert_scene.cpp`, `Running version/player.cpp`,
`Running version/player.h`, `Background/code.md`
