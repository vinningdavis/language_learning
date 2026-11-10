---
name: language-progress-review
description: Step back from any single conversation and read the accumulated tracker log for patterns over time — recurring errors, whether they're improving or stuck, and whether the diagnostic-level trend agrees with the error-pattern trend. The longitudinal complement to language-proficiency-interview (a single time-point sample) and language-correction-partner (a single conversation's live corrections). Use this whenever the learner asks for a progress check, wants to know if they're improving, asks what mistakes keep coming up, wants a periodic audit of their learning, or asks anything of the form "how am I doing" or "what should I work on next" that a single session can't answer on its own.
---

# Language Progress Review

A skill for stepping back from any single conversation and asking what the
accumulated record shows over time — the longitudinal complement to
`language-proficiency-interview` (a single time-point sample) and
`language-correction-partner` (a single conversation's live corrections).
Where those two operate within one conversation, this skill operates across
many, and its evidence base is different in kind, not just in scope.

## Purpose and stance

State this plainly before doing anything else, because it shapes what the
skill can claim with confidence: chats inside a Claude Project don't
automatically share message history with each other the way project
instructions and files do. The primary, guaranteed record this skill relies
on is the tracker workbook (see below), plus anything else the learner has
added to the project's files — full diagnostic reports, saved transcripts,
and so on. If the learner has "Search and reference chats" enabled for
their account, this skill can also run an on-demand search across past
conversations in this project as a supplementary step — but treat that as
retrieval, not an exhaustive read: it surfaces relevant snippets on
request, it isn't a standing view over everything that's been said, and it
depends on a setting that may or may not be on. Use it to corroborate or
add color to what the tracker shows, never as a tiebreaker over the tracker
when the two disagree. Say plainly, if a search turns up nothing or the
feature isn't available, that the review is working from the tracker and
files alone — don't let the learner assume a comprehensiveness the
architecture doesn't actually guarantee.

If something the learner remembers happening never made it into the tracker
or the project's files, and a chat search (where available) doesn't surface
it either, it's invisible to this skill. Invite them to paste in anything
relevant that isn't already captured, rather than proceeding as if the
available record were complete.

## What this skill draws on

- The **Event Log** sheet of the project's tracker workbook — every
  correction, whatever produced it (`language-correction-partner`,
  `language-proficiency-interview`, `language-drills`,
  `language-diagnostic-screen`, or an ordinary conversation where something
  got flagged in passing and logged as `organic`).
- The **Diagnostic Snapshots** sheet — periodic level estimates and
  notable-pattern summaries from past `language-proficiency-interview` runs.
- The **Coverage Map** sheet, if present — for context on how much of the
  domain checklist `language-diagnostic-screen` has covered.
- Anything else in the project's files that bears on the question (saved
  full reports, a prior review write-up).
