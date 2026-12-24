# AGENTS.md

## Common Guidelines
- Atomic commit, one change at a time.

## Documentation Guidelines
This file guides agents that maintain documentation for **Rayliberplate**. Its purpose is to keep documentation accurate to the codebase, not to describe an idealized or intended API.

### Scope and Ground Rules

- Documentation changes must match the current implementation. Do not silently "correct" documentation to match an assumption about what the code should do.
- Do not modify source code, build files, tests, or CI workflows when the task is documentation-only. If a doc/code mismatch is found, document the current behavior and, when useful, flag the mismatch explicitly in the documentation or in your response.
- Do not edit tracked generated/precompiled-header files: `include/rayliberplate.h.gch`, `include/rayliberplate.h.pch`.
- Do not commit build directories or build artifacts. `/build/` and `/tests/a.out` are gitignored.
- Preserve the existing README structure and tone unless the task asks for a restructure. Correct factual errors and omissions precisely.
- Never invent functions, parameters, return values, guarantees, platform support, tests, or installation behavior. If a detail is not visible in the repository, omit it or mark it as unverified.

### Source-of-truth Order

When sources disagree, use this priority order:

1. **Public API and behavior:** `include/rayliberplate.h` and `src/*.c`
   - The header is authoritative for names, parameter types/order, and return types.
   - The `src/*.c` files are authoritative for validation rules, side effects, and return codes.
2. **Build/install/package behavior:** `CMakeLists.txt`, `cmake/RayliberplateConfig.cmake.in`, and `tests/consumer/CMakeLists.txt`
3. **CI behavior:** `.github/workflows/build-test.yml`
4. **Diagnostic/integration test:** `tests/consumer/test.c`
5. **README.md and examples:** often describe intent but are stale or incomplete; do not treat them as authoritative.
6. **`tests/demo.cpp`:** not built by CMake or CI and contains an invalid/stale API call; do not use it as API reference.

Before editing any documentation, read the relevant source file(s) and verify every signature, return code, condition, default, path, and command you plan to write.

### Project Overview and Architecture

Rayliberplate is a small C library that wraps common raylib window setup operations (relative sizing and centering). All functions return `RayPlateStatus`.

| File | Role |
| --- | --- |
| `include/rayliberplate.h` | Single public header. Defines `RayPlateStatus` and the five public functions inside `extern "C"` guards for C++ compatibility. |
| `src/window_init.c` | Implements `InitRelativeWindowPercentage` and `InitRelativeWindowDivisor`. |
| `src/window_pos.c` | Implements `SetWindowPosCenter`. |
| `src/window_size.c` | Implements `SetWindowSizePercentage` and `SetWindowSizeDivisor`. |
| `CMakeLists.txt` | Builds/installs the `rayliberplate` library and CMake package export. |
| `cmake/RayliberplateConfig.cmake.in` | Package config template; includes `RayliberplateTargets.cmake`. |
| `tests/consumer/` | Consumer CMake project and C diagnostic test built in CI. |
| `tests/demo.cpp` | Example/demo source; not part of the CMake build. |
| `.github/workflows/build-test.yml` | CI workflow. |

