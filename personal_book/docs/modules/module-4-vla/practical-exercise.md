# Practical Exercise: Complete VLA Pipeline Implementation

## Exercise Overview

In this practical exercise, you will implement a complete Vision-Language-Action (VLA) pipeline that processes voice commands and executes them on a simulated humanoid robot. This exercise combines all the concepts learned in this module.

## Learning Objectives

By completing this exercise, you will:
- Integrate voice processing, cognitive planning, and action execution
- Implement a complete VLA pipeline
- Handle real-time processing and coordination
- Apply safety considerations in VLA systems

## Prerequisites

- Completed all chapters in Module 4
- Basic understanding of ROS 2 concepts
- Access to OpenAI API for Whisper and LLMs
- Python 3.8+ environment

## Exercise Steps

### Step 1: Set Up the Environment

First, ensure you have all required packages installed:

```bash
pip install openai
pip install torch torchaudio
pip install sounddevice numpy
pip install transformers
pip install opencv-python
pip install rclpy
```

### Step 2: Create the Voice Processing Component

Create a voice processing module that handles audio input and Whisper transcription:

```python
import openai
import sounddevice as sd
import numpy as np
import scipy.io.wavfile as wavfile
import tempfile
import os
import json

class VoiceProcessor:
    def __init__(self, api_key=None):
        if api_key:
            openai.api_key = api_key
        else:
            openai.api_key = os.getenv("OPENAI_API_KEY")

    def record_audio(self, duration=5, sample_rate=16000):
        """Record audio from microphone"""
        print(f"Recording for {duration} seconds...")
        audio_data = sd.rec(int(duration * sample_rate), samplerate=sample_rate, channels=1)
        sd.wait()  # Wait for recording to complete
        return audio_data.flatten(), sample_rate

    def transcribe_with_whisper(self, audio_data, sample_rate):
        """Transcribe audio using OpenAI Whisper API"""
        # Save audio to temporary file
        temp_file = tempfile.NamedTemporaryFile(suffix=".wav", delete=False)
        wavfile.write(temp_file.name, sample_rate, (audio_data * 32767).astype(np.int16))

        # Transcribe using Whisper API
        with open(temp_file.name, "rb") as audio_file:
            transcript = openai.Audio.transcribe("whisper-1", audio_file)

        # Clean up
        os.unlink(temp_file.name)

        return transcript.text
```

### Step 3: Create the Cognitive Planning Component

Implement the LLM-based cognitive planning system:

```python
class CognitivePlanner:
    def __init__(self, llm_client):
        self.llm_client = llm_client

    def create_robotics_prompt(self, command: str, robot_capabilities: Dict, environment_state: Dict) -> str:
        """
        Create a structured prompt for robotics cognitive planning
        """
        prompt = f"""
You are an advanced cognitive planning system for a humanoid robot. Your role is to interpret human commands and generate executable action sequences.

ROBOT CAPABILITIES:
{json.dumps(robot_capabilities, indent=2)}

ENVIRONMENT STATE:
{json.dumps(environment_state, indent=2)}

COMMAND TO PROCESS:
"{command}"

TASK:
1. Analyze the command and identify the main objective
2. Break down the command into a sequence of executable robot actions
3. Consider robot capabilities and environmental constraints
4. Output the action sequence in JSON format

REQUIRED JSON OUTPUT FORMAT:
{{
    "command_analysis": "Brief analysis of the command",
    "action_sequence": [
        {{
            "action_id": "unique_id",
            "action_type": "move_to|pick_object|place_object|look_at|speak|wait",
            "parameters": {{
                "target": "location/object name",
                "coordinates": [x, y, z] if applicable,
                "description": "Detailed description of the action"
            }},
            "preconditions": ["list of conditions that must be true"],
            "effects": ["list of effects after action completion"],
            "confidence": 0.0-1.0
        }}
    ],
    "reasoning_trace": "Step-by-step reasoning for the action sequence",
    "estimated_duration": "Estimated time in seconds",
    "potential_risks": ["list of potential risks"]
}}

Ensure all actions are within the robot's capabilities and consider safety constraints.
"""
        return prompt

    def plan_actions(self, command: str, robot_capabilities: Dict, environment_state: Dict) -> Dict:
        """
        Plan actions using LLM cognitive planning
        """
        prompt = self.create_robotics_prompt(command, robot_capabilities, environment_state)
        response = self.llm_client.generate_response(prompt)

        try:
            return json.loads(response)
        except json.JSONDecodeError:
            # Extract JSON from response if direct parsing fails
            import re
            json_match = re.search(r'\{.*\}', response, re.DOTALL)
            if json_match:
                return json.loads(json_match.group())
            else:
                raise ValueError(f"Could not parse JSON from response: {response}")
```

