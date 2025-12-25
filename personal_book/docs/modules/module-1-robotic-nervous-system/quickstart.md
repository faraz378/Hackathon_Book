---
sidebar_position: 1
---

# Quickstart Guide: Getting Started with ROS 2 for Humanoid Robotics

This guide will help you set up your environment and get started with the concepts covered in Module 1.

## Prerequisites

Before starting, ensure you have:

1. **Operating System**: Ubuntu 22.04 (Jammy) or similar Linux distribution
2. **ROS 2 Installation**: Humble Hawksbill (recommended LTS version)
3. **Python**: Version 3.8 or higher
4. **Development Tools**: Git, build tools, etc.

## Installing ROS 2 Humble Hawksbill

### 1. Set Locale
```bash
locale  # Check for UTF-8
sudo apt update && sudo apt install locales
sudo locale-gen en_US.UTF-8
```

### 2. Add ROS 2 apt Repository
```bash
sudo apt update && sudo apt install curl gnupg lsb-release
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(source /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```

### 3. Install ROS 2 Packages
```bash
sudo apt update
sudo apt install ros-humble-desktop
```

### 4. Environment Setup
```bash
source /opt/ros/humble/setup.bash
```

To automatically source the ROS 2 environment in new terminals, add it to your `.bashrc`:
```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
```

## Creating Your First ROS 2 Package

### 1. Create a Workspace
```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
```

### 2. Create a Package
```bash
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python my_robot_controller --dependencies rclpy std_msgs
```

### 3. Build the Package
```bash
cd ~/ros2_ws
colcon build --packages-select my_robot_controller
source install/setup.bash
```

## Running the Example Publisher and Subscriber

### 1. Terminal 1 - Start the Publisher
```bash
source ~/ros2_ws/install/setup.bash
ros2 run my_robot_controller publisher_member_function
```

### 2. Terminal 2 - Start the Subscriber
```bash
source ~/ros2_ws/install/setup.bash
ros2 run my_robot_controller listener_member_function
```

You should see the publisher sending messages and the subscriber receiving them.

## Working with URDF

### 1. Install URDF Tools
```bash
sudo apt install ros-humble-urdf ros-humble-urdf-tutorial
```

### 2. Validate a URDF File
```bash
# If you have a URDF file, validate it:
check_urdf /path/to/your/robot.urdf
```

### 3. Visualize a URDF
```bash
# Launch robot state publisher with your URDF
ros2 run robot_state_publisher robot_state_publisher --ros-args -p robot_description:='$(cat /path/to/your/robot.urdf)'
```

## Using RViz for Visualization

### 1. Install RViz
```bash
sudo apt install ros-humble-rviz2
```

### 2. Launch RViz
```bash
rviz2
```

### 3. Add Displays
- Add a RobotModel display to visualize your URDF
- Add TF display to see transforms
- Add other displays as needed

## Testing the Communication Model

### 1. List Active Topics
```bash
ros2 topic list
```

### 2. Echo Messages on a Topic
```bash
ros2 topic echo /topic_name std_msgs/msg/String
```

### 3. Call a Service
```bash
ros2 service list
ros2 service call /service_name example_interfaces/srv/AddTwoInts "{a: 1, b: 2}"
```

## Working with Actions

### 1. List Active Actions
```bash
ros2 action list
```

### 2. Send an Action Goal
```bash
ros2 action send_goal /fibonacci example_interfaces/action/Fibonacci "{order: 5}"
```

## Creating a Simple Humanoid Controller

Here's a basic structure for a humanoid controller:

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import JointState
from trajectory_msgs.msg import JointTrajectory, JointTrajectoryPoint

class HumanoidController(Node):
    def __init__(self):
        super().__init__('humanoid_controller')

        # Publishers and subscribers
        self.joint_state_sub = self.create_subscription(
            JointState, 'joint_states', self.joint_state_callback, 10)
        self.trajectory_pub = self.create_publisher(
            JointTrajectory, 'joint_trajectory_controller/joint_trajectory', 10)

        # Timer for control loop
        self.control_timer = self.create_timer(0.05, self.control_loop)

    def joint_state_callback(self, msg):
        # Process joint state messages
        pass

    def control_loop(self):
        # Implement your control logic here
        pass

def main(args=None):
    rclpy.init(args=args)
    controller = HumanoidController()
    rclpy.spin(controller)
    controller.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## Simulation with Gazebo

### 1. Install Gazebo Harmonic
```bash
sudo apt install ros-humble-gazebo-ros
```

### 2. Launch Gazebo
```bash
gz sim
# Or for older versions:
# gazebo
```

### 3. Launch Your Robot in Simulation
```bash
# This typically involves launching a launch file that includes:
# - Robot state publisher
# - Joint state publisher
# - Gazebo simulation
# - Controllers
```

## Troubleshooting Common Issues

### Issue: "command not found"
**Solution**: Make sure you've sourced your ROS 2 installation:
```bash
source /opt/ros/humble/setup.bash
```

### Issue: Nodes can't communicate
**Solution**: Check that both terminals have sourced the ROS 2 environment and have the same `ROS_DOMAIN_ID`.

### Issue: Package not found
**Solution**: Ensure your package is built and sourced:
```bash
cd ~/ros2_ws
colcon build --packages-select your_package_name
source install/setup.bash
```

## Next Steps

Now that you have your environment set up:

1. Work through the chapters in this module to deepen your understanding
2. Try creating your own simple robot model using URDF
3. Experiment with different communication patterns
4. Explore the troubleshooting guide for more complex issues
5. Check out the resources section for advanced topics

## Validation Checklist

To ensure your setup is working correctly, verify:

- [ ] ROS 2 environment is sourced (`echo $ROS_DISTRO` shows "humble")
- [ ] You can run `ros2 topic list` without errors
- [ ] You can create and build a simple ROS 2 package
- [ ] You can run the basic publisher/subscriber example
- [ ] URDF tools are installed and working
- [ ] You can visualize the example URDF files

Once you've completed these steps, you're ready to dive deeper into the concepts covered in this module!