# Product Requirements Document (PRD)

## Project Name: TrueNews
**AI-Assisted Misinformation Analysis & Evidence-Based Response Platform**

**Document Version:** 1.0
**Prepared For:** National-Level Hackathon Submission
**Team Type:** Beginner Developer Team
**Build Duration:** 7 Days

---

## 1. Executive Summary

TrueNews is an AI-assisted platform that helps users quickly analyze the credibility of online claims — shared via social media links, images, videos, or plain text — and generate evidence-based, ready-to-use responses.

Rather than declaring content "fake" or "real," TrueNews presents a transparent, evidence-backed credibility assessment along with clear reasoning, empowering users to make informed decisions and respond responsibly during fast-moving misinformation events such as breaking news, disasters, conflicts, and elections.

The MVP focuses on a simple, modular pipeline: **Input → Claim Extraction → Evidence-Based Analysis → Assessment + Explanation → Suggested Responses**, built using a beginner-friendly stack (FastAPI, SQLite, vanilla HTML/CSS/JS, and the Google Gemini API) so a small team can deliver a working, demoable product within 7 days.

---

## 2. Problem Statement

During high-velocity news cycles — breaking news, natural disasters, conflicts, elections, and viral social media threads — misinformation spreads faster than it can be verified. Most users:

- Do not have the time, tools, or expertise to verify a claim before sharing or reacting to it.
- Lack access to structured, trustworthy evidence at the moment they encounter a claim.
- Struggle to craft a calm, factual response under time pressure, especially in public or professional settings.

Existing fact-checking resources are often slow, fragmented across multiple sites, or require manual cross-referencing of multiple sources. There is no lightweight tool that helps an everyday user (or a journalist, researcher, or communications team) go from "I saw this claim" to "here is a credibility assessment and a response I can post" in minutes.

**TrueNews reduces the time and effort required to analyze a claim and prepare an evidence-based response**, without overstepping into declaring absolute truth.

---

## 3. Target Users

- **General social media users** who want to verify something before sharing or replying.
- **Journalists** needing a quick first-pass credibility check on viral claims.
- **Researchers** studying misinformation patterns and needing structured assessments.
- **Students** learning media literacy and critical evaluation of claims.
- **Fact-checking organizations** looking for a triage tool to prioritize claims worth deeper investigation.
- **Government communication teams** needing rapid, professional responses during crises.
- **Media monitoring teams** tracking narrative spread across platforms.

---

## 4. Goals & Objectives

| Goal | Objective |
|---|---|
| Reduce verification time | Deliver a credibility assessment and explanation within seconds of input submission |
| Avoid false certainty | Never declare content definitively "true" or "false" — always present an evidence-based, transparent assessment |
| Enable fast, responsible action | Auto-generate three tones of ready-to-use responses (Neutral, Professional, Short Social Reply) |
| Support multiple input types | Accept URLs, images, videos, and plain text as claim sources |
| Keep it explainable | Always show the reasoning ("why") behind an assessment, not just a label |
| Build for extensibility | Design a modular architecture so features (e.g., auto-posting, multi-language support) can be added post-hackathon |
| Ship a working MVP in 7 days | Prioritize a lean, demoable product over feature completeness |

---

## 5. User Personas

### Persona 1: Aditi — The Concerned Citizen
- 26 years old, active on X and Instagram.
- Sees a viral claim about a disaster and wants to know if it's credible before resharing.
- Needs: Fast, simple, no-login-friction way to check a claim and get a safe reply to post.

### Persona 2: Rajeev — The Journalist
- 34 years old, works at a regional news desk.
- Needs a first-pass credibility signal and supporting evidence links to decide whether a claim is worth a full investigation.
- Needs: Clear reasoning, source transparency, and a professional-tone response draft.

### Persona 3: Meera — The Student Researcher
- 21 years old, studying media literacy/journalism.
- Uses TrueNews to understand how claims are evaluated and to learn to spot misleading context.
- Needs: Clear explanations, educational transparency, ability to review past analyses.

### Persona 4: Government Communications Officer — Karan
- 40 years old, works in a public information office during crisis events.
- Needs to respond quickly and accurately to rumors without amplifying misinformation.
- Needs: Professional-tone responses, confidence in evidence basis, no auto-posting (manual confirmation required).

---

## 6. User Stories

