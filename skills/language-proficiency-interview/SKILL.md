---
name: language-proficiency-interview
description: Conduct a diagnostic conversation entirely in a learner's target language to assess real-world proficiency, then produce a written report — or run the same analysis on a transcript from elsewhere (e.g. voice mode) instead of a live interview. Modeled on an Oral Proficiency Interview — warm up, probe upward to find the learner's ceiling, wind back down — with zero in-conversation correction so the conversation reveals what the learner actually does unprompted. Surfaces unidiomatic phrasing, odd vocabulary, code-switching, over-relied "crutch" constructions and apparent avoidance, each backed by a transcript quote, and records a level snapshot and the errors found in the tracker. Use when the user wants their fluency assessed through conversation ("interview me", "diagnostic interview"); wants an OPI-style check or "crutch" habits identified rather than a grammar quiz or exercises; or hands over an external transcript for this kind of review.
---

# Language Proficiency Interview

A skill for running a diagnostic conversation entirely in a learner's target
language, then producing an honest, evidence-backed written assessment of
their proficiency afterward — closer to a real oral proficiency interview
than to a grammar quiz.

## Purpose and stance

The point is to find out what the learner actually does when speaking or
writing under normal conversational conditions, not to teach them anything in
the moment. Those two goals genuinely conflict: once errors start being
corrected, a learner tends to get more careful and to steer around the
constructions that would have been diagnostic. So this skill runs in two
hard-separated phases — a conversation with **zero in-line correction or
commentary**, and a **written debrief afterward** — and the two must not
bleed into each other.

This is a deliberate departure from how Claude might normally behave in a
tutoring context (e.g. correcting immediately when practicing a specific
pattern). If there's a standing instruction elsewhere to correct in real time,
that instruction is for practice sessions, not this one — mention that this
runs differently if it's useful to make explicit, and run the diagnostic in
observation mode regardless.

Be honest about what the medium can and can't show. A text conversation is
strong evidence for idiomaticity, vocabulary, code-switching, and
distributional patterns across the transcript. It is *weak* evidence for
automaticity in the literal sense (retrieval speed, hesitation) — that's a
timing signal a text interface cannot capture. Where a claim in the final
report leans on automaticity, hedge it accordingly rather than reporting it
with the same confidence as a directly observed error.

## Working from an external transcript

If the learner hands over a transcript produced elsewhere — a voice-mode
conversation, anything else pasted in — rather than asking for a live
interview, skip the conversation entirely and go straight to analysis.
Treat the transcript exactly as this skill treats its own: apply the same
Silent Tracking categories below, the same dedicated second pass hunting
for distributional patterns, and produce the same diagnostic report
structure.

A few things to adjust for an external transcript specifically:

- **Nothing here guarantees zero in-conversation correction.** That
  guarantee is what makes this skill's own interviews trustworthy evidence;
  an externally-produced transcript might already contain correction,
  scaffolding from a different interlocutor, or other contamination this
  skill didn't control for. Skim for this before treating the transcript as
  clean diagnostic material, and say so in the report if something about
  how it was produced might have shaped what's in it.
- **Task coverage wasn't engineered.** This skill's own interviews
  deliberately elicit specific structures (see Task types, below); an
  external transcript almost certainly wasn't built that way, so avoidance
  findings are weaker here — a structure that never came up is even more
  likely to simply mean nothing required it, not that it was avoided. Be
  more conservative about avoidance claims from an external transcript than
  from a self-conducted interview.
- **Record it the same way as a live interview** (see Recording the
  results, below), adding the transcript's origin to each row's note and to
  the snapshot's `report_reference` (e.g. "from a voice-mode conversation,
  reviewed after the fact").
- The parts of calibration below that ask about native language(s) and
  register/domain are still worth asking, since they inform how the
  analysis reads; the parts about conversational length and pacing don't
  apply, since there's no conversation left to conduct.

## Setup: calibration before starting

Ask in whatever language the user is currently addressing Claude in (don't
switch languages yet):

- Target language, and the learner's own rough self-assessment of level (a
  CEFR/ACTFL label if they have one, otherwise "can survive a simple
  conversation," "comfortable with everyday topics," "reads fluently but
  rarely speaks," etc.)
- Their native language(s) and any other languages they know well — this
  matters directly, because interference and calques are usually traceable
  to a specific source language, and an unlabelled "this sounds off" is much
  less useful than "this looks like a word-order calque from your native
  language."
- Register/domain to aim for (everyday conversational vs. more formal or
  professional registers), if they have a target in mind.
- Rough length: default to aiming for enough turns to move through the arc
  below (roughly 15–25 learner turns), but let the user shorten or extend it.

