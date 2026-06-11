# Phase 1: Triage & Vitals - Implementation Plan

This plan follows a **Vertical Slice** strategy, focusing on delivering end-to-end functionality for the triage path first.

## Task Group 1: Infrastructure & Database Setup
1.1. Initialize Node.js/Express project structure with TypeScript.
1.2. Set up SQLite with a migration or initialization script.
1.3. Define `patients` and `triage_logs` tables.
1.4. Create database utility/service for basic CRUD.

## Task Group 2: Core Ingestion Slice (Backend & API)
2.1. Implement `POST /api/v1/triage` endpoint.
2.2. Implement logic to upsert patients and insert logs.
2.3. Add basic error handling and validation for the ingestion payload.
2.4. Implement `GET /api/v1/patients` to verify data ingestion.

## Task Group 3: Patient Chart UI (Frontend)
3.1. Initialize React/Vite project with TypeScript.
3.2. Build the "Dashboard" component to list patients from the API.
3.3. Build the "Patient Chart" component for detailed log history.
3.4. Apply Vanilla CSS for the "Medical" aesthetic (Patient Chart layout, vitals indicators).

## Task Group 4: Polish & Integration
4.1. Connect Frontend to Backend API endpoints.
4.2. Implement `GET /api/v1/patients/:id` for detailed chart data.
4.3. Final styling passes for consistency and "humor" elements.
