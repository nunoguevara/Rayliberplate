# AGENTS.md

## Common Guidelines
- Atomic commit is a must, one small-to-medium change at a time.

## Documentation Guidelines
Keep documentation accurate to the current implementation, not an idealized or intended API.

### Ground Rules
- Docs must match the code. Never silently "correct" docs to match assumptions about what the code should do.
- For documentation-only tasks, do not modify source code, build files, tests, or CI workflows. Flag mismatches in the docs or your response instead.
- Do not edit tracked generated headers: `include/rayliberplate.h.gch`, `include/rayliberplate.h.pch`.
- Do not commit build directories or artifacts. `/build/` and `tests/a.out` are gitignored.
- Never invent functions, parameters, return values, guarantees, platform support, tests, or installation behavior. Omit details not visible in the repository or mark them unverified.
- Preserve README structure and tone unless the task asks for a restructure.

### Documentation Roles and Source of Truth
- **`DOCS.md` is the current main documentation for API contracts**: status codes, functions, validation behavior, and the usage example. `README.md` covers installation/build/usage and links to `DOCS.md`.
- When sources disagree, use this priority order:
  1. **Public API and behavior:** `include/rayliberplate.h` is authoritative for names, parameter types/order, and return types. `src/*.c` is authoritative for validation rules, side effects, and return codes.
  2. **Build/install/package:** `CMakeLists.txt`, `cmake/RayliberplateConfig.cmake.in`, `tests/consumer/CMakeLists.txt`.
  3. **CI:** `.github/workflows/build-test.yml`.
  4. **Diagnostic test:** `tests/consumer/test.c`.
  5. **README.md and examples:** often stale or incomplete; not authoritative.
  6. **`tests/demo.cpp`:** not built by CMake or CI and contains an invalid/stale API call; never use it as API reference.
- Before editing docs, read the relevant source files and verify every signature, status code, condition, default, path, and command you intend to write.

### Project Overview
Rayliberplate is a small C library wrapping raylib window setup (relative sizing and centering). All five functions return `RayPlateStatus`.

| File | Role |
| --- | --- |
| `include/rayliberplate.h` | Single public header: defines `RayPlateStatus` and five functions inside `extern "C"` guards. Includes `<stddef.h>` before its include guard. Does not include raylib headers; the public API uses only `double`, `const char *`, and `RayPlateStatus`. |
| `src/window_init.c` | Implements `InitRelativeWindowPercentage`, `InitRelativeWindowDivisor`. |
| `src/window_pos.c` | Implements `SetWindowPosCenter`. |
| `src/window_size.c` | Implements `SetWindowSizePercentage`, `SetWindowSizeDivisor`. |
| `CMakeLists.txt`, `cmake/RayliberplateConfig.cmake.in` | Build, install, and CMake package export. |
| `tests/consumer/` | Consumer CMake project and C diagnostic test built in CI. |
| `tests/demo.cpp` | Example/demo source; not part of the CMake build. |
| `.github/workflows/build-test.yml` | CI workflow. |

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

Documentation must reflect:
- All five functions return `RayPlateStatus`; status values are `0`, `-1`, `-2`, `-3`. Explain each code in context; do not collapse them into a generic failure code.
- The header declares `RayPlateStatus SetWindowPosCenter();` (empty parameter list); the implementation defines `SetWindowPosCenter(void)`. Do not substitute the old bare `SetWindowPosCenter(void);` notation or omit return types. Keep exact parameter order and types.
- Percentage functions use `monitorWidth * (pct / 100.0)` and `monitorHeight * (pct / 100.0)`. Divisor functions use `monitorWidth / div_covx` and `monitorHeight / div_covy`.
- Computed dimensions are checked for finiteness, `<= INT_MAX`, and `>= 1`; casting to `int` truncates toward zero. Positions are checked for finiteness and `INT_MIN..INT_MAX` before casting.
- `tests/consumer/test.c` includes a successful `InitRelativeWindowPercentage(10, 10, "Test")` assertion expecting `RAY_PLATE_OK` in its environment; do not infer exact pixel guarantees or universal results from this diagnostic test.

#### Per-Function Validation and Side Effects
- **`InitRelativeWindowPercentage`**: returns `RAY_PLATE_INVALID_ARGUMENT` if `title == NULL`, either percentage is non-finite, or either is `<= 0` (argument validation happens before the already-ready check). Returns `RAY_PLATE_INIT_FAILURE` if `IsWindowReady()` is already true or `InitWindow(1, 1, title)` leaves the window not ready. If the current monitor is invalid (`monitor < 0` or `monitor >= GetMonitorCount()`) or computed dimensions fail validation, calls `CloseWindow()` and returns `RAY_PLATE_INVALID_STATE`. On success calls `SetWindowSize((int)windowWidth, (int)windowHeight)` and returns `RAY_PLATE_OK`.
- **`InitRelativeWindowDivisor`**: same structure, return codes, and close-on-post-init-failure behavior. Rejects `title == NULL`, non-finite divisors, and divisors `<= 0` with `RAY_PLATE_INVALID_ARGUMENT`. It does **not** require divisors `>= 1`; positive fractional divisors are accepted if resulting dimensions pass checks. Document the rule as `> 0`.
- **`SetWindowSizePercentage`**: requires an initialized window; if `!IsWindowReady()`, returns `RAY_PLATE_INVALID_STATE` before validating arguments. Rejects non-finite or `<= 0` percentages with `RAY_PLATE_INVALID_ARGUMENT`. Returns `RAY_PLATE_INVALID_STATE` for an invalid current monitor or invalid computed dimensions. Calls `SetWindowSize` and returns `RAY_PLATE_OK`. Never closes the window on failure.
- **`SetWindowSizeDivisor`**: requires an initialized window (`RAY_PLATE_INVALID_STATE` if not ready). Rejects `div_covx < 1 || div_covy < 1` first, then non-finite divisors, with `RAY_PLATE_INVALID_ARGUMENT`. This differs from `InitRelativeWindowDivisor`, which only requires divisors `> 0`; keep the asymmetry explicit. Returns `RAY_PLATE_INVALID_STATE` for an invalid monitor or invalid dimensions. Caveat: the minimum-size guard is `if (windowWidth < 1 || windowWidth < 1)` (width checked twice, height not checked); document implemented behavior and do not claim height is explicitly validated by that guard. Calls `SetWindowSize` and returns `RAY_PLATE_OK`; never closes the window.
- **`SetWindowPosCenter`**: requires an initialized window (`RAY_PLATE_INVALID_STATE` if not ready). Returns `RAY_PLATE_INVALID_STATE` for an invalid monitor, non-positive monitor dimensions, or non-positive window dimensions. Computes `x = GetMonitorPosition(monitor).x + (monitorWidth - windowWidth) / 2.0` and `y = GetMonitorPosition(monitor).y + (monitorHeight - windowHeight) / 2.0`; rejects non-finite or out-of-`INT_MIN..INT_MAX` coordinates with `RAY_PLATE_INVALID_STATE`. Calls `SetWindowPosition` and returns `RAY_PLATE_OK`. Centers relative to the current monitor, not the global desktop.

