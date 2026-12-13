# Milestones

**Order:** PoC → Test & workflow standards → Design → Infra/CI/environments →
features one by one → hardening.

**Why this order.** The riskiest question is not "can we build a web app" but
"does AI-generated serial fiction stay good and consistent over many chapters,
at an acceptable cost?". So we prove that first with cheap throwaway code (M0).
Before designing anything we agree how things will be tested and how work flows
(M1), so the design (M2) and every later ticket follow one standard. The
delivery pipeline (M3) is built once, on a walking skeleton, so every feature
afterwards ships through the same CI/CD, environments and monitoring. Features
(M4–M8) are then built one at a time, each as a demoable slice, and the project
closes with hardening on real run data (M9).

Each milestone lists: **Goal**, **Why now**, **Build**, **Not in this
milestone** (to prevent scope creep), **Demo**, and **Done when** (pass/fail
checks). Numeric targets are proposed defaults; the PoC calibrates them and M2
locks them. Test layers, gates and workflow rules are written in M1 (`docs/standards.md`).

| # | Milestone | Phase | You can demo | Depends on |
|---|-----------|-------|--------------|------------|
| M0 | PoC | Prove | Scripts: input → matched plots → pitches → 10 consistent chapters | — |
| M1 | Test design & workflow rules | Standards | Reviewed `docs/standards.md` | M0 |
| M2 | Design | Design | Reviewed design doc, decisions locked with PoC evidence | M1 |
| M3 | Infra, CI, environments | Foundation | `main` auto-deploys a health page to staging | M2 |
| M4 | Plot bank | Feature 1 | Admin adds/deletes plots; matching page shows results | M3 |
| M5 | Guided Story Builder | Feature 2 | Log in → Setting/Characters/Vibe → pick a pitch | M4 |
| M6 | Reader & chapter generation | Feature 3 | Read ch.1, tap "next", resume later | M5 |
| M7 | Story Bible & Continuity Guard | Feature 4 | 10+ chapter story without contradictions | M6 |
| M8 | Steering, rating, export | Feature 5 | One-line steering, chapter revision, download | M7 |
| M9 | Hardening & iteration | Operate | Final demo + eval report | M8 |

---

## M0 — PoC
**Goal:** find out, with throwaway code, whether the core AI idea works well
enough to be worth building, and which options win.

**Why now:** every later milestone assumes plot matching, pitching and
multi-chapter consistency work at a tolerable cost. If they don't, the cheapest
moment to learn that is before any infrastructure exists. This is also where
the "agent loop" idea from the Why section is tried for real.

**Build** (scripts/notebooks only: no web app, no DB server, no auth, no UI)
- Mini plot bank: ~15–20 plots across regions, normalized into the template
  format (acts, main conflict, climax beats, twist types) as JSON files.
- Matching experiment: compare 2–3 approaches (tags only, embeddings,
  embeddings + LLM rerank) on ~20 hand-labeled queries.
- Pitch experiment: input → 3 spoiler-free pitches.
- Chapter experiment: generate 10 chapters in a row with a minimal Bible
  (characters, status, items, summary) and a plan → draft → critique → revise
  loop.
- Measure tokens, cost and time per chapter, chapter-length accuracy, and
  continuity errors (manual read + scripted traps: dead character returns,
  lost item reused).
- Try 2 LLM providers/models, e.g. a stronger one for drafting and a cheaper
  one for plan/critique.

**Not in this milestone:** production-quality code, tests, error handling,
anything in a web browser.

**Demo:** run one script, type "office romance, rich CEO, poor heroine, light
comedy, HE", read the pitches, pick one, read 10 chapters.

**Done when**
- Findings report (`docs/poc-report.md`) with a table of options tried and
  measured results.
- Matching approach reaches the top-5 target (≥ 80% proposed) on the labeled
  queries, or the report says what to change.
- 10-chapter run: the Bible approach avoids most scripted continuity traps
  (≥ 80% proposed).
- Cost and time per chapter known, so "tap next" feels acceptable (decide the
  limit, e.g. < 60 s).
- Explicit **go / adjust / stop** call on the project.

---

