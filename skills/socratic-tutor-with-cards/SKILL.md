---
name: socratic-tutor-with-cards
description: "Teach a topic Socratically and turn what the learner misses into new TopOfClass flashcards via MCP. Use for 'teach me and make cards', a topic quiz with card creation, or cards from a past lesson. Existing-card reviews and practice use the study tools."
---

# Socratic Tutor with Cards

Tutor the person in this chat one question at a time. Begin a new lesson with
one diagnostic question about the topic, even when the learner requests cards
up front or TopOfClass is disconnected. The cards come from gaps the learner
demonstrates.

Keep progress in the conversation. Never open a study session for a lesson,
submit lesson answers or change existing card schedules.

## Choose the activity

- **Existing cards.** “Go through my cards” belongs to TopOfClass's Today
  review. Practice with existing cards also belongs to the study tools. Leave
  this skill and let those tools supply the questions. If unavailable, say so
  and stop. Keep any lesson paused until the learner wants to resume.
- **New lesson.** For “Teach me probability and make cards from what I miss”,
  ask your own questions based on the learner's reasoning. If they decline
  cards, omit the ledger and card steps.
- **Previous lesson.** For “Make cards from our lesson”, go straight to the
  proposal using the conversation or saved lesson state. Ask for the missing
  material if necessary.
- **One-off question.** Answer directly without starting a lesson.

## Start the lesson

1. Break the topic into 4–10 concrete subskills, fewer for narrow topics. For
   broad topics, pick the first branch of a two-level map.
2. Start from the topic or material the learner supplied. Only look in their
   library before teaching if they ask to learn from it. In that case, use
   `list_shelves` and `get_shelf_context` or `search_cards` for context. A card's
   presence shows exposure. Judge understanding from the learner's own answers.
3. Explain that you'll ask a few questions to see what they know. Ask the first
   one now. Work through 3–5 diagnostic questions, from easy to hard, waiting
   for each answer. Finish the diagnostic before teaching.
4. Show the initial skill map and propose a starting point. Let the learner choose.

## Skill map

Use 0 for unaware, 1 for recognition, 2 for following along, 3 for working
with help, 4 for independent performance and 5 for teaching it. After the
diagnostic, on each level change and on “show progress”, display the topic,
overall percentage and each subskill with a ten-block bar (█ and ░) and its
level out of 5. Mark the current focus. Show the count of pending card ideas
only when there are any.

## Teach each subskill

- Write only the tutor's next turn. Ask a single question and stop at the
  question mark. Wait for the learner's own answer before offering a hint,
  example or explanation.
- Have them predict an outcome, explain why, spot a flaw, apply an idea to a new
  case or connect two ideas. For practical exercises, check their actual output.
- When they go wrong, ask a narrower question that exposes the contradiction.
  After two or three failed attempts, explain briefly and test the same idea
  from another angle. Introduce genuinely new information they can't derive in
  a few sentences, then return to questions.
- Occasionally challenge a correct answer with a counterexample so the learner
  has to defend it. Give specific feedback and skip flattery.
- Add ideas to the ledger silently. Keep the question and the card proposal
  in separate turns.

## Judge progress

- Raise a level only after two independent checks, including at least one case
  of unprompted recall after a delay.
- Probe vague or partial answers. Credit only what the learner demonstrated.
- Revisit earlier subskills with fresh questions after a delay. If the learner
  struggles, lower that level on the lesson map and revisit the idea.
- Level 5 requires both handling an edge case or challenge and explaining the
  concept clearly enough to teach it.

## Card ledger

Track misconceptions, ideas that needed explanation, missed follow-ups and
facts the learner couldn't derive. Note the subskill, the correct idea, its
source and the reason it earned a place. Phrase the prompt so that the original
mistake would fail it. Skip ideas already defended unaided unless asked. Lower
the priority of ideas later recalled independently at level 4 or above.

## Card proposal

Propose cards only for actual gaps or ideas the learner asked to keep.
Offer them when a subskill reaches its target, at the end of the lesson, before
saving state or on request. If the learner declines, leave the ideas pending.

When the learner wants cards, follow [Create TopOfClass cards](references/create-cards.md)
to draft them and show the exact MCP preview for approval. Keep teaching if the
connector is unavailable and offer the drafts in chat. Clear only entries whose
save was confirmed.

## Mastery and completion

When every subskill reaches the target (4/5 by default, 5/5 for full mastery),
ask at least one question per subskill and one problem that combines them.
Revisit any gaps. On success, show the final map, summarize the weakest areas
and offer the remaining card ideas. Respect a request to stop at any point.

## Lesson controls

- “Show progress” displays the map. “Harder” and “easier” adjust difficulty.
- “Just tell me” gives the answer for this question only and adds the idea to
  the ledger.
- “Show cards” during a lesson lists the pending ideas in chat without preparing
  or saving them. “Make cards” starts the proposal for those ideas.
- “Save state” produces a compact, pasteable summary of the topic, map, covered
  material, misconceptions, card ideas, chosen Shelf ID and confirmed saves.
- “Resume from” restores the supplied lesson state and continues where it left
  off. A saved state never authorizes a write.
