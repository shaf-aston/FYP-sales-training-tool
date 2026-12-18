# Logs and timings

Overview and shared words: [CORE-FLOW](../../../CORE-FLOW.md) and [GLOSSARY](../../../GLOSSARY.md).

`core/infra/logs/` is the one place the app writes down what it did. `store.py` is the only writer: `data/logs/<stream>/<UTC day>.jsonl` (folder: `LOGS_DIR`, default in `limits.yaml`), plus a log line.

| Stream | Made by | Holds |
|---|---|---|
| `events/` | `events.py` `SessionAnalytics.record` | what happened in each chat |
| `timings/` | `timing.py` `span` / `@timed` | how long each step took, nested: request > turn > script step > `llm` call |
| `feedback/` | `feedback.py` `save_feedback` (from `/api/feedback`) | ratings and comments, with their session |

`backend/request_log.py` switches logging on and wraps every `/api` request in the outer span (request id, session id, route, status; `Server-Timing` and `X-Request-ID` headers back to the browser). To time a new step, put `@timed` on it. Read the numbers: `python scripts/timings_report.py data/logs/timings [session_id]`.
