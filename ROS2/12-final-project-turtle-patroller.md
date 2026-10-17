# Module 12 — Final Project: Turtle Patroller

Combine everything: **topics, services, actions, parameters, custom interfaces, launch**.

## Requirements

A turtle patrols a square of waypoints.

1. `patrol_server` (action server): goal = list of waypoints; drives the turtle to each one using `/turtle1/cmd_vel` and `/turtle1/pose`; publishes feedback = current waypoint index + distance remaining.
2. `patrol_client`: sends a goal.
3. Parameters: `linear_gain`, `angular_gain`, `tolerance`.
4. Service `/set_pen_color` wrapper (std_srvs or custom) that changes the pen color per waypoint.
5. A launch file starting turtlesim + server + client with a YAML config.
6. Record a bag of `/turtle1/pose` during a patrol.

## Step 1 — Interface

`my_interfaces/action/Patrol.action`
```
geometry_msgs/Point[] waypoints
---
bool success
uint32 waypoints_reached
---
uint32 current_index
float32 distance_remaining
```
Add `geometry_msgs` to `DEPENDENCIES` and `package.xml`, then rebuild.

## Step 2 — Controller logic (core of the server)

```python
import math
from geometry_msgs.msg import Twist

def step(self, pose, target):
    dx, dy = target.x - pose.x, target.y - pose.y
    dist = math.hypot(dx, dy)
    desired = math.atan2(dy, dx)
    err = math.atan2(math.sin(desired - pose.theta), math.cos(desired - pose.theta))

    cmd = Twist()
    cmd.angular.z = self.angular_gain * err
    # slow forward speed when pointing the wrong way
    cmd.linear.x = self.linear_gain * dist * max(0.0, math.cos(err))
    return cmd, dist
```
Loop in `execute()` at 20 Hz: get latest pose (stored by a subscriber callback), compute `cmd`, publish, send feedback, stop when `dist < tolerance`.

> Use a `MultiThreadedExecutor` (or a separate callback group) so the pose subscriber keeps running while `execute()` loops.

## Step 3 — Config

`config/patrol.yaml`
```yaml
patrol_server:
  ros__parameters:
    linear_gain: 1.2
    angular_gain: 4.0
    tolerance: 0.1
```

## Step 4 — Launch

```python
Node(package='turtlesim', executable='turtlesim_node'),
Node(package='patrol_pkg', executable='patrol_server',
     parameters=[os.path.join(share, 'config', 'patrol.yaml')], output='screen'),
Node(package='patrol_pkg', executable='patrol_client', output='screen'),
```

## Step 5 — Test it

```bash
ros2 launch patrol_pkg patrol.launch.py
ros2 action send_goal /patrol my_interfaces/action/Patrol \
  "{waypoints: [{x: 2.0, y: 2.0}, {x: 9.0, y: 2.0}, {x: 9.0, y: 9.0}, {x: 2.0, y: 9.0}]}" --feedback
ros2 bag record -o patrol /turtle1/pose
rqt_graph
```

## Stretch goals
- Cancel support that stops the turtle.
- Auto-loop patrol using a parameter `loops`.
- Unit test for the controller with `pytest`.
- Replace turtlesim with a URDF robot in Gazebo (`ros-jazzy-ros-gz`).

## Final checkpoint
- [ ] Turtle visits all waypoints and the action returns `success=True`
- [ ] Parameters changed live affect behavior
- [ ] One launch command starts the whole system
- [ ] `rqt_graph` matches your mental model
