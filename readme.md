# VoiceBot EC2 Jenkins

A real-time AI Voice Assistant built using FastAPI, WebRTC, OpenAI, FastRTC, Jenkins CI/CD, and AWS EC2 deployment.

This project enables low-latency conversational voice interaction with:
- Speech-to-Text (STT)
- Streaming LLM responses
- Text-to-Speech (TTS)
- User interruption handling
- Multi-user WebRTC sessions
- Automated Jenkins deployment pipeline

---

# Features

- Real-time voice conversation
- WebRTC audio streaming
- Streaming OpenAI responses
- Low-latency sentence-wise TTS playback
- Interruptible AI speech (barge-in support)
- Concurrent multi-user sessions
- FastAPI backend
- Jenkins CI/CD pipeline
- AWS EC2 deployment ready
- Health monitoring endpoint

---

# Architecture

```text
User Voice
    ↓
WebRTC Audio Stream
    ↓
FastRTC
    ↓
Speech-to-Text
    ↓
OpenAI LLM Streaming
    ↓
Text-to-Speech
    ↓
Audio Response to User
```

Deployment Pipeline:

```text
GitHub Push
    ↓
Jenkins Pipeline
    ↓
Virtual Environment Setup
    ↓
Dependency Installation
    ↓
VoiceBot Deployment on EC2
```

---

# Project Structure

```text
voicebot-ec2-jenkins/
│
├── scripts/
│   └── run.sh
│
├── src/
│   ├── app.py
│   ├── index.html
│   ├── langchain_script.py
│   └── test.py
│
├── background.wav
├── Jenkinsfile
├── requirements.txt
├── .gitignore
└── README.md
```

---

# Core Technologies

| Technology | Purpose |
|---|---|
| FastAPI | Backend API server |
| FastRTC | Real-time WebRTC streaming |
| OpenAI API | LLM inference |
| STT Model | Speech-to-Text |
| TTS Model | Text-to-Speech |
| Jenkins | CI/CD automation |
| AWS EC2 | Cloud deployment |
| Python | Core application |

---

# Installation

## Clone Repository

```bash
git clone https://github.com/Nakul-M/voicebot-ec2-jenkins.git

cd voicebot-ec2-jenkins
```

---

## Create Virtual Environment

```bash
python3 -m venv venv
```

Activate environment:

### Linux/macOS

```bash
source venv/bin/activate
```

### Windows

```bash
venv\Scripts\activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Environment Variables

Create a `.env` file in the root directory.

```env
OPENAI_API_KEY=your_openai_api_key
```

---

# Running the Application

```bash
python src/app.py
```

Server will start at:

```text
http://0.0.0.0:8080
```

Open in browser:

```text
http://localhost:8080
```

---

# Health Endpoint

```text
GET /health
```

Response:

```json
{
  "status": "ok",
  "concurrency_limit": 20
}
```

---

# WebRTC Features

The application supports:
- bidirectional audio streaming
- low latency interaction
- concurrent sessions
- interruption handling
- live transcript updates

---

# Voice Pipeline

## 1. User Speech

Browser captures microphone input.

---

## 2. Speech-to-Text

Audio is converted into text using STT model.

---

## 3. OpenAI Streaming

User transcript sent to OpenAI streaming API.

---

## 4. Sentence Buffering

LLM response streamed sentence-by-sentence for lower latency.

---

## 5. Text-to-Speech

Generated response converted back into audio.

---

## 6. Audio Playback

Audio streamed back to the browser.

---

# Interruption Handling

The assistant supports:
## barge-in interruption

If user starts speaking while AI is responding:
- TTS playback stops
- new user input processed immediately

This creates a natural conversational experience similar to modern voice assistants.

---

# Concurrency

The server supports:

```python
concurrency_limit=20
```

Meaning:
- up to 20 simultaneous WebRTC sessions

Each user receives:
- isolated session state
- independent audio pipeline
- separate interruption handling

---

# Jenkins CI/CD Pipeline

The project includes automated deployment using Jenkins.

Pipeline stages:

1. Clone Repository
2. Setup Python Environment
3. Install Dependencies
4. Verify Ollama Server
5. Deploy VoiceBot
6. Validate Server Status

---

# Jenkins Workflow

```text
GitHub Push
    ↓
Jenkins Trigger
    ↓
Environment Setup
    ↓
Dependency Installation
    ↓
Application Deployment
    ↓
Health Validation
```




---


Features:
- structured logs
- runtime monitoring
- debugging support
- deployment diagnostics

---

# Example Use Cases

- AI Voice Assistant
- Customer Support Bot
- Conversational AI
- Real-time AI Agents
- AI Interview Assistant
- AI Tutor
- Voice-based RAG systems

---

# Future Improvements

- RAG integration
- FAISS vector database
- LangChain agents
- Redis session storage
- Kubernetes deployment
- GPU inference
- Multi-language support
- Voice cloning
- Authentication system

-

---



---

# Acknowledgements

- FastAPI
- OpenAI
- FastRTC
- Jenkins
- AWS
- Python Community
