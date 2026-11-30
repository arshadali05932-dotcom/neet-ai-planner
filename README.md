# NEET AI Planner — Personal Edition

A local-first NEET preparation workspace seeded from the supplied `NEET_2027_Tracker_03Nov.xlsx` planning workbook.

## Included in this build
- **655 lecture records** across Physics, Physical Chemistry, Inorganic Chemistry, Organic Chemistry, Botany and Zoology.
- **181 date-wise planner rows**, rebased to 1 December 2026 through 30 May 2027 (same 28-day shift across the original plan).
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
- 30 May 2027 is a provisional planning endpoint after the 28-day restart shift, not an official NEET UG 2027 exam date.
- The schedule is a planning model derived from the supplied workbook, not a substitute for checking the final official NEET UG 2027 syllabus and bulletin when published.
- Seed lectures remain date-based; the new Daily Routine lets you assign exact clock-time slots without changing the source lecture catalogue.
- Backlog rescheduling is not yet a fully automated algorithm. The local command helper can add pending lecture blocks to the next day, but does not rebalance subject load or protect revision/test windows.
- The command assistant is rule-based local logic, not a connected ChatGPT model.
- Offline caching starts after the first successful online load. Browser storage can still be cleared by the operating system/browser.
- ChatGPT API integration is not included. Never place an API key in public browser code; a future API integration needs a secure server-side component and separate API billing.

## Change log
- Integrated the supplied 655-lecture seed catalogue and date-wise timetable.
- Fixed custom task completion and separated revision completion from lecture completion.
- Added persistent test-result entry and included it in JSON backups.
- Added weekly subject-focus and monthly milestone panels.
- Added app-shell service-worker caching for offline reopening after first load.


## Batch-wise backlog plan (added 1 December 2026)

A separate **Batch & Backlog** tab records the user's current batch inventory as supplied on 1 December 2026: 530 listed video lessons, 296 exercise sets and 878 notes/PDF items across six subject streams. The last active chapter in each teacher's list is initially marked **Live**; earlier video chapters default to **Backlog**. PDF-only resources are listed separately and are not counted as video lessons.

The suggested parallel routine is to keep up with every live batch lecture and its same-day DPP, while targeting up to four recorded backlog videos on study days (Physics, Chemistry, Botany and Zoology). Sunday is reserved for a test, analysis and catch-up. The initial estimate is approximately 123 study days / 21 weeks for 490 videos currently marked backlog at an average of four per study day; actual duration will change as the user marks chapters cleared or adjusts the target. This is a planning estimate, not an official batch calendar.

## Current primary planner

The upgraded V2 workspace is now loaded from the main GitHub Pages homepage. The previous planner entry page is preserved at `/legacy.html`; its browser data is not deleted.

The December restart shifts the original 3 November 2026–2 May 2027 schedule forward by 28 days: **1 December 2026–30 May 2027**. Lecture IDs, catalogue rows, completion timestamps and already-scored test history are preserved. Planned dates and unscored scheduled tests are shifted; the original seed data file remains unchanged.

The current planner adds the Daily Routine tab for planning the next day by time slot. Each entry supports start/end time, task/activity, subject, type, target/quantity, an Extra column and done/pending status. Routine blocks are included in JSON backups.

Before using the new workspace with previous progress, open `/legacy.html`, download the old planner's full JSON backup, then return to **Backup & Settings → Import backup** in the upgraded planner. The importer recognizes the legacy lecture records and shifts old scheduled dates to the new plan while keeping actual completion dates unchanged. Keep a copy of the original backup until the imported counts and progress look correct.


## Integrated NEET 2027 plan (1 December 2026 update)

The Dashboard, Timetable (day/week/month) and Study Plan now read from one generated date-wise backlog schedule. The user's assumed exam target is **2 May 2027**; the first-pass backlog schedule runs from **1 December 2026 through 1 May 2027**.

- Daily focused-study budget: **8 hours**.
- Class 11 backlog: **490 video lectures** from the supplied six-teacher inventory. Adaptive allocation is 3 or 4 backlog videos per non-Sunday, distributed across available study days to complete the first pass by 1 May 2027.
- Class 12/current live chapters: the last listed chapter for each teacher is held out of the backlog and shown as live. Attend the actual class and revise it the same day; the app does not invent live lecture counts or times.
- Daily work includes NCERT active recall, MCQs/PYQs, daily revision, error-log review, and same-day live-class follow-through. Sunday is reserved for a NEET-pattern test, analysis and weak-topic revision.
- Backlog video completion checkboxes are saved in the same local JSON backup as the rest of the planner.
- The batch inventory uses only teacher, subject, chapter and video count. PDF-only resources, exercise counts and notes counts are excluded.

The original 655-entry source tracker is retained in the Lectures area for reference and legacy progress; it is not counted in the new batch backlog completion metric. The integrated Dashboard and Timetable use the batch schedule. Existing Daily Routine blocks, prayer reminders and extra notes column remain available for clock-time planning. A suggested focused-hours split is 2.5 hours live class, 4–5 hours backlog videos, 1 hour NCERT, 1.5–2.5 hours MCQs/PYQs and 1 hour revision/error review; if live classes exceed the allowance, reduce backlog videos first.

The date-wise adaptive allocation is a planning estimate based on the current inventory and assumed exam date, not a claim about the official NEET 2027 examination schedule. Recheck current live chapters and add actual new chapters/lecture counts as the batch advances.


## Daily plan verification and revision

The daily planner has been revised to an **11 focused-hour study-day target**. Four-video days allocate about 5 hours to backlog; three-video days allocate about 4 hours and use the freed time for additional MCQ/PYQ practice. A suggested distribution is 2.5 hours live classes, 4–5 hours backlog, 1 hour NCERT, 1.5–2.5 hours MCQs/PYQs and 1 hour revision/error review. Breaks, meals and prayer are additional, not counted as focused study.

Each date now displays:
1. Current batch chapter and teacher list (attend only classes actually scheduled by the coaching provider; revise the same day).
2. Exact backlog chapter and lecture number, e.g. Video 3/15, with a completion checkbox.
3. NCERT, MCQ/PYQ, revision and error-log tasks.

Dashboard, Study Plan and the calendar's day view use the same date-based schedule generator. Weekly totals use Monday–Sunday boundaries, matching the Study Plan. The calendar day view also shows current-batch tasks. The other five subjects' exact next live lecture numbers and the coaching timetable were not included in the source inventory; these are not fabricated. Physics' supplied live point is Transverse wave in string, Lecture 4.

Schedule arithmetic checked: 1 Dec 2026–1 May 2027 has 131 non-Sunday study days and 21 Sundays. 490 backlog videos distribute as 97 four-video days and 34 three-video days, totalling exactly 490. This is a planned first-pass allocation; it assumes videos can be completed within the allocated 4–5 backlog hours and should be adjusted if actual lecture durations are longer.
