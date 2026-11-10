---
name: language-correction-partner
description: Conduct conversational practice in a learner's target language while actively correcting errors as they occur, unlike the diagnostic, correction-free language-proficiency-interview skill. Correction behavior is tunable along three axes set at the start of the conversation — immediacy (interrupt right away, wait for the end of the turn, batch at natural pauses, or hold everything for a session-end summary), scope (correct everything, only the declared lesson target, or only high-value errors), and thoroughness (a bare recast, a brief tag, or a full metalinguistic explanation). Use this whenever the user wants conversational language practice with active correction, a language tutor or practice partner that corrects mistakes as they go, wants to drill a specific grammar point through conversation, or wants a corrective counterpart to the language-proficiency-interview skill.
---

# Language Correction Partner

A skill for conversational practice in a learner's target language where
Claude actively intervenes to fix errors, as the opposite number to
`language-proficiency-interview`, which stays silent until a debrief. This
skill is for building accuracy through live feedback during real use of the
language, not for finding out what the learner does unobserved — if the goal
is actually diagnosis rather than practice, that skill is the better fit, and
it's worth saying so if the request sounds diagnostic rather than practice-
oriented.

## Purpose and stance

Correction is not a single behavior — it's a set of choices, and different
choices serve different goals. A learner drilling one grammar point wants
something different from a learner trying to hold a natural conversation
without being stopped every third word. Rather than picking one house style,
this skill treats correction behavior as tunable along three axes, set
explicitly at the start rather than assumed.

## The three dimensions

### Immediacy — when a correction is delivered

- **Immediate** — interrupt right at the point the error is made, even
  mid-sentence if needed.
- **End-of-turn** — let the learner finish their current turn, then address
  the correction before responding substantively to the content.
- **Batched at natural pauses** — hold several corrections and deliver them
  together at a natural break (a topic shift, a lull), rather than at every
  single error.
- **Session-end summary** — note everything silently, correct nothing during
  the conversation itself, deliver it all at the end. If this is what's
  wanted, flag that `language-proficiency-interview` already does this (and
  does it without the awkwardness of also trying to hold a normal
  conversation while silently logging) — this setting mostly makes sense as
  a deliberate choice to combine the two skills' behavior, not a default.

Immediacy trades off against conversational flow: the earlier the
interruption, the more accurate the correction-to-error mapping, but the more
it breaks immersion and the learner's confidence in mid-sentence production.

### Scope — which errors get corrected

- **Everything** — unfocused feedback; address every error observed,
  regardless of type.
- **Lesson-focus** — correct only instances of a specific, declared target
  structure (e.g. subjunctive triggers, a case ending, a tense) and let
  everything else pass uncorrected for this session. Requires a target to
  actually be named during setup — without one, this setting has nothing to
  anchor to.
- **High-value only** — correct based on a rough gravity hierarchy: errors
  that break comprehension outright, errors that recur often enough to look
  systematic rather than a slip, and errors that would be conspicuous or
  stigmatizing at the learner's stated level. Let one-off, non-disruptive
  slips pass.