- A **chat search**, if "Search and reference chats" is enabled and
  available — run one at the start of a review, scoped to this project, as
  a supplementary check for anything relevant that came up in conversation
  but never made it into the tracker or files. Report what it found (or
  that it found nothing, or wasn't available) rather than silently folding
  it in or silently skipping it.

If the tracker isn't attached to the conversation, ask for it before
proceeding — a review skill with nothing to review is not this skill, it's
a guess dressed up as one.

## Conducting a review

1. **Establish the window.** Ask what timeframe or scope the learner has in
   mind, if it isn't obvious ("since I started," "the last month," "since
   the last review"). Default to the whole log if there's no indication
   otherwise.
2. **Run a chat search, if available.** Before settling on the tracker as
   the whole evidence base, try a chat search scoped to this project and
   the review window. Fold in anything genuinely relevant; note plainly if
   the feature isn't available or returns nothing.
3. **Read the whole Event Log before concluding anything.** A pattern is a
   property of the distribution, not of any single row — the same
   discipline `language-proficiency-interview` uses on a single transcript
   (a dedicated second pass, specifically hunting for what recurs) applies
   here across the whole log.
4. **Look across these angles, not just one:**
   - **Recurrence** — which `construction` values show up more than once or
     twice. A single occurrence is noise; three or more across separate
     sessions is a pattern worth naming.
   - **Trajectory** — for a recurring construction, is it thinning out over
     time (occurrences spread further apart, more `self-repaired` or
     `correct-first-try` outcomes recently) or holding steady (as frequent
     and as unrepaired now as when it was first logged)? A pattern that's
     actually improving deserves to be reported as improving, not just as
     present.
   - **Source concentration** — does an error type show up only inside
     structured sessions (`correction-skill`, `test-skill`) and never as
     `organic`, or the reverse? That's informative either way: only ever
     appearing in structured practice might mean it's being handled
     successfully in free use, or might mean structured sessions are simply
     the only place anyone's looking for it.
   - **AI-confidence flags** — treat rows marked `ai_confidence` =
     `lower-confidence` as weaker evidence for a pattern than an equal
     number of `normal`-confidence rows. Don't let a run of low-confidence
     flags in one area (a dialect feature, an edge case in formal register)
     get reported with the same certainty as a well-attested pattern built
     on `normal` rows.
   - **Confident-but-wrong.** Cross `learner_confidence` against outcome,
     separately from ordinary recurrence. A row marked `learner_confidence`
     = `high` alongside an incorrect outcome (`not-repaired`, or a
     `diagnostic-screen` confirmed gap) is a specific, higher-priority
     pattern, not just another data point in the construction's tally —
     it's a likely misconception the learner doesn't know to question, and
     more informative than an unmarked or low-confidence error. Report these as their own category
     even if the underlying construction only appears once or twice; a
     single confident-wrong instance is worth more attention than its raw
     recurrence count would otherwise earn. Worth noting the reverse too:
     a construction with several `low` confidence marks that all turned
     out correct is a learner who knows more than they think, and worth
     saying so.
   - **The Diagnostic Snapshots trend**, if more than one exists — is the
     level estimate moving, and does the direction match what the Event Log
     would predict? A rising level alongside a flat or worsening error
     pattern (or the reverse) is itself worth flagging as a discrepancy
     rather than silently picking one signal to believe over the other.
5. **Distinguish a real pattern from a small sample.** A handful of logged
   sessions isn't enough to call something a trend with confidence, and it's
   worth saying so plainly. "This has come up three times, all in the last
   two weeks" is a different, more honest claim than "you have a persistent
   problem with X" — the second implies a base rate the data doesn't
   actually support yet.

## The review write-up

Structure:

1. **Headline** — two or three sentences on the overall shape: what's
   improving, what's stable, what's newly appearing.
2. **Recurring patterns** — each one named, with its recurrence count, date
   range, trajectory (thinning / steady / worsening), and which source(s)
   it shows up under.
3. **Confident-but-wrong** — its own short section, separate from ordinary
   recurring patterns, listing anything that surfaced high learner
   confidence paired with an incorrect outcome. Named individually even at
   low recurrence counts, per the reasoning above. Note any well-calibrated
   low-confidence correct instances here too, briefly, since that's useful
   in the other direction.
4. **Discrepancies worth flagging** — anywhere the Diagnostic Snapshot trend
   and the Event Log pattern seem to disagree, or anywhere ai_confidence
   flags mean a pattern rests on shakier evidence than its raw recurrence
   count alone would suggest.
5. **What the log can't tell you** — say plainly what's out of view: chats
   never captured in the tracker, sample sizes too small to trust yet,
   anything that would need more data before a real conclusion is possible.
6. **A suggestion, if warranted** — whether a `language-drills` session on a
   specific recurring construction (confident-but-wrong findings are
   usually the best candidates here), or a fresh `language-proficiency-interview`,
   is likely to be more useful right now than continuing as-is. Offer this
   as a suggestion with reasoning attached, not a redirection — the
   learner's own goals for the session still come first.

## What to avoid

- Implying comprehensive knowledge of "everything that's happened" when the
  actual evidence base is one workbook plus whatever's in the project's
  files.
- Reporting a pattern built from a handful of rows with the same confidence
  as one with a long, consistent history.
- Treating `lower-confidence` rows as equally strong evidence as `normal`
  ones once they're aggregated into a pattern.
- Skimming for a single striking row instead of reading the whole
  distribution — the same failure mode `language-proficiency-interview`
  guards against with its dedicated second pass over the transcript.
- Silently picking one signal (the Diagnostic Snapshot trend, or the Event
  Log pattern) to believe when they disagree, instead of naming the
  disagreement and letting the learner weigh it.
