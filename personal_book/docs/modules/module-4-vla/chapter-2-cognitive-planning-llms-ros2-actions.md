# Chapter 2: Cognitive Planning with LLMs → ROS 2 Action Sequences

## Introduction to Cognitive Planning in Robotics

Cognitive planning represents the bridge between high-level human commands and low-level robot actions. In Vision-Language-Action (VLA) systems, Large Language Models (LLMs) serve as the cognitive engine that interprets natural language commands, understands the context of the robot's environment, and decomposes complex tasks into executable action sequences.

This chapter explores how LLMs can be leveraged for intelligent task planning in robotics, focusing on the integration between cognitive reasoning and ROS 2 action execution systems. We'll cover the fundamental concepts, implementation strategies, and practical considerations for building effective cognitive planning systems.

## LLM Ecosystem for Robotics Applications

### Overview of LLMs in Robotics

Large Language Models have revolutionized the field of robotics by providing natural language understanding and reasoning capabilities. Unlike traditional rule-based systems, LLMs can handle ambiguous commands, understand context, and generate appropriate action sequences based on complex environmental conditions.

Key benefits of using LLMs for cognitive planning:
- **Natural Language Understanding**: Interpret human commands in natural language
- **Contextual Reasoning**: Consider environmental constraints and robot capabilities
- **Task Decomposition**: Break down complex commands into executable actions
- **Adaptive Planning**: Adjust plans based on changing conditions

### Popular LLM Options for Robotics

1. **OpenAI GPT Models**: GPT-4, GPT-4 Turbo, and GPT-3.5 Turbo offer excellent reasoning capabilities
2. **Anthropic Claude**: Known for safety and reasoning capabilities
3. **Open Source Models**: Llama 2/3, Mistral, and other open models for on-premises deployment
4. **Specialized Models**: Models fine-tuned for robotics applications

## LLM Setup and API Configuration

### API Key Configuration

To use LLMs for cognitive planning, you'll need to configure API access. Here's a typical setup:

```python
import openai
import os
from typing import Dict, Any

class LLMClient:
    def __init__(self, api_key: str = None, model: str = "gpt-4"):
        self.model = model
        if api_key:
            openai.api_key = api_key
        else:
            openai.api_key = os.getenv("OPENAI_API_KEY")

    def generate_response(self, prompt: str) -> str:
        response = openai.ChatCompletion.create(
            model=self.model,
            messages=[{"role": "user", "content": prompt}],
            temperature=0.3,  # Lower temperature for more consistent responses
            max_tokens=1000
        )
        return response.choices[0].message.content
```

### Environment Configuration

Set up your environment with appropriate API keys:

```bash
# .env file
OPENAI_API_KEY=your_openai_api_key_here
LLM_MODEL=gpt-4
```

## Prompt Engineering for Robotics Applications

### Structured Prompt Design

Effective cognitive planning requires well-structured prompts that provide LLMs with all necessary context. A good robotics prompt includes:

- Robot capabilities and limitations
- Environmental state information
- Safety constraints
- Task requirements
- Expected output format

```python
def create_robotics_prompt(command: str, robot_state: Dict, environment: Dict) -> str:
    prompt = f"""
You are a cognitive planning system for a humanoid robot. Convert the human command into a sequence of executable robot actions.

ROBOT CAPABILITIES:
{json.dumps(robot_state['capabilities'], indent=2)}

CURRENT ENVIRONMENT:
{json.dumps(environment, indent=2)}

HUMAN COMMAND:
"{command}"

TASK:
1. Analyze the command and identify the main objective
2. Break down the command into a sequence of robot actions
3. Consider safety constraints and environmental limitations
4. Output the action sequence in the specified JSON format

REQUIRED JSON FORMAT:
{{
    "command_analysis": "Brief analysis of the command",
    "action_sequence": [
        {{
            "action_id": "unique_id",
            "action_type": "move_to|pick_object|place_object|look_at|speak",
            "parameters": {{"target": "location", "description": "action details"}},
            "preconditions": ["list of conditions"],
            "effects": ["list of effects"],
            "confidence": 0.0-1.0
        }}
    ],
    "reasoning_trace": "Step-by-step reasoning",
    "estimated_duration": "seconds",
    "potential_risks": ["list of risks"]
}}
"""
    return prompt
```

### Safety-Conscious Prompting

When designing prompts for robotics applications, safety must be a primary consideration:

