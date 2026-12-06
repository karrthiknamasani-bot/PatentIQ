# System Architecture — PatentIQ

## 1. Architectural Overview

PatentIQ is structured as a decoupled client-server AI application:
- **Frontend (`frontend/`):** React 19 Single Page Application built with Vite 8 and Tailwind CSS v4.
- **Primary Backend (`apps/api/`):** FastAPI service hosting document processing, hybrid retrieval, cross-encoder reranking, feature-evidence mapping, EB-PRE readiness scoring, and grounded Gemini explanation.
- **Persistence Layer (`apps/api/app/services/persistence/`):**
  - **Local Durable Store (`sqlite_store.py`):** WAL-mode SQLite database at `data/patentiq_local.db` with foreign keys enabled (`PRAGMA foreign_keys=ON`) and 5000ms busy timeout. Stores `profiles`, `sessions`, `projects`, `document_chunks`, `features`, `evidence_items`, `analyses`, and `reports`.
  - **Optional Cloud Store (`repository.py` / `supabase_service.py`):** Supabase Auth, PostgreSQL, and Storage when `SUPABASE_URL` and keys are configured.

---

## 2. Startup & Pre-Warming (`apps/api/app/main.py`)

During FastAPI's `lifespan` startup hook:
1. `QdrantVectorStore.ensure_collection(dimension=768)` ensures the target Qdrant collection (`patent_prior_art_pilot_uspto2016`) exists.
2. `retrieval_service.initialize_from_corpus(index_dense=True)` loads the prebuilt `bm25_index.pkl` and skips dense re-indexing if Qdrant already holds vectors.
3. `retrieval_service.reranker_service.reranker.score([("warmup", "passage")])` pre-warms `BAAI/bge-reranker-base`.
4. `patent_mapping_service.matcher.get_embedding_provider()` pre-warms the dense embedding provider.

---

## 3. Authentication Architecture

- **Google OAuth 2.0:** `POST /api/auth/google` verifies Google Identity Services ID tokens against `https://oauth2.googleapis.com/tokeninfo` and `settings.GOOGLE_CLIENT_ID`, derives a deterministic UUID (`uuid.uuid5`), upserts the profile, and issues a bearer session token persisted in SQLite `sessions`.
- **Supabase JWT:** When Supabase is configured, `get_current_user` (`apps/api/app/api/deps.py`) validates Supabase JWTs.
- **Evaluator Demo Fallback:** Deterministic demo token (`DEMO_BEARER_TOKEN`) for zero-configuration local evaluation.
