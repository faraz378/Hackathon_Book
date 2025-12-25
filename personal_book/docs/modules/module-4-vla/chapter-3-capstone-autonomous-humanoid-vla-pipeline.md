# Chapter 3: Capstone: Autonomous Humanoid (VLA Pipeline)

## Complete Vision-Language-Action Pipeline Architecture

This chapter brings together all the components developed in the previous chapters to create a complete Vision-Language-Action (VLA) pipeline for autonomous humanoid robots. The VLA pipeline integrates voice processing, cognitive planning, vision-language understanding, and action execution into a unified system.

### VLA System Architecture Overview

The complete VLA pipeline consists of several interconnected components:

```
[Human Input] → [Voice Processing] → [Cognitive Planning] → [Action Execution] → [Robot Output]
                   ↓                    ↓                     ↓
              [Vision Input] ←→ [Perception] ←→ [Vision-Language Processing]
```

The system operates in a continuous loop where:
1. Voice commands are processed by the Whisper-based voice processing system
2. Visual input is processed by vision-language models
3. Cognitive planning system combines inputs to generate action sequences
4. Action execution system carries out robot actions via ROS 2
5. Feedback is collected and used for continuous operation

### System Integration Patterns

The VLA system follows several key integration patterns:

1. **Event-Driven Architecture**: Components communicate through events and messages
2. **Modular Design**: Each component can be developed and tested independently
3. **Fallback Mechanisms**: Graceful degradation when individual components fail
4. **State Synchronization**: Consistent state across all components

## ROS 2 Action Architecture for Humanoid Robots

### ROS 2 Action Server Implementation

```python
import rclpy
from rclpy.action import ActionServer, GoalResponse, CancelResponse
from rclpy.node import Node
from vla_actions.action import VLAAction
import threading
import time
import json

class VLAActionServer(Node):
    def __init__(self):
        super().__init__('vla_action_server')
        self._action_server = ActionServer(
            self,
            VLAAction,
            'vla_action',
            execute_callback=self.execute_callback,
            goal_callback=self.goal_callback,
            cancel_callback=self.cancel_callback
        )
        self.current_action = ""
        self.progress = 0.0
        self.action_sequence = []
        self.robot_state = {}

    def goal_callback(self, goal_request):
        """Accept or reject a goal"""
        self.get_logger().info(f'Received VLA goal: {goal_request.command}')
        return GoalResponse.ACCEPT

    def cancel_callback(self, goal_handle):
        """Accept or reject a cancel request"""
        self.get_logger().info('Received cancel request')
        return CancelResponse.ACCEPT

    def execute_callback(self, goal_handle):
        """Execute the complete VLA action sequence"""
        self.get_logger().info(f'Executing VLA goal: {goal_handle.request.command}')

        feedback_msg = VLAAction.Feedback()
        result = VLAAction.Result()

        try:
            # Parse the action sequence from the goal
            action_sequence_json = goal_handle.request.action_sequence
            action_sequence = json.loads(action_sequence_json)

            total_actions = len(action_sequence)
            completed_actions = 0

            for i, action_json in enumerate(action_sequence):
                if goal_handle.is_cancel_requested:
                    goal_handle.canceled()
                    result.success = False
                    result.message = 'Goal canceled'
                    return result

                action = json.loads(action_json)

                # Update feedback
                self.current_action = action.get('action_type', 'unknown')
                self.progress = (i / total_actions) * 100.0
                feedback_msg.progress_percentage = self.progress
                feedback_msg.current_action = self.current_action
                goal_handle.publish_feedback(feedback_msg)

                # Execute the action
                action_success = self.execute_single_action(action)

                if not action_success:
                    goal_handle.abort()
                    result.success = False
                    result.message = f'Action failed: {action}'
                    return result

                completed_actions += 1
                time.sleep(0.1)  # Small delay between actions

            # Complete successfully
            goal_handle.succeed()
            result.success = True
            result.message = f'Completed {completed_actions}/{total_actions} actions'
            result.total_actions = total_actions
            result.completed_actions = completed_actions
            return result

        except Exception as e:
            self.get_logger().error(f'Error executing VLA action: {str(e)}')
            goal_handle.abort()
            result.success = False
            result.message = f'Execution error: {str(e)}'
            return result

    def execute_single_action(self, action):
        """Execute a single action based on its type"""
        action_type = action.get('action_type', '')

        try:
            if action_type == 'move_to':
                return self.execute_move_to_action(action)
            elif action_type == 'pick_object':
                return self.execute_pick_action(action)
            elif action_type == 'place_object':
                return self.execute_place_action(action)
            elif action_type == 'look_at':
                return self.execute_look_at_action(action)
            elif action_type == 'speak':
                return self.execute_speak_action(action)
            else:
                self.get_logger().warn(f'Unknown action type: {action_type}')
                return False
        except Exception as e:
            self.get_logger().error(f'Error executing action {action_type}: {str(e)}')
            return False

    def execute_move_to_action(self, action):
        """Execute move_to action"""
        # Implementation for navigation
        target = action.get('parameters', {}).get('target', '')
        coordinates = action.get('parameters', {}).get('coordinates', [])

        # This would use Nav2 for navigation
        self.get_logger().info(f'Moving to: {target} at {coordinates}')
        return True

    def execute_pick_action(self, action):
        """Execute pick_object action"""
        # Implementation for manipulation
        object_name = action.get('parameters', {}).get('object', '')

        # This would use MoveIt2 for manipulation
        self.get_logger().info(f'Picking object: {object_name}')
        return True

    def execute_place_action(self, action):
        """Execute place_object action"""
        # Implementation for manipulation
        object_name = action.get('parameters', {}).get('object', '')
        location = action.get('parameters', {}).get('location', '')

        # This would use MoveIt2 for manipulation
        self.get_logger().info(f'Placing {object_name} at {location}')
        return True

    def execute_look_at_action(self, action):
        """Execute look_at action"""
        # Implementation for head/pan-tilt control
        target = action.get('parameters', {}).get('target', '')

        self.get_logger().info(f'Looking at: {target}')
        return True

    def execute_speak_action(self, action):
        """Execute speak action"""
        # Implementation for text-to-speech
        text = action.get('parameters', {}).get('text', '')

        self.get_logger().info(f'Speaking: {text}')
        return True
```

