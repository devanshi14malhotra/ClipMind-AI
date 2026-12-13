# ClipMind AI — API Documentation

The backend is built with FastAPI, which generates interactive API documentation from the code. With the backend running locally:

- **Swagger UI:** http://localhost:8000/docs
- **ReDoc:** http://localhost:8000/redoc

This page summarises every endpoint.

## Conventions

- **Authentication:** Except for register, login and `/health`, every endpoint needs a JWT in the header `Authorization: Bearer <token>`. Video streaming takes the token as a query parameter instead.
- **Format:** Requests and responses use JSON unless noted.
- **Roles:** `content_creator`, `educator`, `learner`, `administrator`. "Any user" below means any logged-in user.

| Status | Meaning |
|---|---|
| 400 | Invalid input, such as an unknown role or an email that is already registered |
| 401 | Missing, invalid or expired token, or wrong login details |
| 403 | Logged in, but not allowed |
| 404 | Not found, or not owned by the user |
| 422 | Request body is missing a field or has the wrong type |
| 500 | Processing error, such as a failed YouTube download |

---

## Authentication (`/api/auth`)

| Method and path | Access | Description |
|---|---|---|
| `POST /register` | Public | Creates an account and returns a token |
| `POST /login` | Public | Returns a token |
| `GET /me` | Any user | Returns the current user's name, email and role |
| `PUT /me` | Any user | Updates the name and, optionally, the password |

### `POST /register`
- **Body:** `{ "name": "string", "email": "string", "password": "string", "role": "string" }`
- **Allowed roles:** `content_creator` (default), `educator`, `learner`. Administrators cannot self-register.
- **Response:** `{ "access_token": "string", "token_type": "bearer" }`

### `POST /login`
- **Body (form data):** `username` (the email address), `password`
- **Response:** `{ "access_token": "string", "token_type": "bearer" }`

### `PUT /me`
- **Body:** `{ "name": "string", "current_password": "string", "new_password": "string (optional, at least 6 characters)" }`

---

## Videos (`/api/video`)

| Method and path | Access | Description |
|---|---|---|
| `POST /upload` | Any user | Uploads a video file |
| `POST /youtube` | Any user | Downloads a video from a YouTube link |
| `GET /` | Any user | Lists the user's own videos with their AI keywords |
| `GET /{video_id}` | Owner or administrator; learners and educators for public or classroom videos | Returns one video's details |
| `GET /stream/{video_id}?token=<jwt>` | Same as above | Streams the video file |
| `POST /{video_id}/process` | Owner or administrator | Starts the AI pipeline in the background |
| `PUT /{video_id}/visibility` | Owner | Makes the video public or private |
| `POST /{video_id}/extract-clip` | Owner | Cuts part of the video into a new video |
| `DELETE /{video_id}` | Owner | Deletes the video |

### `POST /upload`
- **Body (multipart form):** `file`, and optionally `title`, `description`, `tags`, `classroom_id`
- **Accepted files:** MP4, MOV, AVI, WebM and MKV
- **Response:** `{ "message": "string", "video_id": 1, "status": "uploaded" }`

### `POST /youtube`
- **Body:** `{ "url": "string", "title": "string", "description": "string", "tags": "string", "classroom_id": 1 }`. Only `url` is required.
- **Response:** `{ "message": "string", "video_id": 1, "status": "uploaded" }`. The response is sent after the download finishes.

### `GET /{video_id}`
- **Response:** `id`, `owner_id`, `filename`, `title`, `description`, `tags`, `status`, `visibility`, `classroom_id`, `created_at`
- **Status values:** `uploaded`, `processing`, `completed`, `failed`

### `GET /stream/{video_id}`
Supports HTTP range requests and returns `206 Partial Content`, so the player can seek. The token is a query parameter because the HTML `<video>` element cannot send an `Authorization` header.

### `POST /{video_id}/process`
- **Body:** `{ "generate_transcript": true, "generate_summary": true, "generate_key_moments": true }`. The body is required; each option defaults to `true`.
- **Response:** `{ "message": "Processing started", "status": "processing" }`
- The client checks `GET /{video_id}` until the status is `completed` or `failed`, then reads the results from `/api/insights`.

### `PUT /{video_id}/visibility`
- **Body:** `{ "visibility": "public | private", "password": "string" }`. The password confirms the change.

