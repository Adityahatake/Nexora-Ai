# Nexora · RAG Book Assistant (deploy bundle)

Upload a PDF, ask questions about it, and test yourself with generated quizzes.
`app.py` serves the FastAPI backend and the prebuilt React frontend (`app/dist`) from one process.

## Deploy on Render (free web service)
1. In Render: **New → Blueprint**, pick this repository and the `deploy/render` branch. `render.yaml` creates a free Python web service.
2. Enter `OPENAI_API_KEY`, `GROQ_API_KEY` and `NEXORA_ACCESS_SECRET` when prompted (they are marked `sync: false`, so they never live in Git).

Full steps and limitations are in the README on `main`. This branch is a standalone snapshot; don't merge it into `main`.

Start command: `uvicorn app:app --host 0.0.0.0 --port $PORT`. Health check: `/api/health`.
Free services sleep after 15 idle minutes (about a minute to wake) and storage is ephemeral.

Source: https://github.com/Adityahatake/Nexora-Ai

## Access guard (required)
Every page and API route is behind HTTP Basic auth. Set `NEXORA_ACCESS_SECRET` (at least 16 characters) in Render;
your browser will prompt for it once (any username, the secret as password).
If the secret is missing or too short, the app refuses every request with 503. Only `GET /api/health` is open,
and it returns just `{"status": "ok"}`.
