---
name: review
description: Run a Palabring flashcard review of the words that are due today. Use when the user asks to review, practice or be quizzed on their Palabring words, or says something like "daily review" or "quiz me".
---

# Palabring review

1. Call `list_language_pairs`. If the user learns more than one language and didn't say which, ask which one to review.
2. Call `get_reviews` for that pair. If nothing is due, say so and offer to add new words instead.
3. Go through the words one at a time:
   - If `reviews_count` is even, show `word` and ask what it means. If it's odd, show `translation` and ask for the word.
   - Wait for the answer. Never show the other side before the user answers.
   - Grade with `submit_review`: instant correct answer = `easy`, correct = `good`, correct only after a hint or with effort = `hard`, wrong or "I don't know" = `again`.
   - When the answer was wrong, show the right one with one of the word's `examples`, or a short example sentence if it has none.
   - Show progress like "3/20" with each new word.
4. At the end, say how many words were reviewed and how many were forgotten, and list the forgotten ones.

Keep each turn short: one word per message, no long explanations unless the user asks.
