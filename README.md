# PatentIQ — Evidence-Based AI Patent Readiness Assessment System

**PatentIQ** is an end-to-end Retrieval-Augmented Generation (RAG) and prior-art intelligence platform that evaluates invention disclosures against real USPTO utility patents, maps technical features to retrieved evidence, computes a deterministic multi-dimensional readiness score (EB-PRE), and generates citation-grounded assessments.

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Qdrant](https://img.shields.io/badge/Qdrant-Vector%20DB-DC244C?style=flat-square)](https://qdrant.tech/)
[![Gemini](https://img.shields.io/badge/Gemini-Grounded%20RAG-4285F4?style=flat-square&logo=google&logoColor=white)](https://ai.google.dev/)

---

## Table of Contents

- [Overview & Problem Statement](#overview--problem-statement)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [End-to-End Pipeline Workflow](#end-to-end-pipeline-workflow)
- [Mathematical Foundations (RRF & EB-PRE)](#mathematical-foundations-rrf--eb-pre)
- [Project Directory Structure](#project-directory-structure)
- [Installation & Local Setup](#installation--local-setup)
- [API Overview](#api-overview)
- [Verification & Testing](#verification--testing)
- [Known Limitations & Repository Notes](#known-limitations--repository-notes)
- [Supporting Documentation](#supporting-documentation)
- [Author](#author)

---

## Overview & Problem Statement

Evaluating whether an invention disclosure is ready for patent filing traditionally requires slow, manual prior-art searches and subjective technical reviews. Naive LLM wrappers frequently hallucinate patent numbers, invent prior-art claims, or produce inconsistent readiness scores.

**PatentIQ solves this with a deterministic, evidence-first architecture:**
1. **Structured Disclosure Parsing:** Extracts and chunks `PDF`, `DOCX`, and `TXT` disclosures with section-aware boundaries.
2. **Hybrid Prior-Art Retrieval:** Fuses sparse lexical search (`BM25Okapi`) and dense semantic search (`BAAI/bge-base-en-v1.5` in Qdrant) via **Reciprocal Rank Fusion (RRF)**, followed by **Cross-Encoder Reranking** (`BAAI/bge-reranker-base`).
3. **Feature-to-Evidence Mapping:** Classifies each extracted technical feature against retrieved patent passages (`DIRECT_MATCH`, `PARTIAL_MATCH`, `CONTEXTUAL_MATCH`, `WEAK_MATCH`, `NO_MATERIAL_MATCH`).
4. **Deterministic Readiness Engine (EB-PRE):** Computes an auditable 0–100 score across 6 weighted dimensions with explicit uncertainty flags.
5. **Grounded Gemini Explanation:** Generates structured 10-section reports validated by a grounding validator so claims remain anchored to retrieved patent evidence.

---

## Key Features

- **Multi-Format Document Ingestion:** Supports `.pdf` (`PyMuPDF`), `.docx` (`python-docx`), and `.txt` up to `50 MB` with configurable chunking (`CHUNK_MAX_CHARS=1000`, `CHUNK_OVERLAP_CHARS=200`).
- **Hybrid Search + Reranking:** Combines `rank-bm25` (`k1=1.5`, `b=0.75`), 768-dim normalized BGE embeddings in embedded/server Qdrant, RRF (`k=60`), and `BAAI/bge-reranker-base`.
- **USPTO Pilot Corpus:** Pre-indexed 100-patent USPTO utility patent pilot dataset (`data/real_patents_pilot/chunks/pilot_chunks.jsonl`, `9,375` chunks, `500` indexed vectors in `patent_prior_art_pilot_uspto2016`, prebuilt `bm25_index.pkl`).
- **Dual Persistence Layer:** Durable WAL-mode SQLite (`data/patentiq_local.db`) out of the box, with optional Supabase (Auth, PostgreSQL, Storage) integration.
- **Authentication:** Google OAuth 2.0 (`POST /api/auth/google` + `@react-oauth/google`), Supabase JWT verification, and a deterministic Evaluator Demo Mode fallback.
- **Interactive React 19 Frontend:** Dashboard, document upload, prior-art search, feature/evidence analysis, and structured report viewer.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend API** | Python 3.11+, FastAPI (`>=0.115.0`), Uvicorn, Pydantic v2, `pydantic-settings` |
| **Retrieval & NLP** | `rank-bm25`, `qdrant-client`, `sentence-transformers` (`BAAI/bge-base-en-v1.5`, `BAAI/bge-reranker-base`), PyTorch |
| **LLM & Grounding** | Google Gemini API (`gemini-3.1-pro-preview`) with custom grounding validator & deterministic fallback |
| **Document Parsing** | `PyMuPDF` (`fitz`), `python-docx`, `python-multipart` |
| **Persistence & Auth** | SQLite (WAL mode), Supabase (Auth / PostgreSQL / Storage), Google OAuth 2.0 |
| **Frontend** | React 19, Vite 8, Tailwind CSS v4, React Router v7, Axios, Framer Motion, Lucide Icons |
| **Testing** | `pytest`, `pytest-asyncio`, `httpx` |

---

## System Architecture

```mermaid
flowchart TB
    subgraph Client["Frontend SPA (React 19 + Vite)"]
        UI["Upload / Search / Analysis / Reports"]
        AuthUI["Google OAuth & Demo Auth Context"]
    end

    subgraph API["FastAPI Backend (apps/api)"]
        Routes["API Routers (/api/*)"]
        DocProc["Document Processing<br/>(PDF/DOCX/TXT + Chunker)"]
        Feat["Feature Extractor & Normalizer"]
        Ret["Hybrid Retrieval<br/>(BM25 + BGE Dense + RRF + Cross-Encoder)"]
        Map["Feature-to-Evidence Matcher"]
        EBPRE["EB-PRE Readiness Engine"]
        Exp["Grounded Gemini Explainer<br/>+ Grounding Validator"]
    end

    subgraph Storage["Persistence & Indexes"]
        SQLite["SQLite WAL Store<br/>(data/patentiq_local.db)"]
        Qdrant["Qdrant Vector Store<br/>(768-dim BGE)"]
        BM25["Serialized BM25 Index<br/>(bm25_index.pkl)"]
        Supa["Optional Supabase<br/>(Auth + Postgres + Storage)"]
    end

    UI -->|HTTPS REST + Bearer Token| Routes
    AuthUI -->|ID Token| Routes
    Routes --> DocProc --> Feat --> Ret
    Ret <--> Qdrant
    Ret <--> BM25
    Ret --> Map --> EBPRE --> Exp
    Routes <--> SQLite
    Routes -.->|Optional| Supa
```

---

## End-to-End Pipeline Workflow

```mermaid
flowchart LR
    A["1. Upload Disclosure<br/>(PDF / DOCX / TXT)"] --> B["2. Parse, Clean & Chunk<br/>(1000 chars, 200 overlap)"]
    B --> C["3. Extract Technical Features"]
    C --> D["4. Hybrid Retrieval<br/>BM25 + BGE Dense"]
    D --> E["5. RRF Fusion (k=60)<br/>+ BGE Cross-Encoder Rerank"]
    E --> F["6. Feature-Evidence Mapping<br/>(0.4 Lexical + 0.6 Semantic)"]
    F --> G["7. EB-PRE Readiness Score<br/>(0-100 + Uncertainty Flags)"]
    G --> H["8. Grounded Gemini Report<br/>(10-Section Output)"]
```

---

## Mathematical Foundations (RRF & EB-PRE)

### 1. Reciprocal Rank Fusion (`apps/api/app/services/retrieval/rrf_fusion.py`)
Fuses sparse BM25 and dense BGE candidate rankings without score calibration issues:
$$\text{RRF}(d) = \sum_{m \in \{\text{BM25}, \text{BGE}\}} \frac{1}{k + \text{rank}_m(d)}, \quad k = 60$$

### 2. Feature-to-Evidence Hybrid Similarity (`apps/api/app/core/config.py`)
$$\text{Score}(f, e) = 0.4 \cdot \text{Lexical}(f, e) + 0.6 \cdot \text{Semantic}(f, e)$$
Classification thresholds: `DIRECT_MATCH >= 0.75`, `PARTIAL_MATCH >= 0.50`, `CONTEXTUAL_MATCH >= 0.30`, `WEAK_MATCH >= 0.15`.

### 3. Evidence-Based Patent Readiness Engine (EB-PRE)
Weighted composite across 6 normalized dimensions (`0.30 + 0.20 + 0.20 + 0.15 + 0.10 + 0.05 = 1.00`):
- **Novelty Indication:** `0.30`
- **Prior-Art Overlap:** `0.20`
- **Technical Differentiation:** `0.20`
- **Innovation Characteristics:** `0.15`
- **Documentation Quality:** `0.10`
- **Commercial Potential:** `0.05`

---

## Project Directory Structure

```text
PatentIQ/
├── apps/
│   └── api/                         # Primary FastAPI backend service
│       ├── app/
│       │   ├── api/routes/          # health, auth, documents, retrieval, features, mapping, readiness, explanation, projects, pipeline
│       │   ├── core/config.py       # Pydantic settings (BGE, BM25, RRF, EB-PRE weights, Gemini)
│       │   ├── schemas/             # Pydantic v2 request/response models
│       │   └── services/            # document_processing, patent_corpus, retrieval, reranking, features, mapping, readiness, explanation, persistence
│       ├── tests/                   # 24 pytest modules
│       ├── .env.example
│       └── requirements.txt
├── frontend/                        # React 19 + Vite + Tailwind CSS SPA
│   ├── src/
│   │   ├── api/                     # Axios client & Supabase helper
│   │   ├── components/              # Auth, Dashboard Sidebar/Topbar, ThemeToggle
│   │   ├── contexts/                # AuthContext, ThemeContext
│   │   └── pages/                   # Landing, Login, Dashboard, Upload, Search, Analysis, Reports, Library, Settings
│   └── package.json
├── data/
│   └── real_patents_pilot/          # 100-patent USPTO pilot corpus, chunks, prebuilt BM25 & Qdrant DB
├── scripts/                         # Corpus ingestion, validation, smoke tests, report/diagram generators
├── docs/                            # Detailed architecture, model, dataset, API, installation & evaluation docs
├── backend/                         # Legacy Node.js/Express prototype (preserved separately from apps/api)
├── report_figures/                  # Generated architecture & pipeline diagrams
├── PATENTIQ_FINAL_INTEGRATION_VERIFICATION.md
└── README.md
```

---

## Installation & Local Setup

### Prerequisites
- Python `3.11+`
- Node.js `20+` and `npm`

### 1. Backend (`apps/api`)
```bash
cd apps/api
python -m venv .venv
# Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# macOS / Linux:
# source .venv/bin/activate

pip install -r requirements.txt
cp .env.example .env   # Optional: add GEMINI_API_KEY / SUPABASE_* if using external services
uvicorn app.main:app --reload --port 8000
```
API docs will be available at `http://localhost:8000/api/docs`.

### 2. Frontend (`frontend`)
```bash
cd frontend
npm install
npm run dev
```
The frontend runs at `http://localhost:5173` and connects to `VITE_API_BASE_URL` (default `http://localhost:8000/api`).

---

## API Overview

All primary endpoints are mounted under `/api`:

| Prefix | Router | Purpose |
| :--- | :--- | :--- |
| `/api/health`, `/api/health/database` | `health` | Service and SQLite/Supabase connectivity checks |
| `/api/auth` | `auth` | Google OAuth (`POST /api/auth/google`) and current user (`GET /api/auth/me`) |
| `/api/projects` | `projects` | Project CRUD and workspace management |
| `/api/documents` | `documents` | Disclosure upload, parsing, and chunking |
| `/api/features` | `features` | Technical feature extraction and normalization |
| `/api/retrieval` | `retrieval` | Hybrid BM25 + BGE + RRF + Cross-Encoder search |
| `/api/mapping` | `mapping` | Feature-to-evidence matching |
| `/api/readiness` | `readiness` | EB-PRE scoring and evidence matrix |
| `/api/explanation` | `explanation` | Grounded Gemini explanation & 10-section report generation |
| `/api/pipeline` | `pipeline` | End-to-end orchestration |

---

## Verification & Testing

Run the backend test suite from `apps/api`:
```bash
cd apps/api
pytest
```
See [`PATENTIQ_FINAL_INTEGRATION_VERIFICATION.md`](PATENTIQ_FINAL_INTEGRATION_VERIFICATION.md) and [`docs/EVALUATION.md`](docs/EVALUATION.md) for the recorded verification run (`207 passed, 0 failed` in `51.77s`, Vite production build with `0` errors in `11.49s`).

---

## Known Limitations & Repository Notes

- **Legacy Directory:** `backend/` contains an earlier Node.js/Express prototype kept for reference; active development uses `apps/api/`.
- **Report Scripts:** Report-generation scripts under `scripts/report/` (`chapters_4_to_6.py`, `chapters_7_to_9.py`, `front_matter.py`) contain local Windows paths (`C:\Users\karrt\Downloads\PatentIQ\...`) that should be updated if re-running `.docx` generation on another machine.
- **Large Artifacts:** `data/real_patents_pilot/` (~28 MB of JSONL/pickle files) and `.docx`/`.pdf`/`.pptx` academic deliverables are currently tracked in Git; Git LFS or external object storage is recommended for long-term maintenance.

---

## Supporting Documentation

| Document | Description |
| :--- | :--- |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | System design, persistence strategy, and component boundaries |
| [`docs/MODEL.md`](docs/MODEL.md) | Retrieval, RRF, Cross-Encoder reranking, EB-PRE, and Gemini grounding |
| [`docs/DATASET.md`](docs/DATASET.md) | USPTO 100-patent pilot corpus, chunking, and index artifacts |
| [`docs/API.md`](docs/API.md) | FastAPI router reference and authentication model |
| [`docs/INSTALLATION.md`](docs/INSTALLATION.md) | Detailed setup, environment variables, and troubleshooting |
| [`docs/EVALUATION.md`](docs/EVALUATION.md) | Verified test suites, build checks, and recorded metrics |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Contribution workflow and code standards |
| [`SECURITY.md`](SECURITY.md) | Security practices and credential handling |

---

## Author

**N. Gagan Karthik** (`23BDS1100`) — B.Tech CSE (Data Science)  
GitHub: [@karrthiknamasani-bot](https://github.com/karrthiknamasani-bot) · Email: [karthiknamasani@gmail.com](mailto:karthiknamasani@gmail.com)