### Action Client Implementation

```python
import rclpy
from rclpy.action import ActionClient
from rclpy.node import Node
from vla_actions.action import VLAAction
import json
import time

class VLAActionClient(Node):
    def __init__(self):
        super().__init__('vla_action_client')
        self._action_client = ActionClient(self, VLAAction, 'vla_action')

    def send_vla_command(self, command: str, action_sequence: list):
        """Send a VLA command with action sequence"""
        goal_msg = VLAAction.Goal()
        goal_msg.command = command
        goal_msg.action_sequence = [json.dumps(action) for action in action_sequence]

        self.get_logger().info(f'Waiting for action server...')
        self._action_client.wait_for_server()

        self.get_logger().info(f'Sending goal...')
        goal_future = self._action_client.send_goal_async(
            goal_msg,
            feedback_callback=self.feedback_callback
        )

        goal_future.add_done_callback(self.goal_response_callback)

    def goal_response_callback(self, future):
        """Handle goal response"""
        goal_handle = future.result()
        if not goal_handle.accepted:
            self.get_logger().info('Goal rejected')
            return

        self.get_logger().info('Goal accepted')
        result_future = goal_handle.get_result_async()
        result_future.add_done_callback(self.result_callback)

    def feedback_callback(self, feedback_msg):
        """Handle feedback"""
        feedback = feedback_msg.feedback
        self.get_logger().info(
            f'Feedback: {feedback.current_action} - {feedback.progress_percentage:.1f}%'
        )

    def result_callback(self, future):
        """Handle result"""
        result = future.result().result
        self.get_logger().info(f'Result: {result.message}')
```

## Vision-Language Integration for Humanoid Control

### Vision-Language Model Integration

```python
import cv2
import numpy as np
import torch
from transformers import CLIPProcessor, CLIPModel
import json

class VisionLanguageProcessor:
    def __init__(self, model_name="openai/clip-vit-base-patch32"):
        """Initialize vision-language processor"""
        self.model = CLIPModel.from_pretrained(model_name)
        self.processor = CLIPProcessor.from_pretrained(model_name)

    def process_image_with_text(self, image_path: str, text_query: str) -> Dict:
        """
        Process image with text query to extract relevant information
        """
        # Load and process image
        image = cv2.imread(image_path)
        image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

        # Process with CLIP
        inputs = self.processor(
            text=[text_query],
            images=[image_rgb],
            return_tensors="pt",
            padding=True
        )

        outputs = self.model(**inputs)
        logits_per_image = outputs.logits_per_image
        probs = logits_per_image.softmax(dim=1)

        return {
            "confidence": float(probs[0][0]),
            "text_query": text_query,
            "image_path": image_path,
            "relevance_score": float(probs[0][0])
        }

    def detect_objects_in_image(self, image_path: str, object_list: List[str]) -> List[Dict]:
        """
        Detect specific objects in an image
        """
        image = cv2.imread(image_path)
        image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

        inputs = self.processor(
            text=object_list,
            images=[image_rgb],
            return_tensors="pt",
            padding=True
        )

        outputs = self.model(**inputs)
        logits_per_image = outputs.logits_per_image
        probs = logits_per_image.softmax(dim=1)

        results = []
        for i, obj in enumerate(object_list):
            results.append({
                "object": obj,
                "confidence": float(probs[0][i]),
                "image_path": image_path
            })

        # Sort by confidence
        results.sort(key=lambda x: x['confidence'], reverse=True)
        return results

    def spatial_reasoning(self, image_path: str, spatial_query: str) -> Dict:
        """
        Perform spatial reasoning on image content
        """
        # Example: "Find the red box to the left of the blue chair"
        image = cv2.imread(image_path)
        image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

        # This would involve more complex processing
        # For now, return basic spatial information
        height, width, _ = image.shape

        return {
            "query": spatial_query,
            "image_dimensions": {"height": height, "width": width},
            "spatial_analysis": "Basic spatial analysis completed"
        }
```

