# Changelog

All notable changes to the **CloudCost Detective AI** project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.0] - 2026-08-03

This release represents the initial production-ready version of CloudCost Detective AI, consolidating the implementation of Modules 1 through 15.

### Added

- **Module 1: Authentication & Organization Management**
  - Custom User model supporting multi-tenant Organizations, phone numbers, and profile details.
  - Multi-tenant role-based membership mapping (OWNER, ADMIN, ANALYST, VIEWER roles).
- **Module 2: OCI Cost & Usage Ingestion Engine**
  - Support for CSV billing files and raw OCI utilization reports via web uploads.
  - File validation checking extension types (CSV-only), upload metadata, and historical upload logs.
- **Module 3: High-Performance Billing Parser**
  - Pandas-driven parser capable of reading large OCI Cost Reports.
  - Verification of required headers, error tracking, deduplication check using source fingerprints, and bulk insert optimization.
- **Module 4: Cost Optimization Dashboard**
  - Visual charts mapping historical billing metrics by service, region, and daily trend.
  - Quick action indicators showcasing detected anomalies, active sync connections, and savings opportunities.
- **Module 5: Statistical Anomaly Detection**
  - Cost spike identification models using sliding window Z-Scores and Interquartile Ranges (IQR).
  - Web dashboards presenting anomaly severities, unexpected deviations, and investigation pipelines.
- **Module 6: Telemetry-Driven Waste Detector**
  - Ingestion parser flagging orphan OCI Public IPs, detached Block Storage Volumes, and idle Compute instances.
  - Estimated cost savings calculations for idle assets.
- **Module 7: Explainable GenAI Recommendation Engine**
  - Integration with the Google Gemini API to analyze anomaly and waste data.
  - Plain-text recommendations complete with reasoning, confidence ratings, and mitigation actions.
- **Module 8: Natural Language Cost Chat Assistant**
  - Text-to-SQL compiler enabling users to query their multi-tenant billing history using conversational questions.
  - Context-aware validation restricting queries to the active project boundaries.
- **Module 9: Instance Rightsizing Advisor**
  - Advisory console matching OCI Compute instance CPU/memory telemetry to optimal OCI shapes.
  - Actionable scale-down/scale-up recommendations including sizing comparisons.
- **Module 10: Predictive Cost Forecasting**
  - Linear regression predictive cost models projecting end-of-month cloud spend.
  - Historical spending regressions with visualization of confidence intervals.
- **Module 11: What-If Cost Simulator**
  - Interactive planner modeling shape changes, volume deletions, or additions against historical usage datasets.
  - Instant financial calculations comparing baseline vs simulated scenarios.
- **Module 12: Executive Reports Generator**
  - Production PDF and Excel exporting engines summarizing cloud expenditure and anomalies.
  - Custom page layouter with clean headers/footers, margins, and data tables.
- **Module 13: Tenant Isolation & RBAC Control**
  - Session-driven Active Project switching mechanism.
  - Strict middleware and decorator checks separating organizational workspace boundaries to prevent IDOR attacks.
- **Module 14: Direct OCI API Integration & Synchronization**
  - Background syncing service utilizing the OCI Python SDK.
  - Encrypted OCI configuration credentials using AES-256 (Fernet) encryption.
  - Synchronizers for inventory, utilization telemetry, and cost reporting.
- **Module 15: Production-Ready Deployment Configuration**
  - Fully structured Docker and Docker Compose environment configurations (Django, PostgreSQL, Redis, Celery).
  - Dedicated Kubernetes liveness (`/health/`) and readiness (`/ready/`) diagnostic routes.
