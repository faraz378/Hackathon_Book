# ROS 2 Action Sequences Example

This example demonstrates ROS 2 action sequences for humanoid robot control.

## Action Message Definition

First, create the action message definition file:

**action/VLAAction.action**:
```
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

## Action Server Implementation

```python
#!/usr/bin/env python3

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
        self.get_logger().info(f'Received goal: {goal_request.command}')
        return GoalResponse.ACCEPT

    def cancel_callback(self, goal_handle):
        """Accept or reject a cancel request"""
        self.get_logger().info('Received cancel request')
        return CancelResponse.ACCEPT

    def execute_callback(self, goal_handle):
        """Execute the complete VLA action sequence"""
        self.get_logger().info(f'Executing goal: {goal_handle.request.command}')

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
                feedback_msg.current_status = f"Executing {self.current_action}"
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

## Action Client Implementation

```python
#!/usr/bin/env python3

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

        self.get_logger().info('Waiting for action server...')
        self._action_client.wait_for_server()

        self.get_logger().info('Sending goal...')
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

def main(args=None):
    rclpy.init(args=args)
    action_client = VLAActionClient()

    # Example action sequence
    action_sequence = [
        {
            "action_type": "move_to",
            "parameters": {
                "target": "kitchen",
                "coordinates": [1.0, 2.0, 0.0]
            }
        },
        {
            "action_type": "look_at",
            "parameters": {
                "target": "red cup"
            }
        },
        {
            "action_type": "pick_object",
            "parameters": {
                "object": "red cup"
            }
        }
    ]

    # Send command
    action_client.send_vla_command("Pick up the red cup", action_sequence)

    # Spin to process callbacks
    try:
        rclpy.spin(action_client)
    except KeyboardInterrupt:
        pass
    finally:
        action_client.destroy_node()
        rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## Action Sequencer with Error Handling

```python
import rclpy
from rclpy.action import ActionClient
from rclpy.node import Node
from vla_actions.action import VLAAction
from rclpy.action import GoalStatus
import json
import time

class VLAActionSequencer(Node):
    def __init__(self):
        super().__init__('vla_action_sequencer')
        self.action_client = ActionClient(self, VLAAction, 'vla_action')
        self.active_goals = {}

    def execute_action_sequence(self, command: str, action_sequence: list,
                              timeout: float = 300.0) -> dict:
        """
        Execute a sequence of actions with error handling and recovery
        """
        result = {
            "command": command,
            "success": False,
            "executed_actions": [],
            "failed_actions": [],
            "execution_time": 0.0,
            "status": "unknown"
        }

        start_time = time.time()

        try:
            # Send the action sequence to the server
            goal_msg = VLAAction.Goal()
            goal_msg.command = command
            goal_msg.action_sequence = [json.dumps(action) for action in action_sequence]

            # Wait for server
            if not self.action_client.wait_for_server(timeout_sec=5.0):
                result["status"] = "server_not_available"
                result["error"] = "Action server not available"
                return result

            # Send goal
            goal_future = self.action_client.send_goal_async(goal_msg)
            goal_response = goal_future.result()

            if not goal_response.accepted:
                result["status"] = "goal_rejected"
                result["error"] = "Goal was rejected by server"
                return result

            # Get result
            result_future = goal_response.get_result_async()
            action_result = result_future.result()

            # Process result
            if action_result.status == GoalStatus.STATUS_SUCCEEDED:
                result["success"] = True
                result["status"] = "completed"
                result["executed_actions"] = action_sequence
                result["execution_time"] = time.time() - start_time
            else:
                result["status"] = "failed"
                result["error"] = f"Action failed with status: {action_result.status}"

        except Exception as e:
            result["status"] = "error"
            result["error"] = str(e)

        return result

    def execute_with_retry(self, command: str, action_sequence: list,
                          max_retries: int = 3) -> dict:
        """
        Execute action sequence with retry logic
        """
        for attempt in range(max_retries):
            self.get_logger().info(f'Execution attempt {attempt + 1}/{max_retries}')
            result = self.execute_action_sequence(command, action_sequence)

            if result["success"]:
                return result

            if attempt < max_retries - 1:
                self.get_logger().info(f'Attempt {attempt + 1} failed, retrying...')
                time.sleep(2.0)  # Wait before retry

        return result

    def cancel_active_goal(self, goal_handle):
        """
        Cancel an active goal
        """
        cancel_future = goal_handle.cancel_goal_async()
        cancel_response = cancel_future.result()
        return cancel_response

