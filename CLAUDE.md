# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

FastSimpleSocial is a **Python 2.7 / Django 1.11** social Q&A web application. Users create poll-style questions with multiple answer choices, vote on questions, and organize questions within groups. It targets production on AWS EC2 with PostgreSQL on AWS RDS and media/static files on S3.

## Critical: Python 2.7 Codebase

This codebase uses Python 2.7 syntax throughout:
- `print` is a statement: `print "value = {}".format(x)`
- `unicode()` is used for string coercion
- Exception messages accessed as `e.message`
- `urllib.urlencode()` (not `urllib.parse`)
- Relative imports use old-style: `from models import Question` (not `from .models import`)

Do not introduce Python 3 syntax.

## Commands

All Django commands must be run from `myproject/` (where `manage.py` lives):

```bash
cd myproject

# Run development server
python manage.py runserver

# Run all tests
python manage.py test

# Run tests for a specific app
python manage.py test accounts
python manage.py test questions
python manage.py test groups

# Run a single test file
python manage.py test accounts.tests.test_view_signup

# Run a single test case or method
python manage.py test accounts.tests.test_view_signup.SignUpTests.test_signup_status_code

# Database migrations
python manage.py makemigrations
python manage.py migrate

# Collect static files to S3
python manage.py collectstatic

# Create superuser
python manage.py createsuperuser
```

## Environment Configuration

The app uses `python-decouple` to read configuration from a `.env` file or environment variables. Required variables:

```
SECRET_KEY=
DEBUG=True

# AWS EC2 host (used to build ALLOWED_HOSTS)
C_AWS_EC2_HOST=ec2-xx-xx-xx-xx.eu-west-1.compute.amazonaws.com
C_AWS_DEV_EC2=ec2-xx-xx-xx-xx.eu-west-1.compute.amazonaws.com
C_AWS_DEV_DOMAIN=www.fastsimplesocial.com

# Database (PostgreSQL on AWS RDS)
AWS_RDS_DB_NAME=
AWS_RDS_DB_USER=
AWS_RDS_DB_PASS=
AWS_RDS_DB_HOST=
AWS_RDS_DB_PORT=5432

# S3 for static and media files
C_AWS_STORAGE_BUCKET_NAME=
C_AWS_ACCESS_KEY_ID=
C_AWS_SECRET_ACCESS_KEY=
C_AWS_LOCATION=

# Third-party APIs
C_ipstack_API_ACCESS_KEY=
Google_Maps_API_Key=

# Email (SMTP)
EMAIL_BACKEND=django.core.mail.backends.console.EmailBackend
EMAIL_HOST=
EMAIL_PORT=587
EMAIL_HOST_USER=
EMAIL_HOST_PASSWORD=
EMAIL_USE_TLS=True
```

Settings parse `C_AWS_EC2_HOST` with a regex to extract an IP address; the value must match the pattern `ec2-d{1,3}-d{1,3}-d{1,3}-d{1,3}...`.

## Architecture

### Django Apps

**`accounts/`** — Custom user model and authentication
- `models.py`: `User` extends `AbstractBaseUser`/`PermissionsMixin`. Email is the `USERNAME_FIELD` (no username field). Use `get_user_model()` everywhere, never import `User` directly from `django.contrib.auth.models`.
- `views.py`: Email-token-based account activation flow (`signup` → sends activation email → `activate` view sets `is_active=True`).
- `templatetags/gravatar.py`: `gravatar` filter computes Gravatar URL from email MD5.
- Authentication is handled by `django-allauth` (configured for Google, GitHub, Facebook OAuth). The real sign-up/login UI goes through allauth; the custom `accounts.views.signup` is a secondary path.

**`questions/`** — Core feature: poll questions with answer choices and voting
- `models.py`:
  - `Question`: belongs to a `User` and optionally a `Group`. Has a `due_date`, `min_answerers`, `answerers` count, `editing_done` flag, and optional `question_picture` (stored on S3 under `QuestionImages/<user_id>/`). The `question_html` field is auto-generated via `misaka.html()` on save. Slug is auto-generated via `slugify` on save.
  - `Answer`: belongs to a `Question`. `votes` is an integer incremented by `increase_vote()`.
  - `QuestionVotedByUser`: join table recording which `User` voted for which `Answer` on which `Question` in which `Group`. Unique constraint is `(question, user, group)` — prevents double-voting.
  - `Feedback`: stores user feedback submissions.
