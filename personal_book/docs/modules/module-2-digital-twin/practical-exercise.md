---
sidebar_position: 5
---

# Practical Exercise: Creating a Complete Digital Twin System

## Overview

This practical exercise will guide you through creating a complete digital twin system that integrates Gazebo physics simulation, Unity visualization, and sensor simulation. You'll build a mobile robot with LiDAR and camera sensors, visualize it in Unity, and create a user interface for monitoring and control.

## Exercise Objectives

By completing this exercise, you will:
- Set up a complete digital twin workflow
- Integrate Gazebo physics simulation with Unity visualization
- Implement sensor simulation and visualization
- Create a basic HRI interface
- Validate the system functionality

## Prerequisites

Before starting this exercise, ensure you have:
- Gazebo installed and tested
- Unity Hub and Unity 2022.3 LTS installed
- ROS 2 Humble Hawksbill installed
- Unity ROS# package installed
- Basic understanding of ROS 2 concepts

## Exercise Structure

This exercise is divided into 4 phases:

1. **Phase 1**: Gazebo Robot Setup and Physics Simulation
2. **Phase 2**: Sensor Integration in Gazebo
3. **Phase 3**: Unity Digital Twin Creation
4. **Phase 4**: ROS Integration and Validation

## Phase 1: Gazebo Robot Setup and Physics Simulation

### Task 1.1: Create a Simple Mobile Robot Model

Create a differential drive robot model in URDF format:

**File**: `~/exercise_robot.urdf`

```xml
<?xml version="1.0"?>
<robot name="exercise_robot">
  <!-- Robot base -->
  <link name="base_link">
    <visual>
      <geometry>
        <cylinder length="0.1" radius="0.15"/>
      </geometry>
      <material name="gray">
        <color rgba="0.5 0.5 0.5 1"/>
      </material>
    </visual>
    <collision>
      <geometry>
        <cylinder length="0.1" radius="0.15"/>
      </geometry>
    </collision>
    <inertial>
      <mass value="10"/>
      <inertia ixx="0.1" ixy="0" ixz="0" iyy="0.1" iyz="0" izz="0.2"/>
    </inertial>
  </link>

  <!-- Left wheel -->
  <link name="left_wheel">
    <visual>
      <geometry>
        <cylinder length="0.05" radius="0.05"/>
      </geometry>
      <material name="black">
        <color rgba="0 0 0 1"/>
      </material>
    </visual>
    <collision>
      <geometry>
        <cylinder length="0.05" radius="0.05"/>
      </geometry>
    </collision>
    <inertial>
      <mass value="1"/>
      <inertia ixx="0.001" ixy="0" ixz="0" iyy="0.001" iyz="0" izz="0.002"/>
    </inertial>
  </link>

  <!-- Right wheel -->
  <link name="right_wheel">
    <visual>
      <geometry>
        <cylinder length="0.05" radius="0.05"/>
      </geometry>
      <material name="black">
        <color rgba="0 0 0 1"/>
      </material>
    </visual>
    <collision>
      <geometry>
        <cylinder length="0.05" radius="0.05"/>
      </geometry>
    </collision>
    <inertial>
      <mass value="1"/>
      <inertia ixx="0.001" ixy="0" ixz="0" iyy="0.001" iyz="0" izz="0.002"/>
    </inertial>
  </link>

  <!-- Joints -->
  <joint name="left_wheel_joint" type="continuous">
    <parent link="base_link"/>
    <child link="left_wheel"/>
    <origin xyz="0 0.15 -0.05" rpy="1.570796 0 0"/>
    <axis xyz="0 0 1"/>
  </joint>

  <joint name="right_wheel_joint" type="continuous">
    <parent link="base_link"/>
    <child link="right_wheel"/>
    <origin xyz="0 -0.15 -0.05" rpy="1.570796 0 0"/>
    <axis xyz="0 0 1"/>
  </joint>
</robot>
```

### Task 1.2: Create a Gazebo World

Create a simple world file with your robot:

**File**: `~/exercise_world.world`

