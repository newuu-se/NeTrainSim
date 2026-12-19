# UzRail Interactive Simulator

A railway simulator that an agent, such as a reinforcement learning (RL) model, drives one time step at a time: it sends a speed command on stdin and gets the train state back as JSON on stdout.

> [!NOTE]
> **This is a modified version of [NeTrainSim](https://github.com/VTTI-CSM/NeTrainSim)**, the open-source network train simulator by Ahmed Aredah, Karim Fadhloun and Hesham A. Rakha at the Virginia Tech Transportation Institute (VTTI). It was forked from NeTrainSim 0.1.4 and has been modified since October 2026 by [newuu-se](https://github.com/newuu-se). It is not maintained, reviewed or endorsed by the NeTrainSim authors or VTTI. For the original simulator, its Windows installer, documentation and support, go to [VTTI-CSM/NeTrainSim](https://github.com/VTTI-CSM/NeTrainSim).

## What is different from NeTrainSim

- **Interactive mode (`-I`)**: the simulator advances one time step for each JSON command read from stdin and writes the train state after each step (see [Interactive mode](#interactive-mode)).
- **Speed control by the agent**: a target speed, a fraction of the current speed limit, or coasting. The simulator chooses the notch that follows the target.
- **Train state for the agent**: speed, acceleration, position, distance to the next stop, grade and curvature, energy per step and cumulative, speed limits, and mean grade and lowest speed limit over the next 500, 1000 and 2000 m.
- **Train resistance**: updated Davis equation parameters and curve resistance.
- **Prebuilt console binaries**: every release has binaries for Linux (amd64 and arm64) and macOS on Apple Silicon (arm64).

The rest of the simulator (network model, train dynamics, energy consumption) comes from NeTrainSim. The GUI, RabbitMQ server and Windows installer are still in the source tree, but they are not built or tested here.

## Getting started

### Prebuilt Linux console binary

Every merge into `main` publishes a [release](https://github.com/newuu-se/uzrail-interactive-simulator/releases) with the console simulator built on Ubuntu 24.04 for amd64 and arm64. The latest one is always at:

```shell
arch=$(dpkg --print-architecture)   # amd64 or arm64
curl -fsSL "https://github.com/newuu-se/uzrail-interactive-simulator/releases/latest/download/netrainsim-linux-${arch}.tar.gz" | tar -xz -C /opt
apt-get install -y libqt6core6t64 libqt6xml6t64
/opt/netrainsim/bin/NeTrainSim --help
```

To pin a version, replace `latest/download` with `download/<tag>`, for example `download/v0.1.4-build.1`. Each release also has a `SHA256SUMS` file.

### Prebuilt macOS console binary (Apple Silicon)

Releases also have a build for Apple Silicon Macs, made on macOS 15. It uses Qt from [Homebrew](https://brew.sh):

```shell
brew install qt
mkdir -p ~/opt
curl -fsSL "https://github.com/newuu-se/uzrail-interactive-simulator/releases/latest/download/netrainsim-macos-arm64.tar.gz" | tar -xz -C ~/opt
~/opt/netrainsim/bin/NeTrainSim --help
```

The binary is not signed. Downloads with `curl` or `gh` run as they are; if you downloaded the archive in a browser, run `xattr -dr com.apple.quarantine ~/opt/netrainsim` once. Intel Macs are not supported; build from source there.

### Building from source on Linux

On Ubuntu 24.04:

```shell
sudo apt-get install -y cmake g++ qt6-base-dev
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_GUI=OFF -DBUILD_SERVER=OFF -DBUILD_INSTALLER=OFF
cmake --build build -j"$(nproc)"
```

The console simulator is `build/src/NeTrainSimConsole/NeTrainSim`.

### Building from source on macOS

1. Install CMake and Qt 6 with [Homebrew](https://brew.sh):

   ```shell
   brew install cmake qt
   ```

2. From the repository folder, configure and build:

   ```shell
   cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
     -DCMAKE_PREFIX_PATH="$(brew --prefix qt)" \
     -DBUILD_GUI=OFF -DBUILD_SERVER=OFF -DBUILD_INSTALLER=OFF
   cmake --build build -j"$(sysctl -n hw.ncpu)"
   ```

   The `Could NOT find WrapVulkanHeaders` message is a harmless Qt warning.

3. The console simulator is `build/src/NeTrainSimConsole/NeTrainSim`.

The GUI (`-DBUILD_GUI=ON`) also needs [KDReports](https://github.com/KDAB/KDReports) (Qt 6 build); point `-DKDREPORTS_DIR` at its `KDReports-qt6` CMake folder. The server (`-DBUILD_SERVER=ON`) needs the Container and rabbitmq-c libraries.

## Running

A simulation needs a nodes file, a links file and a trains file. A sample project is in [`src/data/sampleProject`](src/data/sampleProject), and the file formats are described in the [NeTrainSim manual](src/data/Manual.pdf). The output folder must already exist.

### Batch mode

Runs the whole simulation and writes a summary file to the output folder:

```shell
d=src/data/sampleProject
mkdir -p out
NeTrainSim -n $d/nodesFile.dat -l $d/linksFile.dat -t $d/dieselTrain.dat -o "$PWD/out"
```

Run `NeTrainSim --help` for all options (summary and trajectory export, time step, built-in optimization).

### Interactive mode

Add `-I`. The simulator then reads one JSON command per line from stdin, runs one time step, and writes one line that starts with `NTS_JSON ` followed by the state of the first train. It stops when all trains reach their destination or stdin closes, and then writes the summary file.

Each command has exactly one of:

| Command | Meaning |
|---|---|
| `{"target_speed_mps": 15.0}` | Follow the lower of 15 m/s and the current speed limit. |
| `{"target_frac": 0.7}` | Follow 70% of the current speed limit (0 < value ≤ 1). |
| `{"coast": true}` | No traction; the train rolls freely. |

```shell
printf '{"target_frac": 0.7}\n{"target_speed_mps": 15.0}\n{"coast": true}\n' |
  NeTrainSim -I -n $d/nodesFile.dat -l $d/linksFile.dat -t $d/dieselTrain.dat -o "$PWD/out"
```

The state fields are:

| Field | Meaning |
|---|---|
| `timestep` | Simulation time (s) |
| `speed_mps`, `acceleration_mps2` | Current speed and acceleration |
| `position_m`, `remaining_dist_m` | Distance travelled and distance left on the path |
| `next_stop_m` | Distance to the next station, or to the end of the path after the last one |
| `grade_perc`, `curvature_perc` | Grade and curvature of the current link |
| `energy_kwh` | Energy used in the last step, net of regeneration |
| `energy_consumed_kwh_cum`, `energy_regenerated_kwh_cum`, `energy_net_kwh_cum` | Trip totals so far |
| `link_max_speed_mps`, `speed_limit_mps`, `applied_cap_mps` | Link speed limit, the speed limit in force, and the speed the train is following |
| `coasting` | Whether the train is coasting |
| `notch`, `notch_max` | Notch the simulator chose (for information; the agent does not set it) |
| `lookahead_m`, `grade_ahead_perc`, `speed_limit_min_ahead_mps` | Mean grade and lowest speed limit over the next 500, 1000 and 2000 m |
| `terminated` | Whether the train reached its destination |

## Contributing

Branch workflow:
1. Branch off `develop` and open a pull request into `develop`. The **Build and test** workflow builds the console simulator on Linux (amd64 and arm64) and macOS (arm64) and runs the sample project; it must pass before merging.
2. To release, open a pull request from `develop` into `main`. Pull requests into `main` from any other branch fail the check.
3. Each merge into `main` publishes a new release with the console binaries (see [Prebuilt Linux console binary](#prebuilt-linux-console-binary) and [Prebuilt macOS console binary](#prebuilt-macos-console-binary-apple-silicon)).

## Credits and citation

UzRail Interactive Simulator is built on NeTrainSim, developed by Ahmed Aredah, Karim Fadhloun and Hesham A. Rakha at the Center for Sustainable Mobility, Virginia Tech Transportation Institute. If you use this simulator in research, please cite the NeTrainSim paper:

```bibtex
@article{aredah2024netrainsim,
  title={NeTrainSim: a network-level simulator for modeling freight train longitudinal motion and energy consumption},
  author={Aredah, Ahmed S and Fadhloun, Karim and Rakha, Hesham A},
  journal={Railway Engineering Science},
  pages={1--19},
  year={2024},
  publisher={Springer},
  doi={https://doi.org/10.1007/s40534-024-00331-x}
}
```

Other NeTrainSim publications:

- Aredah, A., Fadhloun, K., & Rakha, H. A. (2024). Energy optimization in freight train operations: Algorithmic development and testing. Applied Energy, 364, 123111. https://doi.org/10.1016/j.apenergy.2024.123111
- Aredah, A., Du, J., Hegazi, M., List, G., & Rakha, H. A. (2024). Comparative analysis of alternative powertrain technologies in freight trains: A numerical examination towards sustainable rail transport. Applied Energy, 356, 122411. https://doi.org/10.1016/j.apenergy.2023.122411

## License

Like NeTrainSim, this program is distributed under the terms of the [GNU General Public License (GPL) version 3](https://www.gnu.org/licenses/gpl-3.0.en.html); see the `LICENSE` file. NeTrainSim is © 2022-2023 Virginia Tech Transportation Institute - Center for Sustainable Mobility; the original copyright notices in the source files are kept.
