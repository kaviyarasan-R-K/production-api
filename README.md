# Production LangGraph API

A production-oriented FastAPI service that uses LangGraph and Google Gemini to handle chat requests with:

- prompt injection and PII filtering
- output validation
- in-memory response caching
- rate limiting
- request metrics and structured JSON logs
- LangSmith tracing
- Docker and Render deployment support

> Repository: [kaviyarasan-R-K/production-api](https://github.com/kaviyarasan-R-K/production-api)

## Table of Contents

- [Architecture](#architecture)
- [Features](#features)
- [API Endpoints](#api-endpoints)
- [Requirements](#requirements)
- [Configuration](#configuration)
- [Local Setup](#local-setup)
- [Running with Docker](#running-with-docker)
- [Testing](#testing)
- [Deployment](#deployment)
- [Project Structure](#project-structure)
- [Implementation Notes](#implementation-notes)
- [Contributing](#contributing)
- [License](#license)

## Architecture

```text
Client
  |
  | POST /chat
  v
FastAPI + SlowAPI rate limiter
  |
  +--> Input sanitization
  |      +--> Prompt-injection detection
  |      +--> PII masking
  |
  +--> In-memory response cache
  |      +--> Cache hit: return cached response
  |      +--> Cache miss: invoke agent
  |
  +--> LangGraph agent
  |      +--> Primary Gemini model
  |      +--> Fallback route
  |      +--> Graceful error response
  |
  +--> Output PII/harmful-content validation
  |
  +--> Cache and metrics update
  v
JSON response
```

## Features

### AI chat

- FastAPI chat endpoint
- LangGraph state machine
- Google Gemini integration
- Primary/fallback model configuration
- Request retry configuration
- Graceful agent error handling

### Security

- prompt-injection pattern detection
- automatic PII masking for email addresses, phone numbers, SSNs, and credit cards
- output validation for PII and potentially harmful credential instructions
- per-client IP rate limiting

### Caching

- normalized SHA-256 cache keys
- configurable TTL
- cache hit/miss statistics
- cache clearing endpoint

### Monitoring

- structured JSON logging
- uptime and request counters
- error rate and latency metrics
- estimated input/output token usage
- cache hit-rate metrics
- Docker health check and `/health` endpoint
- optional LangSmith/LangChain tracing

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Basic service information |
| `POST` | `/chat` | Send a chat message |
| `GET` | `/health` | Verify that core components are initialized |
| `GET` | `/metrics` | Retrieve operational metrics |
| `GET` | `/cache/stats` | View in-memory cache statistics |
| `DELETE` | `/cache` | Clear all cached responses |
| `GET` | `/docs` | Interactive Swagger UI |
| `GET` | `/redoc` | ReDoc API documentation |

### Chat request

```bash
curl -X POST "http://localhost:8000/chat" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Explain Kubernetes in simple terms",
    "thread_id": "demo-thread"
  }'
```

### Chat response

```json
{
  "response": "Kubernetes is an orchestration platform...",
  "thread_id": "demo-thread",
  "model_used": "primary",
  "cached": false,
  "processing_time_ms": 842.31,
  "timestamp": "2026-12-09T00:00:00Z"
}
```

The `model_used` value can be `primary`, `fallback`, `cache`, or `error_handler`.

### Health response

```bash
curl "http://localhost:8000/health"
```

### Metrics response

```bash
curl "http://localhost:8000/metrics"
```

### Cache operations

```bash
curl "http://localhost:8000/cache/stats"
curl -X DELETE "http://localhost:8000/cache"
```

## Requirements

- Python 3.12+
- [`uv`](https://docs.astral.sh/uv/) package manager
- A Google Gemini API key
- Docker and Docker Compose (optional)

## Configuration

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

| Variable | Required | Default | Description |
|---|---:|---|---|
| `GEMINI_API_KEY` | Yes | — | Google Gemini API credential |
| `PRIMARY_MODEL` | No | `gemini-3.8-flash` | Primary Gemini model |
| `FALLBACK_MODEL` | No | `gemini-3.8-flash` | Configured fallback model name |
| `LANGCHAIN_TRACING_V2` | No | `true` | Enables tracing environment configuration |
| `LANGCHAIN_API_KEY` | No | — | LangSmith/LangChain tracing credential |
| `LANGSMITH_API_KEY` | No | — | Alternate LangSmith tracing credential |
| `LANGCHAIN_PROJECT` | No | `production-api` | LangChain project name |
| `LANGSMITH_PROJECT` | No | `production-api` | LangSmith project name |
| `APP_ENV` | No | `development` | Application environment name |
| `LOG_LEVEL` | No | `INFO` | Application log level |
| `RATE_LIMIT` | No | `20/minute` | SlowAPI rate-limit value |
| `CACHE_TTL_SECONDS` | No | `300` | Cache entry lifetime in seconds |
| `MAX_RETRIES` | No | `3` | Maximum fallback retry routing count |

Never commit `.env` or real API keys. `.gitignore` excludes environment files.

## Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/kaviyarasan-R-K/production-api.git
cd production-api
```

### 2. Configure the environment

```bash
cp .env.example .env
```

Update `GEMINI_API_KEY` and any other required values in `.env`.

### 3. Install dependencies

```bash
uv sync --dev
```

### 4. Start the server

```bash
uv run uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Open:

- API: <http://localhost:8000>
- Swagger: <http://localhost:8000/docs>
- Health: <http://localhost:8000/health>
- Metrics: <http://localhost:8000/metrics>

## Running with Docker

### Docker Compose

```bash
cp .env.example .env
docker compose up --build
```

Stop the service:

```bash
docker compose down
```

### Docker only

```bash
docker build -t production-api .
docker run --env-file .env -p 8000:8000 production-api
```

The container runs as a non-root `appuser`, listens on port `8000`, and includes an HTTP health check against `/health`.

## Testing

The test directory currently contains placeholder test modules:

- `tests/test_api.py`
- `tests/test_cache.py`
- `tests/test_security.py`

Run the available test suite with:

```bash
uv run pytest
```

Example additions that would improve coverage:

```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_root():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json()["status"] == "online"
```

## Deployment

The repository includes `render.yaml` for deployment to Render.

Important Render settings:

- region: Singapore
- runtime: Python
- health check: `/health`
- `GEMINI_API_KEY` must be configured as a secret
- `LANGCHAIN_API_KEY` must be configured as a secret if tracing is used
- auto-deploy is enabled

Render start command:

```bash
uv run uvicorn app.main:app --host 0.0.0.0 --port $PORT
```

For another platform, provide `GEMINI_API_KEY`, expose port `8000`, and point the platform health check to `/health`.

## Project Structure

```text
.
├── app/
│   ├── __init__.py
│   ├── agent.py          # LangGraph agent and model fallback flow
│   ├── cache.py          # In-memory TTL cache
│   ├── config.py         # Pydantic settings and environment handling
│   ├── main.py           # FastAPI application and routes
│   ├── models.py         # Request and response schemas
│   ├── monitoring.py     # JSON logs and metrics collection
│   └── security.py       # Injection, PII, and output validation
├── tests/
│   ├── test_api.py
│   ├── test_cache.py
│   └── test_security.py
├── Dockerfile
├── docker-compose.yml
├── render.yaml
├── pyproject.toml
├── uv.lock
├── .env.example
└── README.md
```

## Implementation Notes

- The cache is process-local and is cleared when the server restarts or when `/cache` is called. It is not shared across multiple workers or replicas.
- Estimated token counts are based on whitespace word count, not provider-reported usage.
- Cache hits are not thread-isolated to a `thread_id`; cache keys currently use only the normalized message text.
- Prompt-injection and PII filtering use regular expressions and are not replacements for comprehensive enterprise security controls.
- `tests/test_api.py`, `tests/test_cache.py`, and `tests/test_security.py` are currently empty and should be implemented before production use.
- Verify model availability and exact model names with Google Gemini before deployment.
- Several model/provider configuration paths should be reviewed before horizontal scaling or strict production rollout, including fallback model wiring and metrics response alignment.

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Add or update tests.
4. Run formatting and test checks.
5. Open a pull request with a clear summary and validation steps.

## License

No license is currently specified in this repository. Add a license file if you intend to permit reuse or redistribution.