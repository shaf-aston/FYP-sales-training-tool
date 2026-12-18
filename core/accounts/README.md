# Accounts

Overview and shared words: [CORE-FLOW](../../CORE-FLOW.md) and [GLOSSARY](../../GLOSSARY.md).

Optional: everything works logged out. `backend/auth.py` owns the login cookie (signed, HttpOnly, SameSite=Lax,
Secure) holding the user id and a session version; logging out bumps the version, so every copy of the cookie stops
working. Routes in `backend/routes/account.py` and `team.py` call the stores in `core/accounts/`, which never import
Flask. `db.py` keeps one SQLite file (`DB_PATH`), a short connection per use (`connect(write=True)` takes the write
lock first, so a check-then-insert cannot race), WAL, and `secure_delete`; a migration is appended to `MIGRATIONS`,
never edited once shipped. Deleting an account deletes everything kept for it and checkpoints the log. A team always
keeps a manager (`teams.keep_a_manager`). Managers get insights (`/api/team/insights`, `.csv`):
`core/training/team_insights.py` turns members' synced skill history into levels (recent averages) and coaching
guidelines, every guideline a sentence from `config/insights.yaml` filled with the numbers that triggered it. Wrong passwords are capped per email (`auth.LoginThrottle`).
