# Milestones

**Order:** PoC → Test & workflow standards → Design → Infra/CI/environments →
plot dataset curation → features one by one → hardening.

**Why this order.** The riskiest question is not "can we build a web app" but
"does AI-generated serial fiction stay good and consistent over many chapters,
at an acceptable cost?". So we prove that first with cheap throwaway code (M1).
Before designing anything we agree how things will be tested and how work flows
(M2), so the design (M3) and every later ticket follow one standard. The
delivery pipeline (M4) is built once, on a walking skeleton, so every feature
afterwards ships through the same CI/CD, environments and monitoring. The
1000-plot dataset (M5) is curated in parallel with the pipeline work, because
every AI feature is only as good as its data. Features
(M6–M10) are then built one at a time, each as a demoable slice, and the project
closes with hardening on real run data (M11).

Each milestone lists: **Goal**, **Why now**, **Build**, **Not in this
milestone** (to prevent scope creep), **Demo**, and **Done when** (pass/fail
checks). Numeric targets are proposed defaults; the PoC calibrates them and M3
locks them. Test layers, gates and workflow rules are written in M2 (`docs/standards.md`).

| # | Milestone | Phase | You can demo | Depends on |
|---|-----------|-------|--------------|------------|
| M1 | PoC | Prove | Scripts: input stories → plot entries; request → matched plots; 10 consistent chapters | — |
| M2 | Test design & workflow rules | Standards | Reviewed `docs/standards.md` | M1 |
| M3 | Design | Design | Reviewed design doc, decisions locked with PoC evidence | M2 |
| M4 | Infra, CI, environments | Foundation | `main` auto-deploys a health page to staging | M3 |
| M5 | Plot dataset curation | Data | Curated 1000-plot dataset + quality report | M3 (can run alongside M4) |
| M6 | Plot bank | Feature 1 | Admin adds/deletes plots; matching page shows results | M4, M5 |
| M7 | Guided Story Builder | Feature 2 | Log in → Setting/Characters/Vibe → pick a pitch | M6 |
| M8 | Reader & chapter generation | Feature 3 | Read ch.1, tap "next", resume later | M7 |
| M9 | Story Bible & Continuity Guard | Feature 4 | 10+ chapter story without contradictions | M8 |
| M10 | Steering, rating, export | Feature 5 | One-line steering, chapter revision, download | M9 |
| M11 | Hardening & iteration | Operate | Final demo + eval report | M10 |

---

## M1 — PoC
**Goal:** find out, with throwaway code, whether the core AI idea works well
enough to be worth building.

**Why now:** every later milestone assumes the plot dataset can be built,
plot matching works and multi-chapter consistency holds at a tolerable cost. If they don't, the cheapest
moment to learn that is before any infrastructure exists. This is also where
the ADLC practices from the Why section are first applied for real.

**Build** (scripts/notebooks only: no web app, no DB server, no auth, no UI)
- **Plot build PoC**: take ~15–20 input stories across regions and run them
  through the curation process (classify, tag, write the structure in our own
  words: acts, main conflict, climax beats, twist types). This proves the
  dataset can be created from input stories and shows what the template and
  tags need to look like; the result is also the mini plot bank used below.
- Matching experiment: compare 2–3 matching approaches on ~20 hand-labeled
  queries.
- Chapter experiment: generate 10 chapters in a row with a minimal Bible
  (characters, status, items, summary); try 2–3 ways of producing a chapter
  (e.g. single pass vs. plan → write → check → revise).
- Measure tokens, cost and time per chapter, chapter-length accuracy, and
  continuity errors (manual read + scripted traps: dead character returns,
  lost item reused).
- Try 2 AI providers/models and compare quality, cost and speed.

**Not in this milestone:** production-quality code, tests, error handling,
anything in a web browser.

**Demo:** run the plot build on a few input stories and show the resulting plot
entries; then type "office romance, rich CEO, poor heroine, light comedy, HE",
see the matched plots, and read 10 chapters.

