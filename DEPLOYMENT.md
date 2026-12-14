# 🚀 DemandWise 2.0 — Production Deployment Guide (Render)

This guide explains how to deploy **DemandWise 2.0** online using **Render**:
- **Backend**: Render Web Service (Python 3 + FastAPI + scikit-learn + Overpass + Groq)
- **Frontend**: Render Static Site (React + TypeScript + Vite)

---

## 1. Project Architecture

DemandWise 2.0 is split into two services hosted from the same GitHub repository (`ramkumar2007developer/demandwise`, branch `main`):

```text
Browser (User)
   │
   ├──▶ Render Static Site (demandwise-web)
   │      • Serves built React + Vite bundle (frontend/dist)
   │      • Generates client-side English & Tamil PDFs
   │      • Sends API requests to VITE_API_BASE_URL
   │
   └──▶ Render Web Service (demandwise-api)
          • FastAPI app (app.main:app)
          • Loads ML model (artifacts/demand_pipeline.joblib) trained during build
          • Queries OpenStreetMap Overpass mirrors for live competitors
          • Calls Groq API using backend-only LLM_API_KEY (with template fallback)
```

---

## 2. Required Environment Variables

### Backend (`demandwise-api`)

| Variable | Value / Example | Required | Notes |
|---|---|---|---|
| `APP_ENV` | `production` | Yes | Marks environment as production |
| `PYTHON_VERSION` | `3.12.10` | Yes | Ensures Python 3.12 compatibility on Render |
| `CORS_ORIGINS` | `https://demandwise-web.onrender.com,http://localhost:5173` | Yes | Comma-separated allowed frontend URLs (no trailing slashes) |
| `LLM_PROVIDER` | `groq` | Optional | Default is `groq` |
| `LLM_BASE_URL` | `https://api.groq.com/openai/v1` | Optional | Default Groq OpenAI-compatible endpoint |
| `LLM_MODEL` | `llama-3.3-70b-versatile` | Optional | Default Groq model |
| `LLM_API_KEY` | `<YOUR_GROQ_API_KEY>` | Recommended | Secret key. Never put in frontend or commit to GitHub. If omitted, deterministic English/Tamil template fallback is used. |
| `OVERPASS_API_URL` | `https://overpass.openstreetmap.fr/api/interpreter` | Optional | Primary OpenStreetMap Overpass mirror |
| `COMPETITOR_SEARCH_TIMEOUT_SECONDS` | `20.0` | Optional | Timeout per Overpass mirror attempt |

### Frontend (`demandwise-web`)

| Variable | Value / Example | Required | Notes |
|---|---|---|---|
| `VITE_API_BASE_URL` | `https://demandwise-api.onrender.com` | Yes | Your deployed Render backend URL (no trailing `/`) |

> **Security Note:** Never store `LLM_API_KEY` or any secret in `frontend/` or prefix it with `VITE_`. All `VITE_*` variables are bundled into public browser JavaScript.

---

## 3. Render Backend Configuration (Web Service)

