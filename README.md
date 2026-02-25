# django-cms-service

A production-ready Django REST API for content management, featuring JWT authentication, per-object permissions, filtering, and a full test suite.

---

## Table of Contents

- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Bugs Fixed](#bugs-fixed)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [API Reference](#api-reference)
- [Authentication](#authentication)
- [Running Tests](#running-tests)
- [Development Tips](#development-tips)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Django 5.0 + Django REST Framework 3.15 |
| Auth | JWT via `djangorestframework-simplejwt` |
| Database | PostgreSQL 16 |
| Filtering | `django-filter` |
| Testing | pytest + pytest-django + pytest-cov |
| Container | Docker + Docker Compose |
| Server | Gunicorn |

---

## Project Structure

```
django-cms-service/
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
├── pytest.ini
├── manage.py
├── .env.example
├── config/
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
└── apps/
    └── content/
        ├── models.py
        ├── serializers.py
        ├── views.py
        ├── urls.py
        ├── permissions.py
        └── tests/
            ├── conftest.py
            ├── test_models.py
            └── test_api.py
```

---

## Bugs Fixed

The following issues were identified and corrected from the original codebase:

### 1. `test_article_creation` missing `@pytest.mark.django_db`
**File:** `tests/test_models.py`  
**Problem:** The test accessed the database without the required pytest-django marker, causing it to fail with a database access error.  
**Fix:** Added `@pytest.mark.django_db` to the test function.

### 2. No `healthcheck` on the `db` service in `docker-compose.yml`
**File:** `docker-compose.yml`  
**Problem:** The `web` service could start before PostgreSQL was ready to accept connections, causing the `migrate` command to crash on a fresh boot.  
**Fix:** Added a `pg_isready` healthcheck to the `db` service and changed `depends_on` to use `condition: service_healthy`.

### 3. `SECRET_KEY` not validated on startup
**File:** `config/settings.py`  
**Problem:** If `SECRET_KEY` was missing from the environment, Django would use `None` silently, leading to cryptographic failures at runtime.  
**Fix:** Added a startup check that raises `RuntimeError` immediately if the key is not set.

### 4. Missing `MIDDLEWARE` and `TEMPLATES` in settings
**File:** `config/settings.py`  
**Problem:** Both were absent, meaning the admin, sessions, CSRF protection, and template rendering would all fail.  
**Fix:** Added the standard Django middleware stack and template configuration.

### 5. `ALLOWED_HOSTS = ["*"]` with no production override
**File:** `config/settings.py`  
**Problem:** Hardcoded wildcard is a security risk in production.  
**Fix:** Read `ALLOWED_HOSTS` from the environment variable, defaulting to `"*"` only in development.

### 6. Serializer used `fields = "__all__"` 
**File:** `apps/content/serializers.py`  
**Problem:** Any new model field (e.g. internal flags) would be automatically exposed in the API.  
**Fix:** Replaced with an explicit field list: `["id", "title", "body", "status", "author", "created_at", "updated_at"]`.

### 7. `Article` model had no `updated_at` field
**File:** `apps/content/models.py`  
**Problem:** No way to track when an article was last edited, which is needed for any CMS.  
**Fix:** Added `updated_at = models.DateTimeField(auto_now=True)`.

### 8. Ordering defined in the ViewSet queryset instead of `Meta`
**File:** `apps/content/models.py` / `views.py`  
**Problem:** Ordering on the queryset only applies through the ViewSet; admin and other querysets would not respect it.  
**Fix:** Added `class Meta: ordering = ["-created_at"]` on the model and removed the redundant `.order_by()` from the ViewSet.

### 9. No filtering, search, or ordering support
**File:** `apps/content/views.py`, `config/settings.py`  
**Problem:** No way to filter articles by status/author or search by title/body.  
**Fix:** Added `django-filter` to requirements and configured `DjangoFilterBackend`, `SearchFilter`, and `OrderingFilter` both globally and on the ViewSet.

### 10. `router.register()` missing `basename`
**File:** `apps/content/urls.py`  
**Problem:** Without `basename`, DRF cannot reliably generate URL names when the queryset is overridden.  
**Fix:** Added `basename="article"` to `router.register(...)`.

### 11. No tests for permission edge cases
**File:** `apps/content/tests/test_api.py`  
**Problem:** The most important guarantees of the API (non-authors cannot edit/delete, unauthenticated requests are rejected) were completely untested.  
**Fix:** Added tests for unauthenticated create/list, cross-user edit forbidden (403), and cross-user delete forbidden (403).

---

## Getting Started

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

### 1. Clone and configure environment

```bash
git clone <repo-url>
cd django-cms-service
cp .env.example .env
```

Edit `.env` and set a strong `SECRET_KEY`:

```bash
# Generate one with:
python -c "import secrets; print(secrets.token_urlsafe(50))"
```

### 2. Build and start

```bash
docker-compose up --build
```

The API will be available at `http://localhost:8000`.

### 3. Create a superuser (optional)

```bash
docker-compose exec web python manage.py createsuperuser
```

Admin panel: `http://localhost:8000/admin/`

---

## Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `SECRET_KEY` | ✅ | — | Django secret key (must be set) |
| `DEBUG` | ❌ | `False` | Enable debug mode |
| `ALLOWED_HOSTS` | ❌ | `*` | Comma-separated list of allowed hosts |
| `POSTGRES_DB` | ✅ | — | Database name |
| `POSTGRES_USER` | ✅ | — | Database user |
| `POSTGRES_PASSWORD` | ✅ | — | Database password |
| `POSTGRES_HOST` | ✅ | `localhost` | Database host |
| `POSTGRES_PORT` | ❌ | `5432` | Database port |

---

## API Reference

### Base URL: `http://localhost:8000/api/`

All endpoints require a Bearer token unless noted.

---

### Articles

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/articles/` | List all articles (paginated) |
| `POST` | `/api/articles/` | Create a new article |
| `GET` | `/api/articles/{id}/` | Retrieve a single article |
| `PUT` | `/api/articles/{id}/` | Full update (author only) |
| `PATCH` | `/api/articles/{id}/` | Partial update (author only) |
| `DELETE` | `/api/articles/{id}/` | Delete article (author only) |

#### Create Article

```http
POST /api/articles/
Content-Type: application/json
Authorization: Bearer <access_token>

{
  "title": "My First Article",
  "body": "Article content goes here.",
  "status": "draft"
}
```

**Response `201`:**
```json
{
  "id": 1,
  "title": "My First Article",
  "body": "Article content goes here.",
  "status": "draft",
  "author": "testuser",
  "created_at": "2024-01-01T12:00:00Z",
  "updated_at": "2024-01-01T12:00:00Z"
}
```

#### Filtering & Search

```bash
# Filter by status
GET /api/articles/?status=published

# Filter by author ID
GET /api/articles/?author=1

# Search in title and body
GET /api/articles/?search=django

# Order by field
GET /api/articles/?ordering=-updated_at

# Combine
GET /api/articles/?status=published&search=tutorial&ordering=-created_at
```

---

## Authentication

This API uses JWT (JSON Web Tokens).

### Obtain tokens

```http
POST /api/token/
Content-Type: application/json

{
  "username": "your_username",
  "password": "your_password"
}
```

**Response:**
```json
{
  "access": "<access_token>",
  "refresh": "<refresh_token>"
}
```

### Use the access token

```http
Authorization: Bearer <access_token>
```

The access token expires after 5 minutes by default. Use the refresh token to get a new one:

```http
POST /api/token/refresh/
Content-Type: application/json

{
  "refresh": "<refresh_token>"
}
```

---

## Running Tests

### Inside the Docker container

```bash
docker-compose run web pytest --cov=apps
```

### With a coverage report

```bash
docker-compose run web pytest --cov=apps --cov-report=term-missing
```

### Locally (requires a running DB)

```bash
pip install -r requirements.txt
pytest --cov=apps
```

### Test coverage areas

- ✅ Model creation, `__str__`, default values
- ✅ `updated_at` field exists
- ✅ Create article via API (authenticated)
- ✅ Unauthenticated create returns `401`
- ✅ Author is auto-assigned on create
- ✅ List and retrieve articles
- ✅ Unauthenticated list returns `401`
- ✅ Author can update their own article
- ✅ Non-author update returns `403`
- ✅ Author can delete their own article
- ✅ Non-author delete returns `403`
- ✅ Filter by status
- ✅ Search by title

---

## Development Tips

### Run migrations manually

```bash
docker-compose exec web python manage.py makemigrations
docker-compose exec web python manage.py migrate
```

### Access the Django shell

```bash
docker-compose exec web python manage.py shell
```

### Stop all services

```bash
docker-compose down
```

### Wipe the database volume

```bash
docker-compose down -v
```
