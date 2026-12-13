# ClipMind AI — Frontend

The web interface for ClipMind AI, built with Next.js 16, React 19, TypeScript, and Tailwind CSS 4.

## Getting Started

Start the backend first, as described in the [main README](../README.md). Then run:

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Configuration

| Variable | Description | Default |
|---|---|---|
| `NEXT_PUBLIC_API_URL` | Address of the backend API | `http://127.0.0.1:8000` |

For a production build, set this variable before running `npm run build`.

## Structure

- `src/app/`: pages, including the landing page, login, registration, and the dashboards for each role
- `src/lib/api.ts`: backend address

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Creates a production build |
| `npm run start` | Runs the production build |
| `npm run lint` | Runs ESLint |

The `Dockerfile` in this folder builds a standalone production image.
