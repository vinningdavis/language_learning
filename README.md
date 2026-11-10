# Language-learning suite for Claude Projects

A set of Claude skills, a project-instruction template and a tracker workbook for organising language learning around diagnosis, feedback and measurement. One Claude Project per language is the intended layout.

## Contents

- `skills/` — eight skills. Each folder contains a `SKILL.md`; upload a folder (or zip it) as a skill in Claude.
  - `learner-grill` — builds a learner profile (background, goals, level, resources) before teaching starts.
  - `language-proficiency-interview` — conversational diagnostic with no in-conversation correction; also analyses pasted transcripts.
  - `language-correction-partner` — conversational practice with tunable correction (immediacy, scope, thoroughness).
  - `language-drills` — structured exercise sets on one construction, written to avoid test-wiseness cues.
  - `language-diagnostic-screen` — two-stage breadth-first gap finder (quick screen, then production-format confirmation).
  - `language-teach` — short guided direct instruction for material the learner has never met.
  - `language-progress-review` — longitudinal review of the tracker for recurring and confident-but-wrong errors.
  - `socratic-questioner` — general-purpose Socratic interrogation of understanding (not language-specific).
- `instructions/project-instructions-template.md` — custom-instructions template with `{PLACEHOLDERS}`; also routes requests to the skills.
- `trackers/tracker-template.xlsx` — blank workbook (README, Event Log, Diagnostic Snapshots, Coverage Map) with dropdown validation on the enum columns.
- `trackers/seeded-coverage-maps/` — the same workbook with a starter Coverage Map checklist for German, Portuguese and Russian. The checklists are working approximations, not validated instruments; edit freely.

## Setup

1. Create a Claude Project for one language.
2. Fill in the instruction template and paste it into the Project's custom instructions.
3. Add the tracker workbook (template or seeded) to the Project's files, renaming it per language.
4. Upload the skills and check they are enabled.
5. Run `learner-grill` first and save its output to the Project's files.

The tracker is updated by Claude handing back a revised workbook, which you re-upload; alternatively import it into Google Sheets and connect the Google Sheets connector so Claude can write to it directly.