1. As a user, I want to paste a social media URL so that I can get a credibility assessment of the claim in it.
2. As a user, I want to upload an image so that I can check if a claim shown in the image is supported by evidence.
3. As a user, I want to upload a video so that I can analyze a claim made in the video's content/caption.
4. As a user, I want to paste plain text so that I can quickly analyze a claim without needing a link.
5. As a user, I want the AI to clearly extract the main claim so that I know exactly what is being evaluated.
6. As a user, I want to see a credibility label (e.g., "Needs More Evidence") so that I can quickly gauge trustworthiness.
7. As a user, I want to see WHY the AI reached its assessment so that I can trust and verify the reasoning myself.
8. As a user, I want three different response drafts (Neutral, Professional, Short Social Reply) so that I can choose the tone appropriate to my context.
9. As a user, I want to copy a generated response with one click so that I can quickly use it elsewhere.
10. As a registered user, I want to view my past analyses so that I can track claims I've reviewed.
11. As a user, I want assurance that nothing is posted on my behalf automatically so that I retain full control over my public communication.

---

## 7. Functional Requirements

### FR1 — Input Handling
- FR1.1: System shall accept a URL (X/Twitter and other supported platforms).
- FR1.2: System shall accept an image upload (JPG, PNG).
- FR1.3: System shall accept a video upload (MP4, within a defined size limit).
- FR1.4: System shall accept plain text input.

### FR2 — Claim Extraction
- FR2.1: System shall use the AI model to extract a single, clear "main claim" from the submitted input.
- FR2.2: If no clear claim is detected, system shall inform the user rather than guessing.

### FR3 — Credibility Analysis
- FR3.1: System shall compare the extracted claim against available evidence (via search/context passed to the AI model).
- FR3.2: System shall classify the claim into one of the following labels:
  - Supported by Available Evidence
  - Needs More Evidence
  - Misleading Context
  - Unverified Claim
- FR3.3: System shall never present a label as "100% true" or "100% false."

### FR4 — Explanation
- FR4.1: System shall generate a clear, human-readable explanation of why the assessment was reached.
- FR4.2: Explanation shall reference the type of evidence considered (where available).

### FR5 — Response Generation
- FR5.1: System shall generate three response variants: Neutral, Professional, Short Social Reply.
- FR5.2: Each response shall be editable and copyable by the user.

### FR6 — User Account & History
- FR6.1: System shall support basic user authentication (signup/login).
- FR6.2: System shall store a history of each user's past analyses.

### FR7 — Manual Confirmation (Future-Ready, Not MVP)
- FR7.1: System shall never auto-post to any social platform without explicit user confirmation.

---

## 8. Non-Functional Requirements

| Category | Requirement |
|---|---|
| Performance | Analysis result should be returned within ~5–15 seconds per request |
| Usability | Simple, minimal UI understandable without onboarding |
| Reliability | Graceful error handling for failed AI calls or unsupported input |
| Scalability | Modular backend so components (input handlers, AI service) can scale independently later |
| Portability | Runs locally with minimal setup (SQLite, no external infra dependency) |
| Maintainability | Clear separation of frontend, backend, and AI logic layers |
| Privacy | No claim data or uploaded media shared with third parties beyond the AI provider call |
| Transparency | Every assessment must be accompanied by a visible explanation — no "black box" verdicts |

---

## 9. User Flow

1. User lands on TrueNews homepage.
2. User logs in / signs up (or continues as guest, if enabled for demo).
3. User selects input type: URL / Image / Video / Text.
4. User submits the claim source.
5. System shows a loading state ("Analyzing claim...").
6. Backend extracts the main claim via AI.
7. Backend runs credibility analysis against available evidence via AI.
8. System displays:
   - Extracted claim
   - Credibility label
   - Explanation ("why")
   - Three suggested responses (Neutral / Professional / Short Social Reply)
9. User copies the response of choice.
10. Analysis is saved to the user's history (if logged in).

```
[Start] → [Choose Input Type] → [Submit Claim] → [AI: Extract Claim]
   → [AI: Analyze Credibility] → [Display Label + Explanation]
   → [Display 3 Response Options] → [User Copies Response] → [Saved to History] → [End]
```

---

## 10. Feature List

### MVP (Core, Must-Have)
- Text input analysis
- URL input analysis (X/Twitter link)
- Image upload analysis
- Claim extraction
- Credibility assessment with 4 defined labels
- Explanation generation
- 3-tone response generation
- Copy-to-clipboard
- Basic authentication (signup/login)
- Analysis history (basic list view)

### Stretch (If Time Permits)
- Video upload analysis
- Support for additional platforms (Instagram, Facebook links)
- Downloadable/shareable report of an analysis
- Basic evidence source links display

### Future Scope (Post-Hackathon)
- Connect X account and post response after confirmation
- Multi-language support
- Browser extension for one-click analysis
- Team/organization dashboards
- Analytics on misinformation trends

---

## 11. System Architecture (High Level)

