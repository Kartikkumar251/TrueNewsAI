# TrueNews — API Specification

**Base URL (local dev):** `http://localhost:8000/api`
**Format:** JSON over HTTPS/HTTP
**Auth Scheme:** Bearer token (JWT) or session cookie, issued at login
**Version:** 1.0
**Related Documents:** `ARCHITECTURE.md`, `DATABASE_SCHEMA.md`

---

## 1. Conventions

- All request/response bodies are JSON, except file uploads which use `multipart/form-data`.
- All authenticated endpoints require an `Authorization: Bearer <token>` header (or equivalent session mechanism).
- All timestamps are ISO 8601 UTC strings.
- Standard HTTP status codes are used: `200 OK`, `201 Created`, `400 Bad Request`, `401 Unauthorized`, `404 Not Found`, `422 Unprocessable Entity`, `500 Internal Server Error`.
- Error responses follow a consistent shape:

```
{
  "error": {
    "code": "string",
    "message": "human-readable description"
  }
}
```

---

## 2. Authentication Endpoints

### 2.1 `POST /api/auth/signup`
Registers a new user.

**Request Body:**
```
{
  "name": "string",
  "email": "string",
  "password": "string"
}
```

**Response `201 Created`:**
```
{
  "id": 1,
  "name": "string",
  "email": "string",
  "created_at": "2026-07-27T10:00:00Z"
}
```

**Errors:**
- `400` — Missing/invalid fields.
- `409` — Email already registered.

---

### 2.2 `POST /api/auth/login`
Authenticates an existing user and returns a session token.

**Request Body:**
```
{
  "email": "string",
  "password": "string"
}
```

**Response `200 OK`:**
```
{
  "token": "jwt-token-string",
  "user": {
    "id": 1,
    "name": "string",
    "email": "string"
  }
}
```

**Errors:**
- `401` — Invalid email or password.

---

### 2.3 `POST /api/auth/logout` *(optional for MVP)*
Invalidates the current session/token.

**Response `200 OK`:**
```
{ "message": "Logged out successfully" }
```

---

## 3. Analysis Endpoints

All analysis endpoints accept an optional authenticated user (via Bearer token). If unauthenticated, the analysis is processed as a guest request and **not** saved to any retrievable history.

### 3.1 `POST /api/analyze/text`
Submits plain text for claim analysis.

**Request Body:**
```
{
  "text": "string"
}
```

**Response `200 OK`:**
```
{
  "analysis_id": 101,
  "input_type": "text",
  "extracted_claim": "string",
  "credibility_label": "Needs More Evidence",
  "explanation": "string",
  "responses": {
    "neutral": "string",
    "professional": "string",
    "short_social": "string"
  },
  "created_at": "2026-07-27T10:05:00Z"
}
```

**Errors:**
- `400` — Empty or missing text.
- `422` — Text too short/long to process meaningfully.
- `500` — AI service failure (see Section 6).

---

### 3.2 `POST /api/analyze/url`
Submits a social media URL (e.g., X/Twitter post link) for analysis.

**Request Body:**
```
{
  "url": "string"
}
```

**Response `200 OK`:** Same shape as `POST /api/analyze/text`, with `"input_type": "url"`.

**Errors:**
- `400` — Invalid or unsupported URL format.
- `422` — Unable to extract content from the given URL.
- `500` — AI service failure.

---

### 3.3 `POST /api/analyze/image`
Submits an image file for analysis. Uses `multipart/form-data`.

**Form Fields:**
| Field | Type | Notes |
|---|---|---|
| `file` | file (jpg/png) | Max size: e.g., 5 MB (configurable) |
| `caption` | string (optional) | Any accompanying text/claim context |

**Response `200 OK`:** Same shape as `POST /api/analyze/text`, with `"input_type": "image"`, plus:
```
{
  "media": {
    "file_type": "image",
    "original_filename": "string"
  }
}
```

