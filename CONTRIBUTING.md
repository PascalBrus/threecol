# Contributing to threecol

## Building from source

```sh
cmake -B build
cmake --build build -j
ctest --test-dir build
```

The unit tests need GoogleTest. Turn them off with `-DTHREECOL_TESTS=OFF`. `-DTHREECOL_WERROR=ON` makes compiler warnings errors.

Before committing, turn on the pre-commit hook once per clone with `git config core.hooksPath .githooks`. On every commit, it checks that code names in backticks in the docs still exist, that the Settings app's Catalogue (`settings/catalogue.toml`) agrees with the registered settings, their defaults and the README's settings and Binds tables, that staged C++ lines follow `.clang-format` (fix them with `git clang-format`), that new comment lines fit 80 columns, and that no staged C++ file has two blank lines in a row. When a commit touches code, CMake files or examples, the hook builds in `build-check/` with warnings as errors, runs the unit tests, and checks `examples/*.lua` with `luac -p`. When a commit touches `settings/`, `tests/resolve_cases.json` or a source the Catalogue is checked against, it runs `pytest settings/`, which needs pytest. When a commit touches `src/core/`, `tests/core/` or `settings/gifs/`, it checks the GIFs: the GIF model against `tests/core`, each GIF against its shot and the engine, the model against the last checked core, and the 705 KB limit for the app's GIFs. `settings/gifs/build.sh` rebuilds stale GIFs; see `settings/gifs/README.md`.

To try a build on your live session, point `hl.plugin.load` at `build/threecol.so` (see [Manual install](README.md#manual-install)).

The code has two parts:

- `src/core/`: all layout behaviour, in plain C++ with no Hyprland headers. The unit tests in `tests/core/` drive it. A test fails if a Hyprland header sneaks in.
- `src/plugin/`: a thin layer that turns Hyprland callbacks into core calls and core output into Hyprland actions.

### Release checklist

For a new Hyprland release:

1. Update Hyprland and restart it.
2. Fix any build errors against the new headers, then run `cmake --build build -j && ctest --test-dir build`.
3. Load the build on the live session and check that it works.
4. If the plugin's version changed, bump it in both `CMakeLists.txt` (`project(… VERSION …)`) and `src/plugin/main.cpp` (`PLUGIN_INIT`'s return value).
5. Commit and push.
6. Add a `commit_pins` entry to `hyprpm.toml`: `["<Hyprland commit>", "<threecol commit>"]`, with a comment naming the Hyprland version. The Hyprland commit is the full hash from `hyprctl version`. The threecol commit is the one from step 5. A commit can't pin itself, so the pin is a commit of its own. The pinned commit must contain `settings/install.sh` with `--if-installed`: hyprpm runs HEAD's build steps in the pinned tree, so without it the Settings app isn't refreshed on that Hyprland.
7. Push again, then check that `hyprpm update` on a clean machine builds and loads it.
