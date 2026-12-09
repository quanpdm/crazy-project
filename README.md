# crazy-project

## Idea

A web app that lets users customize a story to their personal taste. The AI
takes the user's request (genre, characters, setting, length...), finds the
closest-matching plot in a bank of the 1000 most famous plots in the world,
then uses that plot combined with the user's request to generate a complete
story returned to the user.

**Example:** The user requests a romance story, male lead is a domineering
CEO, female lead comes from a poor family, the story revolves around an
office romance, ~4000 words. The AI matches the closest plot from the 1000,
then generates a complete story built on that plot with the requested
character setup.

## Business Analysis (Why / What / How)

### Why
- **Problem**: Readers want a story that matches their personal taste
  (characters, setting, length) but struggle to find an existing story that
  fits. The software produces a "tailor-made" story for the request, built on
  the foundation of plots already proven to be engaging (the 1000 most
  famous plots in the world), instead of being made up from scratch.
- **Goal**: Prove out a complete AI pipeline (plot retrieval + generation)
  that works correctly and with good quality — the primary goal is technical
  (this is a demo/portfolio project; no real users are needed yet).
- **Secondary goal**: Use this project as a hands-on vehicle to apply
  agentic AI engineering practices, rather than wiring a single one-shot LLM
  call:
  - **Agent loop**: structure the plot-matching + story-generation pipeline
    as an *observe → plan → act (tool call) → observe result → repeat*
    cycle — e.g. a planning step decides whether to search for a plot,
    draft the story, critique the draft, or revise it — instead of a single
    fixed prompt producing the final text in one shot.
  - **ADLC (Agentic Development Life Cycle)**: follow an ADLC-style process
    for building the agent itself — *Define* (scope/success criteria, done
    above in Why/What) → *Design* (agent architecture: tools, memory,
    stopping conditions) → *Develop* (implement the loop and tools) →
    *Evaluate* (offline/online evals against the success metric below,
    guardrails for runaway loops) → *Deploy* → *Monitor & Iterate* (observe
    real runs, feed failures back into Design) — as opposed to a plain
    write-once SDLC flow, since agent behavior is non-deterministic and
    needs evaluation loops, not just unit tests.
- **Success metric**: The generated story follows the user's request
  (characters, setting, genre), matches the requested length (±10%
  tolerance), and is coherent — no repetition or going off-topic — judged
  manually during demos.

### What

**Who**: No specific persona or genre restriction — this is a technical demo
of "submit a request → get a story"; genre/style stays open.

**General requirements** (what the software must do, not yet how):
1. **Create a story request**: user enters genre, character setup (role,
   personality, background...), setting, and desired length.
2. **Find a matching plot**: the system finds the closest plot to the
   request within the bank of 1000 famous plots.
3. **Generate a complete story**: based on the matched plot plus the user's
   request, produce a complete, coherent story at the requested length
   (±10%).
4. **Account management**: register, log in; each user has a history of
   stories they've created.
5. **Edit a story**: the user can ask, in natural language, to revise any
   part of a generated story.
6. **Rating**: the user rates both how well the matched plot fit, and the
   quality of the final generated story.
7. **Export a story**: download the story as a .txt/.md file.
8. **Multiple concurrent users** are not blocked/queued behind each other
   while the system is generating a story.

**Scope (Out, for this phase)**: collecting/curating a real dataset for the
1000 plots (mock data is used instead), billing/complex permissions,
multi-language UI, a separate mobile app, social features
(share/comment/follow).

### How

Only decisions already locked in; everything else is deferred to the
implementation plan:
- **Stack**: Backend Python + FastAPI, Frontend Vue.js, Database PostgreSQL.
- **Auth**: JWT.
- **Story generation handling**: modeled as an **agent loop** (not a single
  LLM call) running as a background task + frontend polls job status,
  without blocking the request — satisfies the "multiple concurrent users"
  requirement (item 8) and the agent-loop secondary goal above.
- **Deploy target**: not important at this stage (cloud/VPS/bare-metal are
  all fine); the design should not depend on a specific deploy platform.

**Deferred to the implementation plan**:
- Plot matching algorithm (embedding similarity / LLM-based / tag-based).
- Specific LLM provider (OpenAI/Anthropic/Gemini/other).
- Background job infrastructure details (FastAPI `BackgroundTasks` chosen at
  the conceptual level; concrete implementation details decided when needed).
- Detailed data model / DB schema.

## Status
Why/What (general requirements) agreed per the Business Analysis framework.
Next step: write the implementation plan for the technical decisions still
open under How.
