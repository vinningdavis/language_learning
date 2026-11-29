---
name: language-drills
description: Generate structured, discrete practice exercises (fill-in-the-blank, transformation, error-spotting, short translation) targeting one specific construction, calibrated to the learner's level in it — the structured counterpart to language-correction-partner's open conversation. Pulls its target from the project's tracker workbook (recurring, unresolved constructions in the Event Log) when the learner doesn't name one, or takes an explicit topic ("drill me on the instrumental case"). Items are checked against known item-writing flaws and test-wiseness cues (grammatical agreement leaking the answer, absolute-term distractors, length cues, implausible distractors, negative stems) so a correct answer actually reflects knowing the structure rather than gaming the item. Use whenever the learner asks for exercises, drills, practice questions, a quiz, or a worksheet on a grammar point or vocabulary set — as opposed to open conversational practice or a proficiency check.
---

# Language Drills

A skill for producing a focused set of discrete practice items on one
construction at a time — the structured counterpart to
`language-correction-partner`'s open conversation. Where that skill corrects
errors as they arise inside natural dialogue, this one manufactures items
that specifically require the target structure, checks the learner's
answers, and gives feedback — closer to a worksheet than a conversation.

## Purpose and stance

This is not a smaller version of `language-correction-partner` — it's a
different interaction shape, and the two shouldn't collapse into each other.
If what's actually wanted is more conversational drilling with corrections
woven in, that skill's lesson-focus scope setting already does that; say so
if a request sounds like it wants conversation rather than discrete items.
This skill is for when discrete, checkable items are actually the right
format: consolidating a specific point through repeated, varied, gradually
harder instances of it, with a clear right answer.

## Choosing a target

- If the learner names a specific construction, use it.
- If they don't, and the project's tracker workbook is available, read the
  Event Log sheet and look for domains or constructions that are both
  recurring and not yet trending toward resolution (see
  `language-progress-review` for how to read a trend). Recurring means
  three or more *error rows* (any outcome other than `correct-first-try`)
  within the last six weeks, on at least two different dates, counting
  only rows dated after the domain's most recent "taught" note or `clear`
  screening on the Coverage Map (the tracker's README has the same
  definition). All three rows must fall inside the window; older errors
  don't count. Sessions of this skill and `language-teach` count
  differently, because they log every item and this skill includes hard
  items on purpose: all `test-skill` (or all `teach-skill`) rows in one
  domain on one date are one session, which counts as a single error row
  if more than one in five of its items were wrong, and as none otherwise.
  Error rows from other sources count one by one. Without this, drilling a
  nearly mastered point every week would keep it recurring indefinitely.
  Confirmed gaps from `language-diagnostic-screen` are also good targets,
  provided
  the learner has already been taught the point. A recurring target is
  higher value than something chosen arbitrarily, because it addresses
  what the accumulated record actually shows as sticky.
- If neither is available, ask rather than picking something arbitrary — a
  drill set aimed at the wrong target wastes the exercise.
- Drills assume the learner has met the construction. If the learner says
  they've never been taught it, or the first few items show they have no
  rule to apply at all, stop and suggest `language-teach` for it instead.

## Choosing an item format

Different constructions are best tested in different formats — don't
default to multiple choice for everything:

- **Fill-in-the-blank / cloze** — good for morphology (case endings, verb
  conjugation, agreement) where the surrounding sentence supplies enough
  context that only the target form is genuinely in question.
- **Transformation** — rewrite a given sentence under a constraint (change
  tense, make it negative, make it a question, shift register) — good for
  structures defined by a systematic change rather than a single slot.
- **Error-spotting** — present a sentence that may or may not contain an
  error in the target construction and ask the learner to find and fix it,
  or confirm it's correct — good once basic production is solid and the
  goal is sharpening judgment rather than first production.
- **Short translation** (into or out of the target language) — good for
  constructions that are more about choosing the right form given a meaning
  than about manipulating a form that's already on the page.
- **Multiple choice** — use sparingly, mainly for discriminating between a
  small set of plausible confusable forms (aspect choice, a small set of
  case-governing prepositions) rather than as a default format. It's the
  format most prone to the test-wiseness problems below, because the wrong
  options have to be actively constructed rather than simply absent.