### `POST /{video_id}/extract-clip`
- **Body:** `{ "start_time": 10.0, "end_time": 25.0, "title": "string" }`. Times are in seconds.
- **Response:** `{ "message": "string", "video_id": 2 }`

---

## AI Results (`/api/insights`)

Results are read from MongoDB. If a video has not been processed, the transcript and summary endpoints return empty values.

| Method and path | Access | Returns |
|---|---|---|
| `GET /transcript/{video_id}` | Any user | `segments` and `full_text` |
| `GET /summary/{video_id}` | Any user | `short_summary`, `summary`, `key_moments`, `keywords` |
| `GET /materials/{video_id}?type=quiz` | Any user | Generated quizzes and study guides; `type` is optional |

**Transcript**
```json
{
  "video_id": 1,
  "segments": [{ "start": 0.0, "end": 4.2, "text": "string" }],
  "full_text": "string"
}
```

**Summary**
```json
{
  "video_id": 1,
  "short_summary": "string",
  "summary": "string",
  "key_moments": [{ "time": "00:00", "title": "string", "description": "string" }],
  "keywords": ["string"]
}
```

---

## Analytics (`/api/analytics`)

### `GET /`
Returns totals for the logged-in user's own videos.
```json
{
  "total_videos": 1,
  "processed_videos": 1,
  "summaries_generated": 1,
  "total_key_moments": 5,
  "top_keywords": [{ "keyword": "string", "count": 1 }],
  "total_duration_minutes": 0.35
}
```

---

## Educator (`/api/educator`)

Available to educators for their own videos, and to administrators.

| Method and path | Description |
|---|---|
| `PUT /video/{video_id}/transcript` | Replaces the transcript segments. **Body:** a JSON array of `{ "start", "end", "text" }` |
| `POST /video/{video_id}/materials` | Generates a quiz or study guide from the transcript. **Body:** the JSON string `"quiz"` or `"study_guide"` |
| `GET /analytics` | Student views, unique students and bookmarks across the educator's videos |

---

## Learner (`/api/learner`)

| Method and path | Description |
|---|---|
| `GET /videos/public` | Lists public videos |
| `POST /bookmark/{video_id}` | Adds the bookmark, or removes it if it exists |
| `GET /bookmarks` | Lists bookmarked videos |
| `POST /history/{video_id}` | Records that the video was watched |
| `GET /history` | Lists watched videos, most recent first |

---

## Classrooms (`/api/classroom`)

Educator endpoints work only on the educator's own classrooms. Administrators can also call both groups of endpoints.

| Method and path | Access | Description |
|---|---|---|
| `POST /create` | Educator | Creates a classroom with a six-character join code. **Body:** `{ "name": "string" }` |
| `GET /educator` | Educator | Lists the educator's classrooms with student and video counts |
| `GET /{classroom_id}` | Educator | Returns one classroom |
| `PUT /{classroom_id}/toggle` | Educator | Opens or closes enrolment |
| `GET /{classroom_id}/students` | Educator | Lists enrolled students |
| `DELETE /{classroom_id}/students/{user_id}` | Educator | Removes a student |
| `GET /{classroom_id}/videos` | Educator | Lists the classroom's videos |
| `GET /{classroom_id}/analytics` | Educator | Views, active students and engagement rate |
| `DELETE /{classroom_id}` | Educator | Deletes the classroom. Its videos are kept |
| `POST /join` | Learner | Joins a classroom. **Body:** `{ "code": "string" }` |
| `GET /learner` | Learner | Lists the classrooms the learner has joined |
| `GET /{classroom_id}/videos/learner` | Enrolled learner | Lists the classroom's processed videos |

To add a video to a classroom, send `classroom_id` when uploading or importing it.

---

## Administration (`/api/admin`)

Administrators only.

| Method and path | Description |
|---|---|
| `GET /users` | Lists all users |
| `PUT /users/{user_id}/role` | Changes a user's role. **Body:** `{ "role": "string" }`. An existing administrator's role cannot be changed |
| `DELETE /users/{user_id}` | Deletes a user. Administrators cannot be deleted |
| `GET /system-stats` | User, video, storage, job and activity totals |
| `GET /audit-logs` | Returns the latest 100 audit log entries |
| `GET /videos` | Lists all videos |
| `GET /videos/{video_id}/details` | Returns a video with its transcript and summary |
| `DELETE /videos/{video_id}` | Always returns 403: administrators are not allowed to delete videos |

---

## Health

`GET /health` returns `{ "status": "healthy" }`. It needs no token.
