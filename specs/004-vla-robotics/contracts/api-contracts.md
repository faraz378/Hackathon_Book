# API Contracts: Module 4 - Vision-Language-Action (VLA)

## Overview
This document defines the API contracts for the Vision-Language-Action (VLA) system. These contracts describe the interfaces that students will learn to work with and implement when building VLA systems for humanoid robots.

## Voice Processing APIs

### 1. Voice-to-Text API (Whisper-based)
**Purpose**: Interface for converting voice commands to text using OpenAI Whisper

#### Endpoints

**POST /voice/transcribe**
- **Description**: Convert audio input to text using Whisper
- **Request**:
  ```json
  {
    "audio_data": "base64_encoded_audio",
    "audio_format": "string",
    "language": "string",
    "timestamp_granularities": ["segment"],
    "temperature": "float"
  }
  ```
- **Response**:
  ```json
  {
    "transcription": "string",
    "confidence": "float",
    "language": "string",
    "processing_time": "float",
    "word_timestamps": [
      {
        "word": "string",
        "start_time": "float",
        "end_time": "float"
      }
    ]
  }
  ```
- **Success Codes**: 200 (Successful transcription)
- **Error Codes**: 400 (Invalid audio format), 429 (Rate limit exceeded), 500 (Processing error)

### 2. Voice Command Parser
**Purpose**: Parse natural language voice commands into structured actions

#### Endpoints

**POST /voice/parse-command**
- **Description**: Parse natural language command into structured action sequence
- **Request**:
  ```json
  {
    "command_text": "string",
    "robot_capabilities": {
      "movements": ["array of movement types"],
      "manipulation": ["array of manipulation types"],
      "sensors": ["array of sensor types"]
    },
    "environment_context": "object"
  }
  ```
- **Response**:
  ```json
  {
    "parsed_command": {
      "intent": "string",
      "objects": ["array of object identifiers"],
      "locations": ["array of location identifiers"],
      "actions": ["array of action primitives"]
    },
    "confidence": "float",
    "action_sequence": [
      {
        "action_type": "string",
        "parameters": "object",
        "dependencies": ["array of action IDs"]
      }
    ]
  }
  ```
- **Success Codes**: 200 (Successful parsing)
- **Error Codes**: 400 (Unparsable command), 500 (Parsing error)

## LLM Cognitive Planning APIs

### 1. Cognitive Planning API
**Purpose**: Interface for converting high-level commands to action sequences using LLMs

#### Endpoints

**POST /cognitive/plan-actions**
- **Description**: Generate action sequence from natural language command
- **Request**:
  ```json
  {
    "command": "string",
    "context": {
      "environment_state": "object",
      "robot_state": "object",
      "task_history": ["array of previous actions"],
      "safety_constraints": "object"
    },
    "llm_config": {
      "model": "string",
      "temperature": "float",
      "max_tokens": "integer"
    }
  }
  ```
- **Response**:
  ```json
  {
    "action_sequence": [
      {
        "id": "string",
        "action_type": "string",
        "parameters": "object",
        "preconditions": ["array of conditions"],
        "effects": ["array of effects"],
        "confidence": "float"
      }
    ],
    "reasoning_trace": "string",
    "estimated_execution_time": "float",
    "risk_assessment": {
      "overall_risk": "enum(low, medium, high)",
      "specific_risks": ["array of risk descriptions"]
    }
  }
  ```
- **Success Codes**: 200 (Successful planning)
- **Error Codes**: 400 (Impossible command), 500 (Planning error)

### 2. Task Decomposition API
**Purpose**: Break down complex tasks into manageable subtasks

**POST /cognitive/decompose-task**
- **Description**: Decompose complex command into hierarchical task structure
- **Request**:
  ```json
  {
    "high_level_task": "string",
    "robot_profile": {
      "capabilities": ["array of capabilities"],
      "constraints": ["array of constraints"],
      "kinematic_model": "object"
    }
  }
  ```
