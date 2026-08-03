# Architecture Overview

This document outlines the architectural components of **CloudCost Detective AI** and details how user actions translate into backend processing, external data ingestion, AI-driven recommendations, and multi-tenant isolated outputs.

---

## Architecture Flow Diagram

Below is the conceptual architecture flow demonstrating the sequence and dependency of systems:

```mermaid
graph TD
    Users[Users / Developers] -->|Interact / API Requests| Django[Django Web App]
    Django -->|Tenant Isolation / Role Verification| RBAC[RBAC Control Layer]
    RBAC -->|CSV Upload & Ingestion| Billing[Billing Processor]
    Billing -->|Statistical Anomalies / Waste Checks| Analytics[Analytics Engine]
    Analytics -->|Explainable AI Recommendations| AIEngine[AI Engine]
    AIEngine -->|Sync Telemetry & Real-Time Usage| OCIConnector[OCI Connector]
    OCIConnector -->|Asynchronous Tasks & Sync Runs| Celery[Celery / Redis Queue]
    Celery -->|Persistent Storage| PostgreSQL[PostgreSQL Database]
    PostgreSQL -->|Report Compilation| PDFReports[PDF / Excel Reports]
```

---

## Architectural Layers

### 1. User Interface & API Gateways
- **Users**: Interact via a responsive dashboard built using server-rendered Django templates and static CSS/JS components.
- **Django Framework**: Handles incoming requests, URL routing, middleware processing, session state, and maps REST endpoints.

### 2. Security and Identity (RBAC)
- **Role-Based Access Control (RBAC)**: Custom models in the `accounts` app define `Organization` and `Project` ownerships.
- **Tenant Isolation**: Users are bound to specific `OrganizationMembership` roles (`OWNER`, `ADMIN`, `ANALYST`, `VIEWER`). Middleware and context processors verify that all operations are scoped to the project stored in the active session.

### 3. Ingestion & Processing (Billing)
- **Billing App**: Manages CSV uploads. It utilizes Pandas in the backend for processing, validating required columns (e.g., resource IDs, costs, timestamps), detecting duplicates using hashed fingerprints, and performing batch inserts.

### 4. Detection & Analytics (Analytics)
- **Analytics Engine**: Runs cost spike anomaly checks (Z-Score & IQR) and scans resource inventories for waste metrics (idle instances, detached block volumes, orphan public IPs).

### 5. GenAI Orchestration (AI Engine)
- **AI Engine**: Interfaces with the Google Gemini API to translate detected waste items and cost anomalies into detailed natural-language optimization steps.
- **Cost Chat Assistant**: Converts user questions into sanitized SQL queries within active project constraints to summarize cost metrics.

### 6. Cloud Connectors & Async Queues
- **OCI Connector**: Interacts with the Oracle Cloud Infrastructure (OCI) SDK, managing credentials securely using cryptographic encryption, paginating resources, and parsing OCI telemetry metrics.
- **Celery & Redis**: Executes scheduled checks and background OCI synchronization tasks without blocking HTTP server responses.

### 7. Storage & Outputs
- **PostgreSQL**: Stores relational tables, transaction histories, OCI inventory snapshots, sync logs, and multi-tenant credentials.
- **PDF Reports**: Utilizes the `reportlab` library to compile executive cost summary documents complete with margins, headers, and formatted tables for offline sharing.
