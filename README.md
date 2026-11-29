# Language-learning suite for Claude Projects

A set of Claude skills, a project-instruction template and a tracker workbook for organising language learning around diagnosis, feedback and measurement. One Claude Project per language is the intended layout.

## Contents

- `skills/` — eight skills. Each folder contains a `SKILL.md`; zip each folder and upload it as a skill (see Setup).
  - `learner-grill` — builds a learner profile (background, goals, level, explanation language, correction preferences, resources) before teaching starts, saved as `learner_profile.md`.
  - `language-proficiency-interview` — conversational diagnostic with no in-conversation correction; also analyses pasted transcripts. Writes a Diagnostic Snapshot and logs the errors it finds.
  - `language-correction-partner` — conversational practice with tunable correction (immediacy, scope, thoroughness); logs each correction with the technique used and whether the learner repaired it.
  - `language-drills` — structured exercise sets on one construction, written to avoid test-wiseness cues, with a spot-your-own-mistake step after each set.
  - `language-diagnostic-screen` — two-stage breadth-first gap finder (quick screen that always includes a production item, then production-format confirmation); routes each confirmed gap to teaching or drilling.
  - `language-teach` — short guided direct instruction for material the learner has never met.
  - `language-progress-review` — longitudinal review of the tracker for recurring and confident-but-wrong errors.
  - `socratic-questioner` — general-purpose Socratic interrogation of understanding (not language-specific).
- `instructions/project-instructions-template.md` — custom-instructions template with `{PLACEHOLDERS}`; also routes requests to the skills.
- `trackers/tracker-template.xlsx` — blank workbook (README, Event Log, Diagnostic Snapshots, Coverage Map) with dropdown validation on the enum columns. The README sheet defines every field, the outcome values, and what counts as an error row and a recurring pattern.
- `trackers/seeded-coverage-maps/` — the same workbook with a starter Coverage Map checklist for German (47 domains), Portuguese (37) and Russian (39). The checklists are working approximations, not validated instruments; edit freely. The Portuguese map marks domains where European and Brazilian Portuguese differ, and where two domains could both claim an error, the notes say which one it belongs to.

## Setup

1. Make sure code execution is on. Skills run in Claude's code environment, and Claude needs it to update the tracker workbook. On Free, Pro and Max plans it is under Settings > Capabilities ("Code execution and file creation", labelled "Create and edit files" in newer versions of the settings); on Team and Enterprise plans an Owner may need to turn it on for the organisation.
2. Zip each skill folder, upload it under Customize > Skills, and check the skills are switched on. Skills belong to your account rather than to a Project, so one upload serves every language you set up.
3. Create a Claude Project for one language.
4. Fill in the instruction template and paste it into the Project's custom instructions.
5. Add the tracker workbook (template or seeded) to the Project's files, renaming it per language.
6. Run `learner-grill` first and add the `learner_profile.md` it produces to the Project's files.

## Using it

- Mark answers with **!** when you're sure and **?** when you're guessing. Progress reviews use these marks to find confident-but-wrong patterns, which are often the most useful thing a review turns up.
- Say **"wrap up"** at the end of a session. Drills, lessons, screens and interviews log their own rows when they finish, but corrections from a `language-correction-partner` conversation or from ordinary chat wait for "wrap up" (a correction-partner conversation also logs when you move on to something else). Claude then hands back the updated workbook, and the vocabulary log if it changed. Corrections in a chat closed before that are not logged.
- If Claude hands back more than one workbook (or vocabulary log) in a chat, each one builds on the last, so re-upload only the newest.
- Save interview reports to the Project's files under the name the interview suggests; the Diagnostic Snapshots sheet points to them.

## The tracker

The tracker is updated by Claude handing back a revised workbook, which you re-upload; alternatively import it into Google Sheets and connect the Google Sheets connector so Claude can write to it directly. Claude should append rows with openpyxl rather than rebuild the file, since rebuilding drops the README sheet's formatting and the dropdown lists. Within one chat it appends to the newest copy it has handed back, not the Project copy, so rows logged earlier in the chat aren't lost. It's worth checking once, early on, that Claude can open the workbook from Project files as a file and not only read its text; if it can't, attach the workbook to the chat when you want it updated.

The Event Log's `domain` column (and its `category`) takes its values from the Coverage Map, so errors group consistently across sessions however the specific `construction` is worded. A domain counts as *recurring* only while it keeps producing errors: three or more error rows within the last six weeks, on at least two dates, counting only rows since it was last taught or screened clear. All three have to fall inside the window, so an occasional slip on a point that is otherwise solid doesn't keep it recurring indefinitely; a domain that met the definition once but no longer does is *dormant*. Drills and lessons count differently, because they log every item and drills include hard items on purpose: each drill or teach session counts as one error row if more than one in five of its items were wrong, and as none otherwise. Without this, regular drilling would keep a nearly mastered point "recurring" for as long as you kept drilling it. The six-week window and the one-in-five threshold are judgement calls; change them in the README sheet and the skills if they don't suit your pace. If you start from the blank template, `language-diagnostic-screen` builds the Coverage Map on its first run.

A lesson counts as taught only if it ended with the learner producing the form. If `language-teach` stops because the explanation isn't landing, or the lesson ends before its production check is finished, it notes "lesson attempted" on the Coverage Map instead: the point still counts as never taught, so it goes back to `language-teach` rather than to drills, and the recurrence count isn't reset.

## The vocabulary log

Claude keeps the words it introduces in `vocab_log_{language}.md`, a markdown table with each word's gloss, the date it was introduced, when it was last reviewed and when it is next due. Due words come back in later exercises, including as the everyday words in drill sentences; each successful review pushes the next one further out, and a miss brings the word back within a day or two. Claude creates the file the first time a session introduces new words; add it to the Project's files, and re-upload it whenever Claude hands back a new version.

## Credits and licence

Released under the MIT License (see `LICENSE`). `learner-grill` is adapted from Matt Pocock's `grill-me` skill; see `THIRD-PARTY-NOTICES.md`. Academic work drawn on in designing the skills is listed in `REFERENCES.md`.