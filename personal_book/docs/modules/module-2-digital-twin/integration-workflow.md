---
sidebar_position: 4
---

# Integration Workflow: Connecting Gazebo, Unity, and Sensor Simulation

## Overview

This document describes how to integrate the three main components of Module 2: Gazebo physics simulation, Unity digital twins, and sensor simulation. The integration enables comprehensive digital twin capabilities that bridge simulation and reality.

## Architecture Overview

The complete integration architecture consists of:

```
Physical Robot ↔ ROS 2 ↔ Gazebo (Physics & Sensors) ↔ ROS-TCP ↔ Unity (Digital Twin)
```

### Component Roles

- **Gazebo**: Handles physics simulation and sensor data generation
- **ROS 2**: Provides communication middleware between components
- **Unity**: Renders the digital twin and provides HRI interface
- **Physical Robot**: Real-world counterpart (when available)

## Synchronization Techniques

### Time Synchronization

Ensuring all systems operate with consistent time:

1. **Set simulation time**: In Gazebo, ensure `/use_sim_time` parameter is true
2. **Configure ROS nodes**: All nodes should use simulation time when available
3. **Unity time sync**: Use ROS TCP Connector to receive time messages

Example ROS launch configuration:

```xml
<launch>
  <!-- Start Gazebo with simulation time -->
  <include file="$(find gazebo_ros)/launch/empty_world.launch">
    <arg name="use_sim_time" value="true"/>
  </include>

  <!-- Launch robot controllers -->
  <node name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher">
    <param name="use_sim_time" value="true"/>
  </node>
</launch>
```

### State Synchronization

Maintaining consistent robot state across systems:

1. **Joint states**: Stream joint positions from Gazebo to Unity
2. **Sensor data**: Synchronize sensor readings across systems
3. **Robot pose**: Keep position and orientation consistent

## Implementation Workflow

### Phase 1: Gazebo Setup

1. **Create robot model**: Define URDF/SDF with all required sensors
2. **Configure physics**: Set appropriate parameters for realistic simulation
3. **Add sensors**: Include LiDAR, cameras, IMU, and other required sensors
4. **Test simulation**: Verify physics and sensor behavior independently

### Phase 2: ROS Bridge Configuration

1. **Set up ROS-TCP bridge**: Configure communication between ROS and Unity
2. **Define message topics**: Establish topics for joint states, sensor data, and commands
3. **Test communication**: Verify bidirectional message passing
4. **Optimize performance**: Adjust message rates and data compression

### Phase 3: Unity Digital Twin Creation

1. **Import robot model**: Create Unity representation matching Gazebo model
2. **Implement joint controllers**: Synchronize joint positions with ROS data
3. **Create sensor visualization**: Display sensor data in Unity interface
4. **Design HRI interface**: Create user interface for robot control and monitoring

### Phase 4: Integration Testing

1. **End-to-end testing**: Verify complete data flow from Gazebo to Unity
2. **Performance validation**: Ensure real-time operation with minimal latency
3. **Synchronization verification**: Confirm state consistency across systems
4. **Error handling**: Test failure scenarios and recovery procedures

## Communication Patterns

### Sensor Data Flow

```
Gazebo Sensors → ROS Topics → ROS-TCP Bridge → Unity Subscribers → Visualization
```

Example implementation:

```csharp
// Unity script to receive and visualize sensor data
using UnityEngine;
using Unity.Robotics.ROSTCPConnector;
using RosMessageTypes.Sensor;

public class SensorDataVisualizer : MonoBehaviour
{
    private ROSConnection ros;

    void Start()
    {
        ros = ROSConnection.instance;
        ros.Subscribe<LaserScanMsg>("/scan", OnLaserScanReceived);
        ros.Subscribe<ImageMsg>("/camera/image_raw", OnCameraImageReceived);
        ros.Subscribe<ImuMsg>("/imu/data", OnImuDataReceived);
    }

    void OnLaserScanReceived(LaserScanMsg scan)
    {
        // Process and visualize LiDAR data
        UpdateLidarVisualization(scan);
    }

    void OnCameraImageReceived(ImageMsg image)
    {
        // Process and display camera image
        UpdateCameraDisplay(image);
    }

    void OnImuDataReceived(ImuMsg imu)
    {
        // Process and visualize IMU data
        UpdateImuDisplay(imu);
    }

    void UpdateLidarVisualization(LaserScanMsg scan)
    {
        // Implementation for visualizing LiDAR points
    }

    void UpdateCameraDisplay(ImageMsg image)
    {
        // Implementation for displaying camera feed
    }

    void UpdateImuDisplay(ImuMsg imu)
    {
        // Implementation for displaying IMU data
    }
}
```

### Command Flow

```
Unity UI → ROS-TCP Bridge → ROS Topics → Gazebo Controllers → Robot Actuation
```

## Best Practices for Integration

### Performance Optimization

1. **Message throttling**: Limit high-frequency messages to necessary rates
2. **Data compression**: Use appropriate data formats to minimize bandwidth
3. **Efficient rendering**: Optimize Unity scenes for real-time performance
4. **Resource management**: Monitor CPU and memory usage across all systems