1. Open the [Render Dashboard](https://dashboard.render.com/) and click **New +** → **Web Service**.
2. Connect GitHub repository **`ramkumar2007developer/demandwise`**.
3. Fill in these exact settings:
   - **Name**: `demandwise-api` (or `demandwise`)
   - **Language**: `Python 3`
   - **Branch**: `main`
   - **Root Directory**: *(leave blank)*
   - **Build Command**:
     ```bash
     pip install -r requirements.txt && python -m ml.train
     ```
     *(This installs all Python packages and trains/saves `artifacts/demand_pipeline.joblib` automatically, since `.joblib` files are git-ignored.)*
   - **Start Command**:
     ```bash
     uvicorn app.main:app --host 0.0.0.0 --port $PORT
     ```
   - **Instance Type**: `Free` (`$0/month`, `0.1 CPU`, `512 MB RAM`)
4. Under **Environment Variables**, add the backend variables from Section 2.
5. Under **Advanced** → **Health Check Path**, set `/api/health`.
6. Click **Deploy web service** and copy the live URL (e.g., `https://demandwise-api.onrender.com`).

---

## 4. Render Frontend Configuration (Static Site)

1. In the Render Dashboard, click **New +** → **Static Site**.
2. Connect the same repository: **`ramkumar2007developer/demandwise`**.
3. Fill in these exact settings:
   - **Name**: `demandwise-web`
   - **Branch**: `main`
   - **Root Directory**: `frontend`
   - **Build Command**:
     ```bash
     npm install && npm run build
     ```
   - **Publish Directory**: `dist`
4. Add the Environment Variable:
   - `VITE_API_BASE_URL` = `https://demandwise-api.onrender.com` *(your Part 3 backend URL, no trailing slash)*
5. Click **Create Static Site**.
6. *(Optional SPA Rewrite)* Under **Redirects/Rewrites** in your Static Site settings, add:
   - **Source**: `/*`
   - **Destination**: `/index.html`
   - **Action**: `Rewrite`
   *(Prevents 404 errors if a user refreshes a nested URL.)*

> **Alternative (One-Click Blueprint):** A `render.yaml` file is included at the repository root. You can also deploy both services together via **New +** → **Blueprint** in Render, then enter your `LLM_API_KEY` when prompted.

---

## 5. CORS Setup

1. Copy your live Static Site URL (e.g., `https://demandwise-web.onrender.com`).
2. Open your Render Backend Web Service → **Environment**.
3. Set `CORS_ORIGINS` to:
   ```text
   https://demandwise-web.onrender.com,http://localhost:5173
   ```
4. Save changes so Render restarts the backend with the new CORS allowlist.
5. Note: Do **not** use `*` for `CORS_ORIGINS` when credentials are enabled; `app/main.py` automatically disables `allow_credentials` if `*` is ever used, and `app/config.py` strips trailing slashes automatically.

---

## 6. Deployment Instructions (Step-by-Step Summary)

1. Deploy **Backend Web Service** (`demandwise-api`) first and wait for `/api/health` to pass.
2. Copy the backend URL (`https://demandwise-api.onrender.com`).
3. Deploy **Frontend Static Site** (`demandwise-web`) with `VITE_API_BASE_URL` set to the backend URL.
4. Copy the frontend URL (`https://demandwise-web.onrender.com`).
5. Update `CORS_ORIGINS` on the backend to include the frontend URL.
6. Open the frontend URL in your browser and run a test analysis in Coimbatore (e.g., RS Puram or Gandhipuram).

---

## 7. Health-Check URL

```text
https://<your-backend-service>.onrender.com/api/health
```

Expected response (`200 OK`):
```json
{
  "status": "ok",
  "app_name": "DemandWise",
  "version": "1.0.0",
  "environment": "production"
}
```

---

## 8. API Documentation URLs

- **Swagger UI**: `https://<your-backend-service>.onrender.com/docs`
- **ReDoc**: `https://<your-backend-service>.onrender.com/redoc`

---

## 9. Troubleshooting Common Deployment Errors

| Symptom | Likely Cause | Fix |
|---|---|---|
| `503: Trained model artifact not found` on `/api/predict` | `python -m ml.train` was not run during build | Ensure Build Command is `pip install -r requirements.txt && python -m ml.train` |
| `CORS policy: No 'Access-Control-Allow-Origin' header` in browser | `CORS_ORIGINS` missing frontend URL or has wrong URL | Add exact frontend `https://...onrender.com` URL to backend `CORS_ORIGINS` |
| Frontend calls `https://demandwise-web.onrender.com/api/...` and gets `404` | `VITE_API_BASE_URL` was not set before frontend build | Set `VITE_API_BASE_URL` on Static Site and trigger **Manual Deploy → Clear build cache & deploy** |
| AI explanation says `template_fallback` instead of Groq AI | `LLM_API_KEY` missing or invalid | Add a valid Groq key to `LLM_API_KEY` on backend (app continues working via template fallback) |
| Competitor search shows `Service Unavailable` / `degraded` | Public OpenStreetMap Overpass mirrors are temporarily overloaded | Retry after a few seconds; DemandWise never fabricates fake competitors |
| Render build fails with `gunicorn: command not found` | Default Render Python start command was left as `gunicorn` | Change Start Command to `uvicorn app.main:app --host 0.0.0.0 --port $PORT` |

---

## 10. Free Hosting Limitations (Render Free Tier)

- **Cold-Start Spin-Down**: Free Render Web Services automatically spin down after ~15 minutes of inactivity. The first request after sleep can take **30–60 seconds** to wake up.
- **512 MB RAM / 0.1 CPU**: Suitable for single-user / demo traffic; heavy concurrent requests or large parallel location comparisons may be slower.
- **Ephemeral Filesystem**: Render free instances do not have persistent disks, so any runtime files are reset on redeploy. Because `python -m ml.train` runs during the Build Command, `artifacts/demand_pipeline.joblib` is baked into every deployment image automatically.
- **Public Overpass Rate Limits**: OpenStreetMap Overpass endpoints are shared public servers; occasional 429/504 responses are handled gracefully with sequential mirror failover.
