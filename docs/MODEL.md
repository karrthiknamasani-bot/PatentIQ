# Models, Retrieval & Scoring Engine — PatentIQ

## 1. Hybrid Prior-Art Retrieval (`apps/api/app/services/retrieval/`)

| Stage | Component | Configuration (`apps/api/app/core/config.py`) |
| :--- | :--- | :--- |
| **Sparse Retrieval** | `BM25Okapi` (`rank-bm25`) | `BM25_K1=1.5`, `BM25_B=0.75`, prebuilt `bm25_index.pkl` |
| **Dense Retrieval** | `BAAI/bge-base-en-v1.5` + Qdrant | `BGE_DIMENSION=768`, `BGE_NORMALIZE_EMBEDDINGS=true`, cosine distance |
| **Rank Fusion** | Reciprocal Rank Fusion (`rrf_fusion.py`) | `RRF_K=60`, `RRF_CANDIDATE_DEPTH=20` |
| **Reranking** | `BAAI/bge-reranker-base` Cross-Encoder | `RERANKER_BATCH_SIZE=8`, `RERANKER_CANDIDATE_DEPTH=6` |

Candidate deduplication across sparse and dense lists uses deterministic keys: `"{PATENT_NUMBER}#{chunk_index}"`.

---

## 2. Feature-to-Evidence Mapping (`apps/api/app/services/mapping/`)

Each extracted technical feature is scored against retrieved patent chunks using a weighted hybrid score:
$$\text{Mapping Score} = 0.4 \cdot \text{Lexical Score} + 0.6 \cdot \text{Semantic Score}$$

Relationship labels are assigned using configured thresholds:
- `DIRECT_MATCH`: `>= 0.75`
- `PARTIAL_MATCH`: `>= 0.50`
- `CONTEXTUAL_MATCH`: `>= 0.30`
- `WEAK_MATCH`: `>= 0.15`
- `NO_MATERIAL_MATCH`: `< 0.15`

---

## 3. Evidence-Based Patent Readiness Engine (EB-PRE)

`apps/api/app/services/readiness/` computes a deterministic 0–100 score across 6 weighted dimensions:
- Novelty Indication (`0.30`)
- Prior-Art Overlap (`0.20`)
- Technical Differentiation (`0.20`)
- Innovation Characteristics (`0.15`)
- Documentation Quality (`0.10`)
- Commercial Potential (`0.05`)

Absence of retrieved prior-art evidence is **not** treated as proof of novelty; instead, it triggers explicit uncertainty flags (`insufficient_prior_art_coverage`) and lowers confidence.

---

## 4. Grounded Gemini Explanation (`apps/api/app/services/explanation/`)

- Uses `gemini-3.1-pro-preview` (`GEMINI_TIMEOUT_SECONDS=30.0`, `EXPLANATION_MAX_EVIDENCE_ITEMS=15`).
- `grounding_validator.py` verifies that generated explanations remain anchored to retrieved evidence items, with a deterministic structured fallback when `GEMINI_API_KEY` is not set or the API is unreachable.