```
                ┌───────────────────────┐
                │      Frontend         │
                │  (HTML, CSS, JS)      │
                └──────────┬────────────┘
                           │ REST API (HTTPS/JSON)
                           ▼
                ┌───────────────────────┐
                │   FastAPI Backend      │
                │ ─────────────────────  │
                │  - Auth Module         │
                │  - Input Handler       │
                │    (URL/Image/Video/   │
                │     Text)              │
                │  - Claim Extraction    │
                │    Service             │
                │  - Credibility         │
                │    Analysis Service    │
                │  - Response Generator  │
                │  - History Service     │
                └──────┬─────────┬───────┘
                       │         │
             ┌─────────┘         └─────────┐
             ▼                             ▼
     ┌───────────────┐           ┌───────────────────┐
     │ SQLite Database│          │ Google Gemini API  │
     │ (Users,        │          │ (Claim extraction, │
     │  Analyses,     │          │  credibility        │
     │  Responses)    │          │  analysis,          │
     └───────────────┘           │  response generation)│
                                  └───────────────────┘
```

**Design Principle:** Each service (Input Handler, Claim Extraction, Credibility Analysis, Response Generator) is a separate, swappable module behind a clean function/API boundary — enabling future upgrades (e.g., adding a dedicated evidence-retrieval module) without rewriting the whole system.

---

## 12. Database Overview (SQLite)

### Table: `users`
| Column | Type | Notes |
|---|---|---|
| id | INTEGER (PK) | Auto-increment |
| name | TEXT | |
| email | TEXT (unique) | |
| password_hash | TEXT | Hashed, never stored in plain text |
| created_at | DATETIME | |

### Table: `analyses`
| Column | Type | Notes |
|---|---|---|
| id | INTEGER (PK) | Auto-increment |
| user_id | INTEGER (FK → users.id) | Nullable for guest use |
| input_type | TEXT | url / image / video / text |
| raw_input | TEXT | URL or extracted text reference |
| extracted_claim | TEXT | |
| credibility_label | TEXT | One of the 4 defined labels |
| explanation | TEXT | |
| created_at | DATETIME | |

### Table: `responses`
| Column | Type | Notes |
|---|---|---|
| id | INTEGER (PK) | Auto-increment |
| analysis_id | INTEGER (FK → analyses.id) | |
| tone | TEXT | neutral / professional / short_social |
| response_text | TEXT | |

### Table: `media_uploads` (for images/videos)
| Column | Type | Notes |
|---|---|---|
| id | INTEGER (PK) | Auto-increment |
| analysis_id | INTEGER (FK → analyses.id) | |
| file_path | TEXT | Local storage path |
| file_type | TEXT | image / video |

---

