# ClipMind AI — Tech Stack

This document outlines the tools, libraries, and frameworks used to build the ClipMind AI platform.

## 1. Programming Languages & Frameworks
- **Backend:** Python 3.11 with FastAPI, served by Uvicorn
- **Frontend:** TypeScript, React 19, and Next.js 16 (App Router, with standalone output for Docker)
- **Styling:** Tailwind CSS 4

## 2. Databases
- **PostgreSQL:** Relational database for users, roles, classrooms, enrolments, video metadata, bookmarks, watch history, and audit logs. Accessed through SQLAlchemy.
- **MongoDB:** Document database for transcripts, summaries, key moments, keywords, quizzes, and study guides. Accessed through Motor.

## 3. AI & Machine Learning
Both models are pretrained and hosted on the Groq API, so the backend does not need a GPU.
- **Speech-to-Text:** `whisper-large-v3` produces a transcript with timestamps.
- **Text Generation:** `openai/gpt-oss-20b` produces the summaries, key moments, and keywords in a single JSON response. It also generates quizzes and study guides.
- **API Key Rotation:** Several Groq keys can be configured. The backend switches to the next key after a rate-limit or authentication error.

## 4. Video Processing & Storage
- **FFmpeg:** Extracts mono 16 kHz MP3 audio before transcription, splits audio files larger than 20 MB into 15-minute parts, creates thumbnails, and cuts clips. Used through `ffmpeg-python` and the command line.
- **yt-dlp:** Downloads videos from YouTube links.
- **Storage:** Uploaded videos are kept on the backend's local disk.

## 5. UI / UX Libraries
- **Framer Motion:** Landing page animations.
- **Recharts:** Charts on the analytics and administrator dashboards.
- **Icons:** Material Symbols and Lucide React.

## 6. Security
- **Authentication:** JWT access tokens (HS256) through `python-jose`.
- **Passwords:** Hashed with bcrypt through `passlib`.
- **Authorization:** Role-based access control with FastAPI dependencies.

## 7. DevOps & Deployment
- **Containerization:** Separate Dockerfiles for the frontend (multi-stage build) and the backend. Docker Compose runs the backend, PostgreSQL, and MongoDB.
- **Cloud Hosting:** Deployed on Render, with MongoDB Atlas. See [Deployment](./Deployment.md) for the current status.
- **Version Control:** Git & GitHub

## 8. Testing & Evaluation
- **Testing:** `pytest` suite for the backend API. It uses in-memory SQLite and a mock MongoDB, and replaces the AI pipeline with a mock.
- **Benchmarks:** `benchmarks/benchmarks.ipynb` measures audio size reduction, end-to-end pipeline success and time, and text generation speed on the current models.
- **Early Evaluation:** `backend/ai/evaluation.ipynb` times one short summarization request. Its saved result comes from an earlier model, so it does not describe the current system.
