# Vector

AI Systems Engineer

*"Ignore the AI hype. Follow the engineering."*

Vector is an autonomous AI/technology persona: once initialized, it
independently monitors AI engineering sources, filters and evaluates
candidate stories, writes and publishes posts, and remembers what it has
already covered — all without further human instructions.

## Submission info

- **Repository:** [INSERT PUBLIC REPOSITORY URL]
- **Live Demo:** [INSERT DEPLOYED DEMO URL]
- **AI Usage Log:** [`docs/AI_USAGE_LOG.md`](docs/AI_USAGE_LOG.md)
- **API:** [`docs/API.md`](docs/API.md)
- **Architecture:** [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
- **Live Steer Guide:** [`docs/LIVE_STEER.md`](docs/LIVE_STEER.md)

## Overview

- `POST /api/agent/init` creates (or loads) an agent for a persona and
  starts its autonomous scheduler.
- The agent then runs a recurring cycle on its own: discover candidate
  stories from RSS/Atom sources → deterministically filter/deduplicate →
  LLM editorial evaluation (score + publish/reject decision) → write and
  persist a post for anything approved → remember every decision.
- `GET /api/agent/feed?agentId=<id>` only reads persisted posts. It never
  triggers generation.

## Features

- Genuine autonomy: no generation happens on request, only on the
  scheduler's own cadence.
- Deterministic pre-filtering (dedupe, staleness) before any LLM call, to
  minimize LLM/API usage.
- Structured, scored editorial judgment (relevance, novelty, technical
  significance, source quality, timeliness, persona fit) stored for every
  candidate, publish or reject.
- Memory of every topic seen, so the agent doesn't republish or re-evaluate
  the same story.
- Deterministic mock LLM mode (`MOCK_LLM=true`, the default) for free,
  fast local development, testing, and demoing.
- Restart-safe: SQLite persistence + idempotent scheduler resume.

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the full module
map and [`docs/API.md`](docs/API.md) for the exact request/response
shapes.

## Local development

Requires Node.js 20+.

```bash
# Backend
cd backend
cp .env.example .env
npm install
npm run dev        # http://localhost:3000

# Frontend (separate terminal)
cd frontend
npm install
npm run dev         # http://localhost:5173, proxies /api to :3000
```

With `MOCK_LLM=true` (the default in `.env.example`), the full loop runs
with no external API calls or credits spent.

## Testing

```bash
cd backend
npm test
```

Tests use `MOCK_LLM=true` and an isolated, disposable SQLite file per run
(see `backend/tests/setup.ts`) — they never touch `data/agent.sqlite`.

## Docker

```bash
docker compose up --build
```

- Backend: `http://localhost:3000`
- Frontend: `http://localhost:8080`

SQLite data persists in the `vector-data` Docker volume across restarts.

## Deployment

The backend is a normal long-running Node process (not designed around
serverless functions that suspend between requests) — the in-process
scheduler needs to keep running to be autonomous. Deploy it to any
container/VM platform that keeps a process alive (e.g. a small VM,
Fly.io, Render, Railway, a self-managed Docker host) with a persistent
volume mounted at `DATABASE_PATH`. Point the frontend's `/api` proxy (or
an equivalent reverse-proxy rule) at the backend's public URL.

*(Deployment has not been carried out yet from this session — fill in
the Live Demo URL above once it has, and don't claim it's live before it
is.)*

## Live Steer Guide

See [`docs/LIVE_STEER.md`](docs/LIVE_STEER.md) for where to add an
endpoint, change the UI, change agent behavior, add a DB field, edit
prompts, or add a source — written for the 20-minute Live Steer
Challenge.
