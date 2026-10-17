# Module 06 — Custom Interfaces (msg / srv / action)

Best practice: put interfaces in a **separate CMake package** (`ament_cmake`), even if your nodes are Python.

## 1. Create the package

```bash
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_cmake my_interfaces
mkdir my_interfaces/msg my_interfaces/srv my_interfaces/action
```

## 2. Define interfaces

`msg/Battery.msg`
```
std_msgs/Header header
float32 voltage
uint8 percentage
bool charging
```

`srv/SetSpeed.srv`
```
float32 speed
---
bool success
string message
```

`action/Countdown.action`
```
# Goal
uint32 start_from
---
# Result
string final_message
---
# Feedback
uint32 current
```

Naming rule: **CamelCase** file names, lower_snake_case field names.

## 3. Edit `CMakeLists.txt`

```cmake
find_package(rosidl_default_generators REQUIRED)
find_package(std_msgs REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/Battery.msg"
  "srv/SetSpeed.srv"
  "action/Countdown.action"
  DEPENDENCIES std_msgs
)

ament_export_dependencies(rosidl_default_runtime)
ament_package()
```

## 4. Edit `package.xml`

```xml
<buildtool_depend>ament_cmake</buildtool_depend>
<depend>std_msgs</depend>
<build_depend>rosidl_default_generators</build_depend>
<exec_depend>rosidl_default_runtime</exec_depend>
<member_of_group>rosidl_interface_packages</member_of_group>
```

## 5. Build and inspect

```bash
cd ~/ros2_ws
colcon build --packages-select my_interfaces
source install/setup.bash
ros2 interface show my_interfaces/msg/Battery
ros2 interface list | grep my_interfaces
```

## 6. Use it in a Python node

Add `<depend>my_interfaces</depend>` to your Python package's `package.xml`.

```python
from my_interfaces.msg import Battery

class BatteryPub(Node):
    def __init__(self):
        super().__init__('battery_pub')
        self.pub = self.create_publisher(Battery, 'battery', 10)
        self.level = 100
        self.create_timer(1.0, self.tick)

    def tick(self):
        m = Battery()
        m.header.stamp = self.get_clock().now().to_msg()
        m.voltage = 11.1 + self.level * 0.01
        m.percentage = self.level
        m.charging = False
        self.pub.publish(m)
        self.level = max(0, self.level - 1)
```

Test: `ros2 topic echo /battery`.

## Exercise
Create `msg/RobotStatus.msg` containing a `string name`, a `geometry_msgs/Pose pose` and a `Battery battery`. (Remember to add `geometry_msgs` to DEPENDENCIES.)

## Checkpoint
- [ ] `ros2 interface show` displays your types
- [ ] A Python node publishes your custom message
