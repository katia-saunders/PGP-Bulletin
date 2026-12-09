# Updating the PGP Bulletin for a new term

bulletin.html never needs changing. Everything it shows comes from these
text files in the repo (each explains its own format at the top):

| File | What's in it | When it changes |
|---|---|---|
| term-dates.txt | Every term's start, half term and end | When the school adds new terms |
| key-dates.txt | Key events (trips, assemblies, parents' evenings...) | Each term, plus any time you hear of something new |
| timetable.txt | Weekly timetable and uniform per day | Each term |
| menus.txt | Lunch menu rotation | Each term |
| uniform-overrides.txt | One-off uniform changes | Any time |

Small changes (one new event, a uniform change, a new term) - just edit the
file in GitHub. For a whole new term, use the prompt below.

## What to attach
- The new term's timetable
- The new term's lunch menu
- The new term's calendar / key dates

## Prompt to paste into a new Claude conversation

I keep a daily school bulletin for my daughter's Reception class at Parsons
Green Prep. It reads all its data from text files in my GitHub repo
katia-saunders/PGP-Bulletin. I need the files updated for a new term, using
the attached timetable, menu and calendar. Don't change bulletin.html.

Current files, for format reference (each explains its format at the top):
- https://raw.githubusercontent.com/katia-saunders/PGP-Bulletin/main/term-dates.txt
- https://raw.githubusercontent.com/katia-saunders/PGP-Bulletin/main/key-dates.txt
- https://raw.githubusercontent.com/katia-saunders/PGP-Bulletin/main/timetable.txt
- https://raw.githubusercontent.com/katia-saunders/PGP-Bulletin/main/menus.txt

Please give me:
1. A new timetable.txt from the attached timetable, with the term line set
   to the new term's name exactly as it appears in term-dates.txt.
2. A new menus.txt from the attached menu, with the term line set the same
   way, and week-1-starts set to the date the menu says Week 1 starts.
3. An updated key-dates.txt: remove events that have already happened,
   keep any future ones already there, and add the new term's events.
   The calendar may be the whole-school version covering every year group.
   Only include events that are for Reception or don't name a year group at
   all - skip anything for Years 1-6. Don't add term starts, half terms or
   term ends (they come from term-dates.txt automatically). Before giving me
   the file, list anything ambiguous (e.g. "Pre-Prep" events, competitions
   or clubs with no year group) and ask me whether to include it.
4. Check https://www.parsonsgreenprep.co.uk/school-information/term-dates/
   and tell me if any terms there are missing from term-dates.txt or differ
   from it - give me the lines to add or change. If the calendar shows an
   early finish on the last day, suggest it as that term's note.

Give each file's complete contents so I can paste them straight into GitHub.