**Done when**
- Findings report (`docs/poc-report.md`) with a table of options tried and
  measured results.
- Plot build: the input stories become plot entries that a human accepts as
  correct and usable, and the report says what the template/tags and the
  process need to change before scaling to 1000.
- Matching approach reaches the top-5 target (≥ 80% proposed) on the labeled
  queries, or the report says what to change.
- 10-chapter run: the Bible approach avoids most scripted continuity traps
  (≥ 80% proposed).
- Cost and time per chapter known, so "tap next" feels acceptable (decide the
  limit, e.g. < 60 s).
- Explicit **go / adjust / stop** call on the project.

---

## M2 — Test design & workflow rules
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
- Calibrate the thresholds with the numbers measured in M1.

**Not in this milestone:** implementing pipelines, writing real tests, or
architecture decisions (those are M3/M4).

**Demo:** walk one imaginary feature (e.g. "next chapter") through the
workflow on paper: ticket, acceptance criteria, tests per layer, gates, release.

**Done when**
- Every feature in this README has acceptance criteria and a test layer
  assigned (traceability table complete).
- Every environment has a written promotion gate (what must pass to enter it).
- Every rule says where it is enforced (CI job, PR template, manual review).
- You approve the standard.

---

## M3 — Design
**Goal:** turn PoC evidence into a design that the build milestones follow.

**Why now:** with evidence in hand and the standard agreed, design decisions
(LLM, matching, Bible format, data model) can be confirmed or changed on facts
rather than hypotheses, and each feature can be cut into tickets with
acceptance criteria.

**Build**
- Write `docs/design.md`: decide how the system will be built (technology
  stack, AI provider, plot-matching approach, how the Story Bible is stored
  and fed into each chapter, how long generations run without blocking
  users, accounts/security, data model, interfaces, repo layout), each
  decision backed by PoC evidence and following the standard from M2.
- Fix the plot template format (fields and tags) that M5 will fill in.
- Set final numeric targets and a cost-per-chapter budget.
- Decide the open questions (model tiers, admin role, auto-mode behavior).
- Architecture diagram and an environment plan (see M4).
- Split features into tickets with acceptance criteria copied from the "Done
  when" lists in this section.

**Not in this milestone:** scaffolding or feature code (PoC code is reference
only, not the starting point).

**Demo:** walkthrough of the design doc and the diagram.

**Done when**
- No open question left in `docs/design.md`.
- Each of M5–M11 has its tickets and targets.
- You approve the design.

---

## M4 — Infra, CI, environments
**Goal:** a delivery pipeline that every later feature uses, proven with a
walking skeleton.

**Why now:** building CI/CD, environments and monitoring once, before features,
means each feature is verified on a real staging environment from its first
ticket, and the standard's gates are enforced by tooling rather than memory.

**Build**
- Repo scaffold: backend, frontend and database (per the design), with
  database migrations.
- **Environments**: local, staging and prod (server/AWS, Docker image); config
  via environment variables, secrets in a secret store; one AI API key per
  environment with spend limits.
- **Infrastructure as code** for staging and prod.
- **CI**: lint, format, type check, automated tests (with a fake AI provider so
  they are free and repeatable), image build, on every pull request.
- **CD**: merge to `main` → deploy to staging automatically, database
  migration step, health check, rollback path; prod by manual approval.
- **Monitoring baseline**: structured logs, error tracking, uptime check, and
  per-generation metrics (latency, tokens, failures) so every feature reports
  from day one.
