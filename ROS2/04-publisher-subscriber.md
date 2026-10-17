# Module 04 — Publisher & Subscriber

Goal: write a node that publishes a counter and another that listens.

Package used: `my_py_pkg` (and `my_cpp_pkg`) from Module 03.

## 1. Python publisher

`~/ros2_ws/src/my_py_pkg/my_py_pkg/talker.py`

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String


class Talker(Node):
    def __init__(self):
        super().__init__('talker')
        self.pub = self.create_publisher(String, 'chatter', 10)
        self.count = 0
        self.timer = self.create_timer(0.5, self.tick)   # 2 Hz
        self.get_logger().info('Talker started')

    def tick(self):
        msg = String()
        msg.data = f'Hello ROS 2 #{self.count}'
        self.pub.publish(msg)
        self.get_logger().info(f'Publishing: "{msg.data}"')
        self.count += 1


def main(args=None):
    rclpy.init(args=args)
    node = Talker()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

## 2. Python subscriber

`listener.py`

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String


class Listener(Node):
    def __init__(self):
        super().__init__('listener')
        self.sub = self.create_subscription(String, 'chatter', self.on_msg, 10)

    def on_msg(self, msg: String):
        self.get_logger().info(f'Heard: "{msg.data}"')


def main(args=None):
    rclpy.init(args=args)
    node = Listener()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

## 3. Register executables

`setup.py` → `entry_points`:
```python
entry_points={
    'console_scripts': [
        'talker = my_py_pkg.talker:main',
        'listener = my_py_pkg.listener:main',
    ],
},
```
`package.xml`:
```xml
<depend>rclpy</depend>
<depend>std_msgs</depend>
```

## 4. Build & run

```bash
cd ~/ros2_ws && colcon build --packages-select my_py_pkg --symlink-install
source install/setup.bash
ros2 run my_py_pkg talker        # terminal 1
ros2 run my_py_pkg listener      # terminal 2
ros2 topic echo /chatter         # terminal 3
rqt_graph
```

## 5. C++ version

`my_cpp_pkg/src/talker.cpp`

```cpp
#include <chrono>
#include <memory>
#include "rclcpp/rclcpp.hpp"
#include "std_msgs/msg/string.hpp"

using namespace std::chrono_literals;

class Talker : public rclcpp::Node {
public:
  Talker() : Node("talker_cpp"), count_(0) {
    pub_ = create_publisher<std_msgs::msg::String>("chatter", 10);
    timer_ = create_wall_timer(500ms, [this]() {
      std_msgs::msg::String msg;
      msg.data = "Hello from C++ #" + std::to_string(count_++);
      RCLCPP_INFO(get_logger(), "Publishing: '%s'", msg.data.c_str());
      pub_->publish(msg);
    });
  }
private:
  rclcpp::Publisher<std_msgs::msg::String>::SharedPtr pub_;
  rclcpp::TimerBase::SharedPtr timer_;
  size_t count_;
};

int main(int argc, char** argv) {
  rclcpp::init(argc, argv);
  rclcpp::spin(std::make_shared<Talker>());
  rclcpp::shutdown();
  return 0;
}
```

`CMakeLists.txt`:
```cmake
find_package(rclcpp REQUIRED)
find_package(std_msgs REQUIRED)

add_executable(talker_cpp src/talker.cpp)
ament_target_dependencies(talker_cpp rclcpp std_msgs)

install(TARGETS talker_cpp DESTINATION lib/${PROJECT_NAME})
```
`package.xml`: add `<depend>rclcpp</depend>` and `<depend>std_msgs</depend>`.

Run: `ros2 run my_cpp_pkg talker_cpp` — your Python listener hears it.

## 6. Make the turtle move (practical)

```python
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist


class Circle(Node):
    def __init__(self):
        super().__init__('turtle_circle')
        self.pub = self.create_publisher(Twist, '/turtle1/cmd_vel', 10)
        self.create_timer(0.1, self.tick)

    def tick(self):
        m = Twist()
        m.linear.x = 2.0
        m.angular.z = 1.0
        self.pub.publish(m)
```
(Add the same `main()` boilerplate and an entry point `turtle_circle`.)

## Exercise
Write a node `pose_logger` that subscribes to `/turtle1/pose` (`turtlesim/msg/Pose`) and logs a warning when the turtle is near a wall (x < 1 or x > 10).

## Checkpoint
- [ ] Python talker ↔ listener work
- [ ] C++ talker ↔ Python listener work
- [ ] You can explain the queue depth `10`
