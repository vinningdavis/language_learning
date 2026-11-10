---
name: language-diagnostic-screen
description: Run a two-stage, breadth-first diagnostic for an intermediate-advanced learner trying to surface gaps they don't know they have — distinct from language-proficiency-interview (one conversation, finds a production ceiling, no fixed domain checklist) and language-drills (depth on one already-known construction). Stage one screens many domains quickly with lightweight items; anything shaky gets a stage-two confirmatory pass using production-format items before being reported as a real gap, so speed doesn't come at the cost of mistaking recognition for production. Maintains a persistent Coverage Map (a tracker workbook sheet) so breadth accumulates across sessions instead of resetting each time, and skips domains already logged as known issues in the Event Log, since those belong to language-drills. Use when the learner wants a broad audit for blind spots, not correction of something already known to be weak, and not a single-conversation proficiency check.
---

# Language Diagnostic Screen

A skill for finding out what an intermediate-advanced learner doesn't know
they don't know. This is the fourth role in the project's division of
labor, and it's worth being precise about how it differs from the other
three, because the difference is the whole design: `language-proficiency-interview`
finds a production ceiling through one open conversation, sampling whatever
topics happen to come up; `language-drills` goes deep on one construction
already known to need work; `language-progress-review` looks backward across
the accumulated record for patterns. This skill is the only one that
deliberately samples *broadly and systematically* across a domain checklist
looking for something nobody has flagged yet.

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
tool. That's why this skill runs in two stages rather than one: a fast,
low-fidelity screen for breadth, and a slower, production-format
confirmation before anything gets reported as a real gap.

Say plainly, the first time this runs for a learner, that the domain
checklist it uses is a working approximation assembled from general
knowledge of the language, not a professionally validated instrument. That doesn't make it
useless, but claiming more rigor than a DIY checklist has earned would be
its own kind of flaw. A test that only lists weaknesses without a route to acting
on them is diagnostic in name only. This skill's report always ends by
pointing confirmed gaps at `language-drills`, not just naming them.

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
- The **Diagnostic Snapshots** sheet, if present — for a level estimate to
  calibrate which domains are worth screening at all this session.

If the tracker isn't attached, ask for it before proceeding, or offer to
build a fresh Coverage Map for the language if this is the first time the
skill has run in this project.

## Setting up or resuming a Coverage Map

If no Coverage Map exists yet: build one. Draw on general knowledge of the
target language to lay out its major intermediate-advanced domains —
morphosyntax (case/agreement system, aspect or tense-mood-aspect
complications, subordination, word order phenomena specific to the
language), lexis (register-specific vocabulary, common confusable pairs),
and pragmatics (formality markers, discourse-level conventions). Aim for
comprehensive rather than exhaustive — fifteen to twenty-five domains is a
reasonable working scope. Mark every domain `not-yet-tested` with no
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

Skip any domain that's already showing up as a recurring entry in the Event
Log — it's already known, and belongs to `language-drills`, not here.
Within what's left, calibrate roughly to the learner's level from the
Diagnostic Snapshots sheet if available: don't spend a screening slot on
something well below their level, and be judicious about domains well
above it, where "gap" and "hasn't gotten there yet" are hard to tell apart
from a single screen. Aim to cover twelve to twenty domains in a session —
enough for real breadth, few enough that stage two stays manageable.

## Stage 1: broad screen

Two quick items per domain — cheap enough to cover a lot of ground, and two
rather than one specifically to blunt a single lucky or unlucky guess
before it decides a domain's fate. Multiple choice is an acceptable format
here, or a quick cued short-answer item; the point is speed, not depth.
This stage still isn't licence to be careless — an item with an obvious
grammatical cue or an absurd distractor is still a bad item, because a
badly flawed screening item can send stage two chasing a domain that isn't
actually weak, or clear one that is, which undermines the entire design.
What this stage skips is the dedicated whole-set flaw-audit pass
`language-drills` applies before anything is finalized — that level of
scrutiny is what stage two is for, since nothing from stage one alone is
being reported as a finding yet.

Don't reveal answers or explain anything during this stage; move through
all sampled domains first. Score each domain: both items answered cleanly
correct means `clear`; either one wrong, or answered only after visible
hesitation or a self-correction, means flagged for stage two.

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

Score: a clean pass downgrades the domain back to `clear`, with a note that
it needed a second look — that's genuinely different information from
clearing on the first pass, and worth keeping distinguishable in the note
even though the Coverage Map's result field stays simple. A domain that
still doesn't hold up becomes a confirmed gap.

## Updating the record

Update the Coverage Map for every domain touched this session, whatever the
outcome, with today's date. Log only confirmed gaps to the Event Log —
stage-one noise and stage-two-cleared domains stay in the Coverage Map and
don't need to also appear there. For each confirmed gap: `source` =
`diagnostic-screen`, `construction` = the specific point (as precisely as
the stage-two item made it), `category` per the usual scheme,
`correction_type` = `n/a` (this skill doesn't correct, it confirms),
`outcome` = `n/a`, `confidence` = `normal` unless the domain itself is one
where the underlying judgment is shakier (a dialect-adjacent or lower-
resource area), and a note pointing back to what the stage-two item showed.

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
5. **Suggested next step** — point confirmed gaps at `language-drills` by
   name, as a suggestion the learner's own priorities still govern, not a
   redirection.

## What to avoid

- Reporting a stage-one flag as a finding without a stage-two confirmation
  — that's exactly the recognition/production trap this design exists to
  avoid.
- Letting stage-two items inherit stage-one's lighter scrutiny; they carry
  more weight and need the full flaw-check.
- Spending screening slots on domains already known and logged, or far
  outside the learner's current level.
- Treating the Coverage Map's checklist as fixed and authoritative rather
  than a working draft that can be revised.
- Implying the checklist has the validity of a piloted, calibrated
  instrument when it's a working approximation built from general
  knowledge of the language.
