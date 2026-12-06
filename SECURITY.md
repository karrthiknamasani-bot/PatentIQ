# Security Policy — PatentIQ

- **Credential Management:** `GEMINI_API_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, and `QDRANT_API_KEY` are loaded via environment variables and excluded via `.gitignore`.
- **Token Verification:** Google OAuth ID tokens are verified server-side against `oauth2.googleapis.com/tokeninfo` and `GOOGLE_CLIENT_ID`.
- **Demo Mode:** `DEMO_BEARER_TOKEN` in `apps/api/app/core/config.py` is strictly for local development/evaluation fallback.

To report a security issue, contact [karthiknamasani@gmail.com](mailto:karthiknamasani@gmail.com).
