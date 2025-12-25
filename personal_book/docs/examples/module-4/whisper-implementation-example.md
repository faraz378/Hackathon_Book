# Whisper Implementation Example

This example demonstrates a complete implementation of Whisper-based voice processing for robotics applications.

## Basic Voice Command Processing

```python
import openai
import sounddevice as sd
import numpy as np
import scipy.io.wavfile as wavfile
import tempfile
import os
import json

class WhisperVoiceProcessor:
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

    def preprocess_audio(self, audio_path, target_sr=16000):
        """
        Preprocess audio for Whisper processing
        """
        import librosa
        # Load audio file
        audio, sr = librosa.load(audio_path, sr=target_sr)

        # Normalize audio
        audio = audio / np.max(np.abs(audio))

        # Apply noise reduction (optional)
        from scipy import signal
        b, a = signal.butter(10, 0.2, btype='highpass', fs=sr)
        audio = signal.filtfilt(b, a, audio)

        return audio, sr

# Example usage
if __name__ == "__main__":
    processor = WhisperVoiceProcessor()

    # Record and transcribe audio
    audio_data, sample_rate = processor.record_audio(duration=5)
    transcript = processor.transcribe_with_whisper(audio_data, sample_rate)
    print(f"Transcribed text: {transcript}")
```

## Voice Command Parser

```python
import json
import re
from typing import Dict, List, Optional

class VoiceCommandParser:
    def __init__(self):
        self.command_patterns = {
            'move': [
                r'move to (.+)',
                r'go to (.+)',
                r'walk to (.+)',
                r'go (.+)',
                r'move (.+)'
            ],
            'pick': [
                r'pick up (.+)',
                r'grab (.+)',
                r'take (.+)',
                r'get (.+)'
            ],
            'place': [
                r'place (.+) on (.+)',
                r'put (.+) on (.+)',
                r'drop (.+) on (.+)'
            ],
            'look': [
                r'look at (.+)',
                r'face (.+)',
                r'turn to (.+)'
            ],
            'stop': [
                r'stop',
                r'halt',
                r'freeze'
            ]
        }

    def parse_command(self, text: str) -> Dict:
        """
        Parse natural language command into structured action
        """
        text = text.lower().strip()

        for action_type, patterns in self.command_patterns.items():
            for pattern in patterns:
                match = re.search(pattern, text)
                if match:
                    groups = match.groups()
                    if action_type == 'move':
                        return {
                            'action': 'move_to',
                            'target': groups[0],
                            'confidence': 0.9
                        }
                    elif action_type == 'pick':
                        return {
                            'action': 'pick_object',
                            'object': groups[0],
                            'confidence': 0.9
                        }
                    elif action_type == 'place':
                        return {
                            'action': 'place_object',
                            'object': groups[0],
                            'location': groups[1],
                            'confidence': 0.9
                        }
                    elif action_type == 'look':
                        return {
                            'action': 'look_at',
                            'target': groups[0],
                            'confidence': 0.9
                        }
                    elif action_type == 'stop':
                        return {
                            'action': 'stop',
                            'confidence': 0.9
                        }

        # If no pattern matches, return as unknown command
        return {
            'action': 'unknown',
            'original_text': text,
            'confidence': 0.1
        }

    def validate_command(self, parsed_command: Dict, robot_capabilities: Dict) -> bool:
        """
        Validate if the robot can execute the parsed command
        """
        action = parsed_command['action']

        if action == 'unknown':
            return False

        # Check if robot has the required capability
        if action == 'move_to' and 'navigation' not in robot_capabilities.get('movements', []):
            return False
        elif action in ['pick_object', 'place_object'] and 'manipulation' not in robot_capabilities.get('movements', []):
            return False
        elif action == 'look_at' and 'head_control' not in robot_capabilities.get('movements', []):
            return False

        return True

# Example usage
if __name__ == "__main__":
    parser = VoiceCommandParser()

    # Example command
    command = "Go to the kitchen and pick up the red cup"
    parsed = parser.parse_command(command)
    print(f"Parsed command: {parsed}")

    # Validate against robot capabilities
    robot_caps = {
        'movements': ['navigation', 'manipulation', 'head_control'],
        'manipulation': ['gripper_control', 'arm_control'],
        'sensors': ['camera', 'microphone', 'imu']
    }

    is_valid = parser.validate_command(parsed, robot_caps)
    print(f"Command valid for robot: {is_valid}")
```

## Complete Voice-to-Action System

```python
import openai
import json
from typing import Dict, Any

class VoiceToActionSystem:
    def __init__(self, openai_api_key: str = None):
        if openai_api_key:
            openai.api_key = openai_api_key
        self.command_parser = VoiceCommandParser()
        self.whisper_processor = WhisperVoiceProcessor()

    def process_voice_command(self, audio_file_path: str, robot_capabilities: Dict) -> Dict:
        """
        Complete pipeline: Audio -> Text -> Command -> Action
        """
        # Step 1: Convert audio to text using Whisper API
        try:
            with open(audio_file_path, "rb") as audio_file:
                transcript = openai.Audio.transcribe("whisper-1", audio_file)
                text = transcript.text
        except Exception as e:
            return {
                'success': False,
                'error': f'Whisper transcription failed: {str(e)}',
                'action': None
            }

        # Step 2: Parse the command
        parsed_command = self.command_parser.parse_command(text)

        # Step 3: Validate command against robot capabilities
        if not self.command_parser.validate_command(parsed_command, robot_capabilities):
            return {
                'success': False,
                'error': 'Robot cannot execute this command',
                'action': parsed_command
            }

        # Step 4: Return structured action
        return {
            'success': True,
            'original_text': text,
            'parsed_action': parsed_command,
            'confidence': parsed_command.get('confidence', 0.5)
        }

    def process_real_time_command(self, duration: int = 5, robot_capabilities: Dict) -> Dict:
        """
        Process voice command in real-time
        """
        processor = self.whisper_processor
        text = processor.transcribe_with_whisper(*processor.record_audio(duration=duration))

        # Parse the command
        parsed_command = self.command_parser.parse_command(text)

        # Validate command against robot capabilities
        if not self.command_parser.validate_command(parsed_command, robot_capabilities):
            return {
                'success': False,
                'error': 'Robot cannot execute this command',
                'action': parsed_command
            }

        return {
            'success': True,
            'original_text': text,
            'parsed_action': parsed_command,
            'confidence': parsed_command.get('confidence', 0.5)
        }

# Example usage
if __name__ == "__main__":
    # Initialize the system
    vta_system = VoiceToActionSystem(openai_api_key="your-api-key")

    # Define robot capabilities
    robot_caps = {
        'movements': ['navigation', 'manipulation', 'head_control'],
        'manipulation': ['gripper_control', 'arm_control'],
        'sensors': ['camera', 'microphone', 'imu']
    }

    # Process a voice command (from audio file)
    result = vta_system.process_voice_command("command.wav", robot_caps)
    print(f"Result: {json.dumps(result, indent=2)}")
```