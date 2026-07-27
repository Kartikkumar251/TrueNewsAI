# TrueNews

**AI-Assisted Misinformation Analysis & Evidence-Based Response Platform**

TrueNews helps users quickly evaluate the credibility of online claims — shared via social media links, images, videos, or plain text — and generates ready-to-use, evidence-based responses in three tones: Neutral, Professional, and Short Social Reply.

TrueNews does **not** declare content "true" or "false." It analyzes the claim against available evidence and presents a transparent, explainable credibility assessment so users can make their own informed decision.

---

## Table of Contents

- [Why TrueNews](#why-truenews)
- [Core Features](#core-features)
- [Tech Stack](#tech-stack)
- [Project Documentation](#project-documentation)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [MVP Scope](#mvp-scope)
- [Future Scope](#future-scope)
- [Team Notes](#team-notes)
- [License](#license)

---

## Why TrueNews

During breaking news, disasters, conflicts, elections, and viral social media discussions, misinformation spreads faster than it can be verified. Most people don't have the time or tools to check a claim before sharing or replying to it.

TrueNews reduces that gap — turning "I saw this claim, is it true?" into a clear, evidence-based assessment and a ready-to-use response in under a minute.

---

## Core Features

- Paste a URL (X/Twitter and other supported platforms), upload an image, upload a video, or paste plain text.
- AI extracts the **main claim** from the input.
- AI compares the claim against available evidence and assigns a credibility label:
  - `Supported by Available Evidence`
  - `Needs More Evidence`
  - `Misleading Context`
  - `Unverified Claim`
- AI explains **why** it reached that assessment.
- AI generates **three response drafts**: Neutral, Professional, Short Social Reply.
- One-click copy of any generated response.
- User accounts with a history of past analyses.
- **No auto-posting** — nothing is ever published on a user's behalf without explicit confirmation (future scope only).

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python (FastAPI) |
| Database | SQLite |
| AI | Google Gemini API |
| Version Control | GitHub |
| IDE | Visual Studio Code |

---

## Project Documentation

This repository includes the following documents alongside this README:

| Document | Purpose |
|---|---|
| [`PRD.md`](./PRD.md) | Full product requirements, personas, user stories, success metrics |
| [`ARCHITECTURE.md`](./ARCHITECTURE.md) | High-level system architecture, modules, and data flow |
| [`DATABASE_SCHEMA.md`](./DATABASE_SCHEMA.md) | SQLite table definitions, relationships, and field details |
| [`API_SPECIFICATION.md`](./API_SPECIFICATION.md) | REST API endpoints, request/response formats, error codes |
| [`PROJECT_FOLDER_STRUCTURE.md`](./PROJECT_FOLDER_STRUCTURE.md) | Recommended repository layout and module boundaries |
| [`DEVELOPMENT_ROADMAP.md`](./DEVELOPMENT_ROADMAP.md) | Day-by-day 7-day build plan for a beginner team |

Read `PRD.md` first for full context before diving into implementation details.

---

## Getting Started

> This section describes the intended setup process. No source code has been generated yet — this is documentation-first, to be implemented following the roadmap.

### Prerequisites
- Python 3.10+
- pip / virtualenv
- A modern web browser
- A Google Gemini API key
- Git

### Planned Setup Steps
1. Clone the repository.
2. Create and activate a Python virtual environment for the backend.
3. Install backend dependencies from `backend/requirements.txt`.
4. Copy `.env.example` to `.env` and add your Gemini API key and any other secrets.
5. Initialize the SQLite database (schema defined in `DATABASE_SCHEMA.md`).
6. Run the FastAPI backend server.
7. Open the frontend (`frontend/index.html`) in a browser, or serve it via a simple static server pointing at the backend API base URL.

Detailed step-by-step commands will be added once implementation begins.

---

## Environment Variables

| Variable | Description |
|---|---|
| `GEMINI_API_KEY` | API key for Google Gemini, used server-side only |
| `DATABASE_URL` | Path/connection string to the SQLite database file |
| `SECRET_KEY` | Secret key used for session/JWT signing |
| `UPLOAD_DIR` | Local directory path for storing uploaded images/videos |

Secrets must never be committed to version control. Use `.env` (git-ignored) and provide a checked-in `.env.example` with placeholder values.

---

## Project Structure

See [`PROJECT_FOLDER_STRUCTURE.md`](./PROJECT_FOLDER_STRUCTURE.md) for the full recommended layout. At a glance:

```
truenews/
├── backend/       # FastAPI app, auth, analysis services, database
├── frontend/       # HTML/CSS/JS client
├── docs/          # PRD and supporting documentation
├── .env.example
├── .gitignore
└── README.md
```

---

## How It Works

1. User submits a claim (URL, image, video, or text).
2. Backend sends the input to the AI service for **claim extraction**.
3. Backend sends the extracted claim to the AI service for **credibility analysis** against available evidence.
4. Backend receives a credibility label + explanation, and generates **three response variants**.
5. Result is displayed to the user and saved to their analysis history.

See `ARCHITECTURE.md` for the full data flow diagram.

---

## MVP Scope

The 7-day MVP focuses on: text and URL analysis, claim extraction, credibility labeling, explanation generation, 3-tone response generation, copy-to-clipboard, basic auth, and history view. Image analysis is a stretch goal; video analysis, multi-platform support, and auto-posting are explicitly out of scope for the MVP. Full details in `PRD.md` (Section 16) and `DEVELOPMENT_ROADMAP.md`.

---

## Future Scope

- Connect a user's X account and post a reviewed response after explicit confirmation.
- Support for additional platforms (Instagram, Facebook, YouTube).
- Browser extension for one-click analysis.
- Multi-language support.
- Organization/team dashboards for fact-checking and government communication teams.

---

## Team Notes

This project is being built by a beginner developer team within a 7-day hackathon window. Priorities:
- Keep modules small and independently testable.
- Prefer simple, well-understood tools over cutting-edge ones.
- Reasoning/AI logic is delegated entirely to the Gemini API — no custom model training.
- Document decisions as you go so judges can follow the architecture easily during evaluation.

---

## License

To be determined by the team (e.g., MIT License recommended for hackathon submissions).