### Error Handling and Robustness

1. **Connection monitoring**: Detect and handle communication failures
2. **Fallback modes**: Provide safe operation when components fail
3. **Data validation**: Verify message integrity and reasonableness
4. **Graceful degradation**: Maintain functionality with partial system failures

### Debugging and Monitoring

1. **Logging**: Implement comprehensive logging across all components
2. **Visualization**: Create tools to visualize system state and data flow
3. **Performance metrics**: Monitor latency, throughput, and synchronization accuracy
4. **Health checks**: Regular verification of system components

## Practical Example: Mobile Robot Integration

### Gazebo Configuration

Create a mobile robot with differential drive and sensors:

```xml
<!-- Differential drive controller -->
<gazebo>
  <plugin name="diff_drive" filename="libgazebo_ros_diff_drive.so">
    <ros>
      <namespace>/mobile_robot</namespace>
      <remapping>cmd_vel:=cmd_vel</remapping>
      <remapping>odom:=odom</remapping>
    </ros>
    <update_rate>50</update_rate>
    <left_joint>left_wheel_joint</left_joint>
    <right_joint>right_wheel_joint</right_joint>
    <wheel_separation>0.3</wheel_separation>
    <wheel_diameter>0.1</wheel_diameter>
    <max_wheel_torque>20</max_wheel_torque>
    <max_wheel_acceleration>1.0</max_wheel_acceleration>
  </plugin>
</gazebo>
```

### Unity Integration

Create a Unity script to control and visualize the robot:

```csharp
using UnityEngine;
using Unity.Robotics.ROSTCPConnector;
using RosMessageTypes.Geometry;

public class MobileRobotController : MonoBehaviour
{
    [Header("Robot Configuration")]
    public float wheelSeparation = 0.3f;
    public float wheelRadius = 0.05f;

    [Header("ROS Communication")]
    public string cmdVelTopic = "/mobile_robot/cmd_vel";
    public string odomTopic = "/mobile_robot/odom";

    private ROSConnection ros;
    private Transform leftWheel;
    private Transform rightWheel;

    void Start()
    {
        ros = ROSConnection.instance;
        ros.Subscribe<OdometryMsg>(odomTopic, OnOdometryReceived);

        // Find wheel transforms
        leftWheel = transform.Find("LeftWheel");
        rightWheel = transform.Find("RightWheel");
    }

    public void MoveRobot(float linearX, float angularZ)
    {
        var cmd = new TwistMsg();
        cmd.linear = new Vector3Msg(linearX, 0, 0);
        cmd.angular = new Vector3Msg(0, 0, angularZ);

        ros.Send<TwistMsg>(cmdVelTopic, cmd);
    }

    void OnOdometryReceived(OdometryMsg odom)
    {
        // Update robot position in Unity based on odometry
        transform.position = new Vector3(
            (float)odom.pose.pose.position.x,
            (float)odom.pose.pose.position.y,
            (float)odom.pose.pose.position.z
        );

        transform.rotation = new Quaternion(
            (float)odom.pose.pose.orientation.x,
            (float)odom.pose.pose.orientation.y,
            (float)odom.pose.pose.orientation.z,
            (float)odom.pose.pose.orientation.w
        );
    }

    void UpdateWheelRotation(float leftVel, float rightVel)
    {
        if (leftWheel != null)
            leftWheel.Rotate(Vector3.right, leftVel * Time.deltaTime);
        if (rightWheel != null)
            rightWheel.Rotate(Vector3.right, rightVel * Time.deltaTime);
    }
}
```

## Validation and Testing

### Integration Validation Steps

1. **Component testing**: Test each component independently
2. **Pairwise integration**: Test two components at a time
3. **Full system testing**: Test complete integration workflow
4. **Performance validation**: Verify real-time operation
5. **Accuracy validation**: Compare with expected behavior

### Metrics for Success

- **Latency**: Round-trip communication time < 100ms
- **Synchronization**: State consistency within acceptable tolerance
- **Throughput**: Message delivery rate meets requirements
- **Stability**: System operates without crashes for extended periods
- **Accuracy**: Simulation behavior matches expected physics

## Troubleshooting Common Integration Issues

### Communication Issues

- **No connection**: Verify IP addresses and ports for ROS-TCP bridge
- **Message loss**: Check network bandwidth and message rates
- **Time desync**: Ensure all systems use consistent time sources

### Synchronization Problems

- **State drift**: Verify joint mapping and coordinate systems
- **Timing issues**: Check update rates and message frequency
- **Visual artifacts**: Validate transform frames and coordinate conventions

### Performance Issues

- **Low frame rate**: Optimize Unity scene complexity
- **High latency**: Reduce message frequency or data size
- **Memory issues**: Implement proper resource cleanup

## Summary

This integration workflow provides a comprehensive approach to connecting Gazebo physics simulation, Unity digital twins, and sensor simulation. By following the outlined architecture, implementation workflow, and best practices, you can create a robust digital twin system that effectively bridges simulation and reality for robotics applications.