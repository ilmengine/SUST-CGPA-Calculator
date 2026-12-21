# SUST CGPA Calculator

A free, unofficial GPA and CGPA calculator for students of Shahjalal University of Science and Technology (SUST), Sylhet.

**Live site:** https://sust-cgpa-calc.sustian.workers.dev/

> **Independent student project. Not made by, or connected with, SUST.**
> Results are estimates only. Your official result is what SUST publishes. Always check your own grade card.

## What it does

- Calculates **Semester GPA** and **CGPA** (credit-weighted, not an average of GPAs).
- Ready-made course lists for 17 departments: ANT, ARC, BBA, BMB, CEE, CEP, CHE, CSE, ECO, EEE, ENG, GEE, IPE, MEE, PHY, POL, STA.
- Enter each course as a **letter grade** or as **marks**, and mix them freely.
- Follows the SUST Semester System Ordinance: F is not counted, non-credit courses are ignored, and the final CGPA rounding is shown separately.
- Light and dark mode.
- Backup: export and import your own data as a file.
- No login, no server, no database.

## Your data

Everything you type is saved only in your own browser (localStorage) on your own device. Nothing is sent anywhere. If you clear your browser data or change device, it is gone, so use the **Backup** page to export a copy.

## Grade scale used

| Marks (%) | Grade | Grade point |
|---|---|---|
| 80 and above | A+ | 4.00 |
| 75 to 79.99 | A | 3.75 |
| 70 to 74.99 | A- | 3.50 |
| 65 to 69.99 | B+ | 3.25 |
| 60 to 64.99 | B | 3.00 |
| 55 to 59.99 | B- | 2.75 |
| 50 to 54.99 | C+ | 2.50 |
| 45 to 49.99 | C | 2.25 |
| 40 to 44.99 | C- | 2.00 |
| Below 40 | F | 0.00 |

More detail is on the **Rules & Method** page of the site.

## Not built yet

- Grade improvement rules (a repeated course is counted as a new row, and the site warns you).
- Rounding of course marks (type the rounded mark from your result sheet).
- Some semesters and elective courses are missing for some departments.

## Missing your department or a correction?

Course lists are copied from official curriculum documents. They may differ from your session, so check them against your own syllabus. If your department is missing, or something is wrong, please tell us through the correction form linked on the site's Rules & Method page and attach the official curriculum.

## For the maintainer

The whole site is **one file: `index.html`** (HTML, CSS and JavaScript together). No build step.

- To update: replace `index.html` in this repo (Add file, Upload files, Commit changes). The site updates by itself in a minute or two.
- `preview.png` is the image shown when the link is shared. Replace it only if it changes.
- Course data lives inside `index.html` (`COURSE_DATA`). The grade calculation is in a separate block marked `CALC START` / `CALC END`. Do not edit that block without testing.
- Saved data keys in the browser (`sust-gradebook-v1`, `sust-gradebook-theme`) and the backup file format are kept the same on purpose, so older saved data and old backup files keep working.

## Credit

Made by a CEPian.
