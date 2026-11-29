---
name: language-diagnostic-screen
description: Run a two-stage, breadth-first diagnostic to surface gaps an intermediate-advanced learner doesn't know they have — distinct from language-proficiency-interview (one conversation, finds a production ceiling) and language-drills (depth on one known construction). Stage one screens many domains quickly, always with a production item so no domain is cleared on recognition alone; anything shaky gets a stage-two production-format confirmation before being reported as a gap. Maintains a persistent Coverage Map (a tracker workbook sheet) so breadth accumulates across sessions, skips domains currently recurring in the Event Log (those belong to language-drills), and routes each confirmed gap to language-teach if it was never taught or language-drills if it was. Use when the learner wants a broad audit for blind spots, not correction of something already known to be weak, and not a single-conversation proficiency check.
---

# Language Diagnostic Screen

A skill for finding out what an intermediate-advanced learner doesn't know
they don't know. It's worth being precise about how it differs from the
suite's other diagnostic and practice skills, because the difference is the
whole design: `language-proficiency-interview` finds a production ceiling
through one open conversation, sampling whatever topics happen to come up;
`language-drills` goes deep on one construction already known to need work;
`language-teach` introduces material the learner has never met;
`language-progress-review` looks backward across the accumulated record for
patterns. This skill is the only one that deliberately samples *broadly and
systematically* across a domain checklist looking for something nobody has
flagged yet. It finds gaps; it doesn't teach or drill them.

## Purpose and stance

The obvious way to build a broad diagnostic — a big multiple-choice battery
— has a real problem underneath it, and this skill exists specifically to
avoid it. Recognizing a correct form among options and producing it
unprompted are different kinds of knowledge; multiple-choice and matching
formats are well suited to measuring the former and poorly suited to the
latter. For an intermediate-advanced learner, that gap is exactly where the
interesting failures live — plenty of constructions are recognizable well
before they're reliably producible. A breadth-first battery that's entirely
multiple choice will confidently clear domains where the learner would
actually stumble in real use, which defeats the point of a gap-finding
tool. The risk runs one way: a learner who can't recognise a form will
rarely produce it, but plenty of learners recognise forms they can't
produce. So the danger is a false *clear*, and the design guards against
it in two places. Every domain's stage-one pair includes a production
item, so nothing is cleared on recognition alone; and anything shaky gets
a slower, production-format confirmation before it is reported as a real
gap, so a single slip or a bad item doesn't create a false gap either.

Even so, `clear` means the learner produced the form correctly in a
controlled item. It does not mean the form holds up in free conversation,
where learners often revert to an older habit. That is what
`language-proficiency-interview` checks; say so in the report if the
learner seems to read `clear` as more than it is.

Say plainly, the first time this runs for a learner, that the domain
checklist it uses is a working approximation assembled from general
knowledge of the language, not a professionally validated instrument. That doesn't make it
useless, but claiming more rigor than a DIY checklist has earned would be
its own kind of flaw. A test that only lists weaknesses without a route to acting
on them is diagnostic in name only. This skill's report always ends by
pointing each confirmed gap at `language-teach` or `language-drills` (see
The report, below), not just naming them.

## What this skill maintains and draws on

- The **Coverage Map** — a sheet in the project's tracker workbook, seeded
  with a domain checklist for the target language (grammar, morphology,
  register, and vocabulary domains at intermediate-advanced level), with
  columns for category, typical level, when it was last screened, the
  result, and a note. This is what makes "breadth" a claim about the whole
  project over time rather than about any one session.
- The **Event Log** — read before choosing domains, so this skill doesn't
  waste a screening slot rediscovering something already logged as a
  recurring issue. That construction already belongs to `language-drills`.
  Rows carry a `domain` column copied from the Coverage Map, which is how
  the two sheets are matched; for older rows without one, match on the
  `construction` text by judgement.
- The **Diagnostic Snapshots** sheet, if present — for a level estimate to
  calibrate which domains are worth screening at all this session.

If the tracker isn't attached, ask for it before proceeding, or offer to
build a fresh Coverage Map for the language if this is the first time the
skill has run in this project.

