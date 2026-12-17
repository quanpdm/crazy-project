# crazy-project

## Idea

A web app that lets users cook their own serial story. The user gives three simple inputs (setting, characters, vibe). The AI silently matches them against a bank of 1000 famous plots from world literature, offers 2–3 spoiler-free pitches, and after the user picks one, generates the story **chapter by chapter on demand**. A Story Bible is updated after every chapter so the story stays consistent no matter how long it runs.

**Example:** The user picks a modern-office setting, a domineering CEO and a poor-but-proud female lead, vibe = light comedy + happy ending. The system shows 3 back-cover-style pitches, the user picks one, and chapter 1 appears. Finishing it, the user taps "next chapter" (optionally typing one line of direction) and chapter 2 is generated.

## Why

**Reader side**
- Much of today's web fiction is mass-produced and mindless; the logic is
  broken and reading it is frustrating. Cooking your own story fits personal
  taste better.
- No deep literary knowledge is needed to end up with a story worth reading.
- No risk of the author dropping the story midway: a new chapter exists
  whenever the reader wants one.
- The software produces a "tailor-made" story for the request, built on the
  foundation of plots already proven to be engaging, instead of being made up
  from scratch.

**Project side** (the primary goal is technical; no real users are needed yet)
- Prove out a complete AI pipeline that works correctly and with good quality.
- Build a foundation and learn to use AI effectively through **ADLC** (Agentic Development Life Cycle): use this project as a hands-on vehicle to apply agentic AI engineering practices across **design, development and operation**.

**Success metric**: each generated chapter follows the user's inputs and chosen pitch, stays consistent with the Story Bible (no contradictions in characters, alive/dead status, items, world rules, events), is coherent (no repetition, no going off-topic), and meets the requested chapter length (±10%) — judged by an evaluation test set plus manual review during demos.

## What

### Core capabilities

1. **Hidden Multicultural Plot Engine** — a bank of 1000 famous plots from world literature, weighted by the influence of the major literary traditions. Each plot is run through the same process and stored as two parts: **tags** (tone, setting type, ending type, character archetypes, region) so the system can find the right plot for a request, and **structure** (act structure, main conflict, climax beats, plot-twist types) as the blueprint the LLM writes from. Users never browse it; it works behind the scenes.
2. **Guided Story Builder**
   - *Input*: the user picks or types three simple things — **Setting**, **Characters**, **Vibe** (tone, serious↔comedic, HE/SE ending, optional cultural region).
   - *Plot matching*: the AI matches the input against the plot bank and silently picks the best-fitting templates.
   - *Spoiler-free pitch*: 2–3 short opening blurbs (back-cover style); the user picks one to confirm and start the story.
3. **Reader & on-demand chapter generation**
   - Clean reading UI, saved reading progress, and a personal bookshelf.
   - After finishing the current chapter, one tap generates the next one.
   - Light intervention: the user may type one line of direction for the next chapter, or let the AI run fully on its own.
4. **Auto Story Bible & Continuity Guard**
   - After every chapter, automatically store/update: characters, relationships, alive/dead status, items, world rules, and a summary of events so far.
   - Keep long stories faithful to the original setup and free of absurd logic errors.

### Features
- Story prompt input and parameters (setting, characters, vibe, region, chapter length).
- Story plot matching.
- Story recommendation (pitches) before generating.
- Continue story on demand.
- Mid-story modification (one-line direction; natural-language revision of generated content).
- Reading tool (reader UI, progress, bookshelf).
- Sample story / plot data-set management (add / delete sample stories and plots).
- Account management: register, log in; each user has their own library.
- Rating: how well the matched plot fit, and the quality of each chapter.
- Export a story as .txt/.md.
- Multiple concurrent users are not blocked while the system is generating.
- Plot dataset curation: build the 1000-plot bank itself, since every story is only as good as these plots. Run every source story through the same process to create a searchable catalog the LLM uses to choose the right plot and write from it: select famous, proven plots with agreed weights per literary tradition; classify and tag each one, using tags drawn from how users describe requests; write its structure in our own words; review, de-duplicate and version them; record the source of every plot.

### Technical scope
- **Web app**: frontend, backend, database, storage.
- **Infra**: server / AWS / Docker image, monitoring.
- **Development**: agentic development tooling, skills, test sets.

**Out of scope**: billing/complex permissions, multi-language UI, a separate mobile app, social features (share/comment/follow).

## How

Detail per item in [docs/approach.md](docs/approach.md); defaults are confirmed by the PoC (M1) and locked in the design (M3).

**Shared base**
- Modular monolith: FastAPI backend, Vue 3 frontend, PostgreSQL (+ `pgvector`), one background worker. No microservices.
- Every LLM call is a background job: the API returns a job id, the UI polls status, so users are never blocked.
- The LLM sits behind an adapter with a fake implementation: CI is free and repeatable, real-model evals run on demand.
- Plots, Story Bible, pitches and plans are schema-checked JSON; only chapter text is free prose. Prompts are versioned files.