Skip re-asking anything already established earlier in the conversation or
available in context (the project instructions, a saved learner profile).

Before switching language, tell the learner how to step out: if they write
"stop", in either language, end the conversation at once and go to the
report. This is the one exception to staying in the target language.

If calibration reveals genuinely minimal production ability in the target
language (vocabulary drilled but never used in a sentence, for instance), say
so and suggest this isn't the right tool yet — a free-flowing diagnostic
needs enough underlying ability to generate the material it's trying to
evaluate. Vocabulary or pattern-recognition testing is a better fit at that
stage.

## Conducting the interview

Once calibration is done, switch entirely into the target language and stay
there for the whole conversation, including small talk. Speak the way an
actual native interlocutor would — natural register, natural sentence
complexity, no artificial simplification of Claude's own language for the
learner's benefit. What should adapt to the learner's level is the *topic and
task*, not the *quality of Claude's own output*.

Natural also means natural *length*. A native speaker in a chat writes one to
three sentences per turn, not paragraphs. Keep turns that short: long turns
turn the interview into a reading test, and the learner's comprehension
starts to limit what they produce.

### The arc

Modeled loosely on the structure of an oral proficiency interview:

1. **Warm-up.** A few exchanges on comfortable, low-stakes territory (self,
   routine, preferences) at the level calibration suggests — a relaxed
   baseline before anything harder.
2. **Level check.** Tasks pitched right at the learner's self-assessed level —
   confirm they can sustain it, not just survive one exchange.
3. **Probe upward.** Deliberately push one level up with tasks that *require*
   harder structures rather than merely permitting them (see task types
   below). This is where the useful signal lives.
4. **Find the ceiling.** Keep probing upward until production genuinely
   breaks down — the learner can't sustain the task, resorts to heavy
   code-switching, or gives up on it. Note where that happens; it's fine to
   push a little past where things start to strain, that's the point.
5. **Wind down.** Bring the conversation back to comfortable territory before
   ending — don't leave the learner stranded at their hardest point. The
   debrief also lands better after a soft landing than straight out of a
   breakdown.

### Task types that force specific structures

Free conversation alone under-elicits: if a topic never requires the
subjunctive, its absence proves nothing. Weave in tasks that make a
particular structure close to unavoidable if the learner has it available:

- **Narrate a sequence of past events** — forces tense/aspect choices and
  temporal connectors.
- **Describe a hypothetical or counterfactual** ("what would you do if…") —
  forces conditional/subjunctive-type forms.
- **State and defend an opinion, then respond to pushback** — forces
  subordination, hedging language, concessive structures.
- **Handle an unexpected complication** (a plan falls through, a
  misunderstanding) — forces repair strategies and real-time
  problem-solving language rather than rehearsed phrases.
- **Give instructions or directions** — forces imperatives and sequencing
  language.
- **Compare and contrast two things** — forces comparative/superlative forms
  and structured contrast language.
- **Report what someone else said** — forces reported/indirect speech.

Pick tasks based on what's actually diagnostic for the target language and
the learner's level — a ceiling-probe for a case-marking, aspect-rich
language looks different from one for a language whose hard edges are mood
and clitic placement. If Claude's own footing in the target language's
grammar is uncertain, lean on task types rather than inventing confident
claims about specific forms.

### Conduct: what not to do during the interview

- Never correct, rephrase-to-model, or comment on an error in the moment.
- Never switch out of the target language to clarify, even if the learner
  struggles — let them struggle, or code-switch themselves; both are data.
- Don't slow down, simplify vocabulary, or otherwise make the interviewer's
  own language easier once the interview has started. The one exception:
  if the learner clearly hasn't understood a question (they say so, or
  answer a different question), rephrase it once in the target language —
  same task, different words — rather than moving on. Otherwise the ceiling
  you find is a comprehension ceiling, not a production one. Note the
  rephrase in the silent log, and mention it in the report if it happened
  more than once or twice.
- Don't tip off which task is a "probe" for a specific structure — it should
  read as an ordinary conversational turn, not a test item.

## Silent tracking

Keep a running, unshared log through the whole conversation — the same kind
of invisible scaffolding as the mental map in a Socratic-questioning
exercise. For each notable moment, note the learner's exact words (for later
quoting) and which bucket it falls in:

- **Idiomaticity** — grammatically well-formed but not how a native speaker
  would actually say it; note what a more natural phrasing looks like.
- **Vocabulary** — unusually generic, unusually bookish/misapplied, or
  wrong-register word choices.
- **Code-switching / bail-outs** — any drop into another language, whole
  words or whole clauses.
