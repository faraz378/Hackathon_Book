# Quickstart Guide: Module 2: The Digital Twin (Gazebo & Unity)

**Feature**: Module 2: The Digital Twin (Gazebo & Unity)
**Date**: 2025-12-23
**Phase**: Phase 1 - Quickstart Development

## Overview

This quickstart guide provides a rapid introduction to the key concepts and tools covered in Module 2: The Digital Twin (Gazebo & Unity). It's designed to give students immediate hands-on experience with the simulation environments before diving into detailed chapters.

## Prerequisites

Before starting this quickstart, ensure you have:

### System Requirements
- Operating System: Ubuntu 22.04 LTS, Windows 10/11, or macOS 12+
- RAM: 8GB minimum, 16GB recommended
- Storage: 10GB free space
- Graphics: OpenGL 3.3 compatible GPU (for Unity)

### Software Dependencies
1. **ROS 2 Humble Hawksbill** (LTS version)
   - Installation: Follow official ROS 2 installation guide
   - Environment setup: Source ROS 2 environment in shell profile

2. **Gazebo Harmonic**
   - Installation: `sudo apt install gazebo` (Ubuntu) or official installer
   - Verify: `gz --version`

3. **Unity Hub & Unity 2022.3 LTS**
   - Download from Unity website
   - Install Unity 2022.3 LTS through Unity Hub

4. **Python 3.8+** (for ROS 2 nodes)
   - Verify: `python3 --version`

5. **Git** for version control
   - Verify: `git --version`

## Quickstart Steps

### Step 1: Set Up Gazebo Environment

1. **Launch Gazebo Classic**:
   ```bash
   gazebo
   ```

2. **Or launch Gazebo Garden/Harmonic**:
   ```bash
   gz sim
   ```

3. **Load a sample world**:
   - In the GUI, select a sample world from the Insert tab
   - Or launch with a world file: `gz sim -r shapes.sdf`

### Step 2: Create a Simple Robot Model

1. **Create a basic URDF robot**:
   ```xml
   <?xml version="1.0"?>
   <robot name="simple_humanoid">
     <link name="base_link">
       <visual>
         <geometry>
           <box size="0.5 0.5 0.5"/>
         </geometry>
       </visual>
       <collision>
         <geometry>
           <box size="0.5 0.5 0.5"/>
         </geometry>
       </collision>
       <inertial>
         <mass value="1.0"/>
         <inertia ixx="0.1" ixy="0" ixz="0" iyy="0.1" iyz="0" izz="0.1"/>
       </inertial>
     </link>
   </robot>
   ```

2. **Save as `simple_humanoid.urdf`**

3. **Load in Gazebo**:
   ```bash
   gz sim -r simple_humanoid.urdf
   ```

### Step 3: Explore Unity Digital Twin

1. **Create a new Unity project**:
   - Open Unity Hub
   - Create new 3D project using 2022.3 LTS

2. **Import basic humanoid model**:
   - Download a sample humanoid model (e.g., from Mixamo or Unity Asset Store)
   - Import into Unity project

3. **Set up basic scene**:
   - Add lighting (Directional Light)
   - Add camera with appropriate positioning
   - Position humanoid model in scene

### Step 4: Connect Gazebo and Unity (Basic Synchronization)

1. **Install ROS# Unity package** (for ROS 2 communication):
   - Download ROS# from GitHub
   - Import into Unity project

2. **Create a simple ROS 2 node** to publish joint states:
   ```python
   #!/usr/bin/env python3
   import rclpy
   from rclpy.node import Node
   from sensor_msgs.msg import JointState
   import math

   class JointStatePublisher(Node):
       def __init__(self):
           super().__init__('joint_state_publisher')
           self.publisher = self.create_publisher(JointState, 'joint_states', 10)
           timer_period = 0.1  # seconds
           self.timer = self.create_timer(timer_period, self.timer_callback)
           self.i = 0

       def timer_callback(self):
           msg = JointState()
           msg.name = ['joint1']
           msg.position = [math.sin(self.i / 10.0)]
           self.publisher.publish(msg)
           self.i += 1

   def main(args=None):
       rclpy.init(args=args)
       joint_state_publisher = JointStatePublisher()
       rclpy.spin(joint_state_publisher)
       joint_state_publisher.destroy_node()
       rclpy.shutdown()

   if __name__ == '__main__':
       main()
   ```

3. **Run the node**:
   ```bash
   python3 joint_state_publisher.py
   ```

### Step 5: Simulate a Basic Sensor

1. **Add a simulated LiDAR to your URDF**:
   ```xml
   <joint name="lidar_joint" type="fixed">
     <parent link="base_link"/>
     <child link="lidar_link"/>
     <origin xyz="0 0 0.25" rpy="0 0 0"/>
   </joint>

   <link name="lidar_link">
     <visual>
       <geometry>
         <cylinder radius="0.05" length="0.05"/>
       </geometry>
     </visual>
     <collision>
       <geometry>
         <cylinder radius="0.05" length="0.05"/>
       </geometry>
     </collision>
     <inertial>
       <mass value="0.1"/>
       <inertia ixx="0.001" ixy="0" ixz="0" iyy="0.001" iyz="0" izz="0.001"/>
     </inertial>
   </link>

   <gazebo reference="lidar_link">
     <sensor type="ray" name="lidar_sensor">
       <ray>
         <scan>
           <horizontal>
             <samples>360</samples>
             <resolution>1.0</resolution>
             <min_angle>-3.14159</min_angle>
             <max_angle>3.14159</max_angle>
           </horizontal>
         </scan>
         <range>
           <min>0.1</min>
           <max>10.0</max>
           <resolution>0.01</resolution>
         </range>
       </ray>
       <plugin name="scan" filename="libgazebo_ros_ray_sensor.so">
         <ros>
           <namespace>lidar</namespace>
           <remapping>~/out:=scan</remapping>
         </ros>
         <output_type>sensor_msgs/LaserScan</output_type>
       </plugin>
     </sensor>
   </gazebo>
   ```

2. **Visualize sensor data**:
   ```bash
   ros2 run rviz2 rviz2
   # Add LaserScan display and subscribe to /lidar/scan
   ```

## Expected Outcomes

After completing this quickstart, you should be able to:

1. Launch and navigate Gazebo simulation environment
2. Create and load a basic robot model
3. Set up a simple Unity scene with a humanoid model
4. Understand the connection between Gazebo and Unity
5. Simulate a basic sensor and visualize its output

## Troubleshooting

### Common Gazebo Issues
- **Gazebo fails to launch**: Check graphics drivers and OpenGL support
- **Physics instability**: Reduce time step or adjust solver parameters
- **Model not loading**: Verify URDF syntax and file paths

### Common Unity Issues
- **Performance problems**: Reduce rendering quality or complexity
- **Import errors**: Check Unity version compatibility
- **Plugin conflicts**: Verify ROS# installation and configuration

### ROS 2 Connection Issues
- **Nodes not communicating**: Verify ROS_DOMAIN_ID and network setup
- **Missing messages**: Check topic names and permissions
- **Synchronization delays**: Optimize update rates and network configuration

## Next Steps

This quickstart provides a foundation for the detailed chapters in Module 2:

- **Chapter 1**: Deep dive into Gazebo physics simulation
- **Chapter 2**: Advanced Unity digital twin development
- **Chapter 3**: Comprehensive sensor simulation and validation

Continue with Chapter 1 to explore physics simulation in detail.