### Object Detection and Localization

```python
import cv2
import numpy as np
from typing import List, Dict, Tuple

class ObjectDetector:
    def __init__(self):
        """Initialize object detection system"""
        # For this example, we'll use a basic OpenCV-based approach
        # In practice, you might use YOLO, Detectron2, or other advanced models
        pass

    def detect_objects(self, image_path: str, confidence_threshold: float = 0.5) -> List[Dict]:
        """
        Detect objects in an image with bounding boxes and confidence scores
        """
        image = cv2.imread(image_path)
        height, width, _ = image.shape

        # Placeholder implementation - in practice, use a trained object detection model
        # This is a simplified example for demonstration
        detections = [
            {
                "object": "box",
                "confidence": 0.85,
                "bbox": {"x_min": 100, "y_min": 150, "x_max": 200, "y_max": 250},
                "center": {"x": 150, "y": 200},
                "size": {"width": 100, "height": 100}
            },
            {
                "object": "chair",
                "confidence": 0.78,
                "bbox": {"x_min": 300, "y_min": 100, "x_max": 450, "y_max": 300},
                "center": {"x": 375, "y": 200},
                "size": {"width": 150, "height": 200}
            }
        ]

        # Filter by confidence threshold
        filtered_detections = [d for d in detections if d['confidence'] >= confidence_threshold]
        return filtered_detections

    def find_object_by_description(self, image_path: str, description: str) -> Dict:
        """
        Find an object in an image based on a text description
        """
        # This would integrate with vision-language models
        # For now, return a mock result
        all_detections = self.detect_objects(image_path)

        # In a real implementation, you would use CLIP or similar to match description
        # to detected objects
        matching_objects = [obj for obj in all_detections
                          if description.lower() in obj['object'].lower()]

        if matching_objects:
            return matching_objects[0]  # Return the first match
        else:
            return {"error": f"No object matching '{description}' found"}
```

## Complete VLA Pipeline Orchestration

### VLA Pipeline Manager