- `views.py`: Mix of class-based views (ListView, DetailView, CreateView, DeleteView, UpdateView) and function-based views. All require `@login_required`.
- `views_ajax.py`: AJAX-only endpoints (GET-based, return `JsonResponse`) for creating, deleting, and updating answers dynamically. No CSRF protection on these GET-based endpoints.
- `question_statistics_barchart()`: builds Highcharts column chart config as JSON. Called from `QuestionDetail.get_context_data`.

**`groups/`** — User groups that scope questions
- `Group` model: name, slug (auto-generated), description (rendered via misaka), M2M to `User` through `GroupMember`.
- `GroupMember`: through table for the M2M; unique on `(group, member)`.
- Questions can be scoped to a group via `Question.group FK`.

### URL Structure

- `/` and `/questions/` → `QuestionList` (logged-in user's own questions)
- `/questions/by/<email>/` → questions by a specific user (email used as URL param)
- `/questions/by/<email>/<pk>/` → `QuestionDetail` with bar chart
- `/questions/dynamic_create/` → main question creation form (supports multiple answers, image, due date, min answerers)
- `/questions/vote/<pk>/` → voting form
- `/questions/ajax_*` → AJAX endpoints for live answer editing
- `/groups/` → group list/detail/join/leave
- `/accounts/` → allauth URLs (login, OAuth, etc.)
- `/simple2admin/` → real Django admin (honeypot is at `/admin/`)
- `/feedback/` → contact form

### File Storage

`custom_storages.py` defines `StaticStorage` and `MediaStorage` (both extend `S3Boto3Storage`). In production, `STATICFILES_STORAGE` and `DEFAULT_FILE_STORAGE` point to these. Static files are at `s3-eu-west-1.amazonaws.com/<bucket>/static/`, media at `.../media/`.

### Middleware

`myproject/TimezoneMiddleware.py`: reads `django_timezone` from session and activates the corresponding `pytz` timezone on each request. User's timezone is set client-side via JS and stored in the session.

### Frontend

- Bootstrap 4 via vendored `static/css/bootstrap.min.css` and `static/js/bootstrap.min.js`
- `django-crispy-forms` with `bootstrap4` pack
- Highcharts (loaded from CDN) for vote result charts
- Multiple jQuery scripts in `static/js/scripts/` handle AJAX interactions on the question detail page (create/delete/edit answers inline)
- PWA: `static/js/serviceworker.js` registered via `django-pwa`

### Template Layout

Templates live in two locations:
- `myproject/templates/` — project-level base templates (`base.html`, `home.html`, `includes/`)
- Per-app `templates/` directories — app-specific templates (e.g., `questions/templates/questions/`, `accounts/templates/`)
- `myproject/templates/allauth/` — overrides for allauth's default templates

The base template is `myproject/templates/base.html`; all app templates extend it or their own app-level base.

### Admin

The honeypot is at `/admin/` (logs fake login attempts). The real admin is at `/simple2admin/`. Both `Question` and `Answer` are registered in `questions/admin.py`.

## Key Constraints

- `Question` has a `unique_together` on `(user, question, group)` — the same user cannot post the same question text twice within the same group.
- `Answer` has a `unique_together` on `(question, answer)`.
- `QuestionVotedByUser` has a `unique_together` on `(question, user, group)` — one vote per user per question per group.
- `Question.save()` sanitizes `<` and `>` characters before persisting (XSS mitigation).
- `editing_done` on `Question` is a flag toggled via `update/answer/ready/<pk>/` URL to indicate the question's answer set is finalized.
- `ACCOUNT_EMAIL_VERIFICATION = "none"` — allauth does not send verification emails for OAuth signups.
- The custom `accounts` signup view does send an activation email; users are created with `is_active=False` until they click the link.
