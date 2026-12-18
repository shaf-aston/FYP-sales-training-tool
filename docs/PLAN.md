# What's left

Everything that needs no outside input is built, merged and checked live. What is still open is below; finished work
is in the git history (PRs #101 to #105 and later).

**Method:** R = rules, M = our own model (Kaggle), G = Groq. Rules come first; Groq only where new sentences must be written.

## 1. Waiting on you (no code)
1. **Groq console:** accept the terms for `canopylabs/orpheus-v1-english`, so server voice works (now it's the browser
   voice). Then confirm `POST /api/speech` returns audio.
2. **Netlify:** unlink the repo. Its failing checks on PRs are not ours.
3. **Google login and email links (optional):** built and off. Put `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET`
   and/or `RESEND_API_KEY` / `MAIL_FROM`, plus `SITE_URL`, in the VM's `.env` (docs/SETUP.md) and they appear.
4. **Fathom transcripts** for section 2, and **Kaggle** access for section 3.

## 2. Needs the real calls (Fathom export) · R

**Blocker:** the Fathom vault lives on your computer (`../GRWTH OS/vault/raw/fathom`, see `config/buyer.yaml`). Upload
20 to 50 text transcripts to a private folder a session can read. Nothing personal is committed: only derived numbers
and anonymised lines.

1. **Calibrate call review** on 10 to 20 real calls: hand-label each rep turn good / ok / weak, tune the
   `turn_rating.yaml` thresholds until agreement is at least 80%, and record the numbers in the yaml comments.
2. **Realism reference** for the sell-mode buyer: reply length, questions per turn and objection rate per real
   prospect. Until then `tests/test_buyer_lines.py` uses rough bands.
3. **Real prospect line bank:** anonymised prospect lines per move and topic for `config/prospect_lines.yaml`.
4. **Rep's words thresholds** re-checked on real top-rep calls (today measured on written examples).

## 3. Our own models (Kaggle) · M

**Blocker:** a Kaggle GPU notebook, plus the labelled data from section 2. Every model is exported small (ONNX or a
pickle under 5 MB), runs on the VM CPU, and is opt-in behind config, with rules as the fallback.

1. **Objection classifier:** TF-IDF + logistic regression on the labelled objections, against the phrase lists on a
   held-out 20%. Ship only if F1 is at least 5 points better.
2. **Stage classifier:** the same recipe, on script lines per stage plus hand-labelled call turns.
3. **Tuned meaning matcher:** fine-tune bge-small on (script question, how reps say it) pairs. Adopt it only if none of
   the buy-mode hearing tests, SOP adherence or Rep's words gets worse.
4. **Speaker separation** for mono recordings: test pyannote on a few labelled recordings; adopt it only if it runs on
   the VM in under 2x real time.
