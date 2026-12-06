# API Reference — PatentIQ (`apps/api`)

Base prefix: `/api`  
Interactive Swagger UI: `http://localhost:8000/api/docs`  
ReDoc: `http://localhost:8000/api/redoc`

## Routers (`apps/api/app/main.py`)

| Router | Prefix | Key Responsibilities |
| :--- | :--- | :--- |
| `health` | `/api/health`, `/api/health/database` | Service status & SQLite/Supabase connectivity check |
| `auth` | `/api/auth` | `POST /api/auth/google` (Google ID token verification), `GET /api/auth/me` |
| `projects` | `/api/projects` | Create, list, retrieve, and manage invention projects |
| `documents` | `/api/documents` | Upload `.pdf`/`.docx`/`.txt` disclosures, parse & chunk |
| `features` | `/api/features` | Extract and normalize technical features |
| `retrieval` | `/api/retrieval` | Hybrid BM25 + BGE + RRF + Cross-Encoder prior-art search |
| `mapping` | `/api/mapping` | Map extracted features to prior-art evidence chunks |
| `readiness` | `/api/readiness` | Compute EB-PRE score, dimension breakdown & evidence matrix |
| `explanation` | `/api/explanation` | Generate grounded Gemini explanations and 10-section reports |
| `pipeline` | `/api/pipeline` | Orchestrate end-to-end analysis pipeline |

## Authentication Header

Protected endpoints accept a Bearer token via `Authorization: Bearer <token>`, supporting:
1. Google OAuth session tokens issued by `POST /api/auth/google`
2. Supabase Auth JWTs (when Supabase is configured)
3. Development Evaluator Demo token (`DEMO_BEARER_TOKEN` in `config.py`)
