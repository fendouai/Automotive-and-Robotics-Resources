# Module 07 — Actions

Actions = **goal + feedback + result**, cancellable. Use them for navigation, arm motion, anything that takes time.

```
Client --goal--> Server
Client <--feedback-- Server   (repeated)
Client <--result--- Server
```

We use `my_interfaces/action/Countdown` from Module 06.

## 1. Action server

`countdown_server.py`
```python
import time
import rclpy
from rclpy.action import ActionServer, CancelResponse, GoalResponse
from rclpy.node import Node
from my_interfaces.action import Countdown


class CountdownServer(Node):
    def __init__(self):
        super().__init__('countdown_server')
        self._server = ActionServer(
            self, Countdown, 'countdown',
            execute_callback=self.execute,
            goal_callback=lambda g: GoalResponse.ACCEPT,
            cancel_callback=lambda g: CancelResponse.ACCEPT,
        )

    def execute(self, goal_handle):
        n = goal_handle.request.start_from
        feedback = Countdown.Feedback()
        for i in range(n, 0, -1):
            if goal_handle.is_cancel_requested:
                goal_handle.canceled()
                return Countdown.Result(final_message='Canceled')
            feedback.current = i
            goal_handle.publish_feedback(feedback)
            self.get_logger().info(f'{i}...')
            time.sleep(1.0)
        goal_handle.succeed()
        return Countdown.Result(final_message='Liftoff!')


def main(args=None):
    rclpy.init(args=args)
    rclpy.spin(CountdownServer())
    rclpy.shutdown()
```

## 2. Action client

`countdown_client.py`
```python
import rclpy
from rclpy.action import ActionClient
from rclpy.node import Node
from my_interfaces.action import Countdown


class CountdownClient(Node):
    def __init__(self):
        super().__init__('countdown_client')
        self.client = ActionClient(self, Countdown, 'countdown')

    def send(self, n):
        self.client.wait_for_server()
        goal = Countdown.Goal(start_from=n)
        fut = self.client.send_goal_async(goal, feedback_callback=self.on_feedback)
        fut.add_done_callback(self.on_goal_response)

    def on_feedback(self, fb):
        self.get_logger().info(f'Feedback: {fb.feedback.current}')

    def on_goal_response(self, fut):
        handle = fut.result()
        if not handle.accepted:
            self.get_logger().error('Rejected')
            return
        handle.get_result_async().add_done_callback(self.on_result)

    def on_result(self, fut):
        self.get_logger().info(f'Result: {fut.result().result.final_message}')
        rclpy.shutdown()


def main(args=None):
    rclpy.init(args=args)
    node = CountdownClient()
    node.send(5)
    rclpy.spin(node)
```

> Actions in Python need a multi-threaded executor if the server also calls other services from inside `execute`. See `MultiThreadedExecutor`.

## 3. Run

```bash
ros2 run my_py_pkg countdown_server
ros2 run my_py_pkg countdown_client
# or from CLI:
ros2 action send_goal /countdown my_interfaces/action/Countdown "{start_from: 5}" --feedback
ros2 action list; ros2 action info /countdown
```

## Exercise
Add a goal-callback rule: reject goals where `start_from > 20`. Then test cancel: start a goal with `--feedback` and press `Ctrl+C` in the CLI.

## Checkpoint
- [ ] You saw feedback arrive during execution
- [ ] Cancel works
- [ ] You can choose between topic/service/action for a new feature
