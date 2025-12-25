# LLM Cognitive Planning Example

This example demonstrates cognitive planning with Large Language Models for robotics applications.

## Basic LLM Client

```python
from abc import ABC, abstractmethod
from typing import Dict, List, Any

class LLMClient(ABC):
    @abstractmethod
    def generate_response(self, prompt: str, **kwargs) -> str:
        pass

class OpenAILLMClient(LLMClient):
    def __init__(self, model: str = "gpt-4-turbo"):
        import openai
        self.client = openai
        self.model = model

    def generate_response(self, prompt: str, **kwargs) -> str:
        response = self.client.ChatCompletion.create(
            model=self.model,
            messages=[{"role": "user", "content": prompt}],
            **kwargs
        )
        return response.choices[0].message.content

class AnthropicLLMClient(LLMClient):
    def __init__(self, model: str = "claude-3-opus-20240229"):
        import anthropic
        self.client = anthropic.Anthropic()
        self.model = model

    def generate_response(self, prompt: str, **kwargs) -> str:
        response = self.client.messages.create(
            model=self.model,
            max_tokens=kwargs.get("max_tokens", 1024),
            messages=[{"role": "user", "content": prompt}]
        )
        return response.content[0].text
```

## Cognitive Planning System

```python
import json
import time
from typing import Dict, List

def create_robotics_prompt(command: str, robot_capabilities: Dict, environment_state: Dict) -> str:
    """
    Create a structured prompt for robotics cognitive planning
    """
    prompt = f"""
You are an advanced cognitive planning system for a humanoid robot. Your role is to interpret human commands and generate executable action sequences.

ROBOT CAPABILITIES:
{robot_capabilities}

ENVIRONMENT STATE:
{environment_state}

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

class TaskDecomposer:
    def __init__(self, llm_client: LLMClient):
        self.llm_client = llm_client

    def decompose_task(self, high_level_task: str, robot_profile: Dict) -> Dict:
        """
        Decompose a high-level task into executable subtasks
        """
        prompt = f"""
Decompose the following high-level task into a hierarchical structure of executable subtasks:

TASK: {high_level_task}

ROBOT PROFILE:
{robot_profile}

Decompose the task following these principles:
1. Break complex tasks into simpler, executable actions
2. Consider dependencies between subtasks
3. Ensure each subtask is within robot capabilities
4. Include safety and feasibility checks

OUTPUT FORMAT:
{{
    "original_task": "{high_level_task}",
    "decomposed_tasks": [
        {{
            "task_id": "unique identifier",
            "task_description": "What the task does",
            "task_type": "navigation|manipulation|perception|communication",
            "required_capabilities": ["list of required capabilities"],
            "subtasks": ["list of subtask IDs this task decomposes into, or empty if primitive"],
            "primitive": true/false,
            "preconditions": ["conditions that must be true"],
            "postconditions": ["conditions that will be true after execution"],
            "estimated_duration": seconds,
            "confidence": 0.0-1.0
        }}
    ],
    "task_dependencies": [
        {{
            "from_task_id": "dependency task",
            "to_task_id": "dependent task",
            "dependency_type": "sequential|parallel|conditional"
        }}
    ],
    "execution_plan": ["ordered list of task IDs for execution"]
}}
"""
        response = self.llm_client.generate_response(prompt)

        # Parse the JSON response
        import json
        try:
            result = json.loads(response)
            return result
        except json.JSONDecodeError:
            # If JSON parsing fails, try to extract JSON from response
            import re
            json_match = re.search(r'\{.*\}', response, re.DOTALL)
            if json_match:
                return json.loads(json_match.group())
            else:
                raise ValueError(f"Could not parse JSON from LLM response: {response}")

    def validate_task_decomposition(self, decomposition: Dict, robot_capabilities: Dict) -> List[str]:
        """
        Validate the task decomposition against robot capabilities
        """
        errors = []

        for task in decomposition.get("decomposed_tasks", []):
            required_caps = task.get("required_capabilities", [])
            available_caps = robot_capabilities.get("capabilities", [])

            missing_caps = [cap for cap in required_caps if cap not in available_caps]
            if missing_caps:
                errors.append(f"Task '{task['task_description']}' requires capabilities {missing_caps} not available")

        return errors
```

## Complete Cognitive Planning System

