# HireTrack AI — System Architecture

## 1. High-Level Architecture

HireTrack AI follows a clean, local-first client-server architecture:

```
┌──────────────────────────────┐
│   Frontend (React + Vite)    │
│   TypeScript SPA             │
└──────────────┬───────────────┘
               │ HTTP / JSON (REST)
               ▼
┌──────────────────────────────┐
│   Backend (FastAPI / Python) │
│  ┌────────────────────────┐  │
│  │  API Routers & Schemas │  │
│  └───────────┬────────────┘  │
│              ▼               │
│  ┌────────────────────────┐  │
│  │  Deterministic Matcher │  │  (M1: Primary engine)
│  └───────────┬────────────┘  │
│              │               │
│  ┌───────────▼────────────┐  │
│  │  Gemini AI Adapter     │  │  (M3: Optional / additive)
│  └───────────┬────────────┘  │
└──────────────┼───────────────┘
               │
               ▼
┌──────────────────────────────┐
│   SQLite Database            │
│   (Local persistent store)   │
└──────────────────────────────┘
```

---

## 2. Technology Stack & Justification

| Layer | Choice | Justification |
|---|---|---|
| **Backend API** | **Python + FastAPI** | Fast development, automatic OpenAPI docs, strict request/response validation via Pydantic, and native ecosystem support for NLP/LLM SDKs (`google-genai`). |
| **Database** | **SQLite** | Zero-configuration, serverless, single-file local persistence ideal for a privacy-first single-user MVP; easy to back up and migrate. |
| **Frontend** | **React + TypeScript + Vite** | Fast HMR and build times via Vite, strong type safety with TypeScript aligned to FastAPI schemas, and component modularity for dashboards and gap visualizations. |
| **Matching (M1)** | **Deterministic Python Engine** | Transparent, zero-cost, offline-capable, sub-50ms execution, and 100% reproducible—critical for establishing a trustworthy baseline before adding LLM complexity. |
| **AI Layer (M3)** | **Google Gemini** | Strong structured-output extraction and reasoning for unstructured job descriptions, semantic skill equivalence, and personalized learning plans. |

---

## 3. Core Components

### 3.1 Deterministic Skill Matching Engine (M1)
1. **Skill Normalization:**
   - Canonicalizes raw skill strings (lowercasing, trimming, punctuation stripping).
   - Maps aliases via a curated dictionary (e.g., `ts` -> `typescript`, `node.js` -> `nodejs`, `postgres` -> `postgresql`).
2. **Skill Extraction:**
   - Tokenizes/scans job descriptions against the known skill taxonomy using boundary-aware matching to avoid false positives (e.g., matching `C` or `Go` safely).
3. **Weighted Scoring:**
   - Required skills carry higher weight (e.g., `2.0`) than preferred/nice-to-have skills (e.g., `1.0`).
   - Score = `(earned_weight / total_weight) * 100`, rounded to an integer `0–100`.
   - Outputs: `score`, `matched_skills`, `missing_required`, `missing_preferred`.
4. **Cross-Opportunity Gap Aggregation:**
   - Aggregates `missing_required` and `missing_preferred` across active/target opportunities.
   - Ranks gaps by weighted impact (`required_count * 2 + preferred_count`) so candidates know which skills unlock the most opportunities.

### 3.2 Phased Gemini Integration (M3)
- **Provider Abstraction:** An `AIAdvisor` / `GeminiService` interface sits behind a feature/availability check (`GEMINI_API_KEY` present).
- **Graceful Degradation:** If no API key is configured or an API call fails, the system falls back cleanly to deterministic matching without breaking core workflows.
- **Capabilities Added in M3:**
  - Unstructured resume & JD parsing into normalized skill lists.
  - Semantic similarity hints (e.g., recognizing transferable frameworks).
  - Actionable 2-week / 4-week study and project recommendations for top skill gaps.

---

## 4. Data Model (SQLite)

Planned core tables:

- **`candidate_profiles`**: `id`, `name`, `target_role`, `experience_years`, `resume_text`, `updated_at`
- **`candidate_skills`**: `id`, `profile_id`, `skill_name` (normalized), `proficiency` (`beginner` | `intermediate` | `advanced`)
- **`opportunities`**: `id`, `title`, `company`, `url`, `description`, `status` (`saved` | `applied` | `interviewing` | `offer` | `rejected`), `created_at`, `updated_at`
- **`opportunity_skills`**: `id`, `opportunity_id`, `skill_name` (normalized), `requirement_type` (`required` | `preferred`)
- **`match_snapshots`**: `id`, `opportunity_id`, `score`, `matched_json`, `missing_required_json`, `missing_preferred_json`, `engine_version`, `computed_at`

---

## 5. Planned API Surface

- `GET /health` — Service health & feature flags (e.g., `gemini_enabled`).
- `GET /api/profile`, `PUT /api/profile` — Read/update candidate profile and skills.
- `GET /api/opportunities`, `POST /api/opportunities` — List/filter or create opportunity (auto-extracts skills if not explicitly provided).
- `GET /api/opportunities/{id}`, `PATCH /api/opportunities/{id}`, `DELETE /api/opportunities/{id}` — Inspect, update status/details, or remove opportunity.
- `POST /api/opportunities/{id}/match` — Recompute deterministic match breakdown.
- `GET /api/gaps` — Aggregated, prioritized skill gaps across saved/active opportunities.
- `POST /api/ai/analyze` *(M3)* — Optional Gemini-powered semantic analysis and roadmap generation.

---

## 6. Security & Privacy Architecture

- **Environment Isolation:** `GEMINI_API_KEY` and any configuration secrets are loaded via environment variables on the backend only. Never prefixed with `VITE_` and never sent to the browser.
- **SQL Safety:** All database operations use parameterized queries / SQLAlchemy bindings.
- **Validation:** FastAPI + Pydantic enforce strict schema types, string length bounds, and enum values.
- **CORS:** Configured to allow only local development origins (`http://localhost:5173`, `http://127.0.0.1:5173`).
- **PII Minimization:** Before sending text to Gemini in M3, strip or omit personal contact fields (email, phone, street address) from prompts.
