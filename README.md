# NEET AI Planner — Personal Edition

A local-first NEET preparation workspace seeded from the supplied `NEET_2027_Tracker_03Nov.xlsx` planning workbook.

## Included in this build
- **655 lecture records** across Physics, Physical Chemistry, Inorganic Chemistry, Organic Chemistry, Botany and Zoology.
- **131 non-Sunday study dates**, 1 December 2026 through 1 May 2027, with all 655 source entries reassigned at exactly five per study day.
- **26 weekly plans**, **7 monthly milestone plans** and **26 planned tests**.
- Day / Week / Month calendar views, with weekly subject focus and monthly milestones.
- Lecture search, subject filter and per-lecture status tracking.
- R+1, R+7 and R+21 revision cues with revision completion tracked separately from lecture completion.
- A separate night-before Daily Routine builder with start/end time, task, subject, activity type, target/quantity, Extra notes, and completion status.
- Routine blocks are stored locally and included in JSON backup/restore.
- Test-result entry for attempted, correct, incorrect, score, accuracy and weak-topic notes.
- CSV export for the lecture inventory and JSON backup / restore for local progress.
- Responsive layout for desktop, tablet (including Xiaomi Pad 6 landscape) and phone.
- Service-worker cache for basic offline app-shell use after the first successful load.

## Data file required
The planner loads its seeded catalogue from `seed-data.json.gz.b64`, a gzip-compressed JSON file encoded as Base64 text. The app uses the browser's built-in `DecompressionStream('gzip')` API; use a current version of Chrome on Xiaomi Pad 6.

## Run locally
Serve this folder from a local static server rather than opening `index.html` directly as a `file://` URL. Example: `python -m http.server 8000`, then open `http://localhost:8000`.

## Deploy with GitHub Pages
Open **Settings → Pages**. Choose **Deploy from a branch**, select `main` and `/(root)`, then Save.

## Data and privacy
- Study data is stored locally in the browser. The V2 workspace loads Markdown/math rendering libraries from public CDNs; the optional AI Tutor requires a separately configured secure backend.
- Study progress is stored in this browser's local storage; it does not automatically sync to another device.
- Use **Settings → Download full backup** regularly. Import the JSON backup on another device to transfer progress.
- The repository is public. The compressed study plan is included in the repository; do not add passwords, API keys or private personal data.

## Important limitations
- 2 May 2027 is a provisional revision/mock target used for planning, not an asserted official NEET UG 2027 exam date.
- The schedule is a planning model derived from the supplied workbook, not a substitute for checking the final official NEET UG 2027 syllabus and bulletin when published.
- Seed lectures remain date-based; the new Daily Routine lets you assign exact clock-time slots without changing the source lecture catalogue.
- The planner exposes one-at-a-time rescheduling for overdue source entries; review the weekly load after moving a task. Daily video duration is not present in the source PDFs, so the 10-hour study budget is a working target.
- The command assistant is rule-based local logic, not a connected ChatGPT model.
- Offline caching starts after the first successful online load. Browser storage can still be cleared by the operating system/browser.
- ChatGPT API integration is not included. Never place an API key in public browser code; a future API integration needs a secure server-side component and separate API billing.

## Change log
- Integrated the supplied 655-lecture seed catalogue and date-wise timetable.
- Fixed custom task completion and separated revision completion from lecture completion.
- Added persistent test-result entry and included it in JSON backups.
- Added weekly subject-focus and monthly milestone panels.
- Added app-shell service-worker caching for offline reopening after first load.


## Unified 655-entry master plan (1 December 2026 update)

The Dashboard, Timetable (day / week / month) and Study Plan now use one date-wise master schedule built from the six original Yakeen NEET 2.0 lecture-planner PDFs. There is no second 530-video/490-backlog counter in the main plan.

Verified source inventory:
- Physics: 219 (Manish Raj Sir)
- Physical Chemistry: 80 (Sudhanshu Kumar Sir)
- Inorganic Chemistry: 57 (Kunwar Om Pandey Sir)
- Organic Chemistry: 81 (Pankaj Sijariya Sir)
- Botany: 109 (Rupesh Chaudhary Sir)
- Zoology: 109 (Dr. Akanksha Agarwal Ma’am)
- **Total: 655 unique source entries across 89 normalized chapter groups.**

The restart window is 1 December 2026 through 1 May 2027. It contains 131 non-Sunday study days and 21 Sundays. The assignment engine allocates **exactly five source entries on every Monday–Saturday**, preserving each subject’s total and source lecture order. Every source ID is assigned once; completing an item changes its status but does not change the 655 total.

Month-wise totals derived from those daily assignments:
- December 2026: 135
- January 2027: 130
- February 2027: 120
- March 2027: 135
- April 2027: 130
- 1 May 2027: 5
- **Grand total: 655**

Weekly totals use Monday–Sunday boundaries: the first partial week (1–6 December) has 25 lectures; each complete six-day study week has 30; Sunday is the weekly test / analysis day. The final week (26 April–1 May) has 30.

Daily execution includes the five exact source lecture/topic entries, NCERT active recall, linked MCQs/PYQs, spaced revision (R+1 / R+7 / R+21) and mistake-log work. A 10-hour focused-study budget is shown as a starting target; source PDFs do not provide individual video lengths, so adjust time blocks based on actual durations. Breaks, meals and prayer are additional.

Current live coaching should be attended according to the provider’s actual timetable. When it matches one of the 655 source entries, mark that same entry rather than creating a duplicate. The uploaded source inventory does not provide a reliable future live-class timetable or all next lecture numbers, so the app does not fabricate them. New genuinely additional lectures can be entered as custom tasks and remain separate from the 655-source KPI.

If a planned lecture is not completed, it remains pending and appears as carry-forward backlog on later selected dates. It is not counted as a second lecture. Status, completion date, MCQ data, accuracy, revisions, tests and routine blocks remain stored locally. Download a full JSON backup before clearing browser data or moving devices.

The date endpoint is a planning assumption around the user's May 2027 target, not a claim that NTA has announced the examination date. Recheck the official NEET UG 2027 syllabus and information bulletin when published.

## Release verification
- The V2 JavaScript parses successfully after repairing the apostrophe that caused the blank Dashboard.
- Dashboard, Day / Week / Month Timetable and Study Plan now read the same 655-entry date-wise source schedule.
- The timetable no longer requests the removed 530-inventory fields.
- The service-worker cache key is incremented so browsers can fetch the repaired app shell after reloading.
