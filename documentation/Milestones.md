# ClipMind AI — Project Milestones

This document tracks the project milestones as outlined in the initial project requirements.

## Milestone 1: Week 1 & 2 — Project Initialization & Core Setup
**Status:** Completed

- **Design & Architecture:** Designed the system architecture with two databases: PostgreSQL for relational data and MongoDB for documents. Completed UI wireframes and workflow planning for the Next.js frontend.
- **Environment Setup:** Initialized the Next.js app and the FastAPI backend.
- **Authentication:** Implemented JWT-based authentication with role-based access control (Content Creator, Educator, Learner, Administrator).
- **Video Upload:** Built the workflow for uploading video files.

## Milestone 2: Week 3 & 4 — Transcript Generation & AI Summarization
**Status:** Completed

- **Speech-to-Text:** Integrated Whisper through the Groq API to transcribe audio extracted from videos.
- **Transcript Management:** Transcripts are generated in the background and stored in MongoDB.
- **AI Summarization:** Built prompts that return a short summary and a detailed summary as structured JSON.

## Milestone 3: Week 5 & 6 — Key Moments Detection & Analytics
**Status:** Completed

- **Key Moments:** The language model identifies key moments from the timestamped transcript.
- **Interactive UI:** Users can click a timestamp to jump to that point in the video player.
- **Keyword Extraction:** The language model extracts keywords for each video.
- **Analytics Dashboard:** Shows total videos, analyzed videos, key moments found, and minutes analyzed, with a Recharts chart of the top keywords.
- **YouTube Import:** Added importing videos from YouTube links.

## Milestone 4: Week 7 & 8 — Testing, Deployment & Documentation
**Status:** Completed

- **Classrooms & Learning Tools:** Added classrooms with join codes, quizzes and study guides, bookmarks, watch history, and the administrator console.
- **Testing & Validation:** Developed a `pytest` suite for the backend API.
- **Optimization:** Added automatic splitting of large audio files, and shortened database sessions so long videos finish correctly.
- **Deployment:** Containerized the frontend and backend with Docker and deployed them to Render. The hosted version is now offline because of free-tier limits; see [Deployment](./Deployment.md).
- **Documentation:** Prepared the technical documentation in this folder.

## After Milestone 4

- **Benchmarks:** Added `benchmarks/benchmarks.ipynb`, which tests the pipeline on eight videos. Audio extraction reduced the file size by 87.2% on average, and all eight videos were processed successfully in an average of 16.83 seconds.
- **Security:** Blocked administrator self-registration and updated the permission tests.
