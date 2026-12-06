# Evaluation & Verification — PatentIQ

## Recorded Verification Results

Per [`PATENTIQ_FINAL_INTEGRATION_VERIFICATION.md`](../PATENTIQ_FINAL_INTEGRATION_VERIFICATION.md) (recorded October 20, 2026):
- **Backend Pytest Suite:** `207 passed, 0 failed` in `51.77s` across 24 test files in `apps/api/tests/`.
- **Frontend Production Build:** `0` errors (`vite build` completed in `11.49s`).
- **Persistence Durability:** Verified project, feature, evidence, analysis, and report persistence across backend process restarts via `data/patentiq_local.db`.
- **Retrieval Latency:** Prebuilt `bm25_index.pkl` and embedded Qdrant collection `patent_prior_art_pilot_uspto2016` (`500` vectors) reduced cold-start time to `< 3s` and retrieval query execution to `< 50ms`.

## Running Tests Locally

```bash
cd apps/api
pytest
```

## Smoke Tests (`scripts/`)

Standalone smoke-test scripts are available for individual pipeline stages:
- `scripts/smoke_test_features.py`
- `scripts/smoke_test_retrieval.py`
- `scripts/smoke_test_mapping.py`
- `scripts/smoke_test_readiness.py`
- `scripts/smoke_test_explanation.py`
