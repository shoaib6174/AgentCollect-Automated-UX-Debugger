# AgentCollect Automated UX Bug Detector — Implementation Plan

## Context

AgentCollect runs PostHog on debtor-facing pages (payment, dispute) and a client dashboard (case management, reports). Users currently discover UX problems only after someone reports them. The goal is to detect silent UX bugs automatically from PostHog data before a report arrives.

A "bug" here is rarely a crash. It is a button that does nothing, a control clicked repeatedly in frustration, a flow that is abandoned, or a page the user cannot complete. These failures are **silent** — they do not raise error events. The detector must infer them from user behavior.

This plan covers Stage 1: a detector built on PostHog **event stream + metadata only**. Stage 2 (raw replay data) is a documented extension path, not part of the initial build.

## Assumptions

These are assumptions made because they were not finalized. They should be validated before implementation begins.

- **Tech stack:** Python 3.12+ for the pipeline, PostgreSQL for storage, FastAPI for the tracker API, Jinja2 for the minimal UI, Docker + Docker Compose for local development.
- **Deployment:** A containerized cron-like scheduler for daily runs and an HTTP endpoint to trigger post-deployment runs.
- **Scale:** Target 10k–100k sessions/day. Design should not require distributed systems at this scale.
- **PostHog access:** API key and project ID will be available; ingestion will use the PostHog Query API or Events API.
- **Custom events:** None are required. Funnels are defined from URLs, autocapture clicks, and element selectors.
- **Issue tracker scope:** Minimal viable UI — list issues, detail view with evidence, status buttons (`open`, `confirmed_bug`, `false_positive`, `needs_investigation`), notes field, and a link to the PostHog replay.
- **Privacy:** Stage 1 touches only metadata. PII handling is documented for Stage 2.

## Goal

Build a daily-batch pipeline that turns PostHog event streams into a human-verifiable issue tracker of silent UX bugs. The first version proves the alerting/triage loop. Later versions add richer replay-based evidence.

## Acceptance criteria

Acceptance criteria are validated against **known fixtures and operational behavior**, not live bug volume.

1. **Detector correctness on fixtures**
   - Given a synthetic fixture representing an abandoned payment flow, the system creates exactly one `abandoned_flow` issue with the correct session and funnel.
   - Given a synthetic fixture representing a clean, completed flow, the system creates zero issues for that session.
   - Each primary detector has at least one positive and one negative fixture test.

2. **Operational correctness**
   - A daily run over a 24-hour window completes in under 30 minutes for the target scale.
   - A failed PostHog API call is retried at least 3 times with exponential backoff before the run is marked `failed` or `partial`.
   - Re-running the same window does not create duplicate issues.
   - An invalid funnel config produces a warning and skips only that funnel; the rest of the run continues.

3. **Triage usability**
   - Every issue in the tracker shows: issue type, severity, funnel, evidence list, and a direct PostHog replay link.
   - A reviewer can change an issue status or add a note in no more than two interactions.
   - The tracker lists issues with filters for status, funnel, severity, and date range.

4. **Extensibility**
   - Adding a new detector requires creating one file and registering it in a list; no changes to ingestion, aggregation, or tracker UI are needed.
   - Adding a new funnel requires editing a config file or API call; no code deployment is needed.

## Recommended approach

A modular Python pipeline inside a single deployable unit. The modules have clean boundaries so that richer data sources (e.g., raw replay) can replace or augment individual modules without a rewrite.

### Architecture

```
PostHog API
    ↓
Ingestion (fetch + normalize events)
    ↓
Session Builder (group events into sessions)
    ↓
Signal Detectors (pluggable)
    ↓
Evidence Aggregator (score + deduplicate)
    ↓
Issue Tracker (API + minimal UI)
    ↓
Baseline Store + Feedback Loop
```

### Components

