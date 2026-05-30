# Awesome Django Deployment [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of tools, servers, services, and resources for deploying Django to production — and keeping it healthy.

Django ships great in development, but production is a different game: WSGI/ASGI servers, reverse proxies, static and media files, databases, background tasks, monitoring, and security all have to come together. This list collects the building blocks that actually show up in real Django deployments.

📚 **Full step-by-step guides, troubleshooting playbooks, and a production checklist live at [django-deployment.com](https://django-deployment.com).**

## Contents

- [Guides & Knowledge Bases](#guides--knowledge-bases)
- [Application Servers (WSGI/ASGI)](#application-servers-wsgiasgi)
- [Web Servers & Reverse Proxies](#web-servers--reverse-proxies)
- [Containers & Orchestration](#containers--orchestration)
- [Platforms & PaaS](#platforms--paas)
- [Static & Media Files](#static--media-files)
- [Databases](#databases)
- [Caching](#caching)
- [Background Tasks](#background-tasks)
- [Configuration & Secrets](#configuration--secrets)
- [Process Management](#process-management)
- [Monitoring, Logging & Health](#monitoring-logging--health)
- [Security & TLS](#security--tls)
- [Performance & Profiling](#performance--profiling)
- [CI/CD](#cicd)
- [Contributing](#contributing)

## Guides & Knowledge Bases

- [django-deployment.com](https://django-deployment.com) — Intent-based knowledge base: [Deploy](https://django-deployment.com/deploy), [Fix Issues](https://django-deployment.com/fix-issues), [Optimize](https://django-deployment.com/optimize), and a [Production Checklist](https://django-deployment.com/production-checklist).
- [Django deployment docs](https://docs.djangoproject.com/en/stable/howto/deployment/) — The official deployment how-to.
- [Django deployment checklist](https://docs.djangoproject.com/en/stable/howto/deployment/checklist/) — The official `manage.py check --deploy` checklist.

## Application Servers (WSGI/ASGI)

- [Gunicorn](https://github.com/benoitc/gunicorn) — The most common WSGI server for Django; simple, battle-tested, pre-fork worker model.
- [uWSGI](https://github.com/unbit/uwsgi) — Feature-rich application server with extensive tuning options.
- [Uvicorn](https://github.com/encode/uvicorn) — Lightning-fast ASGI server, ideal for async Django.
- [Daphne](https://github.com/django/daphne) — The reference ASGI server maintained by the Django project (Channels).
- [Hypercorn](https://github.com/pgjones/hypercorn) — ASGI/WSGI server with HTTP/2 and HTTP/3 support.
- [Granian](https://github.com/emmett-framework/granian) — Rust-based HTTP server for Python WSGI/ASGI apps.

## Web Servers & Reverse Proxies

- [Nginx](https://nginx.org/en/docs/) — The de-facto reverse proxy for Django: TLS termination, static files, buffering, gzip.
- [Caddy](https://github.com/caddyserver/caddy) — Reverse proxy with automatic HTTPS out of the box.
- [Traefik](https://github.com/traefik/traefik) — Cloud-native reverse proxy with dynamic service discovery.
- [HAProxy](https://github.com/haproxy/haproxy) — High-performance load balancer and proxy.

## Containers & Orchestration

- [Docker](https://docs.docker.com/) — Containerize Django for reproducible deployments.
- [Docker Compose](https://docs.docker.com/compose/) — Define multi-container stacks (web, proxy, db, cache) in one file.
- [Kubernetes](https://kubernetes.io/docs/home/) — Container orchestration for scaling Django at scale.
- [Helm](https://github.com/helm/helm) — Package manager for Kubernetes manifests.

## Platforms & PaaS

- [Render](https://render.com/docs/deploy-django) — Managed hosting with first-class Django support.
- [Railway](https://railway.app) — Git-push deploys with managed Postgres and Redis.
- [Fly.io](https://fly.io/docs/django/) — Run Django containers close to users, globally.
- [Heroku](https://devcenter.heroku.com/categories/python-support) — The original Django-friendly PaaS.
- [DigitalOcean App Platform](https://docs.digitalocean.com/products/app-platform/) — Managed app hosting from source or container.
- [Kamal](https://github.com/basecamp/kamal) — Deploy containerized apps to your own servers with zero downtime.
- [Dokku](https://github.com/dokku/dokku) — Self-hosted, Heroku-like PaaS on a single host.
- [Coolify](https://github.com/coollabsio/coolify) — Open-source, self-hostable deployment platform.
- [CapRover](https://github.com/caprover/caprover) — Self-hosted PaaS built on Docker Swarm.

## Static & Media Files

- [WhiteNoise](https://github.com/evansd/whitenoise) — Serve static files directly from Django/Gunicorn, no separate web server needed.
- [django-storages](https://github.com/jschneier/django-storages) — Pluggable storage backends for S3, GCS, Azure, and more.

## Databases

- [PostgreSQL](https://www.postgresql.org/docs/) — The recommended production database for Django.
- [PgBouncer](https://github.com/pgbouncer/pgbouncer) — Lightweight connection pooler for PostgreSQL.
- [dj-database-url](https://github.com/jazzband/dj-database-url) — Configure the database from a single `DATABASE_URL` env var.
- [psycopg](https://github.com/psycopg/psycopg) — The PostgreSQL adapter for Python.

## Caching

- [Redis](https://redis.io/docs/) — In-memory cache and broker for sessions, caching, and task queues.
- [django-redis](https://github.com/jazzband/django-redis) — Full-featured Redis cache backend for Django.
- [Memcached](https://memcached.org/) — Simple, fast distributed memory cache.

## Background Tasks

- [Celery](https://github.com/celery/celery) — The standard distributed task queue for Django.
- [Huey](https://github.com/coleifer/huey) — Lightweight task queue with a small footprint.
- [Django-Q2](https://github.com/django-q2/django-q2) — Multiprocessing task queue with a Django-native admin.
- [RQ](https://github.com/rq/rq) — Simple Redis-backed job queues.
- [Dramatiq](https://github.com/Bogdanp/dramatiq) — Fast, reliable background task processing.

## Configuration & Secrets

- [django-environ](https://github.com/joke2k/django-environ) — Configure settings from environment variables and `.env` files.
- [python-decouple](https://github.com/HBNetwork/python-decouple) — Strict separation of config from code.
- [pydantic-settings](https://github.com/pydantic/pydantic-settings) — Typed settings management with validation.

## Process Management

- [systemd](https://www.freedesktop.org/software/systemd/man/systemd.service.html) — Manage Gunicorn/Uvicorn as a service with sockets and auto-restart.
- [Supervisor](https://github.com/Supervisor/supervisor) — Process control system for long-running workers.

## Monitoring, Logging & Health

- [Sentry](https://github.com/getsentry/sentry-python) — Error tracking and performance monitoring for Django.
- [django-prometheus](https://github.com/korfuri/django-prometheus) — Export Django metrics to Prometheus.
- [django-health-check](https://github.com/revsys/django-health-check) — Health endpoints for load balancers and uptime checks.
- [Grafana](https://github.com/grafana/grafana) — Dashboards for metrics and logs.

## Security & TLS

- [Certbot](https://github.com/certbot/certbot) — Free TLS certificates from Let's Encrypt.
- [django-csp](https://github.com/mozilla/django-csp) — Content Security Policy headers for Django.
- [django-axes](https://github.com/jazzband/django-axes) — Track and block brute-force login attempts.
- [Django security docs](https://docs.djangoproject.com/en/stable/topics/security/) — Official guidance on securing Django.

## Performance & Profiling

- [django-debug-toolbar](https://github.com/jazzband/django-debug-toolbar) — In-browser panels for SQL, cache, and timing.
- [django-silk](https://github.com/jazzband/django-silk) — Live request and query profiling.

## CI/CD

- [GitHub Actions](https://docs.github.com/en/actions) — Automate tests, builds, and deploys for Django.

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first. Suggest a resource by opening a pull request — entries should be production-relevant, actively maintained, and useful to people deploying Django.

## License

Released under the [MIT License](LICENSE).