**How each capability is solved**

| What | How |
|------|-----|
| Plot Engine | Fixed template (tags to find, structure to write from); versioned dataset files are the source of truth, loaded into the database. |
| Guided Story Builder | Form → hybrid plot matching (filters → retrieval → LLM rerank) → blurbs written by the LLM, spoiler- and distinctness-checked by code. |
| Chapter generation | Bounded `plan → write → check → revise` job; context rebuilt from the database each time; one running job per story. |
| Story Bible & Guard | Per-chapter JSON diff merged into a versioned Bible, injected within a fixed token budget; a separate check call forces revision on contradictions. |
| Steering, rating, export | Direction feeds the plan step; revision re-runs Bible extraction; ratings store plot/prompt/model version; export built on request. |
| Reader, accounts, plot admin | Plain CRUD over Postgres; Argon2 + cookie sessions with one shared user filter; admin flag for plot management. |
| Plot dataset curation | Repeatable scripts: select → LLM normalize → AI + human review → de-duplicate → validate → version, with source recorded per plot. |
| Infra & development | One Docker image, local/staging/prod by env vars, IaC, CI/CD with rollback, monitoring; ADLC loop with evals first, fake LLM in CI. |

## Milestones

Order: **PoC → Test & workflow standards → Design → Infra/CI/environments → plot dataset curation → features one by one → hardening.** 

Prove the risky AI parts cheaply first, agree how things are tested and how work flows, design from evidence, build the delivery pipeline once, then every feature ships through that pipeline. The plot dataset is curated before the features that depend on it.

Full detail per milestone (why now, build, not in scope, demo, done-when
checks, requirement coverage) is in [docs/milestones.md](docs/milestones.md).
Numeric targets are proposed defaults, confirmed or corrected by the PoC.




| # | Milestone | Goal | Exit criteria (summary) |
|---|-----------|------|-------------------------|
| M1 | **PoC** | Prove with throwaway scripts that a simple plot dataset can be built from input stories, and that plot matching and 10 consistent chapters work well enough | PoC report; sample stories turned into plot entries that pass human review; top-5 match ≥ 80%; ≥ 80% of continuity traps avoided; cost/time per chapter known; go / adjust / stop call |
| M2 | **Test design & workflow rules** | Agree how business behavior and infrastructure are tested and how a change goes idea → prod | Standard approved: every feature has acceptance criteria + test layers; every environment has a promotion gate; every rule has an enforcement point |
| M3 | **Design** | Turn PoC evidence into the design later milestones follow | Design doc with no open questions; final targets and cost budget; tickets for M6–M11; design approved |
| M4 | **Infra, CI, environments** | A delivery pipeline all features use, proven by a walking skeleton | Merge to `main` auto-deploys to staging with rollback on a failed release; one command runs the stack locally from a clean clone; CI fails on broken test/lint; no secrets in repo/logs |
| M5 | **Plot dataset curation** | Build the 1000-plot dataset in the normalized template format, with known quality and tradition mix | All plots complete and validated; tradition mix matches the agreed weights; human spot-check passed; duplicates removed; sources and licensing recorded |
| M6 | **Plot bank** (feature 1) | The curated dataset loaded into the system, searchable by description, with add/delete management | Labeled-query eval on the full bank, top-5 hit ≥ 80%; adding/deleting a plot changes results without redeploy |
| M7 | **Guided Story Builder** (feature 2) | Setting/Characters/Vibe → 2–3 spoiler-free pitches → confirmed story; accounts | Pitches distinct and spoiler-free in ≥ 90% of 20 inputs; two simultaneous users both served; unauthenticated access rejected |
| M8 | **Reader & chapter generation** (feature 3) | Read a story and generate the next chapter on demand | Length within ±10% in ≥ 90% of runs; no hung/stuck generations; progress and bookshelf survive reload; cost within budget |
| M9 | **Story Bible & Continuity Guard** (feature 4) | Long stories stay consistent | ≥ 80% of scripted continuity traps caught/avoided over 10+ chapters; Bible matches manual read on 3 stories; cost within budget |
| M10 | **Steering, rating, export** (feature 5) | User can guide, revise and export the story | Direction honored in ≥ 80% of runs with no continuity regression; revision updates Bible; export has all chapters in order |
| M11 | **Hardening & iteration** | Improve from real run data, then release to prod | All M6–M10 targets met on staging; 10 concurrent users, none blocked, error rate < 5%; dataset version and region mix documented; lessons-learned write-up |

## Status
Why / What / How / Milestones written; details in
[docs/approach.md](docs/approach.md) and [docs/milestones.md](docs/milestones.md). Next step: M1 (PoC).
