# Module 02 — CLI Tools & Turtlesim

Turtlesim is a tiny simulator perfect for learning.

```bash
sudo apt install -y ros-jazzy-turtlesim ros-jazzy-rqt*
```

## 1. Nodes

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node
# Terminal 2
ros2 run turtlesim turtle_teleop_key      # drive with arrow keys
```

```bash
ros2 node list
ros2 node info /turtlesim
```

Remap a node's name:
```bash
ros2 run turtlesim turtlesim_node --ros-args --remap __node:=my_turtle
```

## 2. Topics

```bash
ros2 topic list -t                         # with types
ros2 topic echo /turtle1/cmd_vel           # see messages live
ros2 topic info /turtle1/cmd_vel
ros2 interface show geometry_msgs/msg/Twist
ros2 topic hz /turtle1/pose                # rate
```

Publish yourself (make the turtle move in a circle):
```bash
ros2 topic pub -r 1 /turtle1/cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 2.0}, angular: {z: 1.8}}"
```

## 3. Services

```bash
ros2 service list -t
ros2 service call /clear std_srvs/srv/Empty
ros2 service call /spawn turtlesim/srv/Spawn "{x: 2.0, y: 2.0, theta: 0.0, name: 'turtle2'}"
ros2 service call /turtle1/set_pen turtlesim/srv/SetPen "{r: 255, g: 0, b: 0, width: 4, 'off': 0}"
```

## 4. Parameters

```bash
ros2 param list
ros2 param get /turtlesim background_r
ros2 param set /turtlesim background_r 150
ros2 param dump /turtlesim > turtle.yaml
```

## 5. Actions

```bash
ros2 action list -t
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 1.57}" --feedback
```

## 6. rqt tools

```bash
rqt_graph            # visual node/topic graph
rqt                  # plugins: Topic Monitor, Service Caller, Plot
ros2 run rqt_console rqt_console   # logs
```

## 7. Record and replay (rosbag)

```bash
mkdir -p ~/bags && cd ~/bags
ros2 bag record -o drive /turtle1/cmd_vel /turtle1/pose
# drive for 10s, then Ctrl+C
ros2 bag info drive
ros2 bag play drive      # restart turtlesim first and watch it replay
```

## Exercise
Spawn `turtle2`, then make it draw a square using only `ros2 topic pub --once` commands (alternate linear and angular commands).

## Checkpoint
- [ ] You can inspect any topic's type and message
- [ ] You can call a service from the CLI
- [ ] You recorded and replayed a bag
- [ ] You can read `rqt_graph`
