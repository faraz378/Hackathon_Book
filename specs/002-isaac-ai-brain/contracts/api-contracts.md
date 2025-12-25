# API Contracts: Module 3 - The AI-Robot Brain (NVIDIA Isaac™)

## Overview
This document defines the API contracts and interface specifications for Module 3: The AI-Robot Brain (NVIDIA Isaac™). Since this module focuses on educational content about NVIDIA Isaac tools, the contracts describe the interfaces that students will learn to work with and implement.

## Isaac Sim APIs

### 1. Isaac Sim Simulation API
**Purpose**: Interface for controlling simulation environments and robot models

#### Endpoints

**POST /sim/start**
- **Description**: Start a new simulation instance
- **Request**:
  ```json
  {
    "environment_id": "string",
    "config_file": "string",
    "headless": "boolean",
    "render_resolution": {
      "width": "integer",
      "height": "integer"
    }
  }
  ```
- **Response**:
  ```json
  {
    "simulation_id": "string",
    "status": "string",
    "start_time": "timestamp",
    "environment_loaded": "boolean"
  }
  ```
- **Success Codes**: 200 (Started), 201 (Created)
- **Error Codes**: 400 (Invalid config), 500 (Simulation error)

**POST /sim/stop**
- **Description**: Stop a running simulation
- **Request**:
  ```json
  {
    "simulation_id": "string"
  }
  ```
- **Response**:
  ```json
  {
    "status": "string",
    "stop_time": "timestamp"
  }
  ```

**POST /sim/reset**
- **Description**: Reset simulation to initial state
- **Request**:
  ```json
  {
    "simulation_id": "string"
  }
  ```
- **Response**:
  ```json
  {
    "status": "string",
    "reset_time": "timestamp"
  }
  ```

### 2. Isaac Sim Data Collection API
**Purpose**: Interface for collecting synthetic data from simulations

#### Endpoints

**POST /data/capture**
- **Description**: Capture sensor data from simulation
- **Request**:
  ```json
  {
    "simulation_id": "string",
    "sensor_type": "enum(rgb, depth, lidar, imu)",
    "capture_config": {
      "frequency": "float",
      "format": "string",
      "compression": "string"
    }
  }
  ```
- **Response**:
  ```json
  {
    "capture_id": "string",
    "status": "string",
    "data_path": "string",
    "captured_frames": "integer"
  }
  ```

**GET /data/{capture_id}/status**
- **Description**: Get status of data capture operation
- **Response**:
  ```json
  {
    "capture_id": "string",
    "status": "string",
    "progress": "float",
    "total_frames": "integer",
    "captured_frames": "integer"
  }
  ```

## Isaac ROS APIs

### 1. Isaac ROS Perception Pipeline API
**Purpose**: Interface for GPU-accelerated perception processing

#### ROS Topics

**/isaac_ros/image_raw** (sensor_msgs/Image)
- **Description**: Raw image input for perception pipeline
- **Message Type**: sensor_msgs/Image
- **Purpose**: Input for GPU-accelerated image processing

**/isaac_ros/detections** (isaac_ros_detectnet/detection_array)
- **Description**: Object detections from perception pipeline
- **Message Type**: isaac_ros_detectnet/DetectionArray
- **Purpose**: Output of GPU-accelerated object detection

**/isaac_ros/depth_map** (sensor_msgs/Image)
- **Description**: Depth map from stereo processing
- **Message Type**: sensor_msgs/Image
- **Purpose**: Output of GPU-accelerated depth estimation

#### Services

**/isaac_ros/reconfigure_pipeline** (rcl_interfaces/SetParameters)
- **Description**: Reconfigure perception pipeline parameters
- **Request**: Parameter list for pipeline configuration
- **Response**: Configuration status

### 2. Isaac ROS Visual SLAM API
**Purpose**: Interface for GPU-accelerated visual SLAM

#### Topics

**/isaac_ros/vslam/odometry** (nav_msgs/Odometry)
- **Description**: Visual SLAM odometry output
- **Message Type**: nav_msgs/Odometry
- **Purpose**: Robot pose estimation from visual SLAM

**/isaac_ros/vslam/map** (nav_msgs/OccupancyGrid)
- **Description**: SLAM-generated map
- **Message Type**: nav_msgs/OccupancyGrid
- **Purpose**: Occupancy grid map from visual SLAM

## Nav2 Navigation APIs

### 1. Navigation Server API
**Purpose**: Interface for humanoid robot navigation

#### Actions

**/navigate_to_pose** (nav2_msgs/NavigateToPose)
- **Description**: Navigate to specified pose
- **Goal**: Target pose with frame and coordinates
- **Feedback**: Navigation progress and status
- **Result**: Success or failure with reason

