# BrandSync — High-Level Design

One file, whole system. This is the "how it actually works" doc — read this before touching the code, README.md is setup instructions, this is architecture.

## 1. What it does, in one sentence

You give it a website URL. It scrapes the site, negotiates a creative brief between two AI agents, generates candidate images, music, and a voiceover, turns the images into video clips, mixes everything into a final ad, and then lets you send free-text feedback ("make the music warmer") that surgically regenerates only the affected piece.

## 2. Why this counts as "agentic" and not just a pipeline

Three things make this more than a chain of API calls:

1. **Negotiation, not one-shot generation.** The Strategist and Critic actually argue. The Critic can reject a brief; the Strategist can either revise or push back with a `rebuttal`, and the Critic has to engage with that reasoning next round instead of repeating its rejection. See §4.
2. **Structural scoping, not prompt-based hoping.** When feedback is visual-only, the agent handling the regeneration (`creative_director_images_agent`) literally has no music/voiceover tools wired into it — it cannot touch audio even if it wanted to. Scope is enforced by what tools an `LlmAgent` is given, not by an instruction telling it to behave.
3. **Real handoffs with validated contracts.** Every stage passes a Pydantic model (`BrandBrief`, `AssetBundle`) to the next, not a blob of text. A failure is localized to one stage, and the pipeline is resumable from whichever stage last succeeded.

## 3. System diagram

```
                         ┌─────────────────────────────────────────┐
                         │              FRONTEND (React)             │
                         │  Home → Generation (SSE control room)     │
                         └───────────────┬─────────────────────────┘
                                         │ REST + SSE (/api/*)
                         ┌───────────────▼─────────────────────────┐
                         │           FASTAPI BACKEND                 │
                         │  routes.py → orchestrator.py → agents/    │
                         └───────────────┬─────────────────────────┘
                                         │
        ┌────────────────────────────────┼────────────────────────────────┐
        │                                │                                │
┌───────▼────────┐            ┌──────────▼──────────┐          ┌──────────▼──────────┐
│   STRATEGIST    │            │  CREATIVE DIRECTOR   │          │   POST-PRODUCTION    │
│  (Claude Sonnet)│◄──rebuttal─┤   (Gemini 3.1 Pro)   │          │   (Gemini 3.1 Pro)   │
│       ▲         │            │                       │          │                      │
│       │critique │            │  Nano Banana Pro      │          │  Veo 3.1 Lite        │
│  ┌────▼────┐    │            │  (images, parallel)   │          │  (image→video, ×N)  │
│  │ CRITIC  │    │            │  Gemini Flash         │          │  FFmpeg              │
│  │(Claude) │    │            │  (image ranking)      │          │  (concat + mux)      │
│  └─────────┘    │            │  Lyria 3 (music)      │          └──────────────────────┘
│  LoopAgent,     │            │  Gemini TTS (voice)   │
│  ≤4 rounds      │            └───────────────────────┘
└─────────────────┘

                         ┌─────────────────────────────────────────┐
                         │              SUPERVISOR                   │
                         │  (Gemini Flash) — classifies post-hoc      │
                         │  user feedback, routes to exactly one      │
                         │  of the three agents above, scoped to      │
                         │  only the asset that needs to change       │
                         └─────────────────────────────────────────┘

STORAGE: Supabase Postgres (sessions, cached_generations) + Supabase Storage (images/audio/video)
         Falls back to pure in-memory + local disk when Supabase isn't configured.
```

## 4. The five agents

All defined in [`backend/app/agents/agents.py`](backend/app/agents/agents.py), built on Google ADK (`LlmAgent`, `LoopAgent`, custom `BaseAgent`).

