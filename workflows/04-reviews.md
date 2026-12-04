# 4. Reviews: what are clients saying about my classes?

**Goal:** collect reviews of your classes from your studio's booking site and ClassPass, read-only, and see which routines landed well.

## Rules
- Read only. Never reply to, flag or delete a review.
- Store reviewers as "First L." only.
- Check each site's terms of use before automating access.

## Steps
1. **Booking site** (e.g. Walla's marketing-center reviews, filtered to your staff name, last 90 days): for each review read the rating, text, submitted date and the class line ("<class> w/ <you> at <time>"). If the review doesn't show the class date, match it to the latest day on or before the review when you taught at that time.
2. **ClassPass** studio pages (`classpass.com/studios/<studio-slug>?reviewsPage=N`): read every page. The first 3 cards are featured repeats without dates; skip them. ClassPass shows only relative dates ("4 days ago", "last month") and first names, so mark those dates as approximate. Expand "read more" before reading the text.
3. Match each review to you: "with <you>" or your name in the text = strong match; class time only = it may be about the class rather than you.
4. Optional: add " ★" to the tracker tab of a class that got a clearly positive review.
5. Run it weekly (the original ran Sunday nights).

## With the Routine Builder (Claude)
Write one document per review to collection `reviews`:
```json
{"source": "booking|classpass", "studio": "studioA", "date": "12/9", "dateKind": "class|approx|unknown", "time": "6:00 AM",
 "className": "...", "rating": 5, "text": "...", "reviewer": "First L.", "match": "name|time|name+time", "url": "...", "readAt": "<ISO time>"}
```
plus `reviews/_meta` = `{"readAt": "<ISO time>", "sources": {"booking": {"ok": true}, "classpass_studioA": {"ok": true}}}`. The Reviews tab shows them with a studio filter and average rating.
