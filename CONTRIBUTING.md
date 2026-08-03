# Contributing to CloudCost Detective AI

Thank you for your interest in contributing to **CloudCost Detective AI**! This document provides the guidelines and instructions needed to set up the project locally, write compliant code, and submit contributions.

---

## Code of Conduct

We expect all contributors to adhere to a professional, inclusive, and welcoming code of conduct in all project interactions.

## Local Development Setup

To set up the development environment locally:

1. **Fork and Clone** the repository:
   ```bash
   git clone https://github.com/bharanisrinivasa/CloudCost-Detective-AI-final.git
   cd "CloudCost Detective AI"
   ```

2. **Initialize Python Virtual Environment**:
   ```bash
   python -m venv .venv
   ```

3. **Activate the Environment**:
   - **Windows (PowerShell)**:
     ```powershell
     .venv\Scripts\Activate.ps1
     ```
   - **Linux / macOS**:
     ```bash
     source .venv/bin/activate
     ```

4. **Install Dependencies**:
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

5. **Set Up Environment Variables**:
   Create a `.env` file by copying the example template:
   ```bash
   cp .env.example .env
   ```
   *Note: Populate `.env` with development credentials. Do not commit this file.*

6. **Run Migrations & Create Superuser**:
   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   ```

7. **Start Development Servers**:
   - **Django Server**:
     ```bash
     python manage.py runserver
     ```
   - **Celery Worker (in another shell)**:
     ```bash
     celery -A cloud_cost_detective worker --loglevel=info
     ```

---

## Coding Style & Guidelines

We follow standard Python and Django styling conventions to maintain clean, readable code.

- **PEP 8 Guidelines**: All Python code must strictly follow PEP 8.
- **Imports Order**:
  1. Standard library imports
  2. Related third-party imports (e.g., `django`, `rest_framework`, `oci`)
  3. Local application/library-specific imports
- **Formatting**: Limit line lengths to 120 characters where possible.
- **Function/Class Docstrings**: Write clear docstrings for all new models, views, and helper utilities.
- **Maintain Safety**: Always ensure database operations respect tenant isolation boundaries (RBAC filters).

---

## Git Workflow & Branch Naming

All work should be performed in feature or hotfix branches. Avoid making commits directly to the main production branch.

### Branch Naming Conventions

Use the following prefixes when naming your branches:

- `feature/` - New feature implementation (e.g., `feature/rightsizing-engine`)
- `bugfix/` - Fixes for bugs or crashes (e.g., `bugfix/pdf-report-margin`)
- `docs/` - Documentation changes (e.g., `docs/architecture-update`)
- `refactor/` - Code restructuring that doesn't change behavior (e.g., `refactor/remediation-views`)
- `ci/` - GitHub Actions or deployment pipeline changes (e.g., `ci/test-workflow`)

---

## Commit Message Conventions

We enforce [Conventional Commits](https://www.conventionalcommits.org/) format to keep our commit log structured and readable:

```text
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

### Examples
- `feat(simulator): add instance type dropdown to what-if cost simulator`
- `fix(reports): resolve overlapping text issue in PDF invoice template`
- `docs(readme): update Docker deployment steps`
- `test(accounts): add unit test coverage for active project context processor`

---

## Testing Protocol

We have a comprehensive test suite. Any new functionality or bug fixes must be backed by unit or integration tests.

### Running Tests Locally

To execute the test suite:
```bash
python manage.py test
```

### Writing Tests
- Place tests in the respective Django app's `tests.py` file or under a `tests/` package.
- Always mock external APIs (e.g., OCI SDK, Google Gemini API) to ensure tests run fast and isolated without network access.

---

## Pull Request Guidelines

Before submitting a Pull Request, ensure that:

1. The test suite passes locally (`python manage.py test`).
2. The code passes the Django validation checks (`python manage.py check`).
3. You have updated relevant documentation in the `docs/` folder or README.md.
4. Your branch is rebased on the latest commits of the target branch.
5. Your PR description clearly explains the changes and references any open issues.
