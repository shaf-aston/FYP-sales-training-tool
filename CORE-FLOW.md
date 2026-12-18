# CORE-FLOW

Practise a sales conversation against an AI, then see each turn rated and why.

Run it: see [README](README.md#-run-it). Words: see [GLOSSARY](GLOSSARY.md).

## Two modes, two engines

Modes are named for what the learner does.

| Mode | You are | The AI is | Engine | Page | API | Routes |
|---|---|---|---|---|---|---|
| Sell mode | salesperson | buyer | `core/sell_mode/buyer_session.py` `BuyerSession` | `/sell/` | `/api/sell/*` | `backend/routes/sell.py` |
| Buy mode | customer | seller | `core/buy_mode/seller_bot.py` `SellerBot` | `/buy/` | `/api/buy/*` | `backend/routes/buy.py` |

Shared routes: `backend/routes/knowledge.py` (`/api/knowledge`), `backend/routes/monitoring.py` (`/api/health`, `/api/feedback`). Open the engine for the mode you are working on. Nothing else decides the turn.

## Where things live

Each folder holds one job; its `__init__.py` says which. Imports point down or into `infra/`, never across modes.

```
core/
  infra/        plumbing, no sales knowledge: env, constants, loader, utils, phrases (the one "does this line say X?" rule), embedder (the one local meaning model), similarity (meaning match), logs/, providers/ (LLM, router, speech: Kokoro then Groq, with voice_marks: the script's stress marks heard; dictation: Parakeet then Groq)
  training/     learner tools both modes use: turn_rating, blemish (a trained second layer under it), quiz, drills, team_insights (a manager's view)
  sell_mode/    learner sells, AI buys: buyer_*, sell_service, sell_evaluator, session_review, call_stages, knowledge, real_calls, custom_buyer
  calls/        an uploaded real call, no AI: transcript (parsers), roles (rep / prospect), profile, reader (the one entry)
  accounts/     what is kept for a learner, SQLite: db (file, migrations), passwords, users, teams, library
  sop/          a team's sales SOP, no AI: document (txt/md/docx/pdf), outline, checklist, adherence
  buy_mode/     learner buys, script sells: seller_bot, flow, coach, stage
    script_engine/  seller (one turn), engine (next line), method (load YAML), config (check YAML), rep_words
      hear/     what the reply meant: verdict, recognise, meanings, shrug
      ai/       the only door to the AI: voice, line, gate, checks, judge, listen
      words/    writing lines: fill, echo, tone
backend/        transport: app, routes/, security
```

## Core flow (sell mode)

| # | Step | File | Why it exists |
|---|---|---|---|
| 1 | Browser posts the salesperson's line | `web/src/lib/api/client.ts` (`/api/sell/chat`) | The one place the UI talks to the API. |
| 2 | Route checks rate limit, session, message | `backend/routes/sell.py` `chat`; `backend/routes/_utils.py` `with_session` / `validate_message` | Transport. Shapes JSON, holds no sales logic. Sessions live in `app.extensions["sessions"]` (`Sessions(seller, buyer)`, two `SessionStore`s named for the AI's side). |
| 3 | Engine runs the turn | `core/sell_mode/buyer_session.py` `BuyerSession.process_turn` (and `redo`, which rolls itself back on failure); setup in `core/sell_mode/sell_service.py`, state in `core/sell_mode/buyer_state.py`, logs and analytics in `core/sell_mode/buyer_record.py` | Orchestrates: take readiness from the transcript replay (`session_review.build_review`, the same one the review shows, so live play and review cannot disagree), pick objection pacing, store history, save. |
| 4 | Pure rules decide | `core/training/turn_rating.py` (rating), `core/sell_mode/buyer_rules.py` (sold / walked / coaching hint), `core/sell_mode/buyer_moves.py` (the buyer's move), `core/sell_mode/buyer_lines.py` (a real prospect's line for it), `core/sell_mode/buyer_prompt.py` (buyer system prompt), `core/sell_mode/buyer_guardrails.py` (checks each AI reply) | Deterministic. No I/O, no HTTP, easy to test. The move (share, guard, stall, ask, lean in) comes from readiness, the seller's line and its turn_rating signals (`buyer.yaml` `moves`); a line from `config/prospect_lines.yaml` says it when one fits (filled from the persona, never twice a call, an answer's line close enough in meaning to the question), else the AI words it, told the move. The objection pacer adds the turn's objection after either. Seeded by session and turn, so a replay goes the same way; each turn's `move` and `source` (bank / ai) are logged. |
| 5 | Router picks a provider | `core/infra/providers/router.py` `complete` | Tries providers in order, falls back on failure. |
| 6 | Provider calls the LLM | `core/infra/providers/factory.py` → `providers/llm/groq.py` behind `providers/base.py` | Swap seam: every provider has the same interface. |
| 7 | Review and analytics | `core/sell_mode/session_review.py` (per-turn replay), `core/sell_mode/call_stages.py` (the call stage by stage, CAT's order, with why each stage matters; `config/call_stages.yaml`), `core/training/blemish.py` (a small trained model that adds what the rules missed, never changes a rating; `scripts/blemish/`), `core/sell_mode/sell_evaluator.py` (final score + grade), `core/infra/logs/events.py` (events to the log and `data/logs/events/`) | Everything shown after the session is rebuilt from the saved transcript. Every phrase check (buyer, rating, stages, score) goes through `core/infra/phrases.py`, so they agree on what was said. |

Buy mode: `backend/routes/buy.py` → `SellerBot.chat` → `core/buy_mode/script_engine/`: scripted lines from YAML; the AI only answers uncovered product questions, acknowledges what they said and judges close calls. How one turn is decided: [core/buy_mode/README.md](core/buy_mode/README.md).

## Config

Every tunable number lives in `config/limits.yaml` (also the security headers and env-var defaults); `core/infra/constants.py` is its only reader and refuses zero or negative values at start-up. LLM calls take a named profile from it (`**LLM["buyer_reply"]`), never literal numbers. Error text for the API lives in `backend/messages.py`.

Each module reads its own file, named like it: `buyer_session.py` / `buyer_prompt.py` / `sell_evaluator.py` → `buyer.yaml` (personas, difficulty profiles, prompt, `evaluation:`), `buyer_products.yaml`, `buyer_guardrails.py` → `buyer_guardrails.yaml`, `turn_rating.py` → `turn_rating.yaml`, `script_engine/` → `script/engine.yaml`, `methods/`, `offers/`, `script/common_sense.yaml`, `coach.py` → `coach.yaml`, `quiz.py` → `quiz.yaml`, `drills.py` → `drills.yaml`, `knowledge.py` → `knowledge_fields.yaml`. All go through `core/infra/loader.py` `load_yaml` (cached, returns a copy).

Questions: `hear/reply.py` `Reader` decides which parts of a buy-mode reply ask something (`core/infra/utils.py` `opens_question` reads the opening words); sell-mode turn rules keep their own lists in `turn_rating.yaml`. Analytics: every event goes through `SessionAnalytics.record`, with `mode: buy | sell`. Logs: [core/infra/logs/README.md](core/infra/logs/README.md).

Environment: `core/infra/env.py` is the only module that touches the environment (and loads `.env`); its defaults live in `config/limits.yaml`.

## Go deeper

Each part has its own note beside its code. Open the one you are working on.

| Part | Note |
|---|---|
| Buy mode: one seller turn, reading a turn's log line, rep's words, adding a product or script | [core/buy_mode/README.md](core/buy_mode/README.md) |
| Uploaded calls: transcripts, recordings, practising against the prospect | [core/calls/README.md](core/calls/README.md) |
| SOP review | [core/sop/README.md](core/sop/README.md) |
| Accounts and teams | [core/accounts/README.md](core/accounts/README.md) |
| Logs and timings | [core/infra/logs/README.md](core/infra/logs/README.md) |
| The web app | [web/CORE-FLOW.md](web/CORE-FLOW.md) |
