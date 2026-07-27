# TrueNews — Development Roadmap (7-Day Beginner Team Plan)

**Version:** 1.0
**Related Documents:** `PRD.md`, `ARCHITECTURE.md`, `DATABASE_SCHEMA.md`, `API_SPECIFICATION.md`, `PROJECT_FOLDER_STRUCTURE.md`

---

## 1. Roadmap Principles

- **Ship something working every day.** Each day ends with a runnable increment, not just partial code.
- **Core flow before extras.** Text/URL analysis → labeling → explanation → responses is the spine of the demo; everything else is secondary.
- **Stretch goals are explicitly separated** so the team never risks the core MVP to chase a nice-to-have.
- **Two-person-friendly split** assumed (frontend-leaning / backend-leaning), but tasks are described so any team size can adapt.

---

## 2. Day-by-Day Plan

### Day 1 — Project Setup & Foundations
**Goal:** Repository, environments, and skeletons are running end-to-end (even with placeholder responses).

- Set up GitHub repository using the structure in `PROJECT_FOLDER_STRUCTURE.md`.
- Set up Python virtual environment; install FastAPI, uvicorn, and base dependencies.
- Create `main.py` with a basic FastAPI app and a health-check route (`GET /api/health`).
- Set up SQLite database file and create the four tables per `DATABASE_SCHEMA.md`.
- Create `.env.example` and confirm `.env` loading via `config.py`.
- Set up the basic frontend skeleton (`index.html`, `styles.css`, `api.js`) with a placeholder input form.
- Confirm frontend can successfully call the backend health-check endpoint.

**End-of-day checkpoint:** Backend runs locally; frontend loads and can ping the backend successfully.

---

### Day 2 — Authentication
**Goal:** Users can sign up and log in.

- Implement `auth/routes.py`: `POST /api/auth/signup`, `POST /api/auth/login`.
- Implement password hashing and token issuance in `auth/utils.py`.
- Build `login.html` and `signup.html` with corresponding `auth.js` logic.
- Store and reuse the auth token on the frontend (e.g., in memory or local session) for subsequent authenticated requests.
- Write 2–3 manual test cases: successful signup, duplicate email rejection, successful login, wrong password rejection.

**End-of-day checkpoint:** A user can sign up, log in, and the frontend recognizes an authenticated session.

---

### Day 3 — Claim Extraction (Text & URL)
**Goal:** Text and URL inputs can be sent to Gemini and return an extracted claim.

- Implement `services/gemini_client.py` as the single wrapper around the Gemini API.
- Implement `analysis/claim_extraction.py` with a prompt designed to extract one clear main claim.
- Implement `POST /api/analyze/text` (claim extraction only for now — return claim without label/responses yet).
- Implement basic URL content handling for `POST /api/analyze/url` (fetch/parse enough context to pass to claim extraction).
- Test with 5–10 sample claims (mix of clear claims and ambiguous/no-claim text) to validate extraction quality and the "no claim found" path.

**End-of-day checkpoint:** Submitting text or a URL returns a correctly extracted claim (or a clear "no claim found" message) via the API.

---

### Day 4 — Credibility Analysis
**Goal:** Extracted claims are classified into one of the four labels with an explanation.

- Implement `analysis/credibility_analysis.py` with a prompt that:
  - Returns exactly one of: `Supported by Available Evidence`, `Needs More Evidence`, `Misleading Context`, `Unverified Claim`.
  - Returns a clear explanation of the reasoning.
  - Never returns an absolute "true"/"false" verdict (validate this explicitly in test prompts).
- Wire credibility analysis into the `/api/analyze/text` and `/api/analyze/url` flow, after claim extraction.
- Persist completed analyses to the `analyses` table (per `DATABASE_SCHEMA.md`).
- Test edge cases: a claim with strong supporting evidence, a claim with no available evidence, a misleading-context example.

**End-of-day checkpoint:** Submitting a claim returns extracted claim + credibility label + explanation, saved to the database.

---

### Day 5 — Response Generation & Full End-to-End Flow
**Goal:** The complete analyze → label → explain → respond flow works end-to-end, connected to the frontend.

