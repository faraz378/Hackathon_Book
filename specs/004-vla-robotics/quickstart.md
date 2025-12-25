# Quickstart Guide: Module 4 - Vision-Language-Action (VLA)

## Overview
This quickstart guide provides immediate hands-on experience with Vision-Language-Action systems for AI engineers and robotics students. You'll learn to build a basic VLA pipeline that converts voice commands to robot actions using OpenAI Whisper, LLMs, and ROS 2.

## Prerequisites
- Python 3.8+ with pip
- OpenAI API key for Whisper
- ROS 2 Humble Hawksbill installed
- Basic Python and ROS knowledge
- Microphone for voice input (or audio files)

## Step 1: Set up Voice Processing with OpenAI Whisper

### Install Required Packages
```bash
pip install openai
pip install torch torchaudio  # For local Whisper processing
pip install sounddevice numpy  # For audio input
```

### Basic Voice-to-Text Implementation
```python
import openai
import sounddevice as sd
import numpy as np
import scipy.io.wavfile as wavfile
import tempfile
import os

# Set your OpenAI API key
openai.api_key = "YOUR_API_KEY_HERE"

def record_audio(duration=5, sample_rate=16000):
    """Record audio from microphone"""
    print(f"Recording for {duration} seconds...")
    audio_data = sd.rec(int(duration * sample_rate), samplerate=sample_rate, channels=1)
    sd.wait()  # Wait for recording to complete
    return audio_data.flatten(), sample_rate

def transcribe_with_whisper(audio_data, sample_rate):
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

# Example usage
audio_data, sample_rate = record_audio(duration=5)
transcript = transcribe_with_whisper(audio_data, sample_rate)
print(f"Transcribed text: {transcript}")
```

## Step 2: Implement Cognitive Planning with LLMs

### LLM Integration for Action Planning
```python
import openai
import json

def plan_actions_with_llm(transcript):
    """Use LLM to convert natural language to action sequences"""
    prompt = f"""
    Convert the following human command into a sequence of robot actions.
    Return the result as a JSON array of actions with parameters.

    Command: "{transcript}"

    Available actions:
    - move_to(location)
    - pick_object(object_name, position)
    - place_object(object_name, location)
    - open_gripper()
    - close_gripper()
    - look_at(position)

    Example response:
    {{
      "actions": [
        {{"action": "look_at", "params": {{"position": [1.0, 0.5, 0.8]}}}},
        {{"action": "move_to", "params": {{"location": "kitchen_table"}}}},
        {{"action": "pick_object", "params": {{"object_name": "water_bottle", "position": [0.5, 0.5, 0.8]}}}},
        {{"action": "move_to", "params": {{"location": "counter"}}}},
        {{"action": "place_object", "params": {{"object_name": "water_bottle", "location": "counter"}}}}
      ]
    }}
    """

    response = openai.ChatCompletion.create(
        model="gpt-3.5-turbo",
        messages=[{"role": "user", "content": prompt}]
    )

    try:
        # Extract JSON from response
        content = response.choices[0].message.content
        # Look for JSON in the response
        start_idx = content.find('{')
        end_idx = content.rfind('}') + 1
        json_str = content[start_idx:end_idx]

        return json.loads(json_str)
    except Exception as e:
        print(f"Error parsing LLM response: {e}")
        return {"actions": []}

# Example usage
transcript = "Move the red cup to the table"
action_plan = plan_actions_with_llm(transcript)
print(f"Action plan: {json.dumps(action_plan, indent=2)}")
```

## Step 3: Set up ROS 2 Action Sequences

### Create ROS 2 Action Message
First, create an action message definition (e.g., in a package called `vla_actions`):

**action/VLAAction.action**:
```
string command
string[] action_sequence
---
bool success
string message
---
float32 progress
string current_action
```

