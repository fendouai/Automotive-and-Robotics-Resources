# Module 03 — Workspaces & Packages

## 1. Concepts

- **Underlay**: `/opt/ros/jazzy` (the installed ROS).
- **Overlay**: your workspace (`~/ros2_ws`) that sits on top.
- **colcon**: the build tool.

```
ros2_ws/
├── src/        # your source packages
├── build/      # intermediate files   (auto)
├── install/    # built output         (auto)
└── log/        # build logs           (auto)
```

## 2. Create a workspace

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
colcon build
source install/setup.bash
echo "source ~/ros2_ws/install/setup.bash" >> ~/.bashrc
```

## 3. Create a Python package

```bash
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python --node-name hello_node my_py_pkg
```

Layout:
```
my_py_pkg/
├── package.xml        # name, deps, maintainer
├── setup.py           # entry_points = executables
├── setup.cfg
├── resource/my_py_pkg
├── my_py_pkg/
│   ├── __init__.py
│   └── hello_node.py
└── test/
```

Build and run:
```bash
cd ~/ros2_ws
colcon build --packages-select my_py_pkg --symlink-install
source install/setup.bash
ros2 run my_py_pkg hello_node
```
`--symlink-install` lets you edit Python files without rebuilding.

## 4. Create a C++ package

```bash
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_cmake --node-name hello_cpp my_cpp_pkg
```

Layout:
```
my_cpp_pkg/
├── CMakeLists.txt     # add_executable, ament_target_dependencies, install
├── package.xml
├── include/my_cpp_pkg/
└── src/hello_cpp.cpp
```

## 5. Dependencies

Add in `package.xml`:
```xml
<depend>rclpy</depend>
<depend>std_msgs</depend>
```
Install missing system deps automatically:
```bash
cd ~/ros2_ws
rosdep init   # first time only (sudo)
rosdep update
rosdep install --from-paths src -y --ignore-src
```

## 6. Useful colcon commands

```bash
colcon build                              # everything
colcon build --packages-select <pkg>      # one package
colcon build --packages-up-to <pkg>       # package + its deps
colcon build --symlink-install            # fast Python iteration
colcon test && colcon test-result --verbose
rm -rf build install log                  # clean build
```

## Exercise
Edit `hello_node.py` to print your name 5 times per second using a timer (use what you learn in Module 04) — or just print once and rebuild to see the workflow.

## Checkpoint
- [ ] `ros2 pkg list | grep my_py_pkg` shows your package
- [ ] You know why you must `source install/setup.bash` after building
