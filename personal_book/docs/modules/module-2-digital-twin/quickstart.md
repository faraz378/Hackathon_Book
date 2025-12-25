---
sidebar_position: 0
---

# Quickstart: Module 2 - Digital Twin Development

This quickstart guide provides immediate hands-on experience with digital twin development using Gazebo and Unity. Follow these steps to quickly set up and run your first digital twin simulation.

## Prerequisites

Before starting, ensure you have:

- **Gazebo**: Install Gazebo Garden or Harmonic
- **Unity**: Unity Hub with Unity 2022.3 LTS
- **ROS 2**: ROS 2 Humble Hawksbill
- **Unity Robotics Package**: ROS# or ROS TCP Connector
- **Basic knowledge**: Understanding of ROS 2 concepts (from Module 1)

## Step 1: Set up the Environment

### Install Required Software

1. **Install Gazebo**:
   ```bash
   # For Ubuntu
   sudo apt update
   sudo apt install gazebo libgazebo-dev
   ```

2. **Install Unity**:
   - Download Unity Hub from unity.com
   - Install Unity 2022.3 LTS or newer
   - Install Unity Robotics Package via Package Manager

3. **Verify ROS 2 Installation**:
   ```bash
   source /opt/ros/humble/setup.bash
   ros2 --version
   ```

## Step 2: Create a Simple Robot Model

Create a basic differential drive robot in URDF format:

```xml
<?xml version="1.0"?>
<robot name="quickstart_robot">
  <!-- Base link -->
  <link name="base_link">
    <visual>
      <geometry>
        <cylinder length="0.1" radius="0.1"/>
      </geometry>
      <material name="blue">
        <color rgba="0 0 1 1"/>
      </material>
    </visual>
    <collision>
      <geometry>
        <cylinder length="0.1" radius="0.1"/>
      </geometry>
    </collision>
    <inertial>
      <mass value="1"/>
      <inertia ixx="0.01" ixy="0" ixz="0" iyy="0.01" iyz="0" izz="0.02"/>
    </inertial>
  </link>

  <!-- Wheels -->
  <link name="wheel_left">
    <visual>
      <geometry>
        <cylinder length="0.05" radius="0.05"/>
      </geometry>
    </visual>
    <collision>
      <geometry>
        <cylinder length="0.05" radius="0.05"/>
      </geometry>
    </collision>
    <inertial>
      <mass value="0.1"/>
      <inertia ixx="0.001" ixy="0" ixz="0" iyy="0.001" iyz="0" izz="0.0005"/>
    </inertial>
  </link>

  <link name="wheel_right">
    <visual>
      <geometry>
        <cylinder length="0.05" radius="0.05"/>
      </geometry>
    </visual>
    <collision>
      <geometry>
        <cylinder length="0.05" radius="0.05"/>
      </geometry>
    </collision>
    <inertial>
      <mass value="0.1"/>
      <inertia ixx="0.001" ixy="0" ixz="0" iyy="0.001" iyz="0" izz="0.0005"/>
    </inertial>
  </link>

  <!-- Joints -->
  <joint name="wheel_left_joint" type="continuous">
    <parent link="base_link"/>
    <child link="wheel_left"/>
    <origin xyz="0 0.1 -0.05" rpy="1.570796 0 0"/>
    <axis xyz="0 1 0"/>
  </joint>

  <joint name="wheel_right_joint" type="continuous">
    <parent link="base_link"/>
    <child link="wheel_right"/>
    <origin xyz="0 -0.1 -0.05" rpy="1.570796 0 0"/>
    <axis xyz="0 1 0"/>
  </joint>
</robot>
```

## Step 3: Create a Gazebo World

Create a simple world file (`quickstart.world`):

```xml
<?xml version="1.0" ?>
<sdf version="1.7">
  <world name="quickstart_world">
    <physics type="ode">
      <max_step_size>0.001</max_step_size>
      <real_time_factor>1.0</real_time_factor>
      <real_time_update_rate>1000.0</real_time_update_rate>
    </physics>

    <include>
      <uri>model://ground_plane</uri>
    </include>
    <include>
      <uri>model://sun</uri>
    </include>

    <model name="quickstart_robot">
      <!-- Include your robot URDF here -->
    </model>
  </world>
</sdf>
```

## Step 4: Add Sensors

Add a simple camera sensor to your robot:

```xml
<!-- Camera link -->
<link name="camera_link">
  <visual>
    <geometry>
      <box size="0.05 0.05 0.05"/>
    </geometry>
  </visual>
</link>

<joint name="camera_joint" type="fixed">
  <parent link="base_link"/>
  <child link="camera_link"/>
  <origin xyz="0.1 0 0.05" rpy="0 0 0"/>
</joint>

<gazebo reference="camera_link">
  <sensor name="camera" type="camera">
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
    </camera>
    <plugin name="camera_controller" filename="libgazebo_ros_camera.so">
      <camera_name>quickstart/camera</camera_name>
      <image_topic_name>image_raw</image_topic_name>
      <frame_name>camera_link</frame_name>
    </plugin>
  </sensor>
</gazebo>
```

## Step 5: Launch the Simulation

1. **Start Gazebo with your robot**:
   ```bash
   gazebo quickstart.world
   ```

2. **Verify the robot appears** in the Gazebo environment

3. **Test robot control**:
   ```bash
   ros2 topic pub /quickstart_robot/cmd_vel geometry_msgs/Twist '{linear: {x: 0.5}, angular: {z: 0.2}}'
   ```

## Step 6: Set up Unity Digital Twin

1. **Create a new Unity project** or open an existing one

2. **Import the Unity Robotics Package**:
   - Window → Package Manager → Add package from git URL
   - Add: `https://github.com/Unity-Technologies/Unity-Robotics-Hub.git`

3. **Create a basic robot model** in Unity:
   - Create a cylinder for the base
   - Create two cylinders for wheels
   - Position them to match your URDF model

4. **Add a simple controller script**:

```csharp
using UnityEngine;
using Unity.Robotics.ROSTCPConnector;
using RosMessageTypes.Geometry;

public class QuickstartRobotController : MonoBehaviour
{
    public string cmdVelTopic = "/quickstart_robot/cmd_vel";

    private ROSConnection ros;

    void Start()
    {
        ros = ROSConnection.instance;
    }

    public void MoveRobot(float linearX, float angularZ)
    {
        var cmd = new TwistMsg();
        cmd.linear = new Vector3Msg(linearX, 0, 0);
        cmd.angular = new Vector3Msg(0, 0, angularZ);

        ros.Send<TwistMsg>(cmdVelTopic, cmd);
    }
}
```

## Step 7: Connect Gazebo and Unity

1. **Configure ROS TCP Connector** in Unity
2. **Ensure both systems use the same ROS master**
3. **Test communication** between systems

## Step 8: Validate the System

1. **Send commands from Unity** to move the robot in Gazebo
2. **Verify sensor data** is being published from Gazebo
3. **Check that robot states are synchronized** between systems

## Next Steps

After completing this quickstart:

1. **Explore the full module documentation** for detailed explanations
2. **Try the practical exercise** to build a complete digital twin system
3. **Experiment with different sensor types** (LiDAR, IMU, etc.)
4. **Create more complex environments** in Gazebo
5. **Enhance your Unity visualization** with better graphics and UI

## Troubleshooting

**Common Issues:**
- Robot doesn't appear: Check URDF syntax and file paths
- No communication: Verify ROS master settings and IP addresses
- Performance issues: Reduce simulation complexity or adjust parameters

For more detailed troubleshooting, refer to the complete module documentation.