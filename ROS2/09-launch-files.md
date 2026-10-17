# Module 09 — Launch Files

Launch files start many nodes, with parameters and remaps, in one command. Python launch files are the most flexible.

## 1. Basic launch

`my_py_pkg/launch/demo.launch.py`
```python
from launch import LaunchDescription
from launch_ros.actions import Node


def generate_launch_description():
    return LaunchDescription([
        Node(package='turtlesim', executable='turtlesim_node', name='sim'),
        Node(package='my_py_pkg', executable='talker', name='talker'),
        Node(package='my_py_pkg', executable='listener', name='listener',
             output='screen'),
    ])
```

Install launch files in `setup.py`:
```python
(os.path.join('share', package_name, 'launch'), glob('launch/*.py')),
```
Run:
```bash
colcon build --packages-select my_py_pkg && source install/setup.bash
ros2 launch my_py_pkg demo.launch.py
```

## 2. Parameters, remaps, arguments

```python
import os
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node


def generate_launch_description():
    cfg = os.path.join(get_package_share_directory('my_py_pkg'), 'config', 'params.yaml')

    speed = DeclareLaunchArgument('speed', default_value='1.5')

    return LaunchDescription([
        speed,
        Node(
            package='my_py_pkg', executable='param_node', name='param_node',
            parameters=[cfg, {'speed': LaunchConfiguration('speed')}],
            remappings=[('chatter', 'robot/chatter')],
            output='screen',
        ),
    ])
```
```bash
ros2 launch my_py_pkg demo.launch.py speed:=4.0
ros2 launch my_py_pkg demo.launch.py --show-args
```

## 3. Namespaces & multiple robots

```python
Node(package='turtlesim', executable='turtlesim_node', namespace='robot_a', name='sim'),
Node(package='turtlesim', executable='turtlesim_node', namespace='robot_b', name='sim'),
```

## 4. Include other launch files

```python
from launch.actions import IncludeLaunchDescription
from launch.launch_description_sources import PythonLaunchDescriptionSource

IncludeLaunchDescription(PythonLaunchDescriptionSource(
    os.path.join(get_package_share_directory('other_pkg'), 'launch', 'other.launch.py')))
```

## 5. Conditions & events

```python
from launch.conditions import IfCondition
from launch.actions import ExecuteProcess, TimerAction

DeclareLaunchArgument('record', default_value='false'),
ExecuteProcess(cmd=['ros2', 'bag', 'record', '-a'],
               condition=IfCondition(LaunchConfiguration('record'))),
TimerAction(period=3.0, actions=[Node(...)])   # delayed start
```

## Exercise
Write `two_turtles.launch.py` that starts turtlesim, spawns a second turtle (via `ExecuteProcess` with `ros2 service call /spawn ...`), and starts your circle node with a `speed` launch argument.

## Checkpoint
- [ ] `ros2 launch` starts all nodes and Ctrl+C stops all
- [ ] Parameters can be overridden from the command line
