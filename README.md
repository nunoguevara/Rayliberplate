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

## Documentation
See [DOCS.md](DOCS.md) for the API contract, including `RayPlateStatus` return codes, available functions, validation behavior, and a usage example.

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