- **Response**:
  ```json
  {
    "task_decomposition": {
      "root_task": "string",
      "subtasks": [
        {
          "id": "string",
          "description": "string",
          "type": "enum(movement, manipulation, perception, communication)",
          "prerequisites": ["array of prerequisite task IDs"],
          "success_criteria": "object",
          "estimated_duration": "float"
        }
      ],
      "dependencies": [
        {
          "from": "string",
          "to": "string",
          "type": "enum(sequential, parallel, conditional)"
        }
      ]
    }
  }
  ```

## ROS 2 Action Sequence APIs

### 1. VLA Action Interface
**Purpose**: ROS 2 action interface for Vision-Language-Action execution

#### Action Definition
```yaml
# vla_actions/action/VLAAction.action
# Goal
string command
string description
builtin_interfaces/Time deadline
---
# Result
bool success
string message
int32 total_actions
int32 completed_actions
---
# Feedback
string current_action
string current_status
float32 progress_percentage
builtin_interfaces/Time estimated_remaining_time
```

### 2. Action Sequencer API
**Purpose**: Interface for managing sequences of robot actions

#### Endpoints

**POST /actions/sequence**
- **Description**: Execute a sequence of actions on the robot
- **Request**:
  ```json
  {
    "sequence_id": "string",
    "actions": [
      {
        "action_type": "enum(move_to, pick, place, grasp, release, look_at)",
        "parameters": {
          "target_pose": {
            "position": {"x": "float", "y": "float", "z": "float"},
            "orientation": {"x": "float", "y": "float", "z": "float", "w": "float"}
          },
          "object_id": "string",
          "gripper_position": "float"
        },
        "execution_constraints": {
          "max_duration": "float",
          "safety_thresholds": "object",
          "failure_recovery": "string"
        }
      }
    ],
    "execution_options": {
      "parallel_execution": "boolean",
      "error_tolerance": "float",
      "safety_override": "boolean"
    }
  }
  ```
- **Response**:
  ```json
  {
    "execution_id": "string",
    "status": "enum(pending, executing, completed, failed, cancelled)",
    "estimated_duration": "float",
    "required_resources": ["array of resource identifiers"],
    "safety_status": "enum(safe, caution, unsafe)"
  }
  ```

**GET /actions/{execution_id}/status**
- **Description**: Get status of action sequence execution
- **Response**:
  ```json
  {
    "execution_id": "string",
    "status": "string",
    "current_action_index": "integer",
    "progress": "float",
    "elapsed_time": "float",
    "remaining_time": "float",
    "action_results": [
      {
        "action_index": "integer",
        "action_type": "string",
        "status": "enum(success, failed, skipped)",
        "details": "string",
        "timestamp": "timestamp"
      }
    ]
  }
  ```

**POST /actions/{execution_id}/control**
- **Description**: Control ongoing action sequence (pause, resume, cancel)
- **Request**:
  ```json
  {
    "command": "enum(pause, resume, cancel, skip_current)",
    "reason": "string"
  }
  ```
- **Response**:
  ```json
  {
    "status": "string",
    "affected_actions": ["array of action indices"],
    "new_state": "string"
  }
  ```

## Vision-Language Integration APIs

### 1. Perception Processing API
**Purpose**: Interface for vision-language model processing

#### Endpoints

**POST /perception/process-image**
- **Description**: Process image with vision-language model to extract semantic information
- **Request**:
  ```json
  {
    "image_data": "base64_encoded_image",
    "query": "string",
    "model_config": {
      "model_type": "enum(clip, blip, florence, custom)",
      "confidence_threshold": "float"
    }
  }
  ```
- **Response**:
  ```json
  {
    "results": [
      {
        "object_id": "string",
        "label": "string",
        "confidence": "float",
        "bbox": {
          "x_min": "float",
          "y_min": "float",
          "x_max": "float",
          "y_max": "float"
        },
        "spatial_relationships": [
          {
            "relation": "string",
            "target_object": "string"
          }
        ]
      }
    ],
    "scene_description": "string",
    "processing_time": "float"
  }
  ```

