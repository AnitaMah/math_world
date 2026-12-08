# Math World 🌍➗

[![tests](https://github.com/AnitaMah/math_world/actions/workflows/tests.yml/badge.svg)](https://github.com/AnitaMah/math_world/actions/workflows/tests.yml)
[![frontend](https://github.com/AnitaMah/math_world/actions/workflows/frontend.yml/badge.svg)](https://github.com/AnitaMah/math_world/actions/workflows/frontend.yml)

**A gamified maths learning platform for Ukrainian school students (grades 5–6).**
Lessons from real school textbooks become an interactive map of islands. Each lesson is a stop on the path, every exercise is checked automatically, and students collect points, stars and streaks.

> 🇩🇪 **Kurz auf Deutsch:** Lernplattform für Mathematik (Klassen 5–6, ukrainischer Lehrplan) mit
> Spielmechanik. Backend in Django, eigene PDF-Pipeline (OCR + Vision-LLM), die Schulbücher in
> strukturierte Aufgaben mit automatischer Antwortprüfung umwandelt, JSON-API, Schulverwaltung mit
> Verifizierung und Rollen, über 650 automatisierte Tests.

| World | Grade map | Lesson |
|---|---|---|
| ![World](docs/frontend/baseline/world-desktop-linux.png) | ![Map](docs/frontend/baseline/map-desktop-linux.png) | ![Lesson](docs/frontend/baseline/play-desktop-linux.png) |

## Features

- **Learning map & game**: grade → section → paragraph → lesson; points by difficulty, stars and a daily streak. Students can play as a guest (session) or with an account.
- **Automatic answer checking**: numbers including decimal commas, fractions and mixed numbers (`3,5`, `3/4`, `2 1/3`). Free-text solutions can be checked by an LLM, with a daily limit.
- **PDF → structured content pipeline**: OpenCV preprocessing, Tesseract OCR, layout and structure detection, difficulty markers, exercises with sub-items, answers and figures. A Vision-LLM (Gemini) fixes low-confidence text. Output is validated against a JSON schema and imported idempotently (SHA-256 per textbook, import journal, automatic DB backup before each import).
- **Human review workflow**: a staff page at `/review/` with an audit log of manual edits. The log can be exported and re-applied to a fresh database.
- **Schools & roles**: schools register with their official number. A platform admin verifies them, and a verified school then manages its own teachers. See [docs/schools.md](docs/schools.md).
- **JSON API without DRF**: one consistent error format, rate limiting on answer checks, and answers are never exposed by GET endpoints.

## Architecture

```
 Textbook PDF ──► pdf_pipeline ──► JSON (schema-validated) ──► importers ──► SQLite / PostgreSQL
                  OCR · layout ·                                                   │
                  Vision-LLM fix                                                   ▼
                                       Django apps:  education (catalog, review, API)
                                                     game      (progress, points, streaks)
                                                     schools   (schools, roles, staff)
                                                           │
                                                           ▼
                                  Templates + vanilla JS (ES modules) — no build step
```

Three Django apps, split by domain. `game` depends on the catalog in one direction only, and `schools` has no foreign key into it at all. The reasoning is in [docs/backend/DECISIONS.md](docs/backend/DECISIONS.md).

## Tech stack

| Area | Tools |
|---|---|
| Backend | Python 3, Django 5.2, SQLite (PostgreSQL-ready through the Django ORM) |
| Content pipeline | PyMuPDF, OpenCV, Tesseract OCR, RapidFuzz, JSON Schema, Google Gemini API |
| Frontend | Django templates, vanilla JavaScript (ES modules), CSS design tokens, service worker |
| Testing | Django `TestCase` / `unittest` (650+ tests), Node `node --test`, Playwright visual tests |
| CI | GitHub Actions: all Python tests; JS unit tests, UI tests and visual snapshot comparison |

## Getting started

```bash
git clone https://github.com/AnitaMah/math_world.git
cd math_world
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                    # then set SECRET_KEY
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver                              # http://127.0.0.1:8000/
```

For production set `DEBUG=False`, a real `SECRET_KEY` and `ALLOWED_HOSTS`, otherwise the app refuses to start. Then run `python manage.py collectstatic`.

Optional content pipeline: `pip install -r requirements-pipeline.txt -r requirements-llm.txt`, then install Tesseract with the Ukrainian language pack.

## Tests

The full test suite also imports the PDF pipeline, so install its packages first:

```bash
pip install -r requirements-pipeline.txt
python manage.py test                     # backend, pipeline, schools, game
python tools/frontend/run_tests.py        # JS + UI + visual tests (Linux/CI: make frontend-test)
```

Tests that need a real textbook PDF or Tesseract are skipped automatically when those are not available.

## Project structure

```
education/            curriculum catalog + PDF import + review (the core app)
  models.py            textbooks, sections, exercises, content blocks
  api/                 catalog JSON API
  views/               UI and review views
  services.py          answer checking
  review.py            manual review workflow
  pdf_pipeline/        PDF → JSON (OCR, layout, structure, vision, validation)
  importers/           JSON → database
  management/commands/ import, export, backup/restore, review tools
game/                 player progress, points, stars, streaks
schools/              schools, roles, staff management
static/               CSS tokens, JS modules, service worker
docs/                 documentation (see below)
tools/frontend/       JS unit tests and Playwright visual tests
tools/llm/            optional LLM content-generation helpers
```

## Documentation

An overview of all documents is in **[docs/README.md](docs/README.md)**. The main ones:

| Topic | Document |
|---|---|
| Game JSON API | [docs/pdf_pipeline/API.md](docs/pdf_pipeline/API.md) |
| Schools & roles | [docs/schools.md](docs/schools.md) |
| PDF recognition pipeline | [docs/pdf_pipeline/GUIDE.md](docs/pdf_pipeline/GUIDE.md) |
| Frontend (map, tests, visual baselines) | [docs/frontend/README.md](docs/frontend/README.md) |
| Design decisions | [backend](docs/backend/DECISIONS.md) · [frontend](docs/frontend/DECISIONS.md) · [pipeline](docs/pdf_pipeline/DECISIONS.md) |

Most detailed docs are written in Ukrainian.

## Copyright note

The textbooks used to build the content are protected by copyright and are **not** part of this repository: no PDFs, no transcriptions of their pages and no database. The repository contains only source code. To run the pipeline you need your own legally obtained copy of a textbook.

## Author

Anita Makhovyk · [github.com/AnitaMah](https://github.com/AnitaMah)
