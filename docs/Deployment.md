# Deployment Guide

This document describes how to deploy **CloudCost Detective AI** into production using Docker, Docker Compose, or Kubernetes.

---

## 1. Containerization (Dockerfile)

The application uses a secure, multi-stage Docker build process based on `python:3.13-slim`.

### Builder Stage
- Installs compilation dependencies (`build-essential`, `libpq-dev`).
- Installs Python dependencies from `requirements.txt` into a user-level directory (`/root/.local`).

### Runtime Stage
- Minimal runtime base with essential libraries (`libpq5`, `curl` for healthchecks).
- Runs under a dedicated non-root user (`django`).
- Copies pre-compiled dependencies and application sources to the target workspace `/app`.
- Restricts directories (`staticfiles` and `media`) with secure, restricted permissions.

---

## 2. Docker Compose Deployment

A local or single-node production environment can be deployed using the workspace's `docker-compose.yml` file.

### Services Orchestrated
- **web**: The main Django application container running Gunicorn on port `8000`.
- **db**: A production-grade PostgreSQL 15 database instance storing persistent costs and metadata.
- **redis**: Redis 7 cache server functioning as the Celery task broker.
- **celery_worker**: Background queue consumer performing OCI APIs sync.
- **celery_beat**: Cron scheduler triggering OCI synchronization tasks.

### To Deploy:
1. Copy and populate the production environment variables:
   ```bash
   cp .env.example .env
   ```
2. Build and launch all containers in detached mode:
   ```bash
   docker compose up -d --build
   ```
3. Run migrations and compile static assets inside the web container:
   ```bash
   docker compose exec web python manage.py migrate
   docker compose exec web python manage.py collectstatic --noinput
   ```
4. Create the initial administrative user:
   ```bash
   docker compose exec web python manage.py createsuperuser
   ```

---

## 3. Kubernetes Deployment & Health Probes

For Kubernetes deployments, the Django application exposes dedicated HTTP endpoints designed to verify container statuses without leaking internal infrastructure data.

- **Liveness Probe**: Routed to `/health/`. Checks that the application is running and handles HTTP requests. Returns `{"status": "ok"}` with HTTP status `200`.
- **Readiness Probe**: Routed to `/ready/`. Verifies database connections and cache availability. Returns `{"status": "ready"}` with HTTP status `200` if successful, or `503 Service Unavailable` if dependencies fail.

### Kubernetes Probe Configuration Snippet:

```yaml
spec:
  containers:
  - name: cost-detective-web
    image: bharanisrinivasa/cloudcost-detective-ai:latest
    ports:
    - containerPort: 8000
    livenessProbe:
      httpGet:
        path: /health/
        port: 8000
      initialDelaySeconds: 15
      periodSeconds: 20
    readinessProbe:
      httpGet:
        path: /ready/
        port: 8000
      initialDelaySeconds: 10
      periodSeconds: 10
```

---

## 4. Production Security Hardening

- **DEBUG**: Ensure `DEBUG=False` in your production `.env` file.
- **SECRET_KEY**: Generate a long, random signing key. The application will crash on startup if `DEBUG=False` and the default development key is left in place.
- **ALLOWED_HOSTS**: Restrict to authorized domain names or proxy endpoints.
- **HTTPS Enforcement**: Ensure the application sits behind a reverse proxy (e.g., Nginx or Traefik) terminating SSL, with `SECURE_SSL_REDIRECT=True` configured in settings once SSL is active.