| Agent | Model | Tools | Job |
|---|---|---|---|
| **Strategist** | Claude Sonnet 4.6 | `scrape_website`, `submit_brief` | Reads the target site, writes a `BrandBrief` |
| **Critic** | Claude Sonnet 4.6 | none (pure judgment) | Accepts or rejects the brief against 4 hard criteria |
| **Creative Director** | Gemini 3.1 Pro | `generate_image_prompts`, `generate_and_rank_images`, `generate_music_and_voiceover`, `package_assets` | Turns an approved brief into images + music + voiceover |
| **Creative Director (images-only)** | Gemini 3.1 Pro | `generate_image_prompts`, `generate_and_rank_images` only | Scoped variant used for visual-only feedback — structurally cannot touch audio |
| **Post-Production** | Gemini 3.1 Pro | `generate_motion_prompts`, `generate_veo_video`, `sync_final_video` | Turns the asset bundle into `final.mp4` |
| **Supervisor** | Gemini 3.5 Flash | none | Classifies post-completion user feedback and routes it |

**Why Claude for the Strategist/Critic loop specifically:** this is the one place in the system that's pure text reasoning and negotiation, not generation against a specific API (image/video/audio). The model provider is deliberately decoupled from the agent's tools here — everywhere else, the agent calling a Google generation API also runs on a Gemini model.

### 4.1 The negotiation loop in detail

```python
brief_loop = LoopAgent(
    sub_agents=[strategist_agent, critic_agent, critique_gate],
    max_iterations=4,
)
```

Each round: Strategist writes/revises `BrandBrief` → Critic scores it against 4 criteria (visual style specific enough to brief a photographer, voiceover length matching the computed word budget for video duration, music genre+mood both present, real hex palette values) → `critique_gate` (a custom `BaseAgent`) checks if the Critic returned `accept: true` and, if so, yields an `escalate=True` event that breaks the `LoopAgent` early. Without that gate, every run would burn the full 4 rounds of Claude calls even when the brief was accepted on round 1.

If rejected, the Strategist's `submit_brief` tool accepts an optional `rebuttal` argument — the Strategist can defend a choice instead of capitulating, and the Critic sees that rebuttal text on the next round and has to respond to it specifically.

## 5. Data contracts (what actually moves between agents)

