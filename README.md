# Signal Intelligence System

AI-powered company signal intelligence backend that monitors tracked companies, extracts business signals, scores impact, and serves insights over API for the website dashboard.

## Architecture

```
Scheduler (Daily)
        ↓
Multi-Source Ingestion (Tavily, RSS, Web, Jobs, LinkedIn)
        ↓
Cleaning & Normalization
        ↓
LLM Signal Extraction
        ↓
Validation, Verification, Ranking, Deduplication
        ↓
Supabase Storage
        ↓
Scoring + API Delivery
```

## Key Capabilities

- Multi-source company monitoring
- LLM-based event extraction and categorization
- Signal scoring and daily movers/watchlist endpoints
- Jobs and executive-change monitoring
- Manual and scheduled pipeline execution

## Run Locally

From this folder:

1. Install Python deps: `pip install -r requirements.txt`
2. Ensure env vars are set in repo-level `.env`
3. Start API: `uvicorn src.api:app --host 0.0.0.0 --port 8000 --reload`
4. Optional probe: `python one_company_probe.py --company "Generac"`

## API Surface (core)

- `GET /api/companies`
- `GET /api/signals`
- `GET /api/scores/daily`
- `GET /api/scores/top-movers`
- `GET /api/scores/watchlist`
- `POST /api/pipeline/trigger`
- `GET /api/pipeline/status`
