
# FF Mod Menu v2.0

C++ Android project with CMake and GitHub Actions.

## Project Structure

- `.gitignore` — Git ignore configuration.
- `CMakeLists.txt` — CMake build configuration.
- `.github/workflows/build.yml` — Main build pipeline.
- `.github/workflows/release.yml` — Automated release workflow.
- `.github/workflows/lint.yml` — Pull request lint workflow.
- `README.md` — Project documentation.

## Requirements

- Git
- Clang
- CMake
- Make

## Build Locally (Termux)

```bash
pkg update
pkg install clang cmake make git -y

mkdir build
cd build
cmake ..
make -j$(nproc)
```

## GitHub Actions

Build and lint workflows are configured
inside `.github/workflows/`.

## Disclaimer

Educational project only.
Use responsibly and follow the terms of service
of the platforms where the software is used.
