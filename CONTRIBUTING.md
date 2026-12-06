# Contributing to PatentIQ

1. Create a feature branch from `main`:
   ```bash
   git checkout -b feat/your-change
   ```
2. Develop backend changes under `apps/api/` (the legacy `backend/` directory is preserved separately) and frontend changes under `frontend/`.
3. Avoid committing `.env` files, `*.db` SQLite files, or hardcoded local filesystem paths.
4. Run `pytest` inside `apps/api/` and `npm run build` inside `frontend/` before submitting a pull request.