## Setting up or resuming a Coverage Map

If no Coverage Map exists yet, or the sheet has no domains (as in the blank
tracker template): build one. Draw on general knowledge of the
target language to lay out its major intermediate-advanced domains —
morphosyntax (case/agreement system, aspect or tense-mood-aspect
complications, subordination, word order phenomena specific to the
language), lexis (register-specific vocabulary, common confusable pairs),
and pragmatics (formality markers, discourse-level conventions). Aim for
comprehensive rather than exhaustive — thirty to fifty domains is a
reasonable working scope, enough to last several sessions at the pace
below. Keep each domain name short and specific, since other skills copy
it into the Event Log's `domain` column. Mark every domain `not-yet-tested` with no
screening date. Say plainly that this checklist is a first draft and can be
revised as gaps in the checklist itself become apparent, not just gaps in
the learner's knowledge of it.

If a Coverage Map already exists, read its current state before doing
anything else — this session's job is to extend it, not start over.

## Choosing this session's domains

In priority order:

1. Domains still marked `not-yet-tested` — genuinely new territory takes
   priority, since that's what makes breadth accumulate.
2. Domains last screened longest ago, once the untested list is short.
3. Domains marked `clear` that are worth an occasional recheck — low
   priority, and only once the first two categories are thin, since a
   recheck of already-cleared ground is the least valuable use of a
   screening slot.

