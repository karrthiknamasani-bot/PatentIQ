# Installation & Environment Setup — PatentIQ

## 1. Backend Setup (`apps/api`)

```bash
cd apps/api
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# macOS / Linux:
# source .venv/bin/activate

pip install --upgrade pip
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8000
```

### Key Environment Variables (`apps/api/.env.example`)
- `GEMINI_API_KEY`: Optional; enables live Gemini explanation generation (falls back deterministically when unset).
- `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`: Optional; when unset, PatentIQ uses the durable WAL-mode SQLite store at `data/patentiq_local.db`.
- `QDRANT_STORAGE_PATH`: Defaults to `data/real_patents_pilot/qdrant_db` for zero-config embedded vector search.
- `BGE_MODEL_NAME` / `RERANKER_MODEL_NAME`: Default to `BAAI/bge-base-en-v1.5` and `BAAI/bge-reranker-base`.

## 2. Frontend Setup (`frontend`)

```bash
cd frontend
npm install
npm run dev
```

- Set `VITE_API_BASE_URL` if the backend is not running on `http://localhost:8000/api`.
- Run `npm run build` to verify the production Vite bundle.
