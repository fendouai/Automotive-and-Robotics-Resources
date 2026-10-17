# Module 01 — Introduction & Installation

## 1. What is ROS 2?

ROS 2 (Robot Operating System 2) is **not an OS**. It is a middleware + toolset that lets many small programs (**nodes**) talk to each other while building robots.

| Concept | Meaning |
|---------|---------|
| **Node** | One program with one job (e.g. read a camera) |
| **Topic** | Named data stream; many publishers/subscribers (pub/sub) |
| **Service** | Request → response, short call |
| **Action** | Long task with feedback and cancel |
| **Parameter** | Setting of a node, changeable at runtime |
| **Package** | Folder of code + metadata (`package.xml`) |
| **Workspace** | Folder where you build packages |

```
 [camera node] --/image--> [detector node] --/objects--> [planner node] --/cmd_vel--> [motor node]
```

Communication uses **DDS** underneath; you don't need to know DDS to start.

## 2. Install (Ubuntu 24.04 + Jazzy)

```bash
sudo apt update && sudo apt install -y locales software-properties-common curl
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

sudo add-apt-repository universe
sudo apt update
sudo apt install -y ros-dev-tools

# Add ROS 2 apt source (see https://docs.ros.org/en/jazzy/Installation.html for the latest key/repo steps)
sudo apt update && sudo apt upgrade -y
sudo apt install -y ros-jazzy-desktop
```

No Ubuntu? Use **Docker**:
```bash
docker run -it --rm osrf/ros:jazzy-desktop bash
```
(GUI tools like rqt/turtlesim need X11 forwarding or a Linux desktop. WSL2 with WSLg also works.)

## 3. Environment setup

```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc
printenv | grep -i ROS     # ROS_DISTRO=jazzy
```

Optional but useful:
```bash
echo "export ROS_DOMAIN_ID=7" >> ~/.bashrc   # isolates your robots from others on the network (0-101)
sudo apt install -y python3-colcon-common-extensions
echo "source /usr/share/colcon_argcomplete/hook/colcon-argcomplete.bash" >> ~/.bashrc
```

## 4. Hands-on: talker & listener

Terminal 1:
```bash
ros2 run demo_nodes_cpp talker
```
Terminal 2:
```bash
ros2 run demo_nodes_py listener
```
You just ran a **C++ publisher** talking to a **Python subscriber**. That's ROS 2's language-independence.

## Exercise
1. Change `ROS_DOMAIN_ID` in Terminal 2 only (`export ROS_DOMAIN_ID=8`). Does the listener still hear? Why not?
2. Run `ros2 node list` and `ros2 topic list` while the demo runs.

## Checkpoint
- [ ] `ros2 --help` works
- [ ] Talker/listener communicate
- [ ] You can explain node vs topic
