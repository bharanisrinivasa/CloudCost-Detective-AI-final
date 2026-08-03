# Security Architecture

This document describes the security protocols, authorization flows, tenant isolation models, and cryptography standards implemented in **CloudCost Detective AI**.

---

## 1. Multi-Tenancy & Project Isolation

The application isolates user data using a strict multi-project boundary pattern to prevent IDOR (Insecure Direct Object Reference) vulnerabilities.

- **Data Partitioning**: All major cost records, OCI connections, anomalies, simulator sandboxes, and PDF documents carry a foreign key referencing the `Project` model.
- **Active Project Context**: The active project ID is stored in the authenticated user's session (`active_project_id`). A context processor (`accounts.context_processors.active_project_processor`) exposes this context to views and layouts.
- **Isolation Boundaries**:
  - Middleware and route decorators enforce that users cannot query, modify, or list resources outside of the projects affiliated with their authenticated `Organization`.
  - Database queries are explicitly structured with `.filter(project=active_project)` or `.filter(project__organization=user_organization)` to ensure clean isolation.

---

## 2. Role-Based Access Control (RBAC)

The application assigns permissions dynamically based on the user's role defined in the `OrganizationMembership` model.

### Roles and Capability Matrix

| Role | Reading Metrics | Creating Simulators / Reports | Modifying OCI Credentials | Managing Members / Settings |
|---|:---:|:---:|:---:|:---:|
| **OWNER** | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| **ADMIN** | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x: |
| **ANALYST** | :white_check_mark: | :white_check_mark: | :x: | :x: |
| **VIEWER** | :white_check_mark: | :x: | :x: | :x: |

- **Decorator Enforcements**: Custom decorators (e.g. `@require_project_role(["OWNER", "ADMIN"])`) wrap modification views to block unauthorized execution.

---

## 3. Cryptographic Key Management

Sensitive data—specifically OCI SDK private access keys—is encrypted at rest within PostgreSQL.

- **Fernet Encryption**: Leverages symmetric cryptography from the Python `cryptography` library.
- **Key Validation**: In production mode (`DEBUG=False`), the server checks that `OCI_ENCRYPTION_KEY` contains a 32-byte cryptographically secure key, crashing on startup if it does not match.
- **Gemini Context Sanitization**: Prior to calling the Google Gemini explainability APIs, anomalous or wasted resource records are cleaned of tenancy OCIDs, user IDs, or connection credentials.

---

## 4. Web Application Security Best Practices

- **Secure Session Handlers**: `SESSION_COOKIE_SECURE=True` and `CSRF_COOKIE_SECURE=True` are enabled by default in production settings to enforce cookie transport only over HTTPS.
- **Clickjacking Protection**: Django's `XFrameOptionsMiddleware` is active and configured to set `X-Frame-Options: DENY` on all responses.
- **MIME Sniffing Prevention**: `SECURE_CONTENT_TYPE_NOSNIFF = True` is active to force the browser to respect Content-Type headers.
- **Credential Masking**: Forms and detail screens mask private keys (e.g. `********`) and do not render the decrypted key back to users.
