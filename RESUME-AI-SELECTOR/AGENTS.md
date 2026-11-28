# AGENTS.md — Engineering & Agent Rules

All contributors and coding agents working on **HireTrack AI** must follow these rules strictly.

---

## 1. Incremental Implementation
- Work strictly **one milestone at a time** as defined in `PRD.md` and `PROGRESS.md`.
- Do not implement features belonging to future milestones prematurely.
- Keep the deterministic matching engine cleanly separated from future Gemini integration so the core app always works offline and reproducibly.
- Keep changes focused, modular, and free of duplicated logic.

## 2. Testing Requirements
- Every behavioral change must include automated tests:
  - **Backend:** `pytest` unit and API integration tests. Deterministic matching logic must be 100% tested offline without external network or LLM calls.
  - **Frontend:** TypeScript type checking (`tsc --noEmit`), production build (`npm run build`), and component/unit tests where applicable.
- Never report a milestone complete unless all relevant checks pass after the final edit.

## 3. Secret Protection
- **Never** commit `.env` files, API keys (e.g., `GEMINI_API_KEY`), tokens, or personal resume/PII data to the repository.
- Use `.env.example` with placeholder values for documentation.
- Never expose backend secrets to the frontend (never use `VITE_` prefixes for sensitive keys).
- Never log secrets or full raw credentials in stdout, error messages, or test outputs.

## 4. Progress Tracking
- **Update `PROGRESS.md` after every milestone** with completed items, verification status, and any open issues or notes.

## 5. Concise Reporting Format
Every milestone or task completion report must follow this exact structure:

```text
STATUS: <PASS | BLOCKED | IN_PROGRESS>
BUILT:
- <point 1 (max 3 points)>
- <point 2>
- <point 3>
REVIEW:
- <file 1 (max 3 files)>
- <file 2>
- <file 3>
VERIFY:
- <command> -> <actual observed result>
ISSUES: <none or concise list of blockers/gaps>
NEXT: <one concrete next action>
```
