# Kairon - Strategic Career Command

> Build a strategic profile, review honest AI tailoring, and move on high-fit roles while timing still matters.

---

## What's in this repo

```
kairon/
├── src/app/                  # Next.js 14 frontend (13 pages)
│   ├── page.tsx              # Landing page
│   ├── pricing/              # Pricing tiers
│   ├── login/ signup/        # Auth pages
│   ├── onboarding/           # 4-step onboarding flow
│   │   ├── upload/           # CV upload + OAuth
│   │   ├── profile/          # Parsed profile review
│   │   ├── preferences/      # Job preferences
│   │   └── ready/            # Launch agent
│   ├── dashboard/            # Main dashboard
│   ├── jobs/                 # Job list + job detail
│   ├── applications/         # Kanban board
│   └── settings/             # Account + agent settings
├── src/components/           # Sidebar, JobCard, StatCard, layouts
├── src/lib/                  # utils, supabase client, types
├── backend/                  # Python FastAPI backend
│   ├── main.py               # FastAPI app
│   ├── config.py             # Settings
│   ├── api/routes.py         # API endpoints
│   └── worker/               # All agent logic
│       ├── job_scraper.py    # python-jobspy scraper
│       ├── job_scorer.py     # Gemini scoring
│       ├── ai_writer.py      # CV + cover letter tailoring
│       ├── gmail_watcher.py  # Inbox scanner + classifier
│       ├── followup_engine.py# 7-day follow-up sender
│       ├── notifier.py       # Telegram + Resend email
│       └── scheduler.py      # APScheduler setup
└── supabase/schema.sql       # Full DB schema + RLS policies
```

---

## Quick Start

### Step 1 — Create accounts (all free)

| Service | URL | Purpose |
|---------|-----|---------|
| Supabase | supabase.com | Database |
| Vercel | vercel.com | Frontend hosting |
| Render | render.com | Backend hosting |
| Google Cloud | console.cloud.google.com | Gmail API |
| Gemini | aistudio.google.com | AI (free) |
| Resend | resend.com | Email |
| Telegram | @BotFather | Alerts |

### Step 2 — Set up Supabase

1. Create a new Supabase project
2. Go to SQL Editor → paste entire `supabase/schema.sql` → Run
3. Copy your project URL and anon key

### Step 3 — Configure environment variables

```bash
cp .env.example .env
# Fill in all values
```

For the split app setup used in this repo:

- Frontend: create `.env.local` from `.env.local.example`
- Backend: create `backend/.env` from `backend/.env.example`

### Step 4 — Run the frontend locally

```bash
pnpm install
pnpm dev
# → http://localhost:3000
```

### Step 5 — Run the backend locally

```bash
cd backend
pip install -r requirements.txt
playwright install chromium
uvicorn main:app --reload --port 8000
```

## Launch Notes

- This app now supports real Supabase auth with email/password and Google OAuth.
- Protected routes are enforced through `middleware.ts`.
- Core dashboard, jobs, applications, inbox, and settings pages now read from Supabase instead of static mock data.
- If a new user has no jobs yet, they can use the demo seed endpoint from the dashboard to load a sample pipeline for launch demos.
- Re-run `supabase/schema.sql` in Supabase before launch because the status policy and RLS rules were tightened for the live app.

### Step 6 — Deploy frontend to Vercel

```bash
# Push to GitHub, then:
# vercel.com/new → import repo → add env vars → Deploy
```

### Step 7 — Deploy backend to Render

1. New Web Service → connect GitHub repo
2. Root directory: `backend`
3. Build command: `pip install -r requirements.txt && playwright install chromium`
4. Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
5. Add all env vars

### Step 8 — Keep Render alive (free tier)

Add a free cron job at cron-job.org:
- URL: `https://your-app.onrender.com/health`
- Interval: Every 14 minutes

---

## Google Cloud Setup (Gmail API)

1. Create project at console.cloud.google.com
2. Enable **Gmail API** and **Google People API**
3. Create OAuth 2.0 credentials (Web Application)
4. Add redirect URIs:
   - `http://localhost:3000/api/auth/callback/google`
   - `https://yourdomain.com/api/auth/callback/google`
5. Download credentials → copy Client ID + Secret to `.env`

**Gmail scopes needed:**
- `https://www.googleapis.com/auth/gmail.readonly`
- `https://www.googleapis.com/auth/gmail.send`

> Submit your app for Google review before going public (takes 1-2 weeks for gmail.send scope).

---

## AI Model Strategy

| Task | Phase 1 (Free) | Phase 2 (Revenue covers) |
|------|---------------|--------------------------|
| Job scoring | Gemini 1.5 Flash | Gemini 1.5 Flash |
| CV tailoring | Gemini 1.5 Flash | Claude Haiku 4.5 |
| Cover letters | Gemini 1.5 Flash | Claude Haiku 4.5 |
| Follow-up emails | Gemini 1.5 Flash | Claude Haiku 4.5 |
| Gmail classification | Gemini 1.5 Flash | Gemini 1.5 Flash |

**Cost at 100 Pro users:** ~$150/month. Revenue: $1,900/month. Margin: 92%.

---

## Development Approach

> Build the product on yourself first. Use your own LinkedIn, your own Gmail, your own CV. Apply to real jobs and experience exactly what your users will experience.

Only when you have personally received a reply (or a rejection feedback email) from the system should you open it to beta users.

---

## The Honesty Guarantee

Every AI prompt contains this hardcoded guardrail:

> "You must NEVER add, invent, fabricate, or misrepresent any skill, technology, or experience that is NOT explicitly present in the provided CV text."

This is the single most important differentiator. Competitors fabricate skills. We don't. This is why users get interviews they can actually win.

---

*Kairon - Built for candidates who want speed, signal, and honesty.*