### Build, Install, and Packaging Facts
- Requires **CMake >= 3.22** and raylib discoverable via `find_package(raylib CONFIG REQUIRED)`. Project version `0.1.0`; language C with required C99; position-independent code enabled.
- Library target `rayliberplate`, alias/imported target `Rayliberplate::rayliberplate`; sources are `src/window_init.c`, `src/window_pos.c`, `src/window_size.c`. Links raylib `PRIVATE`; public include directory is exported. Consumer test uses C11, builds executable `consumer` from `test.c`, links `raylib` and `Rayliberplate::rayliberplate`, and installs to `bin`.
- Installs library to `${CMAKE_INSTALL_LIBDIR}` (runtime to `${CMAKE_INSTALL_BINDIR}`, archive to `${CMAKE_INSTALL_LIBDIR}`), header to `${CMAKE_INSTALL_INCLUDEDIR}`, and CMake package files under `${CMAKE_INSTALL_LIBDIR}/cmake/Rayliberplate`: `RayliberplateTargets.cmake`, `RayliberplateConfig.cmake` (includes the targets file), `RayliberplateConfigVersion.cmake` (`SameMajorVersion`).
- Configure/build/install (Linux, as used by CI):
```sh
cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Debug \
  -DBUILD_SHARED_LIBS=ON \
  -DCMAKE_PREFIX_PATH="$HOME/dist" \
  -DCMAKE_INSTALL_PREFIX="$HOME/dist"
cmake --build build
cmake --install build
```
- Consumer test (from `tests/consumer`):
```sh
cmake -S . -B consumer-build \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_PREFIX_PATH="$HOME/dist" \
  -DCMAKE_INSTALL_PREFIX="$HOME/dist"
cmake --build consumer-build
cmake --install consumer-build
```
- Manual compile example links `-lrayliberplate -lraylib`; keep that link order and note the install prefix (`/usr/local` is only an example).

### CI Behavior
- `.github/workflows/build-test.yml` runs on push and pull requests with matrix: `ubuntu-latest` + `gcc`, `ubuntu-latest` + `clang`, `macos-latest` + `clang`.
- On Linux installs compiler plus X11/Xrandr/Xi/Xinerama/Xcursor, OpenGL/Mesa, and ALSA development packages.
- Clones raylib branch `6.0` shallowly and builds/installs it as a shared library into `$HOME/dist`. This is CI's chosen raylib version, not a CMake minimum or documented hard requirement.
- Builds/installs Rayliberplate as `Debug` shared into `$HOME/dist`, then builds/installs the consumer test. Linux runs `/home/runner/dist/bin/consumer` under `xvfb` with `LD_LIBRARY_PATH` set. macOS builds/installs only; do not claim macOS runtime testing. The commented-out `build-mac` job is inactive.
- `tests/consumer/test.c` is a small diagnostic test, not comprehensive coverage.

### Known Documentation Traps
- `DOCS.md` is the main API contract document and is linked from README's Documentation section. Keep `DOCS.md` authoritative and consistent with the header/source; keep README's install/build content accurate without duplicating API contracts.
- `tests/demo.cpp` calls `InitRelativeWindowDivisor("Demo", 1, 2)`, which does not match the declared parameter order/types and is not built; never copy it.
- The library has only the five functions in the header; do not document additional wrappers.
- Keep the `SetWindowSizeDivisor` (`>= 1`) vs `InitRelativeWindowDivisor` (`> 0`) asymmetry and the duplicated-width guard caveat accurate.
- License is Apache License 2.0.

### Documentation-Editing Checklist
1. Read `include/rayliberplate.h` and relevant `src/*.c`.
2. Read relevant CMake/CI/test files for any build, install, or testing claim.
3. Verify every signature, status code, validation rule, side effect, path, and command.
4. Prefer observed behavior wording over vague guarantees and avoid unverified platform, performance, or version claims.
5. Describe code as implemented; flag apparent code bugs instead of altering code unless asked.
6. Ensure examples compile against the actual header and mention `RayPlateStatus` where return behavior matters.
7. For documentation-only tasks, confirm with `git diff --stat`/`git diff` that only the requested doc file(s) changed.
