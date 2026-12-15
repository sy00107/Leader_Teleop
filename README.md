# Leader Teleop

Leader Teleop maps joint motion from a Seeed Star Arm 102 leader to a reBot B601-DM follower. It supports live teleoperation, demonstration recording, and replay for robot imitation learning.

## How it works

The follower combines motor-side PD control with gravity feedforward computed by Pinocchio. The default model uses a +45° mounting roll and includes the wrist-mounted RealSense D435i in its mass model. The same follower controller can run against simulated motors in MuJoCo.

## What it includes

- **Teleoperation** maps leader joint readings to follower targets and provides tools for calibration and motor-state monitoring.
- **Recording and replay** capture joint states, transmitted targets, and camera frames, then replay saved actions. The project also includes a script for training an ACT policy on local demonstrations.
- **Diagnostics** log leader input, motor feedback, outgoing commands, and state changes. Incident traces capture activity around detected faults.
- **Simulation** connects the follower controller to virtual motors for testing. The [simulation documentation](sim/README.md) describes the external models used by the simulator.

The repository builds on a pinned LeRobot revision. The [LeRobot patch](patches/rebot_b601_gravity_ff.patch) contains the project-specific controller changes, and `assets/` contains the URDF models used for gravity calculations. See [third-party notices](THIRD_PARTY.md) for model and license information.

The documented validation covers virtual-motor tests and MuJoCo. Physical follower performance remains unverified for this version.
