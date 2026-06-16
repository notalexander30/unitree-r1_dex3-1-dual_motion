# Unitree R1 With Dex3-1 Dual Motion

This repository is named for an R1 with Dex3-1 setup, but the current source code is still a G1 plus Dex1-1 low-level DDS example.

Current code facts:

- source file: `src/g1_dual_dex1_closed_calibration_motion.cpp`
- executable: `g1_dual_dex1_closed_calibration_motion`
- arm topics: `rt/lowstate` and `rt/lowcmd`
- hand topics: `rt/dex1/left/cmd`, `rt/dex1/right/cmd`, `rt/dex1/left/state`, `rt/dex1/right/state`
- hand message types: `unitree_go::msg::dds_::MotorCmds_` and `MotorStates_`

Do not run this repository on real R1/Dex3-1 hardware until the code has been ported from G1/Dex1-1 to the correct R1 and Dex3-1 command interfaces.

## Safety First

- Treat this as low-level robot motion code.
- Keep an emergency stop available and reachable.
- Confirm the exact robot model and hand model before running.
- Do not run the current code on Dex3-1 hands. It publishes Dex1-1 gripper commands.
- Run only one controller at a time. Stop other SDK examples, ROS nodes, dashboards, and high-level motion services first.
- Do not run if the program cannot receive low-level state.
- Stop immediately if any joint or hand moves unexpectedly.

## Repository Contents

```text
.
|-- CMakeLists.txt
|-- README.md
`-- src/
    `-- g1_dual_dex1_closed_calibration_motion.cpp
```

## Requirements

For the current checked-in code:

- Linux laptop or development PC.
- Unitree SDK2 cloned locally.
- Git.
- CMake 3.16 or newer.
- C++17 compiler, usually `g++`.
- Basic Linux network tools: `iproute2`.
- A compatible G1/Dex1-1 test setup if you intend to run this exact source.

For a real R1/Dex3-1 version, the source must first be changed to the correct R1 and Dex3-1 SDK messages, topics, limits, and calibration values.

Install common build tools:

```bash
sudo apt update
sudo apt install -y git cmake build-essential iproute2
```

## First Setup On A Linux Laptop

### 1. Clone Unitree SDK2

```bash
cd ~
git clone https://github.com/unitreerobotics/unitree_sdk2.git
```

If you already have SDK2, use that existing path instead.

### 2. Clone this project

```bash
cd ~
git clone https://github.com/notalexander30/unitree-r1_dex3-1-dual_motion.git
cd unitree-r1_dex3-1-dual_motion
```

Always run the build commands from this project directory.

### 3. Point the project at SDK2

```bash
export UNITREE_SDK2_ROOT=$HOME/unitree_sdk2
```

If your SDK is somewhere else:

```bash
export UNITREE_SDK2_ROOT=/absolute/path/to/unitree_sdk2
```

### 4. Build

```bash
cmake -S . -B build -DUNITREE_SDK2_ROOT="$UNITREE_SDK2_ROOT"
cmake --build build -j
```

The executable should be created at:

```text
build/g1_dual_dex1_closed_calibration_motion
```

Building confirms the project compiles. It does not make the current source safe for R1/Dex3-1 hardware.

## Current Demo Run Path

Only use this section on a compatible G1/Dex1-1 setup, not on Dex3-1 hardware.

### 1. Connect the robot network

1. Connect the laptop to the robot-facing Ethernet network.
2. Power on the robot and grippers.
3. Confirm the emergency stop is ready.
4. Stop any other controller that could command the robot.

### 2. Find the robot-facing network interface

```bash
ip link
ip addr
```

Look for the wired interface connected to the robot, for example `eth0`, `enp3s0`, `enx...`, or `eno1`.

If the interface is stuck, reset it:

```bash
sudo ip link set <interface> down
sudo ip link set <interface> up
ip addr show <interface>
```

If your Unitree network setup requires a static IP address, set the IP according to your Unitree network documentation before running this program.

### 3. Run

```bash
./build/g1_dual_dex1_closed_calibration_motion <interface>
```

Example:

```bash
./build/g1_dual_dex1_closed_calibration_motion eth0
```

The program should print:

```text
Initializing DDS on network interface: <interface>
Waiting for G1 lowstate...
Received G1 lowstate.
```

