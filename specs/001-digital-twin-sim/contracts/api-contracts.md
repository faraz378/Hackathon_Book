# API Contracts: Module 2: The Digital Twin (Gazebo & Unity)

**Feature**: Module 2: The Digital Twin (Gazebo & Unity)
**Date**: 2025-12-23
**Phase**: Phase 1 - Contract Definition

## Overview

This document defines the API contracts and interface specifications that will be referenced in Module 2: The Digital Twin (Gazebo & Unity). These contracts represent the key interfaces and protocols used in Gazebo, Unity, and ROS 2 integration scenarios.

## ROS 2 Message Types (sensor_msgs)

### JointState Message
- **Topic**: `/joint_states`
- **Type**: `sensor_msgs/msg/JointState`
- **Fields**:
  - `header`: std_msgs/Header - Timestamp and frame ID
  - `name`: string[] - Joint names
  - `position`: double[] - Joint positions (radians)
  - `velocity`: double[] - Joint velocities (rad/s)
  - `effort`: double[] - Joint efforts (N/m)

### LaserScan Message
- **Topic**: `/scan` (or `/lidar/scan`)
- **Type**: `sensor_msgs/msg/LaserScan`
- **Fields**:
  - `header`: std_msgs/Header - Timestamp and frame ID
  - `angle_min`: float32 - Start angle of scan (rad)
  - `angle_max`: float32 - End angle of scan (rad)
  - `angle_increment`: float32 - Angular distance between measurements (rad)
  - `time_increment`: float32 - Time between measurements (s)
  - `scan_time`: float32 - Time between scans (s)
  - `range_min`: float32 - Minimum range (m)
  - `range_max`: float32 - Maximum range (m)
  - `ranges`: float32[] - Range data (m)
  - `intensities`: float32[] - Intensity data (optional)

### Imu Message
- **Topic**: `/imu/data` (or similar)
- **Type**: `sensor_msgs/msg/Imu`
- **Fields**:
  - `header`: std_msgs/Header - Timestamp and frame ID
  - `orientation`: geometry_msgs/Quaternion - Orientation (x,y,z,w)
  - `orientation_covariance`: double[9] - Orientation covariance
  - `angular_velocity`: geometry_msgs/Vector3 - Angular velocity (x,y,z)
  - `angular_velocity_covariance`: double[9] - Angular velocity covariance
  - `linear_acceleration`: geometry_msgs/Vector3 - Linear acceleration (x,y,z)
  - `linear_acceleration_covariance`: double[9] - Linear acceleration covariance

## ROS 2 Service Types (std_srvs)

### SetBool Service
- **Service**: `/enable` (or similar)
- **Type**: `std_srvs/srv/SetBool`
- **Request**:
  - `data`: bool - Desired state
- **Response**:
  - `success`: bool - True if successful
  - `message`: string - Additional information

## Gazebo Interfaces

### Gazebo Model States
- **Topic**: `/gazebo/model_states`
- **Type**: Custom Gazebo message
- **Content**: Pose and twist information for all models in simulation

### Gazebo Joint States
- **Topic**: `/gazebo/joint_states`
- **Type**: `sensor_msgs/JointState`
- **Content**: Joint position, velocity, and effort for all joints

## Unity-ROS Communication

### ROS# Message Types
- **Supported Types**: Standard ROS message types
- **Serialization**: JSON or binary format
- **Communication Protocol**: TCP/IP or WebSocket

### Common Unity-ROS Integration Points
1. **Joint State Subscriber**: Receive joint positions from ROS
2. **Sensor Data Publisher**: Send sensor data to ROS
3. **Command Publisher**: Send robot commands to ROS
4. **TF Publisher**: Publish transforms between Unity and ROS coordinate frames

## Coordinate Frame Conventions

### ROS Coordinate Frame
- **Right-Hand Rule**: X-forward, Y-left, Z-up
- **Units**: Meters for position, radians for rotation

### Unity Coordinate Frame
- **Left-Hand Rule**: X-right, Y-up, Z-forward
- **Units**: Meters for position, degrees/radians for rotation

### Coordinate Transformation
- Conversion required between ROS and Unity coordinate systems
- Standard transformation matrix needed for synchronization

## Validation Criteria

### Message Format Compliance
- All messages follow ROS 2 message specifications
- Field types match official definitions
- Units and conventions are properly documented

### Interface Compatibility
- Unity-ROS integration interfaces are well-defined
- Data types are compatible between systems
- Error handling is specified for each interface

### Educational Value
- Contracts are presented with clear examples
- Common usage patterns are documented
- Troubleshooting guidelines are provided