```python
SAFETY_CONSTRAINTS = """
SAFETY CONSTRAINTS:
- Do not plan actions that could cause harm to humans or property
- Avoid movements that exceed robot kinematic limits
- Consider collision avoidance in all navigation tasks
- Verify object stability before manipulation
- Include safety checks in action sequences
"""
```

## Task Decomposition Techniques

### Hierarchical Task Networks

LLMs excel at breaking down complex tasks into manageable subtasks. The cognitive planning system should be able to decompose high-level commands:

```python
def decompose_task(llm_client: LLMClient, command: str, robot_state: Dict) -> Dict:
    prompt = f"""
Decompose the following command into a sequence of executable actions for a humanoid robot:

COMMAND: {command}

ROBOT STATE: {json.dumps(robot_state, indent=2)}

Provide a hierarchical breakdown of the task, identifying:
1. Main objective
2. Subtasks required to achieve the objective
3. Dependencies between subtasks
4. Expected outcomes for each subtask
"""
    response = llm_client.generate_response(prompt)
    return parse_task_decomposition(response)
```

### Context-Aware Planning

Effective cognitive planning must consider the current context:

- Robot's current location and state
- Environmental conditions
- Available objects and their properties
- Previous actions and their outcomes

## Context Management and Memory Systems

### Short-Term Context Management

Robots often need to maintain context across multiple interactions:

```python
class ContextManager:
    def __init__(self, max_context_length: int = 10):
        self.context_history = []
        self.max_context_length = max_context_length

    def add_context(self, entry: Dict):
        self.context_history.append(entry)
        if len(self.context_history) > self.max_context_length:
            self.context_history.pop(0)

    def get_current_context(self) -> Dict:
        return {
            "recent_actions": self.context_history[-5:],
            "environment_state": self.get_environment_state(),
            "task_progress": self.get_task_progress()
        }
```

### Long-Term Memory Integration

For complex tasks, robots may need to access long-term memory:

```python
class LongTermMemory:
    def __init__(self):
        self.knowledge_base = {}
        self.learnt_patterns = []

    def store_experience(self, experience: Dict):
        # Store successful action sequences for future reference
        pass

    def retrieve_relevant_knowledge(self, current_task: str) -> Dict:
        # Retrieve relevant past experiences
        pass
```

## Safety Constraints and Validation

### Safety Validation Pipeline

Before executing any action sequence, the cognitive planning system should validate safety:

```python
class SafetyValidator:
    def __init__(self):
        self.safety_rules = [
            self.check_collision_avoidance,
            self.verify_kinematic_limits,
            self.validate_object_stability,
            self.ensure_human_safety
        ]

    def validate_action_sequence(self, action_sequence: List[Dict], robot_state: Dict) -> Dict:
        validation_results = {
            "is_safe": True,
            "violations": [],
            "suggestions": []
        }

        for rule in self.safety_rules:
            result = rule(action_sequence, robot_state)
            if not result["is_safe"]:
                validation_results["is_safe"] = False
                validation_results["violations"].extend(result["violations"])

        return validation_results

    def check_collision_avoidance(self, action_sequence: List[Dict], robot_state: Dict) -> Dict:
        # Implement collision checking logic
        pass
```

### Risk Assessment

LLMs can be prompted to assess risks in their action plans:

```python
def assess_risks(llm_client: LLMClient, action_sequence: List[Dict]) -> List[str]:
    prompt = f"""
Analyze the following action sequence for potential risks:

ACTION SEQUENCE: {json.dumps(action_sequence, indent=2)}

Identify potential risks including:
- Physical safety risks
- Task failure risks
- Environmental risks
- Human-robot interaction risks

Rate each risk as High, Medium, or Low and suggest mitigation strategies.
"""
    response = llm_client.generate_response(prompt)
    return parse_risk_assessment(response)
```

## Cognitive Planning Concepts and Implementation

### The Planning Pipeline

The cognitive planning system follows a structured pipeline:

1. **Command Interpretation**: Parse and understand the human command
2. **Context Analysis**: Assess current state and environmental conditions
3. **Task Decomposition**: Break down the command into subtasks
4. **Action Sequencing**: Generate executable action sequences
5. **Validation**: Check safety and feasibility
6. **Execution Planning**: Prepare for ROS 2 action execution

### Implementation Architecture

