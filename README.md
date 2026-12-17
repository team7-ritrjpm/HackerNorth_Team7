# STILLTRUE

**Tagline:** Verify Before You Trust. Check Against the Official Source.  
**Team:** Team 7 (Anto Sam Jesudasan A, Theophilus Pon Victor V J, Mukilan S, Rohits) — HackNorth – Polar Edition, VIT Chennai

STILLTRUE is a modular digital trust and verification platform that helps users inspect digital content and compare claims or links against documented official sources rather than relying on opaque real/fake scores.

---

## Project Structure

```
d:\project\Still true\
├── backend/
│   ├── __init__.py
│   ├── .env.example
│   ├── config.py
│   ├── database.py
│   ├── main.py
│   ├── models.py
│   ├── schemas.py
│   ├── services.py
│   ├── migrations/
│   │   ├── env.py
│   │   ├── script.py.mako
│   │   └── versions/
│   │       └── 0001_initial_postgresql_schema.py
│   └── routers/
│       ├── __init__.py
│       ├── health.py
│       ├── history.py
│       ├── sources.py
│       └── verification.py
├── data/
│   └── official_sources.json
├── docs/
│   ├── architecture.md
│   └── progress_report.md
├── frontend/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── App.jsx
│       ├── App.test.jsx
│       ├── main.jsx
│       ├── setupTests.js
│       ├── api/
│       │   └── client.js
│       ├── components/
│       │   ├── Sidebar.jsx
│       │   ├── StateFeedback.jsx
│       │   └── StatusBadge.jsx
│       ├── pages/
│       │   ├── AboutPage.jsx
│       │   ├── CategoriesPage.jsx
│       │   ├── DashboardPage.jsx
│       │   ├── HistoryPage.jsx
│       │   ├── OfficialSourcesPage.jsx
│       │   ├── ResultsPage.jsx
│       │   └── UrlVerifyPage.jsx
│       └── styles/
│           ├── global.css
│           └── tokens.css
├── screenshots/
│   ├── 01_dashboard_overview.png
│   ├── 02_verification_categories.png
│   ├── 03_url_verification.png
│   ├── 04_verification_results.png
│   ├── 05_verification_history.png
│   └── 06_official_sources.png
├── tests/
│   ├── __init__.py
│   ├── test_api.py
│   ├── test_database.py
│   └── test_url_verifier.py
├── verification_engine/
│   ├── __init__.py
│   ├── categories.py
│   ├── registry.py
│   └── url_verifier.py
├── .gitignore
├── alembic.ini
├── README.md
└── requirements.txt
```

---

## Implemented Features

- **Website & Link Verification (`verification_engine/url_verifier.py`)**:
  - Offline URL syntax validation (`http` / `https` only; rejects `javascript:`, `file:`, `data:`, malformed ports/labels, control characters).
  - Safe domain normalization (lowercase, trailing-dot stripping, `www.` base domain extraction, IDNA/Punycode checks, userinfo redaction before persistence).
  - HTTPS inspection.
  - SSRF and unsafe-target protection (never performs outbound network requests or DNS lookups on user-submitted URLs; flags `localhost`, `.local`/`.internal`, loopback, private, and link-local IP ranges).
  - Suspicious pattern indicators (embedded credentials `@`, URL shorteners, deep subdomain nesting, risky TLDs, urgency/KYC host keywords, and official-brand lookalike detection).
  - Non-overclaiming verdicts: `Official domain match`, `Warning indicators found`, and `Unable to verify`.
- **12 Verification Categories Registry (`verification_engine/categories.py`)**:
  - Displays all 12 categories in both API and UI.
  - Module 02 (`Website & Link Verification`) is active (`Implemented`); the other 11 modules are clearly displayed as `Planned`.
- **Official Source Registry (`data/official_sources.json`)**:
  - Includes 20 documented official reference portals (NPCI, RBI, SEBI, PIB, National Cyber Crime Reporting Portal, National Scholarship Portal, NDMA SACHET, IMD, UPSC, SSC, TNPSC, National Academic Depository / DigiLocker NAD, BIS, CDSCO, CERT-In, UGC, VIT, Anna University, NCS, and MyGov India).
- **FastAPI Backend & PostgreSQL Database (`backend/`)**:
  - REST endpoints: `/api/health`, `/api/verify/url`, `/api/categories`, `/api/dashboard/summary`, `/api/history`, `/api/history/{id}`, and `/api/sources`.
  - PostgreSQL persistence via SQLAlchemy 2.0 ORM, `psycopg` v3 driver, and Alembic migrations (`official_sources`, `verification_history`, `verification_result_metadata`), configured solely via `DATABASE_URL` in `backend/.env` with explicit error handling and no SQLite fallback.