| Component | Responsibility |
|---|---|
| **Config / Funnel Registry** | Declarative funnel definitions (URL regex, element selectors, autocapture events). No code changes needed to add a flow. |
| **Ingestion** | Pull events from PostHog for a time window, normalize into an internal schema, handle retries and pagination. |
| **Session Builder** | Group events by `session_id`, compute session metadata (duration, pages, entry/exit). |
| **Signal Detectors** | Pluggable detectors that emit structured evidence. Each implements `detect(session, context) -> List[SignalEvidence]`. |
| **Evidence Aggregator** | Combine signals per session into one candidate issue, score severity, prevent duplicates. |
| **Issue Tracker** | API and minimal UI for triage: list, filter, view evidence, change status, add notes, open PostHog replay. |
| **Baseline Store** | Daily aggregates of funnel completion and signal rates. Used for anomaly scoring and before/after deployment comparisons. |
| **Scheduler / Runner** | Orchestrates a full run for a given window. Triggered daily and on deployment. |

## Signal detectors (Stage 1)

Priority order:

1. **Abandoned flow** — user enters a funnel but does not reach the success step within the configured timeout.
2. **Rage / dead click** — rapid repeated clicks on one element, or a click with no follow-up action within ~3 seconds.
3. **Repeated submission** — the same form or button action triggered multiple times in one session.
4. **Slow progress / hesitation** — time between funnel steps far exceeds the historical baseline.
5. **Back-and-forth navigation** — repeated pageview sequences like A → B → A → B within a session.
6. **Unexpected exit page** — session ends on a page that normally leads forward.
7. **Multiple failed funnel starts** — same funnel entered multiple times without completion.
8. **Help-seeking during flow** — support/help links clicked between funnel steps.

These are chosen because they can all be inferred from event timestamps, page URLs, and autocapture click events.

## Detector scenarios

Each detector is specified with a concrete `Given / When / Then` scenario.

### Abandoned flow
**Given** a session has a pageview for `/payment/start`  
**And** the session does not have a pageview for `/payment/confirmation` within 600 seconds  
**When** the daily run completes  
**Then** one `abandoned_flow` issue is created for that session with severity `high`

### Rage / dead click
**Given** a session has three autocapture click events on `[data-uxd='submit-payment']` within 2 seconds  
**And** no navigation or successful form submission follows within 3 seconds  
**When** the daily run completes  
**Then** one `rage_dead_click` issue is created with the element selector and click count in evidence

### Repeated submission
**Given** a session has two or more autocapture submit events on `[data-uxd='dispute-form']`  
**When** the daily run completes  
**Then** one `repeated_submission` issue is created with the submission count

### Slow progress / hesitation
**Given** a session reaches `/payment/start` and then `/payment/details`  
**And** the time between those two steps exceeds the 95th percentile baseline by 200%  
**When** the daily run completes  
**Then** one `slow_progress` issue is created with the observed and expected durations

### Back-and-forth navigation
**Given** a session visits `/payment/start`, then `/payment/details`, then `/payment/start` again within 60 seconds  
**When** the daily run completes  
**Then** one `back_forth_navigation` issue is created with the repeated page sequence

### Unexpected exit page
**Given** a session enters the payment funnel  
**And** the last pageview in the session is `/payment/start` rather than `/payment/confirmation` or any known fallback page  
**When** the daily run completes  
**Then** one `unexpected_exit` issue is created with the exit URL

### Multiple failed funnel starts
**Given** a session has two or more pageviews for `/payment/start`  
**And** no `/payment/confirmation` pageview occurs  
**When** the daily run completes  
**Then** one `failed_funnel_starts` issue is created with the restart count

### Help-seeking during flow
**Given** a session is inside the dispute funnel  
**And** the user clicks a help link or opens the support chat  
**When** the daily run completes  
**Then** one `help_seeking` issue is created with the help element and funnel step

## Stage 2 extension for richer root-cause evidence

Stage 1 detects **symptoms** (abandoned flow, repeated clicks). It cannot explain **why** a user struggled. For example, a color-blind user may abandon a payment flow because they cannot see a low-contrast button. Stage 1 would flag the abandoned flow, but a human reviewer would need to watch the replay to discover the accessibility issue.

When raw replay data becomes available and privacy/compliance allows, the architecture extends by adding a replay ingestion module and new detectors:

| Stage 2 detector | Evidence it adds |
|---|---|
| **Visible but ignored element** | Button or link was rendered in viewport but never hovered or clicked. |
| **Scroll-past interactive element** | User scrolled past a required button multiple times. |
| **Hover near but no click** | Cursor moved near an element but did not interact. |
| **Layout shift** | DOM element positions changed unexpectedly during the session. |
| **Focus trap** | Keyboard focus did not move to the expected next element. |

