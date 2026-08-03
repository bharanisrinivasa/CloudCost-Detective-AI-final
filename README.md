# CloudCost Detective AI

[![Python Version](https://img.shields.io/badge/python-3.11%20%7C%203.13-blue.svg)](https://www.python.org/)
[![Django Version](https://img.shields.io/badge/django-6.0-green.svg)](https://www.djangoproject.com/)
[![License](https://img.shields.io/badge/license-MIT-purple.svg)](./LICENSE)
[![Docker Support](https://img.shields.io/badge/docker-compatible-blue.svg)](https://www.docker.com/)
[![PostgreSQL](https://img.shields.io/badge/postgresql-15-blue.svg)](https://www.postgresql.org/)
[![Oracle Cloud Infrastructure](https://img.shields.io/badge/oci-connector-orange.svg)](https://www.oracle.com/cloud/)

**CloudCost Detective AI** is a professional, multi-tenant Explainable GenAI-powered Cloud Cost Optimization and Analytics Platform built for Oracle Cloud Infrastructure (OCI). The platform ingests, aggregates, and analyzes OCI expenditure, offering users interactive charts, statistical anomaly detection, idle resource waste insights, automated derechos recommendations, linear regression forecasting, sandbox simulations, and executive reporting.

---

## 🚀 Key Features

- **Multi-Tenant Workspace Isolation**: Session-based context switching with strict RBAC boundary checks.
- **Double Ingestion Channel**: Supports both automated background sync using the OCI SDK and direct manual CSV uploads.
- **Pandas Ingestion Pipeline**: High-performance pandas-driven file parser with header mapping, deduplication, row-level validation, and bulk insert optimization.
- **Statistical Anomaly & Waste Detectors**: Automatic Z-Score / IQR outlier detections and scans for detached disks, orphan IPs, and idle VMs.
- **Explainable GenAI Advice**: Synthesizes waste inputs into actionable, plain-text remediation reports using Google Gemini.
- **Natural Language Cost Chat**: Interactive conversational interface translating human language queries directly to sanitized, isolated SQL views.
- **Interactive Rightsizing & Forecasting**: Rightsizing advisory console and linear regression forecasting matching utilization to OCI shapes.
- **Sandboxed Cost Simulator**: What-if modeler simulating size modifications, additions, or deletions against historical data.
- **Executive Reporting Engines**: Generates elegant PDF summaries and CSV reports for business stakeholders.

---

## 🏗️ Architecture Overview

The system processes data across a multi-tiered pipeline:

```mermaid
graph TD
    Users[Users / Developers] -->|Web UI / APIs| Django[Django Core / DRF]
    Django -->|RBAC Guard| RBAC[Project Isolation Boundary]
    RBAC -->|Ingest Cost & Usage| Pandas[Pandas Parser / Bulk Insert]
    Pandas -->|Analyze / Compute| Analytics[Anomaly & Waste Engine]
    Analytics -->|Explainable AI| Gemini[Google Gemini APIs]
    Gemini -->|Telemetry Sync| OCISDK[OCI Python SDK]
    OCISDK -->|Async Queuing| Celery[Celery / Redis]
    Celery -->|Persistent Store| DB[PostgreSQL Database]
    DB -->|PDF Generator| Reports[ReportLab Engine]
```

---

## 🛠️ Technology Stack

- **Framework**: Django 6.0, Django REST Framework 3.16
- **Database**: PostgreSQL 15 (Production) / SQLite (Local fallback)
- **Background Tasks**: Celery 5.6 & Redis 7.0
- **Data Science**: pandas, numpy
- **GenAI Engine**: Google Gemini API (`google-genai` SDK)
- **Cloud Integration**: OCI Python SDK (`oci` library)
- **Cryptography**: cryptography (Fernet AES-256)
- **Containerization**: Docker & Docker Compose
- **Reporting**: ReportLab (PDF compiler)

---

## 📂 Project Structure

```text
CloudCost Detective AI/
├── manage.py                # Django CLI entry point
├── requirements.txt         # Production dependencies
├── Dockerfile               # Multi-stage production container
├── docker-compose.yml       # Dev/Prod services orchestrator
├── .env.example             # Configuration settings template
├── LICENSE                  # MIT License details
├── CONTRIBUTING.md          # Git workflow guidelines
├── SECURITY.md              # Vulnerability policies
├── CHANGELOG.md             # Version history
├── .github/                 # GitHub workflows & templates
│   ├── workflows/           # CI/CD pipelines
│   └── ISSUE_TEMPLATE/      # Issue configurations
├── docs/                    # Technical deep-dives
│   ├── Architecture.md      # Architecture detailed notes
│   ├── Deployment.md        # Deployment instructions
│   ├── OCI-Integration.md   # OCI credential and sync logic
│   └── Security.md          # Multi-tenancy and encryption details
├── cloud_cost_detective/    # Project settings & URL routing
├── accounts/                # Tenant registration, memberships, and RBAC
├── billing/                 # CSV uploads, database parsers, cost summaries
├── dashboard/               # Main analytics layout and metrics
├── analytics/               # Anomalies, waste, and forecasting views
├── ai_engine/               # Gemini client calls & explainability engine
├── simulator/               # Sandbox cost simulator console
├── reports/                 # PDF & CSV export modules
├── oci_connector/           # OCI SDK connections, encryptors, & sync tasks
├── remediation/             # Waste approval workflows and executor
├── scheduler/               # Cron definitions
└── api/                     # DRF REST routing handlers
```

---

## 📋 Summary of Project Modules (Modules 1–15)

1. **Module 1 (Authentication System)**: Multi-tenant workspace registration, custom profile models, and session administration.
2. **Module 2 (OCI Billing Upload)**: Web interfaces and REST endpoints for raw invoice and resource utilization CSV files.
3. **Module 3 (Billing Data Processing)**: High-speed Pandas pipeline parsing data, executing validation checks, and inserting records in bulk.
4. **Module 4 (Interactive Dashboard)**: Interactive daily, regional, and service cost dashboards.
5. **Module 5 (Cost Anomaly Detection)**: Automated outlier checks leveraging sliding window Z-score and IQR computations.
6. **Module 6 (Resource Waste Detection)**: Scans inventories to identify unattached volumes, idle VMs, and unused IPs.
7. **Module 7 (Explainable AI Engine)**: Generates human-readable mitigation recommendations from waste items using Gemini.
8. **Module 8 (Natural Language Cost Chat)**: Natural language prompt-to-SQL compiler with project boundaries.
9. **Module 9 (Rightsizing Recommendations)**: Matches instance workloads to optimal OCI shapes based on CPU/RAM metrics.
10. **Module 10 (Monthly Cost Prediction)**: Predicts end-of-month spending using linear regression trends.
11. **Module 11 (What-if Cost Simulator)**: Simulates shape modifications, resource removals, or scaling actions against historical logs.
12. **Module 12 (Executive PDF Reports)**: Elegant multi-page PDF digests showcasing monthly costs and anomalies.
13. **Module 13 (Multi-user & Tenancy)**: Project switching mechanisms and RBAC decorators protecting resources.
14. **Module 14 (OCI API Integration)**: Directly interacts with OCI Usage and Monitoring APIs with Fernet AES-256 encrypted keys.
15. **Module 15 (Deployment & Production)**: Production Docker container setups, Gunicorn config, and health diagnostic paths.

---

## 💻 Local Development Setup

### Prerequisites
- Python 3.11 or later
- Redis Server (Required for Celery background tasks)

### Step-by-Step Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/bharanisrinivasa/CloudCost-Detective-AI-final.git
   cd "CloudCost Detective AI"
   ```

2. **Initialize and Activate Virtual Environment**:
   ```bash
   python -m venv .venv
   # Windows PowerShell
   .venv\Scripts\Activate.ps1
   # Linux/macOS
   source .venv/bin/activate
   ```

3. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure Environment Variables**:
   Copy the configuration template:
   ```bash
   cp .env.example .env
   ```
   *Modify `.env` to supply database, OCI credentials, and Gemini API keys.*

5. **Run Migrations & Create Administrator**:
   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   ```

6. **Start Dev Server & Tasks**:
   ```bash
   # Run Django Server
   python manage.py runserver
   
   # Run Celery Worker (In another terminal)
   celery -A cloud_cost_detective worker --loglevel=info
   ```

---

## 🐳 Docker Production Deployment

To spin up the entire production stack (Django, PostgreSQL, Redis, Celery, and Celery Beat) using Docker Compose:

1. Configure production values in your `.env` file (ensure `DEBUG=False`).
2. Build and launch all containers:
   ```bash
   docker compose up -d --build
   ```
3. Run migrations and collect static files:
   ```bash
   docker compose exec web python manage.py migrate
   docker compose exec web python manage.py collectstatic --noinput
   ```

---

## 🧪 Running Tests

All features are covered by django test suites. The tests mock OCI APIs and Gemini interfaces to ensure fast, isolated, and offline operation.

To execute tests:
```bash
# Run tests inside local virtual environment
python manage.py test

# Verify system checklist compliance
python manage.py check
```

---

## 🔐 Security & Multi-Tenancy

- **Tenant Isolation**: Users only see data for their active project. Database queries are scoped strictly by active project parameters.
- **Fail-Closed Encryption**: OCI private keys are encrypted using base64 AES-256 Fernet tokens. The application fails to launch if key configurations are missing or insecure in production mode.
- **No Secrets Commits**: The repository enforces exclusions for `.env`, `db.sqlite3`, and private key formats.

---

## 🛣️ Future Roadmap

- **Multi-Cloud Integration**: Extend ingestion and waste detection to support AWS and Azure resources.
- **Remediation Automation**: Auto-execute approved scale-down actions directly in OCI using the SDK.
- **Savings Auto-Alerts**: Trigger slack, teams, or email notifications for critical cost anomalies.

---

## 📸 Screenshots

*(Visual representations of the dashboard and simulator modules will be populated here).*

---

## 🤝 Contributing

Contributions are welcome! Please read our [CONTRIBUTING.md](./CONTRIBUTING.md) and [SECURITY.md](./SECURITY.md) guidelines prior to opening pull requests.

---

## 📄 License

This project is licensed under the MIT License. See [LICENSE](./LICENSE) for details.

---

## 👤 Author

**Bharani Srinivasa Murthy**
- GitHub: [@bharanisrinivasa](https://github.com/bharanisrinivasa)
- Organization: CloudCost Detective AI Core Team