```python
import threading
import queue
import time
from typing import Dict, List, Any
import json

class VLAPipelineManager:
    def __init__(self, llm_client, vision_processor, action_client):
        self.llm_client = llm_client
        self.vision_processor = vision_processor
        self.action_client = action_client

        self.command_queue = queue.Queue()
        self.pipeline_status = {}
        self.active_pipelines = {}

        # Start pipeline processing thread
        self.pipeline_thread = threading.Thread(target=self.pipeline_worker, daemon=True)
        self.pipeline_thread.start()

    def process_vla_command(self, command: str, image_path: str = None) -> str:
        """
        Process a complete VLA command from voice to action
        """
        pipeline_id = f"vla_{int(time.time())}"

        # Initialize pipeline status
        self.pipeline_status[pipeline_id] = {
            "status": "initialized",
            "start_time": time.time(),
            "progress": 0.0,
            "command": command,
            "image_path": image_path
        }

        # Add to processing queue
        self.command_queue.put({
            "pipeline_id": pipeline_id,
            "command": command,
            "image_path": image_path
        })

        return pipeline_id

    def pipeline_worker(self):
        """
        Background worker to process VLA pipelines
        """
        while True:
            try:
                command_data = self.command_queue.get(timeout=1.0)
                self.execute_pipeline(command_data)
                self.command_queue.task_done()
            except queue.Empty:
                continue

    def execute_pipeline(self, command_data: Dict):
        """
        Execute the complete VLA pipeline
        """
        pipeline_id = command_data["pipeline_id"]
        command = command_data["command"]
        image_path = command_data["image_path"]

        self.update_pipeline_status(pipeline_id, "voice_processing", 0.1)

        # Step 1: Process voice command with LLM
        try:
            cognitive_plan = self.process_voice_command(command)
        except Exception as e:
            self.update_pipeline_status(pipeline_id, "failed", 0.0, f"Voice processing failed: {str(e)}")
            return

        self.update_pipeline_status(pipeline_id, "vision_processing", 0.3)

        # Step 2: Process visual information if available
        vision_data = {}
        if image_path:
            try:
                vision_data = self.process_vision_data(image_path, command)
            except Exception as e:
                self.get_logger().warn(f"Vision processing failed: {str(e)}")
                vision_data = {}

        self.update_pipeline_status(pipeline_id, "action_planning", 0.6)

        # Step 3: Integrate voice and vision data for action planning
        try:
            action_sequence = self.integrate_and_plan(cognitive_plan, vision_data)
        except Exception as e:
            self.update_pipeline_status(pipeline_id, "failed", 0.0, f"Action planning failed: {str(e)}")
            return

        self.update_pipeline_status(pipeline_id, "action_execution", 0.8)

        # Step 4: Execute the action sequence
        try:
            execution_result = self.execute_action_sequence(action_sequence)
            self.update_pipeline_status(pipeline_id, "completed", 1.0, f"Success: {execution_result}")
        except Exception as e:
            self.update_pipeline_status(pipeline_id, "failed", 0.0, f"Execution failed: {str(e)}")

    def process_voice_command(self, command: str) -> Dict:
        """
        Process voice command using LLM cognitive planning
        """
        prompt = f"""
Process the following human command for a humanoid robot:

COMMAND: "{command}"

Convert this command into a structured cognitive plan with:
1. Main objective identification
2. Required actions in sequence
3. Environmental considerations
4. Safety constraints

Output in JSON format:
{{
    "command_analysis": "Analysis of the command",
    "main_objective": "Primary goal",
    "required_actions": [
        {{
            "action_type": "move_to|pick_object|place_object|look_at|speak",
            "parameters": {{"target": "object or location"}},
            "description": "What this action does"
        }}
    ],
    "environmental_considerations": ["list of considerations"],
    "safety_constraints": ["list of safety requirements"]
}}
"""
        response = self.llm_client.generate_response(prompt)

        try:
            return json.loads(response)
        except json.JSONDecodeError:
            # Try to extract JSON from response
            import re
            json_match = re.search(r'\{.*\}', response, re.DOTALL)
            if json_match:
                return json.loads(json_match.group())
            else:
                raise ValueError(f"Could not parse JSON from response: {response}")

    def process_vision_data(self, image_path: str, command: str) -> Dict:
        """
        Process visual data to extract relevant information for the command
        """
        # Extract objects relevant to the command
        command_keywords = command.lower().split()
        potential_objects = [word for word in command_keywords if len(word) > 2]  # Filter short words

        object_detections = self.vision_processor.detect_objects_in_image(image_path, potential_objects)

        # Perform spatial reasoning based on command
        spatial_analysis = self.vision_processor.spatial_reasoning(image_path, command)

        return {
            "object_detections": object_detections,
            "spatial_analysis": spatial_analysis,
            "image_path": image_path,
            "command_relevance": "Objects relevant to command"
        }

    def integrate_and_plan(self, cognitive_plan: Dict, vision_data: Dict) -> List[Dict]:
        """
        Integrate cognitive plan and vision data to create executable action sequence
        """
        action_sequence = []

        # Enhance cognitive plan with vision data
        for action in cognitive_plan.get("required_actions", []):
            enhanced_action = action.copy()

            # If the action involves an object, try to locate it in the vision data
            if action.get("action_type") in ["pick_object", "place_object", "look_at"]:
                target_object = action.get("parameters", {}).get("target", "")

                # Find the object in vision data
                for detection in vision_data.get("object_detections", []):
                    if target_object.lower() in detection["object"].lower():
                        enhanced_action["parameters"]["location"] = detection.get("center", {})
                        enhanced_action["parameters"]["confidence"] = detection.get("confidence", 0.0)
                        break

            action_sequence.append(enhanced_action)

        return action_sequence

    def execute_action_sequence(self, action_sequence: List[Dict]) -> str:
        """
        Execute the action sequence via ROS 2
        """
        # Send action sequence to ROS 2 action client
        command = "VLA pipeline execution"
        self.action_client.send_vla_command(command, action_sequence)

        # Wait for completion or timeout
        start_time = time.time()
        timeout = 300  # 5 minutes timeout

        while time.time() - start_time < timeout:
            time.sleep(1)  # Check status periodically
            # In a real implementation, you would check actual execution status
            # For this example, we'll assume success after a short wait
            if len(action_sequence) > 0:
                break

        return f"Executed {len(action_sequence)} actions successfully"

    def update_pipeline_status(self, pipeline_id: str, status: str, progress: float, message: str = ""):
        """
        Update the status of a VLA pipeline
        """
        if pipeline_id in self.pipeline_status:
            self.pipeline_status[pipeline_id].update({
                "status": status,
                "progress": progress,
                "message": message,
                "timestamp": time.time()
            })

    def get_pipeline_status(self, pipeline_id: str) -> Dict:
        """
        Get the status of a specific pipeline
        """
        return self.pipeline_status.get(pipeline_id, {"error": "Pipeline not found"})
```

