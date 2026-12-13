# crazy-project

## Idea

A web app that lets users cook their own serial story. The user gives three
simple inputs (setting, characters, vibe). The AI silently matches them against
a bank of 1000 famous plots from world literature, offers 2–3 spoiler-free
pitches, and after the user picks one, generates the story **chapter by chapter
on demand**. A Story Bible is updated after every chapter so the story stays
consistent no matter how long it runs.

**Example:** The user picks a modern-office setting, a domineering CEO and a
poor-but-proud female lead, vibe = light comedy + happy ending. The system
matches the closest plot templates, shows 3 back-cover-style pitches, the user
picks one, and chapter 1 appears. Finishing it, the user taps "next chapter"
(optionally typing one line of direction) and chapter 2 is generated.

## Business Analysis (Why / What / How)

### Why

**Problem (reader side)**
- Much of today's web fiction is mass-produced and mindless; the logic is
  broken and reading it is frustrating. Cooking your own story fits personal
  taste better.
- No deep literary knowledge is needed to end up with a story worth reading.
- No risk of the author dropping the story midway: a new chapter exists
  whenever the reader wants one.
- The software produces a "tailor-made" story for the request, built on the
  foundation of plots already proven to be engaging (the 1000 plot bank),
  instead of being made up from scratch.

**Goals (engineering side)** — the primary goal is technical (demo/portfolio
project; no real users needed yet):
- **Prove out a complete AI pipeline** (plot retrieval → pitch → chapter
  generation → continuity) that works correctly and with good quality.
- **Build a foundation and learn to use AI effectively through ADLC**: use this
  project as a hands-on vehicle to apply agentic AI engineering practices
  across *design, development and operation*, rather than wiring a single
  one-shot LLM call:
  - **Agent loop**: structure plot matching, pitching and chapter generation as
    an *observe → plan → act (tool call) → observe result → repeat* cycle —
    e.g. a planning step decides whether to search for a plot, draft a chapter,
    critique the draft against the Story Bible, or revise it.
  - **ADLC (Agentic Development Life Cycle)**: *Define* (scope/success
    criteria — this section) → *Design* (agent architecture: tools, memory,
    stopping conditions) → *Develop* (implement the loop and tools) →
    *Evaluate* (offline/online evals against the success metric, guardrails
    for runaway loops) → *Deploy* → *Monitor & Iterate* (observe real runs,
    feed failures back into Design). Agent behavior is non-deterministic, so
    it needs evaluation loops, not just unit tests.

**Success metric**: each generated chapter follows the user's inputs and
chosen pitch, stays consistent with the Story Bible (no contradictions in
characters, alive/dead status, items, world rules, events), is coherent (no
repetition, no going off-topic), and meets the requested chapter length (±10%)
— judged by a continuity/eval test set plus manual review during demos.

### What

**Who**: No specific persona or genre restriction; genre/style stays open.

**Core capabilities**

1. **Hidden Multicultural Plot Engine** — a bank of 1000 famous plots,
   weighted by the influence of the major literary traditions (Western,
   Chinese, Japanese/Korean, Russian/Eastern European, Southeast Asian, ancient
   myth...). Each plot is normalized into a reusable template: act structure,
   main conflict, climax beats, plot-twist types. Users never browse it; it
   works behind the scenes.
2. **Guided Story Builder**
   - *Input*: the user picks or types three simple things — **Setting**,
     **Characters**, **Vibe** (tone, serious↔comedic, HE/SE ending, optional
     cultural region).
   - *Plot matching*: the AI matches the input against the plot bank and
     silently picks the best-fitting templates.
   - *Spoiler-free pitch*: 2–3 short opening blurbs (back-cover style); the
     user picks one to confirm and start the story.
3. **Reader & on-demand chapter generation**
   - Clean reading UI, saved reading progress, and a personal bookshelf.
   - After finishing the current chapter, one tap generates the next one.
   - Light intervention: the user may type one line of direction for the next
     chapter or let the AI run fully on its own; mid-story modification
     (natural-language revision of generated content).
4. **Auto Story Bible & Continuity Guard**
   - After every chapter, automatically store/update: characters,
     relationships, alive/dead status, items, world rules, and a summary of
     events so far.
   - Keep long stories faithful to the original setup and free of absurd logic
     errors.

**Features**
- Story prompt input and parameters (setting, characters, vibe, region,
  chapter length).
- Story plot matching.
- Story recommendation (pitches) before generating.
- Continue story on demand.
- Mid-story modification (one-line direction / revision requests).
- Reading tool (reader UI, progress, bookshelf).
- Sample story / plot data-set management (add / delete sample stories and
  plots).
