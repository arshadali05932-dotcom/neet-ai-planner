# NEET AI Planner — Personal Edition

A local-first NEET preparation workspace seeded from the supplied `NEET_2027_Tracker_03Nov.xlsx` planning workbook.

## Included in this build
- **655 lecture records** across Physics, Physical Chemistry, Inorganic Chemistry, Organic Chemistry, Botany and Zoology.
- **135 first-pass study days**, 1 December 2026 through 6 May 2027, with 655 source entries assigned at four to six per study day. Future chapters keep their PDF chapter start/end windows (shifted 28 days to match the revised 1 December start); current lectures and backlog are rescheduled around those locked windows. A final revision window runs 7 May–2 June.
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
- 2 June 2027 is a provisional revision/mock target used for planning, not an asserted official NEET UG 2027 exam date.
- The schedule is a planning model derived from the supplied workbook, not a substitute for checking the final official NEET UG 2027 syllabus and bulletin when published.
- Seed lectures remain date-based; the new Daily Routine lets you assign exact clock-time slots without changing the source lecture catalogue.
- The planner exposes one-at-a-time rescheduling for overdue source entries; review the weekly load after moving a task. Daily video duration is not present in the source PDFs, so the 10–12-hour first-pass and 8–9-hour revision budgets are working targets.
- The command assistant is rule-based local logic, not a connected ChatGPT model.
- Offline caching starts after the first successful online load. Browser storage can still be cleared by the operating system/browser.
- ChatGPT API integration is not included. Never place an API key in public browser code; a future API integration needs a secure server-side component and separate API billing.

## Change log
- Integrated the supplied 655-lecture seed catalogue and date-wise timetable.
- Fixed custom task completion and separated revision completion from lecture completion.
- Added persistent test-result entry and included it in JSON backups.
- Added weekly subject-focus and monthly milestone panels.
- Replanned the 655-entry master schedule: locked 41 future chapter windows (265 lectures), scheduled current/backlog work around them, extended first-pass catch-up through 6 May, and added per-day quota reconciliation.
- Added app-shell service-worker caching for offline reopening after first load.


## Unified 655-entry master plan (1 December 2026 update)

The Dashboard, Timetable (day / week / month), Study Plan, Lecture Tracker, completion KPI and AI planner snapshot use the same master list: the 655 unique lecture entries in the six supplied Yakeen NEET 2.0 lecture-planner PDFs. The old independent batch-video and backlog inventory is not used for the master plan.

Verified source inventory:
- Physics: 219 (Manish Raj Sir)
- Physical Chemistry: 80 (Sudhanshu Kumar Sir)
- Inorganic Chemistry: 57 (Kunwar Om Pandey Sir)
- Organic Chemistry: 81 (Pankaj Sijariya Sir)
- Botany: 109 (Rupesh Chaudhary Sir)
- Zoology: 109 (Dr. Akanksha Agarwal Ma’am)
- **Total: 655 unique source lecture IDs.**

### First pass: 1 December 2026 – 17 April 2027

There are 119 non-Sunday study days in this window. The allocator assigns exactly:
- 59 study days × 5 source lectures = 295
- 60 study days × 6 source lectures = 360
- **295 + 360 = 655 source entries**

It preserves the 655 source IDs and follows the original workbook ordering: original assigned date when it is in the 2026–27 plan window (otherwise the saved planned date), then subject sequence, then lecture ID. The compacted date-wise schedule therefore follows the source chapter progression while combining its current and pending entries into one list. The app validates the expected count, unique IDs and all six subject totals before accepting the master schedule. If the loaded source catalogue is incomplete or inconsistent, it displays a source-check error rather than silently inventing entries.

Month totals are calculated from those same daily assignments:
- December 2026: 148
- January 2027: 143
- February 2027: 132
- March 2027: 149
- April 1–17, 2027: 83
- May 2027: 0 new lectures
- **Grand total: 655**

Weekly totals use Monday–Sunday boundaries:
- Opening partial week (1–6 December): 27 lectures
- 18 complete six-day study weeks (7 December–11 April): 33 each
- Closing first-pass week (12–18 April): 34 lectures, with the first-pass lectures on 12–17 April and Sunday reserved for the final revision mock
- **Grand total: 27 + (18 × 33) + 34 = 655**

### Final revision: 18 April – 1 May 2027

This window contains two Sundays (18 and 25 April) for cumulative mocks and analysis, plus 12 non-Sunday revision days:
- 19 April: Physics full-syllabus revision
- 20 April: Physical Chemistry revision
- 21 April: Inorganic Chemistry revision
- 22 April: Organic Chemistry revision
- 23 April: Botany NCERT revision
- 24 April: Zoology NCERT revision
- 25 April: Sunday mock and analysis
- 26 April: Physics weak-area repair
- 27 April: Chemistry weak-area repair
- 28 April: Biology NCERT consolidation
- 29 April: Mixed error correction
- 30 April: High-yield recall
- 1 May: Light final recall and exam essentials; protect sleep

### Daily execution and backlog

