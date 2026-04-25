# AI Review CLI

Minimal MVP scaffold for a diff-first AI code review service.

## Stack

- Python 3.14.3
- FastAPI 0.135.3
- Pydantic 2.13.3
- LangGraph 1.0.10
- SQLAlchemy 2.0.49
- Alembic 1.18.4

## Quick Start

1. Create a virtual environment and install dependencies.
2. Copy `.env.example` to `.env`.
3. Start the API server.

Example:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e .
uvicorn app.main:app --reload
```

The service exposes:

- `GET /healthz`
- `GET /portal/reviews`
- `GET /portal/reviews/{review_id}`
- `POST /api/v1/reviews`
- `GET /api/v1/reviews`
- `GET /api/v1/reviews/{review_id}`
- `GET /api/v1/reviews/{review_id}/findings`
- `GET /api/v1/reviews/{review_id}/feedback`
- `GET /api/v1/reviews/{review_id}/feedback-summary`
- `POST /api/v1/reviews/{review_id}/feedback`
- `GET /api/v1/reviews/{review_id}/reviewer-outputs`
- `GET /api/v1/reviewer-outputs/{output_id}`
- `GET /api/v1/findings/{finding_id}`
- `POST /api/v1/findings/{finding_id}/feedback`

## Notes

- Local development defaults to SQLite for zero-friction startup.
- Production should use PostgreSQL.
- The review workflow loads real git diff patches when `GIT_REPO_PATH` is configured.
- Reviewers can run in `heuristic` mode by default, or switch to an OpenAI-compatible LLM API via env vars.
- The review portal provides a human-in-the-loop page for rating the overall review, correcting finding severity, and storing feedback without overwriting the model output directly.

## LLM Mode

Example `.env` settings for an OpenAI-compatible endpoint:

```bash
LLM_PROVIDER=llm
LLM_API_BASE_URL=https://your-openai-compatible-endpoint/v1
LLM_API_KEY=your-api-key
LLM_MODEL=gpt-4.1-mini
LLM_FALLBACK_TO_HEURISTIC=true
```

Notes:

- The service sends requests to `POST {LLM_API_BASE_URL}/chat/completions`.
- If `LLM_FALLBACK_TO_HEURISTIC=true`, failed LLM reviewer calls fall back to the heuristic reviewer.
- Reviewer debug context and fallback details are available through the `reviewer-outputs` endpoints.

## Smoke Run

Use the smoke script to run a synchronous review against a real local repository and commit range:

```bash
cp .env.llm.example .env
python scripts/smoke_llm_review.py \
  --repo org/project \
  --git-repo-path /absolute/path/to/your/repo \
  --base-sha <base_sha> \
  --head-sha <head_sha> \
  --json
```

This command:

- creates the review session
- runs the LangGraph workflow synchronously
- prints the final review result, findings, and reviewer audit data
