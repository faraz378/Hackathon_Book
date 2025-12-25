---
sidebar_position: 2
---

# Chapter 1: Introduction to ROS 2

## Overview of ROS 2

ROS 2 (Robot Operating System 2) is a flexible framework for writing robot software. It is a collection of tools, libraries, and conventions that aim to simplify the task of creating complex and robust robot behavior across a wide variety of robot platforms.

### Key Features of ROS 2

- **Distributed computing**: Multiple processes can communicate with each other seamlessly, whether they are running on the same system or on different robots connected via a network.
- **Language independence**: Support for multiple programming languages, with primary focus on C++ and Python.
- **Real-time support**: Enhanced support for real-time code compared to ROS 1.
- **Improved build system**: Better cross-compilation support and integration with standard build systems.
- **Platform support**: Runs on various platforms including Linux, macOS, Windows, and real-time systems.

## Why ROS 2 for Humanoid Robotics

Humanoid robots present unique challenges that make ROS 2 particularly well-suited for their development:

### 1. Complex Sensor Integration

Humanoid robots typically have numerous sensors including:
- Joint encoders for limb position feedback
- IMUs for balance and orientation
- Cameras for vision processing
- Force/torque sensors in feet and hands
- LIDAR for environment mapping

ROS 2's distributed architecture allows each sensor subsystem to run as a separate node, making the system more maintainable and fault-tolerant.

### 2. Multi-Process Architecture

Humanoid robots require coordination between many different subsystems:
- Walking pattern generation
- Balance control
- Vision processing
- Speech recognition
- Path planning

Each of these can be implemented as separate nodes that communicate through ROS 2 topics and services, providing clear interfaces and separation of concerns.

### 3. Simulation Integration

ROS 2 has excellent integration with simulation environments like Gazebo, which is crucial for humanoid robot development where real hardware testing can be expensive and potentially damaging to the robot.

## DDS (Data Distribution Service) Basics

ROS 2 uses DDS (Data Distribution Service) as its underlying communication middleware. Understanding DDS is crucial for effective ROS 2 development.

### What is DDS?

DDS is a specification from the Object Management Group (OMG) that defines a standard for data-centric publish-subscribe (DCPS) middleware. It provides a way for applications to share data in a scalable, real-time, robust, and interoperable way.

### Key DDS Concepts

#### Data-Centric Architecture

Unlike traditional message-passing systems that focus on connecting applications (application-centric), DDS is data-centric. This means the middleware itself understands the data being shared and can make intelligent decisions about routing, storage, and delivery.

#### Quality of Service (QoS) Policies

DDS provides a rich set of QoS policies that allow fine-tuning of communication behavior:

- **Reliability**: Whether messages must be delivered reliably or best-effort is acceptable
- **Durability**: Whether late-joining subscribers should receive previous messages
- **Deadline**: How often data is expected to be sent
- **Liveliness**: How to detect when publishers/subscribers are alive
- **History**: How many samples to keep for each topic

### DDS in ROS 2 Context

In ROS 2, DDS handles the low-level communication details:

- **Topics** in ROS 2 map to DDS topics
- **Services** in ROS 2 use DDS request-reply patterns
- **Parameters** use DDS data distribution
- **Actions** are built on top of services and topics

The ROS 2 middleware layer translates between ROS 2 abstractions and DDS concepts, allowing developers to work with familiar ROS 2 concepts while benefiting from DDS capabilities.

## ROS 2 Architecture Overview

### Nodes

A node is a process that performs computation. Nodes are the fundamental unit of computation in ROS 2. Each node should perform a specific, modular function.

### Topics and Messages

Topics are named buses over which nodes exchange messages. Messages are the data packets sent from publishers to subscribers over topics.

### Services

Services provide a request/reply communication pattern. A service client sends a request to a service server, which processes the request and sends back a response.

### Actions

Actions are for long-running tasks that have:
- Goal: The desired outcome
- Feedback: Status updates during execution
- Result: The final outcome

## ROS 2 Architecture Diagram

The following diagram illustrates the basic architecture of ROS 2:

```
                    ROS 2 Ecosystem
                 +------------------+
                 |   Application    |
                 |   Layer          |
                 +------------------+
                         |
                         v
                 +------------------+
                 |   Client         |
                 |   Libraries      |  (rclcpp, rclpy, etc.)
                 +------------------+
                         |
                         v
                 +------------------+
                 |   ROS 2          |
                 |   Middleware     |  (rcl, rmw)
                 +------------------+
                         |
                         v
                 +------------------+
                 |   DDS            |
                 |   Implementation |  (Fast DDS, Cyclone DDS, etc.)
                 +------------------+
                         |
                         v
                 +------------------+
                 |   Transport      |
                 |   Layer          |  (TCP/IP, UDP, Shared Memory)
                 +------------------+

                    Node Communication
                 +------------------+
                 |    Publisher     |  -----> Topic ----->  | Subscriber |
                 +------------------+                      +------------+
                         |                                       |
                 +------------------+                      +------------+
                 |    Service       |  <---- Request ----  |    Client  |
                 |    Server        |  ---- Response ----> |            |
                 +------------------+                      +------------+
```

## Code Examples: Basic ROS 2 Concepts

Here are some basic ROS 2 code examples to illustrate the concepts discussed:

### Simple Publisher Node Example

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class MinimalPublisher(Node):
    def __init__(self):
        super().__init__('minimal_publisher')
        self.publisher_ = self.create_publisher(String, 'topic', 10)
        timer_period = 0.5  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)
        self.i = 0

    def timer_callback(self):
        msg = String()
        msg.data = 'Hello World: %d' % self.i
        self.publisher_.publish(msg)
        self.get_logger().info('Publishing: "%s"' % msg.data)
        self.i += 1

def main(args=None):
    rclpy.init(args=args)
    minimal_publisher = MinimalPublisher()
    rclpy.spin(minimal_publisher)
    minimal_publisher.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

### Simple Subscriber Node Example

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class MinimalSubscriber(Node):
    def __init__(self):
        super().__init__('minimal_subscriber')
        self.subscription = self.create_subscription(
            String,
            'topic',
            self.listener_callback,
            10)
        self.subscription  # prevent unused variable warning

    def listener_callback(self, msg):
        self.get_logger().info('I heard: "%s"' % msg.data)

def main(args=None):
    rclpy.init(args=args)
    minimal_subscriber = MinimalSubscriber()
    rclpy.spin(minimal_subscriber)
    minimal_subscriber.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

### Simple Service Server Example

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
        self.get_logger().info('Incoming request\na: %d b: %d' % (request.a, request.b))
        return response

def main(args=None):
    rclpy.init(args=args)
    minimal_service = MinimalService()
    rclpy.spin(minimal_service)
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## Summary

This chapter introduced the fundamental concepts of ROS 2 and its importance for humanoid robotics. ROS 2's distributed architecture, combined with DDS as its communication middleware, provides a robust foundation for complex robotic systems.

## Next Steps

- Continue to [Chapter 2: ROS 2 Communication Model](./chapter-2-ros2-communication-model) to learn about nodes, topics, services, and actions
- Explore [Chapter 3: Robot Description with URDF](./chapter-3-robot-description-with-urdf) to understand how to describe robots for simulation and control