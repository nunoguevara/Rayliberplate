# Rayliberplate🍽️
A convenient, minuscule, QoL-first, easy-to-use unofficial wrapper for raylib's window initialization, sizing, and centering!

![GitHub Tag](https://img.shields.io/github/v/tag/nunoguevara/Rayliberplate?style=flat-square&logo=github&logoColor=%23ffffff&label=latest-version&color=green)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/nunoguevara/Rayliberplate/build-test.yml?style=flat-square&logo=githubactions&logoColor=%23ffffff)
![GitHub License](https://img.shields.io/github/license/nunoguevara/rayliberplate?style=flat-square)

## Highlights
- Fast⚡
- Minimum boilerplate🍽️
- QoL-oriented🌱
- Very lightweight🪶
- C++ compatible🔗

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

### `RayPlateStatus SetWindowPosCenter();`
Centers the current window on its current monitor, relative to that monitor's position and dimensions.
- Requires an initialized window; returns `RAY_PLATE_INVALID_STATE` if no window is ready.
- Returns `RAY_PLATE_INVALID_STATE` if the current monitor is invalid, the monitor or window dimensions are not positive, or the computed position is non-finite or outside the `int` range.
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
- Returns `RAY_PLATE_INVALID_ARGUMENT` if `title` is `NULL`, either percentage is non-finite, or either percentage is `<= 0`.
- Returns `RAY_PLATE_INIT_FAILURE` if a window is already ready or if `InitWindow` fails to produce a ready window.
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
- Returns `RAY_PLATE_INVALID_ARGUMENT` if `title` is `NULL`, either divisor is non-finite, or either divisor is `<= 0`. Positive fractional divisors (for example `0.5`) are allowed if the resulting dimensions are valid.
- Returns `RAY_PLATE_INIT_FAILURE` if a window is already ready or if `InitWindow` fails to produce a ready window.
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
- Returns `RAY_PLATE_INVALID_STATE` if the current monitor is invalid, or the computed dimensions are non-finite, exceed `INT_MAX`, or fail the minimum-size check.
- Implementation caveat: the current minimum-size guard checks the computed width twice and does not separately check the computed height.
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

# Installation Process📂
## Dependencies
To install Rayliberplate, you need these to be installed first below:
1. Git
2. CMake 3.22 or newer
3. [raylib](https://github.com/raysan5/raylib) by [raysan5](https://github.com/raysan5), installed with a CMake config package so `find_package(raylib CONFIG REQUIRED)` works

## Linux🐧
First, you may need to clone the GitHub repository first with the provided command below:
```Shell
git clone https://github.com/nunoguevara/Rayliberplate.git
cd Rayliberplate
```

Then, you can configure Rayliberplate normally (commonly `usr/local` on Linux) with:
```Shell
cmake -S . -B build
```
If raylib is installed in a custom location, add `-DCMAKE_PREFIX_PATH=/path/to/raylib/install`. To build a shared library, add `-DBUILD_SHARED_LIBS=ON`. You can also choose the install prefix with `-DCMAKE_INSTALL_PREFIX=/path/to/prefix`.

Lastly, you can run:
```Shell
cmake --build build
cmake --install build
```
or (if you need administrative permission):
```Shell
cmake --build build
sudo cmake --install build
```
After that, you are ready to use the library and compile your code with it (don't forget to include the header or the header's directory, and link the library or directory of the library)!

E.g. (if Rayliberplate is installed under `/usr/local/`):
```Shell
cc main.c -o my_game \
  -I/usr/local/include \
  -L/usr/local/lib \
  -lrayliberplate -lraylib
```

## Using with CMake
Rayliberplate installs a CMake package exporting the target `Rayliberplate::rayliberplate`. Your consumer project can use it like this:

```CMake
find_package(raylib CONFIG REQUIRED)
find_package(Rayliberplate CONFIG REQUIRED)

target_link_libraries(my_game PRIVATE raylib Rayliberplate::rayliberplate)
```
If the package is installed in a non-standard prefix, pass `-DCMAKE_PREFIX_PATH=/path/to/prefix` when configuring your project.