## Humanoid Robot Platform Integration

### Humanoid Control API

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import JointState
from geometry_msgs.msg import Pose, Twist
from std_msgs.msg import Float64MultiArray
import numpy as np

class HumanoidController(Node):
    def __init__(self):
        super().__init__('humanoid_controller')

        # Publishers for different control interfaces
        self.joint_cmd_pub = self.create_publisher(Float64MultiArray, '/joint_group_position_controller/commands', 10)
        self.cmd_vel_pub = self.create_publisher(Twist, '/cmd_vel', 10)
        self.head_cmd_pub = self.create_publisher(Float64MultiArray, '/head_controller/commands', 10)

        # Subscribers for state feedback
        self.joint_state_sub = self.create_subscription(JointState, '/joint_states', self.joint_state_callback, 10)
        self.odom_sub = self.create_subscription(Pose, '/odom', self.odom_callback, 10)

        self.current_joint_states = JointState()
        self.current_pose = Pose()

    def joint_state_callback(self, msg: JointState):
        """Update current joint states"""
        self.current_joint_states = msg

    def odom_callback(self, msg: Pose):
        """Update current pose"""
        self.current_pose = msg

    def move_to_pose(self, target_pose: Dict, duration: float = 5.0):
        """
        Move humanoid to a target pose with balance control
        """
        # Implementation for humanoid locomotion
        # This would involve complex balance control and gait planning
        command = Twist()
        command.linear.x = target_pose.get('linear_x', 0.0)
        command.angular.z = target_pose.get('angular_z', 0.0)

        self.cmd_vel_pub.publish(command)

        return True

    def move_arm(self, arm: str, joint_positions: List[float]):
        """
        Move humanoid arm to specified joint positions
        """
        cmd_msg = Float64MultiArray()
        cmd_msg.data = joint_positions

        if arm.lower() == 'left':
            self.joint_cmd_pub.publish(cmd_msg)  # Would use specific left arm topic
        elif arm.lower() == 'right':
            self.joint_cmd_pub.publish(cmd_msg)  # Would use specific right arm topic

        return True

    def move_head(self, pan: float, tilt: float):
        """
        Move humanoid head to specified pan and tilt angles
        """
        cmd_msg = Float64MultiArray()
        cmd_msg.data = [pan, tilt]

        self.head_cmd_pub.publish(cmd_msg)
        return True

    def grasp_object(self, arm: str, gripper_position: float):
        """
        Control gripper to grasp an object
        """
        # Implementation for gripper control
        return True

    def get_robot_state(self) -> Dict:
        """
        Get current state of the humanoid robot
        """
        return {
            "joint_states": {
                "names": list(self.current_joint_states.name),
                "positions": list(self.current_joint_states.position),
                "velocities": list(self.current_joint_states.velocity),
                "efforts": list(self.current_joint_states.effort)
            },
            "pose": {
                "position": {
                    "x": self.current_pose.position.x,
                    "y": self.current_pose.position.y,
                    "z": self.current_pose.position.z
                },
                "orientation": {
                    "x": self.current_pose.orientation.x,
                    "y": self.current_pose.orientation.y,
                    "z": self.current_pose.orientation.z,
                    "w": self.current_pose.orientation.w
                }
            },
            "timestamp": self.get_clock().now().to_msg()
        }
```

### Safety and Balance Control

```python
class SafetyAndBalanceController:
    def __init__(self, humanoid_controller):
        self.humanoid_controller = humanoid_controller
        self.balance_threshold = 0.1  # meters
        self.collision_threshold = 0.5  # meters

    def check_balance(self) -> Dict:
        """
        Check current balance state of humanoid
        """
        # This would interface with IMU and force/torque sensors
        # For simulation, return mock data
        return {
            "center_of_mass": {"x": 0.0, "y": 0.0, "z": 0.8},
            "zero_moment_point": {"x": 0.0, "y": 0.0},
            "stability_margin": 0.15,
            "is_balanced": True
        }

    def check_collision_risk(self, target_action: Dict) -> Dict:
        """
        Check if the target action poses collision risks
        """
        # This would interface with navigation stack and obstacle detection
        return {
            "collision_risk": "low",
            "safe_to_proceed": True,
            "recommended_action": "proceed"
        }

    def validate_action_sequence(self, action_sequence: List[Dict]) -> List[str]:
        """
        Validate an action sequence for safety
        """
        safety_violations = []

        for i, action in enumerate(action_sequence):
            # Check balance after each action
            balance_check = self.check_balance()
            if not balance_check["is_balanced"]:
                safety_violations.append(f"Action {i}: Balance would be compromised")

            # Check collision risk
            collision_check = self.check_collision_risk(action)
            if not collision_check["safe_to_proceed"]:
                safety_violations.append(f"Action {i}: Collision risk detected")

        return safety_violations

    def emergency_stop(self):
        """
        Execute emergency stop procedures
        """
        # Stop all movement
        stop_cmd = Twist()
        self.humanoid_controller.cmd_vel_pub.publish(stop_cmd)

        # Return to safe posture
        # Implementation would move joints to safe positions
        pass
