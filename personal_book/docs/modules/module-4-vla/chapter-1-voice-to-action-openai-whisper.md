# Chapter 1: Voice-to-Action with OpenAI Whisper

## Introduction to OpenAI Whisper for Robotics

OpenAI Whisper is a state-of-the-art Automatic Speech Recognition (ASR) system that converts human speech into text. For robotics applications, Whisper provides a powerful foundation for voice command processing, enabling robots to understand and respond to natural language instructions. This chapter will guide you through implementing Whisper-based voice processing systems for humanoid robots.

### Whisper Architecture and Capabilities

Whisper is built on a transformer-based architecture that has been trained on a large dataset of multilingual and multitask supervised data. The model is designed to handle various speech recognition tasks including:

- **Speech Recognition**: Converting audio to text
- **Language Identification**: Detecting the language being spoken
- **Speech Translation**: Translating speech from one language to another
- **Timestamp Generation**: Providing precise timing information for spoken words

For robotics applications, the core capability of interest is speech recognition, which can be enhanced with timestamp generation to enable real-time command processing.

### Comparison with Other ASR Systems

| Feature | Whisper | Google Speech-to-Text | Microsoft Azure Speech | Vosk |
|---------|---------|---------------------|----------------------|------|
| Open Source | Partial (model weights) | No | No | Yes |
| Real-time Processing | Yes | Yes | Yes | Yes |
| Multilingual Support | Excellent | Good | Good | Good |
| Offline Processing | With model download | Cloud only | Cloud only | Yes |
| Accuracy | High | High | High | Moderate |
| Cost | API-based | Pay-per-use | Pay-per-use | Free |
| Robotics Integration | Good | Good | Good | Good |

Whisper offers excellent multilingual support and can be used both in cloud and offline scenarios, making it ideal for robotics applications where connectivity may be limited.

## Installation and Setup Guide

### Prerequisites

- Python 3.8 or higher
- OpenAI API key (for using the API)
- Optional: PyTorch for local model execution

### Installation

```bash
pip install openai
# For local Whisper processing
pip install torch torchaudio
pip install openai-whisper
```

### API Key Configuration

```python
import openai

# Set your OpenAI API key
openai.api_key = "YOUR_API_KEY_HERE"

# Or load from environment variable
import os
openai.api_key = os.getenv("OPENAI_API_KEY")
```

For local processing without API usage:

```bash
# Install Whisper for local processing
pip install git+https://github.com/openai/whisper.git
```

## Audio Preprocessing Techniques

### Audio Format Requirements

Whisper works best with audio in the following formats:
- **Sample Rate**: 16kHz (for optimal performance)
- **Channels**: Mono (1 channel)
- **Format**: WAV, MP3, or other common formats

### Preprocessing Pipeline

```python
import librosa
import numpy as np

def preprocess_audio(audio_path, target_sr=16000):
    """
    Preprocess audio for Whisper processing
    """
    # Load audio file
    audio, sr = librosa.load(audio_path, sr=target_sr)

    # Normalize audio
    audio = audio / np.max(np.abs(audio))

    # Apply noise reduction (optional)
    from scipy import signal
    b, a = signal.butter(10, 0.2, btype='highpass', fs=sr)
    audio = signal.filtfilt(b, a, audio)

    return audio, sr

def audio_to_text_whisper(audio_path):
    """
    Convert audio to text using Whisper
    """
    import whisper

    # Load model (use 'tiny', 'base', 'small', 'medium', 'large')
    model = whisper.load_model("base")

    # Transcribe
    result = model.transcribe(audio_path)

    return result["text"]
```

### Real-time Audio Processing

For real-time voice command processing, you'll need to implement a streaming approach:

```python
import pyaudio
import wave
import threading
import queue
import time

class RealTimeWhisperProcessor:
    def __init__(self, model_size="base"):
        import whisper
        self.model = whisper.load_model(model_size)
        self.audio_queue = queue.Queue()
        self.is_recording = False

    def record_audio(self, duration=5, sample_rate=16000, chunk=1024):
        """
        Record audio in real-time
        """
        p = pyaudio.PyAudio()

        stream = p.open(format=pyaudio.paInt16,
                       channels=1,
                       rate=sample_rate,
                       input=True,
                       frames_per_buffer=chunk)

        print("Recording...")

        frames = []
        for i in range(0, int(sample_rate / chunk * duration)):
            data = stream.read(chunk)
            frames.append(data)

        print("Recording finished")

        stream.stop_stream()
        stream.close()
        p.terminate()

        # Save to temporary file for Whisper processing
        temp_filename = f"temp_recording_{int(time.time())}.wav"
        wf = wave.open(temp_filename, 'wb')
        wf.setnchannels(1)
        wf.setsampwidth(p.get_sample_size(pyaudio.paInt16))
        wf.setframerate(sample_rate)
        wf.writeframes(b''.join(frames))
        wf.close()

        return temp_filename

    def transcribe_audio(self, audio_file):
        """
        Transcribe audio file using Whisper
        """
        result = self.model.transcribe(audio_file)
        return result["text"]

    def process_voice_command(self, duration=5):
        """
        Process a voice command in real-time
        """
        audio_file = self.record_audio(duration=duration)
        text = self.transcribe_audio(audio_file)

        # Clean up temporary file
        import os
        os.remove(audio_file)

        return text
```