## M1 — Test design & workflow rules
**Goal:** agree, before designing, how business behavior and infrastructure are
tested and how a change moves from idea to production.

**Why now:** AI behavior is non-deterministic, so "tests pass" is not enough;
the team needs a shared definition of quality (evals, thresholds, baselines)
and of "done" before the design and the pipeline are shaped around them. Doing
it after the PoC lets thresholds be calibrated with measured numbers instead of
guesses.

**Build** (documents and templates only; output: `docs/standards.md`)
- **Business test design**: test layers for an AI product (unit, contract,
  eval, end-to-end, non-functional), acceptance-criteria format
  (Given/When/Then), eval-set design (dataset, rubric, pass-rate threshold,
  non-deterministic output handling), and a feature → test traceability table.
- **Infrastructure test design**: what is tested for IaC, containers, CI/CD,
  migrations, deploy/rollback, monitoring/alerts, security, backup and load,
  and in which environment.
- **Workflow rules**: Definition of Ready / Done, ticket → branch → pull
  request → CI gates → staging → prod flow, promotion gates per environment,
  review rules, versioning of prompts/evals/migrations, who approves what.
- Templates: ticket, PR checklist, eval case, ADR.
- Calibrate the thresholds with the numbers measured in M0.

**Not in this milestone:** implementing pipelines, writing real tests, or
architecture decisions (those are M2/M3).

**Demo:** walk one imaginary feature (e.g. "next chapter") through the
workflow on paper: ticket, acceptance criteria, tests per layer, gates, release.

**Done when**
- Every feature in this README has acceptance criteria and a test layer
  assigned (traceability table complete).
- Every environment has a written promotion gate (what must pass to enter it).
- Every rule says where it is enforced (CI job, PR template, manual review).
- You approve the standard.

---

## M2 — Design
**Goal:** turn PoC evidence into a design that the build milestones follow.

**Why now:** with evidence in hand and the standard agreed, design decisions
(LLM, matching, Bible format, data model) can be confirmed or changed on facts
rather than hypotheses, and each feature can be cut into tickets with
acceptance criteria.

**Build**
- Write `docs/design.md`: decide the open items (LLM provider, plot-matching
  approach, embeddings, Story Bible format, background jobs, storage, auth),
  each with a link to PoC evidence.
- Fix: agent loop (tools, stop conditions, budgets), data model, Bible schema,
  API list, repo layout, prompt/eval conventions, following the test layers
  and workflow rules in `docs/standards.md`.
- Set final numeric targets and a cost-per-chapter budget.
- Decide the open questions (model tiers, admin role, auto-mode behavior).
- Architecture diagram and an environment plan (see M3).
- Split features into tickets with acceptance criteria copied from the "Done
  when" lists in this section.

**Not in this milestone:** scaffolding or feature code (PoC code is reference
only, not the starting point).

**Demo:** walkthrough of the design doc and the diagram.

**Done when**
- No open question left in `docs/design.md`.
- Each of M4–M9 has its tickets and targets.
- You approve the design.

---

## M3 — Infra, CI, environments
**Goal:** a delivery pipeline that every later feature uses, proven with a
walking skeleton.

**Why now:** building CI/CD, environments and monitoring once, before features,
means each feature is verified on a real staging environment from its first
ticket, and the standard's gates are enforced by tooling rather than memory.

**Build**
- Repo scaffold: FastAPI backend, Vue frontend, PostgreSQL (with pgvector),
  Alembic migrations.
- **Environments**: `local` (docker compose), `staging` (AWS), `prod` (AWS,
  created but may stay idle); config via env vars, secrets in a secret store;
  one LLM API key per environment with spend limits.
- **Infra as code** for AWS: container service, managed PostgreSQL, object
  storage, networking, DNS/TLS.
- **CI**: lint, format, type check, unit tests (using `FakeLLM`), image build,
  on every pull request.
- **CD**: merge to `main` → deploy to staging automatically, DB migration step,
  health check, rollback path; prod by manual approval.
- **Monitoring baseline**: structured logs, error tracking, uptime check, and
  the `agent_steps`/job metrics skeleton (latency, tokens, failures) so every
  feature reports from day one.
