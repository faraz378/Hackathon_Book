# Troubleshooting: Module 2 Issues

This guide covers common issues and solutions for Module 2: The Digital Twin (Gazebo & Unity).

## Gazebo Issues

### Installation Problems

**Issue**: Gazebo fails to install or doesn't launch properly
- **Solution**:
  1. Ensure your system meets the minimum requirements
  2. Check for conflicting graphics drivers
  3. Install required dependencies (OpenGL 3.3+, appropriate graphics libraries)
  4. Try installing with `sudo apt install gazebo` (Ubuntu) or follow the official installation guide

**Issue**: Gazebo crashes on startup
- **Solution**:
  1. Update your graphics drivers
  2. Check that your GPU supports the required OpenGL version
  3. Try running with software rendering: `export LIBGL_ALWAYS_SOFTWARE=1`
  4. Check available RAM and ensure you have sufficient memory

### Simulation Performance

**Issue**: Physics simulation runs slowly or stutters
- **Solution**:
  1. Reduce the complexity of your world file (fewer objects, simpler meshes)
  2. Adjust physics parameters (step size, solver iterations)
  3. Disable unnecessary sensors during testing
  4. Close other resource-intensive applications

**Issue**: Physics instability or unrealistic behavior
- **Solution**:
  1. Check mass and inertia properties of your robot model
  2. Adjust physics engine parameters (solver type, step size)
  3. Verify that collision and visual meshes are properly configured
  4. Consider using smaller simulation time steps

### Model Loading Issues

**Issue**: Robot model fails to load or appears incorrectly
- **Solution**:
  1. Verify URDF/SDF file syntax using `check_urdf` tool
  2. Check that all referenced mesh files exist and have correct paths
  3. Ensure joint limits and types are properly defined
  4. Validate that material definitions are correct

## Unity Issues

### Installation and Setup

**Issue**: Unity fails to install or activate
- **Solution**:
  1. Ensure you have sufficient disk space (10+ GB recommended)
  2. Check system requirements compatibility
  3. Try running the installer as administrator
  4. Verify your Unity license is valid

**Issue**: Unity Hub doesn't recognize installed Unity versions
- **Solution**:
  1. Restart Unity Hub
  2. Manually add Unity installation path
  3. Reinstall Unity if necessary

### Robotics Package Issues

**Issue**: Unity Robotics Package fails to install
- **Solution**:
  1. Ensure you're using a compatible Unity version (2022.3 LTS recommended)
  2. Check internet connection during installation
  3. Try installing via Unity Package Manager instead of OpenUPM
  4. Verify Unity Hub and Editor are up to date

**Issue**: ROS connection fails in Unity
- **Solution**:
  1. Verify ROS master is running and accessible
  2. Check that IP addresses and ports are correctly configured
  3. Ensure firewall settings allow the connection
  4. Verify that the same middleware (Fast DDS, Cyclone DDS) is used in both ROS and Unity

### Performance Issues

**Issue**: Unity scene runs slowly or has low frame rate
- **Solution**:
  1. Reduce scene complexity and number of objects
  2. Lower graphics quality settings temporarily
  3. Optimize meshes and textures
  4. Disable unnecessary rendering effects during development

## ROS Integration Issues

### Communication Problems

**Issue**: Gazebo and ROS nodes cannot communicate
- **Solution**:
  1. Verify ROS_MASTER_URI is set correctly
  2. Check that network configuration allows communication
  3. Ensure ROS packages are sourced properly
  4. Test with simple ROS tools like `rostopic list`

**Issue**: Sensor data not publishing correctly
- **Solution**:
  1. Check Gazebo sensor plugin configuration in URDF/SDF
  2. Verify topic names match between simulation and code
  3. Test sensor topics with `rostopic echo`
  4. Check that appropriate ROS packages are installed

### Synchronization Issues

**Issue**: Time synchronization problems between Gazebo and ROS
- **Solution**:
  1. Ensure `/use_sim_time` parameter is set to true
  2. Check that simulation clock is properly configured
  3. Verify that all nodes are using simulation time when appropriate

## Sensor Simulation Issues

### LiDAR Problems

**Issue**: LiDAR data appears noisy or unrealistic
- **Solution**:
  1. Adjust LiDAR plugin parameters (range, resolution, noise)
  2. Verify that physics properties of environment objects are correct
  3. Check that collision meshes are properly defined

**Issue**: LiDAR performance is poor
- **Solution**:
  1. Reduce the number of rays or scan points
  2. Limit the range of the sensor
  3. Simplify the environment mesh complexity

### Camera Issues

**Issue**: Camera images are black or distorted
- **Solution**:
  1. Check camera plugin configuration in URDF/SDF
  2. Verify image topic is being published
  3. Check that camera parameters (resolution, focal length) are reasonable

## Common Error Messages

### Gazebo Errors
- `Error [RenderEngine.cc:748] Can't open display`: Run `gzserver` separately before `gzclient`
- `Error [ResourceManager.cc:183] Unable to find uri`: Check file paths in your world/model files
- `Warning [DARTTypes.cc:258] Invalid value [inf]`: Check mass/inertia values in URDF

### Unity Errors
- `DllNotFoundException: Unable to load DLL`: Check platform compatibility of packages
- `MissingReferenceException`: Assets may have been moved; reimport the project
- `Connection failed`: Check network settings and firewall

### ROS Errors
- `ERROR: unable to contact ROS master`: Verify ROS environment setup
- `No route to host`: Check network connectivity between systems
- `Topic does not exist`: Verify topic names and timing of publisher/subscriber startup

## General Tips

1. **Always start with simple examples** before moving to complex scenarios
2. **Check the console/logs** for detailed error messages
3. **Verify your environment** (paths, permissions, network) before troubleshooting specific issues
4. **Update to the latest stable versions** of all tools regularly
5. **Use appropriate hardware** - simulation is resource-intensive
6. **Test components individually** before integrating them together