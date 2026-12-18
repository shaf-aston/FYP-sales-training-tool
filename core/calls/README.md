# Uploaded calls

Overview and shared words: [CORE-FLOW](../../CORE-FLOW.md) and [GLOSSARY](../../GLOSSARY.md).

A learner pastes or uploads a real call's transcript. `backend/routes/calls.py` hands it to `core/calls/reader.py`
`read_call`, which never calls the AI and never stores anything:

1. `transcript.py` `parse`: cleaned lines (BOM, line endings, `noise` from `calls.yaml`) go through `PARSERS` in order;
   the first layout that finds two or more speakers wins. Turns by one speaker in a row are merged.
2. `roles.py` `assign_roles`: the rep is the speaker the learner names, else the one asking the most questions
   (`sure` only with a clear lead), else the first speaker. The prospect is whoever else talked most.
3. `profile.py` `build_profile`: `calls.yaml` patterns over the prospect's own sentences give background, needs, pains,
   budget (a sum said next to spending words), objections (typed like buyer.yaml concerns), difficulty and
   personality, each with its `evidence`.

`/api/calls/review` replays the call as a sell-mode transcript (`CallReading.history`: rep = learner side) through
`sell_service.review_transcript`, the same review a practice session gets. Practising against the prospect is
`/api/sell/init` with `custom_buyer`: `custom_buyer.py` checks it, the buyer opens with `custom_opening_lines` and raises
the call's objections (`BuyerSession(objection_bank=...)`). With `replay` (the call up to a turning point, ending
with the prospect) the session starts there instead: `BuyerSession.continue_from` settles readiness and counts from
that transcript the same way a rewind does (`_settle`), and the prospect's last line is what the learner answers.

**A recording instead of a transcript**: `/api/calls/transcribe` sends the audio to speech-to-text
(`core/infra/providers/transcribe.py`, Groq Whisper), then `core/calls/audio.py` has the AI label each segment Speaker A
or B (the one AI step in calls) and writes ordinary `[m:ss] Speaker A: ...` lines. The learner checks them and reads
the call like any transcript. Only this route accepts bodies past the 1 MB cap (`transcription.max_upload_bytes`).

**A recording past 25 MB** (Groq's per-file limit, `transcription.max_bytes`): `core/calls/audio_parts.py`
`transcribe_in_parts` copies it into a temporary folder and has ffmpeg (no shell, `split_timeout_seconds`) cut it into
`part_seconds` parts, each re-encoded as mono 16 kHz mp3 at `part_kbps` so it fits the limit. Each part is transcribed,
its segments are shifted by the part's start (ffmpeg's own part list), and the speakers are labelled once over the
joined call, so A and B stay the same people from start to end. The folder is always deleted. A recording at or under
the limit is still one request. Without ffmpeg on the server (`can_split`), the limit is 25 MB as before
(`AUDIO_TOO_BIG`, 413); a file ffmpeg cannot decode is `AUDIO_UNREADABLE` (400).

**Adding a transcript format**: write one parser in `transcript.py` (`(lines, cfg) -> list[Turn] | None`), add it to
`PARSERS` before any looser layout that could claim its text, and add a sample of the real export to
`tests/test_calls_transcript.py`. Junk lines a tool adds go in `calls.yaml` `noise`.