### Step 4: Create the Action Execution Component

Implement the ROS 2 action execution system:

```python
import rclpy
from rclpy.action import ActionClient
from rclpy.node import Node
from vla_actions.action import VLAAction

class ActionExecutor(Node):
    def __init__(self):
        super().__init__('action_executor')
        self.action_client = ActionClient(self, VLAAction, 'vla_action')

    def execute_action_sequence(self, action_sequence: list) -> Dict:
        """
        Execute the action sequence via ROS 2
        """
        # Create goal message
        goal_msg = VLAAction.Goal()
        goal_msg.command = "VLA pipeline execution"
        goal_msg.action_sequence = [json.dumps(action) for action in action_sequence]

        # Wait for server
        self.get_logger().info('Waiting for action server...')
        self.action_client.wait_for_server()

        # Send goal
        self.get_logger().info('Sending action sequence...')
        goal_future = self.action_client.send_goal_async(goal_msg)
        goal_response = goal_future.result()

        if not goal_response.accepted:
            return {
                "success": False,
                "error": "Goal rejected by server",
                "message": "Action server did not accept the goal"
            }

        # Get result
        result_future = goal_response.get_result_async()
        action_result = result_future.result()

        return {
            "success": action_result.status == 2,  # STATUS_SUCCEEDED
            "result": action_result.result,
            "message": action_result.result.message
        }
```

### Step 5: Create the Complete VLA Pipeline

Combine all components into a complete pipeline:

```python
class VLAPipeline:
    def __init__(self, voice_processor, cognitive_planner, action_executor):
        self.voice_processor = voice_processor
        self.cognitive_planner = cognitive_planner
        self.action_executor = action_executor

    def process_voice_command(self, robot_capabilities: Dict, environment_state: Dict) -> Dict:
        """
        Complete VLA pipeline: Voice → Cognitive Planning → Action Execution
        """
        result = {
            "success": False,
            "original_command": "",
            "action_sequence": [],
            "execution_result": {}
        }

        try:
            # Step 1: Record and transcribe voice command
            print("Listening for voice command...")
            audio_data, sample_rate = self.voice_processor.record_audio(duration=5)
            command = self.voice_processor.transcribe_with_whisper(audio_data, sample_rate)

            result["original_command"] = command
            print(f"Transcribed command: {command}")

            # Step 2: Plan actions using cognitive planning
            print("Planning actions...")
            planning_result = self.cognitive_planner.plan_actions(
                command, robot_capabilities, environment_state
            )

            action_sequence = planning_result.get("action_sequence", [])
            result["action_sequence"] = action_sequence
            print(f"Planned {len(action_sequence)} actions")

            # Step 3: Execute the action sequence
            print("Executing actions...")
            execution_result = self.action_executor.execute_action_sequence(action_sequence)
            result["execution_result"] = execution_result
            result["success"] = execution_result["success"]

            print(f"Execution completed: {execution_result['success']}")
            return result

        except Exception as e:
            result["success"] = False
            result["error"] = str(e)
            print(f"Error in VLA pipeline: {str(e)}")
            return result
```

### Step 6: Define Robot Capabilities and Environment

Create a configuration for your robot and environment:

```python
def get_robot_capabilities():
    """
    Define robot capabilities for planning
    """
    return {
        "movements": ["navigation", "manipulation", "head_control"],
        "manipulation": ["gripper_control", "arm_control"],
        "sensors": ["camera", "microphone", "imu"],
        "actions": ["move_to", "pick_object", "place_object", "look_at", "speak"]
    }

def get_environment_state():
    """
    Define current environment state
    """
    return {
        "objects": [
            {"name": "red cup", "location": "kitchen_table", "type": "container"},
            {"name": "blue box", "location": "living_room", "type": "container"},
            {"name": "apple", "location": "kitchen_counter", "type": "fruit"}
        ],
        "locations": {
            "kitchen": {"x": 1.0, "y": 2.0, "z": 0.0},
            "living_room": {"x": 3.0, "y": 1.0, "z": 0.0},
            "kitchen_table": {"x": 1.0, "y": 2.0, "z": 0.8},
            "kitchen_counter": {"x": 1.2, "y": 2.1, "z": 0.9}
        },
        "robot_location": {"x": 0.0, "y": 0.0, "z": 0.0}
    }
```

### Step 7: Create the Main Application

