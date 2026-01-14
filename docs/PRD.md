# Product Requirements Document (PRD)

Title: AI Research and LinkedIn Posts
Owner: Internal project
Document status: Draft v1.0

1. Overview and Value Proposition
- Goal: Provide an internal platform that continuously researches AI-related news and generates high-quality LinkedIn post proposals, enabling efficient content ideation and drafting.
- Value: Reduces manual research effort, ensures timely content aligned with recency, and streamlines drafting with consistent tone suitable for LinkedIn.
- Primary KPI: User feedback quality signals (explicit accept/reject/ratings and comments). No additional KPIs required.

2. Core Workflow
1) User creates a Publication Type: name, description, research instructions, frequency (weekly, bi-weekly, monthly, quarterly, yearly), day of release, optional per-run budget limit (USD).
2) Publication Type appears in dashboard; can be viewed, edited, or deleted.
3) From the Publication Type, user triggers Research. A background job runs an AI-guided research process across the web.
4) While research runs, the dashboard shows in-progress status with spinner. Detail view shows a loader with live AI logs and a Cancel button. User can navigate away without losing progress.
5) On completion, status becomes Research Completed. User opens results to view a list of 3–10 topics with titles; clicking a topic shows summary and source links.
6) User can give feedback and retry. Once accepted, the Publication Type description is updated by AI with appended notes on how to improve future searches based on the feedback.
7) User selects one or more researched topics and triggers Create Posts. A background job creates multiple LinkedIn post proposals per topic.
8) User gives feedback and can retry post generation.
9) User can download any proposal as a .docx file.

3. Functional Requirements
3.1 Users and Access
- Multiple internal users; no roles/permissions beyond authentication.
- Authentication: email/password with secure password hashing; session cookies or JWT (short-lived).

3.2 Publication Types
- Fields: id, owner_user_id, name, description, research_instructions, frequency (enum), release_day (weekday), last_run_at (nullable), default_budget_usd (nullable), created_at, updated_at, status.
- CRUD: create, read, update, delete from dashboard.
- Scheduling: support weekly, bi-weekly, monthly, quarterly, yearly; schedule runs on specified day; max 5 concurrent scheduled jobs platform-wide. Missed runs do not auto-catch-up.

3.3 Research Process
- Trigger: manual (button) or scheduled.
- Recency window: from last successful run to now; for first run, use the period implied by the configured frequency.
- Topic targets: 3–10 topics (hard cap 10). Stop early if budget limit is approached.
- Data acquisition: RSS feeds, public news/search APIs, and targeted site fetches. Query generation is AI-assisted using configured model.
- Processing pipeline: query synthesis -> retrieval -> deduplication and clustering (FAISS optional) -> summarization -> scoring -> topic selection -> citation assembly.
- Citations: each topic must provide at least one source with title and URL.
- Logs: high-granularity logs with milestones and token/cost usage estimates; streamed to UI.
- Budget control: optional USD limit per run; predicted/observed token usage converted to cost; stop gracefully and return best partial results if limit reached.
- Reliability: automatic retry up to 3 times on transient failures; idempotent by (publication_type_id, recency_window_start, recency_window_end) key; cancelable by user.

3.4 Results, Feedback, and Learning
- Results view: list of topics with title, summary (150–300 words), key points, and source links.
- Feedback: per topic and per run; capture rating (up/down or 1–5), tags (off-topic, outdated, duplicate, low quality, too generic), and free-text comments.
- Acceptance: when user accepts results, system appends AI-authored improvement notes to the Publication Type description, incorporating user feedback and observed gaps.

3.5 Post Generation
- Trigger: select one or more topics -> Create Posts (async job).
- Output: multiple proposals per topic (default 3), each with:
  - Content tuned for LinkedIn tone/voice (professional, engaging, value-driven; appropriate emojis/hashtags; clear CTA when sensible)
  - Character count <= 3,000 (LinkedIn hard limit)
  - Optional variants: different hooks, structures, and CTA styles
- Feedback: accept/reject/rate per proposal with retry option.

3.6 Export/Download
- Format: Microsoft Word .docx (no custom template required).
- Content: selected proposal content with metadata (topic title, date, sources).
- File naming: {publicationName}_{topicSlug}_{YYYYMMDD}_{variant}.docx
- Emoji support: ensure UTF-8 handling and font fallback in .docx.

3.7 Dashboard and Job UX
- Dashboard shows Publication Types with current status; in-progress items display a spinner and percentage.
- Job detail view streams live logs and offers Cancel; upon cancel, mark run as Canceled and stop workers.
- After completion, show summary stats: topics found, tokens used, estimated cost, duration.

3.8 Administration and Settings
- AI Providers: select GPT-5 family or Gemini 3 family; per-project default via environment variables.
- Cost model: configurable per-provider token pricing table; usage tracking per run.

4. Non-Functional Requirements
- Performance: background job start < 5 seconds; UI interactions remain responsive during jobs.
- Reliability: automatic retries (up to 3); idempotent run keys; at-least-once job delivery with safe dedup.
- Availability: single environment; acceptable brief outages during deploys.
- Security: hashed passwords (bcrypt/argon2), HTTPS in production, secure cookies; secrets via environment variables.
- Observability: structured JSON logs; per-job metrics (duration, topics, tokens, cost, retries); error tracing.
- Data retention: standard defaults—retain Publication Types, runs, topics, posts, logs, and feedback for 365 days; manual purge per Publication Type on request.
- Accessibility: keyboard navigable; basic contrast and ARIA attributes.