```xml
<?xml version="1.0" ?>
<sdf version="1.7">
  <world name="exercise_world">
    <!-- Physics properties -->
    <physics type="ode">
      <max_step_size>0.001</max_step_size>
      <real_time_factor>1.0</real_time_factor>
      <real_time_update_rate>1000.0</real_time_update_rate>
    </physics>

    <!-- Include models -->
    <include>
      <uri>model://ground_plane</uri>
    </include>
    <include>
      <uri>model://sun</uri>
    </include>

    <!-- Your robot -->
    <include>
      <uri>model://exercise_robot</uri>
      <pose>0 0 0.1 0 0 0</pose>
    </include>

    <!-- Add some obstacles -->
    <model name="obstacle_1">
      <pose>2 0 0.5 0 0 0</pose>
      <link name="link">
        <collision name="collision">
          <geometry>
            <box>
              <size>0.5 0.5 1.0</size>
            </box>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <box>
              <size>0.5 0.5 1.0</size>
            </box>
          </geometry>
          <material>
            <ambient>0.8 0.2 0.2 1</ambient>
            <diffuse>0.8 0.2 0.2 1</diffuse>
          </material>
        </visual>
        <inertial>
          <mass>10</mass>
          <inertia>
            <ixx>1</ixx>
            <ixy>0</ixy>
            <ixz>0</ixz>
            <iyy>1</iyy>
            <iyz>0</iyz>
            <izz>1</izz>
          </inertia>
        </inertial>
      </link>
    </model>
  </world>
</sdf>
```

### Task 1.3: Add Differential Drive Controller

Add the differential drive plugin to your URDF:

```xml
<gazebo>
  <plugin name="diff_drive" filename="libgazebo_ros_diff_drive.so">
    <ros>
      <namespace>/exercise_robot</namespace>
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

### Task 1.4: Test Physics Simulation

1. Launch Gazebo with your world:
   ```bash
   gazebo ~/exercise_world.world
   ```

2. Verify the robot appears correctly and responds to basic physics

3. Test the differential drive by publishing commands:
   ```bash
   ros2 topic pub /exercise_robot/cmd_vel geometry_msgs/Twist '{linear: {x: 0.5}, angular: {z: 0.2}}'
   ```

## Phase 2: Sensor Integration in Gazebo

### Task 2.1: Add LiDAR Sensor

Add a LiDAR sensor to your robot URDF:

```xml
<!-- LiDAR link -->
<link name="laser_link">
  <visual>
    <geometry>
      <cylinder length="0.05" radius="0.02"/>
    </geometry>
    <material name="red">
      <color rgba="1 0 0 1"/>
    </material>
  </visual>
  <collision>
    <geometry>
      <cylinder length="0.05" radius="0.02"/>
    </geometry>
  </collision>
  <inertial>
    <mass value="0.1"/>
    <inertia ixx="0.001" ixy="0" ixz="0" iyy="0.001" iyz="0" izz="0.001"/>
  </inertial>
</link>

<!-- LiDAR joint -->
<joint name="laser_joint" type="fixed">
  <parent link="base_link"/>
  <child link="laser_link"/>
  <origin xyz="0.1 0 0.05" rpy="0 0 0"/>
</joint>

<!-- LiDAR sensor -->
<gazebo reference="laser_link">
  <sensor name="laser" type="ray">
    <pose>0 0 0 0 0 0</pose>
    <visualize>true</visualize>
    <update_rate>10</update_rate>
    <ray>
      <scan>
        <horizontal>
          <samples>720</samples>
          <resolution>1</resolution>
          <min_angle>-1.570796</min_angle>
          <max_angle>1.570796</max_angle>
        </horizontal>
      </scan>
      <range>
        <min>0.10</min>
        <max>30.0</max>
        <resolution>0.01</resolution>
      </range>
    </ray>
    <plugin name="laser_controller" filename="libgazebo_ros_ray_sensor.so">
      <ros>
        <namespace>/exercise_robot</namespace>
        <remapping>~/out:=scan</remapping>
      </ros>
      <output_type>sensor_msgs/LaserScan</output_type>
    </plugin>
  </sensor>
</gazebo>
```

### Task 2.2: Add Camera Sensor

Add a camera sensor to your robot:

```xml
<!-- Camera link -->
<link name="camera_link">
  <visual>
    <geometry>
      <box size="0.05 0.05 0.05"/>
    </geometry>
    <material name="blue">
      <color rgba="0 0 1 1"/>
    </material>
  </visual>
  <collision>
    <geometry>
      <box size="0.05 0.05 0.05"/>
    </geometry>
  </collision>
  <inertial>
    <mass value="0.1"/>
    <inertia ixx="0.001" ixy="0" ixz="0" iyy="0.001" iyz="0" izz="0.001"/>
  </inertial>
