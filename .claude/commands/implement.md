# /implement Command Workflow

Description
The /implement command guides step-by-step development against the PRD and PLAN for the AI Research and LinkedIn Posts project. It ensures consistent structure, coding standards, and verification at each phase.

Workflow Steps
1) Read Specifications
- Open @docs/PRD.md for product requirements and acceptance criteria.
- Open @docs/PLAN.md for phased tasks and testing checkpoints.

2) Environment Preparation
- Copy @.env.example to .env and fill required values (AI_PROVIDER, API keys, secrets).
- Start services locally: make dev (spawns backend, worker, Redis, frontend).

3) Implement by Phases (follow @docs/PLAN.md)
- Phase 1: Create scaffolds (backend FastAPI, Celery worker, React app). Add linters/formatters. Implement auth.
- Phase 2: Add Publication Types CRUD (DB models, API, UI) and dashboard.
- Phase 3: Implement research_run_task, SSE logs, cancel endpoint, job status UI.
- Phase 4: Build results view, feedback API/UI, acceptance flow with AI-authored improvement notes.
- Phase 5: Implement post_generation_task, validation, proposals UI and retry.
- Phase 6: Implement .docx export endpoint and client download.
- Phase 7: Add scheduler (Celery Beat), budget enforcement, and concurrency guard.
- Phase 8: Add quality gates, structured logs, metrics, error handling, and security hardening.
- Phase 9: Prepare GCP deployment artifacts and run deployment.

4) Coding Conventions
- Follow key conventions in CLAUDE.md (Conventional Commits, code style, JSON logging, UUIDs, UTC).
- Keep prompts and provider configs versioned in backend/app/services/prompts/.

5) Testing and Verification
- Unit tests: run make test (ensure coverage >=90%).
- Integration tests: verify research and post generation flows with mocked providers.
- E2E tests: start app (make dev) and run Playwright scripts for the core workflow (create -> research -> accept -> posts -> export).
- AI evaluation checks: confirm topic count (3–10), mandatory citations, recency window, post character limits, and LinkedIn tone.

6) Documentation Updates
- After completing each phase, update checkboxes in @docs/PLAN.md.
- If requirements shift, update @docs/PRD.md accordingly and reference changes in commit messages.

7) Handover
- Ensure @Makefile, @docker-compose.yml, and @.env.example are accurate.
- Provide minimal runbook in README (start, test, deploy). Reference @docs/PRD.md and @docs/PLAN.md.