```

## Implementation Examples

### Complete VLA System Integration

```python
class CompleteVLASystem:
    def __init__(self):
        # Initialize all components
        self.llm_client = OpenAILLMClient()  # From Chapter 2
        self.vision_processor = VisionLanguageProcessor()  # From this chapter
        self.object_detector = ObjectDetector()

        # Initialize ROS 2 components
        rclpy.init()
        self.action_client = VLAActionClient()
        self.humanoid_controller = HumanoidController()
        self.safety_controller = SafetyAndBalanceController(self.humanoid_controller)

        # Initialize pipeline manager
        self.pipeline_manager = VLAPipelineManager(
            self.llm_client,
            self.vision_processor,
            self.action_client
        )

    def execute_complete_vla_pipeline(self, voice_command: str, image_path: str = None) -> Dict:
        """
        Execute the complete VLA pipeline from voice command to robot action
        """
        result = {
            "pipeline_id": "",
            "success": False,
            "steps": {},
            "final_result": ""
        }

        try:
            # Step 1: Process voice command
            result["steps"]["voice_processing"] = "started"
            cognitive_plan = self.pipeline_manager.process_voice_command(voice_command)
            result["steps"]["voice_processing"] = "completed"

            # Step 2: Process visual data if available
            vision_data = {}
            if image_path:
                result["steps"]["vision_processing"] = "started"
                vision_data = self.pipeline_manager.process_vision_data(image_path, voice_command)
                result["steps"]["vision_processing"] = "completed"

            # Step 3: Validate safety
            result["steps"]["safety_validation"] = "started"
            action_sequence = self.pipeline_manager.integrate_and_plan(cognitive_plan, vision_data)
            safety_violations = self.safety_controller.validate_action_sequence(action_sequence)

            if safety_violations:
                result["steps"]["safety_validation"] = f"violations: {safety_violations}"
                return result

            result["steps"]["safety_validation"] = "passed"

            # Step 4: Execute action sequence
            result["steps"]["action_execution"] = "started"
            execution_result = self.pipeline_manager.execute_action_sequence(action_sequence)
            result["steps"]["action_execution"] = "completed"

            # Step 5: Monitor execution
            result["steps"]["monitoring"] = "started"
            # In a real implementation, monitor execution progress
            result["steps"]["monitoring"] = "completed"

            result["success"] = True
            result["final_result"] = execution_result
            result["pipeline_id"] = f"vla_{int(time.time())}"

        except Exception as e:
            result["success"] = False
            result["error"] = str(e)
            self.safety_controller.emergency_stop()

        return result

    def run_example_scenarios(self):
        """
        Run example VLA scenarios to demonstrate the complete system
        """
        scenarios = [
            {
                "name": "Object Retrieval",
                "command": "Go to the table and bring me the red cup",
                "image_path": "table_scene.jpg"  # Would be actual image path
            },
            {
                "name": "Navigation and Manipulation",
                "command": "Move to the kitchen and open the refrigerator door",
                "image_path": "kitchen_scene.jpg"  # Would be actual image path
            },
            {
                "name": "Social Interaction",
                "command": "Approach the person and ask them how they are doing",
                "image_path": "room_with_person.jpg"  # Would be actual image path
            }
        ]

        results = []
        for scenario in scenarios:
            print(f"Running scenario: {scenario['name']}")
            result = self.execute_complete_vla_pipeline(
                scenario["command"],
                scenario.get("image_path")
            )
            results.append({
                "scenario": scenario["name"],
                "result": result
            })
            print(f"Completed: {result['success']}")
            print("---")

        return results

# Example usage
def main():
    # Create and run the complete VLA system
    vla_system = CompleteVLASystem()

    # Example: Process a voice command with optional visual input
    result = vla_system.execute_complete_vla_pipeline(
        "Pick up the blue box from the table",
        "living_room.jpg"  # Optional visual input
    )

    print(f"Pipeline result: {result}")

    # Run example scenarios
    scenario_results = vla_system.run_example_scenarios()
    print(f"Completed {len(scenario_results)} scenarios")

if __name__ == "__main__":
    main()
```

### Real-time VLA Pipeline Monitoring

```python
import threading
import time
from typing import Callable

