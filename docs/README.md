# Documentation

An index of the project documentation. The overview documents are in English; most detailed plans and decision logs are in Ukrainian.

## Start here

| Document | What it covers |
|---|---|
| [../README.md](../README.md) | Project overview, setup, tests, structure |
| [schools.md](schools.md) | School verification flow, roles, data model, schools API |
| [pdf_pipeline/API.md](pdf_pipeline/API.md) | Game JSON API: endpoints, error format, rate limits |

## PDF → content pipeline (`education/pdf_pipeline/`)

| Document | What it covers |
|---|---|
| [GUIDE.md](pdf_pipeline/GUIDE.md) | Theory and architecture: what the scanned PDFs contain, OCR approaches, pipeline stages |
| [DECISIONS.md](pdf_pipeline/DECISIONS.md) | Why each technical choice was made |
| [REVIEW.md](pdf_pipeline/REVIEW.md) | The staff `/review/` page: review queue, filters, editing exercises |
| [BENCH.md](pdf_pipeline/BENCH.md) | OCR benchmark (character error rate against hand transcriptions) |
| [RUNS.md](pdf_pipeline/RUNS.md) | Log of pipeline runs on real textbooks |
| [TARASENKOVA_NOTES.md](pdf_pipeline/TARASENKOVA_NOTES.md) | Notes specific to the grade-6 textbook |
| [PLAN.md](pdf_pipeline/PLAN.md) | Step-by-step development plan (history) |

## Backend (`education/`, `game/`, `schools/`)

| Document | What it covers |
|---|---|
| [backend/DECISIONS.md](backend/DECISIONS.md) | Why the backend is split into three Django apps, and the domain boundaries |
| [backend/PLAN.md](backend/PLAN.md) | Refactoring plan: moving models between apps without data loss (history) |

## Frontend (`static/`, `education/templates/`)

| Document | What it covers |
|---|---|
| [frontend/README.md](frontend/README.md) | How the map works, running and updating tests, visual baselines |
| [frontend/DECISIONS.md](frontend/DECISIONS.md) | Design and implementation decisions |
| [frontend/PLAN.md](frontend/PLAN.md) | Development plan (history) |
| `frontend/design/` | Original design mock-ups |
| `frontend/baseline/` | Playwright reference screenshots (also used by CI) |
| `frontend/before/` | Screenshots of the UI before the redesign |

## Curriculum

| Document | What it covers |
|---|---|
| [mon_curriculum/PLAN.md](mon_curriculum/PLAN.md) | Plan for lessons that follow the official Ukrainian curriculum (МОН), with original AI-generated theory and exercises instead of textbook copies |