### 2. Multimodal Query API
**Purpose**: Query vision-language model with both image and text input

**POST /multimodal/query**
- **Description**: Query model with image and text to get relevant information
- **Request**:
  ```json
  {
    "image_data": "base64_encoded_image",
    "text_query": "string",
    "query_type": "enum(object_detection, spatial_reasoning, attribute_extraction, relationship_identification)",
    "model_config": {
      "model_name": "string",
      "return_features": "boolean"
    }
  }
  ```
- **Response**:
  ```json
  {
    "answer": "string",
    "confidence": "float",
    "relevant_objects": [
      {
        "object_id": "string",
        "bbox": "object",
        "attributes": "object"
      }
    ],
    "attention_map": "base64_encoded_attention_heatmap",
    "processing_time": "float"
  }
  ```

## Autonomous Humanoid Pipeline API

### 1. VLA Pipeline Orchestration
**Purpose**: Coordinate the complete Vision-Language-Action pipeline

#### Endpoints

**POST /vla/pipeline**
- **Description**: Execute complete VLA pipeline from voice command to robot action
- **Request**:
  ```json
  {
    "voice_command": "string",
    "command_metadata": {
      "priority": "enum(low, normal, high, critical)",
      "deadline": "timestamp",
      "safety_critical": "boolean"
    },
    "context": {
      "environment_map": "string",
      "robot_location": "object",
      "available_objects": ["array of object identifiers"],
      "current_task": "string"
    }
  }
  ```
- **Response**:
  ```json
  {
    "pipeline_id": "string",
    "status": "enum(initialized, processing_voice, cognitive_planning, action_execution, completed, failed)",
    "estimated_completion_time": "float",
    "safety_rating": "enum(very_safe, safe, cautious, risky, unsafe)",
    "execution_plan": {
      "voice_processing": "object",
      "cognitive_planning": "object",
      "action_sequence": "object"
    }
  }
  ```

**GET /vla/{pipeline_id}/monitor**
- **Description**: Monitor complete VLA pipeline execution
- **Response**:
  ```json
  {
    "pipeline_id": "string",
    "overall_status": "string",
    "component_statuses": {
      "voice_processor": "string",
      "cognitive_planner": "string",
      "action_sequencer": "string",
      "robot_interface": "string"
    },
    "progress_breakdown": {
      "voice_processing": "float",
      "cognitive_planning": "float",
      "action_preparation": "float",
      "action_execution": "float"
    },
    "current_component": "string",
    "last_error": "string",
    "safety_status": "object"
  }
  ```

## Humanoid Robot Platform APIs

### 1. Humanoid Control API
**Purpose**: Interface for controlling humanoid robot platform

#### Endpoints

**POST /humanoid/control**
- **Description**: Send control commands to humanoid robot
- **Request**:
  ```json
  {
    "command_type": "enum(walk, turn, step, balance, arm_control, head_control)",
    "parameters": {
      "linear_velocity": {"x": "float", "y": "float", "z": "float"},
      "angular_velocity": {"x": "float", "y": "float", "z": "float"},
      "step_target": {
        "foot": "enum(left, right)",
        "position": "object",
        "orientation": "object"
      },
      "arm_targets": [
        {
          "arm": "enum(left, right)",
          "joint_angles": ["array of floats"],
          "cartesian_target": "object"
        }
      ]
    },
    "control_config": {
      "balance_control": "boolean",
      "collision_avoidance": "boolean",
      "motion_smoothing": "boolean"
    }
  }
  ```
- **Response**:
  ```json
  {
    "command_accepted": "boolean",
    "estimated_execution_time": "float",
    "balance_status": "enum(stable, unstable, falling)",
    "collision_risk": "enum(low, medium, high)"
  }
  ```

