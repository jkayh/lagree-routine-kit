# 2. Build a class and log it

**Goal:** go from a list of moves (or a request for ideas) to a correctly formatted tab in the right studio's sheet.

## Option A: send moves in chat (any assistant)
Message format that works well:
```
12/9 at Studio A
Core: Saw, R Wheelbarrow + Up & Downs, Bear
Left leg: Elevator Lunge 1B, Skating, Side Lying Leg Press
Left oblique: Side Plank, Twister, R Twisted Saw
Arms: Bicep Curl, Tricep Pull, Lat Pull, Shoulder Press
Core: R Kneeling Crunch, Straight Arm Crunch, Leg Lifts
```
The assistant should then:
1. Check the class is 45 minutes and every block meets the timing rule (legs 2+ min per move, others 1+).
2. Check equipment against that studio's "does NOT have" list.
3. Fill missing tensions from the same studio's sheet; ask for any it can't find.
4. Add Target Muscle Group from the move library; ask about unmapped moves.
5. If the same routine already has a tab at this studio, rename that tab (`12/2 & 12/9`) instead of adding one.
6. Otherwise create the tab in the template format, with the Muscle Recap row last.

## Option B: plan with help
Ask, for example: *"Plan a 45-minute class for 12/9 at Studio B, glute-focused legs, no G moves, single-arm day."* Review it, adjust, then say "log it" to run Option A.

## Option C: Routine Builder (Claude)
Build the class in the Create tab (it enforces the 45-minute clock, timing, equipment and shows the muscle heat map), press **Send to Claude**, then tell Claude "routine ready". Claude reads routines with `status: "ready"` from the builder's storage, writes the tab, then marks them `added` with the tab name.
