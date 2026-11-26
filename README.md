
# Local LLM Code-Generation Assistant

An offline AI-powered code-generation assistant running on NVIDIA Jetson Orin Nano using Llama 3.2 3B and Ollama.

## Project Overview

This project helps field engineers generate microcontroller programs using natural-language instructions without requiring cloud-based AI services.

The LLM runs locally on the Jetson Orin Nano and generates Arduino-compatible C++ code.

## Features

- Local LLM inference using Llama 3.2 3B
- Ollama integration
- Offline code generation after initial setup
- Streamlit-based user interface
- Target microcontroller selection
- Arduino code generation
- Basic source-code validation
- Download generated Arduino sketches
- Local storage of generated sketches

## Hardware

- NVIDIA Jetson Orin Nano Developer Kit
- 8 GB RAM

## Software Requirements

- Ubuntu 24.04
- Python 3.12
- Ollama
- Llama 3.2 3B
- Streamlit
- Requests

## Architecture

User Input
    |
    v
Streamlit Interface
    |
    v
Python Application
    |
    v
Ollama Local API
    |
    v
Llama 3.2 3B
    |
    v
Generated Arduino C++ Code
    |
    v
Basic Validation and Download

## Installation

### 1. Install Ollama

Install Ollama using its official installation instructions:

https://ollama.com/

### 2. Download the model

```bash
ollama pull llama3.2:3b
```

### 3. Clone this repository

```bash
git clone https://github.com/Atharva5959/local-llm-code-assistant.git
cd local-llm-code-assistant
```

### 4. Create Python environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 5. Install dependencies

```bash
pip install streamlit requests
```

### 6. Run the application

Ensure Ollama is running:

```bash
sudo systemctl start ollama
```

Start Streamlit:

```bash
streamlit run app.py --server.address 127.0.0.1 --server.port 8501
```

Open:

http://127.0.0.1:8501

## Offline Operation

After downloading the model and installing the required dependencies, the application can generate code without an internet connection.

The application communicates with Ollama through the local endpoint:

http://127.0.0.1:11434

## Security Notes

Generated code should be reviewed before use.

Basic source-code checks are advisory and do not guarantee safety.

Compilation sandboxing and hardware deployment controls are separate security requirements.

## Hardware Target

The project is designed to generate embedded code for supported microcontroller platforms such as Arduino Uno and ESP32.

## Author

Atharva Sonar

GitHub: https://github.com/Atharva5959
