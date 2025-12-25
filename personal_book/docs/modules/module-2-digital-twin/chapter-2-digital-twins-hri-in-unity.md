---
sidebar_position: 2
---

# Chapter 2: Digital Twins & HRI in Unity

## Introduction to Digital Twins in Robotics

A digital twin is a virtual representation of a physical system that mirrors its properties, state, behaviors, and responses in real-time. In robotics, digital twins serve as powerful tools for visualization, monitoring, control, and testing of robotic systems.

Unity, a popular game engine, has emerged as an excellent platform for creating high-fidelity digital twins for robotics applications, offering:
- High-quality 3D visualization and rendering
- Real-time simulation capabilities
- Cross-platform deployment options
- Extensive asset ecosystem
- Integration capabilities with robotics frameworks

## Human-Robot Interaction (HRI) in Unity

Human-Robot Interaction design is critical for creating intuitive interfaces that allow humans to effectively collaborate with robots. Unity provides powerful tools for:
- Creating intuitive user interfaces
- Designing interaction paradigms
- Prototyping HRI scenarios
- Testing interface designs in immersive environments

## Unity for Robotics

Unity's Robotics ecosystem includes:
- Unity Robotics Hub for seamless ROS/ROS 2 integration
- Pre-built assets and environments for robotics
- Physics simulation capabilities
- Visualization tools for sensor data
- Cross-platform deployment options

## Chapter Overview

In this chapter, we'll explore:
- Setting up Unity for robotics applications
- Creating digital twin representations
- Designing effective HRI interfaces
- Integrating Unity with ROS 2 systems
- Practical examples and use cases

## Setting up Unity for Robotics Applications

Unity is not traditionally a robotics platform, but with the right packages and configurations, it can become a powerful tool for creating digital twins and HRI interfaces. Here's how to set up Unity for robotics applications:

### Installing Required Packages

1. **Unity Hub**: Download and install Unity Hub from the Unity website
2. **Unity Editor**: Install Unity 2022.3 LTS or newer
3. **Unity Robotics Package**: Install via Package Manager or OpenUPM
4. **ROS# (ROS Sharp)**: For ROS/ROS 2 integration

### Unity Robotics Package Setup

The Unity Robotics Package provides:
- ROS TCP Connector for communication
- Sample scenes and examples
- URDF Importer for robot models
- Basic sensor simulation

To install:
1. Open Package Manager in Unity
2. Add package from git URL: `https://github.com/Unity-Technologies/Unity-Robotics-Hub.git`
3. Select the ROS TCP Connector and URDF Importer packages

### Basic Project Structure

A typical Unity robotics project includes:
- **Assets/Robots**: Robot models and prefabs
- **Assets/Scenes**: Simulation environments
- **Assets/Scripts**: ROS communication and control scripts
- **Assets/Materials**: Visual materials for robots and environments

## Creating Digital Twin Representations

A digital twin in Unity is a virtual representation that mirrors the physical robot's appearance, behavior, and state. Key components include:

### 3D Modeling and Import

Unity supports various 3D model formats:
- **FBX**: Most common format for 3D models
- **OBJ**: Simple geometry format
- **DAE**: Collada format for interchange

For robotics applications:
- Import CAD models from SolidWorks, Fusion 360, or similar
- Apply appropriate materials and textures
- Optimize mesh complexity for real-time rendering

### Robot Kinematics

Implementing robot kinematics in Unity involves:
- Setting up joint hierarchies that match the physical robot
- Configuring joint limits and properties
- Implementing forward and inverse kinematics

Example Unity script for joint control:

```csharp
using UnityEngine;

public class JointController : MonoBehaviour
{
    [Header("Joint Configuration")]
    public float minAngle = -90f;
    public float maxAngle = 90f;
    public float jointSpeed = 60f; // degrees per second

    [Header("ROS Communication")]
    public string jointTopic = "/joint_states";

    private float currentAngle = 0f;

    // Update joint position based on ROS message
    public void SetJointPosition(float angle)
    {
        currentAngle = Mathf.Clamp(angle, minAngle, maxAngle);
        transform.localRotation = Quaternion.Euler(0, currentAngle, 0);
    }

    // Get current joint position
    public float GetJointPosition()
    {
        return currentAngle;
    }
}
```

### Real-time Synchronization

To maintain synchronization between the physical robot and its digital twin:
- Stream sensor data from the physical robot to Unity
- Update the digital twin's state in real-time
- Implement interpolation for smooth motion

## Human-Robot Interaction (HRI) Design

Effective HRI design in Unity focuses on intuitive interfaces that allow humans to understand and control robotic systems.

### Interface Components

Key elements of HRI interfaces include:
- **Telemetry Displays**: Show robot status, sensor data, and system health
- **Control Panels**: Allow users to send commands to the robot
- **Visualization Tools**: Display sensor data, path planning, and environment maps
- **Feedback Systems**: Provide visual, auditory, or haptic feedback

