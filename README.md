# AI for Studies — Starter Repository

This repository contains the starter code for Study.ai — a self-hosted, open-source foundation for an educational AI focused on university engineering and programming subjects.

Overview
- FastAPI backend providing RAG-enabled chat, flashcard generation, and code execution (Judge0).
- Next.js frontend (minimal) to demo uploading notes, asking questions, and running code.
- FAISS + sentence-transformers for local embeddings and retrieval.
- Docker Compose for local one-command start (backend, frontend, Postgres, Redis, Judge0).

Quick start (local)
1. Ensure Docker and docker-compose are installed.
2. Copy .env.example to .env and edit if you plan to use Hugging Face Inference API or a local transformers model.
3. Start services:
   docker-compose up --build
4. Open the frontend at http://localhost:3000 and backend docs at http://localhost:8000/docs

Notes
- If you don't have a GPU, set HF_API_TOKEN and MODEL_ID in .env to use Hugging Face Inference API.
- The repo includes a dockerized Judge0 CE instance for safe code execution.

Security
- Do not use this demo with sensitive data before adding authentication and hardening the Judge0 sandbox.

See the README in the backend and frontend directories for more details.
