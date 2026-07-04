# Technical Interview Standardization & Evaluation Service

A **standalone** backend service that standardizes technical interviews and produces
evidence-backed candidate scorecards. It is fully independent of the `voice agent`
platform — the host integrates by calling the HTTP endpoints below.

## What it does (4 phases)

1. **Prepare** — generate a role-aligned question bank from a JD + résumé, in three
   tiers (core / résumé-specific / gap), with question count allocated by domain weight.
2. **Analyze** — turn an interview transcript into domain-mapped QA pairs + a coverage
   report. Every question is mapped by *content*, regardless of who asked it.
3. **Evaluate** — score the candidate **domain by domain** across five dimensions, each
   backed by a validated transcript excerpt.
4. **Scorecard** — weighted overall score, strengths/risks, interview-quality metrics,
   and a hiring recommendation. Thin interviews return *Insufficient Evidence*.

## Layout

```
interview_framework/
├── models.py            # shared Pydantic models (the vocabulary)
├── config.py            # provider-agnostic LLM config (OpenAI, or Groq-compatible)
├── llm/                 # client (OpenAI SDK), prompts, heuristic offline mock
├── domains/             # role domain frameworks + seeds
├── question_bank/       # Phase 1 — generation
├── transcript/          # Phase 2 — pairing, domain mapping, coverage
├── evaluation/          # Phase 3 — domain-based scoring + evidence validation
├── scorecard/           # Phase 4 — aggregation + recommendation bands
├── service.py           # InterviewFramework facade (in-process entry point)
└── api/app.py           # FastAPI app (HTTP entry point)
```

## Run

```bash
uv sync                                   # or: pip install -e .
cp .env.example .env                      # set OPENAI_API_KEY (or a Groq key)

# HTTP service (what voice agent calls):
uvicorn interview_framework.api.app:app --port 8100

# End-to-end demo:
python demo.py
```

### LLM provider
- Set `OPENAI_API_KEY` → uses OpenAI (`INTERVIEW_LLM_MODEL`, default `gpt-4o-mini`).
- Else set any `GROQ_API_KEY` / `GROQ_LLM_API_KEYS` → the OpenAI SDK is pointed at
  Groq's OpenAI-compatible endpoint (default model `llama-3.3-70b-versatile`).
- **Offline mode:** `INTERVIEW_LLM_MODE=mock` runs a heuristic provider that needs no
  key — the full pipeline executes with transcript-grounded output. For demos/CI only.

## HTTP API

| Method | Path | Purpose |
|--------|------|---------|
| GET  | `/health` | Provider/status check |
| POST | `/domain-frameworks/resolve` | Get the domain framework for a role (seed or custom) |
| POST | `/question-banks` | Phase 1 — generate the question bank |
| POST | `/analyze` | Phase 2 — transcript → QA pairs + coverage |
| POST | `/assess` | Phases 2–4 — full scorecard |

## Integrating from `voice agent`

The candidate `transcript` column (`[{"role": "user"|"assistant", "text": ...}]`) maps
directly to the `/assess` request `turns` — the analyzer already treats `assistant` as
the interviewer and `user` as the candidate. Example call from the host backend:

```python
import httpx

def request_scorecard(role_title: str, transcript: list[dict], candidate_ref: str):
    resp = httpx.post(
        "http://localhost:8100/assess",
        json={"role_title": role_title, "turns": transcript, "candidate_ref": candidate_ref},
        timeout=120,
    )
    resp.raise_for_status()
    return resp.json()   # Scorecard
```

No shared database or code — the two services communicate only over HTTP.