Create the main application that runs the complete pipeline:

```python
def main():
    # Initialize ROS 2
    rclpy.init()

    # Create components
    voice_processor = VoiceProcessor()
    llm_client = OpenAILLMClient()  # You'll need to implement this
    cognitive_planner = CognitivePlanner(llm_client)
    action_executor = ActionExecutor()

    # Create VLA pipeline
    vla_pipeline = VLAPipeline(voice_processor, cognitive_planner, action_executor)

    # Get robot configuration
    robot_capabilities = get_robot_capabilities()
    environment_state = get_environment_state()

    # Run the pipeline
    print("Starting VLA pipeline...")
    result = vla_pipeline.process_voice_command(robot_capabilities, environment_state)

    print(f"\nVLA Pipeline Result:")
    print(f"Success: {result['success']}")
    print(f"Original Command: {result['original_command']}")
    print(f"Action Sequence: {result['action_sequence']}")
    print(f"Execution Result: {result['execution_result']}")

    # Cleanup
    action_executor.destroy_node()
    rclpy.shutdown()

if __name__ == "__main__":
    main()
```

## Exercise Challenges

### Challenge 1: Add Safety Validation
Modify your pipeline to include safety validation before executing actions:

```python
class SafetyValidator:
    def __init__(self):
        self.safety_thresholds = {
            "collision_distance": 0.5,  # meters
            "max_velocity": 1.0,  # m/s
            "balance_threshold": 0.1  # meters
        }

    def validate_action_sequence(self, action_sequence: List[Dict], robot_state: Dict) -> Dict:
        """
        Validate action sequence for safety
        """
        violations = []

        for action in action_sequence:
            action_type = action.get("action_type")

            # Check for potential safety violations
            if action_type == "move_to":
                target = action.get("parameters", {}).get("coordinates", [])
                if target and self.would_cause_collision(target, robot_state):
                    violations.append(f"Move to {target} would cause collision")

        return {
            "is_safe": len(violations) == 0,
            "violations": violations
        }
```

### Challenge 2: Implement Vision Integration
Add vision processing to enhance the action planning:

```python
import cv2
from transformers import CLIPProcessor, CLIPModel

class VisionProcessor:
    def __init__(self, model_name="openai/clip-vit-base-patch32"):
        self.model = CLIPModel.from_pretrained(model_name)
        self.processor = CLIPProcessor.from_pretrained(model_name)

    def detect_objects_in_image(self, image_path: str, object_list: List[str]) -> List[Dict]:
        """
        Detect specific objects in an image
        """
        # Implementation for object detection
        pass
```

### Challenge 3: Add Error Recovery
Implement error recovery mechanisms for failed actions:

```python
class ErrorRecovery:
    def __init__(self):
        self.recovery_strategies = {
            "navigation_failure": self.handle_navigation_failure,
            "manipulation_failure": self.handle_manipulation_failure,
            "communication_failure": self.handle_communication_failure
        }

    def handle_action_failure(self, failed_action: Dict, error_type: str) -> List[Dict]:
        """
        Generate recovery actions for failed action
        """
        if error_type in self.recovery_strategies:
            return self.recovery_strategies[error_type](failed_action)
        else:
            return [{"action_type": "stop", "parameters": {"reason": "Unknown error"}}]
```

## Solution Guide

### Basic Solution
The basic solution includes the core VLA pipeline with voice processing, cognitive planning, and action execution. Each component works together to process a voice command and execute the resulting actions.

### Advanced Solution
The advanced solution includes:
- Safety validation before action execution
- Vision integration for enhanced perception
- Error recovery mechanisms
- Performance monitoring
- Logging and debugging capabilities

### Hints
1. Start with the basic pipeline and gradually add complexity
2. Test each component independently before integration
3. Use mock data for testing before connecting to real systems
4. Implement comprehensive error handling
5. Add logging to track pipeline execution

## Evaluation Criteria

Your implementation will be evaluated on:
- **Functionality**: Does the pipeline successfully process voice commands and execute actions?
- **Integration**: Are all components properly integrated and communicating?
- **Safety**: Are safety considerations implemented?
- **Error Handling**: Does the system handle errors gracefully?
- **Code Quality**: Is the code well-structured and documented?

## Next Steps

After completing this exercise, you should be able to:
- Build complete VLA pipelines for robotics applications
- Integrate multiple AI and robotics components
- Handle real-time processing and coordination
- Apply best practices for safety and error handling

This exercise provides the foundation for building sophisticated autonomous humanoid robots that can understand and respond to natural human communication.