# TrueNews — System Architecture

**Version:** 1.0
**Related Documents:** `PRD.md`, `DATABASE_SCHEMA.md`, `API_SPECIFICATION.md`, `PROJECT_FOLDER_STRUCTURE.md`

---

## 1. Architectural Goals

- **Modularity:** Each responsibility (auth, input handling, claim extraction, credibility analysis, response generation, history) lives in its own module with a clear boundary, so any one piece can be improved or replaced later without touching the rest.
- **Simplicity:** No distributed systems, no message queues, no microservices — a single FastAPI monolith with clean internal separation is sufficient and appropriate for a 7-day beginner build.
- **Explainability by design:** The architecture guarantees that a credibility label is never returned without an accompanying explanation.
- **Extensibility:** The design leaves clear extension points for future features (e.g., X account posting, additional platforms, evidence-source citations) without requiring a rewrite.

---

## 2. High-Level Architecture Diagram

```
                     ┌─────────────────────────────┐
                     │          Frontend            │
                     │      (HTML, CSS, JS)         │
                     │  - Input forms                │
                     │  - Result display              │
                     │  - Copy-to-clipboard           │
                     │  - Login / Signup UI            │
                     └───────────────┬─────────────┘
                                     │  REST API (HTTPS / JSON)
                                     ▼
                     ┌─────────────────────────────┐
                     │       FastAPI Backend         │
                     │ ─────────────────────────── │
                     │  Auth Module                   │
                     │  Input Handler Module          │
                     │  Claim Extraction Service       │
                     │  Credibility Analysis Service   │
                     │  Response Generator Service     │
                     │  History Service                 │
                     └───────┬───────────────┬───────┘
                             │               │
                 ┌───────────┘               └───────────┐
                 ▼                                       ▼
        ┌─────────────────┐                    ┌───────────────────┐
        │   SQLite Database │                  │  Google Gemini API  │
        │  users             │                  │  - Claim extraction │
        │  analyses          │                  │  - Credibility       │
        │  responses         │                  │    analysis           │
        │  media_uploads     │                  │  - Response drafting │
        └─────────────────┘                    └───────────────────┘
```

---

## 3. Component Breakdown

### 3.1 Frontend (HTML, CSS, JavaScript)
Responsibilities:
- Render input forms (URL, image, video, text).
- Call backend REST APIs (`fetch`/AJAX) and render loading/result states.
- Display credibility label, explanation, and three response variants.
- Provide copy-to-clipboard buttons.
- Handle basic auth flows (signup/login forms, storing session token).

Not responsible for: any AI reasoning, evidence comparison, or persistence logic — the frontend is a thin client over the API.

### 3.2 Backend — FastAPI Application
The backend is organized into independent modules, each exposing its own route group. All modules communicate through well-defined function interfaces, not shared global state.

#### a) Auth Module
- Handles signup, login, session/token issuance.
- Hashes and verifies passwords.
- Provides a dependency (`get_current_user`) used by other modules to identify the requester.

#### b) Input Handler Module
- Accepts and validates the four input types (URL, image, video, text).
- Normalizes each into a common internal representation (e.g., extracted text/caption/context) before passing it downstream.
- Rejects unsupported file types/sizes early with clear error messages.

#### c) Claim Extraction Service
- Sends normalized input to the Gemini API with a prompt designed to extract a single, clear "main claim."
- Returns a structured result: `{ claim: string, extractable: boolean }`.
- If no clear claim can be extracted, this is surfaced to the user rather than guessed.

#### d) Credibility Analysis Service
- Sends the extracted claim to the Gemini API with a prompt designed to:
  - Compare the claim against generally available evidence/context the model has access to.
  - Return one of the four fixed labels (never an absolute true/false verdict).
  - Return a plain-language explanation of the reasoning.
- Returns a structured result: `{ label: string, explanation: string }`.

#### e) Response Generator Service
- Takes the claim + credibility result as input.
- Sends a prompt to Gemini requesting three response drafts: Neutral, Professional, Short Social Reply.
- Returns a structured result: `{ neutral: string, professional: string, short_social: string }`.

#### f) History Service
- Persists each completed analysis (claim, label, explanation, responses) tied to the requesting user (if authenticated).
- Provides endpoints to list and retrieve past analyses.

### 3.3 Database (SQLite)
- Stores users, analyses, generated responses, and metadata about uploaded media.
- See `DATABASE_SCHEMA.md` for full table definitions.

### 3.4 AI Layer (Google Gemini API)
- Single external dependency for all reasoning tasks: claim extraction, credibility analysis, response generation.
- Accessed only from the backend (API key never exposed to the frontend).
- Treated as a **pluggable service** — the backend code should call it through a single internal client module (e.g., `services/gemini_client.py`) so it can be swapped or extended later (e.g., adding an evidence-retrieval step before the Gemini call) without changing calling code elsewhere.

---

## 4. End-to-End Data Flow

1. **User submits input** → Frontend sends a POST request to the relevant `/api/analyze/*` endpoint.
2. **Input Handler** validates and normalizes the input.
3. **Claim Extraction Service** calls Gemini API → returns the main claim.
4. **Credibility Analysis Service** calls Gemini API with the claim → returns label + explanation.
5. **Response Generator Service** calls Gemini API with the claim + label → returns 3 response drafts.
6. **History Service** persists the full result (claim, label, explanation, responses) to SQLite, linked to the user if logged in.
7. **Backend returns** a single consolidated JSON response to the frontend.
8. **Frontend renders** the claim, label, explanation, and three responses, with copy buttons.

---

## 5. Modularity & Extension Points

| Future Feature | Extension Point |
|---|---|
| Connect X account & post response | New `Social Publishing Module` added alongside existing modules; calls out to X API only after explicit user confirmation via a new `/api/publish` endpoint |
| Additional platforms (Instagram, YouTube) | Extend Input Handler Module's URL parser without touching Claim Extraction or Credibility Analysis |
| Evidence-source citations | Add an `Evidence Retrieval Service` between Claim Extraction and Credibility Analysis; Credibility Analysis Service consumes its output as additional context |
| Multi-language support | Add a language-detection step in Input Handler; pass language context through to all AI prompts |
| Analytics/dashboards | New read-only `Analytics Module` querying existing `analyses` table — no changes to write path required |

This module boundary design is the core reason the system remains simple now but doesn't need to be rebuilt later.

---

## 6. Error Handling Strategy

- Each service module returns a structured success/failure result rather than throwing unhandled exceptions across module boundaries.
- If the Gemini API call fails or times out, the backend returns a clear, user-facing error (e.g., "Analysis temporarily unavailable, please try again") rather than a raw stack trace.
- Claim extraction failures ("no clear claim found") are treated as a valid, expected outcome — not an error — and displayed transparently to the user.

---

## 7. Deployment View (MVP)

For the hackathon MVP, a simple single-host deployment is sufficient:

```
┌───────────────────────────────────────────┐
│                Single Host                  │
│  ┌───────────────┐   ┌───────────────────┐ │
│  │  FastAPI app    │   │  SQLite file (.db) │ │
│  │  (uvicorn)      │   │  local file storage │ │
│  └───────────────┘   └───────────────────┘ │
│  Frontend served as static files             │
│  (via FastAPI StaticFiles or simple server)   │
└───────────────────────────────────────────┘
```

No container orchestration, load balancing, or distributed database is required for the MVP. This can evolve later (e.g., migrating SQLite → PostgreSQL, adding containerization) without changing the module boundaries described above.