class VLAPipelineMonitor:
    def __init__(self, pipeline_manager: VLAPipelineManager):
        self.pipeline_manager = pipeline_manager
        self.callbacks = []
        self.monitoring = False

    def add_status_callback(self, callback: Callable[[Dict], None]):
        """Add a callback function to be called when pipeline status updates"""
        self.callbacks.append(callback)

    def start_monitoring(self):
        """Start monitoring pipeline status in background"""
        self.monitoring = True
        self.monitor_thread = threading.Thread(target=self._monitor_loop, daemon=True)
        self.monitor_thread.start()

    def stop_monitoring(self):
        """Stop monitoring"""
        self.monitoring = False

    def _monitor_loop(self):
        """Background monitoring loop"""
        while self.monitoring:
            for pipeline_id, status in self.pipeline_manager.pipeline_status.items():
                # Call all registered callbacks
                for callback in self.callbacks:
                    try:
                        callback({
                            "pipeline_id": pipeline_id,
                            "status": status
                        })
                    except Exception as e:
                        print(f"Callback error: {str(e)}")
            time.sleep(0.5)  # Update every 500ms

    def get_overall_status(self) -> Dict:
        """Get overall status of all pipelines"""
        active_pipelines = 0
        completed_pipelines = 0
        failed_pipelines = 0

        for status in self.pipeline_manager.pipeline_status.values():
            if status.get("status") in ["initialized", "voice_processing", "vision_processing",
                                       "action_planning", "action_execution"]:
                active_pipelines += 1
            elif status.get("status") == "completed":
                completed_pipelines += 1
            elif status.get("status") == "failed":
                failed_pipelines += 1

        return {
            "active_pipelines": active_pipelines,
            "completed_pipelines": completed_pipelines,
            "failed_pipelines": failed_pipelines,
            "total_pipelines": len(self.pipeline_manager.pipeline_status),
            "timestamp": time.time()
        }
```

## Performance Optimization and Troubleshooting

### Performance Monitoring

```python
import time
import psutil
from typing import Dict, List

class VLAPerformanceMonitor:
    def __init__(self):
        self.metrics = {
            "voice_processing_time": [],
            "vision_processing_time": [],
            "cognitive_planning_time": [],
            "action_execution_time": [],
            "total_pipeline_time": [],
            "cpu_usage": [],
            "memory_usage": []
        }

    def start_timer(self, metric_name: str):
        """Start timing for a specific metric"""
        setattr(self, f"_{metric_name}_start", time.time())

    def end_timer(self, metric_name: str):
        """End timing and record for a specific metric"""
        start_time = getattr(self, f"_{metric_name}_start", None)
        if start_time:
            elapsed = time.time() - start_time
            self.metrics[metric_name].append(elapsed)
            return elapsed
        return None

    def record_system_metrics(self):
        """Record system resource usage"""
        self.metrics["cpu_usage"].append(psutil.cpu_percent())
        self.metrics["memory_usage"].append(psutil.virtual_memory().percent)

    def get_performance_report(self) -> Dict:
        """Generate performance report"""
        report = {}

        for metric_name, values in self.metrics.items():
            if values:
                report[metric_name] = {
                    "count": len(values),
                    "average": sum(values) / len(values),
                    "min": min(values),
                    "max": max(values),
                    "last_10_average": sum(values[-10:]) / min(10, len(values))
                }
            else:
                report[metric_name] = {
                    "count": 0,
                    "average": 0,
                    "min": 0,
                    "max": 0,
                    "last_10_average": 0
                }

        return report

    def check_performance_thresholds(self) -> List[str]:
        """Check if performance is within acceptable thresholds"""
        issues = []
        report = self.get_performance_report()

        # Check if voice processing is too slow (>200ms)
        avg_voice_time = report.get("voice_processing_time", {}).get("average", 0)
        if avg_voice_time > 0.2:
            issues.append(f"Voice processing too slow: {avg_voice_time:.3f}s (threshold: 0.2s)")

        # Check if cognitive planning is too slow (>1s)
        avg_planning_time = report.get("cognitive_planning_time", {}).get("average", 0)
        if avg_planning_time > 1.0:
            issues.append(f"Cognitive planning too slow: {avg_planning_time:.3f}s (threshold: 1.0s)")

        # Check if system CPU usage is too high (>80%)
        avg_cpu = report.get("cpu_usage", {}).get("average", 0)
        if avg_cpu > 80:
            issues.append(f"High CPU usage: {avg_cpu:.1f}% (threshold: 80%)")

        return issues
