# HireTrack AI — Product Requirements Document (PRD)

## 1. Overview
**HireTrack AI** is a career intelligence and application-tracking platform built to help early-career candidates identify suitable job opportunities, understand their exact skill gaps, and prioritize career development actions.

The platform starts with a **deterministic skill-matching engine** for transparent, reproducible scoring and later introduces **Google Gemini** for semantic skill bridging, unstructured text extraction, and personalized development coaching.

---

## 2. User Problem & Target Audience

### Target Audience
- **Early-career candidates (0–2 years of experience):**
  - Final-year university students and recent graduates.
  - Bootcamp graduates and self-taught developers.
  - Career switchers entering technical or adjacent roles.

### Core User Problems
1. **Opportunity Overload & Poor Fit Signal:** Job boards return hundreds of listings with inflated or inconsistent titles ("Junior", "Associate", "Entry-Level"), making it hard to tell which roles are genuinely realistic.
2. **Opaque Skill Gaps:** Candidates get rejected or ghosted without knowing *which* missing skills mattered most (must-have core skills vs. nice-to-have tools).
3. **Unprioritized Learning:** Without a structured ranking of high-leverage gaps across target roles, candidates waste time learning low-impact technologies instead of closing the highest-ROI gaps.
4. **Fragmented Tracking:** Candidates juggle spreadsheets, bookmarks, and notes with no link between saved applications and skill readiness.

---

## 3. Existing Alternatives & Limitations

| Alternative | What It Does | Why It Falls Short for Early-Career Candidates |
|---|---|---|
| **Job Boards (LinkedIn, Indeed, Wellfound)** | Keyword search & broad recommendations | Optimizes for clicks/volume; poor distinction between required vs. preferred skills; no personalized gap prioritization. |
| **Manual Spreadsheets / Notion** | Tracks application statuses | Static; no automated skill extraction, fit scoring, or cross-role gap aggregation. |
| **ATS Keyword Checkers** | Scores a single resume against one job description | Shallow exact-keyword matching; doesn't aggregate gaps across multiple target opportunities to guide learning. |
| **General AI Chatbots** | Ad-hoc resume/JD comparison | Ephemeral, non-deterministic, lacks persistent opportunity tracking, and provides inconsistent scoring criteria. |

---

## 4. Success Metrics

### Product & User Metrics
- **Match Transparency:** 100% of match scores include an itemized breakdown (matched skills, missing required skills, missing preferred skills).
- **Gap Actionability:** Candidates can view a ranked list of top missing skills across their saved/target opportunities within 1 click.
- **Triage Speed:** Reduce time to evaluate fit and log an opportunity to under 60 seconds.
- **Tracking Adoption:** Users maintain end-to-end status (`saved`, `applied`, `interviewing`, `offer`, `rejected`) linked to match snapshots.

### Technical & Quality Metrics
- **Deterministic Baseline Performance:** Skill matching and gap calculation complete in < 50 ms per opportunity locally.
- **Reproducibility:** Identical candidate profile + opportunity inputs produce identical scores in deterministic mode.
- **Test Coverage:** Core matching engine and API endpoints covered by automated `pytest` suites; frontend type-safe (`tsc`) and build-verified (`vite build`).

---

## 5. Functional Requirements

### Phase 1: Deterministic Core (M1–M2)
- **FR-1 Candidate Profile & Skills:** Create/edit candidate profile with explicit skills, proficiency levels, and target role preferences.
- **FR-2 Opportunity Management:** Create, list, filter, update, and delete job opportunities (title, company, URL, description, status, required/preferred skills).
- **FR-3 Deterministic Skill Extraction & Normalization:** Normalize skill names via an alias dictionary (e.g., `reactjs` -> `react`, `py` -> `python`) and extract known skills from job descriptions.
- **FR-4 Deterministic Match Scoring:** Compute an explainable 0–100 fit score weighting required skills higher than preferred skills, returning matched and missing skills.
- **FR-5 Aggregated Skill Gap Prioritization:** Rank missing skills by frequency and weight across the candidate's target opportunities to guide what to learn next.
- **FR-6 Application Pipeline Tracking:** Track application status transitions and timestamps per opportunity.

### Phase 2: Gemini Enhancement (M3)
- **FR-7 Semantic Resume & JD Parsing:** Use Gemini to extract structured skills, experience level, and role requirements from raw resume text or unstructured job descriptions.
- **FR-8 Semantic Skill Bridging:** Identify transferable/adjacent skills (e.g., `PostgreSQL` partially satisfies `MySQL` or `SQL`) while keeping deterministic scores inspectable.
- **FR-9 Prioritized Career Roadmap:** Generate concise, actionable study/project recommendations for top-ranked skill gaps, grounded in the user's saved opportunities.

---

## 6. Assumptions & Non-Goals

### Assumptions
- Single-user local-first workflow in MVP (SQLite database on the user's machine).
- Users paste job descriptions or enter structured details rather than relying on automated web scraping.
- Early-career roles share recognizable core technical and domain skill taxonomies.

### Non-Goals (Out of Scope for MVP)
- Automated job board scraping or bypassing anti-bot protections.
- Auto-applying to jobs on the user's behalf.
- Multi-tenant authentication, billing, or recruiter/employer portals.
- Real-time collaborative editing or social networking features.

---

## 7. Milestones & Acceptance Criteria

| Milestone | Scope | Acceptance Criteria |
|---|---|---|
| **M0: Project & Documentation Foundation** | `PRD.md`, `ARCHITECTURE.md`, `AGENTS.md`, `PROGRESS.md`, `README.md`, `.gitignore` | All 6 files exist, cover all required sections, and `PROGRESS.md` reflects M0 completion. No app code implemented yet. |
| **M1: Backend Core & Deterministic Engine** | FastAPI app, SQLite schema, skill normalizer, deterministic matcher, `pytest` suite | CRUD for profile/skills/opportunities works; deterministic match & gap endpoints return accurate, reproducible scores; all backend tests pass. |
| **M2: Frontend Dashboard & Gap Explorer** | React + TypeScript + Vite UI connected to FastAPI | Users can manage profile skills, add/track opportunities, inspect match breakdowns, and view prioritized skill gaps; `tsc` and `vite build` pass. |
| **M3: Gemini Integration & Career Coaching** | Gemini adapter, unstructured JD/resume parsing, semantic gap insights, fallback handling | Gemini features work with valid API key; deterministic fallback works without key; secrets never logged or committed; tests pass with mocked Gemini responses. |
| **M4: Hardening & Verification** | End-to-end tests, error handling, documentation sync | Full backend + frontend verification passes; `README.md` and `PROGRESS.md` updated. |

---

## 8. Security & Privacy Requirements
1. **Local-First Data Ownership:** Candidate profiles, resumes, and application histories are stored locally in SQLite; no third-party telemetry or cloud sync by default.
2. **Secret Protection:** API keys (e.g., `GEMINI_API_KEY`) must reside exclusively in environment variables / `.env` (git-ignored) and never be committed or exposed in frontend bundles.
3. **Data Minimization for AI Calls:** When Gemini is introduced in M3, send only necessary skill/job text—strip or avoid sending unnecessary PII (phone numbers, addresses, emails) wherever possible.
4. **Input Validation & Safety:** All API payloads validated via Pydantic; SQLite queries parameterized via ORM/query bindings to prevent SQL injection; CORS restricted to local frontend origins.
