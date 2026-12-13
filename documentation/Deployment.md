# ClipMind AI — Deployment Guide

The frontend and backend are packaged as Docker images. They were deployed on Render, with managed databases.

> **Current status:** The hosted demo is offline because of Render's free-tier credit limits. The frontend landing page may still load, but logging in needs the backend. Please run the project locally using the steps below.

---

## Infrastructure Architecture

### 1. Frontend
- **Framework:** Next.js
- **Containerization:** A multi-stage Dockerfile (`frontend/Dockerfile`) using Next.js `standalone` output on an Alpine Linux image, which keeps the final image small.
- **Networking:** Listens on `0.0.0.0:3000` inside the container.
- **Environment:** `NEXT_PUBLIC_API_URL` sets the backend address. It must be provided when the image is built. Without it, the frontend uses `http://127.0.0.1:8000`.

### 2. Backend
- **Framework:** FastAPI (Python)
- **Containerization:** A single-stage Dockerfile (`backend/Dockerfile`) based on `python:3.11-slim`, with `ffmpeg` installed for audio extraction.
- **Networking:** Exposes port `8000`.
- **Background Work:** AI processing runs through FastAPI `BackgroundTasks`, so the request returns immediately and the client checks the status.

### 3. Databases
- **PostgreSQL:** Hosted on Render. Stores users, roles, classrooms, and video metadata.
- **MongoDB:** Hosted on MongoDB Atlas (M0 cluster). Stores transcripts, summaries, quizzes, and study guides.

The limits of free-tier hosting are described in [Cloud Constraints](./Cloud_Constraints.md).

---

## How to Run Locally

Docker Compose runs the backend, PostgreSQL, and MongoDB. The frontend runs separately.

**You need:** Docker Desktop, Node.js 20.9 or later, and a Groq API key.

1. Clone the repository and open its folder.
2. Copy `.env.example` to `.env` in the main folder, then replace the placeholder passwords and secret key. Docker Compose reads this file.
3. Create `backend/.env` with your Groq API key. Separate several keys with commas.
   ```env
   GROQ_API_KEYS=your-groq-api-key
   ```
4. Start Docker Desktop, then run this from the main folder:
   ```bash
   docker compose up --build -d
   ```
5. Start the frontend:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
6. Open http://localhost:3000. The backend is at http://localhost:8000, and http://localhost:8000/health should return `{"status":"healthy"}`.

To stop the backend and databases, run `docker compose down`. The data is kept in Docker volumes.

### Running the Backend Without Docker

This is useful while changing backend code. It needs Python 3.11 and FFmpeg.

1. Start only the databases:
   ```bash
   docker compose up -d postgres mongodb
   ```
2. Add these to `backend/.env`, using the same usernames and passwords as the main `.env`:
   ```env
   POSTGRES_URL=postgresql://<user>:<password>@127.0.0.1:5433/<database>
   MONGO_URL=mongodb://<user>:<password>@127.0.0.1:27017/?authSource=admin
   SECRET_KEY=<a long random secret>
   ```
3. Start the server:
   ```bash
   cd backend
   pip install -r requirements.txt
   uvicorn main:app --reload
   ```

### Running the Tests

The tests use in-memory databases, so Docker is not needed. From the main folder:
```bash
pip install -r backend/requirements.txt mongomock-motor
pytest testing
```
