# Phase 1: Triage & Vitals - Requirements

## Overview
Phase 1 focuses on the core ingestion capabilities of Agent Clinic, allowing AI agents to "check-in" by sending their logs, and providing a "Patient Chart" UI for staff to monitor them.

## Functional Requirements

### 1. Ingestion API (REST)
- **Endpoint:** `POST /api/v1/triage`
    - **Payload:**
        - `agent_id` (string)
        - `agent_name` (string)
        - `prompt` (string)
        - `completion` (string)
        - `metadata` (object: latency, tokens, etc.)
    - **Action:** Create or update a "Patient" record and store the log.
- **Endpoint:** `GET /api/v1/patients`
    - **Returns:** List of all patient agents with their latest status and vitals.
- **Endpoint:** `GET /api/v1/patients/:id`
    - **Returns:** Detailed "Patient Chart" containing the history of triage logs for that specific agent.

### 2. Database Schema (SQLite)
- **Table: `patients`**
    - `id` (UUID/String, Primary Key)
    - `name` (String)
    - `status` (Enum: `TRIAGE`, `ADMITTED`, `DISCHARGED`)
    - `last_seen` (Timestamp)
    - `created_at` (Timestamp)
- **Table: `triage_logs`**
    - `id` (UUID/String, Primary Key)
    - `patient_id` (Foreign Key -> patients.id)
    - `timestamp` (Timestamp)
    - `prompt` (Text)
    - `completion` (Text)
    - `latency_ms` (Integer)
    - `token_count` (Integer)
    - `metadata` (JSON/Text)

### 3. "Patient Chart" UI (React)
- **Dashboard View:**
    - A list of all agents currently in the clinic.
    - High-level "vitals" (e.g., Average Latency, Total Logs).
- **Patient Chart View:**
    - A detailed history of a single agent's interactions.
    - Medical-themed styling (e.g., "Patient History", "Diagnostic Notes").

## Non-Functional Requirements
- **Language:** TypeScript for both Frontend and Backend.
- **Styling:** Vanilla CSS for a polished, "medical-grade" aesthetic.
- **Performance:** Efficient SQLite queries for log retrieval.
- **Portability:** SQLite database for easy setup.
