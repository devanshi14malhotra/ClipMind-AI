# ClipMind AI: Video Summarization & Key Moments Detection Platform

An AI-powered video summarization platform that automatically analyzes videos, extracts transcripts, generates concise summaries, and identifies important moments within video content.

## Running the Project
ClipMind AI was deployed on Render with Docker. The hosted demo is currently offline because of free-tier credit limits, so please run it locally using the [Quick Start](#quick-start-local-development) below. [Cloud Constraints](./documentation/Cloud_Constraints.md) explains the limits of free-tier hosting.

---

## Project Documentation

Detailed documentation is in the `documentation/` directory:

1. **[Project Milestones](./documentation/Milestones.md)** — Detailed breakdown of what was achieved across all 4 milestones.
2. **[Tech Stack](./documentation/Tech_Stack.md)** — Overview of the technologies, frameworks, and AI models utilized.
3. **[Deployment Guide](./documentation/Deployment.md)** — Docker setup, Render hosting, and how to run the project locally.
4. **[API Documentation](./documentation/API_Docs.md)** — Guide to all FastAPI backend endpoints.
5. **[Cloud Constraints](./documentation/Cloud_Constraints.md)** — Limits of free-tier hosting and how they would be solved in production.
6. **[Project Report](./documentation/ClipMind-AI_Project-Report_Devanshi-Malhotra.pdf)** — The final internship report (August 2026).

Benchmark results are in [`benchmarks/benchmarks.ipynb`](./benchmarks/benchmarks.ipynb).

## System Architecture

```mermaid
graph TD
    subgraph Frontend ["Frontend (Next.js)"]
        UI["Dashboard UI"]
        Player["Interactive Video Player"]
    end

    subgraph Backend ["Backend (FastAPI)"]
        Auth["JWT Auth and Role Checks"]
        API["API Router"]
        Worker["FastAPI BackgroundTasks"]
        Audio["FFmpeg Extraction"]
        YTDLP["yt-dlp Downloader"]
    end

    subgraph Databases ["Data & Storage Layer"]
        SQL[("PostgreSQL<br>Users, Roles, Metadata")]
        NoSQL[("MongoDB<br>Transcripts, Summaries")]
        Disk[("Local Disk<br>Video Files")]
    end

    subgraph AI ["Groq API"]
        Whisper["whisper-large-v3 (Speech-to-Text)"]
        LLM["gpt-oss-20b (Summaries, Key Moments, Keywords)"]
    end

    UI <-->|REST API Requests| Auth
    Auth -->|Validated Requests| API
    
    API -->|Direct File Upload| Disk
    API -->|Dispatch Task| Worker
    
    API -->|Import YouTube URL| YTDLP
    YTDLP -->|Save Downloaded Video| Disk
    
    Worker -->|Read Video from Disk| Audio
    Audio -->|Send Audio Payload| Whisper
    Whisper -->|Timestamped Transcript| LLM
    
    API <-->|Store/Fetch structured data| SQL
    Worker -->|Save AI JSON payloads| NoSQL
    API <-->|Fetch AI Insights| NoSQL
```

---

## Features

- **Role-Based Access:** Tailored dashboards for Content Creators, Educators, Learners, and Administrators.
- **Intelligent Processing:** Speech-to-text with Whisper and text generation with gpt-oss-20b, both through the Groq API.
- **AI Generation:** Automatic generation of:
  - Transcripts
  - Brief and Detailed Summaries
  - Key Moments with clickable timestamps
  - Quizzes and Study Guides for Educators
- **Classrooms:** Educators create classrooms with join codes and share videos with their learners.
- **Analytics Dashboard:** Video totals, minutes analyzed, key moments, and top keywords.

---

## Quick Start (Local Development)

Docker Compose runs the backend, PostgreSQL, and MongoDB. The frontend runs separately.

**You need:** Docker Desktop, Node.js 20.9 or later, and a [Groq API key](https://console.groq.com/keys).

1. Clone this repository:
   ```bash
   git clone https://github.com/devanshi14malhotra/ClipMind-AI.git
   cd ClipMind-AI
   ```
2. Copy `.env.example` to `.env` in the main folder, and replace the placeholder passwords and secret key.

3. Create `backend/.env` with your Groq API key:
   ```env
   GROQ_API_KEYS=your-groq-api-key
   ```

4. **Run the Backend and Databases:**
   Start Docker Desktop, then run:
   ```bash
   docker compose up --build -d
   ```

5. **Run the Frontend:**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

6. Open the app at `http://localhost:3000`. The API documentation is at `http://localhost:8000/docs`.

To run the backend without Docker, or to run the tests, see the [Deployment Guide](./documentation/Deployment.md).

---
---

<details>
  <summary>Project prepared for the Infosys Springboard AI Internship 7.0</summary>
  
[github.com/springboardmentor3010s/Clip-Mind-AI/tree/Devanshi-Malhotra](https://github.com/springboardmentor3010s/Clip-Mind-AI/tree/Devanshi-Malhotra)
  
</details>

