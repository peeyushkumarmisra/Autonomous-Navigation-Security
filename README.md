# Autonomous Navigation Security

An inspection robot that patrols a factory, checks every machine it reaches, and flags the ones whose sensor data or camera image has been tampered with. If its own wheels or gyro are being faked, it stops. It inspected all 10 machines on every Gazebo patrol, with 2% false alarms on held-out test data.

Built by Piyush Mishra. Building robots? [Message me on LinkedIn](https://www.linkedin.com/in/pkm29).

[![CI](https://github.com/peeyushkumarmisra/autonomous-navigation-security/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/peeyushkumarmisra/autonomous-navigation-security/actions/workflows/ci.yml) ![ROS 2 Jazzy](https://img.shields.io/badge/ROS_2-Jazzy-14452F) ![Nav2](https://img.shields.io/badge/Nav2-Gazebo_Harmonic-14452F) ![C++17](https://img.shields.io/badge/C%2B%2B-17-B5482A) ![PyTorch](https://img.shields.io/badge/PyTorch-CUDA-B5482A) [![MIT licence](https://img.shields.io/badge/licence-MIT-E9C46A)](LICENSE)

![The robot visits ten machines in Gazebo and judges each one](media/project_c_patrol.gif)

*Green machines can be trusted. Red ones can't.*

**[All results and films](docs/RESULTS.md)** · [Architecture](docs/ARCHITECTURE.md) · [Design decisions](docs/decisions)

## The tripwire

A C++ monitor compares the wheels and the gyro with the motion the robot was told to make. When they stop agreeing, the robot stops.

[![Tripwire 4 of 5. AI proposes, physics checks, robot acts, sensors report. This project asks: Are my own wheels and gyro honest?](media/tripwire.png)](https://github.com/peeyushkumarmisra)

One of five projects that guard the same loop: [Packing](https://github.com/peeyushkumarmisra/Physics-Aware-VLM-Packing) · [VLA](https://github.com/peeyushkumarmisra/VLA-Visual-Haptics) · [Ten controllers](https://github.com/peeyushkumarmisra/Fault-Tolerant-Controllers-Broken-Elbow) · **Navigation** · [Dissertation](https://github.com/peeyushkumarmisra/Physics-Informed-Manipulator-IDS)

## Results

- **10 of 10 machines inspected** on every patrol in Gazebo, on maps up to 20x20 cells
- **2% false alarms** on honest machines, down from 46% before the robot voted over a whole visit
- **All four attacks on the robot itself caught**, 5 to 15 seconds into the attack in live runs, and the robot stops within a tenth of a second of the alarm
- **100% of camera noise and looped feeds detected**, and 97% of cases where one machine poses as another
- **Routes within 2% of the best possible trip** on every map

![The gyro is faked, the monitor notices, the robot stops](media/project_c_attack.gif)

## The problem

Inspection robots trust what they read. If someone alters a sensor value, loops a camera feed or passes one machine off as another, a normal classifier still gives a confident answer. Real attacks can't be collected in advance either, so the detector has to learn what normal looks like and flag everything else.

## How it works

| Part | What it does |
|---|---|
| **Inspect** (Project A) | Detectors for sensor readings and camera images, trained on clean data only, then tested against logged, repeatable tampering |
| **Navigate** (Project B) | Six route planners compared on the same maps: search, tabular RL and deep RL |
| **Patrol** (Project C) | A C++ planner (A* and Held-Karp) sends a TurtleBot3 through Nav2, with AMCL for position and an EKF that fuses wheel speed and gyro |
| **Monitor** (Project C) | A C++ node compares the wheels and gyro with the commanded speed and raises the alarm when the difference stays |

![One honest visit and eleven faked ones, judged by the detectors](media/project_a_detectors.gif)

## Engineering decisions

- **Search drives the robot.** Reinforcement learning dropped to 20 to 76% of the best trip on the big maps, and one blocked cell stopped almost all of the learners. Exact search needs no training and plans again after every stop. ([005](docs/decisions/005-search-drives-the-robot.md))
- **Wheels for speed, gyro for turning.** Wheel slip put the heading off by up to 20 degrees per turn, and Nav2 gave up on machines it could have reached. Fusing each sensor for what it measures well keeps the position error at 5 to 7 cm on average. ([007](docs/decisions/007-wheels-for-speed-gyro-for-turning.md))
- **One vote per visit.** Reacting to one odd picture or reading accused 46% of honest machines. Voting over 8 pictures and 10 readings cut that to 2%. ([008](docs/decisions/008-vote-over-a-visit.md))
- **A simpler monitor.** I built an extended Kalman filter with laser input first. A moving average (EWMA) against the commanded speed does the same job with a third of the code, so it replaced the filter. ([009](docs/decisions/009-monitor-without-a-kalman-filter.md))
- **Honest test splits.** Images are split by unit and by time, because a random split puts near copies of test pictures into the training data. It scored 99.8% where the true figure on new machines was 49.9%. ([001](docs/decisions/001-split-images-without-leaks.md))

![Six planners walk the same map at the same time](media/project_b_planners.gif)

*Six planners on one map. The other four decision records are in [docs/decisions](docs/decisions).*

## How to run

You need Docker Desktop, VS Code with the Dev Containers extension, and an NVIDIA GPU.

1. The dataset isn't in this repo. Put it in a folder named `dataset/` in the project root:

   ```text
   dataset/
   ├── dungeon_sensorstats.csv
   └── dungeon_images_colour80/<class>/*.png
   ```

2. Open the project in VS Code and choose **Dev Containers: Reopen in Container**.
3. In the container's terminal, train the detectors and draw the maps:

   ```bash
   python3 run_inspect.py             # all of Project A, about 10 minutes
   python3 -m navigate.maps.build     # the 30 maps, a few seconds
   ```

4. Build and start the showcase:

   ```bash
   colcon build --symlink-install
   source install/setup.bash
   ros2 launch patrol_showcase showcase.launch.py                       # an honest patrol
   ros2 launch patrol_showcase showcase.launch.py attack:=gyro_drift    # someone fakes the gyro
   ```

   `map:=corridors_20_s0` picks another map, `gui:=false` runs without windows, and the other
   attacks are `wheel_drift`, `wheel_freeze` and `gyro_freeze`.

   An attack begins 90 seconds after the robot's first move. The first start reads every picture and
   can take minutes; later starts take seconds. Press `Ctrl+C` when the patrol is done.

The rest is optional:

```bash
pytest -q                                    # every Python test
colcon test --packages-select patrol_drive   # every C++ test
python3 run_navigate.py                      # all of Project B, about an hour
python3 -m streamlit run dashboard/app.py    # results of A and B in a browser
```

`python3 run_navigate.py --skip-deep` leaves out the neural planners and takes a few minutes. It
replaces the earlier results.

## Scope

- **Simulator:** the robot, the patrols and the attacks on it run in Gazebo Harmonic. The monitor's alarm limits come from there, so a physical robot needs its own clean recordings first.
- **Stand-in data:** the machines in Gazebo are coloured boxes. Held-out test data takes the place of the robot's camera and machine sensors.
- **What gets through:** small stickers (40% detected), frozen machine sensors (1 to 2%) and slow drifts on a machine. Faking the wheels and the speed commands together would also go unnoticed, and frozen wheels on a long straight took up to 48 s to detect.
- **Dataset:** the sensor table and the pictures come from a coursework dataset of my MSc in Robotics. Its "machines" are fantasy creatures: an orc stands in for a CNC machine, a halfling for a PLC. `core/schema.py` translates every name once, where the data enters. The factory setting is fictional, and all attacks are injected in software.
- **Folder name:** inside the container, `dataset/` also appears as a read-only folder named `DATA`, which is the name the code looks for.

## Built with

Ubuntu 24.04 (Docker) · ROS 2 Jazzy · Gazebo Harmonic · Nav2 · C++17 · Python 3.12 · PyTorch (CUDA 12.6) · scikit-learn · OpenCV · Streamlit

## Licence

[MIT](LICENSE) for the code. It doesn't cover the dataset.
