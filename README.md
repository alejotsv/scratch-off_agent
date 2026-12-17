# Scratch-off Agent

A chat assistant that recommends scratch-off lottery tickets. Ask a question in plain language; the backend works out what you're after, picks the best tickets from scraped odds data, and replies with a short recommendation.

## How it works

1. `backend/decision_engine.py` asks Claude to turn the question into a goal (intent, price ceiling, prize filters) as JSON.
2. `backend/odds_agent.py` ranks tickets from `data/scratchoff_data.json` for that goal.
3. `backend/nlg_agent.py` asks Claude to write the recommendation from those tickets.

## Hosting and deployment

| Part | Host | URL | Deploys |
|---|---|---|---|
| Frontend (React + Vite) | Vercel | https://scratch-off-agent.vercel.app | Automatically on push to `main` |
| Backend (FastAPI) | Render (free tier) | https://scratch-off-agent.onrender.com | Automatically on push to `main` |

**Pushing to `main` goes live on both.** The Render backend sleeps when idle, so the first request after a while takes about 30 seconds.

## Model

Both Claude calls go through Amazon Bedrock (`us-east-1`) using `us.anthropic.claude-haiku-4-5-20251001-v1:0`, set in `CLAUDE_MODEL_ID` in `backend/nlg_agent.py`. Haiku 4.5 is the cheapest Claude model this AWS account can call; the newer 5.5 models are listed in Bedrock but return an access error for this account.

Haiku 4.5 rejects `temperature` and `top_p` in the same request, so only `temperature` is set.

## Environment variables

| Variable | Used by | Purpose |
|---|---|---|
| `UI_URL` | Backend | Frontend origin allowed by CORS |
| `VITE_API_BASE_URL` | Frontend (build time) | Backend base URL |
| `SCRATCHOFF_BASE_URL` | Scraper | Site the ticket data is scraped from |
| AWS credentials | Backend | Bedrock access (standard AWS variables or `~/.aws`) |

## Run locally

Backend:

```bash
pip install -r requirements.txt
UI_URL=http://localhost:5173 uvicorn backend.api.app:app --reload
```

Frontend:

```bash
cd frontend
npm install
VITE_API_BASE_URL=http://localhost:8000 npm run dev
```
