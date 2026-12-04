# Lagree Routine Kit

Build a centralized dashboard to track, plan, and create routines for your classes.

**Get it:** click the green **Code** button above, then **Download ZIP**, and unzip it. Everything you need is inside.

A starter kit for Lagree instructors who want an AI assistant to help plan classes, log them to a spreadsheet, and keep track of what's been taught. It was built by a working instructor teaching on a Mega Pro and a Mini Pro, then stripped of her personal and client data so you can set it up for your own studios.

It works best with **Claude** (claude.ai, with Projects, Artifacts and the Google Sheets connector). Most of it also works with any AI assistant that can read files and, for the optional parts, use your web browser while you are signed in.

## What's in the kit

| Folder | What it is | Works with |
|---|---|---|
| `AI-INSTRUCTIONS.md` | The rules your assistant follows: class structure, timing, tab format, springs, equipment, plus a setup interview where the assistant asks how many studios you teach at and fills in the rest. | Any AI assistant |
| `sheet-template/` | A blank class tracker (`.xlsx`): a TEMPLATE tab, a filled EXAMPLE tab and the move library. Import it into Google Sheets. | Google Sheets, Excel |
| `move-library/` | 242 Lagree moves with variations, the block they belong to, target muscles, equipment needs and machine position. CSV and JSON. | Anything |
| `routine-builder/` | The Routine Builder page: build a class block by block, with a 45-minute clock, timing checks, muscle heat map, reuse check, reviews and modifications tabs. | Claude Artifacts |
| `workflows/` | Step-by-step guides for the four routines: class list, building a class, the reuse check, and collecting reviews. | Any AI assistant (some steps need browser access) |

## Set it up (about 30 minutes)

1. **Trackers (optional).** Already track your classes in a spreadsheet? Keep it: the assistant will ask for the link. If not, skip this step and the setup interview creates one tracker per studio for you, or walks you through it if your assistant can't create files.
2. **Give your assistant the rules.**
   - *Claude:* create a Project, paste `AI-INSTRUCTIONS.md` into the project instructions, and upload `move-library/moves.csv` to the project files. Connect the Google Sheets connector (Settings > Connectors) so Claude can add tabs.
   - *Another assistant:* paste `AI-INSTRUCTIONS.md` into its custom instructions or system prompt, and attach `moves.csv`. If it can't write to Google Sheets, ask it to output each class as a table you paste into a new tab.
3. **Run the setup interview.** Say "set up my studios". The assistant asks how many studios you teach at and, for each one, its machine, spring colours and missing equipment, asks whether you already have a tracker sheet and creates one if you don't, then fills in its own instructions (or gives you the text to paste). Say "update my studios" any time you add or drop one.
4. **(Claude only) Add the Routine Builder.** See `routine-builder/SETUP.md`. In short: paste the CONFIG block the setup interview gave you at the top of the file (one, two or more studios), then ask Claude to publish it as an artifact with storage and the Google Sheets connector turned on.
5. **Try it.** Send your assistant a date and a list of moves, for example: *"12/9 at Studio A: Core: Saw, R Wheelbarrow, Bear. Left leg: Elevator Lunge, Skating, Side Lying Leg Press …"*. It should create a tab named `12/9` in that studio's sheet in the template's format, ask you for any spring tension it doesn't know, and add the muscle column and Muscle Recap row.

## The four workflows

1. **Class list** (`workflows/01-class-list.md`): the assistant reads your assigned classes from the studio schedule each week and lists which ones still need a routine.
2. **Build a class** (`workflows/02-build-a-class.md`): plan or log a 45-minute class, check timing and equipment, and write it to the right sheet.
3. **Reuse check** (`workflows/03-reuse-check.md`): before repeating a routine, check whether any client booked in the new class already took the old one.
4. **Reviews** (`workflows/04-reviews.md`): collect reviews of your classes from your studio's booking site and ClassPass, read-only.

Workflows 1, 3 and 4 need an assistant that can use your browser while you are signed in to the studio sites (for Claude, that is Claude in Chrome). Without that, you can paste the schedule or roster text in yourself and the assistant does the rest.

## Things to know before you rely on it

- **Springs are not included.** Tensions depend on the machine and studio, so the move library has none. Your assistant should ask you the first time and then reuse what you logged at that studio. Never copy springs between studios.
- **Muscle mappings are a starting point, not gospel.** They come from standard exercise anatomy (Kenhub, Physiopedia, StatPearls) and, where marked "Lagree Academy", from the "Muscles Worked" field of Lagree Academy Level 1 lessons. 24 moves, mostly Lagree-specific ones, are left "not mapped yet" on purpose rather than guessed. Correct anything you teach differently.
- **Modifications are thin on purpose.** The original builder drew pregnancy, knee and wrist modifications from paid Lagree training materials, which can't be redistributed. Only lines from public sources (ACOG, APTA, NHS, RACGP, JOSPT, Healthline) are left. Add your own training's guidance. This is teaching guidance, not medical advice.
- **Client data stays minimal.** The reuse check compares rosters using short hashed codes of client names, and only keeps "First L." for clients who booked more than one stored class. Don't paste full rosters, emails or memberships into an AI chat or a shared file.
- **Check the sites' terms.** Reading schedules, rosters and reviews through your browser is read-only, but booking and review sites (including ClassPass) may restrict automated access in their terms of use. Read them, and get your studio's OK before you point an assistant at its staff pages.
- **Lagree is a trademark.** "Lagree", "Mega Pro" and "Mini Pro" belong to Lagree Fitness / Lagree Technologies. This kit is an independent instructor's tool and isn't affiliated with or endorsed by them.

## Files in this repo

```
README.md                 this guide
AI-INSTRUCTIONS.md        fill-in-the-blanks rules for your assistant
sheet-template/           lagree-class-tracker-template.xlsx
move-library/             moves.csv, moves.json, README.md
routine-builder/          routine-builder.html, SETUP.md
workflows/                01-class-list.md … 04-reviews.md
```