**/follow_waypoints** (nav2_msgs/FollowWaypoints)
- **Description**: Follow a sequence of waypoints
- **Goal**: Array of poses to follow
- **Feedback**: Current waypoint and progress
- **Result**: Success or failure for each waypoint

#### Topics

**/goal_pose** (geometry_msgs/PoseStamped)
- **Description**: Topic for sending navigation goals
- **Message Type**: geometry_msgs/PoseStamped
- **Purpose**: Alternative to action-based navigation

**/navigation/progress** (nav2_msgs/NavigationInfo)
- **Description**: Navigation progress information
- **Message Type**: nav2_msgs/NavigationInfo
- **Purpose**: Detailed navigation metrics and progress

### 2. Costmap and Planning API
**Purpose**: Interface for navigation map and path planning

#### Topics

**/global_costmap/costmap** (nav_msgs/OccupancyGrid)
- **Description**: Global costmap for navigation
- **Message Type**: nav_msgs/OccupancyGrid
- **Purpose**: Global path planning constraints

**/local_costmap/costmap** (nav_msgs/OccupancyGrid)
- **Description**: Local costmap for navigation
- **Message Type**: nav_msgs/OccupancyGrid
- **Purpose**: Local obstacle avoidance constraints

**/plan** (nav_msgs/Path)
- **Description**: Planned path from global planner
- **Message Type**: nav_msgs/Path
- **Purpose**: Global path for navigation controller

## Isaac Sim Data Generation API

### 1. Synthetic Data Configuration API
**Purpose**: Interface for configuring synthetic data generation

#### Endpoints

**POST /synthetic/configure**
- **Description**: Configure synthetic data generation parameters
- **Request**:
  ```json
  {
    "environment_id": "string",
    "domain_randomization": {
      "lighting": "boolean",
      "textures": "boolean",
      "object_positions": "boolean"
    },
    "data_types": ["rgb", "depth", "semantic_segmentation"],
    "collection_duration": "float",
    "annotation_format": "string"
  }
  ```
- **Response**:
  ```json
  {
    "config_id": "string",
    "status": "string",
    "estimated_size": "integer"
  }
  ```

**POST /synthetic/generate**
- **Description**: Start synthetic data generation
- **Request**:
  ```json
  {
    "config_id": "string",
    "output_path": "string"
  }
  ```
- **Response**:
  ```json
  {
    "generation_id": "string",
    "status": "string",
    "estimated_completion": "timestamp"
  }
  ```

## Isaac ROS Training API

### 1. Model Training Interface API
**Purpose**: Interface for training perception models with synthetic data

#### Endpoints

**POST /training/start**
- **Description**: Start model training with specified data
- **Request**:
  ```json
  {
    "model_type": "enum(object_detection, segmentation, depth_estimation)",
    "training_data": {
      "synthetic_path": "string",
      "real_path": "string",
      "synthetic_ratio": "float"
    },
    "hyperparameters": {
      "learning_rate": "float",
      "batch_size": "integer",
      "epochs": "integer"
    }
  }
  ```
- **Response**:
  ```json
  {
    "training_id": "string",
    "status": "string",
    "estimated_duration": "float"
  }
  ```

**GET /training/{training_id}/status**
- **Description**: Get training progress status
- **Response**:
  ```json
  {
    "training_id": "string",
    "status": "string",
    "progress": "float",
    "current_epoch": "integer",
    "loss": "float",
    "accuracy": "float"
  }
  ```

## Isaac Navigation API

### 1. Navigation Configuration API
**Purpose**: Interface for configuring navigation for humanoid robots

#### Endpoints

**POST /nav/configure**
- **Description**: Configure navigation for humanoid-specific parameters
- **Request**:
  ```json
  {
    "robot_model": "string",
    "locomotion_type": "enum(bipedal, wheeled, hybrid)",
    "balance_constraints": {
      "max_tilt": "float",
      "stability_margin": "float"
    },
    "path_planning": {
      "min_step_size": "float",
      "max_step_height": "float"
    }
  }
  ```
- **Response**:
  ```json
  {
    "config_id": "string",
    "status": "string"
  }
  ```

## Error Handling

### Standard Error Response
```json
{
  "error_code": "string",
  "message": "string",
  "details": "object",
  "timestamp": "timestamp"
}
```

### Common Error Codes
- **400**: Invalid request parameters
- **404**: Resource not found
- **409**: Resource conflict (e.g., simulation already running)
- **500**: Internal server error
- **503**: Service unavailable (e.g., GPU not available)

## Authentication and Authorization
- All APIs require valid session tokens for Isaac Sim operations
- ROS topics follow standard ROS 2 security model
- Training and data generation may require NVIDIA developer account validation

## Performance Requirements
- Perception pipeline: < 33ms per frame (30 FPS)
- Navigation planning: < 100ms for path computation
- Data capture: Real-time performance matching simulation
- Training: Configurable batch processing for efficiency