- **React + Vite Enterprise Dashboard (`frontend/`)**:
  - Responsive sidebar navigation, Dashboard Overview, 12 Verification Categories, URL Verification, Verification Results, Verification History, Official Sources, and About & Project Info.

---

## Limitations & Trust Boundaries

1. **Prototype Coverage:** Only **Website & Link Verification** is implemented; the remaining 11 modules are planned.
2. **No Live External API Access:** Listing an organization in `data/official_sources.json` does not imply live API integration or partnership.
3. **Static Offline Analysis Only:** STILLTRUE does not visit arbitrary user-submitted URLs, inspect live webpage HTML, or validate TLS certificate chains.
4. **Non-Overclaiming Outputs:**
   - Matching a limited official-domain registry does not guarantee every webpage or file on a site is safe or uncompromised.
   - Technical warning indicators are not proof of fraud.
   - `Unable to verify` indicates insufficient registry coverage, not illegitimacy.

---

## Prerequisites (Windows 11)

- **PostgreSQL 16+** (provisioned locally as PostgreSQL 16.2 in `%LOCALAPPDATA%\Programs\PostgreSQL` or via a standard PostgreSQL Windows service)
- **Python 3.11+** (verified with Python 3.13)
- **Node.js LTS** (verified with Node.js v26.15.0 and npm 11.21.3)

---

## Configuring & Running PostgreSQL on Windows 11

### 1. Start PostgreSQL (CMD)

Using the local PostgreSQL installation (`%LOCALAPPDATA%\Programs\PostgreSQL`):
```cmd
"%LOCALAPPDATA%\Programs\PostgreSQL\bin\pg_ctl.exe" -D "%LOCALAPPDATA%\Programs\PostgreSQL\data" -l "%LOCALAPPDATA%\Programs\PostgreSQL\postgres.log" -o "-h 127.0.0.1 -p 5432" start
```
*(If using a Windows Service installation instead, run `net start postgresql-x64-17` or `net start postgresql-x64-16` as Administrator.)*

### 2. Create Databases (`stilltrue_dev` and `stilltrue_test`)
Open CMD and connect with `psql`:
```cmd
"%LOCALAPPDATA%\Programs\PostgreSQL\bin\psql.exe" -U postgres -h 127.0.0.1 -p 5432 -c "CREATE DATABASE stilltrue_dev;"
"%LOCALAPPDATA%\Programs\PostgreSQL\bin\psql.exe" -U postgres -h 127.0.0.1 -p 5432 -c "CREATE DATABASE stilltrue_test;"
```

### 3. Configure `backend/.env`
Copy `backend\.env.example` to `backend\.env` and set your PostgreSQL credentials:
```cmd
cd /d "d:\project\Still true"
copy backend\.env.example backend\.env
```
Edit `backend\.env`:
```ini
DATABASE_URL=postgresql+psycopg://postgres:YOUR_POSTGRES_PASSWORD@127.0.0.1:5432/stilltrue_dev
TEST_DATABASE_URL=postgresql+psycopg://postgres:YOUR_POSTGRES_PASSWORD@127.0.0.1:5432/stilltrue_test
STILLTRUE_ALLOWED_ORIGINS=http://localhost:5173,http://127.0.0.1:5173,http://localhost:4173,http://127.0.0.1:4173
```
`backend/.env` is excluded by `.gitignore` and must never be committed.

---

## Installation & Running on Windows 11 (CMD)

### 1. Backend Setup & Database Migrations
```cmd
cd /d "d:\project\Still true"
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
.venv\Scripts\python.exe -m alembic upgrade head
```

### 2. Frontend Setup
```cmd
cd /d "d:\project\Still true\frontend"
npm install
```

### 3. Run Backend and Frontend (Two Separate CMD Windows)

**CMD Window 1 — Start FastAPI Backend (`http://127.0.0.1:8000`):**
```cmd
cd /d "d:\project\Still true"
.venv\Scripts\python.exe -m uvicorn backend.main:app --host 127.0.0.1 --port 8000 --reload
```

**CMD Window 2 — Start React + Vite Frontend (`http://127.0.0.1:5173`):**
```cmd
cd /d "d:\project\Still true\frontend"
npm run dev
```

Open `http://127.0.0.1:5173/` in your browser.

---

## Running Tests

**Python unit, PostgreSQL config, and API integration tests:**
```cmd
cd /d "d:\project\Still true"
.venv\Scripts\python.exe -m pytest -v
```

**Frontend tests & production build:**
```cmd
cd /d "d:\project\Still true\frontend"
npm test
npm run build
```
