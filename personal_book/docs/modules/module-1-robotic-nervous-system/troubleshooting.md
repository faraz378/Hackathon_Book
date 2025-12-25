---
sidebar_position: 6
---

# Troubleshooting Common ROS 2 Issues

## Installation Issues

### Python Package Installation Problems
**Problem**: `colcon build` fails with missing dependencies
**Solution**:
1. Ensure you have installed the ROS 2 development packages:
   ```bash
   sudo apt install python3-rosdep python3-rosinstall python3-rosinstall-generator python3-wstool build-essential
   ```
2. Run rosdep to install missing dependencies:
   ```bash
   rosdep install --from-paths src --ignore-src -r -y
   ```

### Package Not Found Issues
**Problem**: `ros2 run` cannot find your package
**Solution**:
1. Make sure you've sourced your ROS 2 installation:
   ```bash
   source /opt/ros/humble/setup.bash  # Replace 'humble' with your ROS 2 version
   ```
2. If you're in a workspace, source the local setup:
   ```bash
   source install/setup.bash
   ```

## Communication Issues

### Nodes Cannot Communicate
**Problem**: Publishers and subscribers don't see each other
**Solution**:
1. Check that nodes are on the same ROS domain:
   ```bash
   echo $ROS_DOMAIN_ID  # Should be the same for communicating nodes
   ```
2. Verify network configuration if nodes are on different machines
3. Check that firewalls aren't blocking DDS traffic (typically UDP ports)

### Topic Not Receiving Messages
**Problem**: Subscriber not receiving messages from publisher
**Solution**:
1. Verify topic names match exactly (case-sensitive)
2. Check QoS profiles match between publisher and subscriber
3. Use `ros2 topic list` and `ros2 topic echo /topic_name` to verify the topic exists

## Build Issues

### CMake Build Failures
**Problem**: `colcon build` fails with CMake errors
**Solution**:
1. Clean your workspace: `rm -rf build/ install/ log/`
2. Ensure all package.xml files are properly formatted
3. Verify CMakeLists.txt has correct syntax and required dependencies

### Python Import Errors
**Problem**: Python scripts fail with import errors
**Solution**:
1. Check that your package is properly declared in setup.py
2. Ensure the package has been built and sourced
3. Verify that the module is in the correct directory structure

## URDF Issues

### Robot Model Not Loading
**Problem**: `robot_state_publisher` cannot load URDF
**Solution**:
1. Validate URDF syntax: `check_urdf /path/to/robot.urdf`
2. Ensure all mesh files referenced in URDF are accessible
3. Check that joint names and parent/child relationships are correct

### TF Transform Issues
**Problem**: Robot transforms not showing in RViz
**Solution**:
1. Verify `robot_state_publisher` is running
2. Check that joint states are being published
3. Use `ros2 run tf2_tools view_frames` to visualize the transform tree

## Performance Issues

### High CPU Usage
**Problem**: ROS 2 nodes consuming excessive CPU
**Solution**:
1. Check timer frequencies - avoid unnecessarily high rates
2. Use appropriate QoS settings (avoid TRANSIENT_LOCAL unless needed)
3. Profile your code to identify bottlenecks

### Memory Leaks
**Problem**: Memory usage increases over time
**Solution**:
1. Ensure proper cleanup in node destructors
2. Check for circular references in callbacks
3. Monitor memory usage with system tools

## Debugging Tools

### Useful Commands
- `ros2 node list` - List all active nodes
- `ros2 topic list` - List all active topics
- `ros2 service list` - List all active services
- `ros2 action list` - List all active actions
- `ros2 run rqt_graph rqt_graph` - Visualize the ROS graph
- `ros2 param list` - List parameters for a node

### Using rqt
Install and run rqt for visual debugging:
```bash
sudo apt install ros-humble-rqt ros-humble-rqt-common-plugins
rqt
```

## Simulation Issues

### Gazebo Not Starting
**Problem**: Gazebo simulation fails to launch
**Solution**:
1. Check if a display is available for GUI
2. Ensure proper GPU drivers are installed
3. Try launching with `gz sim` (newer versions) or `gazebo` (older versions)

### Robot Falls Through Ground
**Problem**: Robot model falls through the ground in simulation
**Solution**:
1. Check that collision properties are defined for links
2. Verify mass and inertia values are realistic
3. Check that physics parameters are properly configured

## Common Error Messages

### "Failed to create subscription"
This usually indicates a mismatch in message types or QoS settings. Verify that the publisher and subscriber are using compatible message types and QoS profiles.

### "Unable to load plugin"
This typically occurs when plugins are not properly exported in package.xml or the plugin library is not found. Check the plugin definition and export statements.

## Getting Help

- **ROS Answers**: https://answers.ros.org/
- **ROS Discourse**: https://discourse.ros.org/
- **GitHub Issues**: Check the relevant repository for your ROS 2 distribution
- **ROS Discord**: Join the community for real-time help

Remember to include your ROS 2 version, operating system, and a complete error message when asking for help.