### 2. Humanoid State API
**Purpose**: Get current state of humanoid robot

**GET /humanoid/state**
- **Response**:
  ```json
  {
    "timestamp": "timestamp",
    "pose": {
      "position": "object",
      "orientation": "object"
    },
    "joint_states": [
      {
        "joint_name": "string",
        "position": "float",
        "velocity": "float",
        "effort": "float"
      }
    ],
    "balance_state": {
      "center_of_mass": "object",
      "zero_moment_point": "object",
      "stability_margin": "float"
    },
    "sensor_data": {
      "imu": "object",
      "force_torque": "object",
      "encoders": "object"
    },
    "battery_level": "float",
    "temperature_sensors": ["array of temperature readings"]
  }
  ```

## Training Configuration API

### 1. VLA Training API
**Purpose**: Interface for training VLA models with synthetic and real data

#### Endpoints

**POST /training/vla/train**
- **Description**: Train VLA model with multimodal data
- **Request**:
  ```json
  {
    "model_type": "enum(vision_language, language_action, vision_language_action)",
    "training_data": {
      "synthetic_ratio": "float",
      "real_ratio": "float",
      "data_paths": ["array of data file paths"]
    },
    "hyperparameters": {
      "learning_rate": "float",
      "batch_size": "integer",
      "epochs": "integer",
      "weight_decay": "float"
    },
    "architecture_config": {
      "vision_backbone": "string",
      "language_backbone": "string",
      "fusion_method": "string"
    }
  }
  ```
- **Response**:
  ```json
  {
    "training_id": "string",
    "status": "enum(initialized, training, validating, completed, failed)",
    "estimated_duration": "float",
    "model_save_path": "string",
    "validation_metrics": {
      "accuracy": "float",
      "precision": "float",
      "recall": "float",
      "f1_score": "float"
    }
  }
  ```

## Error Handling

### Standard Error Response
```json
{
  "error_code": "string",
  "message": "string",
  "details": "object",
  "timestamp": "timestamp",
  "request_id": "string"
}
```

### Common Error Codes
- **400**: Bad Request - Invalid input parameters or malformed request
- **401**: Unauthorized - Missing or invalid authentication
- **403**: Forbidden - Insufficient permissions
- **404**: Not Found - Requested resource does not exist
- **409**: Conflict - Request conflicts with current state
- **422**: Unprocessable Entity - Semantic errors in request
- **429**: Too Many Requests - Rate limit exceeded
- **500**: Internal Server Error - Generic server error
- **502**: Bad Gateway - Error from upstream service (e.g., LLM API)
- **503**: Service Unavailable - Service temporarily unavailable
- **504**: Gateway Timeout - Upstream service timeout

## Authentication and Authorization

### API Keys
- Voice processing services: `X-OpenAI-API-Key`
- LLM services: `X-LLM-API-Key` (varies by provider)
- Internal services: `Authorization: Bearer <token>`

### Rate Limiting
- Voice processing: 100 requests/minute per API key
- LLM queries: 10,000 tokens/minute per API key
- Action execution: 100 actions/second per robot

## Performance Requirements

### Response Time Targets
- Voice transcription: < 500ms for 5-second audio clip
- LLM cognitive planning: < 2 seconds for simple commands
- Action sequence execution: Real-time (determined by action duration)
- Vision-language processing: < 1 second for standard resolution images
- Pipeline orchestration: < 100ms for status updates

### Throughput Requirements
- Concurrent voice processing: 10 simultaneous streams
- Action sequence execution: 100 actions/second aggregate
- VLA pipeline execution: 5 pipelines/second aggregate
- Training jobs: 3 concurrent training jobs

### Reliability Requirements
- Service availability: 99.9% uptime during operational hours
- Action execution success rate: > 95% for validated commands
- Voice recognition accuracy: > 90% in quiet environments
- Vision-language understanding: > 85% accuracy on standard benchmarks