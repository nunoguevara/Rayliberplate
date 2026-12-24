# Rayliberplate API

This document describes the public API contract for Rayliberplate. For installation and build instructions, see [README.md](README.md).

## Available functions
All functions return a `RayPlateStatus` value declared in `include/rayliberplate.h`:

```c
typedef enum RayPlateStatus {
  RAY_PLATE_OK = 0,
  RAY_PLATE_INIT_FAILURE = -1,
  RAY_PLATE_INVALID_ARGUMENT = -2,
  RAY_PLATE_INVALID_STATE = -3
} RayPlateStatus;
```

- `RAY_PLATE_OK`: the operation succeeded.
- `RAY_PLATE_INIT_FAILURE`: window initialization failed, or a window was already initialized before calling an `InitRelativeWindow*` function.
- `RAY_PLATE_INVALID_ARGUMENT`: an argument was rejected, such as a `NULL` title, a non-finite value, or a value outside the allowed range.
- `RAY_PLATE_INVALID_STATE`: the window is not ready when required, the current monitor is invalid, or the computed window dimensions/position are invalid or out of integer range.

When computed dimensions or positions pass validation, they are cast to `int`, truncating any fractional part toward zero.

### `RayPlateStatus SetWindowPosCenter();`
Centers the current window on its current monitor, relative to that monitor's position and dimensions:
- `x = monitorPosition.x + (monitorWidth - windowWidth) / 2.0`
- `y = monitorPosition.y + (monitorHeight - windowHeight) / 2.0`

Requires an initialized window:
- Returns `RAY_PLATE_INVALID_STATE` if no window is ready.
- Returns `RAY_PLATE_INVALID_STATE` if the current monitor is invalid, the monitor dimensions or window dimensions are not positive, or the computed position is non-finite or outside the `int` range (`INT_MIN` to `INT_MAX`).
- Calls `SetWindowPosition` and returns `RAY_PLATE_OK` on success.
- Does not close the window on failure.

### `RayPlateStatus InitRelativeWindowPercentage(double pct_covx, double pct_covy, const char *title);`
Initializes a window using percentages of the current monitor's dimensions:
- Width: `monitorWidth * (pct_covx / 100.0)`
- Height: `monitorHeight * (pct_covy / 100.0)`

E.g.:
```c
RayPlateStatus status = InitRelativeWindowPercentage(75, 50, "My Game");
```
Initializes a window titled `"My Game"` with 75% of the current monitor's width and 50% of its height.

Validation and behavior:
- Returns `RAY_PLATE_INVALID_ARGUMENT` if `title` is `NULL`, either percentage is non-finite, or either percentage is `<= 0`. Argument validation happens before checking whether a window is already ready.
- Returns `RAY_PLATE_INIT_FAILURE` if a window is already ready or if `InitWindow(1, 1, title)` fails to produce a ready window.
- Returns `RAY_PLATE_INVALID_STATE` if the current monitor is invalid, or the computed width/height is non-finite, exceeds `INT_MAX`, or is less than 1. If this happens after `InitWindow` created the window, it calls `CloseWindow` before returning.
- Calls `SetWindowSize` and returns `RAY_PLATE_OK` on success.

### `RayPlateStatus InitRelativeWindowDivisor(double div_covx, double div_covy, const char *title);`
Initializes a window using divisors of the current monitor's dimensions:
- Width: `monitorWidth / div_covx`
- Height: `monitorHeight / div_covy`

E.g.:
```c
RayPlateStatus status = InitRelativeWindowDivisor(1, 2, "My Game");
```
Initializes a window titled `"My Game"` with the monitor's width divided by 1 and the monitor's height divided by 2.

Validation and behavior:
- Returns `RAY_PLATE_INVALID_ARGUMENT` if `title` is `NULL`, either divisor is non-finite, or either divisor is `<= 0`. Positive fractional divisors (for example `0.5`) are allowed if the resulting dimensions are valid. Argument validation happens before checking whether a window is already ready.
- Returns `RAY_PLATE_INIT_FAILURE` if a window is already ready or if `InitWindow(1, 1, title)` fails to produce a ready window.
- Returns `RAY_PLATE_INVALID_STATE` if the current monitor is invalid, or the computed width/height is non-finite, exceeds `INT_MAX`, or is less than 1. If this happens after `InitWindow` created the window, it calls `CloseWindow` before returning.
- Calls `SetWindowSize` and returns `RAY_PLATE_OK` on success.

### `RayPlateStatus SetWindowSizePercentage(double pct_covx, double pct_covy);`
Sets the current window's size using percentages of the current monitor's dimensions. Requires an initialized window first.

E.g.:
```c
RayPlateStatus status = SetWindowSizePercentage(75, 50);
```
Sets the window width to 75% of the monitor's width and the height to 50% of the monitor's height.

Validation and behavior:
- Returns `RAY_PLATE_INVALID_STATE` if no window is ready, before validating the arguments.
- Returns `RAY_PLATE_INVALID_ARGUMENT` if either percentage is non-finite or `<= 0`.
- Returns `RAY_PLATE_INVALID_STATE` if the current monitor is invalid, or the computed width/height is non-finite, exceeds `INT_MAX`, or is less than 1.
- Does not close the window on failure.
- Calls `SetWindowSize` and returns `RAY_PLATE_OK` on success.

### `RayPlateStatus SetWindowSizeDivisor(double div_covx, double div_covy);`
Sets the current window's size using divisors of the current monitor's dimensions. Requires an initialized window first.

E.g.:
```c
RayPlateStatus status = SetWindowSizeDivisor(1, 2);
```
Sets the window width to the monitor's width divided by 1 and the window height to the monitor's height divided by 2.

Validation and behavior:
- Returns `RAY_PLATE_INVALID_STATE` if no window is ready.
- Returns `RAY_PLATE_INVALID_ARGUMENT` if either divisor is less than 1 or non-finite. Unlike `InitRelativeWindowDivisor`, divisors must be at least 1 here.
- Returns `RAY_PLATE_INVALID_STATE` if the current monitor is invalid, or the computed dimensions are non-finite or exceed `INT_MAX`.
- Implementation caveat: the minimum-size guard is `if (windowWidth < 1 || windowWidth < 1)`, so it checks the computed width twice and does not explicitly check the computed height; a height below 1 is therefore not rejected by this guard.
- Does not close the window on failure.
- Calls `SetWindowSize` and returns `RAY_PLATE_OK` on success.

### Example
```c
#include "rayliberplate.h"
#include "raylib.h"

int main(void) {
  if (InitRelativeWindowPercentage(75, 50, "My Game") != RAY_PLATE_OK) {
    return 1;
  }

  if (SetWindowPosCenter() != RAY_PLATE_OK) {
    CloseWindow();
    return 1;
  }

  while (!WindowShouldClose()) {
    BeginDrawing();
    ClearBackground(RAYWHITE);
    EndDrawing();
  }

  CloseWindow();
  return 0;
}
```
