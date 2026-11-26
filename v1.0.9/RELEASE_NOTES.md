# DBView 1.0.9

The "rock solid" release: queries do exactly what you wrote and can be stopped, connections heal
themselves, credentials are handled properly, and first-time users see a real result in seconds.

## Queries
- **Stop a running query.** Run turns into Stop while a query runs (Esc in the editor, or ⌘.).
  Postgres and MySQL cancel the statement on the server, not just in the app.
- **Statements run in the order you wrote them**, on one connection, and a failure never re-runs
  statements that already succeeded.
- **Results you can trust:** empty results keep their column headers, `INSERT … RETURNING` shows
  the returned rows, a query that returns nothing no longer leaves the previous result on screen,
  and Postgres timestamps, dates and numerics display correctly.
- **No silent 100-row cap** outside the editor: exports and workbook cards get all their rows
  (cards are capped at 10,000 and say so).
- **MongoDB `db.collection.find(…)` works in the editor**, including `.sort/.skip/.limit`.
- **SQL scripts split correctly:** Postgres `$$` function bodies, MySQL `DELIMITER` blocks and
  `\'` strings, triggers and mysqldump headers. Imports run in one session, so a dump's `SET`
  statements apply to the statements after them.
- **SQLite NULLs show as NULL** (they showed as 0 or an empty string).

## Connections
- **Reconnects on its own** after sleep, a VPN change or an SSH drop. If a connection is really
  gone, your tabs stay put with a Reconnect button. A write that was interrupted is never retried
  automatically.
- **Picks up where you left off:** DBView reconnects to your last connection and reopens its
  database and tab on launch (Settings → General to turn it off).
- **Errors you can act on:** connection failures say what went wrong and what to try, and stay on
  screen in the connection form instead of disappearing after three seconds.

## Security and privacy
- **SSH servers are verified.** The first time you connect through an SSH server, DBView shows its
  key fingerprint and asks you to confirm it. If a server's key ever changes, DBView blocks the
  connection.
- **Saved passwords now persist on Windows and Linux** (they were only kept for the session).
- **AI API keys move to your system keychain** automatically, and the encrypted sync bundle now
  includes your Gemini key.
- **Nothing loads from the internet at runtime:** the editor and fonts ship inside the app.
- **Usage data is opt-out with notice:** nothing is sent until you've seen what's collected.
  Settings → Privacy & Security lists every network connection DBView makes. See PRIVACY.md.
- MongoDB connection-string passwords move to the keychain and are no longer written to logs.

## Everything else
- **Try DBView with a sample database** from the home screen or the end of onboarding: a small
  blog database with a guided tab of example queries.
- **Crash recovery:** if part of the window fails, that panel shows a recovery card instead of the
  whole window going blank. Your connections and queries are safe.
- **Shortcuts that behave:** ⌘W closes what you're looking at (never a hidden tab), ⌘1–9 switch
  tabs, ⇧⌘T reopens a closed tab, `?` lists every shortcut.
- **Safe Mode asks before any statement that changes data** ("Run once" / Cancel) everywhere:
  the editor, imports, structure edits and MongoDB.
- **Cloud Sync:** deleted saved queries, workbooks, templates and history no longer come back
  after syncing with another device.
- What's New appears once after you update.

## Also in this update
1.0.8 wasn't released on its own, so its fixes arrive here too:
- **MySQL:** a clear error when no database is selected, and table and column names are quoted
  properly.
- **Postgres:** generated DDL now includes foreign keys, indexes and check constraints.
- **Cloud Sync:** your master password is checked before secrets are saved or uploaded.

## Before you upgrade
- **Windows and Linux:** re-enter saved database passwords once (they were never stored before).
- **macOS:** "Close Window" in the app menu is now ⇧⌘W; ⌘W closes the current tab or panel.
- **SSH connections** ask you to confirm the server's fingerprint once.
