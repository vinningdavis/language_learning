# Changelog

## 1.1.0 — 2026-11-29

### Tracker workbooks
- The Event Log has a new `domain` column, filled from the Coverage Map's domain names (or `other`), so errors group consistently however the specific `construction` is worded. Its dropdown reads the Coverage Map and warns rather than blocks. The Coverage Map's `category` column now has a dropdown too.
- The README sheet now defines every `outcome` value, what counts as an *error row* (any outcome other than `correct-first-try`) and when a domain is *recurring* (see below). It also says which skill writes Diagnostic Snapshots, what `report_reference` holds, how `learner_confidence` is marked (! / ?), that `clear` means correct on controlled production items rather than reliable in free use, and that the workbook should be appended to with openpyxl, not rebuilt.
- `correction_type` = `n/a` covers an error the learner fixed before any feedback.
- A lesson stopped because the explanation wasn't landing, or one that ended before its production check was finished, is noted "lesson attempted" on the Coverage Map, not "taught". It still counts as never taught, so it isn't routed to drills and doesn't reset the recurrence count.
- The citation in the `correction_type` row has been removed.

### Recurrence
- One definition across the README, the README sheet and the skills: a domain is recurring with three or more error rows within the last six weeks, on at least two different dates, counting only rows since its last "taught" note or clear screening. A domain that met this once but no longer does is *dormant*.
- Drill and teach sessions log every item, so each counts as a single error row if more than one in five of its items were wrong, and as none otherwise. A point drilled regularly with high accuracy no longer stays "recurring".
- The six-week window and the one-in-five threshold are adjustable.

### Skills
- **learner-grill**: states its usual length and that any question or branch can be skipped (recorded as "not covered"); new explanation-language branch; correction preferences recorded in `language-correction-partner`'s three settings; asks whether stating a rule back helps; saves the profile as `learner_profile.md`; exam examples corrected.
- **language-proficiency-interview**: writes a Diagnostic Snapshots row and logs clear errors to the Event Log after each interview or transcript review, and suggests a file name for the report; interviewer turns kept to chat length; "stop" ends the interview; a question the learner clearly didn't understand is rephrased once in the target language; the report is written in the learner's explanation language.
- **language-correction-partner**: new Logging section (technique used, repair outcome, learner confidence); settings taken from the learner profile when available; the description lists all four scope options; the "bare" setting no longer lists repetition. Corrections are logged at "wrap up" or when the learner moves on to something else, and the learner is told so at setup.
- **language-drills**: a spot-your-own-mistake step after each set, with one set of outcome definitions; confidence marks requested at setup; recurrence counts error rows only; targets the learner was never taught go to `language-teach`. Carrier vocabulary comes from the vocabulary log by next-due date, and the words' review dates are updated afterwards.
- **language-diagnostic-screen**: every domain's stage-one pair includes a production item, so no domain is cleared on recognition alone; correct field names, plus `learner_confidence` and `domain`; 6–10 domains per session and 30–50 on a new map; each confirmed gap is routed to `language-teach` or `language-drills` according to the Coverage Map's "taught" note.
- **language-teach**: explains in the learner's explanation language, following any preference in the profile and otherwise switching to the target language from B1; takes the level from the latest Diagnostic Snapshot over the profile's self-estimate; logs `domain`; records an abandoned lesson as "lesson attempted", and approaches that topic differently next time.
- **language-progress-review**: groups errors by `domain`, counts error rows only, separates *current* patterns from *dormant* ones, notes that drilling inflates `correct-first-try` counts, and uses the same teach-or-drill routing.
- **socratic-questioner**: description trimmed; a language-learning example and a short section on using it in a language Project; corrections logged as `organic`.
- Statements about learning research in `language-teach`, `language-correction-partner`, `language-drills` and `language-proficiency-interview` are reworded as plain design reasons.

### Instructions template
- New paragraphs on the learner profile, ! / ? confidence marks and, optionally, the language variety to stay in.
- Tracker logging: `domain` and `category` on every row, `ai_confidence` for less certain corrections, "wrap up" as the trigger for logging ordinary-chat and correction-partner corrections, appending with openpyxl, and always appending to the newest copy within a chat.
- Skills override the standing behaviour only where they say something different, and the template says when a skill ends.
- Routing: "progress review" and "stress-test my understanding of X" replace two triggers that caught the wrong requests; quick word questions are ordinary chat.
- The vocabulary log is a markdown table with last-reviewed and next-due dates. Due words come back in exercises, the gap grows after each success and resets after a miss, and Claude may update existing entries' review fields.

### README
- New "Using it", "The tracker" and "The vocabulary log" sections.
- Setup now covers turning on code execution and uploading the skills as ZIP files at account level.

### Coverage Maps
- German 17 → 47 domains, Portuguese 18 → 37, Russian 17 → 39.
- Portuguese domains whose rules differ between European and Brazilian Portuguese are marked in their notes.
- Where two domains could both claim an error, the notes say which one it belongs to.
- Russian "писать/переписать", which is not an aspectual pair, is replaced by "Aspectual pairs vs meaning-changing prefixes".

## 1.0.0 — 2026-11-10

Initial public release: eight skills, a project-instruction template, a blank tracker workbook and seeded Coverage Maps for German, Portuguese and Russian.