- **Agentic dev setup**: `AGENTS.md`, skills ("add endpoint", "add eval
  case"), PR template with eval checklist, `evals/` runner (real LLM on
  demand, fake in CI).
- `LLMClient` / `FakeLLM` / `Embedder` interfaces (from the design).
- Implement the infrastructure tests and promotion gates defined in
  `docs/standards.md` (CI jobs, deploy smoke test, rollback drill, branch
  protection, PR template).

**Not in this milestone:** any product feature beyond a health/version page and
a login-less "hello" job that proves background jobs + polling work.

**Demo:** merge a trivial change → it appears on the staging URL; the dashboard
shows the request and one fake-LLM job.

**Done when**
- Merge to `main` reaches staging with no manual step; a bad migration or
  failing health check blocks/rolls back the release.
- `docker compose up` runs the same stack locally from a clean clone.
- CI fails on a deliberately broken test and lint error.
- Secrets are absent from the repo and logs.

---

## M4 — Plot bank (Feature 1)
**Goal:** plot templates live in the system and can be found by description.

**Why now:** matching is the foundation of the pitch (M5) and the chapters
(M6); it has no dependency on users or generation, so it is the safest first
feature to push through the new pipeline.

**Build**
- Plot table, template schema, tags, region, embedding column.
- Import the PoC plots as seed data (~40 plots, at least 4 per major region
  group).
- Data-set management: add / edit / delete sample plots and sample stories via
  API and a basic admin page.
- Matching service using the approach chosen in M2.

**Not in this milestone:** user accounts, story generation, the full 1000
plots.

**Demo:** on staging, add a plot in the admin page, then see it in the top
results for a matching query; delete it and see it disappear.

**Done when**
- Labeled query set (~20 queries) is an automated eval; top-5 hit rate meets
  the target (≥ 80% proposed).
- Adding/deleting a plot changes matching results without redeploying.

---

## M5 — Guided Story Builder (Feature 2)
**Goal:** a user goes from three simple inputs (Setting, Characters, Vibe) to a
confirmed pitch.

**Why now:** this is the first user-visible flow and the first user-owned data,
so accounts arrive here; it also exercises background jobs + polling on a
smaller loop than chapter generation.

**Build**
- Register / login (JWT + refresh); stories belong to a user.
- Input form: **Setting**, **Characters**, **Vibe** (tone, serious↔comedic,
  HE/SE, optional cultural region, chapter length).
- Pitch job (background + polling): match plots → 2–3 spoiler-free
  back-cover-style blurbs.
- Confirm a pitch → story record (inputs, chosen plot, pitch).

**Not in this milestone:** writing chapters.

**Demo:** on staging, log in, fill the form, wait for 3 pitches, confirm one,
see it in "My stories".

**Done when**
- Pitch eval on 20 sample inputs: pitches are distinct and spoiler-free in
  ≥ 90% (proposed).
- Two users submitting simultaneously both get results.
- Unauthenticated requests to user endpoints are rejected (test).

---

## M6 — Reader & chapter generation (Feature 3)
**Goal:** read a story and keep generating chapters on demand.

**Why now:** this is the core value of the product (no dropped stories). It
comes before the Bible so that the chapter loop, job handling, cost and reader
UI can be proven first; the Bible is then added to a working loop.

**Build**
- Chapter agent loop: plan → draft → critique → revise, with iteration cap,
  token budget and timeout.
- Chapter 1 after confirm; "Next chapter" button (async + polling); one running
  chapter job per story (no duplicates on double tap).
- Reader UI: chapter view, saved reading progress, personal bookshelf.
- Chapter length control.
- Run metrics reach the monitoring dashboard.

**Not in this milestone:** the full Story Bible (the prompt only gets chapter
summaries), user direction input.

**Demo:** on staging, confirm a pitch → read ch.1 → generate ch.2–5 → reload →
resume at the right place.

**Done when**
- Length within ±10% in ≥ 90% of 20 eval runs (proposed).
- Never exceeds the iteration cap; a failure shows an error with retry, not a
  hang; a restart does not leave jobs stuck.
- Progress and bookshelf survive reload and re-login.
- Cost per chapter is within the budget set in M2.

---

## M7 — Story Bible & Continuity Guard (Feature 4)
**Goal:** long stories stay consistent.

