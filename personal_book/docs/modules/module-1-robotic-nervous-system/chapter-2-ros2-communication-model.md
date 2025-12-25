---
sidebar_position: 3
---

# Chapter 2: ROS 2 Communication Model

## Overview of ROS 2 Communication

ROS 2 provides several communication mechanisms that allow nodes to exchange information. Understanding these communication patterns is crucial for building robust robotic systems, especially for humanoid robots that require coordination between many subsystems.

## Nodes

A node is the fundamental unit of execution in ROS 2. It's a process that performs computation. Nodes are organized to form a ROS graph, which allows for introspection and debugging of the overall system.

### Creating Nodes

In Python, nodes are created by subclassing `rclpy.node.Node`:

```python
import rclpy
from rclpy.node import Node

class MyNode(Node):
    def __init__(self):
        super().__init__('my_node_name')
        # Node initialization code here

def main(args=None):
    rclpy.init(args=args)
    node = MyNode()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()
```

### Node Lifecycle

Nodes have a lifecycle that includes:
- Creation and initialization
- Active state (processing callbacks)
- Shutdown and cleanup

Proper resource management in the node's destructor is important for preventing memory leaks and ensuring clean shutdowns.

## Topics and Message Passing

Topics provide a many-to-many, asynchronous communication mechanism. Multiple publishers can send messages to the same topic, and multiple subscribers can receive messages from the same topic.

### Publishers

Publishers send messages to topics:

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class Talker(Node):
    def __init__(self):
        super().__init__('talker')
        self.publisher = self.create_publisher(String, 'chatter', 10)
        timer_period = 0.5  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)
        self.i = 0

    def timer_callback(self):
        msg = String()
        msg.data = f'Hello World: {self.i}'
        self.publisher.publish(msg)
        self.get_logger().info(f'Publishing: "{msg.data}"')
        self.i += 1
```

### Subscribers

Subscribers receive messages from topics:

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class Listener(Node):
    def __init__(self):
        super().__init__('listener')
        self.subscription = self.create_subscription(
            String,
            'chatter',
            self.listener_callback,
            10)
        self.subscription  # prevent unused variable warning

    def listener_callback(self, msg):
        self.get_logger().info(f'I heard: "{msg.data}"')
```

### Quality of Service (QoS) Settings

QoS settings allow you to control the delivery characteristics of your topics:

```python
from rclpy.qos import QoSProfile, QoSDurabilityPolicy, QoSHistoryPolicy, QoSReliabilityPolicy

# Create a custom QoS profile
qos_profile = QoSProfile(
    depth=10,
    durability=QoSDurabilityPolicy.TRANSIENT_LOCAL,
    history=QoSHistoryPolicy.KEEP_LAST,
    reliability=QoSReliabilityPolicy.RELIABLE
)

# Use it when creating a publisher or subscriber
publisher = self.create_publisher(String, 'topic', qos_profile)
```

## Services

Services provide a request/reply communication pattern, which is synchronous. A service client sends a request to a service server, which processes the request and sends back a response.

### Service Server

```python
from example_interfaces.srv import AddTwoInts
import rclpy
from rclpy.node import Node

class MinimalService(Node):
    def __init__(self):
        super().__init__('minimal_service')
        self.srv = self.create_service(AddTwoInts, 'add_two_ints', self.add_two_ints_callback)

    def add_two_ints_callback(self, request, response):
        response.sum = request.a + request.b
        self.get_logger().info(f'Request received: {request.a} + {request.b} = {response.sum}')
        return response
```

### Service Client

```python
from example_interfaces.srv import AddTwoInts
import rclpy
from rclpy.node import Node

class MinimalClient(Node):
    def __init__(self):
        super().__init__('minimal_client')
        self.cli = self.create_client(AddTwoInts, 'add_two_ints')
        while not self.cli.wait_for_service(timeout_sec=1.0):
            self.get_logger().info('Service not available, waiting again...')
        self.req = AddTwoInts.Request()

    def send_request(self, a, b):
        self.req.a = a
        self.req.b = b
        self.future = self.cli.call_async(self.req)
        rclpy.spin_until_future_complete(self, self.future)
        return self.future.result()
```

## Actions

Actions are designed for long-running tasks that require feedback during execution. They combine features of both topics and services.

### Action Server

