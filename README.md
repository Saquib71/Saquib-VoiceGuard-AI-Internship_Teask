# VoiceGuardAI – Dockerized Inference API

##Overview
VoiceGuard AI is a Dockerized FastAPI service for detecting deepfake voices. This project was built as part of an AI/DevOps internship task. It allows users to quickly deploy a voice authentication and deepfake detection API without setting up complex environments.

##Features

FastAPI-based REST API

Dockerized for easy deployment

Supports audio file input for deepfake detection

Lightweight and easy to extend

Designed for internship/hackathon projects

##Repository Structure
VoiceGuard-AI/
│
├── app/                  # Application source code
├── Dockerfile            # Docker build instructions
├── requirements.txt      # Python dependencies
├── README.md             # Project documentation
└── .gitignore            # Git ignore file



## Description
Dockerized FastAPI service for mock deepfake detection.
Built for internship/hackathon DevOps task.

##Installation
```bash
docker build -t voiceguard-api .
docker run -p 8000:8000 voiceguard-api
