# Italiano offline

John's Italian flashcards as a home-screen app that works with no internet.

Open https://johnnutt22.github.io/italian-cards/ in Safari, tap Share, then Add to Home Screen.
Scores stay on the phone. Tap "Copy results for Claude" when back online and paste them in the Learning Italian chat.

## Updating the app (for Claude)

1. Read the live "My Italian words" page source (the claude.ai artifact) and save it as a file.
2. Save each database doc as `SEED/<collection>/<doc>.json` (progress/current, progress/sort, flash/stats, flash/focus, flash/later, flash/examples, time/stats, practice/stats, check/stats, check/sound, review/stats, review/voice, sound/stats, review/sound, say/stats, check/say, review/say, verb/stats, check/verb, review/verb; skip any that don't exist yet).
3. Run `python3 rebuild.py PAGE.html SEED` here. It keeps the offline parts from the current `index.html`, bumps the cache version and writes a fresh `data.json`.
4. Test offline, commit and push. The phone picks up the new version on its second open while online.

Results pasted from the app may include `check`, `review` and `sound` lists. Merge `sound` into the `sound/stats` doc the same way as flash/stats (higher t wins per word, bigger count per day), `check` into check/stats (higher r, then more answers, then later s), and `review` days into review/stats (later at wins).
`reviewSound` days go into review/sound the same way as `review`.
`checkSound` is the Real check by ear: merge it into check/sound the same way as `check`.
`say`, `checkSay` and `reviewSay` are the Say it tab (English to Italian): merge them into say/stats, check/say and review/say the same way as `sound`, `check` and `review`. Say it doesn't touch the word chart.
`verb`, `checkVerb` and `reviewVerb` are the Verbs tab (every form of each verb): merge them into verb/stats, check/verb and review/verb the same way. Verbs don't touch the word chart either.
`ear` is a list of Sound card first-tries-of-the-day ({it, d, ok}) for the word chart: apply each to progress/current like the page does (skip if the word's `ear` already equals d; right adds a clean session, 3 = solid; a miss makes it shaky; pool words move into words).