```

### Troubleshooting Guide

```python
class VLATroubleshooter:
    def __init__(self, vla_system):
        self.vla_system = vla_system

    def diagnose_pipeline_issue(self, pipeline_id: str) -> Dict:
        """Diagnose issues with a specific pipeline"""
        status = self.vla_system.pipeline_manager.get_pipeline_status(pipeline_id)

        diagnosis = {
            "pipeline_id": pipeline_id,
            "current_status": status.get("status"),
            "issues": [],
            "recommendations": []
        }

        # Check for common issues
        if status.get("status") == "failed":
            error_msg = status.get("message", "")
            diagnosis["issues"].append(f"Pipeline failed: {error_msg}")

            # Provide specific recommendations based on error
            if "voice processing" in error_msg.lower():
                diagnosis["recommendations"].append("Check OpenAI API connectivity and credits")
            elif "vision processing" in error_msg.lower():
                diagnosis["recommendations"].append("Verify image path and vision model availability")
            elif "action execution" in error_msg.lower():
                diagnosis["recommendations"].append("Check ROS 2 action server connectivity")

        # Check for timeout issues
        start_time = status.get("start_time", 0)
        if start_time and (time.time() - start_time) > 600:  # 10 minutes
            diagnosis["issues"].append("Pipeline appears to be stuck (timeout)")
            diagnosis["recommendations"].append("Cancel pipeline and retry with simplified command")

        return diagnosis

    def run_system_health_check(self) -> Dict:
        """Run comprehensive health check of the VLA system"""
        health_report = {
            "timestamp": time.time(),
            "components": {},
            "overall_status": "healthy",
            "issues": []
        }

        # Check LLM connectivity
        try:
            self.vla_system.llm_client.generate_response("Test", max_tokens=5)
            health_report["components"]["llm"] = {"status": "connected", "response_time": "normal"}
        except Exception as e:
            health_report["components"]["llm"] = {"status": "error", "error": str(e)}
            health_report["issues"].append(f"LLM connectivity issue: {str(e)}")
            health_report["overall_status"] = "degraded"

        # Check vision system
        try:
            # Test with a simple operation
            test_result = self.vla_system.vision_processor.process_image_with_text(
                "test_image.jpg", "test"  # This would fail if no test image, but shows the pattern
            )
            health_report["components"]["vision"] = {"status": "operational"}
        except Exception as e:
            health_report["components"]["vision"] = {"status": "error", "error": str(e)}
            health_report["issues"].append(f"Vision system issue: {str(e)}")
            health_report["overall_status"] = "degraded"

        # Check ROS 2 connectivity
        try:
            # Check if action client is connected
            if self.vla_system.action_client._action_client.server_is_ready():
                health_report["components"]["ros2"] = {"status": "connected"}
            else:
                health_report["components"]["ros2"] = {"status": "disconnected"}
                health_report["issues"].append("ROS 2 action server not available")
                health_report["overall_status"] = "degraded"
        except Exception as e:
            health_report["components"]["ros2"] = {"status": "error", "error": str(e)}
            health_report["issues"].append(f"ROS 2 connectivity issue: {str(e)}")
            health_report["overall_status"] = "degraded"

        return health_report
```

## Best Practices for VLA System Development

### Development Guidelines

1. **Modular Design**: Keep components loosely coupled to enable independent testing and development
2. **Error Handling**: Implement comprehensive error handling and fallback mechanisms
3. **Performance Monitoring**: Continuously monitor system performance and resource usage
4. **Safety First**: Always prioritize safety checks and validation
5. **Testing**: Develop comprehensive test suites for each component and integration

### Performance Considerations

- **Voice Processing**: Optimize for &lt;200ms latency for real-time interaction
- **Cognitive Planning**: Aim for &lt;1 second response time for simple commands
- **Action Execution**: Ensure smooth, coordinated movements within humanoid kinematic constraints
- **Vision Processing**: Optimize for real-time object detection and recognition

### Safety Guidelines

- Implement multiple layers of safety checks
- Always have emergency stop capabilities
- Validate action sequences before execution
- Monitor robot state continuously during operation
- Design graceful degradation when components fail

## Summary

This chapter has covered the implementation of a complete Vision-Language-Action pipeline for autonomous humanoid robots. We've explored:

- ROS 2 action architecture for humanoid robot control
- Vision-language integration for spatial reasoning and object detection
- Complete VLA pipeline orchestration combining all components
- Humanoid robot platform integration with safety and balance control
- Performance optimization and troubleshooting techniques
- Best practices for developing robust VLA systems

The VLA pipeline represents the culmination of all the concepts covered in this module: voice processing from Chapter 1, cognitive planning from Chapter 2, and the integration of vision-language understanding and action execution in this chapter. This complete system enables humanoid robots to understand and respond to natural human communication through voice commands and visual input, executing complex tasks autonomously while maintaining safety and reliability.

With this foundation, you can now build sophisticated autonomous humanoid systems that bridge the gap between human communication and robotic action, opening up new possibilities for human-robot interaction and collaboration.