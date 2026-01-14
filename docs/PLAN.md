# Implementation Plan and Checklist

Scope: AI Research and LinkedIn Posts
Owner: Engineering

Phase 1 — Project Setup and Scaffolding
- [ ] Initialize monorepo structure (frontend, backend, worker, docs, scripts)
- [ ] Backend FastAPI scaffolding with health endpoint
- [ ] Celery + Redis setup; worker container
- [ ] Frontend React + TypeScript (Vite) scaffold
- [ ] Makefile, docker-compose.yml, .env.example
- [ ] Linters/formatters: black, isort, flake8, mypy, ESLint, Prettier
- [ ] Auth basics: register/login/logout (email/password)
- Testing checkpoint
  - [ ] Unit tests for health/auth
  - [ ] Lint/typecheck pass

Phase 2 — Publication Types CRUD and Dashboard
- [ ] DB models and migrations for publication_types
- [ ] API: create/read/update/delete Publication Types
- [ ] UI: Dashboard list + create/edit/delete forms
- [ ] Frequency/day fields and validation
- Testing checkpoint
  - [ ] API integration tests for CRUD
  - [ ] UI e2e for create/edit/delete

Phase 3 — Research Job Backend with Logs and Progress
- [ ] Celery task: research_run_task skeleton
- [ ] Research pipeline: query synthesis, retrieval adapters (RSS/NewsAPI/Bing), dedup (FAISS optional), summarization
- [ ] SSE endpoint for log streaming; cancel endpoint
- [ ] DB models for research_runs and topics
- [ ] Dashboard: in-progress status with spinner and percent
- [ ] Job detail page: live logs + Cancel
- Testing checkpoint
  - [ ] Worker unit tests (pipeline stages with mocks)
  - [ ] Integration test: enqueue -> run -> results
  - [ ] E2E: start research, observe logs, complete

Phase 4 — Results View, Feedback, Acceptance and Learning
- [ ] Results page: list topics (title, summary, sources)
- [ ] Feedback API and UI (rating, tags, comments)
- [ ] Accept results: append AI-authored improvement notes to description
- [ ] Update Publication Type description safely with audit trail
- Testing checkpoint
  - [ ] Tests for feedback persistence and acceptance flow
  - [ ] Content check: each topic has >=1 source

Phase 5 — Post Generation Job and Validation
- [ ] Celery task: post_generation_task (multi-variant)
- [ ] API/UI: select topics and Create Posts
- [ ] Tone/character limit validators; optional emoji/hashtag insertion
- [ ] Proposals listing with feedback and retry
- Testing checkpoint
  - [ ] Unit tests: validators and template prompts
  - [ ] Integration: generate posts for sample topics

Phase 6 — Export to Word (.docx)
- [ ] Export endpoint for single proposal (.docx)
- [ ] python-docx template assembly; emoji preservation checks
- [ ] File naming convention
- Testing checkpoint
  - [ ] Download opens in Word; metadata correct

Phase 7 — Scheduling and Budgets
- [ ] Celery Beat schedules per Publication Type frequency/day
- [ ] Global concurrency guard (max 5 scheduled jobs)
- [ ] Per-run budget limit (USD); token-to-cost estimation
- [ ] Stop-on-budget with partial results and notice
- Testing checkpoint
  - [ ] Schedule integration tests
  - [ ] Budget enforcement tests

Phase 8 — Quality Gates, Observability, and Hardening
- [ ] Quality checks: topic count (3–10), citations mandatory
- [ ] Logging: structured JSON; correlation IDs
- [ ] Metrics: duration, topics, tokens, cost, retries
- [ ] Error handling and retry policies reviewed
- [ ] Security pass: password hashing, HTTPS config, secrets via env
- Testing checkpoint
  - [ ] Coverage >=90% across frontend/backend
  - [ ] E2E: full workflow from create -> research -> accept -> posts -> export

Phase 9 — Deployment (GCP Single VM)
- [ ] Provision VM with Docker and persistent disk for SQLite
- [ ] Environment variables and secrets configured
- [ ] Deploy via docker-compose; HTTPS termination
- [ ] Runbook and rollback steps
- Testing checkpoint
  - [ ] Smoke tests in prod env
  - [ ] Monitoring dashboard sanity

File Checklist
- [ ] @docs/PRD.md
- [ ] @docs/PLAN.md
- [ ] @.claude/commands/implement.md
- [ ] @docker-compose.yml
- [ ] @Makefile
- [ ] @.env.example
- [ ] @backend/app/main.py
- [ ] @backend/app/workers/tasks.py
- [ ] @backend/app/services/ai_provider.py
- [ ] @backend/app/services/research_pipeline.py
- [ ] @backend/app/services/post_generation.py
- [ ] @backend/app/db/models.py
- [ ] @frontend/src/App.tsx
- [ ] @frontend/src/pages/Dashboard.tsx
- [ ] @frontend/src/pages/PublicationType.tsx
- [ ] @frontend/src/pages/JobLogs.tsx

Quick Commands Reference
- Dev: make dev
- Backend tests: make test BACKEND=1
- Frontend tests: make test FRONTEND=1
- Lint/format: make lint && make format
- Type check: make typecheck
- Build images: make build
- Deploy: make deploy
