# Module 08 — Parameters

Parameters are **per-node settings** that can change at runtime (speed, topic name, PID gains…).

## 1. Declare and read

```python
import rclpy
from rclpy.node import Node
from rcl_interfaces.msg import SetParametersResult


class ParamNode(Node):
    def __init__(self):
        super().__init__('param_node')
        self.declare_parameter('speed', 1.0)
        self.declare_parameter('robot_name', 'bot1')
        self.add_on_set_parameters_callback(self.on_change)
        self.create_timer(1.0, self.tick)

    def tick(self):
        speed = self.get_parameter('speed').value
        name = self.get_parameter('robot_name').value
        self.get_logger().info(f'{name} speed={speed}')

    def on_change(self, params):
        for p in params:
            if p.name == 'speed' and p.value < 0:
                return SetParametersResult(successful=False, reason='speed must be >= 0')
        return SetParametersResult(successful=True)


def main(args=None):
    rclpy.init(args=args)
    rclpy.spin(ParamNode())
    rclpy.shutdown()
```

Entry point: `'param_node = my_py_pkg.param_node:main'`.

## 2. Change from the CLI

```bash
ros2 run my_py_pkg param_node
ros2 param list
ros2 param set /param_node speed 3.5        # watch the log change
ros2 param set /param_node speed -1.0       # rejected by callback
ros2 param get /param_node robot_name
```

## 3. Set at start-up

Command line:
```bash
ros2 run my_py_pkg param_node --ros-args -p speed:=2.0 -p robot_name:=wall_e
```

YAML file `config/params.yaml`:
```yaml
param_node:
  ros__parameters:
    speed: 2.5
    robot_name: "yaml_bot"
```
```bash
ros2 run my_py_pkg param_node --ros-args --params-file config/params.yaml
```

## 4. Install config files (so `ros2 run`/launch can find them)

`setup.py`:
```python
import os
from glob import glob
...
data_files=[
    ...
    (os.path.join('share', package_name, 'config'), glob('config/*.yaml')),
],
```

## Exercise
Make the turtle circle node from Module 04 take `linear_speed` and `angular_speed` parameters. Change them live with `ros2 param set` and watch the circle change.

## Checkpoint
- [ ] You can set parameters via CLI, YAML and live
- [ ] You know that parameters must be declared before use
