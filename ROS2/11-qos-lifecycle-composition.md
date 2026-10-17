# Module 11 — QoS, Lifecycle & Composition (Intermediate)

## 1. QoS (Quality of Service)

Publisher and subscriber QoS must be **compatible** or they will not connect.

| Policy | Options | Typical use |
|--------|---------|-------------|
| Reliability | `RELIABLE` / `BEST_EFFORT` | Commands vs camera streams |
| Durability | `VOLATILE` / `TRANSIENT_LOCAL` | Late joiners get last message (maps) |
| History | `KEEP_LAST(n)` / `KEEP_ALL` | Queue size |
| Deadline / Lifespan | durations | Timing guarantees |

```python
from rclpy.qos import QoSProfile, ReliabilityPolicy, DurabilityPolicy, qos_profile_sensor_data

sensor_qos = qos_profile_sensor_data           # BEST_EFFORT, small queue

latched = QoSProfile(depth=1,
                     reliability=ReliabilityPolicy.RELIABLE,
                     durability=DurabilityPolicy.TRANSIENT_LOCAL)

self.pub = self.create_publisher(String, 'status', latched)
```

**Hands-on**: make a publisher with `BEST_EFFORT` and a subscriber with `RELIABLE` → no messages. Diagnose:
```bash
ros2 topic info /status --verbose
```
Fix by matching the subscriber to BEST_EFFORT (or both RELIABLE).

## 2. Executors & callback groups

- Default `SingleThreadedExecutor`: one callback at a time.
- `MultiThreadedExecutor`: parallel callbacks. Use `ReentrantCallbackGroup` / `MutuallyExclusiveCallbackGroup` to control concurrency.

```python
from rclpy.executors import MultiThreadedExecutor
ex = MultiThreadedExecutor(num_threads=4)
ex.add_node(node)
ex.spin()
```

## 3. Lifecycle (managed) nodes

States: `unconfigured → inactive → active → finalized`.
Lets you control **when** a node allocates resources and starts publishing.

```bash
ros2 run lifecycle lifecycle_talker
ros2 lifecycle list /lc_talker
ros2 lifecycle set /lc_talker configure
ros2 lifecycle set /lc_talker activate
ros2 lifecycle set /lc_talker deactivate
```
Lifecycle node API is native in C++ (`rclcpp_lifecycle::LifecycleNode`); Python support is limited, so most teams use C++ for them.

## 4. Composition

Run several nodes in **one process** to avoid serialization overhead (zero-copy via intra-process comms).

```bash
ros2 component types
ros2 run rclcpp_components component_container
# another terminal
ros2 component load /ComponentManager composition composition::Talker
ros2 component load /ComponentManager composition composition::Listener
ros2 component list
```

## 5. Debug tools

```bash
ros2 doctor --report
ros2 topic bw /topic
ros2 run tf2_ros tf2_monitor
ros2 run rqt_reconfigure rqt_reconfigure
```

## Exercise
Create a latched `/robot_info` publisher (TRANSIENT_LOCAL). Start it, **then** start a late subscriber and confirm it still receives the last message.

## Checkpoint
- [ ] You can debug QoS incompatibility
- [ ] You know when to use MultiThreadedExecutor
- [ ] You ran a lifecycle node through its states
