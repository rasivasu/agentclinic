# Phase 1: Triage & Vitals - Validation Plan

## 1. Unit Testing
- **Backend:**
    - Use **Vitest** to test database service methods (upsert patient, insert log).
    - Use **Vitest** to test API controller logic for `POST /api/v1/triage` with valid and invalid inputs.
- **Frontend:**
    - Use **Vitest** to test UI components (Patient List, Log Card) with mock data.

## 2. Integration Testing
- **API Tests:**
    - Use **Vitest** to verify that a `POST` to `/api/v1/triage` successfully creates a patient and a log in the SQLite database.
    - Verify that `GET /api/v1/patients` returns the expected JSON structure.

## 3. Visual & Functional Validation (Checklist)
- [ ] `POST /api/v1/triage` returns 201 Created on success.
- [ ] Dashboard displays a list of patients with correct names and last-seen timestamps.
- [ ] Clicking a patient navigates to a detailed Chart view.
- [ ] Patient Chart shows the history of prompts/completions in chronological order.
- [ ] UI reflects "medical-grade" aesthetic (Vanilla CSS).

## 4. Final Verification
- Run `npm test` in both `backend` and `frontend` directories to ensure all Vitest suites pass.
- Manual walk-through of the "Triage" flow: Ingest log -> See on Dashboard -> View Chart.
