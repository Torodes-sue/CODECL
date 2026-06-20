# UptoDate — Standalone Attendance Tracker

A complete attendance-tracking web app in **one self-contained HTML file**. It runs
entirely in your browser — **no account, no server, and no internet connection
required**. It is built for **personal use**: open the file, track attendance, and
export reports for your records.

All libraries (jsPDF, jsPDF-AutoTable, SheetJS, docx) are **embedded inside the
file**, so it works fully offline. All your data is stored only in your browser
(`localStorage`) on your device — nothing is ever uploaded anywhere.

## How to use

1. Download **`UptoDate.html`**.
2. Double-click it (or open it in a modern browser: Chrome, Edge, Firefox, Safari).
3. Create a session, import or add your roster, record attendance, and export.

That's it. Re-open the same file any time and your data will still be there.

## Features

**Sessions**
- Create one or more sessions per day; each has its own date, start/end time,
  timezone, group type and timeliness thresholds.
- Today's sessions are shown by default; previous days are kept in an **Archive**.
- **Duplicate** a session — start fresh, or carry forward attendance as a template
  (choose which fields: check-in time, status, notes, excused reason). Anyone absent
  or not checked in carries over as Absent (pre-marked).
- Sessions stay fully editable indefinitely — nothing ever locks.

**Roster & groups (per session)**
- Import names from **CSV, a spreadsheet (.xlsx/.xls), or pasted text**.
  Format: `First Name, Surname, Group(s)`.
- A group cell can list several groups separated by commas or semicolons
  (e.g. `"Course A, Course B"` or `Manager; Trainer`) — they're split automatically.
- Duplicate names are detected within the session; conflicts are resolved **manually,
  one person at a time** (old vs. new groups, nothing auto-merged).
- Validation flags blank rows and missing fields as warnings; you choose what to import.
- Add / edit / remove people any time. One person can belong to several groups.
- Pick the group type per session: **Course, Title, Position, Occupation or Status**.
- Names and groups live only inside the session they were imported into — never
  carried between sessions automatically.

**Attendance**
- One row **per person, per group** — each group has its own independent check-in
  time, status, notes and excused reason.
- Enter a time manually (e.g. `9:05 AM`) or click **Use current time**.
- Four statuses, auto-calculated from the check-in time and thresholds:
  **On Time · Late · Absent · Excused** (color-coded). Manual overrides are supported
  and are never silently recalculated. Excused requires a reason.
- Set a session **timezone**; "Use current time" captures in that timezone, and you
  can toggle the display between **Session** and **Local** time (both are shown).
- Live **statistics** with counts and percentages; toggle this-session vs. all-today,
  and all-groups vs. the selected group.

**Export (PDF & Word)**
- Export to **PDF** (jsPDF) or **Word** (.docx, with an automatic .doc fallback).
- Completed attendance **or** a blank printable template (choose which columns; people
  already Absent are clearly marked).
- One session or all of today's sessions; filter by group.
- One row per person-group, or a unified one-row-per-person layout.
- Includes date, session name, check-in times, final status, excused reason and notes.

**Interface**
- Tabs: **Roster · Attendance · Settings · Export**.
- **Light / dark** mode (remembered between visits).
- Mobile-friendly and responsive; handles large rosters (200+ people) smoothly.

## Privacy

Your data never leaves your device. To keep a permanent record, use the Export tab.
To move data to another device, copy the data via your browser, or simply re-import
your roster and re-export. Clearing your browser data (or using "Clear ALL data" in
Settings) erases everything.
