# TrueNews — Database Schema

**Database Engine:** SQLite
**Version:** 1.0
**Related Documents:** `ARCHITECTURE.md`, `API_SPECIFICATION.md`

---

## 1. Overview

TrueNews uses a single SQLite database file (`truenews.db`) for the MVP. The schema is intentionally simple — four tables — to match a beginner-friendly, 7-day build. It is designed so that migrating to a more scalable engine (e.g., PostgreSQL) later requires no structural redesign, only a connection-layer change.

**Tables:**
1. `users`
2. `analyses`
3. `responses`
4. `media_uploads`

---

## 2. Entity Relationship Overview

```
users (1) ────< (many) analyses
analyses (1) ────< (many) responses
analyses (1) ────< (many) media_uploads
```

- One user can have many analyses.
- One analysis produces exactly three responses (Neutral, Professional, Short Social Reply) — modeled as multiple rows for flexibility.
- One analysis can have zero or more associated media uploads (image/video), zero for text/URL-only analyses.
- Guest (unauthenticated) analyses are supported by allowing `user_id` to be nullable.

---

## 3. Table: `users`

Stores registered user accounts.

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | Unique user identifier |
| `name` | TEXT | NOT NULL | Display name |
| `email` | TEXT | NOT NULL, UNIQUE | Login email |
| `password_hash` | TEXT | NOT NULL | Hashed password (never plain text) |
| `created_at` | DATETIME | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Account creation timestamp |

**Indexes:**
- Unique index on `email` (enforced via `UNIQUE` constraint).

---

## 4. Table: `analyses`

Stores each submitted claim and its analysis result.

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | Unique analysis identifier |
| `user_id` | INTEGER | FOREIGN KEY → `users(id)`, NULLABLE | Null for guest/unauthenticated analyses |
| `input_type` | TEXT | NOT NULL, CHECK (`input_type` IN ('url','image','video','text')) | Type of submitted input |
| `raw_input` | TEXT | NOT NULL | Original URL or raw text submitted (for images/videos, a reference/caption, not binary data) |
| `extracted_claim` | TEXT | NULLABLE | Main claim extracted by AI (nullable if extraction failed) |
| `credibility_label` | TEXT | NULLABLE, CHECK (`credibility_label` IN ('Supported by Available Evidence','Needs More Evidence','Misleading Context','Unverified Claim')) | Assessment result |
| `explanation` | TEXT | NULLABLE | Human-readable reasoning behind the label |
| `status` | TEXT | NOT NULL, DEFAULT 'pending', CHECK (`status` IN ('pending','completed','failed')) | Processing state of the analysis |
| `created_at` | DATETIME | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Submission timestamp |

**Indexes:**
- Index on `user_id` (for fast history lookups).
- Index on `created_at` (for sorting history).

---

## 5. Table: `responses`

Stores the AI-generated response drafts tied to an analysis.

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | Unique response identifier |
| `analysis_id` | INTEGER | NOT NULL, FOREIGN KEY → `analyses(id)` | Parent analysis |
| `tone` | TEXT | NOT NULL, CHECK (`tone` IN ('neutral','professional','short_social')) | Response tone/style |
| `response_text` | TEXT | NOT NULL | The generated response content |
| `created_at` | DATETIME | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Generation timestamp |

**Indexes:**
- Index on `analysis_id` (for fetching all responses of an analysis).

**Note:** Each completed analysis should have exactly three rows in this table (one per tone). This is enforced at the application layer, not the database layer, for MVP simplicity.

---

## 6. Table: `media_uploads`

Stores metadata for uploaded images/videos associated with an analysis. Binary files are stored on local disk (path referenced here), not in the database.

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | Unique upload identifier |
| `analysis_id` | INTEGER | NOT NULL, FOREIGN KEY → `analyses(id)` | Parent analysis |
| `file_path` | TEXT | NOT NULL | Local storage path to the uploaded file |
| `file_type` | TEXT | NOT NULL, CHECK (`file_type` IN ('image','video')) | Type of media |
| `original_filename` | TEXT | NULLABLE | Original filename as uploaded by the user |
| `uploaded_at` | DATETIME | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Upload timestamp |

**Indexes:**
- Index on `analysis_id`.

---

## 7. Sample Schema Reference (Descriptive, Not Executable Code)

For implementation reference, the tables translate conceptually to standard SQL `CREATE TABLE` statements with:
- `INTEGER PRIMARY KEY AUTOINCREMENT` for all `id` columns.
- `FOREIGN KEY (...) REFERENCES ...` clauses for all relationships listed above.
- `CHECK` constraints for all enumerated fields (`input_type`, `credibility_label`, `status`, `tone`, `file_type`) to keep data consistent even before backend-level validation runs.

(Actual SQL/ORM code is intentionally not included here per current documentation-only scope.)

---

## 8. Data Retention Notes

- Uploaded media (`media_uploads.file_path` targets) should be periodically cleaned up for the hackathon demo environment to avoid disk bloat — not required for MVP functionality but recommended as a housekeeping script.
- No table stores plaintext passwords, API keys, or third-party account credentials.
- Guest analyses (`user_id IS NULL`) remain in the `analyses` table but are not retrievable via any authenticated `/api/history` call — this is enforced at the API layer (see `API_SPECIFICATION.md`).

---

## 9. Future Schema Extensions (Not in MVP)

| Feature | Anticipated Schema Addition |
|---|---|
| X account connection & posting | New `social_connections` table (`user_id`, `platform`, `oauth_token`, `connected_at`) and a `published_posts` table linking `response_id` → external post ID |
| Evidence source citations | New `evidence_sources` table linking `analysis_id` → source URL/title/snippet |
| Multi-language support | New `language` column on `analyses` |
| Analytics | Materialized/aggregated views or a separate `analytics_snapshots` table — no changes needed to core tables |

These are documented here for planning purposes only; they are explicitly out of MVP scope per `PRD.md`.