**Errors:**
- `400` — Missing file or unsupported file type.
- `413` — File too large.
- `422` — No claim detectable in the image/caption.
- `500` — AI service failure.

---

### 3.4 `POST /api/analyze/video` *(stretch goal)*
Submits a video file for analysis. Uses `multipart/form-data`.

**Form Fields:**
| Field | Type | Notes |
|---|---|---|
| `file` | file (mp4) | Max size/duration limit (configurable) |
| `caption` | string (optional) | Any accompanying text/claim context |

**Response `200 OK`:** Same shape as image analysis, with `"input_type": "video"`.

**Errors:** Same categories as image analysis.

---

## 4. Response Retrieval Endpoints

### 4.1 `GET /api/analysis/{analysis_id}`
Retrieves the full detail of a single analysis (claim, label, explanation, responses, media metadata).

**Response `200 OK`:** Same shape as the analyze endpoints' response body.

**Errors:**
- `404` — Analysis not found.
- `403` — Analysis belongs to another user (if authenticated access control applies).

---

### 4.2 `GET /api/responses/{analysis_id}`
Retrieves only the three generated responses for a given analysis (lighter-weight than the full analysis fetch).

**Response `200 OK`:**
```
{
  "analysis_id": 101,
  "responses": {
    "neutral": "string",
    "professional": "string",
    "short_social": "string"
  }
}
```

**Errors:**
- `404` — Analysis not found or no responses generated.

---

## 5. History Endpoint

### 5.1 `GET /api/history`
Retrieves the authenticated user's past analyses, most recent first. **Requires authentication.**

**Query Parameters:**
| Param | Type | Default | Notes |
|---|---|---|---|
| `limit` | integer | 20 | Max records to return |
| `offset` | integer | 0 | Pagination offset |

**Response `200 OK`:**
```
{
  "count": 5,
  "results": [
    {
      "analysis_id": 101,
      "input_type": "text",
      "extracted_claim": "string",
      "credibility_label": "Needs More Evidence",
      "created_at": "2026-07-27T10:05:00Z"
    }
  ]
}
```

**Errors:**
- `401` — Not authenticated.

---

## 6. AI Service Failure Handling (Applies to All `/analyze/*` Endpoints)

If the Gemini API call fails, times out, or returns an unusable result at any stage (claim extraction, credibility analysis, or response generation), the API responds with:

**Response `500 Internal Server Error`:**
```
{
  "error": {
    "code": "AI_SERVICE_UNAVAILABLE",
    "message": "Analysis could not be completed right now. Please try again shortly."
  }
}
```

If claim extraction succeeds but returns no identifiable claim, this is **not** treated as an error — it is a valid outcome:

**Response `200 OK`:**
```
{
  "analysis_id": 102,
  "input_type": "text",
  "extracted_claim": null,
  "credibility_label": null,
  "explanation": "No clear factual claim could be identified in the submitted input.",
  "responses": null,
  "created_at": "2026-07-27T10:10:00Z"
}
```

---

## 7. Future Endpoint (Documented for Planning Only — Not in MVP)

### `POST /api/publish` *(Future Scope)*
Would allow a user to publish a chosen response to their connected X account, **only after explicit per-request confirmation**.

**Conceptual Request Body:**
```
{
  "response_id": 501,
  "confirmed": true
}
```

This endpoint is explicitly **not implemented in the MVP** and is documented here only to preserve the architecture's extension point, consistent with `PRD.md` (Section 17 — Future Scope) and `ARCHITECTURE.md` (Section 5).

---

## 8. Rate Limiting & Abuse Prevention (Recommended, Lightweight)

- Basic per-IP or per-user request throttling on `/api/analyze/*` endpoints to avoid excessive Gemini API usage during the demo.
- File size/type validation performed before any AI call to avoid wasted processing.
- Not required to be sophisticated for MVP — a simple in-memory counter or FastAPI middleware is sufficient.