# Example usage
def main():
    rclpy.init()
    sequencer = VLAActionSequencer()

    # Define an action sequence
    action_sequence = [
        {
            "action_type": "move_to",
            "parameters": {"target": "kitchen", "coordinates": [1.0, 2.0, 0.0]}
        },
        {
            "action_type": "look_at",
            "parameters": {"target": "red cup"}
        },
        {
            "action_type": "pick_object",
            "parameters": {"object": "red cup"}
        },
        {
            "action_type": "move_to",
            "parameters": {"target": "table", "coordinates": [3.0, 1.0, 0.0]}
        },
        {
            "action_type": "place_object",
            "parameters": {"object": "red cup", "location": "table"}
        }
    ]

    # Execute the sequence
    result = sequencer.execute_with_retry(
        "Move red cup from kitchen to table",
        action_sequence,
        max_retries=2
    )

    print(f"Execution result: {result}")

    sequencer.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## Advanced Action Sequencing with Coordination

```python
import rclpy
from rclpy.node import Node
from rclpy.action import ActionClient
from vla_actions.action import VLAAction
import json
import threading
from concurrent.futures import ThreadPoolExecutor
from typing import List, Dict

class CoordinatedActionSequencer(Node):
    def __init__(self):
        super().__init__('coordinated_action_sequencer')
        self.action_clients = {
            'upper_body': ActionClient(self, VLAAction, 'upper_body_vla_action'),
            'lower_body': ActionClient(self, VLAAction, 'lower_body_vla_action'),
            'head': ActionClient(self, VLAAction, 'head_vla_action')
        }
        self.executor = ThreadPoolExecutor(max_workers=3)

    def execute_coordinated_sequence(self, coordinated_actions: Dict) -> Dict:
        """
        Execute coordinated actions across multiple robot subsystems
        """
        results = {}
        futures = {}

        # Submit actions to different subsystems in parallel
        for subsystem, action_sequence in coordinated_actions.items():
            if subsystem in self.action_clients:
                future = self.executor.submit(
                    self.execute_subsystem_actions,
                    subsystem,
                    action_sequence
                )
                futures[future] = subsystem

        # Collect results
        for future in futures:
            subsystem = futures[future]
            try:
                result = future.result(timeout=300.0)  # 5 minute timeout
                results[subsystem] = result
            except Exception as e:
                results[subsystem] = {
                    "success": False,
                    "error": str(e),
                    "status": "timeout_or_error"
                }

        # Check if all subsystems completed successfully
        all_successful = all(
            result.get("success", False) for result in results.values()
        )

        return {
            "success": all_successful,
            "subsystem_results": results,
            "overall_status": "completed" if all_successful else "partial_failure"
        }

    def execute_subsystem_actions(self, subsystem: str, action_sequence: List[Dict]) -> Dict:
        """
        Execute actions for a specific subsystem
        """
        client = self.action_clients[subsystem]

        # Wait for server
        if not client.wait_for_server(timeout_sec=5.0):
            return {
                "success": False,
                "error": f"Server not available for {subsystem}",
                "status": "server_not_available"
            }

        # Create and send goal
        goal_msg = VLAAction.Goal()
        goal_msg.command = f"Coordinated action for {subsystem}"
        goal_msg.action_sequence = [json.dumps(action) for action in action_sequence]

        goal_future = client.send_goal_async(goal_msg)
        goal_response = goal_future.result()

        if not goal_response.accepted:
            return {
                "success": False,
                "error": f"Goal rejected by {subsystem} server",
                "status": "goal_rejected"
            }

        # Get result
        result_future = goal_response.get_result_async()
        action_result = result_future.result()

        return {
            "success": action_result.status == 2,  # STATUS_SUCCEEDED
            "result": action_result.result,
            "status": "completed" if action_result.status == 2 else "failed"
        }

# Example coordinated action
def example_coordinated_action():
    """
    Example of coordinated action between different robot parts
    """
    coordinated_actions = {
        "upper_body": [
            {
                "action_type": "move_arm",
                "parameters": {"arm": "right", "position": [0.5, 0.2, 0.8]}
            },
            {
                "action_type": "grasp_object",
                "parameters": {"object": "cup", "gripper_position": 0.8}
            }
        ],
        "lower_body": [
            {
                "action_type": "move_base",
                "parameters": {"position": [2.0, 1.5, 0.0], "orientation": 0.0}
            }
        ],
        "head": [
            {
                "action_type": "look_at",
                "parameters": {"target": "cup", "coordinates": [0.5, 0.2, 0.8]}
            }
        ]
    }

    return coordinated_actions

if __name__ == '__main__':
    rclpy.init()
    coordinator = CoordinatedActionSequencer()

    # Execute coordinated action
    coordinated_actions = example_coordinated_action()
    result = coordinator.execute_coordinated_sequence(coordinated_actions)

    print(f"Coordinated execution result: {result}")

    coordinator.destroy_node()
    rclpy.shutdown()
```