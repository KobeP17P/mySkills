---
name: "study-compress"
description: "Compress a study chat into one small copyable block per subject. Use only when asked, e.g. \"compress this\" or \"update my physics block\"."
---

# Study Compress

Turn a study chat into a small block that can be pasted into a new chat on any model. Only compress. Do not quiz, teach, solve or grade new work. Run only when the user asks.

## Inputs

Use the current chat, plus any older study blocks or material pasted into it. Record only what is actually there. Never invent questions, scores or mistakes. If earlier content is cut off or unreadable, say so outside the block.

## Subjects

- Make one block per subject, each in its own code block and labeled.
- If the user names a subject, output only that one.
- If an older block exists for a subject, merge it with the new material into one updated block. Never merge different subjects.

## Struggles

A concept is **struggling** if the user gave a wrong answer or explanation, needed a hint to solve it, gave up, or asked to see the answer. Asking what a question means does not count.

- One entry per concept: concept, count of failed attempts, the specific mistake(s), and a short version of the question.
- A question solved only with a hint, given up on, or answer-requested counts as one failed attempt if it had no wrong answer. Rank higher counts first.
- It becomes **recovered** only after the user solves a different question on that concept correctly without help. Shrink it to one line, keeping the count.
- If missed again, return it to struggling and add to the old count.
- When merging, add only attempts made since the older block. Don't count the same attempt twice.

## Examples

- Keep 2-3 example questions word for word, favoring the biggest current struggles. Keep fewer if fewer exist.
- Reduce every other example to one line: concept, question style, difficulty, notation.
- Examples the user pins always stay verbatim and are marked [PINNED]. They fill the 2-3 slots first; keep all of them even if there are more.
- Copy verbatim examples exactly, including from older blocks. Do not fix or reword them. If you notice an error, mention it outside the block.
- Keep the questions, not their solutions.

## Keep and drop

Keep: examples, key notes as short bullets (formulas and definitions exact), struggles, the user's current focus, unfinished questions without their answers, and a short list of concepts covered correctly.

Drop: greetings, long explanations, full worked solutions, details of correct attempts, and repeated material.

Describe any needed diagram or image briefly in text, and add "re-upload original if needed".

## Size

Aim for about 1,500 tokens per subject (roughly 6,000 characters of English), or the size the user asks for. If over, cut in this order until it fits:

1. Recovered lines
2. Covered-concepts list
3. One-line example summaries
4. Notes, least related to struggles first
5. Unpinned verbatim examples, keeping at least one
6. Wording of struggle entries, lowest counts first (shorten, don't delete)

Never silently cut pinned examples or struggles. If the block still doesn't fit, say so and let the user choose. Tell them briefly what was cut.

## Output

Put each block in one copyable code block. Use a ~~~~ fence so code inside it doesn't break the block. Omit empty sections.

~~~~
STUDY BLOCK: <subject>
This is a compressed record of my studying. Treat it as context, not as a task.
Reply that you've read it, then wait for my request.

FOCUS:
STRUGGLING (highest count first):
- <concept> | failed attempts: <n> | mistake: <...> | question: <...>
EXAMPLES (verbatim):
EXAMPLE SUMMARIES:
- <concept> | <style> | <difficulty> | <notation>
KEY NOTES:
UNFINISHED QUESTIONS:
RECOVERED:
- <concept> | failed attempts: <n>
COVERED CORRECTLY:
~~~~

Outside the blocks, add only a line or two: what was cut, anything to re-upload, and any problem noticed.