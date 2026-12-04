# 3. Reuse check: can I repeat this routine?

**Rule:** don't reuse a routine for a class if any client booked in that class also took a class where you taught the routine. (Same studio by default; across studios too if clients cross over.)

## What your assistant needs
- Read-only access to class rosters (who booked) on the studio's staff/booking site, while you're signed in.
- Never press anything that books, cancels, checks in or messages clients.

## Steps
1. Find the upcoming classes this week that don't have a routine yet.
2. Read the booked names for each upcoming class and for the recent classes whose routines you might reuse (about 4 weeks back is enough).
3. Don't store names. Turn each name into a short code: lowercase it, strip accents and anything that isn't a letter, take the SHA-256 hash, keep the first 12 hex characters. Compare codes, not names.
4. For each upcoming class, list the past routines that share **no** codes with it ("safe to reuse"), and the ones that do ("can't reuse", with the repeat clients shown as "First L." only).
5. Bookings change. Re-check close to class time (the original ran Tue, Fri and Sat at 5:45 AM).

## Site tips
- **Mariana Tek** admin: each class page lists reserved names under "Class". Lines like "(She/her)" are pronouns, not names.
- **Walla** staff site: day view, open your class's "checked-in / booked / capacity" link; read "In-Person Roster (n)". The count shows (0) until it loads, so wait for a stable count. Ignore the waitlist unless you want it.

## With the Routine Builder (Claude)
Write one document per class to collection `rosters`, id `<studio>-<YYYY-MM-DD>-<HHMM>`:
```json
{"studio": "studioA", "date": "12/9", "time": "6:00 AM", "booked": 11, "readAt": "<ISO time>", "codes": ["3f2a9c0b1d4e", "..."]}
```
plus `rosters/_repeats` = `{"names": {"<code>": "First L."}}` for clients booked in more than one stored class only. The Reuse check tab then shows safe and unsafe routines for this week automatically.