If it times out waiting for lowstate, do not retry motion yet. Go to [Troubleshooting](#troubleshooting).

## Daily Build Check

Use this when you only want to verify the repository compiles:

```bash
cd ~/unitree-r1_dex3-1-dual_motion
export UNITREE_SDK2_ROOT=$HOME/unitree_sdk2
cmake --build build -j
```

## Current Dex1-1 Tuning Values

The current source uses Dex1-1 closed-calibration q targets:

```cpp
constexpr float kDex1OpenQ = 5.00f;
constexpr float kDex1ClosedQ = 0.50f;
constexpr float kDex1Kp = 5.0f;
constexpr float kDex1Kd = 0.05f;
```

These are not Dex3-1 hand targets.

## Porting Checklist For Real R1/Dex3-1

Before using this repository as an R1/Dex3-1 controller:

- Replace the G1 motor count, joint indexes, and low-level command assumptions with the correct R1 interface.
- Replace Dex1-1 `MotorCmds_` / `MotorStates_` with the correct Dex3-1 message types.
- Replace `rt/dex1/...` topics with the correct Dex3-1 topics.
- Command every required Dex3-1 motor explicitly.
- Add per-joint Dex3-1 limits.
- Add a no-motion state check before the first movement.
- Start with tiny hand-only commands before combining arm and hand movement.
- Re-test with the robot lifted or otherwise made safe according to Unitree guidance.

## SDK Example Integration

For the current G1/Dex1-1 source only, you can build inside `unitree_sdk2`:

```bash
cp src/g1_dual_dex1_closed_calibration_motion.cpp "$UNITREE_SDK2_ROOT/example/g1/low_level/"
```

Add this to `$UNITREE_SDK2_ROOT/example/g1/CMakeLists.txt`:

```cmake
add_executable(g1_dual_dex1_closed_calibration_motion low_level/g1_dual_dex1_closed_calibration_motion.cpp)
target_link_libraries(g1_dual_dex1_closed_calibration_motion unitree_sdk2)
```

Build from the SDK root:

```bash
cd "$UNITREE_SDK2_ROOT"
cmake -S . -B build
cmake --build build -j
./build/bin/g1_dual_dex1_closed_calibration_motion <interface>
```

Again: do not use this path on Dex3-1 hardware until the code is ported.

## Troubleshooting

| Problem or return message | What to do first |
| --- | --- |
| `git: command not found` | Run `sudo apt update && sudo apt install -y git`. |
| `cmake: command not found` | Run `sudo apt update && sudo apt install -y cmake`. |
| `g++: command not found` or compiler errors about no C++ compiler | Run `sudo apt install -y build-essential`. |
| `Set UNITREE_SDK2_ROOT to your local unitree_sdk2 checkout.` | Export the SDK path: `export UNITREE_SDK2_ROOT=$HOME/unitree_sdk2`, then rerun CMake. |
| CMake cannot find SDK files | Check `ls "$UNITREE_SDK2_ROOT"` and make sure it points to the SDK2 root, not a subfolder. |
| Build fails after moving SDK2 | Delete and recreate the build folder: `rm -rf build && cmake -S . -B build -DUNITREE_SDK2_ROOT="$UNITREE_SDK2_ROOT"`. |
| Program prints `Usage: g1_dual_dex1_closed_calibration_motion network_interface` | Run it with an interface name, for example `./build/g1_dual_dex1_closed_calibration_motion eth0`. |
| You do not know the interface name | Run `ip link` and `ip addr`. Look for the Ethernet interface connected to the robot. |
| Interface is `DOWN` | Run `sudo ip link set <interface> up`, then retry. |
| Interface does not appear | Check Ethernet cable, adapter, USB Ethernet dongle, and power. Replug the adapter and run `ip link` again. |
| `Waiting for G1 lowstate...` then timeout | Check interface name, robot power, robot network IP setup, and whether the current code matches the robot model. Do not run motion until state is received. |
| You are trying to use R1/Dex3-1 | Stop. The current source still uses G1 low-level indexes and Dex1-1 topics. Port the code first. |
| `Failed to switch to Release Mode.` | A high-level motion mode may still be active. Stop other Unitree services/examples and retry only when the robot is safe. |
| `[ERROR] G1 lowstate CRC error` | Stop the program. Check SDK version compatibility, robot state topic, and network stability. |
| Arms do not move but lowstate is received | Confirm the robot accepts this low-level interface and no other controller is taking over `rt/lowcmd`. |
| Hands do not move | The current code publishes Dex1-1 topics. Dex3-1 hands need a different interface. |
| Hands move backward on a Dex1-1 test setup | Retune `kDex1OpenQ` and `kDex1ClosedQ` for that calibration. |
| Motion is too large | Reduce the shoulder and elbow offsets in `MakeRaisedArmPose()` before running again. |
| Motion is jerky | Check network stability and reduce gains or movement offsets before more testing. |
| Another program is controlling the robot | Stop all other Unitree SDK examples, ROS nodes, dashboards, and motion services before retrying. |
| You are on Wi-Fi | Use wired Ethernet for the robot network. DDS low-level control should not depend on Wi-Fi. |
| You are unsure whether it is safe | Do not run the executable. Verify hardware, network, robot mode, source-code compatibility, and emergency stop first. |

## When You Are Done

Stop the program with `Ctrl+C` if it is still running.

Optionally bring the robot-facing interface down:

```bash
sudo ip link set <interface> down
```

Power off or secure the robot according to your lab procedure.
