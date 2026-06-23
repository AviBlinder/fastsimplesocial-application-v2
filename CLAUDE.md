# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

FastSimpleSocial is a Django-based social Q&A platform where authenticated users create questions with multiple-choice answers, vote on them, and collaborate in groups. It runs on **Python 2.7 and Django 1.11** (both EOL) — preserve this compatibility; do not introduce Python 3 syntax.

The Django project root is `myproject/`. All `manage.py` commands must be run from that directory.

## Commands

```bash
# Setup
cd myproject
pip install -r ../requirements.txt

# Development server
python manage.py runserver

# Database migrations
python manage.py makemigrations
python manage.py migrate

# Run all tests
python manage.py test

# Run tests for a specific app
python manage.py test accounts
python manage.py test questions
python manage.py test groups

# Run a single test module
python manage.py test accounts.tests.test_view_signup

# Collect static files (uploads to S3)
python manage.py collectstatic
```

## Environment Variables

The app uses `python-decouple` to read from a `.env` file or environment variables. Required variables:

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Django secret key |
| `DEBUG` | Boolean, default False |
| `C_AWS_EC2_HOST` | EC2 hostname (parsed for IP, required even locally) |
| `AWS_RDS_DB_NAME/USER/PASS/HOST/PORT` | PostgreSQL via AWS RDS |
| `C_AWS_STORAGE_BUCKET_NAME` | S3 bucket |
| `C_AWS_ACCESS_KEY_ID` / `C_AWS_SECRET_ACCESS_KEY` / `C_AWS_LOCATION` | S3 credentials |
| `C_ipstack_API_ACCESS_KEY` | IP geolocation API |
| `Google_Maps_API_Key` | Google Maps |
| `EMAIL_BACKEND/HOST/PORT/HOST_USER/HOST_PASSWORD` | Email config |

`settings.py` parses `C_AWS_EC2_HOST` with a regex on startup — this variable must be set even in local development (e.g. `C_AWS_EC2_HOST=ec2-0-0-0-0.compute-1.amazonaws.com`).

## Architecture

### App Structure

The project has three Django apps under `myproject/`:

- **`accounts/`** — Custom email-based user model (`AUTH_USER_MODEL = 'accounts.User'`). No username field; email is the unique identifier. Handles signup with email verification tokens, password reset, and account settings. Social auth (Google, GitHub, Facebook) via `django-allauth`.
- **`questions/`** — Core app. Questions have multiple `Answer` choices; users vote via `QuestionVotedByUser` (one vote per user per question per group). Questions can be scoped to a group or global. Contains both standard views (`views.py`) and AJAX endpoints (`views_ajax.py`).
- **`groups/`** — Group collaboration. Groups use slugs. Membership is managed through the `GroupMember` M2M junction table.

### Key Conventions

**User references**: Always use `get_user_model()` — never import `django.contrib.auth.models.User` directly.

**Python 2 string methods**: Models use `__unicode__` with `__str__` returning `unicode(self).encode('utf-8')`. This is intentional Python 2 compatibility.

**URL namespaces**: Questions routes use `namespace="questions"`, groups use `namespace="groups"`. The real Django admin is at `/simple2admin/` — `/admin/` is a honeypot.

**Authentication**: All main views require login via `@method_decorator(login_required, name='dispatch')` or `LoginRequiredMixin`. `ACCOUNT_EMAIL_VERIFICATION = "none"` is currently set (email verification code exists but is bypassed).

**Static/Media files**: Both are served from AWS S3 via `custom_storages.py`. `StaticStorage` handles `/static/`, `MediaStorage` handles `/media/`. Question images are stored under `QuestionImages/<user_id>/<random>/<random>/<filename>`.

**Markdown**: Question text and group descriptions are rendered through `misaka` (Markdown → HTML) and stored in `_html` fields (`question_html`). The `save()` method on `Question` also sanitizes `<` and `>` characters before rendering.

**Timezone**: `TimezoneMiddleware` (in `myproject/TimezoneMiddleware.py`) activates per-user timezone from `request.session['django_timezone']`.

**Forms**: Use `django-crispy-forms` with `bootstrap4` template pack (`CRISPY_TEMPLATE_PACK = 'bootstrap4'`).

### Templates

Global templates live in `myproject/templates/`. App-specific templates are in `myproject/<app>/templates/<app>/`. The base template is `templates/base.html` — it includes Bootstrap 4, jQuery, FontAwesome, Google Fonts, and the PWA service worker registration.

### CI

Travis CI (`.travis.yml`) runs Python 2.7 against PostgreSQL. The test script references `build_forum.sh` which does not exist in the repo — CI is currently broken.