</link>

<!-- Camera joint -->
<joint name="camera_joint" type="fixed">
  <parent link="base_link"/>
  <child link="camera_link"/>
  <origin xyz="0.15 0 0.05" rpy="0 0 0"/>
</joint>

<!-- Camera sensor -->
<gazebo reference="camera_link">
  <sensor name="camera" type="camera">
    <pose>0 0 0 0 0 0</pose>
    <update_rate>30</update_rate>
    <camera name="head">
      <horizontal_fov>1.047</horizontal_fov>
      <image>
        <width>640</width>
        <height>480</height>
        <format>R8G8B8</format>
      </image>
      <clip>
        <near>0.1</near>
        <far>100</far>
      </clip>
      <noise>
        <type>gaussian</type>
        <mean>0.0</mean>
        <stddev>0.007</stddev>
      </noise>
    </camera>
    <plugin name="camera_controller" filename="libgazebo_ros_camera.so">
      <camera_name>exercise_robot/camera</camera_name>
      <image_topic_name>image_raw</image_topic_name>
      <camera_info_topic_name>camera_info</camera_info_topic_name>
      <frame_name>camera_link</frame_name>
    </plugin>
  </sensor>
</gazebo>
```

### Task 2.3: Test Sensor Data

1. Launch your simulation with sensors:
   ```bash
   gazebo ~/exercise_world.world
   ```

2. Verify sensor topics are publishing:
   ```bash
   ros2 topic list | grep exercise_robot
   ```

3. Check LiDAR data:
   ```bash
   ros2 topic echo /exercise_robot/scan
   ```

4. Check camera data:
   ```bash
   ros2 run image_view image_view __ns:=/exercise_robot
   ```

## Phase 3: Unity Digital Twin Creation

### Task 3.1: Create Unity Robot Model

1. Open Unity and create a new 3D project
2. Create a new scene (File → New Scene)
3. Create the robot model:
   - Create a cylinder for the base (GameObject → 3D Object → Cylinder)
   - Scale it to match your URDF (Scale: 0.3, 0.1, 0.3)
   - Create two wheel objects for left and right wheels
   - Position wheels appropriately

4. Create a robot hierarchy:
   ```
   ExerciseRobot
   ├── Base (cylinder)
   ├── LeftWheel (cylinder)
   └── RightWheel (cylinder)
   ```

### Task 3.2: Create Joint Controller Scripts

Create a script to control the wheels based on ROS messages:

**File**: `Assets/Scripts/WheelController.cs`

```csharp
using UnityEngine;

public class WheelController : MonoBehaviour
{
    [Header("Wheel Configuration")]
    public bool isLeftWheel = true;
    public float wheelRadius = 0.05f;

    private float currentVelocity = 0f;

    public void SetWheelVelocity(float velocity)
    {
        currentVelocity = velocity;
    }

    void Update()
    {
        // Rotate the wheel based on velocity
        transform.Rotate(Vector3.right, currentVelocity * Time.deltaTime * Mathf.Rad2Deg / wheelRadius);
    }
}
```

Create a main robot controller:

**File**: `Assets/Scripts/RobotController.cs`

```csharp
using UnityEngine;

public class RobotController : MonoBehaviour
{
    [Header("Wheel References")]
    public WheelController leftWheel;
    public WheelController rightWheel;

    [Header("Robot Configuration")]
    public float wheelSeparation = 0.3f;
    public float wheelRadius = 0.05f;

    public void SetRobotVelocity(float linearX, float angularZ)
    {
        // Convert differential drive commands to wheel velocities
        float leftVel = linearX - angularZ * wheelSeparation / 2.0f;
        float rightVel = linearX + angularZ * wheelSeparation / 2.0f;

        leftWheel.SetWheelVelocity(leftVel);
        rightWheel.SetWheelVelocity(rightVel);

        // Move the robot body
        transform.Translate(Vector3.forward * linearX * Time.deltaTime);
        transform.Rotate(Vector3.up, angularZ * Time.deltaTime * Mathf.Rad2Deg);
    }
}
```

### Task 3.3: Create Sensor Visualization

Create a LiDAR visualization:

**File**: `Assets/Scripts/LidarVisualizer.cs`

```csharp
using UnityEngine;

public class LidarVisualizer : MonoBehaviour
{
    [Header("Visualization Settings")]
    public int maxPoints = 720;
    public float maxDistance = 30.0f;
    public GameObject pointPrefab;