## Voice Command Processing

### Command Parsing Architecture

The voice command processing pipeline consists of several stages:

1. **Audio Input**: Capture voice commands from microphone or audio file
2. **Speech-to-Text**: Convert speech to text using Whisper
3. **Command Parsing**: Parse natural language into structured commands
4. **Action Mapping**: Map parsed commands to robot actions
5. **Execution**: Execute the robot actions

### Voice Command Parser Implementation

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
```

## Implementation Examples

### Basic Voice Command System

```python
import openai
import json
from typing import Dict, Any

class VoiceToActionSystem:
    def __init__(self, openai_api_key: str = None):
        if openai_api_key:
            openai.api_key = openai_api_key
        self.command_parser = VoiceCommandParser()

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
        processor = RealTimeWhisperProcessor()
        text = processor.process_voice_command(duration=duration)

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

### Advanced Voice Processing with Context

```python
class ContextAwareVoiceProcessor:
    def __init__(self):
        self.command_parser = VoiceCommandParser()
        self.context = {}

    def set_context(self, environment_context: Dict):
        """
        Set environmental context for better command understanding
        """
        self.context = environment_context

    def process_command_with_context(self, text: str, robot_state: Dict) -> Dict:
        """
        Process command considering environmental context
        """
        parsed_command = self.command_parser.parse_command(text)

        # Enhance command with context
        if parsed_command['action'] == 'move_to':
            # Resolve location using context
            location = parsed_command['target']
            if location in self.context.get('locations', {}):
                parsed_command['coordinates'] = self.context['locations'][location]

        elif parsed_command['action'] == 'pick_object':
            # Resolve object using context
            obj_name = parsed_command['object']
            if 'objects' in self.context:
                # Find object in environment
                for obj in self.context['objects']:
                    if obj_name in obj.get('name', '').lower() or obj_name in obj.get('type', '').lower():
                        parsed_command['object_info'] = obj
                        break

        return parsed_command
```

## Performance Optimization

### Whisper Model Selection

Different Whisper models offer trade-offs between speed and accuracy:

- **Tiny**: Fastest, least accurate (good for real-time applications)
- **Base**: Good balance of speed and accuracy
- **Small**: Better accuracy, slower
- **Medium**: High accuracy, slower
- **Large**: Highest accuracy, slowest

```python
def select_model_for_robotics(use_case: str = "real_time"):
    """
    Select appropriate Whisper model based on use case
    """
    model_mapping = {
        "real_time": "tiny",      # For real-time processing
        "accuracy": "large",      # For high accuracy requirements
        "balanced": "base",       # For balanced performance
        "offline": "small"        # For offline processing
    }

    return model_mapping.get(use_case, "base")
```

### Caching and Optimization

```python
from functools import lru_cache
import time

class OptimizedVoiceProcessor:
    def __init__(self):
        self.command_parser = VoiceCommandParser()
        self.cache = {}
        self.cache_ttl = 300  # 5 minutes

    @lru_cache(maxsize=128)
    def cached_transcribe(self, audio_path: str, model_size: str = "base"):
        """
        Cached transcription to avoid repeated processing
        """
        import whisper
        model = whisper.load_model(model_size)
        result = model.transcribe(audio_path)
        return result["text"]

    def process_with_cache(self, audio_path: str, robot_capabilities: Dict):
        """
        Process audio with caching for repeated commands
        """
        # Create cache key based on audio content
        import hashlib
        with open(audio_path, 'rb') as f:
            audio_hash = hashlib.md5(f.read()).hexdigest()

        cache_key = f"{audio_hash}_{hash(str(robot_capabilities))}"

        # Check cache first
        if cache_key in self.cache:
            cached_result, timestamp = self.cache[cache_key]
            if time.time() - timestamp < self.cache_ttl:
                return cached_result

        # Process normally if not in cache
        result = self.process_voice_command(audio_path, robot_capabilities)

        # Store in cache
        self.cache[cache_key] = (result, time.time())

        return result
```

## Troubleshooting Common Issues

### Audio Quality Problems

1. **Background Noise**: Use noise reduction preprocessing
2. **Low Volume**: Normalize audio before processing
3. **Wrong Sample Rate**: Convert to 16kHz for optimal Whisper performance
4. **Poor Microphone Quality**: Consider using higher quality audio equipment

### Whisper API Issues

1. **Rate Limiting**: Implement proper rate limiting and retry logic
2. **API Key Issues**: Verify API key and permissions
3. **Network Connectivity**: Implement fallback mechanisms for offline processing

### Command Parsing Issues

1. **Ambiguous Commands**: Implement context-aware parsing
2. **Low Recognition Accuracy**: Use confidence thresholds
3. **Unrecognized Commands**: Provide fallback mechanisms

## Summary

This chapter has covered the implementation of voice-to-action systems using OpenAI Whisper for robotics applications. We've explored:

- Whisper architecture and capabilities for robotics
- Installation and setup procedures
- Audio preprocessing techniques
- Real-time voice processing
- Command parsing and validation
- Performance optimization strategies
- Common troubleshooting approaches

The next chapter will build on this foundation by implementing cognitive planning systems using Large Language Models to convert high-level commands into actionable robot tasks.