### Action Server Implementation
```python
#!/usr/bin/env python3

import rclpy
from rclpy.action import ActionServer, GoalResponse, CancelResponse
from rclpy.node import Node
from vla_actions.action import VLAAction
import threading
import time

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

    def goal_callback(self, goal_request):
        """Accept or reject a goal"""
        self.get_logger().info(f'Received goal: {goal_request.command}')
        return GoalResponse.ACCEPT

    def cancel_callback(self, goal_handle):
        """Accept or reject a cancel request"""
        self.get_logger().info('Received cancel request')
        return CancelResponse.ACCEPT

    def execute_callback(self, goal_handle):
        """Execute the action sequence"""
        self.get_logger().info(f'Executing goal: {goal_handle.request.command}')

        feedback_msg = VLAAction.Feedback()
        result = VLAAction.Result()

        # Parse the action sequence from the goal
        action_sequence = goal_handle.request.action_sequence

        total_actions = len(action_sequence)
        completed_actions = 0

        for i, action in enumerate(action_sequence):
            if goal_handle.is_cancel_requested:
                goal_handle.canceled()
                result.success = False
                result.message = 'Goal canceled'
                return result

            # Update feedback
            self.current_action = action
            self.progress = (i / total_actions) * 100.0
            feedback_msg.progress = self.progress
            feedback_msg.current_action = action
            goal_handle.publish_feedback(feedback_msg)

            # Execute the action (this is where you'd call actual robot commands)
            self.execute_single_action(action)

            completed_actions += 1
            time.sleep(0.5)  # Simulate action execution time

        # Complete successfully
        goal_handle.succeed()
        result.success = True
        result.message = f'Completed {completed_actions}/{total_actions} actions'
        return result

    def execute_single_action(self, action):
        """Execute a single action based on its type"""
        self.get_logger().info(f'Executing action: {action}')
        # In a real implementation, this would call specific robot services
        # based on the action type and parameters
        time.sleep(1)  # Simulate action execution

def main(args=None):
    rclpy.init(args=args)
    vla_action_server = VLAActionServer()

    try:
        rclpy.spin(vla_action_server)
    except KeyboardInterrupt:
        pass
    finally:
        vla_action_server.destroy_node()
        rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## Step 4: Integrate Voice, Planning, and Actions

### Complete VLA Pipeline
```python
import rclpy
from rclpy.node import Node
from vla_actions.action import VLAAction
from rclpy.action import ActionClient
import threading
import time

class VLAPipeline(Node):
    def __init__(self):
        super().__init__('vla_pipeline')
        self.action_client = ActionClient(self, VLAAction, 'vla_action')
        self.voice_processing_active = False

    def process_voice_command(self, transcript):
        """Process a voice command through the complete VLA pipeline"""
        # Step 1: Plan actions using LLM
        action_plan = plan_actions_with_llm(transcript)

        if not action_plan['actions']:
            self.get_logger().warn('No actions planned from command')
            return False

        # Step 2: Send action sequence to ROS 2
        goal_msg = VLAAction.Goal()
        goal_msg.command = transcript
        goal_msg.action_sequence = [json.dumps(action) for action in action_plan['actions']]

        # Wait for action server
        self.action_client.wait_for_server()

        # Send goal
        goal_future = self.action_client.send_goal_async(goal_msg)
        goal_future.add_done_callback(self.goal_response_callback)

        return True

    def goal_response_callback(self, future):
        """Handle goal response"""
        goal_handle = future.result()
        if not goal_handle.accepted:
            self.get_logger().info('Goal rejected')
            return

        self.get_logger().info('Goal accepted')
        result_future = goal_handle.get_result_async()
        result_future.add_done_callback(self.result_callback)

    def result_callback(self, future):
        """Handle action result"""
        result = future.result().result
        self.get_logger().info(f'Action completed: {result.message}')

# Example usage
def main():
    # Initialize ROS 2
    rclpy.init()

    # Create VLA pipeline
    vla_pipeline = VLAPipeline()

    # Simulate a voice command
    transcript = "Move the red cup to the table"
    vla_pipeline.process_voice_command(transcript)

    # Spin to process callbacks
    try:
        rclpy.spin(vla_pipeline)
    except KeyboardInterrupt:
        pass
    finally:
        vla_pipeline.destroy_node()
        rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## Step 5: Test Your Complete System

### Running the System
1. Start the ROS 2 action server:
   ```bash
   ros2 run your_package vla_action_server.py
   ```

2. Run the voice processing and action planning:
   ```bash
   python vla_pipeline.py
   ```

3. Speak a command to your microphone or provide an audio file

4. Observe the system process the voice command through the complete VLA pipeline

### Example Commands to Try
- "Move the blue box to the shelf"
- "Pick up the pen and place it in the drawer"
- "Go to the kitchen and find the apple"

## Troubleshooting Quick Fixes

### Common Issues
- **API Key Issues**: Verify your OpenAI API key is set correctly
- **Audio Recording**: Check microphone permissions and settings
- **ROS 2 Connection**: Ensure ROS 2 domain and network settings are correct
- **Action Server**: Verify the action server is running before sending goals

### Quick Verification Commands
```bash
# Check ROS 2 nodes
ros2 node list

# Check ROS 2 actions
ros2 action list

# Test audio recording
python -c "import sounddevice as sd; print(sd.query_devices())"
```

## Next Steps
- Implement more sophisticated vision-language integration
- Add computer vision for object detection and localization
- Integrate with a real humanoid robot platform
- Add multimodal prompting techniques
- Implement learning from demonstration capabilities

This quickstart provides the foundation for working with complete Vision-Language-Action systems. The full module will expand on each of these components with detailed explanations and advanced techniques.