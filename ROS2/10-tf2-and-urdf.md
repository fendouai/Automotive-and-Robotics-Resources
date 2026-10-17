# Module 10 — TF2 & URDF

## 1. Why TF2?

Robots have many coordinate frames (`map`, `odom`, `base_link`, `camera_link`…). **TF2** keeps a tree of transforms over time so you can ask: *"where is the camera point in the map frame?"*

```bash
sudo apt install -y ros-jazzy-tf2-tools ros-jazzy-turtle-tf2-py
ros2 launch turtle_tf2_py turtle_tf2_demo.launch.py
```
Drive `turtle1` with the keyboard — `turtle2` follows. Inspect:
```bash
ros2 run tf2_tools view_frames          # produces frames.pdf
ros2 run tf2_ros tf2_echo turtle2 turtle1
```

## 2. Static broadcaster (CLI)

```bash
ros2 run tf2_ros static_transform_publisher --x 0.1 --y 0 --z 0.2 --frame-id base_link --child-frame-id camera_link
```

## 3. Dynamic broadcaster in Python

```python
import math
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import TransformStamped
from tf2_ros import TransformBroadcaster


class Orbit(Node):
    def __init__(self):
        super().__init__('orbit_tf')
        self.br = TransformBroadcaster(self)
        self.t = 0.0
        self.create_timer(0.05, self.tick)

    def tick(self):
        self.t += 0.05
        tf = TransformStamped()
        tf.header.stamp = self.get_clock().now().to_msg()
        tf.header.frame_id = 'world'
        tf.child_frame_id = 'satellite'
        tf.transform.translation.x = 2.0 * math.cos(self.t)
        tf.transform.translation.y = 2.0 * math.sin(self.t)
        tf.transform.rotation.w = 1.0
        self.br.sendTransform(tf)
```
(Add `<depend>tf2_ros</depend>` and `<depend>geometry_msgs</depend>`.)

## 4. Listener

```python
from tf2_ros import Buffer, TransformListener

self.buf = Buffer()
self.listener = TransformListener(self.buf, self)
...
t = self.buf.lookup_transform('world', 'satellite', rclpy.time.Time())
self.get_logger().info(f'x={t.transform.translation.x:.2f}')
```

## 5. URDF — describing a robot

`urdf/simple_bot.urdf`
```xml
<?xml version="1.0"?>
<robot name="simple_bot">
  <link name="base_link">
    <visual>
      <geometry><box size="0.4 0.25 0.1"/></geometry>
      <material name="blue"><color rgba="0.1 0.2 0.8 1"/></material>
    </visual>
  </link>

  <link name="wheel_left">
    <visual>
      <geometry><cylinder radius="0.06" length="0.04"/></geometry>
      <origin rpy="1.5708 0 0"/>
    </visual>
  </link>

  <joint name="wheel_left_joint" type="continuous">
    <parent link="base_link"/>
    <child link="wheel_left"/>
    <origin xyz="-0.1 0.15 0"/>
    <axis xyz="0 1 0"/>
  </joint>
</robot>
```

View in RViz:
```bash
sudo apt install -y ros-jazzy-urdf-tutorial ros-jazzy-joint-state-publisher-gui ros-jazzy-robot-state-publisher
ros2 launch urdf_tutorial display.launch.py model:=$(pwd)/urdf/simple_bot.urdf
```
Move the joint slider; `robot_state_publisher` turns joint values into TF.

## Exercise
Add a `wheel_right` and a `camera_link` (fixed joint) to the URDF. Check `view_frames` to confirm the tree.

## Checkpoint
- [ ] You can explain parent/child frames
- [ ] You wrote one TF broadcaster and one listener
- [ ] Your URDF shows in RViz
