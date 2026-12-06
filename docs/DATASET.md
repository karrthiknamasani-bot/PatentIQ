# Dataset & Indexing — PatentIQ

## USPTO Utility Patent Pilot Corpus

PatentIQ uses a 100-patent USPTO utility patent pilot dataset (`uspto_2016_10_11_pilot_v1`) stored under `data/real_patents_pilot/`:

| Artifact | Path | Size (approx.) | Purpose |
| :--- | :--- | :--- | :--- |
| **Raw Patents** | `data/real_patents_pilot/real_patents_pilot_raw.jsonl` | 6.5 MB | Raw USPTO patent records |
| **Ingested Patents** | `data/real_patents_pilot/real_patents_pilot_ingest.jsonl` | 6.5 MB | Normalized patent records |
| **Patent Chunks** | `data/real_patents_pilot/chunks/pilot_chunks.jsonl` | 11.6 MB | `9,375` structured chunks across 100 patents |
| **BM25 Index** | `data/real_patents_pilot/bm25_index.pkl` | 0.87 MB | Prebuilt sparse lexical index |
| **Embeddings Cache** | `data/real_patents_pilot/embeddings_cache.pkl` | 3.4 MB | Cached dense embeddings |
| **Embedded Qdrant DB** | `data/real_patents_pilot/qdrant_db/` | — | Collection `patent_prior_art_pilot_uspto2016` (`500` indexed 768-dim vectors) |

## Corpus Scripts (`scripts/`)

- `scripts/extract_uspto_pilot.py` — Extract pilot USPTO records
- `scripts/normalize_patents.py` — Normalize patent metadata and text
- `scripts/ingest_patents.py` — Ingest and index patent chunks
- `scripts/validate_corpus.py` & `scripts/validate_pilot_dataset.py` — Validate corpus integrity and chunk schemas