```python
class CognitivePlanner:
    def __init__(self, llm_client: LLMClient):
        self.llm_client = llm_client
        self.context_manager = ContextManager()
        self.safety_validator = SafetyValidator()

    def plan_for_command(self, command: str, robot_state: Dict, environment: Dict) -> Dict:
        # Step 1: Create structured prompt
        prompt = create_robotics_prompt(command, robot_state, environment)

        # Step 2: Generate action sequence using LLM
        response = self.llm_client.generate_response(prompt)

        # Step 3: Parse and validate the response
        action_sequence = self.parse_llm_response(response)

        # Step 4: Validate safety
        safety_check = self.safety_validator.validate_action_sequence(
            action_sequence, robot_state
        )

        if not safety_check["is_safe"]:
            raise ValueError(f"Safety validation failed: {safety_check['violations']}")

        # Step 5: Return validated action sequence
        return {
            "command": command,
            "action_sequence": action_sequence,
            "reasoning": self.extract_reasoning(response),
            "confidence": self.calculate_confidence(action_sequence)
        }
```

## LLM-Based Action Planning Pipeline

### Action Planning Workflow

The action planning pipeline integrates LLM reasoning with ROS 2 execution:

```python
class ActionPlanningPipeline:
    def __init__(self, cognitive_planner: CognitivePlanner):
        self.cognitive_planner = cognitive_planner
        self.ros2_interface = ROS2Interface()

    def execute_command(self, command: str) -> Dict:
        # Get current robot and environment state
        robot_state = self.ros2_interface.get_robot_state()
        environment = self.ros2_interface.get_environment_state()

        # Plan the action sequence
        plan = self.cognitive_planner.plan_for_command(
            command, robot_state, environment
        )

        # Execute the action sequence via ROS 2
        execution_result = self.ros2_interface.execute_action_sequence(
            plan["action_sequence"]
        )

        return {
            "plan": plan,
            "execution_result": execution_result,
            "success": execution_result["status"] == "completed"
        }
```

### Integration with ROS 2 Action Servers

The cognitive planning system interfaces with ROS 2 action servers to execute planned actions:

```python
import rclpy
from rclpy.action import ActionClient
from rclpy.node import Node

class ROS2Interface(Node):
    def __init__(self):
        super().__init__('cognitive_planner_interface')
        self.action_clients = {}

    def execute_action_sequence(self, action_sequence: List[Dict]) -> Dict:
        results = []
        for action in action_sequence:
            result = self.execute_single_action(action)
            results.append(result)
            if not result["success"]:
                break  # Stop on first failure

        return {
            "results": results,
            "status": "completed" if all(r["success"] for r in results) else "failed",
            "message": f"Executed {len(results)} actions"
        }

    def execute_single_action(self, action: Dict) -> Dict:
        action_type = action["action_type"]
        parameters = action["parameters"]

        if action_type == "move_to":
            return self.execute_navigation_action(parameters)
        elif action_type == "pick_object":
            return self.execute_manipulation_action(parameters)
        # Add other action types as needed
```

## Reasoning Trace and Explanation Systems

### Explainable AI for Robotics

To build trust and enable debugging, cognitive planning systems should provide explanations:

```python
def generate_explanation(plan: Dict, command: str) -> str:
    return f"""
EXPLANATION FOR COMMAND: "{command}"

REASONING TRACE:
{plan['reasoning']}

ACTION SEQUENCE:
{json.dumps(plan['action_sequence'], indent=2)}

CONFIDENCE: {plan['confidence']}

This plan was generated by analyzing the command, considering the robot's capabilities
and environmental constraints, and decomposing the task into executable actions.
Each action includes safety checks and dependency management.
"""
```

### Debugging and Monitoring

Cognitive planning systems need robust debugging capabilities:

```python
class PlanningDebugger:
    def __init__(self):
        self.planning_log = []

    def log_planning_step(self, step: str, data: Any):
        self.planning_log.append({
            "timestamp": time.time(),
            "step": step,
            "data": data
        })

    def generate_debug_report(self, command: str, plan: Dict) -> str:
        # Generate detailed report for debugging planning decisions
        pass
```

## LLM Integration with Robot Capabilities

### Robot Capability Modeling

The cognitive planning system must understand the robot's specific capabilities:

```python
class RobotCapabilities:
    def __init__(self, config_file: str):
        self.config = self.load_config(config_file)
        self.capabilities = {
            "navigation": self.config.get("navigation", {}),
            "manipulation": self.config.get("manipulation", {}),
            "perception": self.config.get("perception", {}),
            "communication": self.config.get("communication", {})
        }

    def get_capability_description(self) -> str:
        return f"""
NAVIGATION:
- Max speed: {self.capabilities['navigation'].get('max_speed', 'N/A')}
- Turning radius: {self.capabilities['navigation'].get('turning_radius', 'N/A')}

MANIPULATION:
- Reach: {self.capabilities['manipulation'].get('reach', 'N/A')}
- Payload: {self.capabilities['manipulation'].get('payload', 'N/A')}
- Degrees of freedom: {self.capabilities['manipulation'].get('dof', 'N/A')}
"""
```