    private GameObject[] lidarPoints;
    private LineRenderer lineRenderer;

    void Start()
    {
        InitializeLidarVisualization();
    }

    void InitializeLidarVisualization()
    {
        lidarPoints = new GameObject[maxPoints];

        for (int i = 0; i < maxPoints; i++)
        {
            lidarPoints[i] = GameObject.CreatePrimitive(PrimitiveType.Sphere);
            lidarPoints[i].transform.SetParent(transform);
            lidarPoints[i].transform.localScale = Vector3.one * 0.05f;
            lidarPoints[i].GetComponent<Renderer>().material.color = Color.red;
            lidarPoints[i].SetActive(false);
        }
    }

    public void UpdateLidarScan(float[] ranges, float angleMin, float angleMax)
    {
        float angleIncrement = (angleMax - angleMin) / ranges.Length;

        for (int i = 0; i < ranges.Length && i < maxPoints; i++)
        {
            float distance = ranges[i];

            if (distance >= 0.1f && distance <= maxDistance)
            {
                float angle = angleMin + i * angleIncrement;

                Vector3 pointPos = new Vector3(
                    distance * Mathf.Cos(angle),
                    0,
                    distance * Mathf.Sin(angle)
                );

                lidarPoints[i].transform.localPosition = pointPos;
                lidarPoints[i].SetActive(true);
            }
            else
            {
                lidarPoints[i].SetActive(false);
            }
        }
    }
}
```

### Task 3.4: Create HRI Interface

Create a simple UI for robot control:

1. Create a Canvas (GameObject → UI → Canvas)
2. Add UI elements for control:
   - Slider for linear velocity
   - Slider for angular velocity
   - Button to send commands
   - Text display for sensor data

**File**: `Assets/Scripts/RobotControlUI.cs`

```csharp
using UnityEngine;
using UnityEngine.UI;

public class RobotControlUI : MonoBehaviour
{
    [Header("UI Elements")]
    public Slider linearSlider;
    public Slider angularSlider;
    public Button sendButton;
    public Text statusText;

    [Header("Robot Controller")]
    public RobotController robotController;

    void Start()
    {
        if (sendButton != null)
            sendButton.onClick.AddListener(SendCommand);

        UpdateStatus("Ready to control robot");
    }

    void SendCommand()
    {
        float linearVel = linearSlider != null ? linearSlider.value : 0f;
        float angularVel = angularSlider != null ? angularSlider.value : 0f;

        if (robotController != null)
        {
            robotController.SetRobotVelocity(linearVel, angularVel);
        }

        UpdateStatus($"Command sent: Linear={linearVel:F2}, Angular={angularVel:F2}");
    }

    void UpdateStatus(string message)
    {
        if (statusText != null)
            statusText.text = message;
    }
}
```

## Phase 4: ROS Integration and Validation

### Task 4.1: Set up ROS-TCP Connection

1. Install the ROS TCP Connector package in Unity
2. Add the ROSConnection component to your scene
3. Configure the connection settings:
   - ROS IP: IP address of your ROS machine
   - ROS Port: Usually 10000

### Task 4.2: Create ROS Communication Scripts

Create a script to handle ROS communication:

**File**: `Assets/Scripts/ROSCommunication.cs`

```csharp
using UnityEngine;
using Unity.Robotics.ROSTCPConnector;
using Unity.Robotics.ROSTCPConnector.MessageGeneration;
using RosMessageTypes.Geometry;
using RosMessageTypes.Sensor;

public class ROSCommunication : MonoBehaviour
{
    [Header("ROS Topics")]
    public string cmdVelTopic = "/exercise_robot/cmd_vel";
    public string laserScanTopic = "/exercise_robot/scan";
    public string odomTopic = "/exercise_robot/odom";

    [Header("References")]
    public RobotController robotController;
    public LidarVisualizer lidarVisualizer;

    private ROSConnection ros;

    void Start()
    {
        ros = ROSConnection.instance;

        // Subscribe to topics
        ros.Subscribe<LaserScanMsg>(laserScanTopic, OnLaserScanReceived);
        ros.Subscribe<OdometryMsg>(odomTopic, OnOdometryReceived);
    }

