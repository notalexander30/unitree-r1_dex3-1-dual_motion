# Unitree G1 Dual Dex1-1 Closed-Calibration Motion

This repository contains a low-level Unitree SDK2 example that moves both G1 arms and commands both Dex1-1 grippers.

Important naming note: this GitHub repository is named `unitree-r1_dex3-1-dual_motion`, but the provided source code currently uses the G1 low-level arm interface and Dex1-1 gripper DDS topics:

- `rt/dex1/left/cmd`
- `rt/dex1/right/cmd`
- `rt/dex1/left/state`
- `rt/dex1/right/state`

It is not a Dex3 `HandCmd_` example yet. The source file was therefore renamed from `dual_dex3_arm_hand_motion_example.cpp` to `g1_dual_dex1_closed_calibration_motion.cpp` so users can see what the code actually controls before running it.

## What this example does

The program:

- subscribes to the G1 low-level state topic `rt/lowstate`
- publishes G1 low-level joint commands to `rt/lowcmd`
- publishes Dex1-1 gripper commands to both left and right Dex1-1 command topics
- starts with both grippers open
- moves both arms from the current pose to a raised pose
- closes, opens, and closes both grippers while holding the arms
- returns both arms to the lowered pose with the grippers held closed

This version uses gripper q targets intended for a setup where closed calibration is near zero:

```cpp
constexpr float kDex1OpenQ = 5.00f;
constexpr float kDex1ClosedQ = 0.50f;
constexpr float kDex1Kp = 5.0f;
constexpr float kDex1Kd = 0.05f;
```

## Repository contents

```text
.
├── CMakeLists.txt
├── README.md
└── src/
    └── g1_dual_dex1_closed_calibration_motion.cpp
```

## Requirements

- Unitree G1 robot
- Left and right Unitree Dex1-1 grippers using the `rt/dex1/...` DDS topics
- Linux development machine connected to the robot network
- Unitree SDK2 cloned locally
- CMake and a C++17 compiler

## Build

Clone Unitree SDK2 and this repository:

```bash
git clone https://github.com/unitreerobotics/unitree_sdk2.git
git clone https://github.com/notalexander30/unitree-r1_dex3-1-dual_motion.git
cd unitree-r1_dex3-1-dual_motion
```

Configure the build by pointing `UNITREE_SDK2_ROOT` at your local SDK checkout:

```bash
cmake -S . -B build -DUNITREE_SDK2_ROOT=/absolute/path/to/unitree_sdk2
cmake --build build -j
```

You can also use an environment variable:

```bash
export UNITREE_SDK2_ROOT=/absolute/path/to/unitree_sdk2
cmake -S . -B build
cmake --build build -j
```

## Run

Find the network interface connected to the robot:

```bash
ip link
```

Run the example with that interface name:

```bash
./build/g1_dual_dex1_closed_calibration_motion eth0
```

Replace `eth0` with your robot-facing interface, for example `enp3s0`, `eno1`, or another interface shown by `ip link`.

## Safety checklist

- Make sure the robot is supported and has enough free space around both arms.
- Keep an emergency stop available.
- Confirm that no high-level sport/motion service is actively controlling the robot before running low-level commands.
- Verify the gripper q range on your own hardware before using the default open and closed values.
- Stop immediately if the arms or grippers move in an unexpected direction.

## SDK example integration

If you prefer to build directly inside `unitree_sdk2`, copy the source file into the SDK examples folder:

```bash
cp src/g1_dual_dex1_closed_calibration_motion.cpp /absolute/path/to/unitree_sdk2/example/g1/low_level/
```

Then add this to `/absolute/path/to/unitree_sdk2/example/g1/CMakeLists.txt`:

```cmake
add_executable(g1_dual_dex1_closed_calibration_motion low_level/g1_dual_dex1_closed_calibration_motion.cpp)
target_link_libraries(g1_dual_dex1_closed_calibration_motion unitree_sdk2)
```

Build from the SDK root:

```bash
cd /absolute/path/to/unitree_sdk2
cmake -S . -B build
cmake --build build -j
./build/bin/g1_dual_dex1_closed_calibration_motion eth0
```

## Converting this to a real Dex3 example

For Dex3 hands, update the hand interface before running:

- use `unitree_hg::msg::dds_::HandCmd_` / `HandState_`
- publish to `rt/dex3/left/cmd` and `rt/dex3/right/cmd`
- subscribe to the matching Dex3 state topics if needed
- command all required Dex3 motors with limits that match your hand calibration

Do not run this repository on Dex3 hardware until the hand command interface has been changed from Dex1-1 to Dex3.