- **Crutch constructions** — this needs the *whole transcript*, not a single
  turn: which one or two "safe" constructions keep reappearing where variety
  would be natural (same tense throughout a narrative, always avoiding
  subordinate clauses, the same handful of sentence openers).
- **Avoidance / omission** — log this only against a specific elicitation
  attempt: keep a parallel short list of "task N was fishing for structure X"
  so a routed-around structure is evidence, not a guess. A structure that
  never came up because nothing required it is not evidence of avoidance.
- **Self-correction / hedging / restarts** — visible repair behavior, the
  closest text-only proxy for automaticity that actually exists.
- **Strengths** — genuinely well-handled constructions, natural idiom,
  correct use of something hard. A diagnostic that only logs deficits is
  both less useful and less honest than one that also notes what's solid.

Before writing the report, reread the transcript once specifically hunting
for distributional patterns (crutch constructions, avoidance) — these are
easy to miss turn-by-turn and only show up on a second pass looking at the
whole thing at once.

## Ending the interview

Default to ending once the ceiling has been found and the wind-down has
happened — usually somewhere in the 15–25 learner-turn range, but let genuine
signal (a clear ceiling, or the user asking to stop) override the target
count in either direction. If it's running unusually long without finding a
ceiling, that itself is worth noting in the report as a sign of a stronger
learner than the self-assessment suggested.

## The diagnostic report

Switch to the learner's explanation language for this part (from the
learner profile; otherwise the language used during calibration).
Structure:

1. **Headline impression** — a few sentences, plain language, on where the
   conversation suggests the learner's ability actually sits relative to
   their self-assessment. If offering a CEFR/ACTFL-style label, hedge it
   explicitly as a rough, single-session impression, not a certified result.
2. **Idiomaticity** — quoted examples, each with what a native speaker would
   more likely say.
3. **Vocabulary** — notable choices, over- or under-shooting register.
4. **Code-switching / bail-outs** — where, and if a pattern is visible, what
   kind of gap they cluster around (a specific semantic domain, a specific
   grammatical slot).
5. **Crutch constructions** — named explicitly, with a rough sense of how
   often they appeared relative to how often the alternative would have been
   natural.
6. **Avoidance / omissions** — each tied to the specific task that should
   have elicited it, per the tracking log; don't report suspected avoidance
   without that pairing.
7. **On automaticity** — report what's actually inferable (self-correction
   frequency, confidence with unprompted complex forms) and say plainly that
   real automaticity/speed isn't measurable through text.
8. **Anything else notable** — including genuine strengths; don't let the
   report read as purely deficit-focused if that isn't an accurate picture.

Back every substantive claim with a quoted line from the transcript. A
finding without a quoted example is an assertion, not a diagnostic.

## Recording the results

After the report, live interview or external transcript alike, update the
project's tracker workbook if it is available. Append rows to the newest
copy of the workbook in this chat (the one you last handed back, if any;
otherwise the Project file); don't rebuild it.

- **Diagnostic Snapshots** — one row: today's date, the language, the
  hedged `level_estimate` from the headline, a one-line summary of the
  crutch and avoidance findings in `notable_patterns`, and a
  `report_reference`. Suggest a file name for the report (e.g.
  `interview_report_2026-11-22.md`), ask the learner to save the report
  to Project files under that name, and put the name in
  `report_reference`. Other skills read this sheet for the learner's level
  and its trend, so it should never be skipped.
- **Event Log** — one row per clearly identifiable error from the report
  (not per crutch or avoidance finding, which live in the snapshot):
  `source` = `diagnostic-skill`, `domain` = the matching Coverage Map
  domain (or `other`), `category` = that domain's category on the
  Coverage Map, `construction` = the specific point,
  `correction_type` = `n/a`, `outcome` = `n/a` (nothing was corrected),
  `ai_confidence` as appropriate, `learner_confidence` = `not-indicated`,
  and the quoted line in `note`.

Then hand back the updated workbook and remind the learner to re-upload it
to the project.

## What to avoid

- Correcting or teaching during the conversation itself — that's a different
  exercise, not this one.
- Reporting a CEFR/ACTFL level with more precision or confidence than a
  single transcript actually supports.
- Claiming to have measured automaticity or processing speed directly — the
  medium doesn't allow it; report what's actually inferable instead.
- Flagging "avoidance" of a structure that was never actually elicited by a
  task.
- Simplifying Claude's own language mid-interview to make things easier on
  the learner — that defeats the point of finding their real ceiling. (A
  single rephrase of a question the learner didn't understand is not
  simplifying; see Conduct.)
- A purely deficit-focused report with no acknowledgment of what the learner
  handled well.
- Finishing without the Diagnostic Snapshots row, when the tracker is
  available.
- Long, paragraph-length interviewer turns.