    void OnLaserScanReceived(LaserScanMsg scan)
    {
        // Convert ROS message to float array
        float[] ranges = new float[scan.ranges.Length];
        for (int i = 0; i < scan.ranges.Length; i++)
        {
            ranges[i] = (float)scan.ranges[i];
        }

        // Update lidar visualization
        if (lidarVisualizer != null)
        {
            lidarVisualizer.UpdateLidarScan(ranges, (float)scan.angle_min, (float)scan.angle_max);
        }
    }

    void OnOdometryReceived(OdometryMsg odom)
    {
        // Update robot position in Unity
        if (robotController != null)
        {
            // Update position
            robotController.transform.position = new Vector3(
                (float)odom.pose.pose.position.x,
                (float)odom.pose.pose.position.y,
                (float)odom.pose.pose.position.z
            );

            // Update rotation
            robotController.transform.rotation = new Quaternion(
                (float)odom.pose.pose.orientation.x,
                (float)odom.pose.pose.orientation.y,
                (float)odom.pose.pose.orientation.z,
                (float)odom.pose.pose.orientation.w
            );
        }
    }

    public void SendVelocityCommand(float linearX, float angularZ)
    {
        var cmd = new TwistMsg();
        cmd.linear = new Vector3Msg(linearX, 0, 0);
        cmd.angular = new Vector3Msg(0, 0, angularZ);

        ros.Send<TwistMsg>(cmdVelTopic, cmd);
    }
}
```

### Task 4.3: Integrate All Components

1. Attach the ROSCommunication script to your robot
2. Connect all references in the inspector
3. Update your RobotControlUI to use ROS communication:

```csharp
// In RobotControlUI.cs, modify the SendCommand method:
void SendCommand()
{
    float linearVel = linearSlider != null ? linearSlider.value : 0f;
    float angularVel = angularSlider != null ? angularSlider.value : 0f;

    if (rosCommunication != null)
    {
        rosCommunication.SendVelocityCommand(linearVel, angularVel);
    }

    UpdateStatus($"Command sent: Linear={linearVel:F2}, Angular={angularVel:F2}");
}
```

### Task 4.4: Test Complete System

1. Start Gazebo with your robot and sensors
2. Start Unity with your digital twin
3. Verify that:
   - Robot moves in Gazebo when you send commands
   - Robot moves in Unity when it moves in Gazebo
   - LiDAR data appears in Unity visualization
   - Robot position is synchronized between systems

## Validation Criteria

### Success Criteria

Your system should meet these requirements:

1. **Robot Control**: You can control the robot from Unity UI and see it move in Gazebo
2. **State Synchronization**: Robot position is consistent between Gazebo and Unity
3. **Sensor Visualization**: LiDAR data is properly visualized in Unity
4. **Real-time Operation**: System responds in real-time (less than 100ms delay)

### Testing Procedures

1. **Movement Test**: Send commands and verify robot moves in both systems
2. **Sensor Test**: Move robot near obstacles and verify LiDAR detects them
3. **Synchronization Test**: Verify robot positions match between systems
4. **Performance Test**: Monitor frame rate and response time

## Troubleshooting Guide

### Common Issues

**Issue**: Robot doesn't move in Gazebo
- Check URDF joint names match controller configuration
- Verify ROS topics are correctly mapped
- Check Gazebo plugin is loaded

**Issue**: No sensor data in Unity
- Verify ROS topic names match between systems
- Check ROS-TCP connection is established
- Confirm message types are compatible

**Issue**: Position desynchronization
- Check time synchronization between systems
- Verify coordinate frame conventions match
- Confirm transform relationships are correct

## Conclusion

This exercise demonstrates the complete workflow for creating a digital twin system that integrates Gazebo physics simulation, Unity visualization, and sensor simulation. The system provides a foundation for more complex robotics applications and can be extended with additional sensors, more complex environments, and advanced control algorithms.

## Extension Ideas

1. **Add more sensors**: Implement IMU, GPS, or other sensor types
2. **Advanced HRI**: Create more sophisticated user interfaces
3. **Autonomous navigation**: Implement path planning and navigation
4. **Multi-robot systems**: Extend to multiple robots in the same environment
5. **VR integration**: Add virtual reality support for immersive interaction

## Resources

- [Gazebo Documentation](http://gazebosim.org/)
- [Unity Robotics Hub](https://github.com/Unity-Technologies/Unity-Robotics-Hub)
- [ROS 2 Documentation](https://docs.ros.org/en/humble/)
- [Unity Manual](https://docs.unity3d.com/Manual/index.html)