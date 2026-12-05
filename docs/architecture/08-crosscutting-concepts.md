# 8. Crosscutting concepts

## Input handling

Both programs use one GLUT keyboard callback.

| Key | Background | Running version |
|---|---|---|
| ESC | Quit | Quit |
| SPACE | Pause or resume | Not bound (the jump call is commented out) |
| P | Pause or resume | Pause or resume |
| R | Reset scroll position and speed | Reset time to zero |

## Timing

- Background: `update` measures real elapsed time with `glutGet(GLUT_ELAPSED_TIME)`. The scroll speed is the same at any frame rate.
- Running version: `tick` adds a fixed 0.016 seconds on each timer call. The animation speed depends on how often the timer fires.

## Rendering

- Shapes are built from quads, triangle fans and strips, all in immediate mode.
- Background draws clouds as opaque fills, not alpha-blended, to avoid visible seams where lobes overlap. `Background/code.md` documents this.
- `hash01` in `Background/game.cpp` gives the same jitter for the same input on every frame, so output is repeatable. The file does not use `rand`.
- Each frame sets the projection again in `display` (Background) or in `reshape` and `init` (Running version).

## Error handling

- Background: `writePPM` returns without a message if memory allocation or opening the output file fails. Nothing else checks for errors.
- Running version: no error handling. The code has no file or network access that could fail.

## Logging and output

- Start-up text goes to standard output with `printf`. Background also prints the dump file name and size.
- No log files and no logging library.

## Validation

- Background: `main` scans the command-line arguments. `--scroll` takes its value with `atof`, with no range check. The `--dump` path is not checked.
- Running version: no command-line options.

## Persistence

Not applicable: the programs keep no state between runs. The only file they write is the optional PPM image.

## Security and privacy

Not applicable: no network access, no user accounts, no stored personal data and no secrets.

## Internationalisation

Not applicable: all text is English, in the window titles and `printf` messages.

## Code organisation

- Background: one file. Helpers are `static` where they are used only inside the file.
- Running version: scene and player are split. `Running version/player.h` has an include guard. `PLAYER_DEMO` selects a separate preview `main`.
- Shared names such as `drawRect` appear in more than one file. Some are `static` and some are not, so the linker does not see a clash today.