```python
import time
from rclpy.action import ActionServer, CancelResponse, GoalResponse
from rclpy.node import Node
from example_interfaces.action import Fibonacci

class FibonacciActionServer(Node):
    def __init__(self):
        super().__init__('fibonacci_action_server')
        self._action_server = ActionServer(
            self,
            Fibonacci,
            'fibonacci',
            execute_callback=self.execute_callback,
            goal_callback=self.goal_callback,
            cancel_callback=self.cancel_callback)

    def goal_callback(self, goal_request):
        self.get_logger().info('Received goal request')
        return GoalResponse.ACCEPT

    def cancel_callback(self, goal_handle):
        self.get_logger().info('Received cancel request')
        return CancelResponse.ACCEPT

    def execute_callback(self, goal_handle):
        self.get_logger().info('Executing goal...')

        feedback_msg = Fibonacci.Feedback()
        feedback_msg.sequence = [0, 1]

        for i in range(1, goal_handle.request.order):
            if goal_handle.is_cancel_requested:
                goal_handle.canceled()
                self.get_logger().info('Goal canceled')
                return Fibonacci.Result()

            feedback_msg.sequence.append(
                feedback_msg.sequence[i] + feedback_msg.sequence[i-1])

            self.get_logger().info(f'Feedback: {feedback_msg.sequence}')
            goal_handle.publish_feedback(feedback_msg)
            time.sleep(1)

        goal_handle.succeed()
        result = Fibonacci.Result()
        result.sequence = feedback_msg.sequence
        self.get_logger().info(f'Result: {result.sequence}')
        return result
```

### Action Client

```python
import time
from rclpy.action import ActionClient
from rclpy.node import Node
from example_interfaces.action import Fibonacci

class FibonacciActionClient(Node):
    def __init__(self):
        super().__init__('fibonacci_action_client')
        self._action_client = ActionClient(self, Fibonacci, 'fibonacci')

    def send_goal(self, order):
        goal_msg = Fibonacci.Goal()
        goal_msg.order = order

        self._action_client.wait_for_server()
        self._send_goal_future = self._action_client.send_goal_async(
            goal_msg,
            feedback_callback=self.feedback_callback)

        self._send_goal_future.add_done_callback(self.goal_response_callback)

    def goal_response_callback(self, future):
        goal_handle = future.result()
        if not goal_handle.accepted:
            self.get_logger().info('Goal rejected')
            return

        self.get_logger().info('Goal accepted')
        self._get_result_future = goal_handle.get_result_async()
        self._get_result_future.add_done_callback(self.get_result_callback)

    def feedback_callback(self, feedback_msg):
        feedback = feedback_msg.feedback
        self.get_logger().info(f'Received feedback: {feedback.sequence}')

    def get_result_callback(self, future):
        result = future.result().result
        self.get_logger().info(f'Result: {result.sequence}')
```

## rclpy-based Agent Controller Flow

For humanoid robots, it's common to implement agent controllers that coordinate multiple subsystems. Here's a pattern for an rclpy-based agent:

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String
from sensor_msgs.msg import JointState
from trajectory_msgs.msg import JointTrajectory

class HumanoidAgentController(Node):
    def __init__(self):
        super().__init__('humanoid_agent_controller')

        # Publishers for commanding the robot
        self.joint_cmd_publisher = self.create_publisher(
            JointTrajectory, 'joint_trajectory_controller/joint_trajectory', 10)

        # Subscribers for sensor feedback
        self.joint_state_subscriber = self.create_subscription(
            JointState, 'joint_states', self.joint_state_callback, 10)

        # Service clients for higher-level capabilities
        self.walk_service_client = self.create_client(
            # Your walk service type, 'walk_service')

        # Timer for control loop
        self.control_timer = self.create_timer(0.05, self.control_loop)  # 20Hz control loop

        # Internal state
        self.current_joint_states = None
        self.desired_trajectory = None

    def joint_state_callback(self, msg):
        """Callback for joint state updates"""
        self.current_joint_states = msg

    def control_loop(self):
        """Main control loop"""
        if self.current_joint_states is not None:
            # Implement your control logic here
            # Calculate desired joint positions based on current state and goals
            trajectory_cmd = self.calculate_trajectory()
            if trajectory_cmd:
                self.joint_cmd_publisher.publish(trajectory_cmd)

    def calculate_trajectory(self):
        """Calculate the desired joint trajectory"""
        # Your control algorithm implementation
        # This is where you'd implement walking, balancing, etc.
        pass

def main(args=None):
    rclpy.init(args=args)
    controller = HumanoidAgentController()
    rclpy.spin(controller)
    controller.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## Communication Best Practices for Humanoid Robots

### 1. Topic Naming Conventions

Use consistent naming conventions:
- `/robot_name/joint_states` for joint information
- `/robot_name/imu/data` for IMU data
- `/robot_name/commands/trajectory` for command topics

### 2. QoS Configuration

Configure QoS appropriately for different types of data:
- **Sensor data**: Best effort, volatile durability for real-time performance
- **Commands**: Reliable, transient-local durability to ensure delivery
- **State information**: Reliable, keep-all history for debugging

### 3. Message Design

Design messages to be efficient and informative:
- Use appropriate data types (float32 vs float64)
- Consider message size for network bandwidth
- Include timestamps for synchronization

## Summary

This chapter covered the core communication patterns in ROS 2: nodes, topics, services, and actions. We also looked at how to implement an rclpy-based agent controller, which is essential for coordinating the complex behaviors required in humanoid robotics.

## Next Steps

- Review [Chapter 1: Introduction to ROS 2](./chapter-1-introduction-to-ros2) for foundational concepts
- Continue to [Chapter 3: Robot Description with URDF](./chapter-3-robot-description-with-urdf) to understand how to describe robots for simulation and control