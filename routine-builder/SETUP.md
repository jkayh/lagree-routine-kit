# Routine Builder setup (Claude)

`routine-builder.html` is a single page built to run as a **Claude Artifact**. It stores your routines in the artifact's own storage and reads your tracker sheets and calendar through your Claude connectors. Outside Claude it opens, but only keeps routines in that browser and can't hand them off.

## 1. Edit the CONFIG block
Easiest: run the Setup interview in `AI-INSTRUCTIONS.md` and your assistant writes this block for you. To do it by hand, open the file in any text editor and find `const CONFIG = {` near the top of the script. Add one entry per studio (one, two or more; the example has two). For each:
- `label`: your studio's short name, shown everywhere in the page.
- `machine`: e.g. `"Mega Pro"` or `"Mini Pro"`.
- `colors`: the spring colour codes available there (`W`, `B`, `G`, `R`).
- `sheetId`: the long ID in your tracker's URL, `docs.google.com/spreadsheets/d/<this part>/edit`.
- `address`: used for calendar events.
- `lacks`: equipment that studio does NOT have, from `"well"`, `"bungee"`, `"monorail"`, `"floorStrap"`, `"redCables"`, `"cables"`. The page uses this to flag moves when you reuse a routine at the other studio.
- `calendarGuest`, `builderUrl`, `bookingSystem`: optional.

The key in front of each entry (`studioA`, `studioB`, …) is an internal id. Pick it once and never change it for a studio that has saved routines. With one studio, the page hides everything about reusing at another studio; with three or more, it offers a "Reuse at …" button per studio.

## 2. Publish it
In a Claude Project, upload the edited file and ask:

> Publish this file as an artifact exactly as it is. Give it the database (storage) capability, plus the Google Sheets connector tool `get_spreadsheet` and the Google Calendar tools `list_events`, `create_event`, `update_event`, `delete_event`.

Connect Google Sheets and Google Calendar in Claude's connector settings first. Calendar is optional; without it the calendar column stays empty.

## 3. Tell Claude how to use it
Add this to your project instructions:

> My Routine Builder artifact is <link>. When I say "routine ready", read its storage collection `routines` for documents with `status: "ready"`, write each one to that studio's tracker sheet using `cell` for the Move column, `muscles` for Target Muscle Group and `heatRecap` for the Muscle Recap row, then set `status: "added"` and `sheetTab` to the tab name. A document with `kind: "append"` means rename the tab `appendTo` to `newTabName` instead of creating one. Linked right-side blocks (`linked: true`) use the moves of their left-side partner.

## What each tab does
- **Classes**: your assigned classes this month and next (from workflow 1), with routine and calendar status.
- **Create**: build a class block by block. 45-minute clock, timing rules, equipment flags, tension lookup from your sheet history, muscle heat map, sheet preview.
- **Reuse check**: safe and unsafe routines for this week's classes (from workflow 3).
- **Reviews**: reviews of your classes (from workflow 4).
- **Inspo**: example classes written out for reading. Empty until you or your assistant add some.
- **Modifications**: injury and pregnancy guidance with sources, plus a check that flags moves in a routine. Add your own training's guidance to `MODS` in the file.

Note: the page loads its drag-and-drop library from cdnjs.cloudflare.com.