First-pass days show the exact five or six source entries, plus NCERT active recall, topic-linked MCQs/PYQs, R+1 / R+7 / R+21 revision, mistake-log repair and preparation for the next day. The starting budget is 12 hours 15 minutes of focused work on first-pass days: 7.5 hours across three lecture blocks, 1 hour NCERT / active recall, 1.5 hours MCQs / PYQs, 1 hour spaced revision / error log and 30 minutes buffer. Meal, prayer and rest gaps are separate editable routine blocks. Exact video lengths are not in the source PDFs; use a comfortable playback speed only when understanding is maintained, otherwise move the remaining work and adjust the weekly load. Protect 7–8 hours of sleep.

Final revision days have a lighter 8–9 focused-hour target and no new source-lecture quota. Sundays are reserved for the staged test, detailed analysis and weak-topic repair.

The Daily Routine is pre-filled with editable suggested time slots, including meal / rest / prayer gaps. Existing user-entered blocks are preserved; the earlier suggested routine version is migrated to the new time blocks while carrying over completion checkmarks where the task text still matches. The generated suggestions are not presented as a verified live-coaching timetable. The supplied source inventory does not provide a reliable future live-class timetable or the exact next lecture number for every current class. Attend the actual coaching class; when it matches one of the 655 source entries, mark that same entry rather than adding a duplicate. Genuinely additional lectures can be entered as custom items and remain separate from the 655-source KPI.

If an assigned lecture is missed, it remains pending and appears as carry-forward backlog on later selected dates. It is not added as a second copy. One-at-a-time rescheduling can shift a pending entry; after a manual change, check the updated day, week and month totals. Completion status, revision cues, test results, routine blocks and AI Tutor settings remain in local browser storage. Use JSON backup before moving devices or clearing browser data.

The 2 May 2027 endpoint in the earlier planner was a provisional user planning target, not an asserted official NEET UG 2027 exam date. Check the official syllabus and information bulletin when NTA publishes them.

## Release verification
- Repaired the original unescaped apostrophe that caused the V2 JavaScript application to fail before rendering.
- Both inline V2 scripts pass JavaScript syntax parsing.
- Confirmed the original app handler functions remain present and every handler referenced by the app object resolves.
- Dashboard, Day / Week / Month Timetable and Study Plan use the same master date-wise source schedule.
- Removed the second 530-video inventory and the legacy timetable fields that depended on it.
- Checked the first-pass, subject, month, week and final-revision arithmetic independently against the 655-entry source workbook.
- Incremented the service-worker cache key so a reload can fetch the repaired app shell.
- Live GitHub Pages browser rendering and local browser storage could not be exercised from the repository editing environment. Do not clear browser storage to refresh the site; use the normal reload / close-and-reopen flow instead.

## 1 December 2026 progress-aware master plan

- All 655 unique source-PDF lecture IDs remain the master inventory: Physics 219, Physical Chemistry 80, Inorganic Chemistry 57, Organic Chemistry 81, Botany 109, Zoology 109.
- The user's batch chapter/video list totals 526 batch videos. This is a separate count; batch videos are not treated as one-to-one equivalents of source-PDF entries.
- Starting progress: no personal lecture is marked watched or completed. Existing local status is reset once on first load of this version; a local pre-reset recovery copy is retained in browser storage.
- Current chapter baseline: Physics—Waves (source L4/8); Physical Chemistry—Structure of Atom (approx. L5/10); Inorganic Chemistry—Chemical Bonding (20 batch videos versus 16 source entries; source progress is intentionally unverified and all 16 remain open); Organic Chemistry—Isomerism (approx. L5/13); Botany—Photosynthesis in Higher Plants (approx. L3/6); Zoology—Biomolecules (approx. L3/7).
- Chapters the user says the teacher has already covered are classified as the user's backlog. Source rows at or before the estimated current lecture are also backlog because the user has watched none. Remaining rows in the current chapter are tagged teacher-current. Other source rows are tagged next syllabus sequence. Based on this working map: 350 backlog entries, 40 current-chapter entries and 265 next-sequence entries. This is a transparent approximate source-to-batch mapping, not a one-to-one conversion of the 526 batch videos into 655 source IDs.
- Every study date blends teacher-current work, backlog and next source sequence; the schedule assigns each of the 655 IDs once. Inorganic faculty differs between the supplied batch information (Mohit Dadheech Sir) and the uploaded source PDF (Kunwar Om Pandey Sir), so the app flags that source-to-batch mapping rather than silently equating them.
- First pass: 1 Dec 2026–17 Apr 2027, 119 non-Sunday study days, 59 days with 5 entries and 60 days with 6 entries. Weekly Monday–Sunday totals: 27 + (18 × 33) + 34 = 655. Monthly totals: Dec 148, Jan 143, Feb 132, Mar 149, Apr 1–17 83.
- Final revision: 18 Apr–1 May 2027 (12 non-Sunday revision days plus Sunday mocks on 18 and 25 Apr). The exam date remains provisional until NTA publishes the NEET UG 2027 bulletin.