### Capability-Aware Planning

LLMs should be aware of robot limitations when generating plans:

```python
def create_capability_aware_prompt(command: str, robot_caps: RobotCapabilities) -> str:
    capabilities_desc = robot_caps.get_capability_description()

    return f"""
You are planning actions for a humanoid robot with the following capabilities:

{capabilities_desc}

HUMAN COMMAND: "{command}"

Generate an action sequence that respects the robot's capabilities and limitations.
Do not plan actions that exceed the robot's physical or functional limits.
"""
```

## Integration with Action Systems

### ROS 2 Action Architecture

The cognitive planning system integrates with ROS 2's action architecture:

```python
# Example action interface
class VLAActionInterface:
    def __init__(self, node: Node):
        self.action_clients = {
            'navigation': ActionClient(node, NavigateToPose, 'navigate_to_pose'),
            'manipulation': ActionClient(node, PickupObject, 'pickup_object'),
            'gripper': ActionClient(node, GripperCommand, 'gripper_command')
        }

    def execute_navigation(self, target_pose: Pose) -> Future:
        goal = NavigateToPose.Goal()
        goal.pose = target_pose
        return self.action_clients['navigation'].send_goal_async(goal)

    def execute_manipulation(self, object_info: Dict) -> Future:
        goal = PickupObject.Goal()
        goal.object = object_info
        return self.action_clients['manipulation'].send_goal_async(goal)
```

### Action Sequencing and Coordination

Complex tasks require coordination between multiple action systems:

```python
class ActionSequencer:
    def __init__(self, action_interface: VLAActionInterface):
        self.action_interface = action_interface
        self.current_sequence = None

    async def execute_sequence(self, action_sequence: List[Dict]) -> Dict:
        results = []

        for i, action in enumerate(action_sequence):
            # Wait for preconditions
            await self.wait_for_preconditions(action)

            # Execute the action
            result = await self.execute_action(action)
            results.append(result)

            # Check if sequence should continue
            if not result["success"]:
                return {
                    "success": False,
                    "completed_actions": i + 1,
                    "results": results,
                    "error": result.get("error", "Action failed")
                }

        return {
            "success": True,
            "completed_actions": len(action_sequence),
            "results": results
        }
```

## Performance Optimization Techniques

### Caching and Pre-computation

To improve response times, cache common planning patterns:

```python
class PlanningCache:
    def __init__(self, max_size: int = 1000):
        self.cache = {}
        self.max_size = max_size

    def get_cached_plan(self, command_hash: str) -> Optional[Dict]:
        return self.cache.get(command_hash)

    def cache_plan(self, command_hash: str, plan: Dict):
        if len(self.cache) >= self.max_size:
            # Remove oldest entry
            oldest_key = next(iter(self.cache))
            del self.cache[oldest_key]

        self.cache[command_hash] = plan
```

### Model Optimization

Consider using smaller, specialized models for specific tasks:

```python
class OptimizedLLMInterface:
    def __init__(self):
        self.specialized_models = {
            "navigation": self.load_navigation_model(),
            "manipulation": self.load_manipulation_model(),
            "general": self.load_general_model()
        }

    def select_model_for_task(self, task_type: str):
        return self.specialized_models.get(task_type, self.specialized_models["general"])
```

## API Rate Limiting and Cost Management

### Rate Limiting

Implement rate limiting to manage API costs:

```python
import time
from collections import deque

class RateLimiter:
    def __init__(self, max_requests: int, time_window: int):
        self.max_requests = max_requests
        self.time_window = time_window
        self.requests = deque()

    def can_make_request(self) -> bool:
        now = time.time()
        # Remove old requests outside the time window
        while self.requests and self.requests[0] <= now - self.time_window:
            self.requests.popleft()

        return len(self.requests) < self.max_requests

    def record_request(self):
        self.requests.append(time.time())
```

### Cost Optimization Strategies