- Account management: register, log in; each user has their own library.
- Rating: how well the matched plot fit, and the quality of each chapter.
- Export a story as .txt/.md.
- Multiple concurrent users are not blocked/queued behind each other while the
  system is generating.

**Technical scope**
- **Web app**: frontend, backend, database, storage.
- **Infra**: server / AWS / Docker image, monitoring.
- **Development**: agentic development tooling, skills, test sets (incl.
  continuity evals).

**Out of scope (this phase)**: curating a real 1000-plot dataset (a mock/sample
set is used first, then grown via the data-set management feature),
billing/complex permissions, multi-language UI, a separate mobile app, social
features (share/comment/follow).

### How

Only decisions already locked in; everything else is deferred to the
implementation plan:
- **Stack**: Backend Python + FastAPI, Frontend Vue.js, Database PostgreSQL.
- **Auth**: JWT.
- **Generation handling**: modeled as an **agent loop** (not a single LLM
  call) running as a background task; frontend polls job status, so requests
  are not blocked and concurrent users are served.
- **Deployment**: containerized (Docker image), AWS as the intended target but
  the design must not depend on a specific platform; basic monitoring of
  agent runs (latency, cost/tokens, failures).
- **Development process**: ADLC with agentic dev tooling, reusable skills and
  an automated test/eval set.

**Deferred to the implementation plan** (to be decided in M2 Design):
- Plot matching algorithm (embedding similarity / LLM-based / tag-based).
- Specific LLM provider (OpenAI/Anthropic/Gemini/other).
- Background job infrastructure details (FastAPI `BackgroundTasks` chosen at
  the conceptual level).
- Story Bible storage format (relational vs. JSON vs. vector memory) and
  how it is injected into each chapter's context.
- Detailed data model / DB schema; file/object storage choice.

## Milestones

Order: **PoC → Test & workflow standards → Design → Infra/CI/environments →
features one by one → hardening.** Prove the risky AI parts cheaply first,
agree how things are tested and how work flows, design from evidence, build
the delivery pipeline once, then every feature ships through that pipeline.

Full detail per milestone (why now, build, not in scope, demo, done-when
checks, requirement coverage) is in [docs/milestones.md](docs/milestones.md).
Numeric targets are proposed defaults, confirmed or corrected by the PoC.

| # | Milestone | Goal | Exit criteria (summary) |
|---|-----------|------|-------------------------|
| M0 | **PoC** | Prove with throwaway scripts that plot matching, pitches and 10 consistent chapters work well enough, and pick the winning options | `docs/poc-report.md`; top-5 match ≥ 80%; ≥ 80% of continuity traps avoided; cost/time per chapter known; go / adjust / stop call |
| M1 | **Test design & workflow rules** | Agree how business behavior and infrastructure are tested and how a change goes idea → prod | `docs/standards.md` approved: every feature has acceptance criteria + test layers; every environment has a promotion gate; every rule has an enforcement point |
| M2 | **Design** | Turn PoC evidence into the design later milestones follow | `docs/design.md` has no open questions; final targets and cost budget; tickets for M4–M9; design approved |
| M3 | **Infra, CI, environments** | A delivery pipeline all features use, proven by a walking skeleton | Merge to `main` auto-deploys to staging with rollback on bad migration/health check; `docker compose up` works from a clean clone; CI fails on broken test/lint; no secrets in repo/logs |
| M4 | **Plot bank** (feature 1) | Plot templates in the system, searchable by description, with add/delete management | Labeled-query eval top-5 hit ≥ 80%; adding/deleting a plot changes results without redeploy |
| M5 | **Guided Story Builder** (feature 2) | Setting/Characters/Vibe → 2–3 spoiler-free pitches → confirmed story; accounts | Pitches distinct and spoiler-free in ≥ 90% of 20 inputs; two simultaneous users both served; unauthenticated access rejected |
| M6 | **Reader & chapter generation** (feature 3) | Read a story and generate the next chapter on demand | Length within ±10% in ≥ 90% of runs; iteration cap respected, no hung/stuck jobs; progress and bookshelf survive reload; cost within budget |
| M7 | **Story Bible & Continuity Guard** (feature 4) | Long stories stay consistent | ≥ 80% of scripted continuity traps caught/avoided over 10+ chapters; Bible matches manual read on 3 stories; cost within budget |
| M8 | **Steering, rating, export** (feature 5) | User can guide, revise and export the story | Direction honored in ≥ 80% of runs with no continuity regression; revision updates Bible; export has all chapters in order |
| M9 | **Hardening & iteration** | Improve from real run data, then release to prod | All M4–M8 targets met on staging; 10 concurrent users, none blocked, error rate < 5%; plot bank size/region mix documented; lessons-learned write-up |

## Status
Why/What/milestones agreed; details in [docs/milestones.md](docs/milestones.md).
Next step: M0 (PoC).