The existing funnel config remains the trigger. The replay module enriches the evidence object attached to the same issue.

## Data models

### `FunnelConfig`
- `id`, `name`, `description`
- `steps`: JSON ordered list of step definitions (URL regex or element selector)
- `completion_url_regex`: regex indicating success
- `abandonment_threshold_seconds`: timeout before a started funnel is abandoned
- `is_active`
- `schema_version`: integer incremented when step definitions change

### `Run`
- `id`, `status` (`running`, `completed`, `failed`, `partial`)
- `window_start`, `window_end`
- `started_at`, `finished_at`
- `sessions_processed`, `issues_created`
- `error_log`

### `Issue`
- `id`, `run_id`, `funnel_config_id`
- `session_id`, `distinct_id` (hashed)
- `issue_type`, `severity_score`
- `status`, `notes`
- `replay_url`

### `SignalEvidence`
- `id`, `issue_id`
- `signal_type`, `description`
- `event_ids`: JSON list of supporting PostHog event ids
- `timestamp`, `metadata`: detector-specific context (element selector, click count, etc.)

### `Baseline`
- `id`, `funnel_config_id`, `signal_type`, `date`
- `session_count`, `signal_count`, `rate`
- `rolling_mean`, `rolling_std`

## Production quality metrics

These metrics are tracked in production to verify the detector remains useful.

| Metric | Definition | Target / Review cadence |
|---|---|---|
| **Run success rate** | `% of runs that complete with status completed` | ≥99% weekly |
| **Run duration** | Wall-clock time for a daily run | <30 minutes for 24h window |
| **Detector precision** | `% of open issues later marked `confirmed_bug` or `needs_investigation`` | ≥50% at launch, reviewed weekly |
| **False-positive rate** | `% of issues marked `false_positive`` | ≤30% at launch, reviewed weekly |
| **Recall proxy** | `% reduction in user-reported UX bugs within 14 days of a deployment` | Trending down over time |
| **Time to triage** | Median time from issue creation to status change | <2 business days |
| **Config health** | `% of active funnel configs that matched at least one session in the last 7 days` | 100%; alert if any funnel drops to 0 unexpectedly |
| **Evidence completeness** | `% of issues with non-empty evidence and a valid replay URL` | 100% |

## Critical files to create

- `pyproject.toml`
- `docker-compose.yml`
- `src/agentcollect/config.py`
- `src/agentcollect/db.py`
- `src/agentcollect/models.py`
- `src/agentcollect/ingestion/posthog_client.py`
- `src/agentcollect/ingestion/fetch_events.py`
- `src/agentcollect/pipeline/session_builder.py`
- `src/agentcollect/pipeline/detectors/base.py`
- `src/agentcollect/pipeline/detectors/abandoned_flow.py`
- `src/agentcollect/pipeline/detectors/rage_dead_clicks.py`
- `src/agentcollect/pipeline/evidence.py`
- `src/agentcollect/pipeline/aggregator.py`
- `src/agentcollect/api/main.py`
- `src/agentcollect/api/issues.py`
- `src/agentcollect/scheduler/runner.py`
- `src/agentcollect/baseline/store.py`

## Implementation milestones

### Milestone 1 — Scaffold
- Python project with `pyproject.toml`, `pytest`, `ruff`, `mypy`
- Docker Compose with app + PostgreSQL
- Alembic migrations
- Health-check endpoint

### Milestone 2 — Data layer
- Settings, database connection, ORM models
- Seed funnel config for payment and dispute flows
- Admin CLI to list/create funnel configs

### Milestone 3 — Ingestion and sessions
- PostHog API client with retries, pagination, rate-limit handling
- Fetch events for a window and filter by configured URLs
- Group events into sessions with funnel context

### Milestone 4 — MVP detectors
- Abandoned flow detector
- Rage / dead click detector
- Unit tests with synthetic fixtures matching the detector scenarios

### Milestone 5 — Aggregation and issues
- Evidence dataclass
- Aggregator that creates one issue per (session, funnel, issue_type)
- Severity scoring and replay URL generation
- Deduplication by `(session_id, funnel_config_id, issue_type, run_date)`