**Why now:** without it, quality degrades as stories grow, which breaks the
success metric. It is built on the working chapter loop so its effect can be
measured against the M6 baseline.

**Build**
- Bible schema (characters, relationships, alive/dead, items, world rules,
  events, open threads), versioned per chapter.
- Post-chapter extraction updates the Bible; the Bible is injected into the
  next chapter's prompt within a token budget.
- Continuity Guard: critique checks the draft against the Bible and forces a
  revision on contradictions.
- Read-only Bible view per story (debugging).

**Not in this milestone:** user editing of the Bible.

**Demo:** on staging, a 10-chapter story where a character dies in ch.3 and
never returns, and an item lost in ch.5 is not used in ch.8.

**Done when**
- Continuity eval (~10 scripted scenarios over 10+ chapters) has ≥ 80%
  caught or avoided (proposed).
- Bible matches a manual read on 3 sample stories.
- Chapter cost stays within budget after adding the Bible.

---

## M8 — Steering, rating, export (Feature 5)
**Goal:** the user can guide the story, correct it, and take it away.

**Why now:** steering and revision need the Bible (M7) to stay consistent, and
ratings feed the iteration work in M9.

**Build**
- Optional one-line direction for the next chapter; or full-auto mode.
- Mid-story modification: natural-language revision of a chapter, Bible
  re-synced from the new version.
- Rating: plot fit and chapter quality (stored for evals).
- Export `.txt` / `.md`.

**Not in this milestone:** sharing, comments, social features.

**Demo:** type "the heroine finds out the CEO's secret" for ch.6 and see it
honored; revise a chapter; download the whole story.

**Done when**
- Direction appears in the chapter in ≥ 80% of 20 runs, with no regression on
  the M7 continuity eval.
- A revision updates the Bible and later chapters respect it.
- Exported file contains all chapters in order.

---

## M9 — Hardening & iteration
**Goal:** use real run data to improve quality, then release to prod and wrap
up.

**Why now:** this closes the ADLC loop (Monitor & Iterate): with all features
live and monitored, failures and low ratings can be fed back into prompts,
tools and evals.

**Build**
- Review failed and low-rated runs; feed fixes into prompts, tools and evals.
- Grow the plot bank toward 1000; tune region weights.
- Load test concurrent generation; add rate limits and per-user cost caps.
- Promote a release to prod; demo script; write-up of lessons learned on ADLC
  and agentic engineering.

**Demo:** the full flow on the prod URL, plus a before/after eval report.

**Done when**
- All "Done when" targets from M4–M8 are met on staging.
- 10 concurrent users generating chapters: none blocked, error rate < 5%
  (proposed).
- Plot bank size and region distribution documented.

---

## Rules for every feature milestone (M4–M8)
- Follow `docs/standards.md` (from M1): ticket template, acceptance
  criteria, test layers, PR checklist and promotion gates.
- Work in small tickets, one pull request each; CI must be green.
- Each ticket ships through the M3 pipeline and is verified on staging.
- Every AI behavior has an eval case before it is called done.
- Update the design/ADR note if reality differs from the design.

## Requirement coverage

| Requirement | Milestone |
|-------------|-----------|
| Validate the AI idea before building | M0 |
| Test strategy, acceptance criteria, workflow rules | M1 |
| Plot bank + normalized templates | M0 (mini), M4, M9 (grown) |
| Sample data-set management (add/delete) | M4 |
| Story prompt input / parameters | M5 |
| Story plot matching | M0 (experiment), M4 (engine), M5 (used) |
| Pitch / recommendation before generating | M0 (experiment), M5 |
| Account management | M5 |
| Reading tool, progress, bookshelf | M6 |
| Continue story on demand | M6 |
| Concurrent users not blocked | M5–M6 (basic), M9 (load test) |
| Story Bible & Continuity Guard | M0 (experiment), M7 |
| Mid-story modification / one-line direction | M8 |
| Rating, export | M8 |
| Infra: Docker, AWS, monitoring, environments, CI/CD | M3 (baseline), M9 (prod) |
| Development: agentic tooling, skills, test sets | M3 (setup), M4–M8 (evals), M9 |