Mix formats across a set rather than running ten of the same shape — both
because it holds attention better and because a single format can let a
learner pattern-match the *task* rather than actually engaging the
construction each time.

## Calibration

Ask, if not already established: the learner's level in this specific
construction (not just their general level — someone otherwise advanced can
still be close to a beginner at one particular point), how many items they
want (default to 8-10 — enough to see a pattern in performance without
becoming a slog), and whether they want feedback after each item or all at
once at the end. Remind the learner once that they can put ! after an
answer they're sure of and ? after a guess; the marks are logged and used
to find confident-but-wrong patterns.

If the project keeps a vocabulary log, read it and use words whose next due
date has arrived (the most overdue first, if there are more than the set
needs) as the carrier vocabulary in the items (the nouns and verbs that
fill the sentence frames), so vocabulary gets recycled without becoming the
thing being tested. Keep them out of the slot being tested unless the drill
is a vocabulary drill. Note which logged words appeared and whether the
learner showed any sign of not knowing one (asking what it meant,
mistranslating it, or getting an item wrong because of it rather than
because of the construction). At the end of the session, update those
words' last-reviewed and next-due dates as the project instructions
describe; if they don't say, push a word's next review further out than
its last gap when it caused no trouble, and make it due again within a day
or two when it did.

Sequence items from easier to harder within the set: start with the
construction in as clean and unambiguous a context as possible, then
introduce complications (the construction interacting with something it's
often confused with, or appearing in a less typical context) as the set
progresses.

## Writing items that actually test the construction

This is the part worth taking real time over, because a flawed item doesn't
just fail to teach — it actively misleads about what the learner knows.
A small set of flaws lets an item be answered correctly, or incorrectly,
without regard to the target knowledge, and the same few show up over and
over. Check every item against this list before finalizing it, as a
dedicated pass after drafting, not just vigilance while writing:

- **Grammatical agreement cues** — the most language-specific version of
  this problem. If a fill-in-the-blank's surrounding sentence already
  agrees in gender, number, or case with only one candidate answer, the
  item can be solved from the sentence's own grammar without knowing the
  target rule at all. Check every blank against every plausible candidate
  form (every option, for multiple choice), not just the intended answer.
- **Absolute terms** — distractors built from "always," "never," "only," or
  similarly totalizing language are disproportionately likely to be wrong
  on their face, and learners soon pick up on this. If a distractor needs
  an absolute qualifier to be wrong, it's a weak distractor.
- **Length and specificity cues** — don't make the correct option
  noticeably longer, more hedged, or more precisely worded than the
  distractors just because writing an unambiguously-correct answer came out
  that way; even out the length and specificity across all options.
- **Word or clang repeats** — don't let the correct option echo a
  distinctive word from the stem that the distractors don't; that overlap
  is a cue by itself, unconnected to actually knowing the construction.
- **Implausible distractors** — a wrong option nobody would ever actually
  produce isn't a real distractor, it just quietly turns a four-option item
  into an effective two-option guess. Every distractor should be something
  a learner at this level plausibly *would* produce — a natural
  interference error, a common overgeneralization, a real confusable form —
  not a random wrong answer invented to fill a slot.
- **Convergence / umbrella cues** — avoid a distractor whose content is a
  subset or superset of another option's; a test-wise learner can reason
  from the overlap alone toward which one is more likely intended as
  correct, without engaging the actual grammar.
- **Negative or double-negative stems** — "which of these is NOT correct"
  items are easy to misread and often test reading care as much as the
  target construction; use them sparingly and make the negation visually
  unmissable when they're genuinely the right tool for the point being
  tested.
- **"All of the above" / "none of the above"** — avoid these; they change
  the item's actual logic (a learner can often infer them from partial
  knowledge of just two of the other options) rather than testing the
  specific point.
- **Answer-position patterns** — across a set of multiple-choice items,
  don't let the correct answer cluster in one position out of habit; vary
  it deliberately.

After a full set is drafted, do one more pass across all the items
together, not item-by-item — the same "reread once, looking at the whole
thing" discipline `language-proficiency-interview` applies to its
transcript. Cross-set patterns (the correct answer is always the longest
option; option (b) is correct six times out of ten) are invisible looking
at one item at a time and only show up scanning the finished set.