- Implement `analysis/response_generator.py` to produce Neutral, Professional, and Short Social Reply drafts based on the claim + label.
- Persist generated responses to the `responses` table.
- Finalize `POST /api/analyze/text` and `POST /api/analyze/url` to return the full consolidated response shape (per `API_SPECIFICATION.md`).
- Build `result.html` + `analyze.js` on the frontend: input form → loading state → full result display (claim, label, explanation, 3 responses).
- Implement copy-to-clipboard buttons for each response variant.

**End-of-day checkpoint:** A user can submit text or a URL from the frontend and see a complete, correct result with working copy buttons — this is the **core demo path**.

---

### Day 6 — Image Analysis (Stretch), History, and UI Polish
**Goal:** Add secondary features and improve presentation quality, without risking the core flow.

- **If ahead of schedule:** Implement `POST /api/analyze/image` (file upload handling, storing metadata in `media_uploads`, passing image/caption context into the existing claim extraction → credibility analysis → response generation pipeline).
- Implement `history/routes.py`: `GET /api/history`.
- Build `history.html` + `history.js` to list past analyses for logged-in users.
- Polish frontend styling (`styles.css`) for a clean, professional look — this matters for judging.
- Add clear loading indicators and user-friendly error messages for all failure cases (per `API_SPECIFICATION.md` Section 6).

**End-of-day checkpoint:** History view works; UI looks presentable; image analysis included if time allowed, otherwise clearly marked as future work in the demo narrative.

---

### Day 7 — Testing, Bug Fixes, and Demo Preparation
**Goal:** A stable, rehearsed, presentable submission.

- Run through the full flow multiple times with varied inputs (clear claims, ambiguous claims, invalid URLs, oversized files) to catch bugs.
- Fix any critical bugs found; freeze new feature work by midday if possible.
- Finalize `README.md` with accurate setup instructions.
- Prepare a short demo script covering: problem statement → live text analysis → live URL analysis → explanation walkthrough → response generation → (optional) history view.
- Prepare 3–5 pre-tested example claims to use live during judging (one for each credibility label, if possible) to avoid relying on unpredictable live AI output during the actual demo.
- Optional: prepare a short slide deck summarizing problem, solution, architecture, and demo flow.

**End-of-day checkpoint:** Submission-ready repository, working demo, rehearsed walkthrough.

---

## 3. Task Ownership Suggestion (For a 2–4 Person Team)

| Role | Primary Days | Focus |
|---|---|---|
| Backend Developer 1 | Days 1, 3, 4 | FastAPI setup, database, claim extraction, credibility analysis |
| Backend Developer 2 | Days 1, 2, 5 | Auth module, response generation, API wiring |
| Frontend Developer | Days 1, 5, 6 | Input forms, result display, history page, styling |
| Full Team | Day 7 | Testing, bug fixing, demo rehearsal |

For a solo or 2-person team, compress by combining backend roles and extending each day's buffer slightly, prioritizing Days 1, 3, 4, 5, and 7 as non-negotiable.

---

## 4. Risk Checkpoints

| Day | Checkpoint Question | If "No" — Action |
|---|---|---|
| Day 3 | Is claim extraction returning usable results? | Simplify the prompt; reduce input variety tested; do not proceed to Day 4 work until resolved |
| Day 4 | Is the credibility label + explanation reliably avoiding absolute true/false claims? | Adjust prompt wording immediately; this is a core product/judging requirement |
| Day 5 | Does the full end-to-end flow work from the frontend? | Treat as top priority over any Day 6 stretch goal |
| Day 6 | Is the core flow still stable after adding image analysis/history? | If unstable, revert/disable the new feature for the demo rather than risk the core flow |

---

## 5. Definition of Done (MVP)

The MVP is considered demo-ready when:
- A user can sign up and log in.
- A user can submit text or a URL and receive: extracted claim, credibility label, explanation, and three response drafts.
- Responses can be copied with one click.
- Completed analyses are saved and viewable in a history list.
- No auto-posting or external publishing occurs anywhere in the system.
- The application runs without crashing across at least 3 consecutive varied test submissions.