- **`BrandBrief`** ([`schemas/brand_brief.py`](backend/app/schemas/brand_brief.py)) — business name, one-liner, target audience, core message, CTA, color palette (4 hex values), visual style (aesthetic/photography style/mood/do-nots), audio direction (music genre, voiceover tone, one of 8 fixed Gemini TTS voice names), and the voiceover script itself (~12-15 words, hard-capped by Veo's 8s clip length at ~2.2 words/sec).
- **`AssetBundle`** ([`schemas/assets.py`](backend/app/schemas/assets.py)) — hero image path + reasoning, all image candidates, music path/prompt, voiceover path/script/duration. This is what Post-Production consumes.
- **`RankedImage`** — one `ImageCandidate` (index, path, prompt) plus a 0-10 `score` and a text `reasoning` from the Gemini Flash ranker call.

Everything is a Pydantic model validated at each handoff — a malformed brief fails at the Strategist stage, not three stages later as a confusing Veo error.

## 6. Request lifecycle — what happens after you paste a URL

1. `POST /api/generate` → creates a `Session` (in-memory, mirrored to Supabase if configured), kicks off `run_full_pipeline` as a FastAPI background task, returns `session_id` immediately.
2. Frontend opens `GET /api/sessions/{id}/events` — a Server-Sent Events stream. Every agent action (`thinking`, `tool_call`, `tool_result`, `message`, `handoff`, `error`, `done`) is translated from raw ADK `Event` objects into a `SessionEvent` and pushed onto an `asyncio.Queue`, which the SSE generator drains.
3. **Cache check first.** If this URL was generated before, `cloud_cache.get(url)` short-circuits the entire pipeline and replays the same event shapes instantly, for free.
4. **Strategist phase** → **Director phase**, each wrapped so a failure in one doesn't lose the work of the ones before it (`session.state` accumulates `brand_brief`, then `asset_bundle`; `resume_pipeline` re-enters at whichever key is missing).
5. **The pipeline stops.** No Post-Production, no Veo spend, until a human approves a hero image — see §6.2. The SSE stream closes with an `awaiting_approval` event; the frontend renders the candidate grid and waits.
6. Human approves (or overrides) → **Post-Production phase** runs → on success, the whole `session.state` gets written to `cached_generations` keyed by URL, and any local scratch files get uploaded to Supabase Storage and deleted from disk.

### 6.1 Why SSE and not polling or WebSockets

Generation takes minutes (Veo alone is a long-running async operation polled to completion). SSE gives a one-way live feed with automatic reconnect-and-replay (`session.events` is replayed in full to a client that connects late), without the bidirectional complexity WebSockets would add for a UI that never needs to send data back over the same channel — feedback and hero selection are just separate POSTs.

### 6.2 Human approval gate (best-image selection)

Every candidate image Nano Banana Pro generates becomes its own paid Veo clip regardless of which one leads — so which image is "hero" isn't cosmetic, it's the one irreversible, money-spending decision in the run. Rather than trusting the Gemini Flash ranker's pick outright, the pipeline pauses right after ranking and requires a person to confirm it.

- **Backend**: `_pause_for_hero_approval` (`orchestrator.py`) emits `awaiting_approval` with the ranker's `winner_index` and then returns — `run_full_pipeline` does **not** auto-chain into Post-Production. `POST /api/sessions/{id}/select-hero` (→ `select_hero_image`) is what actually starts Post-Production: pass the ranker's own winner to just approve it, or a different candidate index to override it. The same endpoint doubles as a post-hoc override after a video already exists (re-runs Post-Production, re-pays for Veo, since the video frames have to match the new hero).
- **Frontend**: `AssetGrid.jsx` renders the ranked candidates with the ranker's reasoning per image and an **Approve & Generate Video** button defaulting to the AI's pick; tapping a different candidate first overrides the choice before submitting.
- This is the "best image selection" piece — the AI ranks and recommends, a human decides, matching how the rest of this workflow (plan → approve → execute) is meant to work.

### 6.3 Bias mitigations

Two concrete, targeted fixes are implemented — both scoped to specific, cited failure modes, not a general "debias everything" claim:

- **Representation directive** (`prompts.py`, both `DIRECTOR_INSTRUCTION` and `DIRECTOR_IMAGES_ONLY_INSTRUCTION`) — when a prompt includes people, the Director is instructed to vary who appears (age, gender, skin tone, body type) across the candidate set instead of letting every candidate default to the same look, unless the brief's target audience specifically calls for a narrower depiction. Addresses the documented finding (Stanford HAI, Bianchi et al.) that text-to-image models default to stereotyped, narrow representation even without demographic language in the prompt — the fix is to make the instruction explicit rather than relying on the model's undirected default.
- **Ranker position-bias mitigation** (`image_ranker.py`) — candidate images are shuffled into random presentation order before every ranking call, each one labeled with its real candidate index so the shuffle doesn't break the response mapping. Previously, candidates were always presented in the same generation order, meaning any positional preference in the Gemini Flash judge (a documented effect in LLM-as-judge research — 10-15 points of win-rate swing from slot order alone) would have systematically favored whichever slot, not whichever image, every single time this pipeline ever ran.

What this is **not**: a comprehensive bias audit, a fairness metric, or a guarantee of balanced output — it's two specific, well-scoped interventions against two specific, cited failure modes. The human approval gate (§6.2) remains the backstop that catches whatever these two don't.

## 7. Post-completion feedback loop

`POST /api/sessions/{id}/feedback` → `handle_feedback` in `orchestrator.py`:

1. Supervisor (Gemini Flash) classifies the free-text feedback against the current brief and returns `{target_agent, interpretation, instructions_to_agent, asset_scope}`.
2. Routing:
   - **`strategist`** → brief gets revised → cascades through Director and Post-Production (a brief-level change plausibly touches everything downstream).
   - **`creative_director`** with `asset_scope` containing `images` → the *scoped* images-only Director agent runs, then Post-Production re-runs (new hero frame needs new Veo clips).
   - **`creative_director`** with `asset_scope` containing `music`/`voiceover` → no LLM agent call at all. `_rewrite_audio_direction` (a single Gemini Flash call) merges the feedback into the existing direction as one coherent description instead of concatenating old + new instructions, then calls Lyria/TTS directly, then **remuxes the existing Veo clips** — no video regeneration, no Veo cost.
   - **`post_production`** → mix-only re-render (e.g. "voiceover is too quiet").
3. Whatever ran gets cached again under the same URL.

The point of this design: the cost of a feedback round is proportional to how much actually needs to change, not a flat "regenerate everything" tax.

## 8. Session state & persistence

`SessionStore` ([`storage/session_store.py`](backend/app/storage/session_store.py)) is in-memory by default (`dict[str, Session]`) and optionally mirrors every state change to a Supabase `sessions` table if `SUPABASE_URL`/`SUPABASE_KEY` are set. This matters specifically for free-tier deploys (e.g. Render) that sleep after idle and wipe local process memory/disk — without the Supabase mirror, a session would 404 after the backend went to sleep and woke back up. With no Supabase configured, every persistence call is a silent no-op and local dev behaves exactly like a pure in-memory store.

Generated artifacts (images/audio/video) follow the same pattern: written to local disk under `artifacts/{session_id}/` during generation, then uploaded to Supabase Storage and the local copy deleted once a phase completes — local disk is scratch space, not the source of truth, when cloud storage is configured.

## 9. Frontend

React 18 + Vite + Tailwind + React Router, two pages:

- **Home** — URL input, kicks off `POST /api/generate`.
- **Generation** ([`pages/Generation.jsx`](frontend/src/pages/Generation.jsx)) — the "control room." A left sidebar shows all 5 agents (Critic's events get folded into the Strategist's column, since it's a sub-role of the same negotiation) as live-updating cards driven purely by the SSE event stream reduced into per-agent state (`idle` / `active` / `done`). The main panel renders whatever's ready — brief card, candidate image grid, video player — as soon as the corresponding state key shows up, not gated on the whole pipeline finishing.

`api/client.js` is a thin fetch/SSE wrapper; `VITE_API_BASE_URL` switches it between the local Vite proxy (dev) and a deployed backend origin (prod) at build time.

## 10. Cost-relevant design choices

- **URL-based caching** — a repeat URL never touches a paid API again.
- **`critique_gate` early exit** — accepted briefs stop the negotiation loop immediately instead of always spending 4 rounds of Claude calls.
- **Scoped feedback regeneration** (§7) — audio-only feedback never re-runs Veo.
- **Veo retries with backoff, but only for transient failures** — a safety-filtered generation (same image + prompt) is not retried, since it would fail identically and just waste the call.

Rough cost per fresh URL at the default settings (`IMAGE_CANDIDATES=2`, `VIDEO_DURATION_SEC=8`): ~$1.25–$1.50, dominated by Veo (~$0.80) and image generation (~$0.27). See `config.py` for every model ID and knob.

## 11. Known gaps / where this is intentionally unfinished

- **Bias mitigation is partial, not comprehensive** (see §6.3 for what's implemented — a representation directive in the image prompts, and shuffled presentation order to blunt ranker position bias). What's still missing: no automated check that a candidate set actually came out varied (the directive is a prompt instruction, not a verified constraint — nothing measures the output), no mitigation for self-enhancement/verbosity-style judge bias beyond position, and no bias consideration anywhere outside the image pipeline (music genre choices, voiceover tone/voice selection, scraped-copy interpretation are all unexamined). Further mitigation work is under active research, not yet scoped.
- **`robots.txt` is not checked before scraping** (noted in the README roadmap).
- **No automated tests** — this is the immediate next thing to add before layering more features on top, per the current project priority.
