# Updating the PGP Bulletin for a new term

Use this when a new term starts and you have the school's timetable, menu and key dates for it.

## What to attach
- The new term's weekly timetable
- The new term's lunch menu (3-week rotation)
- The new term's key dates (from the school)

## Prompt to paste into a new Claude conversation

I have an existing "daily school bulletin" web app for Parsons Green Prep (bulletin.html), hosted on GitHub Pages from the repo katia-saunders/PGP-Bulletin. I need you to update it for the new term.

Please:
1. Fetch the current bulletin.html from https://raw.githubusercontent.com/katia-saunders/PGP-Bulletin/main/bulletin.html as the starting point.
2. Update TERM, BREAKS, SCHOOL_WEEKS, TIMETABLE, MENUS and EVENTS using the attached timetable, menu and key dates files.
3. Check https://www.parsonsgreenprep.co.uk/school-information/term-dates/ for the latest official term dates. If it lists any term not already in my term-dates.txt file in the repo, tell me so I can add it there (one line, no code change needed) - don't edit term-dates.txt yourself.
4. Do NOT touch extra-dates.txt, uniform-overrides.txt or term-dates.txt - all three live separately in the GitHub repo and are edited there directly, independent of this regeneration.
5. Keep everything else (styling, icons, the Term Dates card, calendar export, etc.) exactly as it is.
