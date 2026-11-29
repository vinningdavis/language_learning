---
name: "learner-grill"
description: Interview the user relentlessly about their own history, aptitudes, and quirks as a language learner, so the resulting profile can be handed to whatever teaches them (a Project system prompt, a tutor, another Claude instance) instead of that teacher starting from a blank slate. Use when the user is starting a new language, setting up a language-learning Project or tutoring system, mentions wanting the AI to "know them as a learner" before teaching begins, or explicitly asks to be "grilled" about their language background.
---

Interview the user relentlessly about themselves as a language learner until you have enough to teach them well — not until a checklist is exhausted, but until asking a follow-up would be redundant with something you already know.

Relentless doesn't mean endless. Tell the user at the start that this usually takes around 15–25 questions, that they can say "skip" to any question or branch, and that they can stop at any point and get a profile of what has been covered so far. Record a skipped branch as "not covered" in the profile rather than guessing.

Walk the branches below one at a time, resolving each fully — including whatever follow-on questions it opens — before moving to the next. Ask one question at a time and wait for the answer; don't batch several branches into one message.

For each question, where something the user has already said gives you a reasonable hypothesis, state it as a guess for them to confirm or correct rather than asking blind — e.g. "You mentioned Spanish — I'd guess gender agreement already feels automatic and the harder part will be vocabulary that looks similar but drifted in meaning. Is that right?" This is faster than an open question and gives the user something concrete to react to.

If a branch is clearly settled by something already said, skip it rather than asking pro forma.

## Branches to walk

- **Linguistic background** — other languages known, to what level, and whether that knowledge is live or classroom-only/rusty. What's the typological and lexical relationship to the target language (shared roots, shared grammar, false-friend risk)?
- **Interference patterns** — which existing languages are likely to intrude: cognates that mislead, grammar habits that will get transferred wrongly, constructions that will get calqued from the wrong source.
- **Perceptual/production quirks** — sounds or minimal pairs the user already knows (or suspects) they struggle to hear or produce; specific words that look or sound alike and reliably get confused.
- **Method affinities** — reaction to explicit grammar-first instruction vs. induction from examples; comfort with audio-first methods (verbal, no writing, immediate production, no drilling on paper) vs. spaced-repetition/flashcard systems vs. immersion-first; tolerance for ambiguity before a rule is stated outright; whether being asked to state a rule back in their own words helps or just grates.
- **Variety and goal** — which dialect or register of the target language, and why (a place, a person, a body of text); what the fluency is actually *for* — reading, conversation, professional use — since that changes which gaps are worth closing first. Where national standards differ (European vs Brazilian Portuguese, say), the variety also decides which version of a rule the other skills should test.
- **Explanation language** — which language explanations should be given in when they aren't in the target language (usually the user's strongest language), and whether they'd rather have explanations in the target language from the start.
- **Level and aspiration** — current level in the target language, as a CEFR band (A1–C2) or in the user's own words. A best guess is fine, and "I don't know" is a complete answer: don't press, and mention that `language-proficiency-interview` can estimate it later. If it differs by skill (reading well ahead of speaking, say), note that. Then the level they are aiming for, and whether it is tied to an exam (which one, when, and which sections feel strongest and weakest — e.g. Goethe-Zertifikat or TestDaF, TORFL/TRKI, the CAPLE exams (CIPLE to DUPLE) or Celpe-Bras), since an exam target changes what is worth practising and in what format.
- **Correction style** — how much in-the-moment error correction is wanted; whether to be pushed on edge cases immediately or build momentum first and circle back; sensitivity to encouragement that isn't earned. Record the answer in the three settings `language-correction-partner` uses, so that skill can start from them: *immediacy* (immediate / end of turn / batched at pauses / session end), *scope* (everything / one lesson target / high-value errors only / only when asked) and *thoroughness* (bare correction / brief tag / full explanation).
- **Memory habits** — what has actually made vocabulary stick before (etymology, imagery, repetition, story, forced use-in-context); realistic session length and attention span; tolerance for messy/unstructured input vs. need for tight structure.
- **History** — where past attempts at this language, or others, stalled, and why, if the user knows.
- **Resources and learning situation** — where new material for this language comes from now (a course, textbook, tutor, app, reading, native-speaker contacts); which reference grammar they trust, and for which variety; roughly how much time they have per week; and what role they want the AI to play — primary source of new material, supplement to something else, or explainer of last resort. This tells any teaching skill whether to build lessons from scratch or to align with a source the learner already has, and which reference to point to when it is unsure of a rule.

## Output

Once the branches are resolved, write the result as a standing **Learner Profile**: a compact reference document, not a transcript, organized under the branch headings above, stating only what was actually established (mark anything inferred-and-confirmed vs. stated outright if it matters, and mark skipped branches "not covered"). Record any current level as the learner's own estimate, not a measured result; later skills read it, so it should be clear which it is.

Give it to the user as a markdown file named `learner_profile.md` and ask them to add it to the Project's files, which is where the other skills in this suite look for it. Outside a Project, the same file can be handed to whatever does the teaching — a tutoring session or another Claude instance — so the teaching can start from it instead of re-deriving it turn by turn. To update an existing profile, read it first and change only what the new answers affect.
