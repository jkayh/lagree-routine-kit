# 1. Class list: which classes do I teach, and which still need a routine?

**Goal:** once a week, get the list of classes you're assigned at each studio (this month and next) and see which ones have no routine yet.

## What your assistant needs
- Your studio schedule pages, and your instructor name exactly as the schedule shows it.
- Browser access while you're signed in, if the schedule isn't public. Otherwise, paste the schedule text in yourself.

## Steps (give these to your assistant)
1. Open each studio's schedule and filter to my name. Read every class from today through the end of next month: date, day, start time, class name.
2. Studios change instructors, so re-read the schedule each time. Don't assume last week's pattern.
3. Compare with the tracker sheets: a class "has a routine" if a tab title contains its date (`12/9`, `12/2 & 12/9`, `12/9 ★` all count).
4. Report: classes in the next 14 days with no routine yet, grouped by studio.

## Tips from the original setup
- **Mariana Tek** studios usually expose a public classes feed, e.g. `https://<studio>.marianatek.com/api/customer/v1/classes?min_start_date=YYYY-MM-DD&max_start_date=YYYY-MM-DD&page_size=500`. Filter by your instructor name.
- **Walla** schedule widgets are embedded iframes. Use the weekly view with the instructor filter and page week by week. Check the week label really changed after each "next week" click; the arrow sometimes ignores clicks.
- Ask your assistant to do this on a schedule (e.g. every Monday morning) if it supports scheduled tasks.

## With the Routine Builder (Claude)
Have Claude write the classes to the builder's storage, collection `schedule`, document `assigned`:
```json
{"updatedAt": "<ISO time>", "source": "<where it was read>",
 "classes": [{"studio": "studioA", "date": "12/9", "day": "Wed", "time": "6:00 AM", "name": "<class name>"}]}
```
The Classes tab then shows every assigned class with its status, and the Create tab offers only classes without a routine.
