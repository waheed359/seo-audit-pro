# SEO Audit Pro

A free, self-hostable SEO auditing tool. Paste a URL, get a deep report of issues plus actionable fixes.

**Stack:** FastAPI · Playwright · Celery · Redis · PostgreSQL · Next.js
**Cost:** $0 (no paid APIs)

---

## Status

The entire site is functional end-to-end:

### Backend — 15 analyzers, all wired in
| Analyzer | What it catches |
|---|---|
| **title** | missing, empty, multiple, too short, too long, placeholder |
| **meta_description** | missing, empty, multiple, too short, too long |
| **headings** | missing H1, multiple H1, empty heading, broken hierarchy |
| **images** | missing alt, empty alt, missing dimensions (CLS), file size > 200KB |
| **technical** | HTTPS, viewport, charset, canonical, lang, robots noindex, HTTP errors, redirect chains, missing head, favicon |
| **social** | missing/incomplete Open Graph, missing Twitter Card |
| **content_quality** | thin content (<300 words), low readability, low text-to-HTML ratio, outdated visible dates |
| **links** | no href, generic anchors ("click here"), missing nofollow on many externals |
| **structured_data** | missing JSON-LD, invalid JSON-LD |
| **performance** | Lighthouse score, LCP, CLS, TBT (via PageSpeed Insights — free API key) |
| **crawl_health** | broken links (4xx/5xx), slow response time, HTTP/1.1-only servers |
| **site_files** | missing/invalid sitemap.xml, missing/broken robots.txt, robots-blocks-all |
| **security** | mixed content (HTTP resources on HTTPS), missing security headers |
| **accessibility** | unlabeled form fields, missing ARIA landmarks, missing skip-to-content link |
| **media** | embedded videos without lazy loading, legacy JPG/PNG without modern fallback |

All findings carry stable `issue_code`s mapped to fix templates in `backend/fix_templates/fix_templates.json` (63 templates).

### Frontend — three working routes
| Route | Purpose |
|---|---|
| `/` | URL input + recent audits feed |
| `/audit/[id]` | Live polling progress → Issues Report + Fix Report (tabbed), severity filter, expandable cards, copy-to-clipboard for code examples, mark-as-fixed |
| `/dashboard` | Overview stats (avg score, total issues, passing count) + all audits |

### API endpoints
| Endpoint | Returns |
|---|---|
| `POST /api/audit` | Enqueues an audit. Returns `{ audit_id, status }` |
| `GET /api/audit/{id}` | Audit + findings (no fix templates) |
| `GET /api/audit/{id}/findings` | Findings enriched with fix templates |
| `GET /api/audit/recent` | Last 10 completed audits (powers home feed + dashboard) |

---

## Quick start (Docker)

```bash
cp backend/.env.example backend/.env
docker compose up --build
```

Then in another terminal:

```bash
cd frontend
npx create-next-app@latest . --typescript --tailwind --app --src-dir \
  --import-alias "@/*" --eslint --no-turbopack
# When prompted whether to overwrite existing files, say YES — we want
# create-next-app's package.json, tsconfig, etc. The src/ files in this
# repo will be re-copied in the next step.
npm install lucide-react
cp -r ../frontend.backup/src/* src/   # if you backed up our src/ first
# OR: clone fresh and copy src/ over manually after create-next-app finishes
cp .env.local.example .env.local
npm run dev
```

Visit:
- http://localhost:3000 — home
- http://localhost:8000/docs — API docs

> **About the create-next-app step:** running it inside `frontend/` will overwrite the placeholder files in this repo. The cleanest flow is: (1) back up the `frontend/src/` directory before scaffolding, (2) run create-next-app, (3) restore `frontend/src/`. Or scaffold first into a temp directory, copy generated config files over, and leave `src/` alone.

## Running locally without Docker

You'll need Python 3.11+, PostgreSQL, and Redis running.

```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
playwright install --with-deps chromium

cp .env.example .env
# Edit DATABASE_URL and REDIS_URL to point at local services

# Terminal 1: API
uvicorn main:app --reload

# Terminal 2: worker
celery -A workers.celery_app worker --loglevel=info
```

Run the test suite:

```bash
python tests/test_title_analyzer.py
python tests/test_all_analyzers.py
```

---

## How to add a new analyzer

The whole pipeline is built around one contract:

```python
def analyze(soup, url, response) -> List[Finding]
```

Three steps:
1. Create `backend/analyzers/your_check.py` modeled on `title.py`
2. Register it in `backend/analyzers/__init__.py` by importing it and adding to `ANALYZERS`
3. Add fix templates for each new `issue_code` in `fix_templates.json`

The worker auto-picks up everything in `ANALYZERS`. No frontend changes needed — new findings just appear in the report.

---

## Project structure

```
seo-audit-pro/
├── docker-compose.yml
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── .env.example
│   ├── main.py
│   ├── api/audit.py                   # 4 endpoints
│   ├── core/
│   │   ├── config.py
│   │   ├── db.py
│   │   ├── scoring.py                 # 0–100 score
│   │   └── rate_limit.py
│   ├── models/__init__.py             # ORM
│   ├── schemas/__init__.py            # Pydantic
│   ├── analyzers/                     # 10 modules + base
│   ├── fix_templates/fix_templates.json  # 47 templates
│   ├── workers/
│   │   ├── celery_app.py
│   │   ├── crawler.py                 # Playwright
│   │   └── audit_task.py              # pipeline
│   └── tests/
│       ├── test_title_analyzer.py
│       └── test_all_analyzers.py
└── frontend/
    ├── .env.local.example
    └── src/
        ├── app/
        │   ├── page.tsx               # home
        │   ├── layout.tsx
        │   ├── globals.css
        │   ├── audit/[id]/page.tsx    # results
        │   └── dashboard/page.tsx
        ├── components/
        │   ├── audit-form.tsx         # URL input (client)
        │   ├── recent-audits.tsx      # feed (server)
        │   ├── audit-view.tsx         # polling + tabs (client)
        │   ├── score-ring.tsx         # SVG progress ring
        │   ├── issue-card.tsx         # expandable issue
        │   ├── fix-card.tsx           # fix + copy + checkmark
        │   └── dashboard-stats.tsx    # stat cards (server)
        └── lib/api.ts                 # typed backend client
```

---

## Free-tier services

| Service | Free tier | Purpose |
|---|---|---|
| Google PageSpeed Insights | 25k req/day | Core Web Vitals |
| Supabase | 500 MB DB + auth | Production Postgres + auth |
| Upstash | 10k Redis cmd/day | Production queue broker |
| Vercel | Hobby tier | Frontend hosting |
| Railway / Render | $5 free monthly | Backend + worker |
| Ollama | Free, local | Optional AI-written fixes |

---

## What's next

These were not in the MVP scope:

- **Auth** — Supabase Auth or NextAuth. Models already include `users` and `fixes_applied`
- **Persistent fix tracking** — wire the "Mark as fixed" checkbox to `POST /api/fixes`
- **PDF export** — add `react-pdf` and a print stylesheet
- **Site comparison** — diff two audits side by side
- **Multi-page crawl** — currently single-page only
- **Ollama integration** — `OLLAMA_HOST` env var is read but the hook is a stub

---

## License

MIT.
