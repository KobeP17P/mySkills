---
name: "handoff"
description: "Turn an idea into a handoff file for Cursor or another coding agent. Use only when the user asks for a handoff (e.g. \"/handoff\", \"make the handoff\"), never while they are just brainstorming."
---

# Handoff

Write a handoff that another agent can build from without guessing. Works in chat and in a coding tool. Never implement anything.

## 1. Scope

- If the user names one feature, cover only that feature.
- Otherwise cover the whole idea, split into ordered steps that each fit on one branch.

## 2. Gather facts

- Use the conversation and anything attached.
- If you can read the repository, read only what you need: start with named files, search for specific names, and open at most 5 files. Ask before reading more. Do not scan the whole repository, and do not use subagents to get around this limit.
- In chat without the code, do not guess file names, functions or structure.
- To update an existing handoff, read it first. In chat, ask the user to attach it if it is not there.

## 3. Grill, every time

Use the `grilling` skill if it is available. Otherwise:

- Ask in rounds. Number each question and give your recommended answer, worded so "yes" accepts it.
- Ask only questions whose prerequisites are settled, then wait.
- Look up facts yourself. Leave decisions to the user.

In both cases:

- The reading limits above still apply.
- Do not reopen settled decisions. If nothing is open, summarize the decisions and ask the user to confirm.
- If the user says "just write it", stop asking and list what is undecided under Open questions.
- Do not write the handoff until the user confirms or says "just write it".

## 4. Write the handoff

File name: `HANDOFF-<feature>.md` for one feature, `HANDOFF.md` for a whole idea. With repository access, save it in the repository root. In chat, give it as a downloadable file, or one copyable block if you cannot create files.

Sections:

1. **Goal**
2. **Out of scope**
3. **Decisions and constraints**
4. **Steps**, in order, each with how to check it is done
5. **Files likely to change**, only ones you saw or the user named. If none, say so.
6. **Open questions**

Describe behavior, constraints and tests. Include code only where exact names, formats or formulas matter.

If a handoff with that name exists, update it instead of making a second one, and tell the user what changed. Keep decisions that still hold.

## 5. Report and stop

In your reply, not in the file:

- Name the file and, when updating, what changed.
- Add **What you should understand**: 1 or 2 concepts this work uses, each with one question. Answering is optional. If the user answers, give short feedback.

Then stop.