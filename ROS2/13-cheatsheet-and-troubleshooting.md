# Module 13 — Cheatsheet & Troubleshooting

## Core CLI

| Task | Command |
|------|---------|
| Run a node | `ros2 run <pkg> <exe>` |
| Launch | `ros2 launch <pkg> <file>` |
| List nodes/topics/services/actions | `ros2 node\|topic\|service\|action list` |
| Show details | `ros2 node info /n`, `ros2 topic info /t -v` |
| Echo topic | `ros2 topic echo /t` |
| Publish once | `ros2 topic pub --once /t pkg/msg/Type "{...}"` |
| Rate / bandwidth | `ros2 topic hz /t`, `ros2 topic bw /t` |
| Call service | `ros2 service call /s pkg/srv/Type "{...}"` |
| Send action goal | `ros2 action send_goal /a pkg/action/Type "{...}" --feedback` |
| Params | `ros2 param list\|get\|set\|dump` |
| Interface | `ros2 interface show pkg/msg/Type` |
| Package list | `ros2 pkg list`, `ros2 pkg executables <pkg>` |
| Bag | `ros2 bag record -a`, `ros2 bag play x`, `ros2 bag info x` |
| Health | `ros2 doctor --report` |

## Build

```bash
colcon build --symlink-install
colcon build --packages-select <pkg>
colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release
source install/setup.bash
```

## Minimal skeletons

**Python node**
```python
import rclpy
from rclpy.node import Node

class MyNode(Node):
    def __init__(self):
        super().__init__('my_node')

def main():
    rclpy.init()
    rclpy.spin(MyNode())
    rclpy.shutdown()
```

**C++ node**
```cpp
#include "rclcpp/rclcpp.hpp"
int main(int argc, char** argv) {
  rclcpp::init(argc, argv);
  rclcpp::spin(std::make_shared<rclcpp::Node>("my_node"));
  rclcpp::shutdown();
}
```

## Which communication to use?

| Need | Use |
|------|-----|
| Continuous data (sensors, commands) | Topic |
| Quick question/answer | Service |
| Long task, progress, cancel | Action |
| Settings | Parameter |

## Troubleshooting

| Symptom | Likely cause / fix |
|---------|-------------------|
| `Package 'x' not found` | Forgot `source install/setup.bash`, or not built |
| `ros2: command not found` | Forgot `source /opt/ros/jazzy/setup.bash` |
| Executable not found | Missing entry point in `setup.py` / `install(TARGETS …)` in CMake |
| Python edits not applied | Build without `--symlink-install`; rebuild |
| Nodes can't see each other | Different `ROS_DOMAIN_ID`, firewall, different network |
| Topic exists but no data | QoS mismatch → `ros2 topic info -v` |
| `ModuleNotFoundError: my_interfaces` | Interface package not built/sourced, or missing `<depend>` |
| Service client hangs | Server not running; use `wait_for_service`; never block in callbacks |
| Stale build errors | `rm -rf build install log` and rebuild |
| Time jumps when using bags/sim | Use `use_sim_time:=true` and `--clock` when playing bags |
| GUI tools fail in Docker/WSL | Set up X11 / WSLg, or run on a Linux desktop |

## Where to go next

- Official docs: https://docs.ros.org
- Nav2 (navigation): https://nav2.org
- MoveIt 2 (manipulation): https://moveit.ros.org
- Gazebo simulation: https://gazebosim.org
- ros2_control (hardware interfaces)
- micro-ROS (microcontrollers)
