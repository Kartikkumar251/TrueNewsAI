# TrueNews — Project Folder Structure

**Version:** 1.0
**Related Documents:** `ARCHITECTURE.md`, `README.md`

---

## 1. Purpose

This document defines the recommended repository layout for TrueNews. The structure is designed to:
- Keep frontend and backend fully separated.
- Mirror the modular architecture described in `ARCHITECTURE.md` (one folder per backend responsibility).
- Be simple enough for a beginner team to navigate confidently within a 7-day timeline.
- Leave clear, obvious places to add future features (e.g., a `publishing/` module later) without restructuring existing folders.

---

## 2. Full Recommended Structure

```
truenews/
├── backend/
│   ├── main.py                        # FastAPI app entrypoint, route registration
│   ├── config.py                      # Loads environment variables/settings
│   ├── requirements.txt               # Python dependencies
│   │
│   ├── auth/
│   │   ├── routes.py                  # /api/auth/* endpoints
│   │   ├── schemas.py                 # Request/response models (signup, login)
│   │   └── utils.py                   # Password hashing, token creation/validation
│   │
│   ├── analysis/
│   │   ├── routes.py                  # /api/analyze/*, /api/analysis/*, /api/responses/*
│   │   ├── schemas.py                 # Request/response models for analysis endpoints
│   │   ├── claim_extraction.py        # Claim extraction logic (calls Gemini client)
│   │   ├── credibility_analysis.py    # Credibility labeling + explanation logic
│   │   └── response_generator.py      # 3-tone response generation logic
│   │
│   ├── history/
│   │   ├── routes.py                  # /api/history endpoint
│   │   └── schemas.py                 # Response models for history listing
│   │
│   ├── models/
│   │   └── db_models.py               # ORM/table definitions (users, analyses, responses, media_uploads)
│   │
│   ├── database/
│   │   ├── db.py                      # DB connection/session setup
│   │   └── truenews.db                # SQLite database file (generated at runtime, git-ignored)
│   │
│   ├── services/
│   │   └── gemini_client.py           # Single wrapper around the Google Gemini API
│   │
│   ├── uploads/                       # Stored image/video files (git-ignored)
│   │
│   └── tests/                         # Backend unit/integration tests (optional for MVP, recommended)
│       ├── test_auth.py
│       ├── test_analysis.py
│       └── test_history.py
│
├── frontend/
│   ├── index.html                     # Landing page / main input page
│   ├── login.html                     # Login page
│   ├── signup.html                    # Signup page
│   ├── result.html                    # Analysis result display page
│   ├── history.html                   # User history page
│   │
│   ├── css/
│   │   └── styles.css                 # Global styling
│   │
│   └── js/
│       ├── api.js                     # Central fetch/API helper functions
│       ├── analyze.js                 # Input form handling + result rendering
│       ├── auth.js                    # Login/signup form handling
│       └── history.js                 # History page rendering logic
│
├── docs/
│   ├── PRD.md
│   ├── ARCHITECTURE.md
│   ├── DATABASE_SCHEMA.md
│   ├── API_SPECIFICATION.md
│   ├── PROJECT_FOLDER_STRUCTURE.md
│   └── DEVELOPMENT_ROADMAP.md
│
├── .env.example                       # Template for required environment variables
├── .gitignore                         # Excludes .env, truenews.db, uploads/, __pycache__/, etc.
└── README.md
```

---

## 3. Folder Responsibility Summary

| Folder/File | Responsibility |
|---|---|
| `backend/main.py` | Wires together all route modules into one FastAPI app |
| `backend/auth/` | Everything related to signup, login, and identifying the current user |
| `backend/analysis/` | Core product logic: claim extraction, credibility analysis, response generation |
| `backend/history/` | Read-only endpoints for retrieving past analyses |
| `backend/models/` | Database table definitions, shared across modules |
| `backend/database/` | Database connection setup and the SQLite file itself |
| `backend/services/gemini_client.py` | The **only** place that talks directly to the Gemini API — all AI calls go through this single module |
| `backend/uploads/` | Local disk storage for uploaded images/videos |
| `frontend/` | All user-facing HTML/CSS/JS, calling the backend purely via REST |
| `docs/` | All project documentation, including this file |

---

## 4. Why This Structure Supports the Architecture

- **One module, one responsibility:** Matches the module breakdown in `ARCHITECTURE.md` (Section 3) exactly — `auth/`, `analysis/`, `history/` map 1:1 to Auth Module, Input/Claim/Credibility/Response services, and History Service.
- **Single AI access point:** All Gemini API calls funnel through `services/gemini_client.py`, so upgrading prompts, adding retries, or swapping providers later touches one file, not every module.
- **Clear extension points:**
  - A future `Social Publishing Module` would become a new `backend/publishing/` folder, following the same `routes.py` + logic-file pattern.
  - A future `Evidence Retrieval Service` would become a new file inside `backend/analysis/` (e.g., `evidence_retrieval.py`), called before `credibility_analysis.py`.
- **Beginner-friendly navigation:** Any team member can find "where does X happen" in seconds — auth things are in `auth/`, AI reasoning is in `analysis/`, everything else is either `frontend/` or `docs/`.

---

## 5. .gitignore Recommendations

The following should be excluded from version control:

```
.env
backend/database/truenews.db
backend/uploads/*
__pycache__/
*.pyc
.venv/
venv/
node_modules/
```

(Adjust as needed once the team finalizes any additional tooling.)
