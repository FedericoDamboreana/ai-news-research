# AI Research and LinkedIn Posts

One-line description: Internal platform that researches AI news on the web and produces LinkedIn post proposals.

Tech stack
- Frontend: React + TypeScript (Vite)
- Backend: Python (FastAPI)
- Background processing: Celery workers + Redis broker
- Database: SQLite (single environment)
- Vector store (optional): FAISS for deduplication and clustering
- AI providers: GPT-5 family or Gemini 3 family (configurable abstraction)
- Search/data acquisition: RSS feeds, NewsAPI/Bing Custom Search (optional), direct site fetch
- Hosting: GCP (single VM via Docker Compose); local dev with Docker Compose
- Auth: Internal users, no roles (email/password, session cookies)

Commands
- Dev
  - make dev — start backend API, worker, Redis, and frontend in watch mode
- Build
  - make build — build Docker images for frontend, backend, and worker
- Test
  - make test — run unit, integration, and e2e test suites with coverage
- Deploy
  - make deploy — deploy to GCP single VM using docker-compose (no CI/CD)

Project structure
- /frontend — React/TS app (Vite), UI components, pages, services
- /backend — FastAPI app, domain modules, Celery tasks, repositories
- /backend/app/api — REST endpoints (v1)
- /backend/app/workers — Celery tasks for research and post generation
- /backend/app/services — AI provider adapters, search, summarization
- /backend/app/db — SQLite models, migrations/seeds
- /docs — PRD and implementation plan
- /.claude/commands — command workflows for Claude Code
- /scripts — helper scripts for dev/test/deploy
- docker-compose.yml — local and prod orchestration (single env)
- Makefile — unified commands

Key conventions
- Repository: single repo, trunk-based with short-lived feature branches
- Commits: Conventional Commits (feat:, fix:, chore:, docs:, test:, refactor:, perf:)
- Code style: Python (black, isort, flake8, mypy), Frontend (ESLint + Prettier)
- Types: TypeScript strict mode; mypy for Python type checks
- IDs: UUIDv4; Timestamps: UTC ISO-8601; Currency: USD
- Logging: JSON structured logs; correlation-id per request/job
- Environments: single environment (no staging/prod split)
- Schedules: weekly, bi-weekly, monthly, quarterly, yearly; max 5 concurrent scheduled jobs
- Async jobs: automatic retry up to 3 times; cancelable; idempotent by run key
- Budget: per-run USD limit; stop gracefully if forecasted cost exceeds limit

Testing requirements
- Unit tests, integration tests, end-to-end tests (Playwright)
- AI evaluation checks: topic count (3–10), mandatory citations, recency window, LinkedIn tone/length
- Coverage: >=90% lines/functions across frontend and backend
- Test data: fixtures and mocks for external APIs/AI providers (recorded/cassette where possible)
- Performance checks: background job startup < 5s; UI remains responsive during jobs

Don’t / avoid
- Do not auto-publish to LinkedIn (generate proposals only)
- Do not exceed 10 topics per research run
- Do not continue without source citations for each topic
- Do not exceed user-configured budget limit
- Do not block UI while jobs run; never lose job progress
- Do not store secrets in repo; use environment variables

Important files
- @docs/PRD.md — Product Requirements Document
- @docs/PLAN.md — Implementation Checklist
- @.claude/commands/implement.md — /implement workflow guide
- @backend/app/main.py — FastAPI entry point
- @backend/app/workers/tasks.py — Celery tasks
- @backend/app/services/ai_provider.py — AI provider abstraction
- @backend/app/services/research_pipeline.py — research orchestration
- @backend/app/services/post_generation.py — LinkedIn post generation
- @backend/app/db/models.py — SQLite models
- @frontend/src/App.tsx — app shell
- @frontend/src/pages/Dashboard.tsx — main dashboard
- @frontend/src/pages/PublicationType.tsx — publication type detail
- @frontend/src/pages/JobLogs.tsx — live logs and cancel
- @Makefile — command shortcuts
- @docker-compose.yml — service orchestration
