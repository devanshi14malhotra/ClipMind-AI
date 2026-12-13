# Cloud Deployment Constraints & Solutions

ClipMind AI is containerized and was deployed on Render, with MongoDB Atlas for document storage. Free-tier hosting has limits that affect a video application, so the project is best run locally.

This document describes each limit and how it would be solved in production.

## 1. Free-Tier Credits

**The Challenge:**
Render's free tier has credit limits. The hosted backend is currently offline because of them.

**The Solution:**
Run the project locally, as described in the [Deployment Guide](./Deployment.md). In production, a paid plan would keep the services running.

## 2. Ephemeral Storage

**The Challenge:**
Files on a free Render service are lost when it restarts or is redeployed. PostgreSQL still holds the video's details, but the video file in `/app/uploads` is gone, so playback fails.

**The Solution:**
Locally, uploaded files stay on disk. In production, videos would be kept in S3-compatible object storage, such as AWS S3 or Cloudflare R2.

## 3. YouTube Blocking Cloud Servers

**The Challenge:**
YouTube links are downloaded with `yt-dlp`. YouTube often blocks requests from cloud data centres, so imports on Render can fail with `HTTP 403 Forbidden`.

**The Solution:**
Imports are more reliable from a home network, although YouTube can still change or restrict access. In production, direct uploads or official APIs would be the dependable option.

## 4. Cold Starts

**The Challenge:**
Free Render services stop after a period of inactivity. The next request has to wait for the service to start, which can take a minute or more.

**The Solution:**
Locally, the server is always running. In production, a paid instance would stay on.

## 5. Background Jobs

**The Challenge:**
AI processing runs in the same process as the API, using FastAPI `BackgroundTasks`. If the server restarts during a job, that job is lost and the video stays in the `processing` state.

**The Solution:**
In production, jobs would run in a separate queue with its own workers, such as Celery with Redis, so they could be retried.

---

**Conclusion:**
The local setup shows the full application. The main steps towards a production deployment are paid hosting, object storage for videos, and a job queue.