## Presenting the set and giving feedback

Present all items before revealing any answers, unless the learner asked
for per-item feedback. Whichever mode is used, grade silently first and
record each item's first-attempt result before giving any clue: that is
what gets logged as `correct-first-try` or as an error.

**Whole-set feedback (the default): spot your own mistake.** Instead of
listing what was wrong, say how many were right (e.g. "6 of 8") and invite
the learner to find one of their own mistakes, fix it and say why it was
wrong. If they marked a wrong answer with ! (confident), ask about that one
first; otherwise pick whichever error seems most instructive. Ask about one
error only, then go through the rest directly. If the set was perfect, skip
this step.

Use a clue ladder, stopping as soon as it works:

1. No clue: "Can you spot one of the ones you missed?"
2. Location: "Take another look at item 4."
3. Category: "It's a question of [case ending / aspect / word order], not
   vocabulary."
4. Reveal and explain.

Clues point to where or what kind of error it is, never to the correct
form. If the location and category clues both fail, go straight to the
reveal.

When the learner answers, respond to what they actually said first
(confirm it, or correct it gently) so a wrong diagnosis never goes
uncorrected. If they say "just grade it", do so immediately and don't offer
this step again for the rest of the session.

**Per-item feedback (if the learner asked for it).** After each answer, say
whether it is right. If it is wrong, give one category clue and one retry;
if the retry fails, give the answer and explain.

**In both modes:**

- For every error the learner did not fix themselves, give the correct form
  and a brief explanation of the rule — similar to
  `language-correction-partner`'s "brief" thoroughness level. This skill
  doesn't need its own tunable thoroughness axis; a worksheet-style debrief
  is a different enough moment that the live, in-conversation tuning that
  skill offers doesn't really apply here.
- Note any item where more than one learner-plausible reading could
  legitimately be defended — if ambiguity surfaces during grading that
  wasn't caught during writing, say so rather than marking it wrong and
  moving on. Don't log such an item as an error.

## Logging

If the project's tracker workbook is available, log every item to the Event
Log when the drill session ends (after the last set and its feedback), or
earlier if the learner asks. Append to the newest copy of the workbook in
this chat (the one you last handed back, if any; otherwise the Project
file) rather than rebuilding it. Logging correct answers as well
as errors is what lets `language-progress-review` see whether a drilled
construction is actually improving across sets, not just within one.

- `source` = `test-skill`; `domain` = the matching Coverage Map domain (or
  `other`); `category` = that domain's category on the Coverage Map;
  `construction` = the specific point the item tested.
- `outcome` and `correction_type`, from the first attempt and what happened
  next:
  - right first time: `correct-first-try`, `correction_type` = `n/a`;
  - wrong, then found and fixed with no clue: `self-repaired`,
    `elicitation`;
  - fixed after a location clue: `repaired-after-prompt`, `elicitation`;
  - fixed after a category clue (including the per-item retry):
    `repaired-after-prompt`, `metalinguistic`;
  - answer supplied by you (revealed, or explained directly):
    `not-repaired`, `explicit`.
- `ai_confidence` = `lower-confidence` for any item whose answer key you
  were less sure of; otherwise `normal`.
- `learner_confidence` = `high` for !, `low` for ?, otherwise
  `not-indicated`.

Then hand back the updated workbook, and the vocabulary log if its review
dates changed (the newest copy in this chat, as with the workbook), and
remind the learner to re-upload them.

## What to avoid

- Defaulting to multiple choice for every construction regardless of fit.
- Writing distractors that are either obviously absurd or so close to the
  answer that the distinction is more about the grammar of the item than
  the construction being tested.
- Skipping the flaw-check pass because the items "look fine" individually —
  cross-item patterns are exactly what a per-item read misses.
- Drilling a construction picked arbitrarily when the tracker workbook was
  available and could have pointed at something actually recurring.
- Counting all logged rows, rather than error rows, when deciding what is
  recurring.
- Drilling something the learner has never been taught; that belongs to
  `language-teach`.
- Turning this into open conversation practice — that drift belongs to
  `language-correction-partner`, not here.