### Milestone 6 — Tracker API and UI
- FastAPI routes for issues, funnels, and runs
- Minimal Jinja2 UI: issues table, detail view, status buttons, notes, replay link

### Milestone 7 — Scheduler
- Runner that orchestrates a full pipeline run
- Daily cron trigger
- HTTP endpoint for post-deployment runs
- Run status logging

### Milestone 8 — Additional detectors
- Repeated submissions, slow progress, back-and-forth navigation, unexpected exit, failed funnel starts, help-seeking

### Milestone 9 — Baseline and feedback loop
- Daily baseline computation
- Severity adjustment when signal rates deviate from baseline
- Confirmed/false-positive labels feed into threshold tuning

### Milestone 10 — Hardening
- Structured logging, metrics, health probes
- Secrets management, data retention policy
- README and runbooks

## Error handling

| Failure mode | Strategy |
|---|---|
| PostHog API rate-limited or down | Exponential backoff, retries, pagination; mark run as `partial` or `failed` if window cannot be completed. |
| Funnel config references missing URLs/events | Log warning, skip that funnel, surface config health alert in tracker. |
| Duplicate candidate issues | Idempotency key = `hash(session_id + funnel_id + issue_type + run_date)`. Re-running does not create duplicates. |
| No baseline for anomaly detector | Skip anomaly scoring for the first N days; known-proxy detectors still run. |
| False positives | Expected. Tracker captures `false_positive` status for threshold tuning. |
| Privacy / PII | Ingest only needed fields; hash `distinct_id`; document retention policy for Stage 2. |
| Run exceeds timeout | Mark run as `failed`, alert operator, preserve already-processed issues. |

## Testing strategy

| Layer | Approach |
|---|---|
| **Unit** | Synthetic JSON fixtures for every detector scenario; assert each detector emits expected evidence. |
| **Integration** | Mock PostHog API response; run full pipeline; assert expected `Issue` and `SignalEvidence` rows in test database. |
| **API** | `TestClient` with test PostgreSQL container; test list, filter, and status-update endpoints. |
| **Scheduler smoke** | Trigger runner over a 1-hour window; verify `Run` record and issue counts. |
| **UI / E2E** | Manual QA or Playwright: open issue, mark false positive, add note, verify replay link. |

### Key fixtures

- `tests/fixtures/normal_payment_session.json`
- `tests/fixtures/abandoned_payment_session.json`
- `tests/fixtures/rage_click_session.json`
- `tests/fixtures/repeated_submission_session.json`
- `tests/fixtures/slow_progress_session.json`
- `tests/fixtures/back_forth_session.json`

## Verification

End-to-end verification for the first milestone:

1. Run `docker compose up` and confirm app and PostgreSQL start.
2. Seed a payment funnel config.
3. Run the pipeline manually against a small PostHog window (or mocked response).
4. Open the tracker UI and confirm issues are listed with evidence and replay links.
5. Mark one issue as `false_positive` and confirm the status persists.

After Milestone 7, verify the daily scheduler by triggering a run and checking that a `Run` record moves from `running` to `completed` and issues are created.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| PostHog API instability | Retries, pagination, partial-run handling, run timeout alerting. |
| High false-positive rate | Baseline scoring, configurable thresholds, human triage loop, weekly precision review. |
| Privacy / compliance blocks replay | Stage 1 uses metadata only; Stage 2 is gated on approval. |
| Event schema variability | Config-driven selectors, defensive parsing, `schema_version` on funnel configs, config health alerting. |
| Scale beyond 100k sessions/day | Batch processing; add worker queue and partitions only if needed. |
| Silent bugs missed entirely | Iterate detectors from triage feedback; Stage 2 replay closes gaps. |
| Overlapping daily and post-deployment runs | Unique constraints on run windows and idempotent issue creation. |

## Open questions

- What is the expected session/event volume?
- Does the team prefer a JavaScript/TypeScript stack over Python?
- How should be the data ingestion pipeline? 
- Is there an existing deployment platform (AWS, GCP, internal Kubernetes) we should target?
- Should the tracker UI be Jinja2 (fastest) or a separate React app (more flexible)?
- What is the data retention requirement for issues and evidence?
