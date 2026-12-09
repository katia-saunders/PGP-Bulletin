# Updating the PGP Bulletin for a new term

index.html (the bulletin page) never needs changing. Everything it shows comes from these
text files in the repo (each explains its own format at the top):

| File | What's in it | When it changes |
|---|---|---|
| term-dates.txt | Every term's start, half term and end | When the school adds new terms |
| key-dates.txt | Key events (trips, assemblies, parents' evenings...) | Each term, plus any time you hear of something new |
| timetable.txt | Weekly timetable and uniform per day | Only if the school changes it |
| menus.txt | Lunch menu rotation | Each term |
| uniform-overrides.txt | One-off uniform changes | Any time |

Small changes (one new event, a uniform change, a new term) - just edit the
file in GitHub. For a whole new term, use the prompt below.

## What to attach
- The new term's lunch menu
- The new term's calendar / key dates

## Prompt to paste into a new Claude conversation

I keep a daily school bulletin for my daughter's Reception class at Parsons
Green Prep. It reads all its data from text files in my GitHub repo
katia-saunders/PGP-Bulletin. I need the files updated for a new term, using
the attached menu and calendar. Don't change index.html.

Current files, for format reference (each explains its format at the top):
- https://raw.githubusercontent.com/katia-saunders/PGP-Bulletin/main/term-dates.txt
- https://raw.githubusercontent.com/katia-saunders/PGP-Bulletin/main/key-dates.txt
- https://raw.githubusercontent.com/katia-saunders/PGP-Bulletin/main/menus.txt

Please give me:
1. A new menus.txt from the attached menu, with the term line set to the
   new term's name exactly as it appears in term-dates.txt, and
   week-1-starts set to the date the menu says Week 1 starts.
2. An updated key-dates.txt: remove events that have already happened,
   keep any future ones already there, and add the new term's events.
   The calendar may be the whole-school version covering every year group.
   Only include events that are for Reception or don't name a year group at
   all - skip anything for Years 1-6. Don't add term starts, half terms or
   term ends (they come from term-dates.txt automatically). Before giving me
   the file, list anything ambiguous (e.g. "Pre-Prep" events, competitions
   or clubs with no year group) and ask me whether to include it.
3. Compare the term dates in three places: the attached calendar, the
   school's website (https://www.parsonsgreenprep.co.uk/school-information/term-dates/)
   and term-dates.txt. Tell me about any difference between them, even
   small ones, and say which source each date came from. Give me the lines
   to add for any term missing from term-dates.txt. If the calendar or
   website gives extra detail about a term date (e.g. a 12:00 or half-day
   finish, a finish time on the last day), add it as that term's note and
   give me the updated term-dates.txt.

The timetable stays the same every term, so leave timetable.txt alone.

Give each file's complete contents so I can paste them straight into GitHub.