```python
class CognitivePlanningSystem:
    def __init__(self, llm_client: LLMClient):
        self.llm_client = llm_client
        self.task_decomposer = TaskDecomposer(llm_client)

    def process_command(self, command: str, robot_profile: Dict, environment_state: Dict) -> Dict:
        """
        Complete cognitive planning pipeline
        """
        result = {
            "command": command,
            "success": False,
            "action_sequence": [],
            "reasoning_trace": "",
            "validation_result": {},
            "execution_result": {}
        }

        try:
            # Step 1: Decompose the task using LLM
            task_decomposition = self.task_decomposer.decompose_task(command, robot_profile)

            # Step 2: Validate the decomposition
            validation_errors = self.task_decomposer.validate_task_decomposition(
                task_decomposition, robot_profile
            )

            if validation_errors:
                result["validation_result"]["errors"] = validation_errors
                return result

            # Step 3: Generate action sequence
            action_sequence = self.generate_action_sequence(task_decomposition)

            result["action_sequence"] = action_sequence
            result["success"] = True

            return result

        except Exception as e:
            result["error"] = str(e)
            return result

    def generate_action_sequence(self, task_decomposition: Dict) -> Dict:
        """
        Convert task decomposition to executable action sequence
        """
        action_sequence = {
            "action_sequence": []
        }

        for task_id in task_decomposition.get("execution_plan", []):
            task = next((t for t in task_decomposition["decomposed_tasks"]
                        if t["task_id"] == task_id and t["primitive"]), None)
            if task:
                action = {
                    "action_id": task["task_id"],
                    "action_type": self.map_task_to_action_type(task),
                    "parameters": self.extract_parameters_from_task(task),
                    "confidence": task.get("confidence", 0.8)
                }
                action_sequence["action_sequence"].append(action)

        return action_sequence

    def map_task_to_action_type(self, task: Dict) -> str:
        """
        Map task type to ROS 2 action type
        """
        task_type = task.get("task_type", "").lower()

        mapping = {
            "navigation": "move_to",
            "manipulation": "pick_object",
            "perception": "look_at",
            "communication": "speak"
        }

        return mapping.get(task_type, "unknown")

    def extract_parameters_from_task(self, task: Dict) -> Dict:
        """
        Extract action parameters from task description
        """
        # Parse parameters from task description
        # This would use NLP techniques to extract relevant parameters
        return {
            "description": task.get("task_description", ""),
            "target": task.get("task_description", "")  # Simplified
        }
```

## Example Usage

```python
def main():
    # Initialize LLM client
    llm_client = OpenAILLMClient(model="gpt-4-turbo")

    # Create cognitive planning system
    cps = CognitivePlanningSystem(llm_client)

    # Define robot profile
    robot_profile = {
        "capabilities": ["navigation", "manipulation", "perception", "communication"],
        "movements": ["navigation", "manipulation", "head_control"],
        "manipulation": ["gripper_control", "arm_control"],
        "sensors": ["camera", "microphone", "imu"]
    }

    # Define environment state
    environment_state = {
        "objects": [
            {"name": "red cup", "location": "kitchen_table", "type": "container"},
            {"name": "blue box", "location": "living_room", "type": "container"}
        ],
        "locations": {
            "kitchen": {"x": 1.0, "y": 2.0, "z": 0.0},
            "living_room": {"x": 3.0, "y": 1.0, "z": 0.0},
            "kitchen_table": {"x": 1.0, "y": 2.0, "z": 0.8}
        },
        "robot_location": {"x": 0.0, "y": 0.0, "z": 0.0}
    }

    # Process a command
    command = "Go to the kitchen and bring me the red cup"
    result = cps.process_command(command, robot_profile, environment_state)

    print(f"Command: {command}")
    print(f"Result: {json.dumps(result, indent=2)}")

if __name__ == "__main__":
    main()
```

## Advanced Prompt Engineering

```python
def create_chain_of_thought_prompt(command: str, robot_capabilities: Dict) -> str:
    """
    Use chain-of-thought reasoning for complex commands
    """
    prompt = f"""
Command: "{command}"

Let's think step by step to plan the robot's actions:

1. **Goal Analysis**: What is the primary goal?
2. **Environment Assessment**: What environmental factors are relevant?
3. **Capability Check**: What can the robot do based on its capabilities: {robot_capabilities}?
4. **Action Sequence Planning**: What sequence of actions will achieve the goal?
5. **Safety Check**: Are there any safety concerns?

Finally, output the action sequence in the required JSON format.
"""
    return prompt

def create_few_shot_prompt(command: str) -> str:
    """
    Include examples to guide the LLM's response
    """
    prompt = f"""
Here are examples of command-to-action translations:

EXAMPLE 1:
Input: "Pick up the red ball and place it in the blue box"
Output: {{
    "action_sequence": [
        {{"action_type": "look_at", "parameters": {{"target": "red ball"}}}},
        {{"action_type": "move_to", "parameters": {{"target": "red ball location"}}}},
        {{"action_type": "pick_object", "parameters": {{"object": "red ball"}}}},
        {{"action_type": "move_to", "parameters": {{"target": "blue box"}}}},
        {{"action_type": "place_object", "parameters": {{"object": "red ball", "location": "blue box"}}}}
    ]
}}

EXAMPLE 2:
Input: "Go to the kitchen and bring me a water bottle"
Output: {{
    "action_sequence": [
        {{"action_type": "move_to", "parameters": {{"target": "kitchen"}}}},
        {{"action_type": "look_for", "parameters": {{"object": "water bottle"}}}},
        {{"action_type": "pick_object", "parameters": {{"object": "water bottle"}}}},
        {{"action_type": "move_to", "parameters": {{"target": "user location"}}}},
        {{"action_type": "deliver_object", "parameters": {{"object": "water bottle"}}}}
    ]
}}

Now process this command: "{command}"
Output in JSON format:
"""
    return prompt
```