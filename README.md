# SmartMeet AI — Public Deployment

This repository contains the SmartMeet AI deployment package and a Render Blueprint. No Supabase account is required: the Blueprint provisions a Render-managed PostgreSQL database and connects it to the FastAPI backend.

## Repository contents

- `SmartMeet_AI_Public_Deploy.zip` — HTML/CSS/JavaScript frontend and Python FastAPI backend.
- `render.yaml` — Render web service + PostgreSQL database configuration.

## Deploy on Render

1. Sign in to [Render](https://dashboard.render.com/) using the GitHub account that can access this repository.
2. Choose **New → Blueprint** and select `dhanushmaddela/SmartMeet-AI`.
3. Review the proposed resources: a Singapore-region web service and a PostgreSQL database, both on the Free plan.
4. Apply the Blueprint only after reviewing the plan and its costs/limitations. Render generates `TOKEN_SECRET` and injects the database connection as `DATABASE_URL`.
5. Wait until the web service is **Live**. Open its `onrender.com` URL and test `/api/health`, registration, logout and login.

## Free-plan warning

The Blueprint currently chooses Render's Free PostgreSQL plan to avoid an upfront subscription. It has a 1 GB storage limit, no backups, and expires 30 days after creation. Upgrade the database before expiry to retain registered accounts and meeting metadata; after the expiry grace period, Render deletes the database and its data. Render's current paid Postgres pricing starts at US$6/month. Check the Dashboard's current pricing before selecting a paid plan.

Free web services sleep after 15 minutes without inbound traffic and may take about a minute to wake. They use an ephemeral filesystem, so uploaded meeting recordings can be lost on restart, sleep or redeploy. For reliable permanent recording storage, configure external object storage or an appropriate paid persistent disk.

## Local run

The app can still use SQLite locally. Extract `SmartMeet_AI_Public_Deploy.zip`, then run from the extracted folder:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend/requirements.txt
$env:DATABASE_URL = "sqlite:///./smartmeet.db"
$env:TOKEN_SECRET = "local-only-change-this-secret"
.\.venv\Scripts\python.exe -m uvicorn backend.main:app --reload --port 8000
```

Open http://127.0.0.1:8000.

## Known project limitations

- Meeting-room membership and WebSocket peer connections are stored in process memory and are cleared when the service restarts; this is not yet configured for horizontal scaling.
- The browser recorder captures the local user's camera/microphone stream, not a mixed recording of all remote participants.
- AI transcription requires optional Faster-Whisper setup. AI-quality summaries require an `OPENAI_API_KEY`; otherwise a fallback summary is used.
- Email and scheduled report delivery require SMTP configuration. Render Free web services cannot send outbound SMTP traffic on ports 25, 465 or 587.
- Before real-world production use, add rate limiting, upload size limits, stronger room authorization, durable recording storage, backups, monitoring and a durable background-job service.

Never commit real passwords, API keys, database connection strings or a real `.env` file.
