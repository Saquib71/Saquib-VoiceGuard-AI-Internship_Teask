# VoiceGuardAI – Dockerized Inference API

## Description
Dockerized FastAPI service for mock deepfake detection.
Built for internship/hackathon DevOps task.

## Run
```bash
docker build -t voiceguard-api .
docker run -p 8000:8000 voiceguard-api
