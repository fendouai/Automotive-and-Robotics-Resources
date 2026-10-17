# Module 05 — Services

A service is a **synchronous-style request → response**. Use for quick calls (e.g. "reset", "add two numbers"), not for continuous data or long tasks.

We use the built-in `example_interfaces/srv/AddTwoInts` (custom ones come in Module 06).

```bash
ros2 interface show example_interfaces/srv/AddTwoInts
# int64 a
# int64 b
# ---
# int64 sum
```

Add `<depend>example_interfaces</depend>` to `package.xml`.

## 1. Server

`add_server.py`
```python
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts


class AddServer(Node):
    def __init__(self):
        super().__init__('add_server')
        self.srv = self.create_service(AddTwoInts, 'add_two_ints', self.handle)
        self.get_logger().info('Service ready')

    def handle(self, request, response):
        response.sum = request.a + request.b
        self.get_logger().info(f'{request.a} + {request.b} = {response.sum}')
        return response


def main(args=None):
    rclpy.init(args=args)
    node = AddServer()
    rclpy.spin(node)
    rclpy.shutdown()
```

## 2. Client

`add_client.py`
```python
import sys
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts


class AddClient(Node):
    def __init__(self):
        super().__init__('add_client')
        self.cli = self.create_client(AddTwoInts, 'add_two_ints')
        while not self.cli.wait_for_service(timeout_sec=1.0):
            self.get_logger().info('Waiting for service...')

    def send(self, a, b):
        req = AddTwoInts.Request()
        req.a, req.b = a, b
        return self.cli.call_async(req)


def main(args=None):
    rclpy.init(args=args)
    node = AddClient()
    future = node.send(int(sys.argv[1]), int(sys.argv[2]))
    rclpy.spin_until_future_complete(node, future)
    node.get_logger().info(f'Result: {future.result().sum}')
    node.destroy_node()
    rclpy.shutdown()
```

> Never call a blocking `.call()` inside a callback of the same node — it can deadlock. Use `call_async`.

## 3. Entry points

```python
'add_server = my_py_pkg.add_server:main',
'add_client = my_py_pkg.add_client:main',
```

## 4. Run

```bash
colcon build --packages-select my_py_pkg --symlink-install && source install/setup.bash
ros2 run my_py_pkg add_server
ros2 run my_py_pkg add_client 3 4
ros2 service call /add_two_ints example_interfaces/srv/AddTwoInts "{a: 10, b: 5}"
```

## Exercise
Write a service `/reset_counter` (`std_srvs/srv/Trigger`) on your talker from Module 04 that resets the counter to 0 and returns `success=True, message='reset'`.

## Checkpoint
- [ ] Client works against your server and against `ros2 service call`
- [ ] You know when to use a topic vs a service