The header includes `<stddef.h>` before its include guard and declares the C++ linkage guard around the API. The header does not include raylib headers; consumers need raylib types/includes themselves only if their own code uses raylib (the library's public API uses only `double`, `const char *`, and `RayPlateStatus`).

### Public API and Status Contract

Exact declarations from `include/rayliberplate.h`:

```c
typedef enum RayPlateStatus {
  RAY_PLATE_OK = 0,
  RAY_PLATE_INIT_FAILURE = -1,
  RAY_PLATE_INVALID_ARGUMENT = -2,
  RAY_PLATE_INVALID_STATE = -3
} RayPlateStatus;

RayPlateStatus SetWindowPosCenter();
RayPlateStatus InitRelativeWindowPercentage(
  double pct_covx,
  double pct_covy,
  const char *title
);
RayPlateStatus InitRelativeWindowDivisor(
  double div_covx,
  double div_covy,
  const char *title
);
RayPlateStatus SetWindowSizePercentage(
  double pct_covx,
  double pct_covy
);
RayPlateStatus SetWindowSizeDivisor(
  double div_covx,
  double div_covy
);
```

Documentation must reflect these points:

- All five functions return `RayPlateStatus`.
- The header declares `RayPlateStatus SetWindowPosCenter();` (empty parameter list); the implementation defines `SetWindowPosCenter(void)`. Do not write the README's bare `SetWindowPosCenter(void);` as a substitute for the full declaration, and do not omit the return type for any function. Keep exact parameter order and types for the other functions.
- Status values are `0`, `-1`, `-2`, and `-3` as above. Document what each status means in context; do not collapse them into a generic failure code.
- Percentage functions interpret `pct_covx` as a percentage of monitor width and `pct_covy` as a percentage of monitor height (`monitorWidth * (pct / 100.0)`).
- Divisor functions compute `monitorWidth / div_covx` and `monitorHeight / div_covy`.
- Computed dimensions are checked for finiteness, `<= INT_MAX`, and `>= 1`; the final cast to `int` truncates toward zero. Position values are checked for finiteness and `INT_MIN..INT_MAX` range before being cast.
- `tests/consumer/test.c` includes a successful `InitRelativeWindowPercentage(10, 10, "Test")` assertion and expects `RAY_PLATE_OK` in its environment; do not infer exact pixel guarantees or universal results from this diagnostic test.

#### Per-function Validation and Side Effects

Use this as the precise reference when updating API documentation.

##### `InitRelativeWindowPercentage(pct_covx, pct_covy, title)`

- Returns `RAY_PLATE_INVALID_ARGUMENT` if `title == NULL`, either percentage is non-finite, or either percentage is `<= 0`.
- Returns `RAY_PLATE_INIT_FAILURE` if a window is already ready (`IsWindowReady()`) before attempting initialization.
- Calls `InitWindow(1, 1, title)`. If the window is still not ready, returns `RAY_PLATE_INIT_FAILURE`.
- Gets the current monitor. If there is no valid monitor (`monitor < 0` or `monitor >= GetMonitorCount()`), calls `CloseWindow()` and returns `RAY_PLATE_INVALID_STATE`.
- Computes target dimensions from the current monitor's width/height. If dimensions are non-finite, `> INT_MAX`, or `< 1`, calls `CloseWindow()` and returns `RAY_PLATE_INVALID_STATE`.
- Calls `SetWindowSize((int)windowWidth, (int)windowHeight)` and returns `RAY_PLATE_OK`.
- Important: validation of arguments happens before the already-ready check; post-`InitWindow` failures close the window before returning.

##### `InitRelativeWindowDivisor(div_covx, div_covy, title)`

- Same structure and return codes as `InitRelativeWindowPercentage`, but computes dimensions by division.
- Argument validation rejects `title == NULL`, non-finite divisors, and divisors `<= 0` with `RAY_PLATE_INVALID_ARGUMENT`.
- It does **not** require divisors to be `>= 1`; positive fractional divisors are accepted if the resulting dimensions pass the checks. Document the actual rule (`> 0`), not a `>= 1` rule.
- Same close-on-post-init-failure behavior (`CloseWindow()` before `RAY_PLATE_INVALID_STATE`).

##### `SetWindowSizePercentage(pct_covx, pct_covy)`

- Requires an initialized window. If `!IsWindowReady()`, returns `RAY_PLATE_INVALID_STATE` **before** validating arguments.
- Returns `RAY_PLATE_INVALID_ARGUMENT` if either percentage is non-finite or `<= 0`.
- Returns `RAY_PLATE_INVALID_STATE` if the current monitor is invalid, computed dimensions are non-finite or `> INT_MAX` or `< 1`.
- Calls `SetWindowSize((int)windowWidth, (int)windowHeight)` and returns `RAY_PLATE_OK`.
- Does not close the window on any failure.

##### `SetWindowSizeDivisor(div_covx, div_covy)`

- Requires an initialized window; if `!IsWindowReady()`, returns `RAY_PLATE_INVALID_STATE`.
- Checks `div_covx < 1 || div_covy < 1` first and returns `RAY_PLATE_INVALID_ARGUMENT`; then rejects non-finite divisors with the same status. This differs from `InitRelativeWindowDivisor`, which only requires divisors `> 0`.
- Returns `RAY_PLATE_INVALID_STATE` for an invalid current monitor or invalid computed dimensions (non-finite, `> INT_MAX`, or `< 1`).
- Caveat: the implementation's minimum-dimension guard is `if (windowWidth < 1 || windowWidth < 1)` (width checked twice; height not checked). If documenting validation in detail, describe the implemented behavior accurately and note the duplicate check if relevant; do not claim that height is explicitly validated by that guard.
- Calls `SetWindowSize((int)windowWidth, (int)windowHeight)` and returns `RAY_PLATE_OK`. Does not close the window on failure.

##### `SetWindowPosCenter()`

- Requires an initialized window; returns `RAY_PLATE_INVALID_STATE` if not ready.
- Returns `RAY_PLATE_INVALID_STATE` if the current monitor is invalid, monitor width/height are `<= 0`, or window width/height are `<= 0`.
- Computes:
  - `x = GetMonitorPosition(monitor).x + (monitorWidth - windowWidth) / 2.0`
  - `y = GetMonitorPosition(monitor).y + (monitorHeight - windowHeight) / 2.0`
- Returns `RAY_PLATE_INVALID_STATE` if either computed coordinate is non-finite or outside `INT_MIN..INT_MAX`.
- Calls `SetWindowPosition((int)windowPosX, (int)windowPosY)` and returns `RAY_PLATE_OK`.
- Centers relative to the current monitor's position and dimensions, not the global desktop.

### Build, install, and packaging facts for docs

- Requires **CMake >= 3.22** and **raylib** discoverable through CMake's config package (`find_package(raylib CONFIG REQUIRED)`).
- Project version: `0.1.0`. Language: C, standard C99 (`CMAKE_C_STANDARD 99`, required). Position-independent code is enabled.
- Library target: `rayliberplate`; imported/alias target: `Rayliberplate::rayliberplate`.
- Sources compiled into the library: `src/window_init.c`, `src/window_pos.c`, `src/window_size.c`.
- Public include directory is exported; `tests/consumer` links `raylib` and `Rayliberplate::rayliberplate`.
- Library links raylib as `PRIVATE`; the consumer test explicitly links raylib itself.
- Installation installs the library to `${CMAKE_INSTALL_LIBDIR}`, the public header to `${CMAKE_INSTALL_INCLUDEDIR}`, and the CMake package files under `${CMAKE_INSTALL_LIBDIR}/cmake/Rayliberplate` (`RayliberplateTargets.cmake`, `RayliberplateConfig.cmake`, `RayliberplateConfigVersion.cmake`).
- The generated package config includes `RayliberplateTargets.cmake`; package version compatibility is `SameMajorVersion`.
- Typical Linux configure/build/install commands (as documented and used by CI):

```sh
cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Debug \
  -DBUILD_SHARED_LIBS=ON \
  -DCMAKE_PREFIX_PATH="$HOME/dist" \
  -DCMAKE_INSTALL_PREFIX="$HOME/dist"
cmake --build build
cmake --install build
```

- Consumer test build/install (from `tests/consumer`):

```sh
cmake -S . -B consumer-build \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_PREFIX_PATH="$HOME/dist" \
  -DCMAKE_INSTALL_PREFIX="$HOME/dist"
cmake --build consumer-build
cmake --install consumer-build
```

- `tests/consumer` uses C11 and builds the executable `consumer` from `test.c`, installing it to `bin`.
- The README's manual compile example links with `-lrayliberplate -lraylib`; if updating it, keep the required link order and note the chosen install prefix (`/usr/local` is only an example).

### CI behavior to keep docs truthful

`.github/workflows/build-test.yml` runs on push and pull requests:

- Matrix: `ubuntu-latest` with `gcc`, `ubuntu-latest` with `clang`, and `macos-latest` with `clang`.
- On Linux, installs compiler, X11/Xrandr/Xi/Xinerama/Xcursor, OpenGL/Mesa, and ALSA development packages.
- Clones raylib branch `6.0` shallowly and builds it as a shared library into `$HOME/dist` before building Rayliberplate. This is CI's selected raylib version, not a CMake minimum or a documented hard requirement.
- Builds and installs Rayliberplate as a shared library with `CMAKE_BUILD_TYPE=Debug` under `$HOME/dist`.
- Builds and installs the consumer test, then runs `/home/runner/dist/bin/consumer` on Linux under `xvfb`.
- The macOS jobs build/install Rayliberplate and consumer, but the workflow has no active macOS run-test step. Do not claim macOS runtime testing is performed.
- The old commented-out `build-mac` job is not active; do not describe it as current CI.

### Known documentation mismatches and traps

Use these when auditing README.md:

- README lists bare function names with `SetWindowPosCenter(void);` notation and no return types. Actual header uses `RayPlateStatus` return types and `SetWindowPosCenter()` with an empty parameter list; other functions have exact parameter lists shown above.
- README does not mention `RayPlateStatus` or return-code handling at all. Documentation should explain that every function returns a status and should show or describe checking it.
- README does not document argument validation, finite/overflow checks, already-ready behavior, or close-on-failure behavior. Add only verified details from the implementation.
- README's `InitRelativeWindowDivisor` example uses divisor `1` and `2`; that is valid (`> 0`). Do not imply divisors must be integers or `>= 1` for init functions.
- `SetWindowSizeDivisor` requires divisors `>= 1`, while `InitRelativeWindowDivisor` only requires `> 0`. Keep this asymmetry explicit if documenting both.
- `tests/demo.cpp` calls `InitRelativeWindowDivisor("Demo", 1, 2)`, which does not match the declared parameter order/types and is not built by CMake/CI. Do not copy that call into documentation.
- `tests/consumer/test.c` is a small diagnostic test, not comprehensive test coverage. Do not claim complete edge-case coverage or universal behavior from it.
- The README claims a small QoL wrapper; keep descriptions scoped to the five actual functions. Do not document additional raylib wrappers that do not exist in this repository.
- `LICENSE` is Apache License 2.0; if referring to licensing, use that, not an inferred license.

### Documentation-editing workflow and checklist

1. Read `include/rayliberplate.h` and the relevant `src/*.c` file(s).
2. Read the relevant CMake/CI/test file for any build, install, or testing claim.
3. Compare every proposed signature, status code, validation rule, side effect, path, and command against those files.
4. Prefer wording tied to observed behavior (e.g., "returns `RAY_PLATE_INVALID_ARGUMENT` when ...") over vague guarantees.
5. Avoid adding unverified platform claims, performance promises, version requirements, or examples that would not compile against the actual header.
6. When a mismatch exists between code and existing docs, fix the docs to describe the code; if the code appears buggy, note the discrepancy rather than changing code unless explicitly instructed.
7. Ensure examples use valid argument order and types, and mention `RayPlateStatus` where return behavior matters.
8. Verify with `git diff --stat` / `git diff` that only the requested documentation file changed (for documentation-only tasks, this should be `AGENTS.md` or the requested doc file).
