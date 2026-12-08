# SmartMeet AI

Public deployment setup for the SmartMeet AI project.

## Repository contents

- `SmartMeet_AI_Public_Deploy.zip` — complete deployment package containing the HTML frontend and FastAPI backend.
- `render.yaml` — Render Blueprint that extracts the package during build, installs the backend requirements, and runs the FastAPI app.

## Deploy

1. Sign in to [Render](https://dashboard.render.com/) with the GitHub account that can access this repository.
2. Choose **New → Blueprint** and select `dhanushmaddela/SmartMeet-AI`.
3. Render reads `render.yaml` and creates the `smartmeet-ai` web service.
4. Create a persistent PostgreSQL database in [Supabase](https://supabase.com/dashboard) (or another PostgreSQL provider).
5. In Render, set the service's `DATABASE_URL` environment variable to the provider's PostgreSQL connection URI. Do not commit secrets to GitHub or paste them into chat.
6. Deploy. Once the Render service is **Live**, open the `onrender.com` URL and test registration and login.

The Blueprint generates `TOKEN_SECRET` automatically. Keep it private.

## Local run

From the extracted `SmartMeet_AI_Public_Deploy` folder:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend/requirements.txt
$env:DATABASE_URL = "sqlite:///./smartmeet.db"
$env:TOKEN_SECRET = "local-only-change-this-secret"
.\.venv\Scripts\python.exe -m uvicorn backend.main:app --reload --port 8000
```

Open http://127.0.0.1:8000.

## Deployment notes

- Render's free web service may spin down after inactivity.
- Meeting uploads currently use the service filesystem. Configure external object storage before relying on permanent recording retention.
- Room membership and WebSocket connections are held in process memory; a service restart clears active rooms.
- The included browser recording records the local user's stream, not a mixed recording of every participant.
- AI transcription, AI-generated summaries, and email delivery require their respective optional services and configuration.
- Treat this as a student-project deployment. Add production-grade access controls, upload limits, rate limiting, monitoring, backup, and external recording storage before real-world use.
