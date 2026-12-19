# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

UzRail Interactive Simulator (GitHub: `newuu-se/uzrail-interactive-simulator`, formerly `newuu-se/UzRailSim-Interactive` and `newuu-se/NeTrainSim`) is a GPLv3 fork of [VTTI-CSM/NeTrainSim](https://github.com/VTTI-CSM/NeTrainSim), forked from NeTrainSim 0.1.4. It adds an interactive mode so that an RL agent can drive a train one time step at a time. Other repositories use it as their simulation environment; `newuu-se/erl-inference-server` is one of them.

Internal names stay `NeTrainSim` for compatibility: the CMake project, the targets, the `NeTrainSim` binary and the `netrainsim-linux-*.tar.gz` release assets. Do not rename them. Consumers depend on the asset names and the `bin/` + `lib/` layout.

## Build and run

Always pass `-DCMAKE_BUILD_TYPE=Release` and turn off the inherited components:
- `BUILD_GUI`, `BUILD_SERVER` and `BUILD_INSTALLER` default to ON and need KDReports, Container and rabbitmq-c.
- The build type defaults to Debug, which adds a `d` suffix to the outputs (`NeTrainSimd`, `libNeTrainSimCored`).

```shell
# Linux: apt-get install cmake g++ qt6-base-dev     macOS: brew install cmake qt, add -DCMAKE_PREFIX_PATH="$(brew --prefix qt)"
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBUILD_GUI=OFF -DBUILD_SERVER=OFF -DBUILD_INSTALLER=OFF
cmake --build build -j8          # binary: build/src/NeTrainSimConsole/NeTrainSim
```

Run the sample project. The `-o` folder must already exist; otherwise the program prints "export directory is not valid!" and exits 1.

```shell
d=src/data/sampleProject; mkdir -p out
build/src/NeTrainSimConsole/NeTrainSim -n $d/nodesFile.dat -l $d/linksFile.dat -t $d/dieselTrain.dat -o "$PWD/out"      # batch
printf '{"target_frac": 0.7}\n{"coast": true}\n' | build/src/NeTrainSimConsole/NeTrainSim -I -n $d/nodesFile.dat -l $d/linksFile.dat -t $d/dieselTrain.dat -o "$PWD/out"   # interactive
```

There is no unit test suite and no linter. The only automated test is the CI smoke test in `.github/workflows/build.yml`:
- It builds on Ubuntu 24.04 (amd64 and arm64).
- It packages the build with `cmake --install` (RPATH `$ORIGIN/../lib`).
- It runs the sample project from the package and checks that a `trainSummary_*.txt` is written.

Reproduce it locally in an `ubuntu:24.04` container when packaging or linking changes.

## Branches and releases

- `main` and `develop` are protected by a ruleset: changes only through pull requests, the `ci` check must pass, and force-pushes and deletion are blocked.
- Work on a branch off `develop` and open the pull request into `develop`.
- Only `develop` may open a pull request into `main`; the `ci` job fails otherwise.
- Every push to `main` runs `.github/workflows/release.yml`. It publishes a release tagged `v<NeTrainSim_VERSION>-build.<run number>` and marks it latest. The version comes from `NeTrainSim_VERSION` in the root `CMakeLists.txt`.

## Architecture

- **`src/NeTrainSim/` → `NeTrainSimCore` shared library.** All simulation logic lives here.
  - `Simulator` (`simulator.cpp`) advances all trains one time step in `runOneTimeStep()`. For each train it gathers the grades, curvatures and speed limits of the links the train spans, computes the speed cap, and resolves conflicts and signals.
  - `network/` holds nodes, links and signals. `readwritenetwork` parses the `.dat` network files.
  - `traindefinition/` defines `Train`, which is made of `Locomotive` and `Car` objects that hold the resistance, traction and energy models (`energyconsumption`, `battery`, `tank`).
  - `SimulatorAPI` is a singleton with static `ContinuousMode` and `InteractiveMode` facades. Note that `SimulatorAPI::InteractiveMode` is upstream's API and is unrelated to this fork's `-I` mode.
- **`src/NeTrainSimConsole/main.cpp` → the `NeTrainSim` CLI.** This fork's interactive mode is implemented here, not in the core:
  - `runInteractive` loops: read one JSON command from stdin, `applyInteractiveCommand`, `sim->runOneTimeStep()`, `writeInteractiveState`.
  - `writeInteractiveState` writes one `NTS_JSON {...}` line for the first train.
  - The `NTS_JSON` fields and the command format are a contract with the RL repositories. When you change them, update the tables in the README's "Interactive mode" section, and keep existing fields stable unless the consumers are updated too.
- **RL control hooks in the core.**
  - The console sets `Train::rlSpeedControl`, `rlCoast`, `rlTargetSpeed` and `rlTargetFraction`.
  - `Simulator` (search `rlSpeedControl` in `simulator.cpp`) lowers the speed cap toward the target. The cap drops by at most the service deceleration per step, and the simulator reports `rlSpeedLimit` and `rlAppliedCap` back.
  - `Train` (`train.cpp`) clamps acceleration to the traction bound under RL control and handles coasting.
  - The agent never sets the notch directly; the simulator picks it.
- **Resistance (changed from upstream).** `Car::getResistance` and `Locomotive::getResistance` use the Grebenyuk (1987) rolling and air resistance, plus grade resistance and 1520 mm gauge curve resistance (700/R, computed as `7 * curvature`).
- **Inherited and untested here:** `NeTrainSimGUI`, `NeTrainSimServer`, `NeTrainSimRabbitMQConfig` and `NeTrainSimInstaller`. The Doxygen output in `docs/html` is also upstream's. Do not spend effort on these unless asked.

## Crediting the original NeTrainSim

This is a modified version of GPLv3 software. Every change must keep the original attribution and make the modifications visible:

- **Keep upstream notices.** Never remove or rewrite:
  - the original author headers and `@author` tags in source files (for example "Created by Ahmed Aredah"),
  - `LICENSE`,
  - the `NETRAINSIM_VENDOR` copyright string in the root `CMakeLists.txt` and the startup banner that prints it,
  - `CITATION.cff`, which cites the NeTrainSim paper on purpose.
- **Record user-visible differences in the README.** Add new behavior, models or interfaces that differ from upstream to the README's "What is different from NeTrainSim" list. Together with the note at the top of the README, this is the GPLv3 §5(a) notice of modification, so keep the "modified since October 2026" note accurate.
- **Mark changes inside upstream files.** When you change upstream code, leave a short comment at the change that says what this fork changed and why, as the existing RL and curve-resistance comments do. Do not reword surrounding upstream comments as if they were the fork's own.
- **New files** written for this fork may carry their own header. Do not copy upstream headers that name the original authors as the authors of new code.
- **Code taken from upstream.** When you bring code from VTTI-CSM/NeTrainSim (for example, cherry-picking a later upstream fix), name the upstream commit or file URL in the commit message and the PR description.
- **Branding.** Do not present this project as NeTrainSim or as a VTTI product in user-facing text (README, release notes, repository description). Refer to it as UzRail Interactive Simulator, "based on NeTrainSim". For research citations, point to the NeTrainSim paper (Aredah, Fadhloun & Rakha, 2024, doi:10.1007/s40534-024-00331-x).