- **Agentic dev setup**: agent instructions file, reusable skills (e.g. "add
  an endpoint", "add an eval case"), PR template with eval checklist, eval
  runner (real AI on demand, fake in CI).
- Implement the infrastructure tests and promotion gates defined in M2 (CI
  jobs, deploy smoke test, rollback drill, branch protection, PR template).

**Not in this milestone:** any product feature beyond a health/version page and
a login-less "hello" generation that proves long-running work does not block
the app and its status is shown to the user.

**Demo:** merge a trivial change → it appears on the staging URL; the dashboard
shows the request and one fake-AI generation.

**Done when**
- Merge to `main` reaches staging with no manual step; a bad migration or
  failing health check blocks/rolls back the release.
- One command runs the same stack locally from a clean clone.
- CI fails on a deliberately broken test and lint error.
- Secrets are absent from the repo and logs.

---

## M5 — Plot dataset curation (Data)
**Goal:** build the 1000-plot dataset the whole product stands on, in the
normalized template format, with a known quality and a known mix of literary
traditions.

**Why now:** "tailor-made on proven plots" only holds if the plots are good,
varied and correctly normalized. Matching, pitches and chapters can never be
better than this data, and curating 1000 plots is long work that does not
depend on the app, so it starts as soon as the template format is fixed (M3)
and runs alongside M4. It is a milestone of its own because it is easy to
underestimate and hard to fix late.

**Build**
- **Selection rules**: how a plot qualifies as "famous and proven" (influence,
  longevity, adaptations), and target weights per tradition (Western, Chinese,
  Japanese/Korean, Russian/Eastern European, Southeast Asian, ancient myth,
  ...), reviewed and agreed up front.
- **Plot list**: the 1000 chosen plots with title, tradition/region, era and
  source.
- **Normalization**: each plot written in the template format fixed in M3 (act
  structure, main conflict, climax beats, plot-twist types, plus tags such as
  tone, setting types, ending type, character archetypes). Plots are
  summarized in our own words, never copied text.
- **Curation workflow**: collect → AI-assisted normalization → quality review
  (AI check plus human spot checks) → de-duplication → tagging → approval.
  Written as a repeatable process so new plots can be added later.
- **Provenance and licensing**: record where each plot came from and confirm
  that only ideas/structures are kept, not protected text.
- **Validation script**: checks completeness of every field, duplicates, and
  the distribution against the target weights.
- **Dataset versioning**: the dataset is versioned in the repo, with a change
  log; it is the single source that M6 imports.
- **Matching test queries**: extend the labeled query set from M1 so it covers
  all traditions and the full-size bank.

**Not in this milestone:** the app, database, admin page, or any matching
service (M6); user stories.

**Demo:** a dataset report: counts per tradition vs. target, a random sample of
normalized plots, and the review statistics.

**Done when**
- All plots pass the validation script: all fields present, no exact
  duplicates.
- Distribution per tradition matches the agreed weights.
- A random sample is reviewed by a human; rejected plots are fixed and the
  failure causes fed back into the workflow.
- Near-duplicate plots are removed.
- Every plot has a recorded source, and the licensing check is documented.
- The labeled query set covers every tradition.

---

## M6 — Plot bank (Feature 1)
**Goal:** plot templates live in the system and can be found by description.

**Why now:** matching is the foundation of the pitch (M7) and the chapters
(M8); it has no dependency on users or generation, so it is the safest first
feature to push through the new pipeline.

**Build**
- Plot storage, template schema, tags, region, and whatever matching needs
  (per the design).
- Import the curated dataset from M5 (versioned; re-importable when the
  dataset changes).
- Data-set management: add / edit / delete sample plots and sample stories via
  API and a basic admin page.
- Matching service using the approach chosen in M3.

**Not in this milestone:** user accounts, story generation, curating new
plots in bulk (M5).

**Demo:** on staging, add a plot in the admin page, then see it in the top
results for a matching query; delete it and see it disappear.

**Done when**
- The M5 labeled query set runs as an automated eval against the full bank;
  top-5 hit rate meets the target (≥ 80% proposed).
- Adding/deleting a plot changes matching results without redeploying.

---

## M7 — Guided Story Builder (Feature 2)
**Goal:** a user goes from three simple inputs (Setting, Characters, Vibe) to a
confirmed pitch.

**Why now:** this is the first user-visible flow and the first user-owned data,
so accounts arrive here; it also exercises long-running generation with
status shown to the user, on a
smaller loop than chapter generation.

**Build**
- Register / login; stories belong to a user.
- Input form: **Setting**, **Characters**, **Vibe** (tone, serious↔comedic,
  HE/SE, optional cultural region, chapter length).
- Pitch generation (runs in the background, status shown): match plots → 2–3 spoiler-free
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

## M8 — Reader & chapter generation (Feature 3)
**Goal:** read a story and keep generating chapters on demand.

**Why now:** this is the core value of the product (no dropped stories). It
comes before the Bible so that the chapter loop, job handling, cost and reader
UI can be proven first; the Bible is then added to a working loop.

**Build**
- Chapter generation process (per the design) with a limit on retries, a
  token budget and a timeout.
- Chapter 1 after confirm; "Next chapter" button (runs in the background, status shown); one running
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
- Never exceeds the retry limit; a failure shows an error with retry, not a
  hang; a restart does not leave jobs stuck.
- Progress and bookshelf survive reload and re-login.
- Cost per chapter is within the budget set in M3.

---

## M9 — Story Bible & Continuity Guard (Feature 4)
**Goal:** long stories stay consistent.

**Why now:** without it, quality degrades as stories grow, which breaks the
success metric. It is built on the working chapter loop so its effect can be
measured against the M8 baseline.

**Build**
- Bible content (characters, relationships, alive/dead, items, world rules,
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

## M10 — Steering, rating, export (Feature 5)
**Goal:** the user can guide the story, correct it, and take it away.

**Why now:** steering and revision need the Bible (M9) to stay consistent, and
ratings feed the iteration work in M11.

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
  the M9 continuity eval.
- A revision updates the Bible and later chapters respect it.
- Exported file contains all chapters in order.

---

## M11 — Hardening & iteration
**Goal:** use real run data to improve quality, then release to prod and wrap
up.

**Why now:** this closes the ADLC loop (Monitor & Iterate): with all features
live and monitored, failures and low ratings can be fed back into prompts,
tools and evals.

**Build**
- Review failed and low-rated runs; feed fixes into prompts, tools and evals.
- Fix dataset problems found in low-rated matches; tune region weights.
- Load test concurrent generation; add rate limits and per-user cost caps.
- Promote a release to prod; demo script; write-up of lessons learned on ADLC
  and agentic engineering.

**Demo:** the full flow on the prod URL, plus a before/after eval report.

**Done when**
- All "Done when" targets from M6–M10 are met on staging.
- 10 concurrent users generating chapters: none blocked, error rate < 5%
  (proposed).
- Dataset version in use and its region distribution documented.

---

## Rules for every feature milestone (M6–M10)
- Follow `docs/standards.md` (from M2): ticket template, acceptance
  criteria, test layers, PR checklist and promotion gates.
- Work in small tickets, one pull request each; CI must be green.
- Each ticket ships through the M4 pipeline and is verified on staging.
- Every AI behavior has an eval case before it is called done.
- Update the design/ADR note if reality differs from the design.

## Requirement coverage

| Requirement | Milestone |
|-------------|-----------|
| Validate the AI idea before building | M1 |
| Test strategy, acceptance criteria, workflow rules | M2 |
| 1000-plot bank, curated and normalized into templates | M1 (build PoC), M5 (curation), M6 (in the system), M11 (fixes) |
| Sample data-set management (add/delete) | M6 |
| Story prompt input / parameters | M7 |
| Story plot matching | M1 (experiment), M6 (engine), M7 (used) |
| Pitch / recommendation before generating | M7 |
| Account management | M7 |
| Reading tool, progress, bookshelf | M8 |
| Continue story on demand | M8 |
| Concurrent users not blocked | M7–M8 (basic), M11 (load test) |
| Story Bible & Continuity Guard | M1 (experiment), M9 |
| Mid-story modification / one-line direction | M10 |
| Rating, export | M10 |
| Infra: server/AWS, Docker image, monitoring, environments, CI/CD | M4 (baseline), M11 (prod) |
| Development: agentic tooling, skills, test sets | M4 (setup), M6–M10 (evals), M11 |
