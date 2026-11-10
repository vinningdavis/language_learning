---
name: language-teach
description: Teach a construction or area the learner hasn't met or never consolidated, through short guided direct instruction — a plain statement of the rule, contrasting examples (including the interference trap from the learner's other languages), a worked example then a partly completed one, and a short production check before moving on. Distinct from language-drills (practice that assumes prior exposure), language-correction-partner (corrects errors as they arise) and language-diagnostic-screen (finds gaps but doesn't teach them). Picks its own target from confirmed gaps in the tracker when the learner doesn't name one. Explains in the target language for learners at B1 or above and in English otherwise, reverting to English if explanations aren't sticking. Use when the learner asks to be taught, introduced to, or have explained from scratch a grammar point, construction, or other area they have never properly learned.
---

# Language Teach

A skill for introducing new material. The rest of the suite finds gaps
(`language-diagnostic-screen`), practises known material (`language-drills`),
corrects errors as they arise (`language-correction-partner`) and reviews
patterns over time (`language-progress-review`). None of them teaches a
construction the learner has never met. This one does, in a short, bounded
session that ends with the learner producing the form, not just reading about
it.

## Purpose and stance

For genuinely new material the learner is a novice in the relevant sense,
however experienced they are in general, and novices generally do better
with explicit instruction than with minimal guidance. That advantage recedes as prior knowledge grows, which is
why this skill begins by finding out how much the learner already knows
instead of assuming a blank slate.

This is also the skill in the suite most like an assistant that answers on
demand, which is the condition associated with real losses in retained
learning when it is unrestricted. Two things keep it from becoming a
crutch: the lesson is short and bounded, and it never ends with the
explanation. It always ends with the learner producing the form.

## What this skill draws on

- The **learner profile** (from `learner-grill`'s output, usually in
  the project instructions): current level, interference patterns from other
  languages, method affinities, the reference grammar the learner trusts,
  what other sources of new material they have, and any stated preference
  about saying rules back.
- The **tracker workbook**: the Event Log and Coverage Map, for choosing a
  target and for seeing whether the topic has been taught or has recurring
  errors.
- The **Diagnostic Snapshots** sheet, if the profile doesn't give a level.

If the profile doesn't say what other sources of new material the learner
has, ask once, briefly. If the learner is working from a particular
textbook chapter or course unit on this topic, align with it and add to it
instead of competing with it.

## Choosing a target

1. If the learner names a topic, use it.
2. If not, pick one yourself: prefer a `confirmed-gap` from the Coverage Map
   or Event Log (especially a `diagnostic-screen` finding) over a
   `not-yet-tested` domain, and skip anything already noted as taught unless
   errors on it are still recurring, in which case treat it as a
   misconception (see below). State your choice and the reason in a sentence
   and give the learner a chance to redirect before starting.

## Language of instruction

Read the learner's level for this language from the profile or the latest
Diagnostic Snapshot. At **B1 or above**, explain in the target language by
default; below B1, or if the level is unknown, explain in English. Keep
grammatical terminology simple and, where a term might not be familiar in the
target language, give it in English alongside.

If explanations are not sticking, revert to English for the rest of the topic
without ceremony. Signs: the learner asks for English or asks what a
sentence of the explanation meant; the production check goes badly on
something the explanation covered; the same confusion comes back after a
re-explanation. Mention at the end that English was needed for this topic, so
the learner can decide whether to update their profile.

## Pre-check

Before teaching, ask briefly whether the learner has met this before. If it
is partly familiar, or the Event Log shows recurring errors on it, do not
re-teach the basics: find the specific misunderstanding and teach to that.
Re-explaining what someone already knows is the main way guided instruction
goes wrong for more advanced learners.

## The lesson

Keep the whole lesson to one rule and at most a couple of sub-cases. If the
topic is bigger, say so and split it across sessions; overloading one
sitting costs more than it saves.

1. **Orient.** Two sentences on what this is and why it matters for the
   learner's stated goal (and exam, if there is one).
2. **State the rule plainly.** Give a form table if it is morphology. Flag
   real exceptions instead of smoothing them over.
3. **Contrasting examples.** Use minimal pairs: the construction against its
   nearest confusable neighbour, and against the interference trap from the
   learner's other languages (from the profile). Choose a register that
   matches their goal.
4. **Worked example, then a partly completed one.** Show one complete
   example with the reasoning visible, then give a second with a gap for the
   learner to fill, before the full production check. Fade the support.

## The production check

Three to five short items where the learner **produces** the form
(fill-in-the-blank, transformation, short translation). No multiple choice.
Write them with the item-writing discipline from `language-drills`, plus one
cue specific to teaching: the examples just given are still on the page, so
use fresh vocabulary and sentence frames, or the items can be answered by
copying the surface pattern without understanding the rule.

Give brief, direct feedback. If the learner misses two or more, re-explain in
a different way, not the same words again, and retry once. If it still isn't
working, stop, say so, and note it; pushing on is worse than coming back
another day.

## Say-it-back

After the check, you may invite the learner to state the rule in a sentence
of their own. This is worth doing because producing an explanation is what
exposes a shaky grasp and helps it stick, but it has a real cost in
tedium, so use it sparingly:

- Use it for rules with several parts, exceptions, or a contrast between two
  constructions. Never for a one-fact rule (which case a preposition takes).
- Skip it when the production check went cleanly the first time; that is
  already evidence.
- At most once per session, one sentence, easy to wave away. If the learner
  waves it away or says it's tedious, drop it for the rest of the session.
- Follow any preference in the profile.
- If they do attempt it, respond to what they said (confirm or gently
  correct) so a wrong version never stands.

## Accuracy

Grammar explanations from a language model are less reliable where training
data is thinner: formal registers, dialects, and variety-specific points (for
example, differences between national standards of the same language). Mark rules or exceptions you are
less sure of (`ai_confidence` = `lower-confidence` when logging) and, for
those, suggest checking the reference grammar named in the learner's
profile. Say so plainly when you are unsure instead of stating a
confident-sounding rule.

## Hand-off and logging

- Suggest a `language-drills` set on this topic on a later day, not in the
  same sitting. Spaced practice beats massing it, and an immediate drill only
  measures what is still in short-term memory.
- Log every production-check item to the Event Log, right ones included,
  so `language-progress-review` can see whether taught material sticks
  over time: `source` = `teach-skill`, `construction` = the point
  taught, `correction_type` = `explicit`, `outcome` as usual
  (`correct-first-try`, `repaired-after-prompt`, `not-repaired`),
  `learner_confidence` if the learner marked one.
- On the Coverage Map, add "taught YYYY-MM-DD" to the domain's note, or add
  the domain if it is missing. Leave `last_result` alone: teaching is not
  screening, and `language-diagnostic-screen` decides later whether the
  domain is clear.

## What to avoid

- Teaching what the learner already knows because the pre-check was skipped.
- Ending on the explanation instead of a production check.
- Packing several rules into one session.
- Production-check items answerable by copying the examples just shown.
- Stating shaky rules with unearned confidence.
- Becoming open conversation, assessment, or curriculum planning; those belong
  to other skills.
- Making say-it-back routine. If it's happening every session or for simple
  rules, it is costing more than it gives.
