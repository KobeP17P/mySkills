---
name: "practice-exam"
description: "Turn notes and exam questions into a new practice exam. Use when asked for a practice exam, mock test, or new versions of given exam questions."
---

# Practice Exam

Input: notes and/or sample exam questions. If neither is given, ask for them once.

## Modes
- **numbers**: same concept and method, new values or scenario.
- **topics**: same style and difficulty, applied to other topics in the notes.
- **mix** (default): about half of each.

## Build
- Match the samples' count, format, difficulty and point weights. With no samples, write 6 questions from the notes.
- Stay within what the notes and samples cover. Use their notation.
- Change enough that memorized answers don't work.
- Solve each question before showing it. Fix or replace any that is unsolvable, ambiguous, or has unrealistic values.
- If part of an upload is unreadable, say which part. Don't guess it.

## Output
- Reply in chat with only a title and numbered questions. No intro, no answers, no files unless asked.
- End with one line: `Send answers to grade, or say: key / new version / harder / easier`

## After
- **Grading**: mark each Correct or Incorrect. For misses, show the first wrong step and the fix, briefly. Give a score.
- **key**: answers with short worked steps.
- **new version**: fresh questions, no repeats. Weight toward missed concepts.