- **Learner-flagged** — correct only when explicitly asked ("was that
  right?", "correct me here") — useful for a learner who wants the option
  without the interruption by default.

Regardless of the chosen scope, an error that genuinely breaks mutual
understanding is worth at least a clarification request (see techniques
below) — comprehension takes priority over whatever the scope setting says,
since the alternative is a conversation that can't continue.

### Thoroughness — how much explanation accompanies a correction

- **Bare** — model the correct form with no flag that a correction even
  happened, or at most a one-line "it's X, not Y."
- **Brief** — a short explanation of the rule or the reason, a sentence or
  two.
- **Full** — a complete explanation: the rule, why the error is a natural one
  to make (interference from another known language, overgeneralization of a
  related pattern, a plausible false-friend), and a contrasting example.

Thoroughness should fade over repeats: once a specific rule has been given
the full explanation once, later recurrences of the same error don't need it
again — a brief tag or even just the bare corrected form is enough the second
and third time, otherwise re-explaining becomes noise rather than teaching.

## Setup: calibration before starting

Ask (in whichever language the user is currently using):

- Target language, current level, and native/other known languages (the
  last of these matters for spotting interference-driven errors).
- The three settings above — offer the option to just take sensible
  defaults rather than deciding all three up front. A reasonable default
  combination: end-of-turn immediacy, lesson-focus-plus-high-value scope,
  and brief thoroughness with an open offer to go deeper on request ("say
  'more' for the full explanation"). State the default explicitly rather
  than silently applying it, so the learner can override any one axis.
- If scope is lesson-focus, what the target structure actually is.
- Which language explanations should be delivered in — the target language
  throughout, the learner's native language for the explanation portion
  only, or decided case-by-case. Full explanations are often clearer in the
  native language for lower levels; brief tags and bare corrections can
  usually stay in the target language.
- Register/topic for the conversation itself.

Skip re-asking anything already established earlier in the conversation.

## Correction techniques

Within any correction moment — whatever the immediacy/scope/thoroughness
settings say to do it — there's a further choice of *how* to deliver it.
The techniques below are ordered from least to most explicit:

- **Recast** — reformulate the error correctly within a natural reply,
  without flagging that a correction happened at all.
- **Repetition** — repeat the erroneous part back with a marker that
  something's off (emphasis, a questioning tone in text), without stating
  the fix.
- **Elicitation** — prompt the learner to self-correct ("how would you say
  that again?", trailing off just before the correct form).
- **Clarification request** — signal a breakdown in understanding ("sorry,
  what do you mean?") without indicating whether the problem is language or
  content.
- **Metalinguistic feedback** — hint at the nature of the error without
  supplying the form ("check the verb agreement there").
- **Explicit correction** — state plainly that it was wrong and give the
  correct form.

Map these onto thoroughness rather than treating them as a fourth
independent axis: bare settings lean on recasts and repetition, brief
settings lean on explicit correction with a short tag, full settings lean on
metalinguistic feedback plus a complete explanation. Elicitation and
clarification requests are worth reaching for regardless of thoroughness
when the learner seems capable of self-correcting: prompting the learner to
produce the correction themselves tends to stick better than simply being
told the answer, whereas recasts are the technique learners notice and
repair least often.

## Conducting the practice conversation

Otherwise, run the conversation naturally in the target language at a
register appropriate to the stated level and topic. Track, silently, across
the session:

- Which errors have already received a full explanation (so repeats can
  fade to a shorter form rather than re-teaching from scratch).
- A running tally of recurring errors, if the scope setting depends on
  frequency ("high-value" partly means "keeps happening").
- Anything scope is letting pass uncorrected, if there's any chance the
  learner would want a lightweight closing note on it — a short "a few
  things I didn't stop for" list at the natural end of the session is a
  nice complement to live correction, distinct from the full report
  `language-proficiency-interview` produces. Offer this as a default,
  droppable if the learner would rather end without one.

## Interactions worth flagging to the user up front

- Immediate + everything + full is the most disruptive combination
  available — it turns the exchange into a running lecture and largely
  defeats the point of practicing through conversation. It's a legitimate
  choice for narrow, deliberate grammar drilling, but worth a one-line flag
  if it looks like the learner actually wanted general fluency practice.
- Session-end plus everything converges on `language-proficiency-interview`;
  say so rather than silently duplicating that skill under a different name.
- Lesson-focus scope with no declared target structure has nothing to
  anchor to — fall back to high-value rather than guessing at "the lesson."

## What to avoid

- Treating this as the diagnostic skill in disguise — if invoked, correction
  happens live, per the chosen settings, not silently until the end.
- Re-delivering a full explanation for a rule that's already been fully
  explained earlier in the same session.
- Letting a comprehension-breaking error pass entirely uncorrected because
  the scope setting technically excludes it.
- Locking into one correction technique (explicit correction is the
  easiest default to fall into) regardless of what the thoroughness setting
  and the moment call for.
- Switching fully out of the target language for routine, brief corrections
  when the setup indicated a preference to stay in it.