### Unity UI for HRI

Unity's UI system provides powerful tools for creating HRI interfaces:

```csharp
using UnityEngine;
using UnityEngine.UI;

public class RobotTelemetryUI : MonoBehaviour
{
    [Header("UI Elements")]
    public Text positionText;
    public Text batteryText;
    public Text statusText;
    public Slider batterySlider;

    [Header("Robot Connection")]
    public string robotId;

    // Update UI with robot telemetry
    public void UpdateTelemetry(float x, float y, float z, float batteryLevel, string status)
    {
        positionText.text = $"Position: ({x:F2}, {y:F2}, {z:F2})";
        batteryText.text = $"Battery: {batteryLevel:F1}%";
        statusText.text = $"Status: {status}";
        batterySlider.value = batteryLevel / 100f;
    }
}
```

### Interaction Patterns

Common HRI interaction patterns in Unity:
- **Direct Manipulation**: Users can drag, rotate, or modify robot components
- **Command-based**: Users send specific commands through buttons or forms
- **Gesture-based**: Touch or motion-based interaction (for VR/AR applications)
- **Voice Commands**: Integration with speech recognition systems

## Unity-ROS Integration

Connecting Unity with ROS 2 enables bidirectional communication between the simulation and real robotics systems.

### ROS# Setup

ROS# (ROS Sharp) provides TCP-based communication between Unity and ROS:

1. **Install ROS TCP Connector** in Unity
2. **Configure IP addresses** for Unity and ROS systems
3. **Set up message publishers/subscribers** for required topics

### Message Types

Common message types for robotics applications:
- **sensor_msgs/JointState**: Robot joint positions and velocities
- **geometry_msgs/Twist**: Robot velocity commands
- **sensor_msgs/LaserScan**: LiDAR data
- **sensor_msgs/Image**: Camera images
- **nav_msgs/Odometry**: Robot position and orientation

### Sample Integration Code

```csharp
using System.Collections;
using System.Collections.Generic;
using Unity.Robotics.ROSTCPConnector;
using Unity.Robotics.ROSTCPConnector.MessageGeneration;
using UnityEngine;

public class UnityROSIntegration : MonoBehaviour
{
    private ROSConnection ros;
    private string robotTopic = "/unity_robot_control";

    void Start()
    {
        ros = ROSConnection.instance;
        ros.Subscribe<UnityRobotControlMsg>(robotTopic, OnRobotControlReceived);
    }

    void OnRobotControlReceived(UnityRobotControlMsg msg)
    {
        // Process robot control commands from ROS
        Debug.Log($"Received command: {msg.command}");

        // Update digital twin based on ROS message
        ProcessRobotCommand(msg);
    }

    void ProcessRobotCommand(UnityRobotControlMsg msg)
    {
        // Implement command processing logic
        switch(msg.command)
        {
            case "move_forward":
                // Move robot in Unity simulation
                transform.Translate(Vector3.forward * msg.value * Time.deltaTime);
                break;
            case "rotate":
                // Rotate robot
                transform.Rotate(Vector3.up, msg.value * Time.deltaTime);
                break;
        }
    }

    public void SendRobotData()
    {
        // Send robot data back to ROS
        var robotData = new UnityRobotDataMsg
        {
            position = transform.position,
            rotation = transform.rotation,
            timestamp = Time.time
        };

        ros.Send<UnityRobotDataMsg>(robotTopic + "_feedback", robotData);
    }
}
```

## Best Practices for Digital Twins

1. **Performance Optimization**: Keep Unity scenes optimized for real-time rendering
2. **Data Synchronization**: Implement robust synchronization between physical and virtual systems
3. **Error Handling**: Design systems to handle communication failures gracefully
4. **Scalability**: Design architectures that can handle multiple robots or complex environments
5. **Security**: Implement secure communication channels between systems

## Practical Examples

### Example 1: Mobile Robot Visualization
- Create a 3D model of a wheeled robot
- Implement joint controllers for wheel rotation
- Stream odometry data from ROS to update robot position
- Display sensor data like LiDAR scans in the Unity interface

### Example 2: Robotic Arm Control Interface
- Import URDF model of a robotic arm
- Implement inverse kinematics for end-effector control
- Create UI for setting target positions
- Stream joint states between ROS and Unity

## Summary

This chapter covered the fundamentals of creating digital twins in Unity for robotics applications. We explored Unity setup, digital twin creation, HRI design principles, and Unity-ROS integration techniques. These skills form the foundation for creating sophisticated simulation and visualization systems for robotics applications.

## Chapter Summary Checklist

After completing this chapter, you should be able to:
- [ ] Set up Unity for robotics applications with appropriate packages and configurations
- [ ] Create digital twin representations that accurately mirror physical robot properties
- [ ] Design effective Human-Robot Interaction interfaces using Unity UI systems
- [ ] Integrate Unity with ROS 2 systems using TCP communication protocols
- [ ] Implement best practices for digital twin development and HRI design