# Security Policy

We take security seriously at **CloudCost Detective AI**. This document outlines our security policies, responsible disclosure guidelines, and best practices for avoiding accidental credential exposure.

---

## Supported Versions

Only the latest release version on the main branch is actively supported with security updates.

| Version | Supported          |
| ------- | ------------------ |
| v1.0.x  | :white_check_mark: |
| < v1.0  | :x:                |

---

## Reporting a Vulnerability

If you discover a security vulnerability in this project, **do not open a public issue**. Instead, follow these steps to report it responsibly:

1. **Email the Maintainer**: Send a detailed description of the vulnerability directly to the project owner.
2. **Provide Details**: Include a Proof of Concept (PoC), steps to reproduce, and potential impact.
3. **Wait for Response**: We aim to acknowledge reports within 48 hours and provide a timeline for remediation.

Please give us reasonable time to investigate and patch the vulnerability before public disclosure.

---

## Secrets and Credentials Prevention

To maintain security, **never commit sensitive credentials** to the git repository. 

### Forbidden Files & Patterns
- **Environment Configurations**: `.env`, `.env.production`
- **Private Cryptographic Keys**: `*.pem`, `*.key`, `*.der`
- **Cloud API Credentials**: OCI private keys, AWS access keys, or Google Service Account json credentials.
- **LLM Provider API Keys**: `GEMINI_API_KEY`, etc.
- **Local Databases**: `db.sqlite3` or backup dumps.

### If a Secret is Accidentally Committed:
1. **Revoke Immediately**: Treat the credentials as compromised. Immediately rotate/revoke them in the OCI Console or target service.
2. **Clean History**: Use tools like `git-filter-repo` or BFG Repo-Cleaner to completely remove the credential from your git history.
3. **Notify Maintainers**: If the commit was pushed to a shared repository, flag the branch so it can be purged.

---

## Secret Scanning Guidance

We recommend configuring automated scanning tools to catch secrets before they are pushed:

1. **GitHub Secret Scanning**: Enable GitHub's native secret scanning on your repository under *Settings > Code security and analysis*.
2. **Git pre-commit hooks**: Use toolkits like `pre-commit` combined with `detect-secrets` or `gitleaks` to block secrets from being committed locally.
3. **Local Audit**: You can audit the repository using:
   ```bash
   gitleaks detect --source=. --verbose
   ```
