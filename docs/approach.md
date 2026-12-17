# Approach (How)

Every item in the README "What" gets one "How". *Default* = recommendation; M0 (PoC) confirms or changes it and M2 (`docs/design.md`) locks it. Milestones are in [milestones.md](milestones.md).

## Shared base

1. **Modular monolith + background worker:** FastAPI backend, Vue 3 + TypeScript frontend, PostgreSQL (+ `pgvector`). No microservices.
2. **Every LLM call is a job.** The API returns a job id, the UI polls status, the API never waits on the LLM.
3. **LLM behind an adapter with a fake implementation.** CI and local runs are free and repeatable; real-LLM evals run on demand.
4. **Structured data over prose.** Plots, Bible, pitches and plans are JSON checked against a schema; only the chapter text is free prose.
5. **Prompts are files in the repo,** versioned, and each linked to the eval that covers it.

```mermaid
flowchart LR
  UI[Vue SPA] -->|REST + polling| API[FastAPI]
  API --> DB[(PostgreSQL)]
  API -->|enqueue| Q[Job queue]
  Q --> W[Worker]
  W --> LLM[LLM adapter]
  W --> DB
```

---

## Core capabilities

### C1. Hidden Multicultural Plot Engine
- **How:** a fixed JSON-Schema template with two parts: *tags* (tone, setting type, ending, archetypes, region) to find a plot, *structure* (acts, conflict, climax beats, twist types) to write from. Versioned dataset files in the repo are the source of truth; the database is loaded from them.
- **PoC compares:** free-text vs controlled-vocabulary tags. Settle this first; C2 and matching depend on it.
- **Proven by:** M0 (template holds for 15–20 real stories), M5 (imported, re-importable).

### C2. Guided Story Builder
- **How:** one background job. Form → structured filters + search text → plot matching (F2) → LLM writes one back-cover blurb per top candidate → code checks that blurbs differ and contain none of the plot's climax/twist content. Picking a pitch creates the story record (inputs, plot, pitch).
- **PoC compares:** one call for all 3 pitches vs one call each.
- **Proven by:** M6, ≥ 90% distinct and spoiler-free on 20 inputs.

### C3. Reader & on-demand chapter generation
- **How:** bounded pipeline `plan → write → check → revise (max N) → save`. Context is rebuilt from the database every time (plot structure, act position, Bible slice, last summary, user direction), never carried in a chat, so retries and restarts lose nothing. A unique constraint allows one running chapter job per story.
- **PoC compares:** single pass vs plan → write → check → revise.
- **Proven by:** M7, length ±10% in ≥ 90% of 20 runs, no stuck jobs.

### C4. Auto Story Bible & Continuity Guard
- **How:** after each chapter an extraction call returns a *diff*; code merges it into a JSON Bible saved as a new version. The next prompt gets a relevance-selected Bible slice within a fixed token budget, so prompt size does not grow with the story. The Guard is a separate call with its own prompt that lists contradictions between draft and Bible; any contradiction forces a revision.
- **PoC compares:** JSON fields vs text summaries; LLM-only check vs LLM + rule checks (e.g. a dead character acting).
- **Proven by:** M0 (10 chapters, scripted traps), M8 (≥ 80% caught or avoided).

---

## Features

| Feature | How | Proven by |
|---------|-----|-----------|
| **Prompt input & parameters** | One typed form and one request schema with shared field list. Free text is passed to the LLM in delimited, untrusted sections; tone, ending, region, length are fixed options. | M6 |
| **Plot matching** | Hybrid: hard filters (ending, region) → candidate retrieval (Postgres full-text + `pgvector`) → LLM rerank of top ~10. PoC compares LLM-only, embedding-only and hybrid on ~20 labeled queries. | M0 top-5 ≥ 80%; M5 same eval on full bank |
| **Pitches before generating** | Step 3 of C2; spoiler safety enforced by code, not by the prompt alone. | M6 |
| **Continue on demand** | "Next" creates a chapter job (C3); state comes from the database, so it works the same a minute or a month later. Double tap returns the running job. | M7 |
| **Mid-story modification** | *Direction:* added to the next `plan` step as a constraint and verified in `check`. *Revision:* rewrite from old text + instruction, then re-run Bible extraction. Later chapters are not rewritten in v1 (user is warned). | M9, ≥ 80% honored, no continuity regression |
| **Reading tool** | CRUD: stories, chapters, reading position (user, story, chapter, offset). Minimal one-column desktop UI; status polling with retry button. | M7 |
| **Plot / sample data management** | Admin-only API + basic admin page over the same plot table matching reads, validated by the same schema as the dataset import. Takes effect without redeploy. Admin = a flag on the user. | M5 |
| **Accounts** | Email + password (Argon2), signed HTTP-only cookie. Every user-owned query goes through one shared `user_id` filter. | M6, cross-user access test |
| **Rating** | Two tables (plot fit, chapter quality), each row stores plot, prompt and model version so ratings can become eval cases. | M9; used in M10 |
| **Export** | Built on request from stored chapters in order; no stored files. | M9 |
| **Concurrent users not blocked** | Base rule 2. Postgres queue (`FOR UPDATE SKIP LOCKED`), N worker processes, per-user and global concurrency limits. Move to Redis/SQS only if measured. | M3 skeleton; M6 two users; M10 10 users, errors < 5% |
| **Plot dataset curation** | Repeatable script pipeline outside the app: select (rules + tradition weights) → LLM normalizes in own words → AI check + human spot check → de-duplicate by embedding similarity → validate (fields, duplicates, distribution) → version with changelog. Source recorded per plot; ideas only, never source text. PoC measures minutes, cost and rejection rate per plot to confirm 1000 is feasible. | M0 small run; M4 full dataset |

---

## Technical scope

| Area | How | Default tools | Proven by |
|------|-----|---------------|-----------|
| **Web app** | Layout `backend/ frontend/ dataset/ evals/ infra/ docs/`. Schema changes only via migrations. No file storage in v1. | FastAPI, Vue 3 + TS, PostgreSQL, Alembic | M3 skeleton, M5–M9 |
| **Infra** | One Docker image for API and worker; local / staging / prod differ only by environment variables. IaC for staging and prod. Merge to `main` → staging with health check and rollback; prod by manual approval. One AI key per environment with spend limit. Monitoring from day one: logs, error tracking, uptime, per-generation latency/tokens/cost. | Docker Compose, AWS, Terraform, GitHub Actions | M3, M10 |
| **Development** | ADLC loop per ticket: spec + acceptance criteria → eval case first → small agent PR → CI + eval → your review → monitor → failures become new cases. Kit: `AGENTS.md`, skills (add endpoint / eval case / prompt version / migration), PR template, eval runner `--provider fake\|real`. Test layers: unit with fake LLM (every PR) → deterministic output checks → scripted continuity traps → LLM judge calibrated on your manual scores → your reading at demos. Real-LLM evals are never a PR gate. | pytest, `evals/` runner, agent skills | M1, M3, M5–M9, M10 |

---

## Open items
- **Revision scope:** v1 does not rewrite later chapters after revising an earlier one. Accept or change in M2.
- **Queue and session type:** Postgres queue and cookie sessions are defaults; M3 measures the queue.
- **Tag vocabulary:** fix it early in M0.