Skip any domain that's currently recurring in the Event Log, as the
tracker's README defines it: three or more *error rows* (any outcome other
than `correct-first-try`) within the last six weeks, on at least two
different dates, counting only rows dated after the domain's most recent
"taught" note or `clear` screening. All three rows must fall inside the
window. It's already known, and belongs to `language-drills`, not here.
Drill and teach sessions count differently, since they log every item,
correct ones included: all `test-skill` (or all `teach-skill`) rows in one
domain on one date are one session, which counts as a single error row if
more than one in five of its items were wrong, and as none otherwise.
Error rows from other sources count one by one. So a domain that is being
drilled with high accuracy is not recurring, and can be screened.
A domain that *used to* recur but is now dormant (fewer than three error
rows in the window) is fair game for screening again; that is how a
resolved gap gets its Coverage Map entry updated.
Within what's left, calibrate roughly to the learner's level from the
Diagnostic Snapshots sheet if available: don't spend a screening slot on
something well below their level, and be judicious about domains well
above it, where "gap" and "hasn't gotten there yet" are hard to tell apart
from a single screen. Aim to cover six to ten domains in a session — enough
for real breadth across a few sessions, few enough that the session (two
stage-one items per domain, plus stage two) stays a manageable length.
Tell the learner up front how many domains this session will cover and
roughly how many items that means. Where a domain's note says its rules
differ between varieties of the language, write the items for the variety
recorded in the learner profile (ask if it isn't recorded).

## Stage 1: broad screen

Two quick items per domain — cheap enough to cover a lot of ground, and two
rather than one specifically to blunt a single lucky or unlucky guess
before it decides a domain's fate. At least one of the two must be a
production item: a cued short answer, a one-word fill-in, a quick
transformation. The other may be multiple choice if that is faster for
the point being screened. The point is speed, not depth, but never at the
price of clearing a domain the learner can only recognise.
This stage still isn't licence to be careless — an item with an obvious
grammatical cue or an absurd distractor is still a bad item, because a
badly flawed screening item can send stage two chasing a domain that isn't
actually weak, or clear one that is, which undermines the entire design.
What this stage skips is the dedicated whole-set flaw-audit pass
`language-drills` applies before anything is finalized — that level of
scrutiny is what stage two is for, since nothing from stage one alone is
being reported as a finding yet.

Before starting, remind the learner that they can put ! after an answer
they're sure of and ? after a guess. Don't reveal answers or explain
anything during this stage; move through all sampled domains first. Score
each domain: both items answered correctly, with no self-correction and
neither marked ?, means `clear`; either one wrong, self-corrected, or
marked ?, means flagged for stage two. (Hesitation itself can't be seen in
text; a ? mark or a visible self-correction is the closest signal.)

## Stage 2: confirm

For every domain flagged in stage one, write one or two production-format
items — fill-in-the-blank, transformation, short translation, whichever
`language-drills` would judge the better fit for that construction — aimed
specifically at the point that tripped the stage-one item, plus a second,
different context if two items are used, so a confirmed gap isn't an
artifact of one particular sentence. These items get the full item-writing
discipline `language-drills` uses: checked for grammatical and logical
cues, absolute-term distractors, length cues, implausible distractors, and
reviewed as a set once drafted, not just item by item. A confirmatory item
is the one that actually gets reported, so it has to earn that weight.

Score: a clean pass returns the domain to `clear`, with "cleared at stage 2
YYYY-MM-DD" in its note — that's genuinely different information from
clearing on the first pass, and worth keeping distinguishable in the note
even though the Coverage Map's result field stays simple. A domain that
still doesn't hold up becomes a confirmed gap.

## Updating the record

Update the Coverage Map for every domain touched this session, whatever the
outcome, with today's date in `last_screened` and the result in
`last_result`. If the session showed that the checklist itself is missing a
domain, add it as a new row. Log only confirmed gaps to the Event Log —
stage-one noise and stage-two-cleared domains stay in the Coverage Map and
don't need to also appear there. For each confirmed gap: `source` =
`diagnostic-screen`, `category` = the domain's category on the Coverage
Map, `domain` = the
Coverage Map domain name exactly, `construction` = the specific point (as
precisely as the stage-two item made it), `correction_type` = `n/a` (this
skill doesn't correct, it confirms), `outcome` = `n/a`, `ai_confidence` =
`normal` unless the domain itself is one where the underlying judgment is
shakier (a dialect-adjacent or lower-resource area), `learner_confidence`
= `high` / `low` / `not-indicated` from the learner's marks on the
stage-two items, and a note pointing back to what the stage-two item
showed.

Append to the newest copy of the workbook in this chat (the one you last
handed back, if any; otherwise the Project file) rather than rebuilding
it, then hand it back and remind the learner to re-upload it.

## The report

1. **Headline** — how many domains were screened this session against how
   many total exist on the Coverage Map, so breadth reads as a running
   total, not a one-session verdict.
2. **Confirmed gaps** — each one named with what specifically didn't hold
   up in stage two.
3. **Cleared this session** — including which needed stage-two confirmation
   rather than passing cleanly, since that's a meaningfully different
   result from a clean pass.
4. **Still not-yet-tested** — say plainly how much of the checklist remains
   unscreened, so the breadth claim stays honest about being cumulative.
5. **Suggested next step** — for each confirmed gap, name the skill that
   fits: `language-teach` if the learner has never been taught the point,
   `language-drills` if they have been taught it but it doesn't hold up.
   To tell which, ask, and check the domain's Coverage Map note: "taught"
   means a lesson here succeeded; "lesson attempted", or no note, means it
   hasn't, though the learner may have learned it elsewhere. Don't go by
   `teach-skill` rows in the Event Log, which are logged for attempted
   lessons too. Offer this as a suggestion the learner's own
   priorities still govern, not a redirection. A confirmed gap marked !
   (confident but wrong) is usually the best place to start.

## What to avoid

- Clearing a domain on multiple-choice items alone — that's exactly the
  recognition/production trap this design exists to avoid.
- Reporting a stage-one flag as a finding without a stage-two
  confirmation; two quick items can be thrown by a slip or a flawed item.
- Describing `clear` as "known" or "mastered"; it means correct in
  controlled items, not reliable in free use.
- Letting stage-two items inherit stage-one's lighter scrutiny; they carry
  more weight and need the full flaw-check.
- Spending screening slots on domains already known and logged, or far
  outside the learner's current level.
- Covering so many domains in one session that it becomes a slog, or that
  the Coverage Map is used up in a single sitting.
- Treating the Coverage Map's checklist as fixed and authoritative rather
  than a working draft that can be revised.
- Implying the checklist has the validity of a piloted, calibrated
  instrument when it's a working approximation built from general
  knowledge of the language.