```python
class CostOptimizer:
    def __init__(self):
        self.cost_tracking = {
            "total_tokens": 0,
            "requests_count": 0,
            "estimated_cost": 0.0
        }

    def optimize_prompt_length(self, prompt: str) -> str:
        # Implement logic to reduce prompt length while preserving essential information
        pass

    def suggest_cost_effective_alternatives(self) -> List[str]:
        return [
            "Use smaller models for simple tasks",
            "Implement caching for common queries",
            "Optimize prompt length and structure",
            "Consider on-premises models for high-volume tasks"
        ]
```

## Troubleshooting Common Issues

### Prompt Engineering Problems

Common issues in LLM-based cognitive planning:

1. **Inconsistent outputs**: Use structured prompts and response parsing
2. **Overly complex plans**: Limit action sequence length and complexity
3. **Safety violations**: Implement comprehensive validation layers
4. **Context confusion**: Maintain clear context boundaries

### LLM Integration Issues

```python
# Common troubleshooting approaches
TROUBLESHOOTING_GUIDE = {
    "slow_response": [
        "Check API connection and rate limits",
        "Optimize prompt length",
        "Consider using faster models for simple tasks"
    ],
    "inaccurate_planning": [
        "Review prompt structure and examples",
        "Add more specific constraints and context",
        "Implement response validation"
    ],
    "safety_violations": [
        "Add explicit safety constraints to prompts",
        "Implement multi-layer validation",
        "Use conservative safety thresholds"
    ]
}
```

## Implementation Examples

### Basic Cognitive Planning Example

```python
def main():
    # Initialize components
    llm_client = LLMClient(model="gpt-4")
    cognitive_planner = CognitivePlanner(llm_client)

    # Example command
    command = "Go to the kitchen and bring me a cup from the table"

    # Robot and environment state
    robot_state = {
        "capabilities": {
            "navigation": {"max_speed": 1.0, "turning_radius": 0.5},
            "manipulation": {"reach": 1.2, "payload": 2.0}
        },
        "location": {"x": 0.0, "y": 0.0, "z": 0.0}
    }

    environment = {
        "locations": {
            "kitchen": {"x": 5.0, "y": 3.0},
            "table": {"x": 5.5, "y": 3.5, "z": 0.8}
        },
        "objects": [
            {"name": "cup", "location": "table", "graspable": True}
        ]
    }

    # Plan and execute
    try:
        plan = cognitive_planner.plan_for_command(command, robot_state, environment)
        print(f"Generated plan: {json.dumps(plan, indent=2)}")
    except Exception as e:
        print(f"Planning failed: {e}")

if __name__ == "__main__":
    main()
```

### Advanced Integration Example

```python
class AdvancedCognitivePlanner:
    def __init__(self):
        self.llm_client = LLMClient()
        self.planning_cache = PlanningCache()
        self.safety_validator = SafetyValidator()
        self.context_manager = ContextManager()
        self.rate_limiter = RateLimiter(max_requests=10, time_window=60)

    def robust_plan_command(self, command: str, robot_state: Dict, environment: Dict) -> Dict:
        # Check rate limits
        if not self.rate_limiter.can_make_request():
            raise Exception("Rate limit exceeded")

        # Check cache first
        command_hash = hash(command + str(robot_state) + str(environment))
        cached_plan = self.planning_cache.get_cached_plan(command_hash)
        if cached_plan:
            return cached_plan

        # Add context
        context = self.context_manager.get_current_context()

        # Plan command
        plan = self.cognitive_planner.plan_for_command(
            command,
            {**robot_state, **context},
            environment
        )

        # Validate safety
        safety_check = self.safety_validator.validate_action_sequence(
            plan["action_sequence"],
            robot_state
        )

        if not safety_check["is_safe"]:
            raise ValueError(f"Safety validation failed: {safety_check['violations']}")

        # Cache result
        self.planning_cache.cache_plan(command_hash, plan)
        self.rate_limiter.record_request()

        return plan
```

## Summary

This chapter has covered the essential aspects of cognitive planning with LLMs for robotics applications:

1. **LLM Integration**: Understanding how to effectively use LLMs for task planning
2. **Prompt Engineering**: Creating structured prompts for consistent, safe responses
3. **Task Decomposition**: Breaking down complex commands into executable actions
4. **Safety Validation**: Ensuring planned actions are safe and feasible
5. **ROS 2 Integration**: Connecting cognitive planning with action execution systems
6. **Performance Optimization**: Managing costs and response times

The cognitive planning system serves as the intelligent bridge between human commands and robot actions, enabling sophisticated autonomous behavior in humanoid robots. By properly implementing these concepts, you can create VLA systems that understand natural language commands and execute them safely and effectively.