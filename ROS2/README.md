# ROS 2 Hands-On Tutorial

A learn-by-doing course. Every module has: **concepts → hands-on steps → exercise → checkpoint**.

> Target: **ROS 2 Jazzy Jellyfish** on **Ubuntu 24.04** (LTS). On Ubuntu 22.04 use **Humble**.
> For any other distro, just replace `jazzy` with your distro name in the commands.

## Modules

| # | Module | You will learn |
|---|--------|----------------|
| 01 | [Introduction & Installation](01-introduction-and-installation.md) | What ROS 2 is, install, environment setup |
| 02 | [CLI Tools & Turtlesim](02-cli-tools-and-turtlesim.md) | Nodes, topics, services, rqt, rosbag |
| 03 | [Workspaces & Packages](03-workspaces-and-packages.md) | colcon, creating Python/C++ packages |
| 04 | [Publisher & Subscriber](04-publisher-subscriber.md) | Write your first nodes (Python + C++) |
| 05 | [Services](05-services.md) | Request/response communication |
| 06 | [Custom Interfaces](06-custom-interfaces.md) | Your own .msg / .srv / .action |
| 07 | [Actions](07-actions.md) | Long-running goals with feedback |
| 08 | [Parameters](08-parameters.md) | Runtime-configurable nodes |
| 09 | [Launch Files](09-launch-files.md) | Start many nodes with one command |
| 10 | [TF2 & URDF](10-tf2-and-urdf.md) | Coordinate frames and robot models |
| 11 | [QoS, Lifecycle & Composition](11-qos-lifecycle-composition.md) | Intermediate topics |
| 12 | [Final Project](12-final-project-turtle-patroller.md) | Combine everything |
| 13 | [Cheatsheet & Troubleshooting](13-cheatsheet-and-troubleshooting.md) | Quick reference |

## How to study

1. Do modules **in order** — each builds on the previous one.
2. Type the code yourself first; compare with the listing if stuck.
3. Keep **one terminal per task** (use Terminator or tmux). Every new terminal needs:
   ```bash
   source /opt/ros/jazzy/setup.bash
   source ~/ros2_ws/install/setup.bash   # after Module 03
   ```
4. Do the **Exercise** and **Checkpoint** of every module before moving on.

## Suggested schedule

- Beginner path: Modules 01–05 (≈ 1 weekend)
- Intermediate: 06–09 (≈ 1 weekend)
- Advanced: 10–12 (≈ 1 weekend)

For a follow-up capstone, [BotsTest](https://botstest.com/) has a [ROS 2 application roadmap](https://botstest.com/roadmaps/build/ros2-system-development/) for packaging cooperating nodes, checking launch configuration, and documenting a reproducible handover.