5. User Stories and Acceptance Criteria
US1 Create Publication Type
- As an internal user, I can create a Publication Type with name, description, research instructions, frequency, release day, and optional budget.
- Acceptance: form validations; record persists; appears on dashboard.

US2 Manage Publication Types
- As a user, I can view, edit, and delete Publication Types from the dashboard.
- Acceptance: edits persist; delete requires confirmation; deletion blocks if a job is currently running.

US3 Trigger and Observe Research
- As a user, I can start research and see a spinner on the dashboard; entering the item shows logs and a Cancel button.
- Acceptance: job enters Running; logs stream; Cancel stops the job and marks it Canceled.

US4 Research Results and Feedback
- As a user, I see 3–10 topics with titles, summaries, and sources; I can give feedback and retry.
- Acceptance: each topic includes at least one source URL; retries enforce budget and recency rules.

US5 Accept Results and Improve Description
- As a user, when I accept the research set, the Publication Type description is appended with AI-authored improvement notes based on my feedback.
- Acceptance: description updated with a dated “Improvement Notes” section; audit entry recorded.

US6 Generate LinkedIn Posts
- As a user, I select topics and trigger post generation; I can give feedback and retry.
- Acceptance: at least one proposal per selected topic; content complies with LinkedIn tone and character limits.

US7 Download as Word
- As a user, I can download any proposal as a .docx file with correct filename and emoji preserved.
- Acceptance: downloaded file opens in Word; text and emojis render correctly.

US8 Budget Limit
- As a user, I can set a USD budget per run; research stops if limit is approached/exceeded and partial results are returned.
- Acceptance: budget respected; warning displayed when nearing limit.

6. Technical Specifications
6.1 Architecture
- Web App (React/TS) -> Backend API (FastAPI) -> Celery Workers (Redis broker) -> External sources and AI providers.
- SQLite database for persistence; optional FAISS indices for dedup and clustering.
- Scheduling via Celery Beat; max 5 concurrent scheduled jobs enforced in backend.
- Live logs via Server-Sent Events (SSE) with long-poll fallback.

6.2 API Endpoints (v1, indicative)
- Auth: POST /auth/register, POST /auth/login, POST /auth/logout
- Publication Types: GET/POST /publication-types; GET/PATCH/DELETE /publication-types/{id}
- Scheduling: POST /publication-types/{id}/schedule/test-run (manual trigger)
- Research: POST /publication-types/{id}/research; GET /research-runs/{id}; POST /research-runs/{id}/cancel; GET /research-runs/{id}/logs (SSE)
- Topics: GET /research-runs/{id}/topics; GET /topics/{id}
- Feedback: POST /feedback (topic or proposal target)
- Accept Results: POST /research-runs/{id}/accept
- Post Generation: POST /topics/batch/{ids}/generate-posts; GET /post-runs/{id}; GET /topics/{id}/proposals
- Exports: GET /proposals/{id}/export.docx
- Settings: GET/PUT /settings/ai-provider; GET /usage/summary

6.3 Data Model (simplified)
- users(id, email, password_hash, created_at)
- publication_types(id, user_id, name, description, research_instructions, frequency, release_day, last_run_at, default_budget_usd, status, created_at, updated_at)
- research_runs(id, publication_type_id, status, recency_from, recency_to, started_at, completed_at, error, token_usage, cost_usd, log_ref)
- topics(id, research_run_id, title, summary, sources_json, vector, score, created_at)
- feedback(id, target_type, target_id, user_id, rating, tags_json, comment, created_at)
- post_generation_runs(id, status, started_at, completed_at, error, token_usage, cost_usd)
- post_proposals(id, topic_id, run_id, content, char_count, hashtags_json, emoji_count, quality_checks_json, created_at)
- files(id, proposal_id, path, created_at)

6.4 Background Jobs
- research_run_task: orchestrates retrieval, dedup, summarization; streams logs; enforces topic cap and budget; retries up to 3.
- post_generation_task: creates multiple proposals per topic; validates tone/length; retries up to 3.
- beat scheduler: enqueues runs per Publication Type frequency and day; global concurrency cap 5.

6.5 AI Provider Abstraction
- Providers: GPT-5 family, Gemini 3 family; selected via environment (AI_PROVIDER=gpt|gemini).
- Fallback: optional provider fallback if primary fails (respecting budget and retry limits).
- Prompt management: versioned prompt templates in repo; include system prompts for tone and citation policy.

6.6 Cost Tracking
- Track tokens and estimated cost per run and per proposal; display summary post-run.
- Budget enforcement: hard stop with partial results if projected cost exceeds limit.

6.7 Quality Gates
- Research: 3–10 topics; each with >=1 source; recency window compliance; deduplication within run.
- Posts: <=3,000 chars; LinkedIn-appropriate tone; include optional emojis/hashtags; no hallucinated claims beyond sources.

6.8 Export Implementation
- Library: python-docx.
- Content: proposal text, topic title, date, sources; UTF-8 handling for emojis.
- File naming: {publicationName}_{topicSlug}_{YYYYMMDD}_{variant}.docx

6.9 Observability
- JSON logs with correlation-id per run; metrics: run duration, topics, tokens, cost, retries, failures.
- Error reporting: aggregated error summaries per day.

6.10 Constraints and Out of Scope
- No auto-publishing to LinkedIn; proposals only.
- Single environment; no CI/CD pipeline.
- Compliance: internal use; minimal restrictions assumed as provided.