## 13. API Requirements (High Level Endpoints)

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/auth/signup` | POST | Register a new user |
| `/api/auth/login` | POST | Authenticate user, return session/token |
| `/api/analyze/text` | POST | Submit plain text for analysis |
| `/api/analyze/url` | POST | Submit a social media URL for analysis |
| `/api/analyze/image` | POST | Submit an image file for analysis |
| `/api/analyze/video` | POST | Submit a video file for analysis (stretch) |
| `/api/responses/{analysis_id}` | GET | Retrieve generated responses for an analysis |
| `/api/history` | GET | Retrieve logged-in user's past analyses |
| `/api/analysis/{id}` | GET | Retrieve a single analysis's full detail |

**Response Format (example — for illustration, not code):**
An analysis response should include: extracted claim, credibility label, explanation text, and an array of the three generated responses with their tone labels.

---

## 14. Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript (vanilla) |
| Backend | Python, FastAPI |
| Database | SQLite |
| AI/Reasoning | Google Gemini API |
| Auth | FastAPI session/JWT-based basic auth |
| Version Control | GitHub |
| IDE | Visual Studio Code |

**Note:** No blockchain, no custom-trained ML models, no distributed systems — all reasoning is delegated to the Gemini API to keep the MVP achievable by a beginner team in 7 days.

---

## 15. Security & Privacy Considerations

- **Authentication:** Passwords hashed (e.g., bcrypt) before storage; never stored or logged in plain text.
- **API Key Management:** Gemini API key stored server-side only (environment variable/.env file), never exposed to frontend or committed to version control.
- **No Auto-Posting:** The system never publishes content to any social platform without explicit, per-instance user confirmation. This applies even in the future "connect X account" scope.
- **Data Minimization:** Only the data necessary for analysis (claim text, uploaded media) is processed; uploaded media is stored only as long as needed for the demo/MVP scope.
- **Input Validation:** All user inputs (URLs, file uploads) validated for type/size before processing to reduce injection or abuse risk.
- **Transport Security:** All client-server communication over HTTPS in any deployed environment.
- **Transparency by Design:** The system is architected so that no assessment is presented without its accompanying explanation, reducing risk of user over-trust in an opaque "verdict."

---

## 16. MVP Scope (7-Day Beginner Team Plan)

**Included in MVP:**
- Text and URL input analysis (image analysis if time allows on Day 5–6)
- Claim extraction via Gemini API
- Credibility labeling (4 fixed categories) via Gemini API
- Explanation generation
- 3-tone response generation
- Copy-to-clipboard functionality
- Basic signup/login
- Basic history view (list of past analyses)

**Explicitly Out of MVP Scope:**
- Video analysis (stretch goal only)
- Auto-posting to X or any platform
- Multi-language support
- Browser extension
- Advanced analytics/dashboards
- Any custom-trained AI/ML model

---

## 17. Future Scope

- Connect user's X (Twitter) account via OAuth and allow posting a reviewed response after explicit user confirmation.
- Support additional platforms (Instagram, Facebook, YouTube links).
- Add a browser extension for one-click claim analysis while browsing.
- Add multi-language claim analysis and response generation.
- Add organizational/team dashboards for fact-checking teams and government communication units.
- Add a lightweight evidence-source citation panel showing links considered during analysis.
- Add analytics on misinformation trend patterns over time.

---

## 18. Risks & Limitations

| Risk/Limitation | Mitigation |
|---|---|
| AI model may produce an incorrect or biased assessment | Always present assessments as evidence-based, not absolute; always show reasoning; label as "Unverified" or "Needs More Evidence" when uncertain |
| Limited access to real-time evidence sources | Clearly communicate to users that assessments are based on available evidence at analysis time, not exhaustive fact-checking |
| Beginner team + 7-day timeline | Strictly scoped MVP; stretch features clearly separated from must-haves |
| Video/image analysis complexity | Treated as stretch goals; text/URL prioritized for core demo |
| API rate limits/costs (Gemini API) | Cache repeated identical requests where possible; keep demo usage within reasonable limits |
| Risk of users over-trusting AI output | UI language and explanations designed to reinforce that this is an aid to judgment, not a final verdict |
| Social media scraping/URL access restrictions | Support a defined, testable subset of platforms/URL formats for the MVP demo |

---

## 19. Success Metrics

- **Functional completeness:** All MVP features (input → claim extraction → credibility label → explanation → 3 responses) working end-to-end in the demo.
- **Response time:** Average analysis turnaround under ~15 seconds.
- **Judging criteria alignment:** Clear demonstration of transparency (explanation shown for every assessment) and responsible AI design (no absolute truth claims, no auto-posting).
- **Usability:** A first-time user can complete a full analysis flow without guidance within 2 minutes.
- **Reliability:** No crashes during a live demo across at least 3 consecutive test submissions of different input types.

---

## 20. Development Roadmap (7-Day Plan)

| Day | Focus |
|---|---|
| Day 1 | Project setup: repo structure, FastAPI skeleton, SQLite schema, basic frontend scaffold |
| Day 2 | Authentication (signup/login), basic frontend forms for text/URL input |
| Day 3 | Integrate Gemini API for claim extraction; test with sample text/URL inputs |
| Day 4 | Build credibility analysis logic (prompting for 4-label classification + explanation) |
| Day 5 | Build 3-tone response generation; connect end-to-end flow (input → result display) |
| Day 6 | Add image upload analysis (stretch); build history view; UI polish |
| Day 7 | Testing, bug fixes, demo script preparation, README, final deployment/packaging |

---

## 21. Folder Structure Recommendation

```
truenews/
├── backend/
│   ├── main.py                     # FastAPI app entrypoint
│   ├── auth/
│   │   ├── routes.py
│   │   └── utils.py
│   ├── analysis/
│   │   ├── routes.py
│   │   ├── claim_extraction.py
│   │   ├── credibility_analysis.py
│   │   └── response_generator.py
│   ├── history/
│   │   └── routes.py
│   ├── models/
│   │   └── db_models.py
│   ├── database/
│   │   ├── db.py
│   │   └── truenews.db
│   ├── services/
│   │   └── gemini_client.py
│   ├── uploads/                    # Stored images/videos
│   ├── config.py
│   └── requirements.txt
│
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── dashboard.html
│   ├── history.html
│   ├── css/
│   │   └── styles.css
│   └── js/
│       ├── api.js
│       ├── analyze.js
│       └── auth.js
│
├── docs/
│   └── PRD.md
│
├── .env.example
├── .gitignore
└── README.md
```

---

## 22. Deliverables

1. **PRD.md** — this document.
2. **Working MVP application** (frontend + backend + database) deployed or runnable locally.
3. **GitHub repository** with clear commit history and README (setup instructions, tech stack, features).
4. **Demo script/walkthrough** covering: text analysis, URL analysis, credibility explanation, and response generation.
5. **Sample test cases** (a few example claims used to demonstrate all 4 credibility labels).
6. **Architecture diagram** (as included in this PRD, Section 11).
7. **Presentation deck** (optional but recommended for hackathon judging).

---

*End of Document*
